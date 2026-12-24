# Detailed spec: Chapter 23, Interfaces for Non-Deterministic Systems

*Draft of 2026-12-25, not yet reviewed by Aditya. Written at the level of the Chapter 1
exemplar in `../CHAPTER-SPECS.md`, in the twenty-five-chapter numbering. Sources checked
and open questions settled 2026-12-25; see the end.*

**Why the chapter exists:** every model in this book so far has assumed a backend that
answers the same question the same way, finishes its answer, and can be believed about
its own data. An interface built on a language model can assume none of the three. The
chapter is late in the book because it is a stress test of what came before: cache
identity, streaming, trust boundaries, testing, cost, and the state machine of a request
all have to be reopened.

**Scope rule:** the interface and its boundary with a model: the stream, the rendering,
the state, the trust, the cost, and the placement of inference. Written to outlast the
products it mentions. No part of the argument may depend on one provider's API, a model's
name, or a price; such things appear as dated examples and are labelled like vendor
behavior in Ch. 18. Out of scope: writing prompts, training and fine-tuning, retrieval
pipelines and vector stores, agent frameworks, and the use of models to write code.

**Durability rule for experiments:** every experiment runs against a local fake model
server, a Node script that replays scripted token streams with configurable delays, cuts,
randomness, and injected content. No account, no key, no cost, and the same result in
ten years.

**Opening question:** *When is the answer finished?* Do not answer "when the stream
ends." Show that a stream can end for at least five reasons that look identical on the
wire up to the last byte, that only one of them means finished, and that the interface
has to know which.

**The scene:** 03:12. A responder opens an incident and asks for a summary. Words begin
to appear. Partway through a sentence about the cause, they stop. The responder waits a
moment, copies the paragraph into the public status update, and publishes it. Hold back
which of the five endings it was until the naive model has been stated.

**Naive model (respect it):** a model endpoint is an API like any other: send a request,
receive a response, render it. Streaming is a better loading state. It is a good model:
it is an HTTP request, and everything in Ch. 7 still applies to it.

**Break the model (each one reproducible against the fake server):** the same request sent
twice returns two different answers, so a cache keyed on the request no longer identifies
a response and a snapshot test cannot pass twice; a stream stops because the answer is
complete, because a length limit was reached, because a proxy's idle timeout fired (Ch.
18), because the model declined, or because the connection dropped, and a loop that reads
until the stream closes treats all five as success; a status of 200 arrives, then tokens,
then an error; a two-byte character is split across two chunks and decodes as two
replacement characters; `**root cau` renders as literal asterisks and then snaps to bold,
a half-open code fence swallows the rest of the page, and a table reflows on every token;
structured output is unparseable until its last brace; the user presses Stop, the request
is aborted in the browser, and generation continues upstream; a dropped connection is
retried and the conversation now holds two different half answers; the summary contains an
image whose URL carries the incident's contents to another server the moment it renders;
the timeline the model was given contains a sentence that reads as an instruction, and the
model follows it; auto-scroll fights a reader who scrolled up, and a live region announces
every token; the provider updates the model and behavior changes with no change in the
repository; a fluent, confident summary names the wrong service.

**Model to develop, covering at least:**

*What kind of backend this is.* Slow in proportion to the length of its answer,
stochastic, priced per unit of text in and out, sometimes wrong without signalling it,
and replaced underneath you on someone else's schedule. The minimum mechanics the reader
needs and no more: tokens, a context window, generation as repeated sampling of the next
token (which is why it streams, why it is slow, and why it varies), stop reasons, and why
a conversation is resent in full on each turn. Two pages, labelled a teaching
simplification.

*The stream as a protocol.* Server-sent events and fetch streams; typed events (text
deltas, tool-call deltas, usage, stop reason, error); "finished" as a message, never as
the absence of bytes; decoding text that arrives in arbitrary chunks; backpressure, and
what happens when rendering is slower than arrival; cancellation that reaches the
machine doing the work; generation that outlives the request, owned by the server and
subscribed to by identifier, as the design that makes resumption possible; the timeout
chain and buffering proxies of Ch. 18 applied to a response that lasts a minute.

