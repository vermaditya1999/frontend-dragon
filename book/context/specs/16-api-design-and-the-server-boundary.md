# Detailed spec: Chapter 16, API Design and the Server Boundary

*Draft of 2026-12-25, not yet reviewed by Aditya. Written at the level of the Chapter 1
exemplar in `../CHAPTER-SPECS.md`, in the twenty-five-chapter numbering. Sources checked
and open questions settled 2026-12-25; see the end.*

**Why the chapter exists:** the frontend's most consequential interface is the one it
does not own alone. Chapters 7 and 8 teach the client's half of the conversation with a
server; nothing so far teaches how to design the conversation. A senior frontend engineer
is the first and most demanding client of every API their product has, and an architect
is expected to sit in the review where its shape is decided and to know what each choice
will cost three years later.

**Scope rule:** the contract between a frontend and the systems behind it: what it
promises, how it fails, and how it changes. Seen from the client's side of the table,
with enough of the server's side to negotiate. Out of scope: database schema design,
service decomposition, backend frameworks, the internals of any gateway product.

**Opening question:** *What is on page two?* Do not answer "items twenty-one to forty."
Show that the question has no answer until the contract says what a page is, what order
means, and what happens when the list changes between two requests, and that most APIs
have never said.

**The scene:** a major outage. Incidents are being opened every few seconds. A responder
scrolls the incident list and Atlas asks for the second page. An incident they have just
read reappears at the top of it; another, opened a minute ago, is never shown at all.
Nobody has deployed anything. Hold the explanation back until the naive model has been
stated.

**Naive model (respect it):** an API is a set of functions the server exposes. The
frontend calls one and receives the data; the types say what the data looks like. It is
a good model: it is how the documentation reads, how the generated client feels, and it
is true for as long as nothing is changing, nothing fails, and both sides were built on
the same day.

**Break the model (each one reproducible on localhost):** offset pagination repeats and
skips items when rows are inserted or deleted between requests; sorting on a key that is
not unique reorders ties between requests with no writes at all; a write times out on
the client after succeeding on the server, and the retry applies it twice; two responders
load the same incident and the second save silently erases the first; the generated type
says a status is one of two strings and the server sends a third; a field documented as
never null is null for records older than the rule; a renamed field breaks old clients
if the server goes first and new clients if it goes second; a list of twenty incidents
that needs each assignee's name becomes twenty-one requests; the fix for that sends four
hundred kilobytes to a phone; a response with status 200 carries an error, and a 502
carries a page of HTML that the client tries to parse as JSON; an identifier above 2^53
comes out of `JSON.parse` as a different identifier; `{"assignee": null}` and `{}` mean
different things to the server and the same thing to the client's types; an incident
hidden from the list is returned in full to anyone who asks for it by number.

**Model to develop, covering at least:**

*A contract is a set of promises between programs deployed at different times.* What an
API can promise: shape, meaning, order, consistency, failure behavior, timing,
authorization, and stability. The promises nobody wrote down that clients depend on
anyway, so that with enough clients every observable behavior becomes part of the
contract. The reader that tolerates what it does not understand, and the limits of
tolerance. Compatibility as a property of a change and a reader together, never of the
change alone.

*Styles as a design space.* Resources over HTTP, and what HTTP supplies when it is used
as designed (safe and idempotent methods, status codes, caching, conditional requests);
graph queries, where the client chooses the shape, and what that moves or removes (URL
caching, the N+1 problem relocated to the server, query cost, partial errors);
procedure calls and framework server functions, where types are shared by construction
and deploys become coupled. Compare along named variables: who decides the shape,
cacheability, coupling, evolvability, number of clients, the team boundary. A design
space, not a ranking, as in Ch. 6.

*Types across the wire.* The schema as the source of truth, and code generated from it.
What a generated type proves (the client agreed with the schema when it was built) and
what it does not (that the server agrees now, or that the data does). Decoding at the
boundary into the model of Ch. 4, so that unknown data becomes a value the program
handles on purpose. Open and closed enumerations; unknown fields; absent, null, and
empty as three states. Representations: identifiers as opaque strings, 64-bit integers,
instants against local dates against durations, money as minor units with a currency,
decimals, binary. JSON's actual data model.

