# Stateful HTTP V2 reference

Frontend và server dùng V2-only, không có runtime enable/version flags.
Shared endpoints/auth/pagination/SSE ở [HTTP reference](stateful-chat-v1.md).
Configure the required DB/auth/provider/catalog dependencies; startup fails if absent.
V2 request, public view, graph and publication are always selected; no automatic migration
of conversations with accepted V1 execution checkpoints.

Frontend assistant chat uses V2 exclusively, including product attachments and
proposal confirmation. It requires configured V2; there is no legacy fallback.

`answer` remains a string. The frontend renders assistant text as Markdown/GFM
in streaming and completed answers; user messages remain literal. Tables and code
scroll inside their own containers. Raw HTML is ignored, unsafe links are filtered,
and model image URLs are not loaded. Canonical product cards appear after the
paragraph mentioning their full name; unmatched cards follow the answer. Their IDs,
prices and images come from typed results, never Markdown. Build summaries remain
typed UI. Markdown rendering does not grant factual authority to generated prose.

The assistant URL stores `?conversationId=<uuid>` immediately after creation,
before run completion. Refresh reloads owner-authorized messages and the latest
published typed result. An admitted pending run resumes delivery via `/result`
polling without resubmission or SSE reconnect. Starting a new chat removes the
conversation reference. Message history includes `selected_product_ids` for user
attachments and canonical `products` for assistant turns. The latest published turn
also restores its build and proposal from the saved result.

The assistant uses a fixed-height workspace: only the transcript scrolls; the
composer stays visible. The `+` menu opens a product-selection dialog. Selected
products form a horizontal thumbnail strip above the input and remain visible in
the sent message. Removing a composer attachment does not edit older messages.

Draft DELTAs render immediately; `replace` starts a new draft or installs the final
validated answer. Disconnect recovery reads the same run via `/result`; the UI
offers **Check result** without reloading the page or submitting a second run.
Terminal errors distinguish model timeout/unavailability from processing failure
and offer an explicit retry with the original message and attachments.

Transport failures (including `NET_CHANGED` mapped to 502) retry the identical
admission POST: same `request_id`, body and revision. The server returns the existing
run before checking the now-current conversation revision. Changed bodies still
conflict. Once admitted, the client opens SSE once; interruption falls back to GET
`/result`. Transient 502/503/504 delivery errors keep the composer pending until a
terminal result or client abort. Business/authentication errors are not retried.
Creating an empty conversation is not an idempotent POST and is not retried.

Examples/tutorial: [First steps](../04-ai/getting-started.md).
Verification nằm trong [status](../04-ai/stateful-implementation-status.md), không phải API contract.

## Request

| Field | Rule |
| --- | --- |
| `schema_version` | Explicit integer `2`; no automatic V1 upgrade |
| `conversation_id` | Owned conversation; must match route |
| `request_id` | Idempotency key; changed body with same ID conflicts |
| `expected_revision` | Published conversation revision for CAS/admission |
| `message` | Nonempty, at most 4,000 characters |
| `selected_product_ids` | Optional, at most 5 distinct canonical product IDs; 1 means ANSWER, 2–5 means COMPARE |
| Optional command | At most one of the commands below |

## Account memory

Các endpoint trực tiếp của AI Service, cùng JWT/JWKS và envelope chuẩn. Owner lấy
từ token, không nhận account_id hoặc checkpoint selector trong body.

| Method/path | Kết quả / static message |
| --- | --- |
| GET `/api/v1/memories` | Entry còn hiệu lực của owner / AI_MEMORIES_LISTED |
| PUT `/api/v1/memories/{key}` | Upsert một entry / AI_MEMORY_SAVED |
| DELETE `/api/v1/memories/{key}` | Xóa idempotent trong owner scope / AI_MEMORY_DELETED |

PUT body:

```json
{"kind":"PREFERENCE","content":"Tôi thích GPU NVIDIA"}
```

