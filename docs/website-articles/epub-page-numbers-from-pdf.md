# Adding Print Page Numbers to EPUB 3 from a Source PDF: How Fido Approaches It

Print page navigation is one of the most requested accessibility features in EPUB 3, particularly in education and scholarly publishing. When a teacher says "turn to page 47" or a citation points to page xii, a reader using a reflowable EPUB needs `epub:type="pagebreak"` markers and a `page-list` in the navigation document to get to the exact same place as someone holding the printed book.

Many EPUBs were produced without page markers even when a matching print PDF exists. Adding them back by hand is tedious and error-prone. Doing it automatically sounds simple — find the first few words of each PDF page in the EPUB and drop a `<span>` in — until you try it on real books.

Real PDFs and EPUBs rarely match word for word. Front matter is numbered in Roman numerals, covers and half-titles carry no numbers at all, and PDF page 17 is rarely printed page 17. PDFs contain running headers, footers, hyphenated words split across page turns, and sometimes no usable text layer at all. Meanwhile, the EPUB may have slightly different text, images moved between paragraphs, or extra front matter that never appeared in the print edition.

This article shares the approach we have adopted in Fido after experimentation and feedback. As with our other tools, we do not hand the whole problem to an AI model. Most of the work is done by deterministic text extraction, whole-book sequence alignment, and layout heuristics, with AI brought in for three specific areas where rules alone struggle — and a human reviewer still in charge of the final EPUB.

## Where AI helps — and where it doesn't

When we broke the task down, we found that three distinct problems benefited from AI, while the core matching between PDF and EPUB worked much better as a deterministic algorithm:

1. **Building the PDF's page map** — working out which printed page number (if any) belongs to each PDF page.
2. **Extracting text from difficult PDFs** — reading scanned or poorly encoded PDFs whose embedded text layer is missing or unreliable.
3. **Judging uncertain page boundaries** — resolving the handful of tricky breaks where deterministic alignment is not confident.

Everything between those steps — stripping running headers, aligning the two word streams, handling hyphenation across page turns, grading confidence, and writing valid EPUB 3 markup — is handled without AI.

## 1. Creating the page map of the PDF

Before placing a single marker in the EPUB, Fido needs to know what label each physical PDF page actually carries: unnumbered cover and title pages, Roman-numeral front matter (`i`–`xii`), decimal body pages (`1`–`248`), unnumbered back matter, or body pages numbered in non-Western scripts (Fido handles Arabic-Indic, Urdu-Indic, Devanagari, Bengali, Khmer, Thai, Lao, or Myanmar digits).

Fido always tries the cheapest, deterministic source first:

- **Embedded PDF `/PageLabels`.** Many well-prepared PDFs already store their numbering ranges in the PDF catalog. When those labels are present and valid, Fido uses them straight away with no AI calls at all.
- **AI folio detection.** When a PDF has no usable `/PageLabels`, Fido renders a small sample of pages and asks the configured vision model to read the printed folio on each one. Rather than inspecting every page of a 300-page book, Fido surveys a spread of pages, fits the piecewise numbering pattern many publications follow (`unnumbered front -> Roman front matter -> body -> unnumbered back`), and uses binary search (bisection) around the transitions to pinpoint the exact page where numbering changes. For a straightforward book numbered 1 to *N*, a handful of spot checks is often enough.
- **Plain 1 to *N* fallback.** If no AI service is configured (or if detection cannot reach it), Fido falls back to sequential numbering and marks it clearly as an assumption. This is clearly far from ideal, but does add page navigation to the EPUB that may be useful to some users.

Each map carries a provenance label and confidence score. Low-confidence results are flagged so the user knows to check them, and Fido provides a range editor alongside a live PDF preview to verify or adjust the first and last page of any range before alignment begins.

## 2. Extracting the text from the PDF

To locate each PDF page inside the EPUB, Fido needs a clean word stream for every PDF page, plus basic layout clues such as whether a page is blank, contains illustrations, or starts with a figure.

Again, Fido starts without AI:

