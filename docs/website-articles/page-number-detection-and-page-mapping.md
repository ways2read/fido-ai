# Using Computer Vision to Map Print Page Numbers in PDFs: How Fido Approaches It

Reliable print page navigation is essential in accessible publishing and education. When a syllabus, teacher, or citation refers to page `xii` or page `47`, a student reading a converted Word document or reflowable EPUB needs markers that match the *printed* book — not `"PDF page 63"`.

Early versions of Fido asked users to enter page numbering ranges by hand before converting a PDF. In practice, that step was slow, error-prone, and frequently skipped. Real books rarely number pages `1` to *N* from cover to cover: covers and half-titles carry no numbers at all, front matter often uses Roman numerals (`i, ii, iii`), the main body restarts at `1`, and books outside the Western publishing tradition may number their pages in scripts such as Arabic-Indic, Devanagari, Bengali, Thai, or Myanmar digits. Some publications, such as reports, include page ranges such as `A` to `Z`.

To improve the quality of Fido's conversions from PDF we wanted to build a **page map** automatically — a simple data structure of which physical PDF pages carry printed numbers, what those numbers are, and which numbering style they use. This article explains how Fido combines **computer vision** with lightweight deterministic algorithms to solve this problem cheaply, accurately, and transparently, and what we have learned along the way.

## Why computer vision — and why not just read the text layer?

At first glance, finding a PDF's page numbers looks like a text-extraction task. In practice, relying on the PDF text layer breaks down in several common ways:

- **Scanned and image-only PDFs** have no text layer at all, or only a noisy OCR layer where small margin numbers are often dropped or garbled.
- **Outlined or decorative folios** in designed PDFs are sometimes stored as vector paths rather than text characters.
- **Ambiguous numbers on the page** are hard to separate by text rules alone. A page may contain a chapter number (`3`), a publication year (`2024`), a footnote (`1`), or a table number right near the top or bottom edge.

A vision-capable multimodal AI model handles this the way a human proofreader does: it *looks* at the rendered page and immediately distinguishes a small printed folio tucked into a header, footer, or outer margin from numbers belonging to the body text — and it can read non-Western digit scripts directly from the glyphs on the page.

At the same time, handing an entire 400-page book to a vision model page by page would be slow, expensive, and unnecessary. The core design principle in Fido is the same one we use across our other remediation tools: use deterministic structure to minimise how much the AI has to look at, and verify every answer with code.

## Step 1: Check embedded `/PageLabels` — though real-world PDFs rarely have them

Before rendering any page images, Fido checks the PDF's own embedded `/PageLabels` catalog. When a well-prepared PDF already stores valid numbering ranges there, Fido uses them immediately with no AI calls at all.

In real-world remediation, however, embedded `/PageLabels` are the exception rather than the rule — most incoming PDFs either omit them completely or leave them at plain `1` to *N*. That is why **computer vision is the real workhorse of the feature**: in day-to-day use it is needed on most books, works reliably across a wide variety of layouts and scripts, and — because Fido only ever inspects a small sample of pages — turns out to be inexpensive.

## Step 2: Model the structure of a book, not every page

Most printed publications follow a predictable piecewise pattern of contiguous numbering ranges:

```text
[unnumbered front]? -> [Roman-numeral front matter]? -> [body numbering] -> [unnumbered back]?
```

Within any single range, the relationship between the physical PDF page and the printed folio is linear: `printed_number - pdf_page` is a constant offset. That means we do not need a vision model to read 300 pages — we only need it to read enough sample pages to identify the active ranges and pinpoint where one range transitions into the next.

Fido puts a strict page budget on every run (24 rendered pages by default) and spends it in three stages:

### 1. A 5-page fast path for straightforward books

Many documents really *are* numbered `1` to *N* from start to finish. Before running a broader survey, Fido renders five checkpoints spread edge to edge across the PDF — the first page, the quarter marks (25%, 50%, 75%), and the last page — and sends them in a single vision request.

If the first page, the last page, and the visible middle checkpoints all agree on one consistent numbering sequence and script, Fido confirms the single-range map immediately and stops. A 300-page report or simple book is mapped from just five page images.

If anything disagrees — an unnumbered cover, Roman front matter, a shift in offset partway through, or too many blank checkpoints — Fido falls back to a fuller survey, reusing the five cached readings so nothing is wasted.

### 2. A front-weighted survey

When the fast path cannot settle the book, Fido renders a spread of pages weighted toward the front of the document (sampling more densely across the first ~40 pages, where covers, title pages, and Roman front matter live) and evenly across the rest. Pages are rendered with PyMuPDF and sent to the vision model in small batches (up to six pages per call, with up to four independent batches running concurrently to keep wall-clock time short).

