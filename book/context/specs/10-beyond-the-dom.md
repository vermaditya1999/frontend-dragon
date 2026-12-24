# Detailed spec: Chapter 10, Beyond the DOM

*Draft of 2026-12-25, not yet reviewed by Aditya. Written at the level of the Chapter 1
exemplar in `../CHAPTER-SPECS.md`, in the twenty-five-chapter numbering. Sources checked
and open questions settled 2026-12-25; see the end.*

**Why the chapter exists:** most frontend engineers have never had to ask what the DOM
does for them, because it has always done it. The engineers who do ask are usually in
trouble already: a grid, a chart, or an editor has outgrown the element tree, and the
proposed fix is to draw it themselves. That is one of the most expensive decisions a
frontend team can make, and it is usually made on a benchmark of drawing speed alone.

**Scope rule:** the decision to leave the DOM, the ways of leaving it by degrees, and
what has to be rebuilt after leaving. Canvas, the GPU, WebAssembly, and media appear as
far as that decision needs them. Out of scope: shader programming, 3D graphics, game
engines, codec internals, audio synthesis, DRM, and any library's API.

**Opening question:** *How many DOM nodes is too many?* Do not answer with a number, and
do not quote an auditing tool's threshold as though it were a law. Show that the cost of
a node is not a constant: it depends on what changes, how often, and how far the change
spreads. Then show that the question hides a second one, which is what you lose when you
stop using nodes.

**The scene:** Atlas gains a metrics timeline beside each incident: the error rate of the
affected services over the last six hours, one sample per second, twelve series. The
first version is SVG, one element per sample. It looks right in review with ten minutes
of data. A responder opens a real incident and drags to zoom. Hold the outcome back until
the naive model has been stated.

**Naive model (respect it):** the DOM is slow and canvas is fast, so when there are too
many elements you draw them yourself. It is a good model: per-element overhead is real,
and well-known products did move their main surface off the DOM for this reason.

**Break the model (each one reproducible on localhost):** a single SVG path with a quarter
of a million segments draws acceptably where a quarter of a million elements does not, so
the cost was never the geometry; a canvas sized for a large high-density screen holds tens
of megabytes of pixels and redrawing all of it for one changed mark is slower than
changing one element; text drawn on a canvas is blurry until the backing store accounts
for the device pixel ratio, and after that it still cannot be selected, found with
find-in-page, translated, enlarged by the user's font settings, or read by a screen
reader; a click on a canvas reports coordinates, and finding the object under them is now
your problem; a virtualized list scrolls smoothly with ten thousand rows and find-in-page
cannot see the rows that are not there; a WebAssembly function called once per element is
slower than the JavaScript loop it replaced; a GPU draws a million points in a millisecond
after forty milliseconds of JavaScript preparing the buffer; rendering in a worker keeps
animation smooth under main-thread load while the cursor it follows lags behind; a
responder returns to the tab on a phone and the canvas is blank, where elements would have
survived; a two-megabyte, twelve-megapixel photograph occupies forty-eight megabytes once
decoded.

**Model to develop, covering at least:**

*The DOM as a retained scene graph with services.* Take inventory of what a node
provides without being asked: layout, text shaping and line breaking, bidirectional
text, hit testing, focus and tab order, selection and clipboard, find-in-page, the
accessibility tree, zoom and user font settings, forced colors, translation, spell
checking, input methods, printing, scroll anchoring, and inspection in DevTools. Then the
price: memory per node across several parallel trees, and work per change that scales
with how far invalidation spreads (the Ch. 2 ladder). "Too many" is a function of node
count, rate of change, and invalidation scope, not of node count alone.

*Staying in the DOM with less of it.* The first exit is not canvas. Virtualization and
what it quietly breaks (find-in-page, anchors, selection across the window, scroll
position with unknown heights, set size for assistive technology, printing);
`content-visibility: auto` with `contain-intrinsic-size`; `hidden="until-found"`; CSS
containment as a way to shorten invalidation. Each is a partial departure and each
returns some of the services the others lose.

*Drawing fewer things.* The data problem precedes the rendering problem: a plot eight
hundred pixels wide cannot show twenty thousand samples per series, so decimation to a
few values per pixel column removes most of the work before any renderer is chosen. The
same idea as culling and level of detail. State it as this chapter's version of the
Chapter 1 rule: restructuring the work beats doing the same work faster.

*Immediate mode against retained mode.* A canvas is a bitmap and a state machine with no
memory of what was drawn. Everything the DOM retained becomes yours: the scene, the
invalidation logic (full redraw, dirty rectangles, layered canvases), culling, hit
testing (a spatial index or a picking buffer, conceptually), text measurement without
line breaking, the backing-store size against CSS size and device pixels, and recovery
when the pixels are discarded. SVG as retained vector drawing that is still DOM and pays
DOM prices.