*Reading collections.* Offset, page token, and keyset cursor; the total order every
scheme needs and the tiebreaker that supplies it; what each promises under concurrent
writes; opaque cursors; total counts and what they cost; how the interface wanted
(infinite scroll, jump to page, "new items" indicator) constrains the scheme. Filtering,
sorting, search. Sparse fields, expansion, embedding. N+1, batching, and the request
graph of a screen as a critical path (Ch. 1).

*Writing.* Idempotency keys as the server's half of the durable intent of Ch. 8. Replace
against patch; merge patch against a list of operations. Lost updates and conditional
writes with a version or an entity tag. Commands against field edits: when the domain
has a state machine (Ch. 4), the API should expose its transitions. Validation errors a
form can map to fields. Long-running operations as a resource to poll or subscribe to.
Bulk writes and partial success.

*Failure as part of the contract.* A taxonomy by who can act: the program, the user, a
retry, nobody. One error envelope. The outcome a client cannot know (the timeout) and
what the contract must offer because of it. Retry policy as a promise: which operations,
after how long, with what backoff and jitter, and the server's signals for it. Rate
limits. Partial success. Errors that come from machines in between and are not your API
at all.

*Evolution.* What is additive and what breaks: removing, renaming, tightening, changing
meaning, changing a default order, and adding a value to an enumeration that some client
treats as closed. Versioning schemes and what each costs to keep. Deprecation backed by
evidence of who still calls what. Expand and contract across deploys. Schema comparison
and contract tests in the pipeline (Ch. 14 for the testing craft).

*Who owns the boundary.* Backend-for-frontend and aggregation layers: what they buy,
where they run, who is paged for them. Design-first against code-first. The observation
that an API's shape follows the shape of the teams on either side, kept short here and
developed in Ch. 19.

*The realtime contract.* Events against state; ordering and delivery guarantees;
sequence numbers and resumption; snapshot followed by deltas; reconciling a stream with
request and response through resource versions. Ch. 8 owns the client's machinery.

*Authorization in the shape.* Checks per object and per field as the server's duty;
responses that say what the caller may do, so the interface does not reimplement policy;
what the difference between "not found" and "forbidden" reveals. The threat model is
Ch. 12's.

**Depth priority:** five strands carry the chapter and get the pages: the contract as
promises, types across the wire, reading collections, failure, and evolution. Writing is
a full section that leans on Ch. 8. Styles are a disciplined comparison of a few pages.
Ownership, the realtime contract, and authorization are short sections that point
elsewhere. If the chapter passes 24,000 words, cut from the end of this list.

**Must clearly distinguish:** what HTTP's specification defines (method semantics,
status codes, conditional requests); what other standards define (problem details, patch
formats); conventions that are widely followed and nowhere specified (most pagination,
most error envelopes); a particular framework's or gateway's behavior; teaching
simplifications. Also: documented behavior versus observed behavior; build time versus
run time for a type; a breaking change versus a change that breaks someone.

**Boundaries with neighbouring chapters (do not steal, do not re-derive):**

| Topic | This chapter owns | Lives elsewhere |
|---|---|---|
| Client data layer | What the server must promise for it to work | Races, cancellation, client caches, optimistic updates, Ch. 7 |
| HTTP caching | Cacheability as a property of a design | Mechanics, Ch. 1 and Ch. 7; shared caches, Ch. 18 |
| Offline and sync | Idempotency keys, conditional writes, event guarantees | Durable intent, reconnection, convergence, Ch. 8 |
| Modeling | The wire as the place a model is decoded | State machines, invariants, types as models, Ch. 4 |
| Rendering location | The request graph of a screen | Where it is fetched and rendered, Ch. 11 |
| Security | Authorization visible in the contract | Threat model, CORS, Ch. 12; tokens, sessions, tenant isolation, Ch. 13 |
| Testing | Contract tests and schema comparison as checks | Test design, Ch. 14 |
| Interfaces between engineers | The same principles across a network | Component and library APIs, Ch. 15 |
| Version skew | The compatibility rules | Deploy order and the skew window, Ch. 18 |
| Organization | That ownership of the boundary is a decision | Team boundaries, Conway's Law, Ch. 19 |
| Observability | Request identifiers and decoder failures as signals | Tracing and telemetry, Ch. 20 |
| Deprecation | The mechanism of a non-breaking change | Retiring an endpoint as a migration, Ch. 21 |
| Presentation of values | The wire format of time and money | Locales, zones, currencies on screen, Ch. 22 |
| Model endpoints | Nothing | Streamed, non-repeatable responses, Ch. 23 |

**Experiments (choose six to eight; a small in-memory incident API on localhost;
predict before revealing):**

