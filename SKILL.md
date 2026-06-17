---
name: literature-review
description: "Research a topic and produce a rigorous, document-style HTML literature review — web-search for papers across venues/years, verify each paper's venue and year against a primary source, then render a clean single-page HTML doc (sticky TOC, quick-look table, per-paper cards with venue/Oral-Spotlight-Poster tags, OpenReview/arXiv/GitHub links). Use when the user asks to survey / collect / summarize papers on a topic and wants a formatted document. Trigger phrases: literature review, lit review, survey of papers, find papers/benchmarks on a topic and organize them into a document, turn these papers into a web page / HTML document, paper survey, related work writeup, organize recent papers from a given conference. Also use to restyle or extend an existing review doc (add entries, change to Nature/journal styling, group by theme vs year)."
---

# Literature Review

Turn a research topic into a **rigorous, document-style single-page HTML literature review**. The deliverable looks like a clean journal/brief: title block, sticky table of contents, a quick-look table, and one card per paper with venue tag, one-paragraph summary, and primary-source links.

The non-negotiable value of this skill is **traceability**: every entry's venue and year is verified against a primary source (OpenReview / official conference page), and anything uncertain is flagged rather than guessed.

## When to use
- User asks to find / collect / survey / summarize papers on a topic and wants a formatted document (HTML).
- User names a venue + recent years ("ICLR benchmark papers from the last few years").
- User wants to restyle, extend, or regroup an existing review doc.

## Core principles (read before doing)
1. **Never fabricate a citation.** Do not invent paper titles, author names, venues, years, arXiv IDs, or links. If you cannot verify something, say so in the doc's footer and link to a search page instead of a fake URL.
2. **Verify venue + year against a primary source.** A web-search snippet claiming "accepted at X" is a lead, not proof. Confirm via the paper's OpenReview forum, the official `iclr.cc` / `neurips.cc` virtual page, or the proceedings. Misattributing a venue (e.g. listing a CVPR paper as ICLR) is the most common and most damaging error — guard against it explicitly.
3. **Verify the presentation type** (Oral / Spotlight / Poster) when you claim it — these come from the official virtual page, not from vibes.
4. **Author names are easy to get wrong.** Only assert full author spellings you have seen on a source page; otherwise use "First-author et al." and note it.
5. **Scope honestly.** Prefer fewer, fully-verified entries over a padded list with guesses. State the selection criteria and what was excluded.
6. **Content is the user's.** When restyling, preserve all existing content verbatim and change only the design — do not silently drop or reword entries.

## Workflow

### 1. Scope the review
Pin down, asking the user only if genuinely ambiguous:
- **Topic / subfield** (e.g. "LLM agent benchmarks").
- **Venues + years** (e.g. ICLR 2024–2025), or "any top venue".
- **Grouping**: by year, or by theme/category.
- **Size**: a focused set (~8–15) vs exhaustive.
- **Language** of the prose (match the user; default to theirs).

### 2. Research (fan-out search)
- Run several `WebSearch` queries in parallel: by topic, by venue+year, by well-known names in the area, by "Oral/Spotlight" lists.
- For breadth across many candidates, delegate to the `Explore` or `general-purpose` Agent so you keep the conclusions, not the raw dumps.
- Collect candidates with: title, claimed venue/year/type, org/first author, one-line contribution, and any links (OpenReview id, arXiv id, GitHub).

### 3. Verify (the rigor step) — see `references/search-and-verify.md`
For each candidate that will appear in the doc:
- Confirm **venue + year** via OpenReview forum or the official conference virtual page.
- Confirm **presentation type** if you state it.
- Capture a stable primary link: prefer the **OpenReview forum** URL (proves the venue), plus arXiv and the official code repo when present.
- If venue can't be confirmed, either drop the entry or include it under a clearly-labeled "unverified" note — never present a guess as fact.

### 4. Compose the HTML — see `references/template.html`
- Copy the `<style>` block from `references/template.html` as the design skeleton (Nature-flavored: Helvetica sans headings + Georgia serif body, black/white with Nature-blue links, three-line tables, restrained Oral/Spotlight/Poster tag colors).
- Fill the components: title block → sticky TOC → quick-look table → **Field trends** (optional) → year/theme sections → one card per paper → footer with sources & honesty note.
- Per card: title, org/first-author, tags (type + category), one-paragraph summary written for a reader outside the subfield, and the verified links.
- **Field trends section** (recommended for >~8 entries): a pure-CSS bar chart of counts by direction, a stat-strip of counts by year and by presentation type, and a 3–4 bullet prose summary of where the field is moving (cite specific benchmarks). Bar width = `count / maxCount * ~88%`. Every number must match the cards — recount after any add/remove, and reconcile the entry-count in the title block. No external chart libraries; keep it self-contained.
- **Language**: write all prose and the scaffold labels (Contents / Introduction / Quick-look table / Field trends / Sources) in the user's language, and set `<html lang>` to match. Default to the language the user is writing in.
- **Per-card comment box** (optional; include when the user wants to record their own thoughts per paper): the template ships a self-contained `<script>` + `<button id="note-export">` that injects a "My notes" textarea to the right of every `.card[id]`, auto-saves each note to `localStorage` (keyed by card id, so notes survive reloads and added entries), and exports all non-empty notes as a Markdown download. No external deps. Translate the UI strings to the doc's language, and tell the user notes live in that one browser — use Export to keep them portable. Keep the card layout flex-based so the note panel sits beside the content and collapses below it on narrow screens.
- Keep it self-contained (inline CSS, no external deps), print-friendly, and responsive (TOC collapses on narrow screens).

### 5. Deliver
- Save to the working directory (default `literature_review.html`, or a topic slug like `iclr_benchmarks.html`).
- `open` it in the browser.
- In the footer, state: integrity note (verified vs unverified), selection scope, and that arXiv IDs are preprints that may differ from the camera-ready.

## Restyle / extend mode
- **Restyle**: preserve every existing entry's text exactly; change only CSS tokens (fonts, colors, table style). Confirm the target look (e.g. "Nature", "Science", "plain document") if unstated.
- **Extend**: research + verify the new entries with the same rigor, then append cards and add their TOC + table rows.
- **Regroup**: switch between by-year and by-theme without altering entry content.

## Files
- `references/template.html` — full `<style>` design tokens + component HTML examples (title block, sticky TOC, quick-look three-line table, pure-CSS bar chart + stat-strip for the Field-trends section, paper card, tags, footer), plus an **optional per-card comment box** (`<script>` + export button at the end of `<body>`, with matching `.card-note` CSS). The visual skeleton for every review.
- `references/search-and-verify.md` — concrete recipes: search query patterns, how to confirm venue/year/type from OpenReview & official pages, link-priority order, and the honesty-footer template.
