# literature-review

**English** · [中文说明](README.zh.md)

A [Claude Code](https://claude.com/claude-code) **skill** that turns a research topic into a rigorous, document-style HTML literature review.

Ships in two editions that are feature-identical: `en/` (English triggers, English scaffold labels) and `zh/` (Chinese triggers, Chinese scaffold labels, CJK-tuned typography). Install whichever matches how you write; either one still produces a review in whatever language you ask in.

### ▶ [**View the live demo report**](https://raw.githack.com/gaojie058/literature-review-skill/main/examples/iclr_benchmarks.html) &nbsp;·&nbsp; a survey of ICLR 2024–2026 benchmark papers

[![Scrolling preview of the generated ICLR benchmark survey](docs/preview.gif)](https://raw.githack.com/gaojie058/literature-review-skill/main/examples/iclr_benchmarks.html)

<sub>↑ Click the preview to open the full interactive report ([`examples/iclr_benchmarks.html`](examples/iclr_benchmarks.html)). It shows the full layout: title block, sticky TOC, quick-look three-line table, a "Field trends" section (pure-CSS bar chart + by-year/by-type stat strip + trend summary), per-paper cards with a live "My notes" comment box (auto-saved to `localStorage`, exportable as Markdown), and a sources-and-notes footer.</sub>

---

Given a topic (or a venue + recent years), the skill fans out web searches for papers, **verifies each paper's venue and year against a primary source** (OpenReview / the official conference page), and renders a clean single-page HTML document: sticky table of contents, a quick-look table, an optional statistics bar chart with a trend summary, and one card per paper with venue/Oral-Spotlight-Poster tags and OpenReview / arXiv / GitHub links.

The whole point of the skill is **traceability**: every entry is checked, anything uncertain is flagged rather than guessed, and the footer carries an honesty note.

## What it produces

- **Document-style, self-contained HTML** — inline CSS, no external dependencies, print-friendly, responsive.
- **Nature-flavored design** — Helvetica sans for headings/UI, Georgia serif for body prose; black/white with a single blue accent; three-line tables.
- **Verified entries** — venue + presentation type checked against OpenReview or `iclr.cc` / `neurips.cc`; primary links captured.
- **An optional statistics section** — a pure-CSS bar chart of counts by direction plus a stat strip, and a 3–4 bullet summary of where the field is moving.
- **An optional per-card comment box** — a "My notes" panel beside every paper that auto-saves to `localStorage` (survives reloads) and exports all your notes as Markdown, so you can record your own thoughts while reading.

## Install

Clone the repo, then copy the edition you want into your Claude Code skills directory:

```bash
git clone https://github.com/gaojie058/literature-review-skill.git
cd literature-review-skill

# English edition
cp -r en ~/.claude/skills/literature-review

# Chinese edition (中文版), installable alongside the English one
cp -r zh ~/.claude/skills/literature-review-zh
```

The two skills declare different `name` fields (`literature-review` and `literature-review-zh`), so installing both is fine; Claude picks whichever the trigger phrases match.

Then in Claude Code just ask for a literature review, e.g.:

> Find me agent benchmark papers from the last two NeurIPS conferences and organize them into an HTML document.

> Survey the major retrieval-augmented generation benchmarks from the last two years as a document.

Claude will load the skill automatically (it triggers on phrases like *literature review*, *survey of papers*, *related work writeup*, *organize recent papers from a given conference*, *turn these papers into an HTML document*). You can also restyle or extend an existing review with it.

## Repository layout

```
en/                             # English edition of the skill
  SKILL.md                      # skill definition: triggers, workflow, rigor principles
  references/
    template.html               # the HTML design skeleton (style tokens + components)
    search-and-verify.md        # search query patterns + venue/year verification recipes
zh/                             # 中文版, same structure, Chinese labels + CJK typography
  SKILL.md
  references/
    template.html
    search-and-verify.md
examples/
  iclr_benchmarks.html          # a finished example review
docs/
  preview.gif                   # scrolling preview used in this README
```

The two editions are kept in sync by hand: a change to the template, the verification playbook, or the workflow should land in both `en/` and `zh/`.

## How it works (skill workflow)

1. **Scope** — topic, venues/years, grouping (by year or by theme), size, language.
2. **Research** — parallel web searches; collect candidates with claimed venue/year/type and links.
3. **Verify** — confirm venue + year against OpenReview / official pages; capture stable primary links; flag anything that cannot be verified.
4. **Compose** — fill the template: title block → TOC → quick-look table → field trends → per-year/theme cards → honesty footer.
5. **Deliver** — save and open the HTML; state verified-vs-unverified, scope, and that arXiv IDs are preprints.

See [`en/SKILL.md`](en/SKILL.md) for the full instructions and [`en/references/search-and-verify.md`](en/references/search-and-verify.md) for the verification playbook. The Chinese equivalents are [`zh/SKILL.md`](zh/SKILL.md) and [`zh/references/search-and-verify.md`](zh/references/search-and-verify.md).

## License

MIT — see [`LICENSE`](LICENSE).

---

*Built with Claude Code.*