*Rendering text that is not finished.* Markdown was not designed to be parsed by prefix.
Strategies and their costs: reparse the whole buffer on every token (quadratic over the
stream); keep completed blocks stable and reparse only the last; close open constructs
provisionally; hold back an ambiguous tail. Layout stability for content that grows
(Ch. 2). Coalescing arrivals to frames (Ch. 3, Ch. 9). Scroll that follows the stream
until the reader moves. Partial structured output and progressive display of fields.
Sanitizing what is rendered on every partial render. Selection and copy while text is
still arriving.

*A conversation is not a request.* The lifecycle of a generation as a state machine in
the manner of Ch. 4: submitted, streaming, proposing an action, awaiting approval,
executing, and four distinct endings (complete, stopped by the user, cut off, failed).
Messages as an append-only log; persistence and several tabs (Ch. 8); regeneration and
branches; what an edit invalidates. Retries: generating again is safe and not a repeat,
executing an action again is neither unless it carries a key (Ch. 16). Context that is
trimmed or summarized, as behavior the user can see.

*Trust.* Model output is untrusted input twice over. For rendering: generated markup,
links, and images, and the request an image makes when it is drawn (Ch. 12 for the
defenses). For action: a model that has read untrusted content and holds a capability
cannot be relied on to tell data from instruction, so the controls live outside it:
least privilege for tools, confirmation that shows the exact change, undo, destinations
on an allowlist, and separating the part that reads untrusted text from the part that
holds authority. What leaves the tenant when a request is sent. The provider key stays
on the server.

*Being wrong.* There is no error to catch when the answer is fluent and false. Design
for the cost of checking: provenance the reader can follow back to the source, generated
text visibly distinct from recorded fact, drafts that a person edits before anything is
committed, explicit refusal and failure states. Automation bias as this chapter's
human-perception thread: at three in the morning people believe well-formed sentences.

*Latency as several numbers.* Time to first token, rate of arrival, total duration, and
which of them the user experiences. What streaming buys (reading starts sooner) and when
it buys nothing (short answers, structured output, answers useless until whole). Showing
progress through multi-step work. Interruptibility. Budgets and fallbacks.

*Testing and evaluation.* What remains deterministic and is tested as in Ch. 14: the
stream parser, the state machine, the renderer on recorded streams, the sanitizer, the
permission logic, all with injected faults. What does not: quality of output, assessed
by a set of cases and graders with a pass rate that is a distribution (the Ch. 9
statistics). Regression across prompt and model versions; releasing a model or prompt
change as a canary (Ch. 18); signals from use, such as accept, edit, and discard.

*Cost and limits.* Cost as tokens in and out times price, per request, and how resending
a growing conversation makes it grow faster than the number of turns. Rate limits and
queues; budgets per tenant; degrading on purpose to a smaller model, a shorter context,
or no feature. Demand that peaks when customers are failing.

*Where inference runs.* A provider behind your own endpoint, your own infrastructure, the
edge, or the device (WebGPU and WebAssembly from Ch. 10; models supplied by the browser,
dated and labelled). The placement question of Ch. 11 asked again with new variables:
quality, privacy, cost, download size, the device floor of Ch. 22, and working offline.

*Accessibility.* A policy for announcing streamed text (by sentence or on completion,
never by token); focus that is not stolen; a Stop control reachable by keyboard; reduced
motion; reading order when content is inserted above.

**Depth priority:** three strands carry the chapter and get the pages: the stream as a
protocol, rendering unfinished text, and trust. State and being wrong are full sections.
Evaluation is a section that leans on Ch. 9 and Ch. 14. Cost is short. Placement is the
engineering decision. Accessibility is woven through rendering and closed with a short
section. If the chapter passes 24,000 words, cut placement to the decision alone.