- **Direct extraction for born-digital PDFs.** Using PyMuPDF, Fido extracts words line by line, rejoins letter-spaced headings (such as `I L L U S T R A T I O N S`), and detects repeating running headers and footers in the top and bottom bands of the page. A small but important heuristic checks whether numbers on a repeating line actually advance in lockstep with the page index — so a running header with a page number is stripped, while a genuine chapter heading like `Chapter 2` is kept.
- **AI-assisted extraction when the text layer fails.** Scanned PDFs have no text layer at all, and some born-digital PDFs have a text layer whose reading order or encoding does not match what is on the page. Fido automatically detects image-only PDFs (and also lets the user choose conversion explicitly) and routes them through Fido's configured PDF conversion service — whether a cloud vision/OCR model, a specialist service such as Mistral OCR or Marker, or a local model running on the user's computer.

PDFs are converted one contiguous numbering block at a time into Markdown with per-page delimiters and image placeholders (`[[image alt=...]]`). That Markdown is then normalised into the exact same per-page word and image structure as direct extraction, so the rest of the pipeline works identically regardless of how the PDF text was obtained.

## Whole-book alignment (no AI)

Early experiments with page-by-page searching ran into a classic failure mode: if one page matched a repeated phrase in the wrong chapter, the search cursor jumped ahead and pushed every subsequent page out of reach.

Fido avoids this by aligning the **entire PDF word stream against the entire EPUB token stream in one monotonic pass**, using a patience-diff style algorithm:

1. Find short word sequences (4-grams, stepping down to 3-, 2-, and 1-grams inside smaller gaps) that appear **exactly once** in both streams.
2. Keep the longest subsequence of those unique anchors that increases strictly in both streams, so an anchor only survives if it agrees in order with the rest of the book.
3. Recurse into the gaps between anchors, finishing small gaps with `difflib.SequenceMatcher`.

On top of that global alignment, several deterministic heuristics deal with the realities of print-to-EPUB differences:

- **Page-turn hyphenation.** If a PDF page ends with a hyphenated fragment (`meet-`) and the next page opens with `ings`, and the EPUB contains `meetings` whole, Fido joins them during matching and records the character offset so the page break can be placed accurately without losing the word match.
- **Careful folio stripping.** Only a page's *expected* printed label from the page map is trimmed from its edges before matching — stripping anything that merely looks like a number used to eat real words such as `"I"`, `"mix"`, or `"100"`.
- **Figures, covers, and blank pages.** If the first print page is a graphic title or cover, Fido checks EPUB image `alt` text before falling back to prose. If a PDF page opens with an illustration or graphic, Fido looks just before the first matched word for an unclaimed EPUB `<img>` so the break lands before the figure. Blank and illustration-only pages are deferred until their text-bearing neighbours are placed, then slotted cleanly between them so they never pull the alignment cursor off track.
- **Confidence grading.** Every placed break is graded on how cleanly its opening words matched, overall match density, how many leading PDF words went unmatched, and whether an unexpectedly large stretch of unmatched EPUB text sits just before it. Clean hits are marked **Confirmed**; anything doubtful is marked **Needs review** with a plain-language reason.

On a well-matched book, this deterministic pass settles the vast majority of page breaks in seconds.

## 3. AI as a judge in uncertain page boundary cases

Even a strong aligner leaves a small set of awkward pages: a page whose opening paragraph was slightly edited between print and digital, a full-page illustration with a caption that moved in the EPUB, a poem or table with repeated phrases, or an EPUB-only sidebar sitting right on a page turn.

Rather than asking a reviewer to hunt through every one of those manually — or asking an AI model to align the whole book — Fido offers a targeted **Place with AI…** step that sends **only** the breaks still flagged for review.

Each uncertain break is framed as a small, strictly bounded judgement call:

- **Bounded EPUB window.** Fido finds the nearest trusted breaks before and after the uncertain page (confirmed breaks or ones the user has already verified) and extracts the EPUB tokens between them, capped at 700 tokens around the current proposal (with 30 tokens of non-choosable context on each side). Every EPUB word and image is labelled with its exact token number:

