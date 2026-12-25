# Chapter Specifications

One entry per chapter, from the book brief. When a chapter is about to be written, its
entry here is the *minimum* scope; the person commissioning the chapter may add a more
detailed spec (Chapter 1's detailed spec is preserved at the end as the exemplar of how
much detail a chapter brief can carry). Detailed specs for other chapters live one per
file in `specs/`, named `NN-slug.md`; an entry below says so when its chapter has one.

Status legend: ✅ written · 🟡 in progress · ⬜ not started

Parts: I. The Platform (1–3) · II. Applications (4–8) · III. Speed and Rendering (9–11) ·
IV. Trust and Correctness (12–14) · V. Interfaces and Delivery (15–18) ·
VI. Systems at Scale (19–23) · VII. Atlas in Production (24–25).

---

## 1. The Browser as a System ✅

Navigation, URLs, DNS, connection establishment, TLS, HTTP, browser processes, parsing,
DOM/CSSOM construction, script execution, rendering, input, and the dependency graph
connecting everything. Reader finishes with a coherent mental model of what actually
happens between entering a URL and interacting with a page.

## 2. Layout, Typography, and Pixels ✅

Intrinsic sizing, containing blocks, formatting contexts, flexbox, grid, overflow,
typography, replaced elements, responsive layout, paint, compositing, GPU layers, and
designing for content whose size cannot be predicted. Images as layout participants
(intrinsic size, aspect ratio, responsive sources, formats, decode) and motion as a
consumer of the pipeline (what can animate on the compositor alone, transitions, the
Web Animations model, view transitions, scroll-driven animation); their cost is
measured in Chapter 9.
Opening question (promised at the end of Chapter 1): *How wide is a `<div>`?*
Detailed spec (written by the agent the same day as the chapter; not reviewed):
`specs/02-layout-typography-and-pixels.md`. Written 2026-12-25; awaiting review.

## 3. JavaScript over Time ⬜

Execution contexts, identity, mutation, closures, prototypes, tasks, microtasks, promises,
the event loop, object lifetimes, garbage collection, memory ownership, leaks, workers, and
why describing JavaScript as simply "single threaded" is incomplete.
Chapter 1 promised: the full event loop and rendering-opportunity treatment lives here.
Opening question (promised at the end of Chapter 2): *When does your code run?*
Chapter 2 promised: what a task and a frame are, and when layout, paint, and observer
callbacks run relative to script.

## 4. Modeling Application Behavior ⬜

State, derived state, invariants, algebraic data types, TypeScript as a modeling tool,
state machines, transitions, reducers, event-sourcing ideas, and making invalid states
difficult or impossible to represent.

## 5. Interaction, Forms, and Accessibility ⬜

DOM events, propagation, default actions, keyboard input, pointer input, forms, focus,
semantics, ARIA, assistive technologies, screen readers, modal behavior, complete user
journeys. Chapter 1 promised: event dispatch, default actions, focus in depth.

## 6. Framework Execution Models ⬜

Fine-grained reactivity, signals, virtual DOMs, dependency graphs, scheduling, batching,
memoization, effects, component lifetimes, ownership, and the tradeoffs behind React,
Solid, Vue, Svelte. Not a popularity contest.

## 7. Asynchronous Data and Server State ⬜