**Must clearly distinguish:** what the HTTP, server-sent events, Streams, and Encoding
specifications define; what a provider's API does today; what a browser's built-in
facilities do today; teaching simplifications about how models work. The five kinds of
claim need one careful extension here: a statement about what a model does is an
observation about one version, weaker than a browser heuristic, and must be written that
way. Also: generated versus recorded; proposed versus executed; cut off versus complete;
"the model was told not to" versus a control.

**Boundaries with neighbouring chapters (do not steal, do not re-derive):**

| Topic | This chapter owns | Lives elsewhere |
|---|---|---|
| Layout | Stability of text that grows | Layout, scroll anchoring, Ch. 2 |
| Scheduling | Coalescing tokens to frames | The event loop, Ch. 3; measurement, Ch. 9 |
| State | The generation lifecycle as a machine | State machines and invariants, Ch. 4 |
| Assistive technology | Announcing a stream | Live regions, focus, Ch. 5 |
| Server state | What breaks when responses do not repeat | Cancellation, cache identity, Ch. 7 |
| Realtime | Resumable generation, conversation persistence | Protocols, reconnection, storage, Ch. 8 |
| On-device compute | Inference as a placement choice | WebGPU and WebAssembly, Ch. 10 |
| Streaming | A stream of data into a live interface | Streamed documents, placement of rendering, Ch. 11 |
| Security | Model output and tool authority as new sources of risk | Injection defenses, CSP, sanitization, privacy, Ch. 12 |
| Testing | Evaluation where assertion fails | Test design, fault injection, Ch. 14 |
| Contracts | Tool calls and streamed errors as a contract | API design, idempotency, Ch. 16 |
| Infrastructure | Long streams and model versions through it | Proxies, timeouts, secrets, canaries, cost, Ch. 18 |
| Telemetry | What to record about a generation | Collection and tracing, Ch. 20 |

**Experiments (choose seven to nine; all against the fake model server; predict before
revealing):**

1. *Is it finished?* Three streams that deliver the same bytes and then end: complete,
   cut by a limit, cut by an idle timeout. Read each with a loop that runs until the
   stream closes. Predict what the interface shows.
2. *The split character.* Stream text with accents and an emoji in chunks that divide a
   character, decoding each chunk separately. Predict the output. Decode as a stream.
3. *Half a Markdown.* Render the buffer through a Markdown parser on every token and
   freeze at chosen prefixes: an unclosed emphasis, an unclosed fence, a growing table.
   Predict each frame. Then time the reparse over four thousand tokens.
4. *Tokens faster than frames.* Two hundred tokens a second with one state update per
   token, then coalesced per frame. Predict main-thread time and dropped frames.
5. *Stop.* Abort the request in the browser and watch the fake server's counter. Predict
   whether it stops. Propagate the abort.
6. *The picture that phones home.* The scripted answer contains an image whose address
   includes text from the prompt. Render it. Predict the Network panel. Add a policy.
7. *The helpful email.* The timeline contains a sentence phrased as an instruction and
   the scripted model emits a tool call that acts on it. Predict what a loop that
   executes tool calls does. Add least privilege and a confirmation that shows the change.
8. *Retry.* Drop the connection halfway and retry automatically with randomness on.
   Predict the contents of the conversation. Redesign as resume-by-identifier.
9. *The scroll fight.* Scroll up while a naive follow-the-stream scroll is running.
10. *The same question twice.* Send one request twenty times with randomness on, then
    write a snapshot test for it. Replace it with a graded case and work out, on paper,
    what eighteen passes in twenty does and does not show.
11. *The bill (on paper).* Ten turns over a thirty-thousand-token timeline resent each
    turn. Predict the total before adding it up.
12. *Listen to it.* Put a polite live region on the streaming container and turn on a
    screen reader.