```text
[1418]The [1419]expedition [1420]reached [1421]base [1422]camp [1423]at [1424]dusk.
[1425][IMAGE alt: Map of the northern ridge, file: fig04.jpg]
[1426]Figure [1427]4. [1428]Route [1429]taken [1430]in [1431]October.
```

- **Local PDF context.** Alongside the numbered EPUB window, the prompt includes the end of the previous PDF page, the text (and image placeholders) of the target PDF page, whether it opens with an image, the start of the following PDF page, and the aligner's current proposal and reason.
- **Vision for illustration-only pages.** When the uncertain PDF page has no extractable text at all, Fido also attaches a rendered image of that PDF page so a vision-capable model can match the illustration visually against the EPUB's image placeholders and alt text.
- **Structured JSON answer.** The model returns a single token number inside the allowed range, a confidence level (`high`, `medium`, or `low`), and a one-sentence explanation:

```json
{"token": 1425, "confidence": "high", "reason": "Printed page 42 opens with the map illustration shown as fig04.jpg before Figure 4."}
```

### Guardrails on the AI judge

AI answers are not always reliable. Before any suggestion is accepted, Fido checks it deterministically:

- Replies that are not valid JSON, fall outside the allowed `[lo, hi]` window, or would cross a neighbouring page break are discarded, keeping the aligner's original proposal.
- A valid answer is only promoted to **Confirmed** if the model reports `high` confidence **and** a deterministic sanity check agrees with the PDF page's opening (the chosen EPUB word appears among the PDF page's first three words, or the chosen item is an image for a page that actually has one).
- All other valid answers move the proposed break to the model's suggested position and record the model's reason, but remain marked **Needs review** so a person can verify them.

## Keeping a human in the loop

Because pagination affects citations and classroom navigation, Fido presents all proposed breaks in an interactive review dialog before writing anything to the EPUB.

Each entry shows its printed page label, status, confidence, and plain-language reason (whether from the aligner or the AI judge). Reviewers can filter down to pages that need review, inspect the rendered PDF page alongside the EPUB snippet and live **Book view**, nudge a break forward or backward token by token, search within the bounded window between neighbouring pages, or confirm or skip individual breaks.

Once reviewed, Fido writes standards-compliant EPUB 3 markup:

- Inserts empty `<span role="doc-pagebreak" epub:type="pagebreak" id="pdf-page-N" aria-label="42" title="42"/>` markers at the exact text offsets (including mid-paragraph and mid-word where print hyphenated across a page turn), working from the end of the book backwards so earlier offsets remain intact.
- Marks only numbered pages — unnumbered front or back matter gets no marker, and a numbered blank page gets a bare marker without invented text.
- Rebuilds `<nav epub:type="page-list">` in `nav.xhtml` in strict document order so every inserted marker has a matching navigation entry.
- Updates the OPF package metadata to record the page-break source and declare `pageNavigation` in the accessibility features.

The feature is available both in the Fido desktop app, for interactive side-by-side review, and from the command line, for automated or batch publishing workflows.

## What we've learned so far

Building EPUB page numbering from PDFs reinforced the same lesson we saw in heading repair and image classification: **narrowing the problem with deterministic structure makes AI far more useful**.

A deterministic aligner handles the repetitive, book-length matching cheaply, predictably, and offline. Reserving AI for the three places where heuristics hit real limits — sampling folios to build a page map, reading scans when a text layer is missing, and acting as a bounded judge on the small percentage of ambiguous breaks — keeps cost and latency low while making every decision easy to inspect and verify.

There are still hard cases. Editions that were heavily revised between print and EPUB, multi-column layouts with complex sidebars or footnotes that re-order differently in reflowable HTML, and books with many uncaptioned illustrations still ask more of the human reviewer. That is why the workflow is designed around transparent status flags, side-by-side PDF and EPUB views, and strict guardrails rather than assuming automation will get every page turn right on its own.

---

## Editorial note

This article was drafted with the assistance of Gemini Neon and reviewed and edited by the DAISY team.
