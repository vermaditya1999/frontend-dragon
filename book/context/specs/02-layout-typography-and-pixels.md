# Detailed spec: Chapter 2, Layout, Typography, and Pixels

*Draft of 2026-12-25, written by the agent at Aditya's request ("create spec first") and
not yet reviewed by him. Written at the level of the Chapter 1 exemplar in
`../CHAPTER-SPECS.md`. Sources checked 2026-12-25; the open questions were settled by the
agent in Aditya's absence and are listed at the end so that he can reopen any of them.*

**Why the chapter exists:** CSS is the part of the platform a frontend engineer uses most
and models least. Most engineers know properties and remember fixes (`min-width: 0`,
`overflow: hidden`, `height: 100%` "does not work"), and cannot say why the fix works. The
bugs that follow are the ones that reach production: a row wider than the phone, text that
jumps when a font arrives, a tap that lands on the wrong row, a sticky header that does not
stick, a dialog positioned against a card, an animation that stutters. They are
consequences of a small number of mechanisms, and the chapter's job is to replace the
remembered fixes with those mechanisms.

**Scope rule:** how the browser decides the size and position of every box, how boxes
become pixels, and what happens when either changes over time. CSS as an algorithm with
inputs, not a catalogue of properties. Out of scope: the cascade and selector matching
beyond what Chapter 1 said, CSS architecture and naming, design tokens, print, and any
library. Writing modes and bidirectional text are named so that "inline axis" and "block
axis" are honest words, and then left to Chapter 22.

**Opening question (promised by Chapter 1):** *How wide is a `<div>`?* Do not answer with
a rule. The reader's answer is "as wide as its parent". Show that the width is the outcome
of a negotiation between what the container offers and what the content demands, that
neither is known when the stylesheet is written, and that the answer also changes with
time, because fonts and images arrive after layout has already run.

**The scene:** 03:12. A responder opens Atlas on a phone. The incident's title was
written by a monitoring system, not a person:
`java.sql.SQLTransientConnectionException: HikariPool-1 - Connection is not available`.
The row is wider than the screen, the time is off the right edge, and the page scrolls
sideways. (A hostname would not do for the scene: lines may break after its hyphens.) Every title in the team's test data was three words long. Hold the explanation
back until the naive model has been stated.

**Naive model (respect it):** the box model. A block is as wide as its parent and as tall
as its content; width, padding, border, and margin add up; inline content flows like text;
flex and grid arrange children in rows and columns. It is a good model: it is an accurate
description of block layout in normal flow, which is most of most pages.

**Break the model (each one reproducible on localhost):** the same `<div>` is a different
width as a flex item, a float, an absolutely positioned box, and a grid item, with no
`width` declared in any of them; a flex item refuses to become narrower than its longest
word and pushes its siblings out of the container; `width: 100%` plus padding overflows;
`height: 100%` does nothing inside a parent whose height is `auto`, and still does nothing
when the parent has only a `min-height`; a `<div>` wrapping an image is a few pixels taller
than the image; a `position: fixed` element inside a transformed ancestor is positioned
against the ancestor, not the viewport; `100vw` is wider than the page whenever a classic
scrollbar is showing; a `position: sticky` header stops sticking when an ancestor gets
`overflow: hidden`; a paragraph changes width and height three seconds after it was laid
out, because a font arrived; `offsetWidth` says 100 and `getBoundingClientRect()` says
99.66.

**Model to develop, covering at least:**