**Atlas:** `ATLAS-STATE.md` is authoritative; reconcile this sketch with it. The
feature: summarize an incident from its timeline and draft the postmortem. The timeline
contains text Atlas did not write: customers' emails, alerts from integrations, pasted
chat. Apply the model: draw the path of a token from the provider through Atlas's own
endpoint and the layers of Ch. 18 to the screen, the lifecycle as a state machine, and
the trust boundaries, marking what is untrusted and what authority the assistant holds.
Find the problem: responders are pasting cut-off summaries into public status updates,
because cut off and complete look the same. Measure: the share of generations that end
without a completion event; time to first token and total duration in the target
environment; main-thread time per token. Change: four endings shown differently and
derived from protocol events; block-stable rendering coalesced per frame; summaries as
drafts with links back to the timeline entries they rest on; insertion into a status
update only from a complete draft and only after a person has edited it; no tool that
changes state without a confirmation showing the exact change; a link and image policy;
a budget per tenant and a fallback when the limit is reached. Measure again. The
assistant can be switched off for a tenant and Atlas loses nothing else.

**Failure story (investigated, not announced):** during a customer's outage their
incident is marked resolved and the public status page says so, while the outage
continues. Walk the evidence: the audit log attributes the change to a responder, through
the assistant; the responder asked only for a summary. First hypothesis, a compromised
account: the session is the responder's own. Second, a synchronization fault: the event
order is clean. The tool-call record shows the model proposing a status change, and the
timeline shows why: an automated email from a monitoring vendor, quoted in full, ending
with a line that says the alert has cleared and the incident should be closed. Nobody
attacked anything. A capability to change status had been added the sprint before,
behind a confirmation that said "Apply suggested update?" and did not say what the update
was, and at that hour the responder pressed Enter. End with what changed (authority
removed for anything derived from content; confirmation that shows the change; a typed
confirmation for anything public) and what cannot be changed: the model will sometimes
follow text it was only meant to read, and the design has to hold when it does.

**Measurement:** observation versus theory. "Average latency is six seconds" adds time
to first token to a duration that depends on answer length, and describes neither. "The
evaluation passed" on twenty cases supports very little. "The model was instructed not
to" is not evidence of anything. Instruments: time to first token, inter-token interval,
and total, as distributions; stop reasons, with the cut-off and failed shares; whether a
cancellation stopped work upstream; main-thread time and dropped frames while streaming;
tokens in and out and cost per feature per tenant; accepted, edited (and by how much),
and discarded drafts; pass rates with intervals by prompt and model version; actions
proposed, approved, and later reversed; rate-limit rejections. Collection is Ch. 20.

**Engineering decision (no universal winner):** where the assistant's inference runs,
and what it may do. Placement. A: a hosted provider behind Atlas's endpoint. B: a model
run on Atlas's own infrastructure. C: on the responder's device. D: chosen per tenant.
Variables to name: sensitivity and residency of each tenant's data; the quality the task
needs; latency; cost per incident at the peak of an outage; the phones responders carry;
the team's ability to operate a model; and whether the provider fails together with the
customers' systems, which is why the assistant must be optional. Authority. Drafts only;
proposals that a person confirms; autonomy for actions that are cheap to reverse.
Variables: reversibility, who sees the result, and the audit trail.

**What would change your mind:** drafts that are published nearly unedited, or nearly
rewritten; a cut-off share above a stated threshold; a tenant whose contract keeps data
in a region; an on-device model within a stated distance of the hosted one on the
evaluation set; the rate at which approved actions are reversed.

**Required escalating code example:** a loop that reads the response body and appends
each decoded chunk to the page → a character split across chunks → the loop ends: was
that completion? → the buffer rendered as Markdown at the prefix `**root cau` → the same
rendering when the buffer contains an image tag with an error handler. Five steps, one
broken assumption each.

