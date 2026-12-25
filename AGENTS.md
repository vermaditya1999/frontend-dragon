# AGENTS.md — instructions and memory for AI agents working on Frontend Dragon

This file is the entry point. Read it first in every session. It tells you which kind of
session you are in, which files to read (and which *not* to), what to produce, and what to
update before you stop. It also carries the project's memory: decisions already made, so
they are not re-litigated.

## The two session types

### A. Content session — writing or revising a chapter

Read, in this order, and nothing else unless a step below says so:

1. `book/context/BOOK-BRIEF.md` — what the book is (≈1,200 words)
2. `book/context/STYLE-BIBLE.md` — how it sounds and is structured (≈1,300 words)
3. `book/context/TONE-SAMPLE.md` — calibration excerpts (≈700 words)
4. `book/context/CHAPTER-SPECS.md` — the entry for the chapter you are writing, plus
   that chapter's file in `book/context/specs/` if the entry names one (read only your
   own chapter's), plus any extra spec the person gives you
5. `book/context/ATLAS-STATE.md` — where Atlas is now (≈700 words)
6. `book/context/CONTINUITY.md` — promises owed to this chapter, models to reuse,
   topics deferred (≈900 words)
7. `book/context/QC-CHECKLIST.md`

Do **not** read earlier chapters in full. If the new chapter builds directly on a specific
section of an earlier one (the continuity ledger will say so), read *that section* of
`book/manuscript/NN-*.md` only. Ask the person if in doubt.

Then:

- Write `book/manuscript/NN-slug.md` following the header convention in
  `production/DESIGN-GUIDELINES.md` §2 (three HTML comments, body starts at `##`).
- Write in parts if the chapter is long; assemble at the end. Prose, not bullets.
- Run the mechanical checks in `QC-CHECKLIST.md` (banned-phrase grep, `make lint`, counts).
- Do the editorial pass honestly. Rewrite what fails.
- **Bookkeeping, mandatory:** update `ATLAS-STATE.md`, append to `CONTINUITY.md`, flip
  the status in `CHAPTER-SPECS.md`. A chapter without these updates is not finished.
- Deliver the Markdown for review *before* building the PDF/site. The person reviews
  content first, then asks for builds.
- Do not touch `production/`.

### B. Design / pipeline session — changing how the book looks or builds

Read:

1. `production/DESIGN-GUIDELINES.md` — the whole design, both targets, and the
   manuscript conventions the build depends on
2. `production/fd/convert.py` (shared), then `fd/pdf.py` or `fd/site.py` as relevant
3. `production/book.css` or `production/site.css` as relevant

Then:

- Build against the fixture: `make fixture-pdf`, `make fixture-site`. Look at the result
  (contact sheets for print; screenshots at desktop and phone width, light and dark, for
  the site). Iterate there.
- Only when the fixture is right, run `make pdf && make site` once and inspect contact
  sheets / screenshots for the real manuscript. Do not read the manuscript's text.
- If you add a manuscript convention (a new device, a new marker), add it to all three
  places: `fd/convert.py`, `DESIGN-GUIDELINES.md` §2, and `production/fixture/01-fixture.md`.
- Do not touch `book/` except to fix a convention violation the lint reports, and say so.

### If you are unsure which session you are in

Ask. Mixing them costs a great deal of context and produces inconsistent results.

## Repository map

See `README.md`. Short version: `book/` is content, `production/` is pipeline,
`out/` is disposable.

## Decisions already made (do not reopen without the person's say-so)

- **One Markdown source, two targets** (PDF via WeasyPrint, static site). The manuscript
  never contains target-specific markup beyond the conventions in DESIGN-GUIDELINES §2.
- **Interactive web features are a layer on the prose, never a requirement.** Every
  chapter must read completely with them removed. The PDF stays viable.
- **No bookmarks, notes, progress, sync, accounts, comments, or search for now.**
- **Content and pipeline are separated** into different sessions with different reading
  lists, because a chapter is ~25k words and must not be loaded to fix a CSS bug.