*Width goes down, height comes up.* The box tree and the containing block. Block layout
in normal flow as an equation (CSS 2 §10.3.3: margins, borders, padding, and width sum to
the containing block's width), and which term gives way when it is over-constrained.
Height as the sum of content. Why the two axes are asymmetric: a document has a known
width and an unknown length. Percentages, and why a percentage height against an `auto`
height is a cycle the specification breaks by ignoring the percentage. State this as the
chapter's central model; every later section is a place where one direction leaks into
the other.

*What content wants: intrinsic sizes.* Min-content, max-content, and fit-content
(shrink-to-fit) as `min(max-content, max(min-content, available))`. Which boxes use them:
floats, absolutely positioned boxes, inline-blocks, flex items, grid tracks, tables. What
determines the min-content width of text, and the difference between
`overflow-wrap: anywhere` and `break-word`. The cost: an intrinsic size is found by laying
content out, so asking for it is asking for layout.

*Formatting contexts.* Block, inline, flex, and grid as different algorithms behind one
contract (constraints in, a size out). What it means to establish a new block formatting
context; margin collapsing; `display: flow-root`. The inline formatting context: line
boxes, the strut, baselines, `line-height`, and the gap under an image.

*Flex and grid as distribution.* Flex base size, free space, grow and shrink (shrink
weighted by base size), clamping, and the automatic minimum size that explains the scene.
Grid tracks, `fr`, and why `1fr` means `minmax(auto, 1fr)`. One cause, two layouts: a
flexible item will not go below its content unless told that it may.

*When it does not fit.* Overflow as a fact about content, not about the box. Ink overflow
against scrollable overflow; scroll containers; why `hidden` is one and `clip` is not; the
coupling of `overflow-x` and `overflow-y`; sticky positioning and the nearest scroll
container; viewport units, scrollbars, and the small, large, and dynamic viewports.

*Where a box is.* Positioned layout and its containing block; what makes an element a
containing block for fixed descendants (transforms, filters, containment, `will-change`).
Stacking contexts and why `z-index` is local. Three different things all called
"context", and the properties that create more than one of them at once.

*Text.* Characters to glyphs (shaping), per-character font fallback, line breaking, font
metrics, and `line-height: normal` as a property of the font. Why text is the least
predictable content on a page. `text-wrap: balance`; truncation and line clamping.

*Fonts over time.* A font is requested when layout finds text that needs it, not when the
stylesheet is parsed. The block, swap, and failure periods and the four `font-display`
policies. A swap is a relayout. Metric-compatible fallbacks: `size-adjust`,
`ascent-override`, `descent-override`, `line-gap-override`, with the arithmetic.

*Replaced elements and images.* Natural dimensions and ratio; the `width` and `height`
attributes as an aspect-ratio hint that reserves space before any bytes arrive;
`object-fit`; `srcset` and `sizes` as a prediction of layout made before layout exists,
because the preload scanner (Ch. 1) chooses the file; lazy loading as the opposite trade;
formats and decoding in a paragraph each.

*Layout as work.* Invalidation and dirty subtrees; forced synchronous layout and why
interleaving reads and writes is quadratic; containment; `content-visibility: auto` with
`contain-intrinsic-size`; container queries as the one cycle the platform permits, and
the containment they demand as its price. This answers the front matter's "cheap and
catastrophically expensive".

*Stability.* Layout shift: what counts, how it is scored (impact fraction times distance
fraction), what causes it. Scroll anchoring as the browser's own mitigation and the cases
it declines, including a scroll offset of zero. Reserving space as the general repair.

*From boxes to pixels.* Paint order; layers and why they exist; the memory arithmetic of
a layer; CSS pixels, device pixels, fractional layout and snapping; raster tiles;
scrolling on the compositor and what drags it back to the main thread.

*Motion as a consumer of the pipeline.* Which properties can animate without the main
thread. Transitions and CSS animations as front ends to the Web Animations model
(timeline, animation, effect). Why animating to `height: auto` is hard. The
first-last-invert-play technique, and view transitions as the platform's version of it.
Scroll-driven animations as a timeline that is not time. Reduced motion.

**Depth priority:** sizing (the first four items), fonts over time, layout as work,
stability, and boxes to pixels carry the chapter. Overflow, positioning, and images are
tighter. Motion is one section. If the chapter passes 24,000 words, cut scroll-driven
animation to a paragraph first, then image formats.

**Must clearly distinguish:** specified, computed, and used values; the containing block
and the parent; a box and its content; intrinsic and extrinsic sizes; a scroll container
and a clip; formatting context, stacking context, and containing block; a layout shift and
a repaint; a layer and a stacking context; a CSS pixel and a device pixel; a character and
a glyph; invisible text and fallback text. Specification-defined behavior (sizing,
`font-display` periods, shift scoring) against implementation details (how Blink, WebKit,
and Gecko organize layout; subpixel units) against heuristics (which elements get layers;
the lengths of the font periods, which the specification only recommends).

**Boundaries with neighbouring chapters (do not steal, do not re-derive):**

| Topic | This chapter owns | Lives elsewhere |
|---|---|---|
| Pipeline | Each rung in depth: layout, paint, layers, compositing | The ladder itself, Ch. 1 (reuse) |
| Frames | That layout and paint run before a frame | The event loop and the rendering opportunity, Ch. 3 |
| Observers | `ResizeObserver` as a way to read size without forcing layout | Its timing in the loop, Ch. 3 |
| Focus, dialogs | The top layer as an escape from stacking | Dialogs, focus, semantics, Ch. 5 |
| Measurement | The APIs and one-run observations | Percentiles, method, INP, cost of motion, Ch. 9 |
| Long lists | `content-visibility` | Virtualization, leaving the DOM, Ch. 10 |
| Images | Images in layout; source selection | Decoded memory, canvas, media, Ch. 10; delivery, Ch. 18 |
| Components | Container queries as a mechanism | Component and design-system APIs, Ch. 15 |
| Field data | The Layout Instability API | Collecting it from real users, Ch. 20 |
| Scripts, locales | Inline and block axes named | Bidirectional text, scripts, text expansion, Ch. 22 |

**Experiments (eight; localhost only; predict before revealing; each was run while
drafting, see the end):**

1. *One element, six parents.* The same `<div>` with no width in a block, a flex row, a
   float, an absolutely positioned box, an inline-block, and a grid. Predict six widths.
2. *The item that will not shrink.* A flex row with a long unbroken string. Predict
   whether the container overflows; add `min-width: 0`; repeat in a grid with `1fr` and
   `minmax(0, 1fr)`.
3. *A percentage of nothing.* `height: 100%` in an auto-height parent, a fixed-height
   parent, and a parent with only `min-height`.
4. *The gap under the image.* Measure it; change the parent's font size and line height;
   remove it two ways.
5. *The font that arrives late.* A delayed font under each `font-display` value: when
   text appears, when it changes width, and when the request starts.
6. *Reading layout in a loop.* Interleaved reads and writes against batched ones.
7. *Watching things move.* A late image with and without dimensions under a
   `layout-shift` observer (Chromium only); the same insertion at scroll offset zero and
   after scrolling.
8. *Two animations and a busy main thread.* `transform` against `margin-left` during a
   two-second block.

**Atlas:** real content arrives. (a) The row that would not shrink: reproduce the scene,
find the overflow by comparing `scrollWidth` with `clientWidth`, derive the cause from the
flex algorithm, repair it. (b) Screenshots: responders attach images of unknown size to an
incident, so the interface cannot reserve space; the repair is a change to the API, which
must carry dimensions. (c) Two thousand rows: the list is no longer small; measure layout,
apply `content-visibility: auto`, measure again, and name what it does not solve.

**Failure story (investigated, not announced):** a responder twice opens the incident
next to the one they aimed at, and once changes the status of the wrong incident. First
hypothesis: a slip of the finger. Second: the list re-sorted. Neither survives. The cause
is two defensible decisions meeting: titles were allowed to wrap (this chapter), and fonts
were made non-blocking with a fallback (Decision 4). Only the regular weight was
preloaded; the semibold face used for titles is not requested until the list is first laid
out, arrives about 700 ms later on the target network, and the swap changes where titles
wrap, so rows change height under a finger already moving. Nobody on the team saw it
because their caches were warm. The lesson to draw: a warm cache hides time the way
localhost hides distance.

**Measurement:** observation against theory for layout. `getBoundingClientRect`,
`offsetWidth` and its rounding, `scrollWidth`, computed against used values,
`ResizeObserver`, `document.fonts`, the Layout Instability API and its `sources`,
`getAnimations()`. In DevTools: the layout-shift and forced-reflow markers in a
performance recording, paint flashing, layer borders, the Layers panel. One-run
observations only; statistics are Chapter 9's.

**Engineering decision (no universal winner):** a title of unknown length in a row of
known width. Truncate to one line, wrap freely, clamp to two lines, or measure and
truncate in the middle with script. Variables: where in the string the distinguishing
information sits; whether row height must be predictable (stability now, virtualization
later); text scaling and translation; what a truncated title costs a keyboard or
screen-reader user and a sighted one; whether find-in-page must still work; who owns the
string. Atlas clamps to two lines in a row of fixed height, and records that the better
repair is not in CSS: a title that is an identifier should arrive as structured fields.

**What would change your mind:** responders reporting that they cannot tell incidents
apart in the list; a measured rate of expand-on-detail visits that exist only to read a
title; a locale whose titles run a third longer; a move to virtualized rows; the API
delivering service and error as separate fields.

**Required escalating code example:** the width of one `<div>`: alone; given padding and
`width: 100%`; made a flex item; given a long word; given `min-width: 0`. Ask for the
width before each answer.

**Required diagrams (within the width and height limits):** constraints flowing down a
box tree and sizes returning up; a worked flex-shrink distribution; the four
`font-display` policies as timelines; the geometry of a layout-shift score; the pipeline
ladder with motion's entry points marked.

**Required math:** the block width equation; the fit-content formula; one flex-shrink
distribution; the fallback-font override arithmetic; a layout-shift score; the memory of
a layer.

**Atlas target by end of chapter:** rows that hold any title at any width; a fallback
font matched to Inter's metrics and both weights preloaded; attachments that reserve their
space from API-supplied dimensions; off-screen rows skipped with `content-visibility`;
motion limited to `transform` and `opacity`. Decisions 7 to 11.

**Assumptions to surface:** a box's size is a property of the box; content will be the
length it was in the test data; layout happens once; the font the designer chose is the
font the reader sees; an image knows its size; my cache is the user's cache.

**Promises to make to later chapters:** when in the loop layout and paint run, and
`ResizeObserver` timing (Ch. 3); the top layer, dialogs, and focus (Ch. 5); the cost of
layout and motion measured properly (Ch. 9); virtualization and drawing instead of laying
out (Ch. 10); container queries in component design (Ch. 15); structured titles and image
dimensions as an API contract (Ch. 16); shift and font timing from real users (Ch. 20);
text expansion, other scripts, and font subsetting (Ch. 22). Closing question for
Chapter 3 to be taken from its entry: what runs, and when.

**Length:** 18,000 to 24,000 words.

**Primary sources (checked on 2026-12-25 against the published texts):** CSS 2.2
(chapters 8, 9, 10: the width equation, percentage heights, shrink-to-fit, margin
collapsing, the strut); CSS Box Sizing 3 and 4 (intrinsic sizes, fit-content,
`contain-intrinsic-size`); CSS Flexible Box 1 (automatic minimum size, resolving flexible
lengths); CSS Grid 2 (`fr` outside `minmax()`, automatic minimum size of grid items); CSS
Text 3 (`overflow-wrap`); CSS Overflow 3 (scroll containers, `clip`, the computed-value
coupling); CSS Positioned Layout 3 (sticky); CSS Transforms 1, Filter Effects 1, CSS
Containment 2, CSS Will Change 1 (containing blocks for fixed descendants); CSS Fonts 4
(`font-display`) and 5 (`size-adjust` and the metric overrides); HTML (the `width` and
`height` attributes mapped to `aspect-ratio`; `sizes="auto"`); Layout Instability (WICG
draft; Chromium only); CSS Scroll Anchoring 1; CSS Conditional 5 (container types and the
containment they apply); CSS Values 4 (viewport units, the reference pixel); CSSOM View
(`offsetWidth` is an integer); Web Animations 1; CSS View Transitions 1; Scroll-driven
Animations 1. Browser versions are from MDN's browser-compat-data. Font metrics for Inter
and Arial are from the Capsize metrics collection.

**Verified and not verified:** every sizing rule in the model above was read in the
specification named for it. Confirmed points that the chapter leans on: the percentage
height rule; `1fr` as `minmax(auto, 1fr)`; `break-word` not affecting min-content while
`anywhere` does; `hidden` being a scroll container and `clip` not; transforms, filters,
layout containment, and `will-change` creating a containing block for fixed descendants;
the recommended 3 s and 100 ms font periods (recommendations, not requirements);
`size-adjust` scaling the override metrics, which is why the overrides are divided by it;
scroll anchoring being suppressed at a scroll offset of zero; shifts within 500 ms of
input being flagged. Not verified against primary sources, and to be written as
implementation detail or hedged: how each engine organizes layout internally; which
elements Chromium promotes to layers; Blink's 1/64-pixel layout unit; the exact font
periods each browser uses. Support at the time of checking that the chapter must hedge:
the Layout Instability API is Chromium only; the three metric-override descriptors are
recent in Safari while `size-adjust` is not; unprefixed `line-clamp` has not shipped, so
the `-webkit-` form is the working one; `interpolate-size` is Chromium only;
`text-wrap: pretty` is not in Firefox; scroll-driven animations and cross-document view
transitions reached Firefox and Safari only recently. All Atlas timings are illustrative
and derived from Chapter 1's target environment, not measured on a device.

**Experiments as run (2026-12-25, Chromium 156 on macOS, device pixel ratio 2; not run in
Firefox or Safari):** (1) widths 600, 54, 54, 54, 54, 600 for a short word; all 600 for a
paragraph; 600, 982, 982, 982, 982, 982 for an unbreakable string. (2) Title 311 px in a
320 px row whose `scrollWidth` is 431; 200 px with `min-width: 0`, with
`overflow-wrap: anywhere` alone, and with `overflow: hidden`; unchanged with `break-word`
alone; the grid behaves the same with `1fr` against `minmax(0, 1fr)`. (3) Child heights
20, 200, 20; 200 when the parent is a flex container and the child is stretched. (4) A
4 px gap at 16 px, 16 px at 64 px, none with `display: block`, `vertical-align: bottom`,
or `line-height: 0`. (5) Width 621 px in the fallback, 478 px after the swap at 3.03 s;
no swap under `fallback` with a 5 s delay or under `optional`; the request starts when
text first uses the face, and an unused weight is never requested. (6) 2,000 rows: about
880 ms interleaved, 3 ms batched. (7) A shift when the undimensioned image loads, none
with `width` and `height`; a banner inserted at scroll offset zero shifts everything
(0.29), the same banner after scrolling moves `scrollY` from 1500 to 1800 and shifts
nothing. (8) The `transform` animation keeps moving through a six-second block; the
`margin-left` one freezes. Also confirmed: a fixed box inside a transformed ancestor sits
at the ancestor's corner; sticky fails under `overflow: hidden` and works under `clip`;
flex bases of 300, 200, 100 in 400 px shrink to 200, 133.3, 66.7; 2,000 rows at 360 px
take 19 to 31 ms to lay out and 3 to 5 ms with `content-visibility: auto`. Not shown on
this machine: `100vw` exceeding the page, because macOS scrollbars overlay.

**Decisions taken while drafting (agent, 2026-12-25; Aditya may reopen any):** (1) The
failure story is the wrong-row tap caused by a late font weight, not the more familiar
image without dimensions, because it comes from two of Atlas's own decisions and tests
Decision 4; images without dimensions appear in the Atlas section and Experiment 7.
(2) The engineering decision is truncate, wrap, or clamp, not "media queries or container
queries", because it has real competing costs and no winner. (3) Motion is one section
and one Atlas decision; its measurement stays in Chapter 9. (4) Writing modes are named
and deferred; the chapter says "width" and "height" for a horizontal writing mode and
labels that a teaching simplification. (5) No detailed treatment of tables, floats as a
layout tool, multi-column, or subgrid.

**Changes after review (agent, 2026-12-25):** the draft had two independent reviews, one
technical and one editorial, and the chapter departs from this spec where they found it
wrong. (1) The scene: the title wraps inside a box as wide as its first unbreakable unit
(336 px in Atlas's semibold), so the reader sees lines cut off at the edge of the screen,
not a single truncated line; the row ends at 12 + 56 + 8 + 336 + 8 + 48 = 468 px, 108 px
beyond a 360 px screen. (2) Chapter 1 shows one font file and mentions a font preload
only conditionally (`ATLAS-STATE.md` records it as present), so the failure story now
says that a second file was added for semibold titles after Chapter 1 and nobody added a
second preload. (3) Decision 11 needed a problem behind it: the detail page's status
panel animated `max-height`, which was replaced by a fade and a transform. (4) A sixth
assumption callout was added in the failure story (our cache is the user's cache).
(5) Results that an experiment asks the reader to predict were removed from the body
where the body narrated the experiment itself; the counterexample list still states
results, as the chapter skeleton intends.

