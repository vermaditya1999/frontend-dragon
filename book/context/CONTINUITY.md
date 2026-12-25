# Continuity Ledger

What earlier chapters have established, promised, and deliberately deferred. **Read
before writing a chapter; append after.** This is how a chapter written in a fresh session
honours the book it belongs to without loading the earlier prose.

*Last updated after: Chapter 2.*

*Renumbered 2026-12-25:* the book now has twenty-five chapters. Delivery was split out
of the build chapter (now 17, Build Systems, and 18, Delivery, Cloud, and Release),
identity was split out of the security chapter (now 12, Security and Trust Boundaries,
and 13, Identity, Sessions, and Access), and three chapters were added: 10, Beyond the
DOM; 16, API Design and the Server Boundary; 23, Interfaces for Non-Deterministic
Systems. The table below, the front matter, and Chapter 1's forward references use the
new numbers; the old-to-new mappings are in the `AGENTS.md` memory log.

## Models and vocabulary already established (reuse; do not re-derive)

- **The five operations:** Predict, Explain, Break, Measure, Design. (Front matter)
- **Five kinds of claim:** specification-defined · standardized API · implementation
  detail · heuristic · teaching simplification. (Front matter, used throughout Ch. 1)
- **Observation / Hypothesis / Evidence / Decision** as debugging discipline. (Front
  matter, Ch. 1 failure story and measurement section)
- **Critical path:** total time is the longest dependency chain through concurrent work,
  not the sum of durations. Restructuring the graph beats shrinking a node. (Ch. 1)
- **"Fast hardware and localhost hide dependency structure."** The same code is a family
  of systems weighted differently per environment. (Ch. 1)
- **The dependency graph of a page load** (Ch. 1, "The Whole Graph"): streaming parser;
  preload scanner; parser-blocking scripts; render-blocking CSS (blocks paint and
  subsequent scripts, not parsing); async/defer/module semantics; DOMContentLoaded vs load;
  the rendering pipeline as a ladder (style → layout → paint → layerize → raster →
  composite; changes enter at different rungs with different costs); input path (compositor
  first, then main thread; hit test; capture/target/bubble; default action; next frame).
- **Browser process model** (browser process, network service, sandboxed renderers, GPU/Viz;
  main thread vs compositor thread), labelled as closest to Chromium.
- **Origin** = scheme + host + port, and the fact that it selects process, cookies, cache
  partition, service worker, and CORS behavior before any packet is sent.
- **"Visible ≠ interactive"** — pixels do not mean ready.
- **"It depends" is the beginning of the analysis** — then list variables.
- **Width goes down, height comes up** (Ch. 2): available inline size is passed from
  container to box; block size is returned from content. Corollaries: percentage heights
  need a *definite* containing block; a size is *extrinsic*, *intrinsic*, or negotiated;
  cycles are forbidden except where containment licenses them (container queries).
- **Three intrinsic measurements** (Ch. 2): min-content, max-content, and fit-content =
  min(max-content, max(min-content, available)). Floats, absolutely positioned boxes,
  inline-blocks, and flex items start from these, not from the width equation.
- **The automatic minimum** (Ch. 2): flex and grid items default to `min-width: auto`,
  their min-content size, unless they are scroll containers. `min-width: 0` lets the
  box shrink; `overflow-wrap: anywhere` lets the text shrink; they are different fixes.
- **Three "contexts" that are not one thing** (Ch. 2): containing block (what
  percentages and offsets resolve against), formatting context (what lays the box out),
  stacking context (what orders its painting). Scroll container as a fourth role.
- **"A swap is a layout"** (Ch. 2): a font arriving changes every measurement made with
  its fallback. Layout stability needs the final size known before the content arrives
  (fonts: metric-adjusted fallback; images: `width`/`height`; late content: reserved box).
- **Layout as work** (Ch. 2): dirty bits; a read after a write forces synchronous layout;
  interleaved read/write in a loop is quadratic; containment bounds how far a change
  spreads; `content-visibility` skips the contents of off-screen boxes.
- **The pipeline ladder applied to motion** (Ch. 2): layout properties → every frame on
  the main thread; paint properties → repaint; `transform`/`opacity` on a layer →
  compositor alone, which is why they survive a busy main thread.
- **"A warm cache hides time the way localhost hides distance."** (Ch. 2 failure story)
- **"The score measures how much moved, not how much it mattered."** (Ch. 2; a 0.08 shift
  that was "good" and caused a wrong tap.)
- **Frontend dragon** as the name for the engineer with systems judgment (front matter).

## Terms defined (first use), so later chapters need not re-define

