# Search & Verify Recipes

The credibility of a literature review is the verification, not the prose. This file is the
playbook for finding candidates and confirming each one against a primary source.

## 1. Search (fan-out)

Run several `WebSearch` queries in one batch — vary the angle so blind spots in one query are
covered by another:

- Topic-first: `"<topic>" benchmark paper notable`
- Venue+year: `ICLR 2025 <topic> accepted oral spotlight`
- Named-entity: search the specific names you already suspect (e.g. `SWE-bench WebArena ICLR venue`)
- List pages: `ICLR 2025 orals`, `ICLR 2025 spotlights`, `papers.cool/venue/ICLR.2025`
- For broad candidate sweeps, delegate to an `Explore` / `general-purpose` Agent and keep only the
  structured conclusions.

Collect per candidate: title · claimed venue/year/type · org or first author · one-line
contribution · any links (OpenReview id, arXiv id, GitHub).

## 2. Verify venue + year (the step that prevents the worst error)

A search snippet that says "accepted at ICLR" is a *lead*. Confirm before you assert it. In
priority order, a source counts as verification if it is:

1. **OpenReview forum** — `openreview.net/forum?id=<ID>`. The page header states the venue
   (e.g. "ICLR 2025 Conference"). This is the strongest single proof and also gives the canonical link.
2. **Official virtual page** — `iclr.cc/virtual/<year>/poster/<n>` or `.../oral/<n>` /
   `.../spotlight-posters`. Confirms venue *and* presentation type.
3. **Proceedings** — `proceedings.iclr.cc/paper_files/paper/<year>/...` ("Published as a conference
   paper at ICLR <year>").

Common trap: a paper is on arXiv and also at CVPR/NeurIPS/ACL, not ICLR. arXiv alone never proves
a venue. If only arXiv confirms existence, the venue is **unverified** — do not list it under ICLR.

## 3. Verify presentation type

Only call something Oral / Spotlight / Poster if a list page or the virtual page says so. The
`iclr.cc/virtual` URL path itself encodes it (`/oral/`, `/spotlight-posters/`, `/poster/`). If
unconfirmed, omit the type tag rather than guess.

## 4. Author names

Get full spellings only from a source page (OpenReview, arXiv abstract page). Otherwise write
`First-author et al.` (e.g. `Jimenez et al.`) — and if you are unsure even of the first author,
use the org name. Never invent middle initials or co-author lists.

## 5. Link priority (what to put on each card)

1. **OpenReview** forum URL — primary, because it proves the venue.
2. **arXiv** abstract URL `arxiv.org/abs/<id>` — for the readable preprint. Label it a preprint.
3. **GitHub** — the official code/data repo if one exists and you have seen it.

Only include a link you have actually seen in results. For an entry whose OpenReview id you could
not find, link the official venue search page (`iclr.cc/virtual/<year>/papers.html?search=<name>`)
or arXiv — never a fabricated `forum?id=` URL.

## 6. Honesty footer (always include)

In the doc footer, state plainly:
- Venue/type were checked against OpenReview / official pages.
- arXiv IDs are preprints and may differ from the camera-ready.
- Which entries (if any) could **not** be fully verified, and how they are marked.
- Selection scope: which venues/years were in range, and what was deliberately excluded.

When in doubt, prefer fewer verified entries over a longer list padded with guesses. A reviewer who
finds one fabricated citation distrusts the whole document.