### 3. Binary search (bisection) on the boundaries

Once the survey reveals where numbering styles or offsets change — for instance, page 4 is unnumbered, page 8 is `iv`, and page 16 is `3` — Fido spends the remaining page budget **bisecting** those transition intervals. Just a few targeted vision reads narrow each boundary down to the exact physical PDF page where unnumbered front matter becomes `i`, where `xii` becomes `1`, or where unnumbered back matter begins.

## Framing the vision prompt — and not trusting it

Each vision call receives labelled page images (`PAGE 12:`, `PAGE 16:`, …) and a narrow, explicit instruction: report *only* the printed folio from the header, footer, or margin as a strict JSON array, ignore chapter, figure, footnote, and year numbers, return `null` when no folio is visible, and do not transliterate non-Western digits:

```json
[
  {"page": 1, "folio": null, "kind": "none", "confidence": 0.98},
  {"page": 8, "folio": "iv", "kind": "roman", "confidence": 0.95},
  {"page": 16, "folio": "3", "kind": "decimal", "confidence": 0.99}
]
```

Crucially, Fido treats the vision model as a **reader of pixels, not an authority on structure**:

- **Deterministic folio parsing.** Fido ignores the model's own `kind` classification and parses the returned `folio` string itself. Common decorations (`[ 12 ]`, `- xiv -`, `p. 12`) are stripped, Roman numerals are verified with a round-trip check so malformed strings cannot slip through, and Unicode script digits are identified directly from the characters printed on the page (covering Western decimal, Roman, Arabic-Indic, Urdu-Indic, Devanagari, Bengali, Khmer, Thai, Lao, and Myanmar numerals) rather than silently folded into ASCII digits.
- **Resilience to occasional misreads.** Rather than trusting a single page reading to define a range, Fido fits each numbering style by its **modal offset** (`value - pdf_page` across all readings of that style). A single misread folio — or a chapter-opening page whose printed folio was deliberately suppressed by the book designer — is naturally outvoted by the surrounding pages on the same offset.
- **Distinguishing "blank" from "broken".** If a vision API call fails (due to a network error, bad key, or exhausted credits), those pages are recorded as errors rather than unnumbered pages. Fido avoids mistaking a failed AI call for an unnumbered book.

## Confidence scoring and keeping a human in the loop

Computer vision is strong at reading folios, but no model is infallible — especially on unusual layouts, unnumbered art books, or multi-part anthologies where numbering restarts mid-book.

Every resolved page map therefore carries a provenance label (**PDF labels**, **AI**, **AI — check it**, **edited**, or **assumed**) and both per-range and overall confidence scores. When confidence is low — or when the budget was exhausted before every transition could be pinned down — Fido flags the map clearly so a person knows to inspect it.

In the desktop app, the user can open **Edit page map** to review the short list of detected ranges (first PDF page, last PDF page, style, starting number) alongside a live preview of the PDF pages, adjust any boundary, or add non-standard ranges. Fido reuses whichever vision model the user already configured for image descriptions, whether a cloud service or a local/built-in model.

## Where the page map is used

Once built (and cached per PDF file), the same page map powers several accessible remediation workflows across Fido's desktop app, Off-the-leash automation, and CLI:

- **PDF conversions** (to Word, EPUB, HTML, or Markdown), placing printed page markers such as `Print page iv` or `Print page 37` in their own paragraph or inline — even when converting only a subset of pages, because the map is resolved against the whole book.
- **Adding EPUB 3 print page breaks from a source PDF**, where the page map tells the alignment engine exactly which printed label to expect on each page and which pages are unnumbered.
- **Writing `/PageLabels` back into a PDF**, repairing the source file itself so assistive technology and PDF readers display the book's true page numbers.

## What we've learned so far

Using computer vision for page-number mapping taught us the same lesson we have seen in EPUB heading repair and print-to-EPUB alignment: **small, well-framed vision tasks paired with classical algorithms beat brute-force AI every time**.

Asking a vision model to answer one tiny perceptual question — *"what folio is printed in the margin of this page?"* — on 5 to 24 strategically chosen pages turns an expensive, error-prone manual chore into a fast, affordable background step that works across scripts, scans, and complex front matter. Keeping parsing, offset fitting, boundary bisection, and confidence grading deterministic makes the results predictable, auditable, and easy for a human reviewer to verify when a book breaks the usual rules.

---

## Editorial note

This article was drafted with the assistance of Gemini Neon and reviewed and edited by the DAISY team.
