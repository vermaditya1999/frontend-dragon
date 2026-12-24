# Detailed spec: Chapter 18, Delivery, Cloud, and Release

*Draft of 2026-12-25, not yet reviewed by Aditya. Written at the level of the Chapter 1
exemplar in `../CHAPTER-SPECS.md`. Chapter numbers are the ones in force after the
renumbering of the same date (twenty-five chapters). Sources checked and open questions
settled 2026-12-25; see the end.*

**Why the chapter exists:** the original plan gave delivery the last clause of the build
chapter. The territory between a finished artifact and an answered request has its own
model and its own failures, and they are the ones a frontend engineer is least likely to
have seen from the inside: the deploy that broke only old tabs, the cache that served one
tenant's page to another, the rollback that made things worse.

**Scope rule:** everything between `git push` and a user's request being answered, at the
depth a frontend architect must own or be able to argue about with a platform team.
Provider-neutral. Product names appear only as examples, and a vendor's behavior is
labelled the way an engine's is: implementation detail or heuristic, never law. Out of
scope: operating clusters, database design, network engineering beyond the path of one
request, vendor feature tours, price lists.

**Opening question:** *Which version of Atlas is running right now?* Do not answer "the
one we just deployed." Show why that answer is what the pipeline reports and why it is
almost never true: at any moment after a deploy there are several versions in production,
in tabs, caches, service workers, regions, and canary cohorts, and they are talking to
each other.

**The scene:** a Tuesday afternoon; the pipeline goes green and a bot announces the
deploy in the team channel. In another city a responder who has had an incident open in a
tab since Monday night clicks through to a view they have not opened yet. Hold the outcome
back until the naive model has been stated.

**Naive model (respect it):** a deploy is an instant. Before it, production is the old
build; after it, production is the new build; a rollback is the same instant in reverse.
It is a good model: it is what the dashboard shows, and it was true of one server
restarted by hand.

**Break the model (each one reproducible on localhost):** a tab opened before the deploy
requests a lazily loaded chunk whose hashed filename no longer exists; during a rolling
deploy the HTML comes from a new instance and the script request lands on an old one; a
chunk requested seconds before its upload finishes is cached as a 404 and stays missing
after the file exists; a shared cache whose key omits something the response varies on
serves one user's page to another; a purge "completes" while some edges still serve the
previous document, and stale-while-revalidate does so by design; after a rollback, clients
that loaded the new build keep calling an endpoint the old server does not have; a service
worker keeps serving the previous shell (Ch. 8); the same artifact behaves differently in
two environments because a setting was inlined at build time; a streamed response arrives
all at once behind a buffering proxy (Ch. 11); the first request after a quiet hour takes
a second and a half and the next takes forty milliseconds.

**Model to develop, covering at least:**

*A deploy as a state transition in a distributed system.* Client versions and server
versions as two populations that change at different speeds; the compatibility matrix
between them; the skew window and what bounds it (document freshness lifetime, tab
lifetime, service-worker update lag, rollout duration); the artifact as immutable and
content-addressed (from Ch. 17); the document as the pointer that selects a build;
publish order (assets first, pointer last) and retention of old assets; atomic switches;
expand-and-contract for API changes so that version N−1 clients keep working; what a
client can do when it learns it is old (version handshake, reload at the next navigation,
prompt, forced reload) and what each costs the user.

*The path of a request once it leaves the browser.* Authoritative DNS and how traffic is
steered (anycast, geographic and latency-based routing, conceptual); the edge node; cache
lookup; edge compute; tiered caches and origin shielding; load balancer; origin or
function; data. For every hop: who terminates TLS, who may cache, who may time out, who
may rewrite, compress, or buffer.

*Shared caches.* How a shared cache differs from the browser's private cache (Ch. 1,
Ch. 7): the cache key and its normalization; `Vary`; `s-maxage` and targeted
cache-control fields; personalized responses and the rule that whatever a response
depends on must either be in the key or forbid storage; purge by URL and by tag, and its
propagation time; stale-while-revalidate and stale-if-error at the edge; negative
caching; cold edges after a deploy and the options for warming; hit ratio by requests
versus by bytes, and why neither describes what users feel.