origin · recursive resolver · TTL · Happy Eyeballs (mentioned) · head-of-line blocking ·
SNI / ECH (mentioned) · 0-RTT · Alt-Svc (mentioned) · conditional request / ETag / 304 ·
heuristic freshness · cache partitioning by top-level site · 103 Early Hints · preload
scanner · parser-blocking / render-blocking · `fetchpriority` · `rel=preload` /
`preconnect` / `dns-prefetch` · Speculation Rules / prerender (mentioned) · tokenizer /
tree builder · display list · layer / compositor · raster tiles · hit testing · input
delay / processing time / presentation delay · INP (mentioned) · Navigation/Resource/Paint/
Event Timing (introduced, not exhaustively) · LCP / FCP (mentioned) · hydration (mentioned
in the decision section) · service worker (as a complication to navigation only).

Ch. 2: containing block · content/padding/border/margin box ·
`box-sizing` · inline / block axis · extrinsic / intrinsic / definite / indefinite ·
min-content / max-content / fit-content (shrink-to-fit) · where a line may break ·
`overflow-wrap: anywhere` vs `break-word` · formatting context (block, inline,
flex, grid) · block formatting context / `flow-root` · margin collapsing · line box /
strut / baseline / `line-height` · flex base size, grow, shrink (scaled by base size),
automatic minimum · `fr` and `minmax(0, 1fr)` · scroll container · `overflow: clip` ·
`scrollbar-gutter` · large / small / dynamic viewport units · stacking context · shaping,
glyph, ligature, font fallback per character · ascent / descent / line gap · block / swap /
failure periods and the five `font-display` values · `size-adjust` and metric overrides ·
variable fonts, `tabular-nums` (mentioned) · replaced element, natural size,
`aspect-ratio`, `object-fit` · `srcset` / `sizes` (mechanism only) ·
`loading="lazy"`, `decoding="async"` · layout shift score (impact × distance fraction) ·
(the CLS metric is not named; aggregation is left to Ch. 9) · scroll anchoring · forced synchronous layout /
layout thrashing · containment (`contain`), `content-visibility`, `contain-intrinsic-size`
· container queries, `container-type` · CSS pixel / reference pixel / device pixel ratio ·
layout units of 1/64 px (Chromium) · paint order · compositing reasons, layer explosion,
`will-change` · scroll-linked work on the compositor, passive listeners · transitions,
CSS animations, Web Animations (timeline / animation / effect) · FLIP · view transitions
(same-document, cross-document mentioned) · scroll-driven animations ·
`prefers-reduced-motion` · LayoutNG constraint space / fragment (implementation detail).

## Promises made to later chapters (must be honoured)

| Promised in | Promise | Owed by |
|---|---|---|
| Ch. 1 close | Opening question "How wide is a `<div>`?"; deep treatment of layout, formatting contexts, fonts and `font-display`, layout shift, `contain` / `content-visibility`, layer heuristics, compositor-driven scrolling | Ch. 2 — **kept** |
| Ch. 1 | The event loop, rendering opportunity, "single-threaded is incomplete", workers | Ch. 3 |
| Ch. 1 | Event dispatch, default actions, forms, focus in depth | Ch. 5 |
| Ch. 1 | Modules, module graphs, CORS fetching of modules, bundling | Ch. 17 |
| Ch. 1 | Deploy warming of CDN edges (Decision 2) | Ch. 18 |
| Ch. 1 | Caching as consistency ("is this consistent with what the user just did"); redesign of data fetching; Decisions 3 and 6 revisited | Ch. 7 |
| Ch. 1 | Service workers, Cache Storage, offline architecture | Ch. 8 |
| Ch. 1 | Rigorous measurement: Performance Timeline APIs in detail, INP, percentiles, "measure ten thousand loads and believe the result" | Ch. 9 |
| Ch. 1 | Where computation should happen; SSR/streaming/hydration; Decision 1 revisited when routes multiply and a public status page appears; check the "What Would Change Your Mind" list against reality | Ch. 11 |
| Ch. 1 | Certificates, `Sec-Fetch-*`, sandboxing and site isolation as threat model, third-party script trust | Ch. 12 |
| Ch. 1 | Collecting timing data from real users | Ch. 20 |
| Ch. 1 | Atlas's informal decisions become proper decision records | Ch. 21 |
| Ch. 1 | Device and browser diversity, constrained hardware, bad networks | Ch. 22 |
| Ch. 2 close | Opening question "When does your code run?"; what a task and a frame are; when layout, paint, and observer callbacks run relative to script; what the main thread is busy with and in what order | Ch. 3 |
| Ch. 2 | Focus, screen readers, reading order vs visual order (`order`, grid placement), accessible truncation | Ch. 5 |
| Ch. 2 | How much data the list should fetch (2,000 incidents to show a dozen); Decision 10 revisited | Ch. 7 |
| Ch. 2 | Measuring more than once: CLS aggregation and percentiles, field vs lab, what an animation costs on the target device, frame budgets; Decisions 10 and 11 revisited | Ch. 9 |
| Ch. 2 | Not creating elements that are not on screen: virtualization, and what it takes from find-in-page and accessibility; fixed row height (Decision 7) as its precondition | Ch. 9 / 10 |
| Ch. 2 | Cascade, layers, tokens, theming, component styling architecture (only layout mechanics were treated) | Ch. 15 |
| Ch. 2 | The API should deliver titles as structured fields; image dimensions as part of the contract; Decisions 7 and 9 revisited | Ch. 16 |
| Ch. 2 | Collecting layout-shift and font-timing data from real users | Ch. 20 |
| Ch. 2 | Text in other scripts and directions, text expansion under translation, user text size and zoom, fonts beyond a Latin subset; Decision 8 revisited | Ch. 22 |