1. *Page two while the list grows.* Insert an incident every second; fetch page one,
   wait five seconds, fetch page two by offset. Predict the duplicates. Repeat with
   deletions. Repeat with a cursor on creation time and identifier.
2. *The tie.* Sort by a timestamp with one-second resolution and several equal values;
   fetch the pages repeatedly with no writes.
3. *The timeout that succeeded.* The server applies a write and delays its reply past
   the client's timeout; the client retries. Predict the final state. Add a key.
4. *Two responders.* Both read, both save a full replacement with a different field
   changed. Predict what survives. Add a precondition.
5. *The status that did not exist.* An old client with an exhaustive `switch` receives a
   new value. Predict what it renders. Decode with an explicit unknown case.
6. *Twenty-one requests.* A list and one request per row, at 150 ms each way, over
   HTTP/1.1 and over HTTP/2, then embedded. Predict each total from the critical path.
7. *The big number.* `JSON.parse('{"id": 9007199254740993}')`.
8. *Rename a field.* Two server builds and two client builds: predict which of the four
   pairings work. Then do it in three deploys.
9. *An error from someone else.* A proxy answers 502 with HTML and the client calls
   `res.json()`. Predict the message the user reads.
10. *Null, absent, empty.* Send `{"assignee": null}` and `{}` as a merge patch. Predict
    the stored value after each.

**Atlas:** `ATLAS-STATE.md` is authoritative; reconcile this sketch with it. The API began
in Chapter 1 as one array and one patch, and has grown by accretion through fifteen
chapters. Apply the model: write down what the incident API promises today, and notice
that most answers are "nothing; it happens to." Find the problem: the list repeats and
drops incidents under a high rate of new incidents, which is exactly when the list is
being read. Measure: replay an outage's write rate and count repeated and missing
identifiers per session. Change: a keyset cursor over creation time and identifier, opaque
to the client; a "new incidents" indicator in place of a list that shifts under the
reader; status changes as conditional commands that follow the Ch. 4 state machine;
identifiers as strings and instants in one format; one error envelope; a schema in the
repository with generated types and a decoder at the boundary; a schema comparison in the
pipeline with a written compatibility policy. Measure again.

**Failure story (investigated, not announced):** the backend adds a status,
`mitigated`, in a change reviewed as additive and therefore safe. Within the hour
responders report incidents disappearing from the board. Walk the evidence: the count in
the header, which the server computes, disagrees with the rows on screen; only incidents
with the new status are missing; only some responders are affected, and they are the
ones whose tab has been open since before the frontend that knows the new status was
released; the board groups by a lookup generated from the enumeration, and a value
outside it lands in a column that is never rendered. The types said this could not
happen, and they were right about the day they were built. The change was additive and it
broke a reader that had been told the set was closed. End with the two repairs (decode
unknown values into a case that is drawn; state in the contract that enumerations are
open) and with the question this leaves for Ch. 18: how long can an old tab live?

**Measurement:** observation versus theory. "The types compile" is an observation about
a build, not about a server. "No 5xx" is not "no failures" when errors travel inside a
200. Instruments: decoder failures, unknown fields, and unknown enumeration values
reported by client build; repeated and missing keys in paged lists; requests and
waterfall depth per screen; bytes delivered against bytes read; errors by class from the
taxonomy; retries and replayed idempotency keys; calls per endpoint by client build, as
the evidence a deprecation needs; latency per endpoint seen from the client beside the
server's own figure. Collection at scale is Ch. 20.

