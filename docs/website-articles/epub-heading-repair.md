# Repairing Headings in EPUB 3: How Fido Approaches It

Proper heading markup (`<h1>` to `<h6>`) is one of the foundations of an accessible EPUB 3. Screen reader users and people reading with assistive technology rely on headings to understand how a book is organised and to jump straight to a chapter or section. Without them, navigating a long publication means moving paragraph by paragraph.

Yet many real-world EPUBs arrive with incomplete heading structure. They are rarely broken from top to bottom in the way a raw Word document can be. More often, commercial and publisher EPUBs already have sensible chapter headings (`<h1>` or `<h2>`, linked from the Table of Contents), while subheadings inside chapters are styled visually with CSS classes or inline emphasis — `<p class="subhead1">`, `<div class="sec">`, or `<p><strong>...</strong></p>`.

Adding semantic headings back into an EPUB sounds straightforward until you try it at scale. Changing a `<p>` to an `<h2>` can quietly break the book's visual layout. Asking an AI model to read a whole 400-page book paragraph by paragraph is slow, expensive, and surprisingly inconsistent. And some things that look like headings — epigraphs, pull quotes, figure captions, running headers, or bare page numbers — are not headings at all.

This article shares the approach we have adopted in Fido after experimentation and feedback, available both interactively in the Fido desktop app and via the command-line interface (CLI) for scripted or batch workflows. Like our other tools, it does not rely on AI to solve everything. Most of the heavy lifting is done by CSS inspection, structural heuristics, and deterministic checks, with AI brought in for the specific judgements where rules alone fall short — and a human reviewer still in charge of the final result.

## Why EPUBs need a different strategy from Word documents

Fido already had a heading-analysis engine for Word documents, where existing heading styles are often misused for visual formatting and have to be reconsidered from scratch. When we extended heading repair to EPUB 3, testing on real books quickly showed that starting from scratch was the wrong move.

In most publisher EPUBs, existing `<h1>`–`<h6>` tags are trustworthy structural anchors. Demoting or re-levelling them risks undoing deliberate editorial choices and breaking existing navigation. At the same time, EPUBs carry two rich sources of structural information that Word files often lack:

1. **CSS classes and stylesheets.** Publishers usually style subheadings consistently across a book using named classes (`p.subhead1`, `p.h2`, `div.section-title`).
2. **A Table of Contents (`nav.xhtml`, or `toc.ncx`).** Even when a chapter title was marked up as `<p class="chapter-title">` instead of `<h1>`, the TOC often links directly to it and reveals its depth in the hierarchy.

Our EPUB analyser therefore treats existing semantic headings (including elements with `role="heading"`) as anchors that are never overwritten or demoted during analysis. It walks the book's spine in reading order, tracking the active enclosing heading level for every block. When a subheading style is later discovered inside an `<h1>` chapter, it becomes `<h2>`; the very same style inside an `<h2>` section becomes `<h3>` (capped at `<h6>`). If a book has no existing headings at all, discovered headings start at `<h1>`.

## Reading the book as a browser would (no AI)

Before any AI model is involved, Fido inspects the EPUB's XHTML files in spine order (skipping the navigation document and `<nav>` elements) and resolves how each block actually looks.

In an EPUB, visual styling can come from linked stylesheets, `@import` rules, embedded `<style>` blocks, inline `style` attributes, inherited properties, and reading-system defaults. Fido uses a lightweight CSS cascade resolver (built on `tinycss2` and `soupsieve`) to compute each block's effective font size, weight, italic/caps/small-caps ratios, alignment, colour, and margins, resolving relative units (`em`, `rem`, `%`) consistently against the document's baseline.

Alongside typography, Fido records structural facts: whether a block opens a chapter file, sits inside a table, contains or sits next to an image, or is targeted by a link in `nav.xhtml` (or `toc.ncx`).

At this stage, heuristics also filter out blocks that should never be turned into headings:

