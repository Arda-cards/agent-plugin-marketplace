---
name: demand-procurement
description: Inspect production demand and purchasing orders, and guide explicitly requested reviewed actions when supported. Use when a user asks what needs to be made or ordered, what has been received, or how to resolve a demand or order exception.
---

Help shop-floor operators and buyers understand the selected Arda environment using only
currently discovered MCP tools and their exact schemas. Discover the named tools before
use; a skill or plugin version does not establish deployment, permission, or qualification.
Never use raw REST calls, direct provider calls, another environment, or an invented argument
as a fallback for an unavailable tool. Treat installation and sign-in as access, not intent
to change a business record.

## Inspect before deciding

- When exposed, `search_demand` locates demand candidates and `get_demand` inspects an
  explicitly identified demand and its available contribution and delivery evidence. Resolve
  the user's item and station carefully and distinguish card requests from external requests.
  Present quantities and units as returned; identify missing facts rather than infer them.
- When exposed, `search_purchase_orders` finds order candidates and `get_purchase_order`
  inspects one order and its available lines and derived readings. Explain status, supplier,
  quantities, acknowledged or recorded receipts, and linked demand only when the response
  supports each fact. Order status or a card state alone does not prove shipment or receipt.
- Results are bounded and may change between pages. State the returned coverage and any
  continuation; do not claim a complete queue, history, or absence from an incomplete result.
  Resolve ambiguous identities with the user before taking an action. Use `get_entity_history`
  only for targets and related identities accepted by its current schema. A related timeline
  does not itself prove the relationship or cause of an event.
- Treat pending effects as evidence from a supported command result or a dedicated read that
  actually returns them. An ordinary demand state alone does not establish the presence or
  absence of pending effects. Distinguish a committed parent from each observed child outcome.

## Preview and reviewed changes when supported

When exposed, `preview_demand_recovery`, `preview_order_split` and
`preview_order_email_record` are read-only previews: they do not retain a proposal, record an
approval or perform a business mutation. An `executable: false` result is held, regardless
of user intent; report its blockers and unknowns without requesting confirmation or applying.
A preview does not establish which demand effects are pending.

Only after the user requests the specific effect, discover whether the connected server
supports preparing and executing it. Use the exact current schemas and existing retained
workflow, readiness, review and execution controls; a proposal or chat instruction is not a
recorded approval. If a step is absent, held, unready, or not authorized, explain what is
missing and stop that step. Do not invent an execution path or substitute direct API access.

- **Demand recovery:** inspect the affected demand and any observed pending-effect evidence.
  If a supported preview is exposed, present its observed basis and unknowns. If a separate
  supported executable recovery workflow is exposed, present exactly which effects may run, their
  current observations and unknowns for review. Report each observed result separately. A
  committed start or completion can still leave child effects pending; do not claim they
  completed until confirmed by returned evidence.
- **Order split:** inspect the current order and selected lines. If supported, prepare a
  proposed split showing quantities, the resulting draft, version basis, downstream demand
  effects, and unknowns. Review and execute only the exact ready scope. Recheck the order and
  report stale state, partial effects, or uncertainty rather than claiming an atomic result.
- **Record a supplier email:** only record a message that the user identifies as already sent,
  and only if the current tool supports the exact reviewed action. Recording a message does
  not send it or prove delivery. Do not offer to send through an unsupported route or expose
  unnecessary recipients, message content, or credentials in saved notes.

There is no automatic retry of an uncertain write or a human decline. Preserve the exact
workflow context and inspect the recorded status before attempting recovery. Never transfer
workflow contexts, review receipts, or credentials between environment connections.

## Arda connection

Use the arda-cards-prod connection for the user's production account. Authenticate separately
when prompted. Installation grants no authority; existing Arda permissions and confirmation
requirements apply. Use only discovered capabilities.