*Where the code runs.* Long-lived servers and containers; functions (instance lifecycle,
cold start, concurrency per instance, what survives between invocations, freezing after
the response); edge isolates (startup cost, CPU-time and API limits); the distance between
compute and data, with the round-trip arithmetic for rendering at the edge against a
database in one region; connection pools under scale-out; long-lived connections
(WebSockets and SSE from Ch. 8) through proxies: idle timeouts, draining on deploy,
stickiness, fan-out.

*The traffic layer.* Layer-4 and layer-7 balancing; health checks and what "healthy"
fails to mean; the timeout chain and why each layer's timeout must nest inside the one in
front of it; retries and amplification; proxy buffering and compression against streamed
responses; rate limiting, bot filtering, and web application firewalls as infrastructure
that can also reject real users.

*The pipeline.* CI as a dependency graph with a critical path (the Ch. 1 model, reused);
build once and promote the same artifact; preview environments and what they do not
reproduce; build-time versus runtime configuration; why nothing shipped to a browser is a
secret; secret handling in the pipeline; infrastructure described as code, and drift
(conceptual).

*Release.* Deploy versus release; rolling, blue/green, and canary rollouts; cohort
stickiness; how much traffic and time a canary needs before it can show anything (the
Ch. 9 statistics, applied); flags as the switch that separates deploy from release, and
what the place a flag or an experiment assignment is evaluated does to caching; rollback
versus roll-forward, and the list of things a rollback does not undo (cached documents,
installed service workers, data written by the new version, schema changes, clients
already running the new build).

*Cost and geography.* Cost as a variable in the design: egress, invocations, compute
time, image transformation, log volume, and how each scales with the shape of traffic
rather than the number of users; multi-region serving and failover; data residency;
correlated failure between an application and the infrastructure it shares with others.

**Depth priority:** three strands carry the chapter and get the pages: the deploy as a
state transition, shared caches, and release. Where the code runs and the traffic layer
get a mental model and one experiment each. The pipeline is a section. Cost and geography
is short. If the chapter passes 24,000 words, cut from the end of this list, not from the
start.

**Must clearly distinguish:** what the HTTP caching specifications define; what a CDN
vendor does by default (key normalization, purge speed, treatment of `Vary`); platform
heuristics (instance reuse, scaling, cold-start behavior); teaching simplifications.
Also: deploy versus release; build time versus run time; private cache versus shared
cache; the mechanism of releasing one build (this chapter) versus a programme of change
over months (Ch. 21).

**Boundaries with neighbouring chapters (do not steal, do not re-derive):**

| Topic | This chapter owns | Lives elsewhere |
|---|---|---|
| HTTP caching | Shared caches: keys, `Vary`, purge, staleness at the edge | Conditional requests and freshness mechanics, Ch. 1; cache consistency for application data, Ch. 7 |
| Service workers | The worker as one more holder of an old version | Everything else, Ch. 8 |
| Realtime | What infrastructure does to a long-lived connection | Protocols, reconnects, ordering, Ch. 8 |
| Rendering location | The runtimes and what they cost | The choice of where to compute, Ch. 11 |
| Security | TLS termination points; cache-key leaks as a delivery bug; dangling DNS; signed upload URLs | Threat model, CSP, CORS, Ch. 12; tenant isolation, Ch. 13 |
| Testing | Preview environments; checks after a deploy | Test design, Ch. 14 |
| API evolution | The skew window that makes N−1 compatibility necessary | Designing a contract that can evolve, Ch. 16 |
| Build | Consumes the artifact and its manifest | Everything that produces them, Ch. 17 |
| Observability | The signals a release gate needs; a build ID on every event | Telemetry pipelines, tracing, incident response, Ch. 20 |
| Rollouts and flags | The mechanism | Migration strategy, flag debt, Ch. 21 |
| Geography | Where the servers are | Where the users are and what they hold, Ch. 22 |

**Experiments (choose six to eight; all run on localhost with Node, no cloud account;
predict before revealing):**

1. *Two builds, one tab.* Serve build A, open it, replace it with build B and delete A's
   files, then click a lazily loaded route. Repeat with A's files retained. Repeat with
   the document cacheable for five minutes.
2. *Half a rollout.* Two origins behind a round-robin proxy, one on each build. Reload
   twenty times and count broken loads; predict the fraction first.