- Page break markers (`epub:type="pagebreak"`, `role="doc-pagebreak"`) and classes or IDs associated with page numbers and running headers or footers.
- Standalone bare page numbers inside a chapter (while taking care *not* to exclude a chapter-opening block, such as a novel chapter simply titled `"1"`).
- `<figcaption>`, `<caption>`, and caption-like classes.
- Table cells and long prose paragraphs or styles where most paragraphs end with sentence punctuation.

Blocks linked from the EPUB's Table of Contents are noted as high-confidence candidates at their TOC depth — provided they are short enough to be a heading, so a TOC link pointing at the opening paragraph of a chapter does not accidentally turn prose into an `<h1>`.

## Grouping by CSS style before asking AI

Once the dominant body text style is identified (by total character coverage), Fido groups the remaining short, visually distinct non-heading blocks by their HTML tag, CSS class, and resolved visual look — for example, every `<p class="subhead1">` that renders bold at 14pt.

This grouping step is what makes the approach fast and consistent:

- **Consistency across the book.** Every occurrence of a given subheading style is considered together rather than judged in isolation, avoiding the LLM failure mode where identical subheadings receive different levels in different chapters.
- **Formatting-only fallback.** Heuristics alone can already rank style groups by visual prominence, detect list-like runs of short paragraphs, and spot caption-like styles sitting beside images or tables. If no AI service is configured, Fido can still produce formatting-based proposals.
- **Tiny AI payloads.** Instead of sending the full text of the book to a language model, Fido sends a compact summary of the candidate style groups.

Each candidate group is presented to the model in a single line showing its tag and class, visual description, occurrence count, whether it opens chapter files or appears in the TOC, what enclosing headings it appears under, what formatting heuristics suggest, and up to five representative examples sampled from the start, middle, and end of the book:

```text
G1: p.ch-title (18pt, bold, centred); 14x; opens 14 chapter file(s); in TOC as H1; formatting suggests sub1; e.g. "Chapter 1" / "Chapter 5" / "Chapter 14"
G2: p.subhead1 (13pt, bold); 47x; under H1, H2; formatting suggests sub1; e.g. "Early Influences" / "The Field Study" / "Summary"
G3: p.epigraph (11pt, italic, centred); 9x; under H1; formatting suggests unclear; e.g. "Nothing in life is to be feared..." / ...
```

For each group, the model chooses one classification:

- **`H1`–`H6`** — an explicit absolute heading level, used when a style represents unmarked chapter or part titles.
- **`sub1`, `sub2`, ...** — a relative depth beneath each block's enclosing heading (so `sub1` under `H1` becomes `H2`, and under `H2` becomes `H3`).
- **`body`** — not a heading (epigraphs, captions, pull quotes, attributions, dates, running headers, notes, decorative dividers).
- **`mixed`** — reserved for generic visual styles (such as a plain bold `<p>`) that are genuinely used for *both* headings and non-headings in the same book.

For most books, this takes a single fast AI call. Absolute chapter headings are applied first so they can act as enclosing anchors for any relative subheadings beneath them.

## A targeted second pass — only when needed

Real EPUBs are messy, and sometimes an ebook creator has used plain `<p><strong>...</strong></p>` for both subheadings and speaker names, dialogue cues, or bold lead-ins. Classifying that style as all-heading or all-body would get half of them wrong.

When the model marks a style group as `mixed`, Fido runs a second, item-level pass **only** for the members of those mixed groups. Each candidate is sent with its enclosing heading level, the gap from the previous candidate, and brief snippets of the preceding and following paragraphs so the model can judge it in context.

And if an EPUB has no useful styling distinctions at all — or if the user explicitly asks to analyse by wording rather than formatting — Fido falls back to wording-based analysis while still keeping existing semantic headings intact.

## Deterministic checks before anything is touched

Proposals from heuristics and AI alike are passed through a rule-based checker before reaching the user:

- Hard placement rules are re-enforced (no headings inside tables, page markers, or empty blocks; levels capped at `<h6>`).
- Hierarchical numbering (such as `2.1` appearing at the same level as, or above, `2`) is flagged and its confidence lowered.
- Skipped levels in the resulting outline (for instance, an `<h1>` followed directly by an `<h3>`) are **reported rather than silently renumbered**. Our goal is to reflect the book's structure faithfully and let the editor decide how to handle gaps.

## Changing the tag without breaking the design

One of the quickest ways to lose a publisher's trust in an accessibility tool is to alter how their book looks. In EPUB 3, swapping `<p class="subhead1">` for `<h2>` can change the appearance in three ways: reading-system defaults for `<h2>` kick in, tag-qualified CSS selectors like `p.subhead1` stop matching, or an existing `h2` rule in the book's stylesheet takes over.

To avoid this, Fido snapshots each element's effective visual properties *before* changing its tag — font size, weight, style, alignment, margins, borders, colours, and spacing. Font sizes are kept in relative units (`em`, `%`, `rem`) rather than frozen in pixels, so user font-size scaling in reading systems continues to work properly.

Identical snapshots across the book are deduplicated into compact classes (`fido-h-1`, `fido-h-2`, and so on), written into a single `fido-headings.css` file, registered in the OPF manifest, and linked last in `<head>` of each modified XHTML file. Existing `id`, `lang`/`xml:lang`, `dir`, `epub:type`, inline markup, and original classes are all preserved, and redundant `role="heading"` or `aria-level` attributes are cleaned up once a native heading tag is in place.

## Desktop app and CLI: keeping a human in the loop

Because no combination of heuristics and AI is infallible, the same heading-repair engine is exposed in two ways depending on the workflow:

- **In the Fido desktop app**, proposals are presented in the Headings tool for review rather than applied silently. Each proposed change carries a confidence level and plain-language reasons (such as *bold*, *linked from the EPUB table of contents*, or *AI judgement*), alongside a summary highlighting any skipped levels or numbering mismatches to check. The dialog opens beside a live **Book view** of the EPUB so reviewers can inspect each heading in context — including headings hidden inside pop-up boxes (`display: none` or `visibility: hidden`), which the book view reveals with a dashed outline so they can still be verified.
- **Via the Fido CLI**, the same engine can be run non-interactively in automated or batch publishing pipelines. By default it applies only high-confidence changes, preserves visual styling with `fido-headings.css`, can run in formatting-only mode without calling an AI model, and can optionally rewrite the EPUB Table of Contents up to a chosen depth.

From the desktop tool, reviewers can also:

- Adjust any heading level or demote false positives back to body text.
- Join split headings — consecutive same-level headings such as a chapter number and chapter title in separate elements — into a single heading separated by a space or `<br/>`, so navigation lists show one clean entry.
- Add or strip prefixes and suffixes across headings while preserving inline markup.
- Optionally **rewrite the EPUB Table of Contents** (`nav.xhtml`, and `toc.ncx` if present) from the repaired headings up to a chosen depth (levels 1 to 6). Fido adds `id` attributes only to headings that lack one and leaves other navigation structures such as `page-list` and `landmarks` untouched.

## What we've learned so far

Working through EPUB heading repair reinforced a pattern we have seen across other Fido features: **structured pre-processing does most of the work that makes AI useful**. Resolving the CSS cascade, respecting existing headings and TOC links, and grouping by style turn a noisy, book-length problem into a small, well-framed decision that even modest models handle reliably — and that can be checked and reviewed by a person in minutes.

It still has edges. Books with deeply inconsistent markup, heavily nested layout `<div>`s, or visual-only headings that share the exact styling of body text remain harder and need more human review. That is why the workflow is built around transparent confidence levels, visual preservation, and easy manual correction rather than pretending automation can do the whole job on its own.

---

## Editorial note

This article was drafted with the assistance of Gemini Neon and reviewed and edited by the DAISY team.
