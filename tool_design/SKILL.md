# Agent-tool-design best practices — dossier for the full-list MCP interface (issue #626)

**Purpose.** Issue [#620](https://github.com/niconiahi/machina-iuris/issues/620) commits every
input-taking MCP tool to a list-shaped interface with per-item envelopes, hard caps, per-item
timeouts, positional ordering, and a breaking cut-over. Before any code exists, this document checks
each of those decisions against primary sources only — Anthropic's tool-writing guidance and
platform docs, the MCP specification (2025-06-18) and its changelog, JSON-RPC 2.0, and the batch
endpoints of first-party HTTP APIs (Microsoft Graph, Amazon SQS, Elasticsearch). Every claim carries
its owning source; verbatim quotes in blockquotes. All pages fetched **2026-09-06**. Companion
protocol references already in the repo:
[`mcp-tool-contract.md`](mcp-tool-contract.md) and
[`mcp-connector-contracts.md`](mcp-connector-contracts.md).

## Verdicts up front

Every PRD decision survives contact with the sources. **Item cap: confirmed** — 20 is exactly
Microsoft Graph's batch limit and double SQS's, and no source argues for more. **Per-item envelope:
confirmed** — partial-failure envelopes inside a 200-class response are the uniform pattern across
Graph, SQS, and Elasticsearch, and MCP's own `isError` is call-scoped, leaving in-band envelopes as
the only per-item channel; one refinement recommended (echo the input identifier in each envelope,
concrete shape below). **Positional ordering: confirmed** — the precedents split between id-correlation
and positional, but the positional camp (Elasticsearch) is the one whose consumer, like ours, never
reorders; the same input-echo refinement removes the one real risk. **Per-item timeout: confirmed** —
it is the direct server-side answer to the timeout-and-cancel behavior the MCP spec tells clients to
implement. **Breaking change, no versioning: confirmed** — MCP's discovery model re-reads `tools/list`
each session and the spec itself ships breaking changes between revisions. **Description phrasing
teaches batching: confirmed, strongest evidence of all** — Anthropic attributes a SWE-bench
state-of-the-art result partly to tool-description refinements and documents phrasing-steered
tool-call batching reaching ~100% compliance. The text budget gets a concrete number: size the
response so worst case stays under **25,000 tokens**, the default tool-response ceiling Anthropic
uses for Claude Code.

## 1. Batching and consolidating chained tool calls

Anthropic's engineering guidance says outright that a tool is not a wrapper around one API call —
consolidation is the design move:

> Tools can consolidate functionality, handling potentially *multiple* discrete operations (or API
> calls) under the hood.

> Instead of implementing a `list_users`, `list_events`, and `create_event` tools, consider
> implementing a `schedule_event` tool which finds availability and schedules an event.

and ties the rationale to exactly the cost #620's telemetry measured — intermediate outputs burning
context and turns:

> Tools should enable agents to subdivide and solve tasks in much the same way that a human would,
> given access to the same underlying resources, and simultaneously reduce the context that would
> have otherwise been consumed by intermediate outputs.

The platform docs repeat it as a numbered best practice — "**Consolidate related operations into
fewer tools.** … Fewer, more capable tools reduce selection ambiguity and make your tool surface
easier for Claude to navigate." The MCP spec itself is silent on granularity: the tools page defines
message shapes, result types, and error channels but offers no guidance on how much work one tool
should do — a confirmed silence, so the granularity question is settled entirely by the
model-vendor guidance, which favors #620's direction.

One nuance the PRD already anticipates: model vendors also steer clients toward *parallel
single calls* as the native batching mechanism (see §4), and MCP's own batching removal cited
"parallel tool calling" being "quite strait forward with horizontal scaling" as a reason
protocol-level batching wasn't needed (PR #416, §3). That is not a counter-argument here: the
observed client (ChatGPT) demonstrably did *not* parallelize — seventeen sequential
`resolve_citation` calls — and a list parameter is the only batching lever a server controls.

Sources: <https://www.anthropic.com/engineering/writing-tools-for-agents> ·
<https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools> ·
<https://modelcontextprotocol.io/specification/2025-06-18/server/tools>

## 2. Response token budgets and truncation

The one hard number in any primary source comes from Anthropic's own agent product:

> For Claude Code, we restrict tool responses to 25,000 tokens by default.

The prescribed mechanisms are exactly the PRD's — bounded defaults plus explicit truncation:

> We suggest implementing some combination of pagination, range selection, filtering, and/or
> truncation with sensible default parameter values for any tool responses that could use up lots
> of tokens.

> You can expose a simple `response_format` enum parameter in your tool, allowing your agent to
> control whether tools return `"concise"` or `"detailed"` responses.

The why is context degradation, stated in Anthropic's context-engineering post: "as the number of
tokens in the context window increases, the model's ability to accurately recall information from
that context decreases," so tools should promote efficiency "by returning information that is token
efficient." The platform docs make the same point at the field level: "**Design tool responses to
return only high-signal information.** … Bloated responses waste context and make it harder for
Claude to extract what matters." The MCP spec, again, is **silent on result size** — no maximum, no
truncation semantics, nothing on the tools page — so the budget is a server policy, and 25k tokens
is the only first-party anchor. (The old `token-efficient-tools` beta header is a different thing —
it compressed the *model's outgoing tool-call* tokens, was Sonnet-3.7-only, and is built into
current models by default; it says nothing about tool-*result* sizing.)

Concrete consequence for #620's caps: with the cap at 20 items, the per-item text budget should be
sized so `20 × per-item budget + envelope overhead ≤ ~25,000 tokens`, i.e. roughly **1,000–1,200
tokens (~4 KB) per item** on text-bearing tools, and the response-level byte guard at ~100 KB. The
per-item truncation marker the PRD specifies matches the "truncation … with sensible default
parameter values" prescription; the `response_format` enum is a documented, cheap follow-up lever if
per-item budgets prove too coarse, not a requirement now.

Sources: <https://www.anthropic.com/engineering/writing-tools-for-agents> ·
<https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents> ·
<https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools> ·
<https://modelcontextprotocol.io/specification/2025-06-18/server/tools>

## 3. Per-item vs whole-call error contracts

MCP gives a server exactly two error channels, both call-scoped (full quotes in
[`mcp-tool-contract.md`](mcp-tool-contract.md) §2): a JSON-RPC protocol error for a malformed or
unroutable request, and a `CallToolResult` with `isError: true` for a tool that ran and failed.
Neither says anything about items — so a per-item envelope is necessarily in-band data inside a
successful result, and the PRD's split is the spec-correct mapping: malformed request shape
(not-an-array, over-cap, empty) → protocol error (`-32602`, "Invalid params"); anything item-level →
`ok: false` envelopes inside a normal result with `isError` absent. `isError: true` should be
reserved for the batch machinery itself failing, since a client seeing `isError` has no reason to
look inside for the nineteen good results.

The protocol-level history reinforces that this is the server's job, not the transport's. The
2025-06-18 changelog's first major change:

> 1. Remove support for JSON-RPC **batching** (PR
>    [#416](https://github.com/modelcontextprotocol/specification/pull/416))

The PR's stated rationale is that the author "haven't seen any compelling use cases for batching"
while implementing Streamable HTTP, with parallel tool calling "quite strait forward with horizontal
scaling especially in stateless mode." So MCP deliberately has **no** wire-level batch — and
JSON-RPC's batch semantics would have been wrong for us anyway, since its "Response objects being
returned from a batch call MAY be returned in any order within the Array" with the client matching
"based on the id member." Application-level list parameters are the only batching that exists in
MCP, and #620 builds exactly that.

Outside MCP, every major first-party bulk API converges on the same envelope pattern the PRD
specifies — whole-call success wrapping per-item outcomes:

- **Microsoft Graph `$batch`** (cap 20): "A `200` status code on the batch response headers doesn't
  indicate that the individual requests inside the batch succeeded. This is why each individual
  response in the **responses** property has a status code," each failed item carrying its own
  `error: {code, message}` body.
- **Amazon SQS `SendMessageBatch`** (cap 10): "The result of sending each message is reported
  individually in the response. Because the batch request can result in a combination of successful
  and unsuccessful actions, you should check for batch errors even when the call returns an HTTP
  status code of `200`." Failures are `BatchResultErrorEntry` items with `Code`, `Message`, and
  `SenderFault` — code plus human message plus whose-fault, the same triple the PRD's
  `error: {code, message}` covers minus the fault bit (which our retryable/permanent distinction can
  fold into the code).
- **Elasticsearch `_bulk`**: an `items` array with per-action status plus a top-level `errors`
  boolean flag so callers can skip scanning a fully-green response.

SQS's whole-call errors also mirror the PRD's cap semantics precisely: `TooManyEntriesInBatchRequest`
and `EmptyBatchRequest` are request-level 400s that name the violation, while item problems stay in
`Failed`. One Anthropic-specific requirement on the message text: error responses should be
"prompt-engineer[ed] … to clearly communicate specific and actionable improvements, rather than
opaque error codes or tracebacks" — so `error.message` is the load-bearing field for the model
(actionable prose: what failed, why, what to change), and `error.code` exists for telemetry and
programmatic retry, not as the primary payload.

Sources: <https://modelcontextprotocol.io/specification/2025-06-18/server/tools> ·
<https://modelcontextprotocol.io/specification/2025-06-18/changelog> ·
<https://github.com/modelcontextprotocol/modelcontextprotocol/pull/416> ·
<https://www.jsonrpc.org/specification> ·
<https://learn.microsoft.com/en-us/graph/json-batching> ·
<https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_SendMessageBatch.html> ·
<https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-bulk> ·
<https://www.anthropic.com/engineering/writing-tools-for-agents>

## 4. How tool descriptions steer client batching

The evidence that description text changes model calling behavior is direct and quantified.
Anthropic's tool-writing post:

> Even small refinements to tool descriptions can yield dramatic improvements. Claude Sonnet 3.5
> achieved state-of-the-art performance on the SWE-bench Verified evaluation after we made precise
> refinements to tool descriptions, dramatically reducing error rates and improving task completion.

The platform docs rank description quality first among all levers — "**Provide extremely detailed
descriptions.** This is by far the most important factor in tool performance" — with a floor of
"at least 3–4 sentences for each tool description, more if the tool is complex," covering what the
tool does, when it should (and shouldn't) be used, what each parameter means, and caveats. And the
specific behavior #620 wants to steer — batching instead of looping — is documented as steerable by
phrasing alone: the prompting best-practices page says the model "has a high success rate in
parallel tool calling without prompting, but you can boost this to ~100%" with an instruction whose
operative shape is exactly the PRD's description idiom ("If you intend to call multiple tools and
there are no dependencies between the tool calls, make all of the independent tool calls in
parallel … For example, when reading 3 files, run 3 tool calls in parallel"). Note the pattern in
that sample: an explicit *worked example with a number in it*, not just an imperative. The PRD's
planned phrasing ("collect the ids from the search results you want and fetch them all in one
`fetch_unit` call") already has this shape; keep the concrete example in the shipped descriptions.

Two additional levers the sources hand us. First, Anthropic's `input_examples` field exists because
"concrete examples of valid tool inputs … help Claude understand how to use your tools more
effectively," particularly for "complex tools with nested objects" — MCP has no such field, but the
same effect is available by embedding a small JSON example of a multi-item call inside the
description or the input schema's field descriptions. Second, MCP's `InitializeResult` carries an
optional server-level `instructions` string delivered before any tool is called — the right home
for the cross-tool pipeline lesson (search → collect ids → one batched fetch) that belongs to no
single tool's description.

Sources: <https://www.anthropic.com/engineering/writing-tools-for-agents> ·
<https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools> ·
<https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices> ·
<https://modelcontextprotocol.io/specification/2025-06-18/basic/lifecycle>

## 5. Per-decision verdicts

**Item cap, single constant, order of 20 — CONFIRMED; set it to exactly 20.** Microsoft Graph:
"JSON batch requests are currently limited to 20 individual requests." SQS caps at 10 ("the maximum
number of entries you can include in a single SendMessageBatch … request is 10"). Elasticsearch
declines to pick a count ("There is no 'correct' number of actions to perform in a single bulk
request") and bounds by payload instead (100 MB HTTP cap). So the first-party range is 10–20 with a
size-based guard beside it; 20 sits at its top, matches the seventeen-citation session that
motivated the feature, and the token math of §2 (20 × ~1k tokens ≈ the 25k Claude Code ceiling)
says not to go higher while text-bearing tools share the constant. Declaring the cap in the schema
and naming it in the over-cap error matches both SQS's named 400s and Anthropic's actionable-error
guidance.

**Per-item envelope `{ok, …result}` / `{ok: false, error: {code, message}}` — CONFIRMED, with one
concrete addition.** The pattern is the industry-uniform partial-failure contract (§3: Graph, SQS,
Elasticsearch), and it is the *only* per-item mechanism MCP admits, since `isError` is call-scoped.
Keep `isError` unset for batches containing failures; reserve protocol errors for malformed shapes,
exactly as the PRD splits them. The addition: each envelope should **echo the item's input
identifier** — `{ok, citation: "Fallos 320:1234", …}` on resolve, `{ok, id: "…", …}` on the
id-shaped tools — see the ordering verdict for why. Write `error.message` as actionable prose for
the model; `error.code` is for telemetry and retry classification.

**Positional, input-ordered results; no dedupe, no reorder — CONFIRMED, hardened by the input
echo.** The precedents genuinely split: JSON-RPC batches and Graph responses are unordered with
id-correlation ("Individual responses might appear in a different order than the requests. The
**id** property can be used to correlate"), SQS uses id-keyed Successful/Failed lists, while
Elasticsearch returns items positionally. The unordered designs exist to let a distributed backend
respond out of order to a *programmatic* client that joins on ids; our consumer is an LLM, and
requiring it to mint correlation ids per item would spend input tokens and invite id-collision
errors (Graph 400s on duplicate ids — which would also break the PRD's duplicates-allowed rule).
Positional order with duplicates preserved is the simpler contract and the Elasticsearch precedent.
The one real risk is that a model zips a 20-item response by counting, and models are unreliable at
index arithmetic; echoing the input identifier in each envelope (previous verdict) makes every
envelope self-describing at a cost of a few tokens, so ordering becomes a guarantee for tests and
telemetry rather than the model's only join key.

**Per-item timeout inside a successful batch — CONFIRMED.** No HTTP batch precedent documents
per-item deadlines, but the MCP spec makes the client-side behavior explicit: "Implementations
**SHOULD** establish timeouts for all sent requests … When the request has not received a success or
error response within the timeout period, the sender **SHOULD** issue a cancellation notification
for that request and stop waiting," and clients "**SHOULD** … Implement timeouts for tool calls."
A whole-call client deadline over a batch whose search items have an observed >90 s tail means one
slow item cancels twenty results; a per-item deadline yielding an `ok: false` timeout envelope is
the only server-side design that keeps the whole batch inside the client's clock. It also matches
the Graph model in spirit: an item that cannot complete becomes that item's error, never the
batch's.

**Breaking change, no versioning, no dual shapes — CONFIRMED.** MCP tool discovery is per-session
pull: clients send `tools/list` and servers push `notifications/tools/list_changed` when the surface
changes; the protocol defines no tool-level versioning mechanism at all, so there is nothing for a
compatibility shim to hang off. The spec itself ratifies breaking between revisions — 2025-06-18's
headline change *removes* JSON-RPC batching outright. Anthropic's guidance adds the design reason to
avoid dual shapes: unambiguous inputs ("input parameters should be unambiguously named") and fewer
ways to say the same thing reduce selection ambiguity; a schema accepting both `citation` and
`citations` is precisely the ambiguity the docs warn against.

**Descriptions that teach batching — CONFIRMED; ship them with worked examples plus server
`instructions`.** §4's evidence chain (SWE-bench gains from description refinement, "by far the most
important factor," ~100% steerability of call-batching via explicit phrasing) is the strongest
support any PRD decision gets. Concretize it three ways: every rewritten description keeps the 3–4+
sentence floor and states the batch idiom imperatively with a numeric worked example ("resolving 12
citations is one call with 12 items, not 12 calls"); text-bearing tools' descriptions name the cap
and the truncation marker so the model can size batches without trial and error (PRD story 10); and
the cross-tool search→ids→batched-fetch pipeline goes in `InitializeResult.instructions`, the
spec-provided channel for exactly this kind of surface-wide teaching.

## 6. Where the primary sources are silent (do not infer)

The MCP spec says nothing about tool result sizes, truncation, or granularity (§1, §2) — budgets
are server policy. No batch precedent documents per-item timeouts (§5) — that verdict rests on
MCP's client-timeout SHOULDs plus this repo's own latency telemetry, not on an external design to
copy. And no source measures how an *MCP client's* model (ChatGPT's, in production) responds to
batch-teaching descriptions — Anthropic's steerability numbers are for Claude; the PRD's replay of
the data-protection baseline session after deployment is the only way to settle that, which is
exactly the experiment #620 already plans.