*The GPU, as a model.* Why it is fast: one small program applied to many vertices or
pixels at once. Where the cost goes instead: draw calls, state changes, and getting data
into buffers. Buffers, vertex and fragment stages, textures, instancing, batching. WebGL
as a state machine; WebGPU as explicit pipelines and command buffers, with compute.
Context loss in WebGL and device loss in WebGPU as normal events. How a canvas reaches the
screen as a compositor layer (Ch. 2). Glyph atlases as the reason text on the GPU is a
project of its own. One small instanced-points example is enough.

*Off the main thread.* OffscreenCanvas and rendering in a worker; transferable objects
and `ImageBitmap`; shared memory and the cross-origin isolation it requires (the reason
is Ch. 12's). Input still arrives on the main thread, so the path from pointer to pixel
gains a hop: smoothness and latency are different properties.

*WebAssembly.* A validated bytecode with numeric types and a linear memory, compiled by
the engine. The boundary: calls have a cost, anything that is not a number is copied or
encoded, the DOM is reachable only through JavaScript. Download and compilation on the
critical path (Ch. 1). Where it wins: predictable performance, memory layout under
control, large existing native codebases such as codecs, parsers, and databases. Where it
loses: chatty boundaries, small loops over typed arrays that the JIT already handles,
DOM-heavy work. Threads, SIMD, and garbage-collected languages as mentions.

*Media.* Decoded size is width × height × 4 whatever the file weighs; decode can be
moved off the critical path (`decode()`, `createImageBitmap`). A video is not a sequence
of images: containers against codecs, keyframes and deltas, why seeking has a cost and
why playback cannot start anywhere. Why `<video>` is efficient (the hardware path) and
why copying frames through a canvas is not. Progressive download with range requests
against adaptive streaming with a manifest, segments, and a bitrate ladder. Media Source
Extensions as what players are built on; WebCodecs for frame access; capture for screen
recordings. Autoplay rules as heuristics.

*Accessibility and input after leaving.* What must be rebuilt, and how real products do
it: fallback content and a parallel accessible tree, a keyboard model and focus
management, a hidden editable element to receive text and input methods, forced colors
and reduced motion, a tabular alternative for a chart. The cost of this list, not the
cost of drawing, is the price of leaving.

**Depth priority:** three strands carry the chapter and get the pages: the inventory of
what the DOM provides, immediate mode against retained mode, and what must be rebuilt.
Staying in the DOM and drawing fewer things are the practical heart of the Atlas section.
The GPU and WebAssembly each get a model and one experiment. Media is a section, with
streaming kept conceptual. If the chapter passes 24,000 words, cut media first, then the
GPU.

**Must clearly distinguish:** what the HTML, WebGL, WebGPU, and WebAssembly
specifications define; engine implementation details (memory per node, when a 2D canvas
is accelerated, rasterization strategy, limits on canvas memory); heuristics (autoplay,
adaptive bitrate selection, when a context is discarded); teaching simplifications (the
GPU pipeline as four boxes). Also: smooth versus responsive; transfer size versus decoded
size; drawing speed versus the cost of everything else.

**Boundaries with neighbouring chapters (do not steal, do not re-derive):**

| Topic | This chapter owns | Lives elsewhere |
|---|---|---|
| Rendering pipeline | Reuses the ladder to price a node and a canvas layer | Style, layout, paint, compositing, Ch. 2 |
| Images | Decode cost and decoded memory | Images in layout, responsive sources, Ch. 2 |
| Motion | Frame loops for drawn surfaces | Compositor animation, transitions, Ch. 2 |
| Workers and memory | OffscreenCanvas, transfers, shared memory in use | Workers, ownership, garbage collection, Ch. 3 |
| Accessibility | Rebuilding it for a surface that has none | Semantics, ARIA, focus, assistive technology, Ch. 5 |
| Measurement | Applies it to frames and to boundary costs | Profiling method, percentiles, Ch. 9 |
| Cross-origin isolation | That shared memory needs it | Why, and the headers, Ch. 12 |
| Media delivery | Formats, decode, playback | Range requests at the CDN, uploads, transformation services, Ch. 18 |
| Weak devices | The device floor as a variable | Hardware and network diversity, Ch. 22 |
| On-device inference | The substrate (WebGPU, WebAssembly) | Using it, Ch. 23 |

**Experiments (choose six to eight; localhost only; predict before revealing):**

1. *The price of a node.* Create ten thousand, a hundred thousand, and five hundred
   thousand simple elements. Measure creation and memory, then toggle a class on a leaf
   and on the root. Predict the ratio between the two toggles.
2. *One path or many circles.* The same quarter-million points as individual SVG
   elements, as one path, and on a canvas. Predict first render and pan for each.
3. *Blurry on purpose.* Draw text on a canvas whose backing store ignores the device
   pixel ratio; fix it; compute the bytes of a full-screen backing store before checking.
4. *Redraw everything.* Fifty thousand rectangles, one of which moves. Full redraw
   against a dirty rectangle. Predict the frame time of each.
5. *What did I click?* Find the point under the cursor by scanning every point, then with
   a grid index. Predict both.
6. *Find in page.* Search for an incident ID drawn on a canvas, in a virtualized list
   scrolled out of the window, and under `content-visibility: auto`. Predict which are
   found.
7. *The boundary tax.* Sum a large typed array in JavaScript, in WebAssembly called once,
   and in WebAssembly called once per element. Predict the order. The module is a few
   lines of text format, supplied precompiled.
8. *Smooth but late.* Block the main thread periodically. Animate on the main thread and
   in a worker with OffscreenCanvas; then make each follow the pointer. Predict which
   stutters and which lags.
9. *Second three hundred.* Play a progressive video from the middle and read the range
   requests, once with the index at the start of the file and once at the end. Predict
   the bytes fetched before the first frame.
10. *Decode is not download.* Load a small file with very large pixel dimensions and
    read the memory before and after decode.

**Atlas:** `ATLAS-STATE.md` is authoritative; reconcile this sketch with it. The
timeline: twelve series, six hours at one sample per second, 259,200 points, beside the
incident detail. Requirements to state before choosing anything: pan and zoom at frame
rate on the target phone; usable by keyboard and by screen reader; annotations and
incident IDs findable. Apply the model: on pan and zoom everything changes, on hover one
tooltip changes. Find the problem: the SVG version freezes on drag, with the time in
style and layout. Measure it. Change in order of cheapness: decimate to a few values per
pixel column; then decide the renderer; then keep axes, labels, annotations, legend, and
tooltip in the DOM over a drawn plot, so that the departure is confined to the one
rectangle that needs it. Add the keyboard cursor, the live announcement, and the table
alternative. Measure again. Second, smaller thread: screen recordings attached to
incidents play through `<video>` with range requests, and the chapter records the
decision not to build a player.

**Failure story (investigated, not announced):** responders report that the timeline is
sometimes empty on their phones, during incidents, with no error. It never reproduces on a
desktop. Walk the evidence: the canvas element is present and correctly sized; the data is
loaded; the blank state appears only after the browser has been in the background; the
drawing code runs only when data changes. The pixels were discarded while the tab was
hidden and nothing asked for them to be drawn again. The DOM had been keeping state that
nobody knew was state. End with the handling that was added (a redraw whenever the page
becomes visible again, which works in every engine, and the 2D context's loss and restore
events where they exist, which as of December 2026 excludes Safari), and with the second
report that arrived while investigating: a screen-reader user for whom the timeline had
never existed at all.

**Measurement:** observation versus theory. A frame counter in the drawing loop reports
sixty frames a second while the user sees fewer, because the loop is not the screen. A
microbenchmark reports WebAssembly three times faster by leaving out the boundary and the
startup. The Performance panel's categories move when you leave the DOM: the work that
was "rendering" becomes "scripting" and is yours to explain. Instruments: frame timing
and long animation frames on the target device; time split between preparing data and
drawing it; memory before and after decode; counts of nodes and layers; input-to-pixel
delay for worker rendering; context-loss events in telemetry (collection is Ch. 20).

**Engineering decision (no universal winner):** how the timeline is rendered. A: SVG in
the DOM after decimation. B: a canvas plot under DOM chrome. C: WebGL or WebGPU. D: a
charting library, which contains one of the other three and the same decision. Variables
to name: marks on screen after decimation; how rich the interaction is; whether the data
streams live; the accessibility obligations and who will maintain them; the device floor;
the amount of text; whether the team can own a renderer for years; bundle size. A second
decision: whether decimation moves to a worker or to WebAssembly, decided by measurement
of where the time goes.

**What would change your mind:** fewer than a stated number of marks on screen after
decimation; a profile showing the time is in data preparation, not drawing; a
requirement for live data at frame rate; an accessibility audit that prices the rebuilt
surface; a device in the field that cannot hold the backing store.

**Required escalating code example:** `ctx.fillText("INC-4821", 10, 20)` → on a
high-density screen → with the backing store corrected → now select it with the mouse →
now find it with find-in-page. Each step removes one thing the reader believed came with
text. A second, shorter ladder: a loop that appends an element per sample → the same
samples as one path → the same samples decimated.

**Required diagrams (within the width and height limits):** the services beneath a DOM
node; retained mode against immediate mode, showing who remembers the scene; CSS size,
backing store, and device pixels; the GPU pipeline from buffer to compositor; main
thread, worker, and GPU with the input path marked; linear memory and the copies across
the boundary; a group of pictures with keyframes and deltas, and a seek; an adaptive
streaming ladder with segments; Atlas's timeline as a drawn plot under a DOM overlay.

**Required math:** backing-store bytes as width × height × ratio² × 4; decoded image
memory; samples per pixel column and the bound decimation gives; the frame budget and
how it is spent; total cost of n calls across a boundary as n × overhead + work; bitrate ×
duration, and what a segment length implies for switching.

**Atlas target by end of chapter:** the timeline draws 259,200 samples as a decimated
plot at frame rate on the target phone; chrome and annotations remain DOM; keyboard,
screen-reader, and tabular paths exist; context loss and tab visibility are handled;
recordings play with range requests; the rendering decision is recorded with its
variables. New decisions continue the numbering in `ATLAS-STATE.md`.

**Assumptions to surface:** the DOM is slow; canvas is fast; every datum deserves a
mark; pixels on a canvas are state; text is free; accessibility comes with the platform;
WebAssembly is faster than JavaScript; the GPU is the bottleneck; a worker removes
latency; a video is a sequence of images; file size is memory size.

**Promises to make to later chapters:** delivery of media and large uploads (Ch. 18);
context loss and decode failures as telemetry (Ch. 20); the weakest device that must
still draw this (Ch. 22); inference on the substrate introduced here (Ch. 23); the drawn
surface in the accessibility review (Ch. 24).

**Primary sources (identifiers and status checked on 2026-12-25; check again at writing
time):** the HTML Standard on canvas, the 2D context, and OffscreenCanvas; the HTML
Standard on context loss for the 2D context (`contextlost`, `contextrestored`,
`isContextLost()`), which Chrome 99 and Firefox 125 ship and Safari does not; the HTML
Standard on `hidden="until-found"` (Chrome 102, Firefox 148, Safari 26.2); the WebGL 1.0
and 2.0 specifications from Khronos, with the `WEBGL_lose_context` extension as the way to
simulate loss in an experiment; WebGPU and WGSL (W3C Candidate Recommendation Drafts),
where loss is reported as device loss through `device.lost`, and which ship in Chrome, in
Safari 26, and in desktop Firefox from 141, but not in Firefox for Android; the
WebAssembly Core Specification and JavaScript Interface (Candidate Recommendation Drafts);
CSS Containment Level 2 (Working Draft of 17 September 2022) for `content-visibility`,
which requires content skipped under `auto` to stay available to find-in-page, tab order,
focus, and selection, and content under `hidden` not to be; Media Source Extensions and
WebCodecs (Working Drafts); RFC 8216 (HLS, Informational, with a second edition in draft)
and ISO/IEC 23009-1 (DASH) for the shape of adaptive streaming; the WAI-ARIA Graphics
Module 1.0 (Recommendation, 2 October 2018) and WCAG 2.2; the Long Animation Frames API
(First Public Working Draft, shipped in Chromium only); engine architecture documents for
anything labelled an implementation detail; first-hand engineering accounts from products
that left the DOM, cited as accounts. Browser versions are from MDN's browser-compat-data.

**Verified and not verified:** the two claims the first draft flagged both hold in the
specifications: content under `content-visibility: auto` must stay findable, and the 2D
context does report loss. Whether each engine honours the first is what Experiment 6
observes. Corrected after checking: the decoded-photograph figure, which was implausible
for a photograph and now follows from 4000 × 3000 × 4 bytes; WebGPU's term, which is
device loss; and the failure story's repair, which cannot rest on 2D loss events because
Safari has none. Not verified, and to be reproduced on real devices before the chapter
relies on them: that a phone discards a 2D canvas's pixels while the page is in the
background (the failure story's cause), memory per node, canvas size limits, and when a 2D
canvas is accelerated. The DASH edition was confirmed only from secondary pages, because
ISO's site refused an automated fetch.

**Decisions (Aditya, 2026-12-25; these were the draft's open questions):** (1) Media stays
a section, as specified: images, video, and streaming, with streaming kept conceptual, and
it remains the first thing cut if the chapter passes 24,000 words. (2) The GPU gets a
model and one small instanced-points example, as specified; Atlas's timeline is not built
in WebGPU. (3) Text editing on a drawn surface stays an exercise and a further-exploration
item, not a section.