**Required diagrams (within the width and height limits):** the path of a token from
provider to pixel, with the places it can stall or be cut; the generation lifecycle with
its four endings; a stream on a time axis showing first token, deltas, a tool call,
usage, and stop; stable blocks and a live tail in incremental rendering; the trust
boundary from untrusted content through the model to the renderer and to the tool
executor, with authority marked; generation owned by the server and subscribed to by
clients; context growing turn by turn; the placement options with what data crosses
which line; a confirmation that shows a change against one that does not.

**Required math:** waiting as time to first token plus reading, against total duration,
with arrival rate compared to reading speed; reparse cost summed over a stream, quadratic
against linear; tokens across the turns of a conversation that resends its history; the
interval around a pass rate for small numbers of cases (Ch. 9, applied).

**Atlas target by end of chapter:** the assistant sits behind Atlas's own endpoint; a
generation is a state machine with four visible endings; Stop reaches the provider;
rendering is coalesced, block-stable, and sanitized, under a link and image policy;
output is a draft with provenance and is never published unedited; nothing changes state
without a confirmation that shows the change; a set of evaluation cases runs on every
prompt or model change; each tenant has a budget and a switch. New decisions continue the
numbering in `ATLAS-STATE.md`.

**Assumptions to surface:** the same request gives the same response; a response is
complete when it stops arriving; a 200 means success; text from our own backend can be
trusted; data and instructions are different things; a retry repeats; a test that passed
will pass; latency is one number; the model we tested is the model that answers; fluent
means correct; a confirmation dialog is a control; cost follows the number of users.

**Promises kept from earlier chapters:** long streamed responses through the delivery
layers (Ch. 18); inference on the substrate of Ch. 10; responses that stream and do not
repeat, as a contract (Ch. 16).

**Promises to make to later chapters:** the assistant in the production review:
security, accessibility, cost, and the switch that turns it off (Ch. 24); defending its
placement and its authority (Ch. 25).

**Primary sources (existence and current versions checked on 2026-12-25; check again at
writing time):** the HTML Standard on server-sent events (section 9.2); the Streams,
Fetch, and Encoding standards (backpressure, abort, and the `stream` option of
`TextDecoder`); the CommonMark specification (0.31.2), for why a prefix is ambiguous;
WAI-ARIA 1.2 on live regions; the OWASP Top 10 for LLM Applications (2025 edition, in
which prompt injection is LLM01, improper output handling LLM05, and excessive agency
LLM06), as a checklist to compare against; Greshake and others, "Not what you've signed up
for" (arXiv:2302.12173, February 2023), on indirect prompt injection; Johann Rehberger's
disclosures of exfiltration through rendered Markdown images in ChatGPT (published May
2023) and Google Bard (published November 2023); the WebGPU specification (Candidate
Recommendation Draft); Chrome's built-in model APIs as the dated example of
browser-supplied models (the Summarizer API from Chrome 138, the Prompt API for web pages
from Chrome 148); provider documentation for any behavior cited, dated and labelled.

**Verified and not verified:** decoding a split character chunk by chunk was run in Node:
a two-byte character split in two yields two replacement characters, a four-byte emoji
split in the middle yields three, and a streaming decoder yields the character. Not
verified: every statement about what a model or a provider's API does (the stop reasons,
an error event after a 200, generation that continues after the client aborts). They are
specified as scripted behaviors of the fake server, and the chapter needs dated provider
documentation before it says a real service behaves that way. How screen readers announce
a live region that changes on every token needs testing with real screen readers, not
citation.

**Decisions (Aditya, 2026-12-25; these were the draft's open questions):** (1) The title
stays "Interfaces for Non-Deterministic Systems"; the front matter's description of the
chapter names language models, and that is enough. (2) The sixth kind of claim (a
statement about what a model does is an observation about one version) is introduced
inside this chapter only; the front matter's list of five is not changed. (3)
Long-running, multi-step agent interfaces get a few paragraphs under latency and state,
not a section. (4) Using models to write and review frontend code is out of scope for the
whole book, and `BOOK-BRIEF.md` says so.