3. *A forty-line caching proxy.* Extend Chapter 1's delay server into a shared cache keyed
   on the URL, in front of a response that depends on a cookie. Predict what the second
   user sees. Add `Vary`, then watch the hit ratio.
4. *The 404 that outlived its cause.* Request a chunk before it is uploaded, upload it,
   request it again.
5. *Stale on purpose.* `s-maxage=10, stale-while-revalidate=60`; deploy; request at
   fifteen seconds and again immediately after. Predict which build each response carries.
6. *A buffered stream.* Send Chapter 11's streamed shell through a proxy that buffers.
   Predict time to first byte and first paint.
7. *Nested timeouts.* Client at 30 s, proxy at 10 s with one retry, origin handler at
   20 s. Predict what the user sees and how many times the origin does the work.
8. *Cold and warm.* Simulate a function by starting a process after each idle gap; record
   two hundred timings. Predict the median and the 99th percentile separately.
9. *Promote the artifact.* Build with an API base URL taken from the environment, move the
   same files to a second environment, and search the bundle.
10. *Canary arithmetic (on paper).* A base error rate, a build that doubles it, one
    percent of traffic. Predict how long before the difference can be told from noise.

**Atlas:** `ATLAS-STATE.md` is authoritative; reconcile this sketch with it before
writing. Expected by this point: a server-rendered public status page beside the
client-rendered application, authentication and tenants, a realtime channel, a service
worker, split bundles, and a team large enough to deploy several times a day. Apply the
model: draw Atlas's request path and its version populations. The property of the domain
that matters here is that responders keep Atlas open for the length of an incident, so
tab lifetimes are measured in hours and days, and the worst moment to break an old tab is
the moment its owner is in the middle of an outage. Find the problem: a burst of
chunk-load failures after every deploy, concentrated in the oldest tabs. Measure: a
client build ID on every request and error; a histogram of tab age at the time of
failure; the skew window computed from it. Change: publish order and asset retention; a
version handshake with a reload at the next navigation when no edit is in progress; an
N−1 compatibility rule for the API. Measure again. Then settle Decision 2 from Chapter 1:
quantify the cold-edge penalty after a deploy in the target environment (distant 4G
phone, cold cache) and choose between warming, tiered caching, and keeping hashes stable
for unchanged chunks (Ch. 17).

**Failure story (investigated, not announced):** a canary of a new build shows a rise in
errors and is rolled back within minutes. The error rate keeps rising for the next half
hour. Evidence to walk through in order: the server version is the old one everywhere;
errors group by client build ID, not by server version or region; the affected clients
loaded the new document during the canary, some from an edge that kept it past the
rollback, and are calling an endpoint only the new server had; a subset is pinned by the
service worker. The rollback restored the servers and left a population of new clients
with nothing to talk to. End with what was changed and what could not be: it happened
while a customer was using Atlas to manage an outage of their own.

**Measurement:** observation versus theory again. "The pipeline is green" is an
observation about the pipeline, not about what users are running. "Hit ratio is 96%"
says nothing about which 4% missed or who waited for them. "The median is unchanged"
hides a cold-start mode in the tail. Instruments: a build identifier on every request and
telemetry event; `Age`, `Cache-Status`, and `Server-Timing` to tell an edge hit from a
revalidation from an origin fetch; hit ratio split by region and by minutes since deploy;
the share of tail latency explained by cold starts; deploy markers on every chart; a
canary compared against a concurrent baseline, never against yesterday. Collection at
scale belongs to Ch. 20.

**Engineering decision (no universal winner):** where Atlas runs and who operates it.
A: an integrated frontend platform (push to deploy, previews, skew handling provided).
B: static assets on object storage behind a CDN, with rendering and the API in containers
on the company's existing cloud. C: edge-first rendering with the data in one region and
caching or replicas in front of it. D: a split, with the public status page on one model
and the application on another. Variables to name: team size and operational skill;
traffic shape (Atlas is busiest when its customers are failing); the need for long-lived
connections; tolerance for cold starts in a tool opened in emergencies; where the data
lives and who regulates it; the cost curve at ten times the traffic; what leaving would
cost; and whether Atlas may share a provider and a region with the systems whose
incidents it reports. A second, smaller decision belongs in the Atlas section: what to do
with a client that is known to be old.