- **Chapters are written one per session** from the context docs, not from prior prose.
- **Cover art** is `production/assets/cover.jpg` (Aditya's, 2:3). PDF page 1 full-bleed (typographic page follows as half-title); site index hero and sidebar thumbnail. Do not redesign it.
- **Design:** 7 × 10 in trim; Source Serif 4 / Source Sans 3 / JetBrains Mono; one
  oxblood accent `#8a3b2e`; no gradients, no card UI, no icons; the assumption callout is
  the only tinted box in body text. Web mirrors this with light/dark tokens.
- **Code ≤ 80 columns, diagrams ≤ 86 columns, diagrams ≤ ~35 lines.** Enforced by `make lint`.
- **Illustrative numbers** in Atlas (timings, sizes) are internally consistent with the
  dependency structure and may be labelled illustrative; never presented as measured
  field data.
- **Atlas decision numbering continues across chapters.** Next free number is in
  `ATLAS-STATE.md`.
- **Twenty-five chapters, in the order listed in `BOOK-BRIEF.md`** (settled 2026-12-25).
  Identity is its own chapter (13), split out of security. API design (16) stays directly
  after the component chapter (15). The titles "Delivery, Cloud, and Release" and
  "Interfaces for Non-Deterministic Systems" are final.
- **The front matter's five kinds of claim stay five.** Chapter 22 adds its sixth
  (an observation about one model version) inside the chapter only.
- **Out of scope for the whole book:** native and cross-platform application
  frameworks, and using language models to write or review frontend code.
- **One book, in parts** (settled 2026-12-25). Chapter numbers stay continuous; the
  chapters are grouped into named parts in the contents and on the site, and the PDF
  may later be built whole or per part. Not separate volumes. The seven parts are
  listed in `BOOK-BRIEF.md` and appear as `##` headings in the front matter's
  Journey section. The build groups chapters under them from `BOOK["parts"]` in
  `production/fd/convert.py`; a structure change must update all three places.
- **Detailed chapter specs live one per file in `book/context/specs/`.** Each ends
  with a "Decisions" paragraph; treat those as settled for that chapter.

## Planned work (in order)

1. Web interactive layer, step 1: experiment boxes with a "write your prediction" field
   that hides the answer until the reader commits. Convention to add: a marker in the
   manuscript that degrades to nothing in print (proposed: `<!-- lab: ch1-exp-1 -->`).
2. Hosted lab pages for Chapter 1's six experiments (static; no Node required).
3. Two or three interactive SVG diagrams (script timeline; HTTP/1.1 vs HTTP/2 waterfall).
4. Atlas v1 on the site, growing with the chapters.
5. Chapter 2 is written (2026-12-25) and awaits Aditya's review. Next content session:
   Chapter 3 — opening question: *When does your code run?*
6. Optional, not started: a separate PDF per part. (Grouping chapters under the parts in
   the site index, the sidebar, and the PDF contents was done on 2026-12-25.)
6. Font subsetting / WOFF2 for the site (currently ships full OTF/TTF, ~2 MB).

## Memory log

Append dated entries. Keep each to a few lines. This is the project's memory across
machines and sessions.

- **2026-09-29** — Front matter and Chapter 1 written (~24k words) in a single session
  from the full brief. Reviewed and approved by Aditya. PDF pipeline built (WeasyPrint),
  74 pages. First contact-sheet review found: wide diagrams overflowing the measure (fixed
  by redrawing ≤ 86 cols), page-counter reset needing a named page, duplicate heading ids
  across parts breaking the TOC (fixed with per-part id prefixes).
- **2026-09-30** — Decided to add a web target and keep the PDF; interactive features are a
  layer only. Decided to split content and pipeline sessions and to write chapters from
  context docs instead of prior prose. Repo restructured into `book/` + `production/`;
  shared converter extracted; static site target built (per-chapter pages, sidebar,
  on-this-page, light/dark, mobile); fixture manuscript added; context docs written
  (brief, chapter specs, style bible, tone sample, Atlas state, continuity ledger, QC
  checklist).
- **2026-09-30 (later)** — First site review by Aditya: theme toggle was hidden on desktop (fixed: button in sidebar footer + mobile top bar); body/heading contrast too flat, especially dark (fixed: separate `--body` vs `--ink` tokens, h2 700 weight with a 2.5rem accent rule above, h3 700); anchor jumps showed the previous section (scroll-margin 4.5rem → 1.5rem desktop, 4rem mobile); cover art added to PDF and site.
- **2026-09-30 (shell pass)** — Second review: sidebar became a Notion-style hover drawer with a pin (pushes content when pinned); outline fades when idle; mobile top bar hides on scroll-down; mobile brand weight 500; theme toggle moved to a fixed top-right control; homepage simplified to centred cover + tagline + contents on all widths. Gotcha recorded: the shell script runs in `<head>`, so `document.body` must be resolved inside DOMContentLoaded. Next: web interactive layer step 1, then Chapter 2.
- **2026-12-25** — Structure changed at Aditya's request, in two steps the same day; the final state is twenty-four chapters. (1) Delivery, cloud, and release split out of the build chapter, which became Build Systems. (2) Three chapters added: Beyond the DOM (10), API Design and the Server Boundary (15), Interfaces for Non-Deterministic Systems (22). Old → new numbers: 1–9 unchanged; 10→11, 11→12, 12→13, 13→14, 14→16 (build) and 17 (delivery), 15→18, 16→19, 17→20, 18→21, 19→23, 20→24. Seven entries were widened instead of adding chapters: 2 (images, motion), 8 (install, push), 9 (frame budgets, experiment statistics), 11 (crawlers), 12 (privacy), 19 (analytics, experiments), 21 (phones, webviews). Native and cross-platform frameworks declared out of scope in the brief. Updated: chapter specs (Chapters 10, 15, 17, and 22 have detailed draft specs, not yet reviewed, one file each in `book/context/specs/`), book brief, style bible, continuity ledger, Atlas state, README, the front matter's journey section (four new sentences; the build chapter's sentence shortened), and forward references in Chapter 1 (numbers only). The fixture's chapter numbers are placeholder text and were left alone. Open: whether to split identity out of Chapter 12; whether the book ships in volumes.
- **2026-12-25 (specs split, sources checked)** — At Aditya's request the four detailed draft specs moved out of `CHAPTER-SPECS.md` into `book/context/specs/NN-slug.md`, one file per chapter; `CHAPTER-SPECS.md` keeps the short entries and the Chapter 1 exemplar, and each entry names its spec file. Convention from now on: a detailed spec for a chapter goes in `specs/`, and a writing session reads only its own. The sources in all four were then checked against the primary documents (RFC Editor index and RFC texts, IETF datatracker, WHATWG and W3C specifications, MDN browser-compat-data). Every RFC number was correct. Corrections made: in Chapter 10, the decoded-image figure, WebGPU's "device loss", and a failure-story repair that no longer depends on 2D canvas loss events (Safari does not ship them); in Chapter 22, the split-character claim narrowed to a two-byte character. Each spec now ends its sources with a "Verified and not verified" paragraph; what remains unverified is engine, vendor, and model-provider behavior, which needs device tests or dated documentation at writing time.
- **2026-12-25 (open questions settled)** — Aditya answered the thirteen open questions in the four detailed specs, taking the drafted position on every one; each spec's "Open questions" paragraph is now a "Decisions" paragraph. Chapter 10: media stays a section, the GPU gets a model and one example, text editing on a drawn surface stays an exercise. Chapter 15: stays at position 15, graph queries get a comparison only, webhooks and customers' integrations stay a variable. Chapter 17: title kept, signed upload URLs and dangling DNS taught there, cost and geography a short section. Chapter 22: title kept, the sixth kind of claim lives in the chapter only, agent interfaces get a few paragraphs, and models that write code are out of scope for the book (added to the brief). The specs are still drafts: the questions are settled, a full read by Aditya is not done. Still open: whether identity splits out of Chapter 12, and whether the book ships in volumes.
- **2026-12-25 (identity split, parts)** — Two structural questions settled by Aditya. (1) Identity is split out of the security chapter as a new Chapter 13, Identity, Sessions, and Access (opening question: *Are you still signed in?*); the book has twenty-five chapters. Old → new numbers for this step: 1–12 unchanged; 13→14, 14→15, 15→16, 16→17, 17→18, 18→19, 19→20, 20→21, 21→22, 22→23, 23→24, 24→25. Earlier log entries keep the numbers that were current when they were written. The spec files were renamed to match (`16-api-design…`, `18-delivery…`, `23-interfaces…`). Chapter 12 keeps origins, isolation, CSP, CORS, the classic attacks, third-party code, and privacy; tokens, sessions, authorization, and tenant isolation moved to 13, and the boundary tables in the specs for 16 and 18 point there. The front matter gained one sentence for the new chapter and lost three words from Chapter 12's; Chapter 1's four later forward references changed number only. Chapter 13 has a short entry and no detailed spec; its entry is unverified against the OAuth, OpenID Connect, and WebAuthn specifications. (2) The book ships as one book in parts, not volumes. Proposed grouping, awaiting approval: I The Platform (1–3); II Applications (4–8); III Speed and Rendering (9–11); IV Trust and Correctness (12–14); V Interfaces and Delivery (15–18); VI Systems at Scale (19–23); VII Atlas in Production (24–25).
- **2026-12-25 (parts approved)** — Aditya approved the seven parts as proposed: I The Platform (1–3); II Applications (4–8); III Speed and Rendering (9–11); IV Trust and Correctness (12–14); V Interfaces and Delivery (15–18); VI Systems at Scale (19–23); VII Atlas in Production (24–25). Recorded in `BOOK-BRIEF.md` and `CHAPTER-SPECS.md`. In the front matter's Journey section, seven `## Part …` headings were inserted at existing paragraph breaks and one sentence was added to the opening paragraph; no existing sentence was changed. The build does not yet group chapters by part (added to planned work as item 6).
- **2026-12-25 (PDF build fixed)** — `make pdf` failed on Aditya's Mac with `OSError: cannot load library 'libgobject-2.0-0'`: WeasyPrint under the system Python (3.9, `/usr/bin/python3`) could not find Homebrew's Pango, and macOS strips `DYLD_*` variables exported in the shell before that interpreter starts. Fix: `production/fd/pdf.py` now adds `/opt/homebrew/lib` and `/usr/local/lib` to `DYLD_FALLBACK_LIBRARY_PATH` inside the process before importing WeasyPrint (`_expose_homebrew_libs`). `make lint`, `make site`, `make pdf`, and both fixture builds pass; the PDF is 76 pages. Gotcha: `make fixture-site` writes into `out/site/` without clearing it, so rebuild the real site afterwards and delete `out/site/01-fixture.html`.
- **2026-12-25 (site publishing)** — At Aditya's request the site is published with GitHub Pages from a workflow, `.github/workflows/pages.yml`: on every push to `main` it installs the Python requirements, downloads the fonts (cached on the hash of `fetch-fonts.sh`), runs `make lint` and `make site`, and deploys `out/site/`. Pull requests run the build as a check and do not deploy. Public address: https://vermaditya1999.github.io/frontend-dragon/. The site uses only relative links, so it works under the `/frontend-dragon/` path; keep it that way. A lint failure now blocks publishing. The PDF is not built or published by the workflow.
- **2026-12-25 (parts in the build)** — Pipeline change at Aditya's request: chapters are grouped under the book's parts in the site index, the sidebar, and the PDF contents. The parts are data (`BOOK["parts"]` in `fd/convert.py`, chapter-number ranges), not a manuscript convention, so nothing in `book/` changed and the fixture needs no new marker. Label style: small uppercase letterspaced muted sans, no accent, no rule. Parts with no chapters yet are hidden, so today only Part I shows. Checked with a throwaway six-chapter manuscript spanning five parts (site at desktop dark and phone light, PDF contents), then with the fixture and the real manuscript. No part divider pages in the PDF body and no per-part PDFs.
- **2026-12-25 (Chapter 2 written)** — Content session, run overnight at Aditya's request ("write chapter two next, create spec first") without him present. A detailed spec was written first (`book/context/specs/02-layout-typography-and-pixels.md`) and its claims checked against the CSS, HTML, and WICG specifications and MDN browser-compat-data; it ends with the decisions the agent took in his absence, any of which he may reopen: the opening scene and its unbreakable title, the central model ("width goes down, height comes up"), eight experiments, the two Atlas incidents, the engineering decision (how to fit a title of unknown length), Decisions 7–11, and Chapter 3's opening question (*When does your code run?*). The chapter is `book/manuscript/02-layout-typography-and-pixels.md`, about 23,000 words. Every experiment was run in one Chromium-based browser before its result was printed; none was run in Firefox or Safari, and the text says so. Atlas's numbers are illustrative, as before. The draft then had two independent reviews by subagents, one technical against the specifications and one editorial against the style bible, and their findings were applied. `ATLAS-STATE.md`, `CONTINUITY.md`, and `CHAPTER-SPECS.md` are updated. One change to approved prose: Chapter 1's closing section said the sandbox was left to "Chapters 8 and 11"; it now says 8 and 12, which the renumbering had missed. The agent left it uncommitted, because pushing `main` publishes; the same day Aditya chose to publish the draft, so it is live on the site while his review is still owed. `ATLAS-STATE.md` now asks to stay under about 1,000 words, up from 700: two chapters of decisions and incidents did not fit in 700 without dropping the reasons behind Decisions 1–6. Gotcha for the next content session: the site and PDF builds pick up any file in `book/manuscript/`, so a draft chapter is public as soon as it is pushed.