Kind: PREFERENCE hoặc OWNED_CONTEXT. Key: `[a-z][a-z0-9_-]{0,63}`; content1–400 ký
tự; tối đa20 entry còn hiệu lực. Quá quota trả409/AI_MEMORY_LIMIT_REACHED; upsert key
cũ vẫn được. Token thiếu/sai trả401; body/key sai trả422. Entry trả key, kind, content,
updated_at, expires_at; không trả owner. Không có auto-save trong chat hoặc UI memory
manager trong delivery này. [Semantics và recovery](../04-ai/context-management.md#account-memory).

## Conversation commands

| Command | Required binding |
| --- | --- |
| `confirmation` | `proposal_id`, `proposal_hash`, `target_revision`, `base_requirements_hash` |
| `reference_reply` | Original pending source and offered variant selections; same inner shape as V1 `clarification_reply` |
| `unit_reply` | Original pending source/revision and source-bound unit selections |
| `task_reply` | Original pending source/revision and offered product selections |
| `pending_action` | `action: REPLACE` or `DISCARD`, explicit `target` and binding below |

Pending-action binding:

| Target | Required fields |
| --- | --- |
| `REQUIREMENTS`, `TASKS` | `pending_message_id`, `constraints_revision` from the current clarification |
| `CLARIFICATION` | `pending_message_id = flexible.task_message_id`, `constraints_revision = flexible.constraints_revision` |
| `PROPOSAL` | `proposal_id`, `proposal_hash`, `target_revision`, `base_requirements_hash` from the current proposal |

Replacement clears only the unmerged artifact in working state, preserves accepted
requirements/build and registers the new message under its own request ID. Owner,
current conversation revision and source binding are checked; old history remains.
Requirement/proposal targets must already be published; requirement artifacts must
match the current canonical content hash.
For `REPLACE`, message is a complete new task request. `DISCARD` clears the pending
artifact and publishes a server acknowledgement with `flexible.status: DISCARDED`.
The operational run is `COMPLETED`, but the abandoned task is not marked completed.
Discard invokes no model/tool and preserves canonical requirements and saved build;
stop proof, lineage validation and CAS publication still apply. Neither action can
be combined with confirmation/another reply or inferred implicitly from prose.

Example: confirming an immutable proposal.

A side-question turn publishes its own answer while preserving pending task and
proposal. `flexible.answer` is the latest turn response; `flexible.task_outcomes`
and pending fields still describe the original work. Conversation revision advances,
but proposal `target_revision`/hash do not change. Send the **current**
`expected_revision` and the **original** confirmation binding from the offered
proposal. Plain “OK” without this command does not grant consent.
No-business-task conversation may complete with `task_outcomes: []`; this does
not claim a business outcome. Requirements can also be collected before asking
for a build, using the same source admission/confirmation rules.

```json
{
  "schema_version": 2,
  "conversation_id": "<conversation UUID>",
  "request_id": "<new request UUID>",
  "expected_revision": 4,
  "message": "OK",
  "confirmation": {
    "proposal_id": "<offered proposal UUID>",
    "proposal_hash": "<offered SHA-256>",
    "target_revision": 4,
    "base_requirements_hash": "<offered requirements hash>"
  }
}
```

## Boundaries

- Body contains no owner, checkpoint/thread selector, worker identity or trusted tasks.
- Application takes original task source from the exact accepted waiting state;
  `OK` or a product choice does not replace it.
- Private explicit-user admission receipts are not accepted request commands.
  V2 independently extracts user-sourced proposals and can admit a completely
  resolved matching draft in working state. Publication replays private receipts
  from the accepted/confirmed base; accepted head still changes only after CAS.
  Agent-authored, mismatched or ambiguous changes remain clarification/consent-bound.
  This is model-based semantic assessment, not deterministic proof of intent.
- The selected V2 HTTP route requires explicit `schema_version: 2`; missing or
  invalid versions reject with 422. The internal persisted parser treats absence
  as V1 for existing records. Legacy field names are not V2 aliases.
- Stored canonical JSON omits absent optional commands. V1 payload/hash shape stays
  unchanged; V2 retains its version and complete command binding.
- The only server factory configures V2-only coordinator admission.
  Unsupported coordinator request versions use `AI_REQUEST_VERSION_UNSUPPORTED`.
- V2 cannot publish through the V1 adapter. The internal V2 path revalidates exact
  accepted base/request/context/snapshot, native lineage and drained stop proof
  before fenced head/revision/message CAS. Managed SKU/unit/task-selection pass;
  selected lifecycle recovery also passes SDK timeout after a catalog tool. These
  gates use model/catalog/auth fixtures, not live-provider proof. V2 retries at
  most once, only after stored executor stop ACK; duplicate HTTP requests never
  create recovery execution. Missing/stale cursors can be reconciled after stored
  owning ACK using exact execution metadata and unique validated lineage; ambiguous
  forks stay busy. Process-death recovery remains closed.

## Public view

Submit/get run và run trong SSE/result có `trace_id` (32 lowercase hex). Giá trị
ổn định theo run, kể cả idempotent retry và execution resume. Đây chỉ là reference
tra log, không thay authorization hay conversation revision. Xem [Observability](../04-ai/observability.md).

Create/get returns `schema_version: 2` and nullable `flexible`. Once published,
`flexible` contains status, original task message/ID, canonical constraints revision,
answer, task outcomes and the
pending proposal/clarification options. Proposal confirmation bindings and readable
changes are included. Owner, native checkpoint references, private working state,
execution context and ledger are not exposed.
Completion also includes `products`: selected canonical catalog evidence projected
to public cards, never synthetic variant-to-product IDs. Attachment task bindings
are validated against the stored request before publication.

Each public product card also carries typed `in_stock` (boolean, null when unknown) and
`category_id` (the catalog category UUID, null when the backend detail omits it). Clients
render stock and category-scoped specification labels/units from these fields, not from prose.

### Answer presentation

`answer` is always the complete canonical text (validated explanation followed by the
server-rendered blocks) and is what the evaluator, grounding and API consumers read.
`TurnResultV2.presentation` and history `MessageViewV1.presentation` (both optional,
omitted when absent) split it by owner without parsing it:

- `narrative`: the validated, evidence-cited explanation (`submit_result.explanation`).
- `details`: the canonical blocks that structured fields do not already carry (requested
  specification fields, missing-spec notes, research and web-citation blocks, build text).
  The product listing a card shows in full (name, price, stock) is omitted, and a requested
  specification block keeps the product name and asked fields without price/stock.

Only an answer that has an explanation and published every selected product as a card (at
most `MAX_PUBLIC_PRODUCTS`) is split. A client that renders `narrative` + `details` beside
`products`/`build` shows every validated fact once; a client without support, a legacy
response, or an answer without `presentation` renders `answer`. `DELTA` still carries `answer`.
`submit_result.explanation` that arrives double-escaped (literal `\n` with no real newline)
is decoded at the tool contract, before validation.

Responses retain `{data, message, errors}` with static message keys. See
[implementation status](../04-ai/stateful-implementation-status.md) for evidence
and remaining runtime gates.

## Persisted completion events

Lifecycle emission and basic HTTP SSE delivery are implemented. One admission and
one stream per turn; disconnect does not cancel execution. No reconnect offset,
automatic retry or legacy fallback. See [SSE contract](stateful-chat-v1.md#sse-contract).
START/DELTA/ERROR retain V1 event shapes. COMPLETED for a V2 run has
`result.schema_version: 2` and the same public `flexible` projection as GET; build,
answer and published revision come from the validated snapshot, not working state.
No checkpoint references, receipts or ledger. DELTA currently contains the validated
final answer, not unvalidated LLM tokens. Cancel uses ERROR with `AI_RUN_CANCELLED`;
top-level message remains static `AI_CHAT_STREAM_FAILED`.

## Missing structured facts

`INSUFFICIENT_EVIDENCE` may cite exact `fact:` refs with canonical status UNKNOWN
or CONFLICT, plus their `supporting_tool_call_ids`. Server renders model/status/source
from those results, not generated numbers. Internal reasons are `FACT_UNKNOWN` and
`FACT_CONFLICT`; published response/tasks stay UNRESOLVED and saved build is preserved.
A positive answer selecting those facts is rejected. Readable content-only prose
does not prove a fact is absent; this does not claim exhaustive web coverage.

## Multiple requested tasks

The internal final action can use `outcome: MULTI_TASK` and `task_answers` (2..8).
Each entry has `task_index`, `outcome`, `answer` and optional supporting tool IDs.
Indices must cover the registered task list exactly once; entries cannot provide
task kinds/statuses or redefine the request. Application validates each entry using
the existing single-task grounding, optimizer/search and missing-data validators.

Each public task outcome can include its validated `outcome` and `reason`. Overall
business-result status is COMPLETED only when every requested task completes;
otherwise UNRESOLVED. Conversation-only response completion is separate. A verified
build is still saved when an unrelated task lacks evidence. Scoped no-solution
evidence does not complete unrelated tasks. Aggregate model prose/evidence is not
published; server combines validated per-task output. `MULTI_TASK` is not a new tool
or an HTTP request command. Historical V1 fixtures do not define a server runtime.
On per-task validation failure, bounded repair feedback includes the failed
`task_indices` and static `TASK_INCOMPLETE` code. The agent corrects its candidate
against the same canonical ledger; feedback cannot redefine tasks or authorize merge.

For an accepted unit/SKU clarification, a plain `message` can select an offered
option without a typed command. The budgeted extractor proposes a source-bound
choice; application validates it and returns pending confirmation for changed
requirements. A genuinely unchanged resolved target continues the original task
without new consent; its state/hash is preserved and final grounding still applies. Unclear replies
keep waiting. This does not interpret plain `OK` as proposal consent: confirmation
still requires the immutable bindings above. Plain messages can also select an
offered comparison product: the original task/other subject bindings are preserved
and products are canonically re-resolved. Unclear replies stay waiting; a selected
unavailable product is not replaced by the remaining match.

When a requirement draft is waiting for unit/SKU clarification, a plain message
may explicitly edit/remove its unmerged items (e.g. `64GB`, `Bỏ RAM`). Valid choice
takes precedence; otherwise the budgeted amender proposes edits. Application binds
new evidence, preserves untouched items, re-resolves and asks confirmation for
changed requirements. It never directly edits already accepted canonical state.
Comparison subject corrections are also supported while task identity is pending.
If no offered choice is selected, the budgeted task amender may propose a new
mention for an explicitly corrected subject. Application validates its evidence,
clears only that subject's binding and canonically re-resolves it; the original
task and other bindings remain. Explicit whole-pending replacement is supported
as above; it supersedes, never mutates, an immutable proposal. Replacing or discarding
a proposal does not accept its old patch.