**What would change your mind:** concrete evidence in both directions, for example
measured tab lifetimes far shorter than assumed; a cold-start share of tail latency above
or below a stated threshold; a provider outage that took Atlas down together with its
customers; an egress bill that overtakes the cost of an engineer.

**Required escalating code example:** `import("./detail.3f9a2c.js")` in a tab opened
before a deploy → the same call with old assets retained → the same call when the client
has already been told it is old. A second, shorter ladder on one header:
`Cache-Control: max-age=300` on the document → `no-cache` → `s-maxage=60,
stale-while-revalidate=600`, asking each time which build a user gets one minute after a
deploy.

**Required diagrams (within the width and height limits):** the request path with the
owner of TLS, caching, and timeouts marked at each hop; a version timeline (client builds
above, server builds below) through a rollout and a rollback; publish order for an atomic
deploy; anatomy of a cache key; an instance lifecycle with cold start, warm reuse, and
freeze; the timeout chain; the pipeline as a dependency graph with its critical path; a
canary split with sticky cohorts; compute-to-data round trips for edge versus regional
rendering.

**Required math:** the skew window as the maximum of several lifetimes, not their sum
(critical-path thinking again); the expected fraction of broken loads during a rolling
deploy; the number of requests a canary needs to distinguish a doubled error rate from
noise; round trips × RTT for rendering far from the data; a three-term cost model and
where each term bends.

**Atlas target by end of chapter:** every asset referenced by a document still in
circulation stays fetchable for a stated retention period; documents are published last;
every request carries a build ID; old clients are detected and reloaded at a safe moment;
the API honours N−1 clients; releases go through a canary with a written abort rule; the
hosting decision is recorded with its variables; Decision 2 is closed or superseded. New
decisions continue the numbering in `ATLAS-STATE.md`.

**Assumptions to surface:** a deploy is an instant; there is one version in production; a
green pipeline means users have the new build; rollback restores the previous state; a
cache key is the URL; the cache holds what the origin would say now; an environment
variable is a runtime setting; nothing sits between the browser and our server; a
function has no startup and no memory; the edge is close to the data; our infrastructure
fails independently of our customers'.

**Promises to make to later chapters:** release-health telemetry, tracing a request
across the layers named here, and incident response (Ch. 20); rollouts and flags as
instruments of migration, and the cost of flags left behind (Ch. 21); users far from
every region and on networks that defeat all of this (Ch. 22); long streamed responses
through these layers (Ch. 23); release and rollback
rehearsal in the production review (Ch. 24); defending the hosting decision (Ch. 25).
The closing section hands the next chapter its question.

**Primary sources (every RFC number checked against the RFC Editor's index on
2026-12-25):** RFC 9110 (HTTP Semantics, which lists 404 among the status codes a cache
may store heuristically: the basis of Experiment 4) and RFC 9111 (HTTP Caching: the
shared-cache rules, cache keys and `Vary`, `s-maxage`); RFC 5861 (stale-while-revalidate
and stale-if-error, Informational); RFC 8246 (`immutable`); RFC 9211 (`Cache-Status`); RFC
9213 (targeted cache control, which defines `CDN-Cache-Control`); the Server Timing
specification (W3C Working Draft); WHATWG HTML on module script fetching and the host hook
behind `import()`; the Minimum Common Web API from WinterTC (Ecma TC55), an Ecma Standard
since December 2025; provider documentation for any vendor behavior cited, dated and
labelled as such.

**Verified and not verified:** every RFC number in the first draft was correct. Not
verified: every vendor default this spec alludes to (purge propagation, key normalization,
how long a 404 is kept, and cold-start figures such as the second and a half in the list
of breaks). Those numbers are illustrative until measured in an experiment or cited from
dated provider documentation.

**Decisions (Aditya, 2026-12-25; these were the draft's open questions):** (1) The title
stays "Delivery, Cloud, and Release". (2) Signed upload URLs and dangling-DNS takeover are
taught here as delivery mechanics, with the threat model left to Ch. 12. (3) Cost and
geography stays a short section with its three-term cost model, and remains the first
thing cut if the chapter runs long.