**Engineering decision (no universal winner):** how Atlas's frontend talks to what is
behind it as clients and teams multiply. A: resources over HTTP with a schema and
generated types. B: a graph gateway. C: typed procedure calls bound to the frontend
framework. D: a backend-for-frontend owned by the frontend team in front of the services.
Variables to name: the number and kinds of clients (application, public status page, a
mobile app later, customers' integrations); who owns the backend; how much deploy
coupling the team can accept; which responses must be cacheable by URL at the edge; how
much the data needs of screens differ; tooling and skills. A second decision: the
versioning policy, additive-only with dated deprecations against explicit versions.

**What would change your mind:** a second client with different data needs; measured
waterfall depth on the main screens above a stated limit; the first third-party
consumer; the rate of incidents caused by contract changes; the measured ratio of bytes
sent to bytes read.

**Required escalating code example:** `fetch("/api/incidents?page=2")` → the same call
while incidents are being created → `?after=<cursor>` → what the cursor has to contain →
the same cursor over a key that is not unique. A second ladder: `type Status = "open" |
"resolved"` with an exhaustive `switch` → the server sends `"mitigated"` → a decoder with
an unknown case. A third, one line long: the large identifier through `JSON.parse`.

**Required diagrams (within the width and height limits):** an offset window over a list
with an insertion at the head and a deletion, showing the repeat and the skip; a keyset
cursor walking a total order; the request waterfall for N+1, batched, and embedded; the
four pairings of a rename, and the three deploys of expand and contract; a write applied
and its response lost; a lost update with and without a precondition; the failure
taxonomy as a tree keyed on who can act; where a type is true, from schema through
generation to the decoder at run time; an event stream with sequence numbers and a gap.

**Required math:** expected repeats under offset pagination as insertion rate × time
between requests, bounded by page size; N+1 latency as a critical path under a
connection limit and under multiplexing; the 2^53 boundary; retries compounding across
layers; bytes read over bytes sent.

**Atlas target by end of chapter:** the contract is a schema in the repository and the
single source of types; responses are decoded at the boundary and unknown values are
handled on purpose; the incident list is keyset-paginated over a stable total order;
status transitions are conditional commands; creates carry idempotency keys; one error
envelope; identifiers are strings and instants have one format; the pipeline compares
schemas against a written compatibility policy; every call carries a request identifier.
New decisions continue the numbering in `ATLAS-STATE.md`.

**Assumptions to surface:** page two is items twenty-one to forty; the order is the
order; a 200 means it worked; a timeout means it did not happen; the types describe the
data; an additive change is a safe change; the client and the server are deployed
together; null means the same as absent; an identifier is a number; hiding it in the
interface hides it; the frontend is the API's only client; the documentation is the
contract.

**Promises to make to later chapters:** the compatibility rules meet deploy order and
old tabs (Ch. 18); who owns the boundary, as an organizational question (Ch. 19); tracing
a request across it and collecting the decoder's signals (Ch. 20); retiring an endpoint
as a migration (Ch. 21); putting wire values in front of people in other locales
(Ch. 22); responses that stream and do not repeat (Ch. 23); the contract in the
production review (Ch. 24).

**Primary sources (every RFC number checked against the RFC Editor's index on 2026-12-25;
check the drafts again at writing time):** RFC 9110 (HTTP Semantics: safe and idempotent
methods, status codes, conditional requests); RFC 9457 (Problem Details for HTTP APIs,
which obsoletes RFC 7807); RFC 7396 (JSON Merge Patch, in which a null member removes the
target's member and an empty object changes nothing) and RFC 6902 (JSON Patch); RFC 8259
(JSON) and RFC 7493 (I-JSON, which says an integer beyond 2^53 − 1 in magnitude cannot be
expected to arrive exact, and recommends strings); RFC 3339 (timestamps), now updated by
RFC 9557; RFC 8288 (Web Linking); RFC 6585 (428 Precondition Required and 429 Too Many
Requests); RFC 8594 (the Sunset field, Informational) and RFC 9745 (the Deprecation field,
March 2025); the idempotency-key header and the RateLimit fields, which are still
Internet-Drafts and not RFCs (`draft-ietf-httpapi-idempotency-key-header-09` and
`draft-ietf-httpapi-ratelimit-headers-12`); the GraphQL specification on responses,
errors, and nullability (latest release: September 2026); the OpenAPI Specification
(3.2.1) and JSON Schema (2020-12); Protocol Buffers' rules for updating a message type, as
a worked example of a schema language designed for evolution.

**Verified and not verified:** every RFC number in the first draft was correct; the
Deprecation field's RFC, left unnamed there, is 9745. `JSON.parse('{"id":
9007199254740993}')` was run and returns 9007199254740992. The merge-patch behavior in
Experiment 10 matches RFC 7396's own examples. Not verified: this spec names no vendor's
or framework's behavior; the chapter will, and each such claim needs a dated source.

**Decisions (Aditya, 2026-12-25; these were the draft's open questions):** (1) The chapter
stays at position 16, after Chapter 15. Its failure story raises the old-tab question and
hands it to Ch. 18; it must not explain old tabs itself. (2) Graph queries get the
comparison of a few pages, as specified; no gateway is built for Atlas. (3) Customers'
integrations and webhooks stay a variable in the engineering decision and get no section
of their own.