Request races, cancellation, deduplication, retries, cache identity, freshness,
invalidation, optimistic updates, conditional requests, HTTP caching semantics, stale data,
consistency, and what server-state libraries fundamentally solve.
Chapter 1 promised: caching consistency ("is this consistent with what the user just
did"), Atlas Decision 3 (preloaded API request) and Decision 6 (data assumed current)
are revisited here.

## 8. Persistence, Realtime, Offline, and Collaborative State ⬜

Cookies, localStorage, IndexedDB, Cache Storage, service workers, BroadcastChannel,
WebSockets, SSE, durable intent, reconnects, retries, idempotency, ordering, conflict
resolution, optimistic interfaces, synchronization, CRDT concepts, convergence.
Installability (the manifest, and what installing changes), push and notifications,
background sync, storage quota and eviction: Atlas is opened from a notification, on a
phone, in the middle of the night.
Chapter 1 promised: service workers and offline architecture in depth.

## 9. Performance Engineering ⬜

Workload models, network waterfalls, main-thread contention, long tasks, latency
distributions, scheduling, responsiveness, memory, rendering cost, workers, profiling,
measurement methodology, percentiles, statistical noise, performance budgets.
Animation frame budgets and dropped frames; image loading and decode on the critical
path; comparing two populations, which is the statistics that experiments and the
canaries of Chapter 18 depend on.
Chapter 1 promised: detailed use of the Performance Timeline APIs, INP, and how to
measure ten thousand loads and believe the result.

## 10. Beyond the DOM ⬜

What the DOM provides without being asked (layout, text, hit testing, focus, selection,
find-in-page, accessibility) and what it charges per node; the point at which an
interface should stop being a tree of elements, and what has to be rebuilt after it does.
Canvas 2D and immediate-mode drawing, retained scene graphs, SVG at scale,
OffscreenCanvas and rendering in a worker; WebGL and WebGPU as a model of the GPU
(buffers, shaders, draw calls; conceptual); text, input, and accessibility once the
platform no longer supplies them; WebAssembly (linear memory, the cost of crossing the
boundary, when it beats JavaScript and when it does not); media: image and video decode,
codecs and containers, adaptive streaming, Media Source Extensions, WebCodecs.
Opening question: *How many DOM nodes is too many?*
Atlas: a metrics timeline with several hundred thousand points beside each incident, and
screen recordings attached to incidents. Builds on Ch. 2 (the pipeline), Ch. 3 (workers,
memory), Ch. 9 (measurement). Not a graphics course: the subject is the decision to leave
the DOM. First candidate to cut if the book must shrink.
Detailed spec (draft; open questions settled, full review pending):
`specs/10-beyond-the-dom.md`.

## 11. Rendering across Client, Server, and Edge ⬜

CSR, SSR, SSG, streaming, hydration, partial hydration, islands, resumability, server
components as an execution model, CDN caching, edge computation, navigation, prefetching,
where computation should occur. Crawlers and link-preview bots as clients that do not
run the page the way a browser does: status codes, canonical URLs, metadata, structured
data, soft 404s. The CDN and the edge appear here as places to compute; their machinery
is Chapter 18.
Chapter 1 promised: Atlas Decision 1 (CSR) is revisited here when routes multiply and a
public status page appears; the "what would change your mind" list from Chapter 1 is
checked against what happened.

## 12. Security and Trust Boundaries ⬜

Origins, browser isolation, CSP, CORS, XSS, CSRF, cookies as a security mechanism,
untrusted HTML, third-party scripts, dependency trust, frontend threat modeling. Privacy
as a platform constraint: cookie and storage partitioning, tracking prevention and what
it breaks (embedded widgets, federated sign-in), consent as a gate on third-party scripts
and telemetry, data minimization.
Identity (authentication, sessions, tokens, authorization, tenant isolation) was split
out on 2026-12-25 and is Chapter 13's.
Chapter 1 promised: certificates, `Sec-Fetch-*` headers, sandboxing and site isolation as
a threat model.

## 13. Identity, Sessions, and Access ⬜

Authentication against authorization. What a session is: a credential the browser holds
and a record the server keeps, and the ways the two fall out of step. Cookie sessions and
token sessions; where a credential may be stored and what each place exposes it to
(Ch. 12's attacks, applied); lifetimes, refresh, rotation, and revocation; the refresh
race between tabs. Delegated and federated sign-in: OAuth 2 and OpenID Connect at the
depth of the redirect flow, the authorization code with PKCE, and why the browser-only
flows were retired; single sign-on and single sign-out; what tracking prevention does to
embedded and federated sign-in, and the browser-mediated replacements. Passkeys and
WebAuthn, multi-factor, step-up, and account recovery (conceptual). Signing out as a
distributed problem: other tabs, other devices, the back/forward cache, cached pages,
requests in flight, the service worker. Expiry in the middle of work. Authorization as
the interface sees it: permissions as data from the server, hiding against enforcing,
roles and tenants, tenant isolation, and what a check in the client is worth.
Opening question: *Are you still signed in?*
Atlas: gains accounts, organizations as tenants, and roles. Responders stay signed in
through incidents that last days; a session expires while someone is writing an update,
and one tab signs out while another keeps working. Builds on Ch. 4 (the session as a
state machine), Ch. 7 and 8 (requests and tabs), Ch. 12 (the threat model).
Split out of Chapter 12 on 2026-12-25. No detailed spec yet; nothing here has been
checked against the OAuth, OpenID Connect, or WebAuthn specifications.

## 14. Testing Systems, Not Functions ⬜

Unit, integration, browser, end-to-end, property-based, model-based testing; deterministic
time; generated event histories; network failure; race conditions; fault injection;
fuzzing; visual regressions; accessibility testing; deciding what is worth testing.

## 15. Component, API, and Design-System Engineering ⬜

Contracts, composition, controlled/uncontrolled APIs, extensibility, design tokens,
accessibility guarantees, backwards compatibility, versioning, deprecation, evolving
shared interfaces used by many engineers.

## 16. API Design and the Server Boundary ⬜

The contract between a frontend and the systems behind it, treated as an interface with
many clients and a long life. Resource, graph, and procedure styles (REST, GraphQL, RPC)
as points in a design space; schemas and types that cross the wire, and what a generated
type does and does not prove; request shape as a cause of waterfalls, over-fetching, and
N+1; pagination (offset, cursor, keyset) under concurrent writes; filtering and sorting;
errors as data, partial success, partial failure; idempotency and retries seen from the
contract; nullability; time, money, and identifiers on the wire; authorization expressed
in the shape of the API; evolution without breaking deployed clients (additive change,
deprecation, versioning, expand-and-contract); backend-for-frontend and aggregation
layers, and who owns them; contract tests; the realtime contract.
Opening question: *What is on page two?*
Atlas: the incident API from Chapter 1 has grown by accretion, and the list endpoint
skips and repeats incidents while responders page through it during an active outage.
Builds on Ch. 7 and Ch. 8 (the client's view of the same data), Ch. 14 (testing), and
Ch. 15 (contracts between engineers). Hands Ch. 18 the compatibility rules that version
skew depends on.
Detailed spec (draft; open questions settled, full review pending):
`specs/16-api-design-and-the-server-boundary.md`.

## 17. Build Systems ⬜

ES modules, module resolution, package graphs, dependency management, TypeScript
compilation, bundlers, tree shaking, code splitting, source maps, transforms,
minification, reproducible builds, dependency security, content hashing, build caching,
and the artifact as the build's only output: an immutable, content-addressed set of files
plus a manifest. Chapter 1 promised: modules in depth. The chapter ends at the artifact;
what happens to it next is Chapter 18, and the chapter closes by handing over that
chapter's question.

## 18. Delivery, Cloud, and Release ⬜

Everything between a built artifact and a user's request being answered. The request path
through DNS, CDN edge, shared caches, edge compute, load balancers, and origin; cache
keys, `Vary`, shared-cache freshness, purging, stale serving, cold edges; the compute
models a frontend runs on (long-lived servers, functions, edge isolates) and what each
does to latency, state, and long-lived connections; pipelines, preview environments,
build-time versus runtime configuration, secrets; atomic deploys, version skew between
clients and servers, canaries, rollback and what it cannot undo; cost and geography as
engineering variables.
Opening question: *Which version of Atlas is running right now?*
Chapter 1 promised: Atlas Decision 2 (cold CDN edges on deploy) addressed here. Breaks
the standing assumption "the deploy reaches everyone at once."
Detailed spec (draft; open questions settled, full review pending):
`specs/18-delivery-cloud-and-release.md`.

## 19. Frontend Architecture ⬜

Boundaries, coupling, cohesion, ownership, feature architecture, shared infrastructure,
monorepos, microfrontends, dependency direction, change propagation, Conway's Law,
organizational constraints, architecture as management of future change.

## 20. Production Observability and Debugging ⬜

Logs, traces, metrics, telemetry, frontend error reporting, user-impact measurement,
session reconstruction, source maps, correlation IDs, distributed debugging, incident
response, reasoning from incomplete evidence, separating hypotheses from observations.
Product analytics and experiments as measurement: event schemas, exposure logging,
sample-ratio mismatch, and what consent (Chapter 12) removes from the data.
Chapter 1 promised: collecting timing data from real users.

## 21. Technical Strategy and Migration ⬜

RFCs, ADRs, decision records, cost models, prototypes, migration graphs, compatibility
layers, strangler patterns, feature flags, incremental adoption, rollout, rollback,
success criteria, deleting obsolete systems, and when a migration should *not* happen.
Chapter 1 promised: Atlas's informal decisions become proper decision records here.

## 22. The Global, Heterogeneous Web ⬜

Unicode, i18n, l10n, time zones, calendars, currencies, number formatting, input methods,
bidirectional text, browser differences, device capabilities, touch, reduced motion,
constrained hardware, unreliable networks, progressive enhancement, graceful degradation.
The phone as an environment: viewport units and the virtual keyboard, safe areas, in-app
browsers and webviews and what they withhold, tabs that are frozen, discarded, or
restored from the back/forward cache. Native and cross-platform frameworks are out of
scope.

## 23. Interfaces for Non-Deterministic Systems ⬜

Building an interface on a backend that is slow, streams its answer, costs money per
request, and is sometimes wrong: language models and whatever follows them. Token streams
over SSE and fetch streams; rendering incomplete output (partial Markdown, partial JSON)
without thrashing layout; cancellation and backpressure; latency the user can perceive
and what to show during it; model output as untrusted input (injection through content
the model read; rendering generated markup, links, and images); actions taken on the
user's behalf, confirmation, and undo; conversation state, persistence, and retries that
are not idempotent; evaluation in place of assertion, and regression across model
versions; cost and rate limits as design variables; inference on the server, at the edge,
or on the device (WebGPU, WebAssembly, browser-provided models) as a placement decision;
accessibility of text that arrives a word at a time. Vendor APIs appear only as dated
examples.
Opening question: *When is the answer finished?*
Atlas: an assistant that summarizes an incident from its timeline and drafts the
postmortem, where the timeline contains text written by outsiders. Builds on Ch. 7, 8,
11, 12, 13, 14, and 18. The chapter most exposed to change; it is written at the level
of the model, not the product.
Detailed spec (draft; open questions settled, full review pending):
`specs/23-interfaces-for-non-deterministic-systems.md`.

## 24. Atlas: Production Release ⬜

Bring the system together. Reviews: accessibility, performance, security, authorization,
tenant isolation, offline behavior, realtime behavior, observability, browser
compatibility testing, failure recovery testing, production readiness.

## 25. Architecture Defense ⬜

Defend Atlas in a demanding architecture review: justify major decisions, present
evidence, acknowledge uncertainty, respond to competing proposals, design a migration,
rehearse rollout and rollback, conduct an incident exercise, distinguish facts from
assumptions, explain what available evidence cannot establish. Judgment, not trivia.

---

## Exemplar: the detailed spec Chapter 1 was written from

Kept so future chapter briefs can be written at the same level of detail.

**Opening question:** What happens when you enter a URL and press Enter? Do not answer
with the interview-style sequence (DNS → TCP → HTTP → HTML → CSS → JS → render); show why
that model is useful but deeply incomplete.

**Model to develop, covering at least:** URL parsing, schemes, origins, DNS, IP
addressing (conceptual), connection establishment, TCP concepts, QUIC/HTTP/3, TLS,
certificates (conceptual), HTTP requests/responses/headers, redirects, caching,
connection reuse, HTTP/2 multiplexing, browser networking architecture, browser and
renderer processes, sandboxing (conceptual), navigation lifecycle, HTML streaming,
tokenization, parsing, DOM construction, preload scanning, CSS discovery, CSSOM,
blocking resources, JavaScript discovery/execution, parser-blocking scripts, async,
defer, modules, fetch priority, DOMContentLoaded, load, style, layout, paint,
compositing, rasterization, display, user input, hit testing, event dispatch,
interaction-to-next-frame.

**Must clearly distinguish:** sequential dependencies, concurrent work, browser
heuristics, specification-defined behavior, implementation details, teaching
simplifications. Show the dependency graph; make concurrency visible.

**Required teaching rhythm:** The Question (a scene: 9:07 a.m., laptop, Enter) → Naive
Model → Break the Model (rendering before response completes; script delays parsing; late
CSS; cached resources skip the path; HTTP/2 changes scheduling; service worker
intercepts; interaction during load) → First Principles → Inside the Platform →
Experiments (disable cache and read the waterfall; throttle; normal/async/defer/module;
blocking CSS; streamed HTML; timing entries; first vs repeat visit; redirect; DCL vs
load — predict before revealing) → Atlas (shell + bundle + styles + fonts + API; analyze
startup; a bundle-blocks-rendering problem; measure, change, compare) → Failure Story
(healthy deploy, distant region sees a blank screen; investigate, don't announce) →
Measurement (observation vs theory; TTFB 700 ms ≠ "server slow"; timing APIs) →
Engineering Decision (A: larger bundle CSR; B: SSR the shell; C: stream shell before data;
D: CSR + aggressive preload/cache — no universal winner) → What Would Change Your Mind →
Exercises → Further Exploration.

**Required escalating code example:** `console.log(document.body)` in head → in body →
with `defer`.

**Required diagrams (ASCII/Mermaid acceptable):** browser architecture; navigation path;
DNS + connection setup; streaming parser timeline; parser/script/CSS interaction;
rendering pipeline; network waterfall; input-to-frame; end-to-end dependency graph.

**Required math:** the naive latency sum, then why it fails (overlap), introducing
critical-path thinking.

**Atlas target by end of chapter:** minimal real app (Browser → CDN → HTML → CSS → JS
bundle → incident API → render), analyzed under warm cache, cold cache, localhost, distant
network, slow CPU; ends with a few documented decisions to revisit later.

**Assumptions to surface:** DNS on every request; HTML must finish before parsing;
downloaded JS executes immediately; rendering happens once; all users start cold; requests
run sequentially; pixels mean ready.