## Deliberately deferred (do not steal)

Ch. 1 mentioned but did not treat: the event loop; CSS layout; cache consistency;
service-worker architecture; the threat model; statistics of measurement; SSR mechanics.
Each later chapter should likewise name what it leaves for others.

Ch. 2 mentioned but did not treat: what a task, a frame, and a rendering opportunity are
(Ch. 3); focus, accessibility of truncated and reordered content (Ch. 5); how much data
to fetch (Ch. 7); CLS as a field metric, percentiles, frame budgets, the cost of
animation, virtualization (Ch. 9, 10); canvas and drawn text (Ch. 10); the cascade,
tokens, and styling architecture (Ch. 15); API contracts (Ch. 16); bidirectional text, vertical writing, expansion under
translation, zoom (Ch. 22). Table layout, floats as a layout tool, multi-column, print
and paged media, subgrid, and anchor positioning were left out on purpose; grid placement
and alignment got a paragraph, not a treatment.

## Running motifs to keep alive

- Atlas's recurring question: *What assumption did Atlas make that is no longer true?*
- Each chapter ends by looking down one layer and forward to the next chapter's innocent-
  sounding question.
- The reader keeps a list of assumptions discovered to be false (front matter suggests it).

## Per-chapter log

### Chapter 1 — The Browser as a System (written 2026-09-29)
~20,000 words. Sections: The Question · The Naive Model · Breaking the Model · First
Principles, Part One: From Name to Bytes · An Interlude on Latency, Sums, and Critical
Paths · Inside the Platform · First Principles, Part Two: From Bytes to a Tree · Part
Three: From Tree to Pixels · Part Four: From Input to the Next Frame · The Whole Graph ·
Experiments (6) · Atlas: The First Load · A Failure Story · Measurement: Observations and
Theories · An Engineering Decision · What Would Change Your Mind? · Atlas: Decisions So
Far · The Layer Beneath · Exercises (24) · Further Exploration.
Assumptions surfaced: DNS on every request; connection is a fixed cost; requests run
sequentially; downloaded JS executes immediately; rendering happens once; pixels mean
ready; the URL is an address (it is a small program); all users start on the developer's
network.

### Chapter 2 — Layout, Typography, and Pixels (written 2026-12-25; awaiting review)
~23,000 words. Sections: The Question · The Naive Model · Breaking the Model · First
Principles, Part One: Width Down, Height Up · Part Two: What Content Wants · Part Three:
Formatting Contexts · Part Four: Sharing Out Space · Part Five: When It Does Not Fit ·
Part Six: Text, Fonts, and Time · Part Seven: Late Arrivals · Layout as Work · From
Boxes to Pixels · Inside the Platform · Experiments (8) · Atlas: Real Content Arrives · A
Failure Story · Measurement: Observations and Theories · An Engineering Decision · What
Would Change Your Mind? · Atlas: Decisions So Far (7–11) · The Layer Beneath · Exercises
(25) · Further Exploration.
The scene: 03:12, a 360 px phone, a row 108 px wider than the screen because of the title
`java.sql.SQLTransientConnectionException: HikariPool-1 - Connection is not available`.
Assumptions surfaced: the size of a box is a property of the box; content is the length
of test data; text has one size from the start; an image knows its size; layout happens
once; our cache is the user's cache.
Experiments were run in one Chromium-based browser on a laptop (results quoted as "on our
machine"); they were not run in Firefox or Safari. The lab server from Chapter 1 gains two
MIME types (`.svg`, `.woff2`).
Engineering decision: fitting a title of unknown length (truncate one line · wrap · clamp
· measure in script); Atlas clamps to two lines, and says the better repair is in the API.
Closing question for Chapter 3: *When does your code run?*
