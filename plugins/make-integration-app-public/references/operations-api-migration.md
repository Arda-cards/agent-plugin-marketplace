# Operations API migration

## Discover the installed capability first

Some operations below may not yet be available in the installed App. The bundled
catalog is a provenance-pinned historical snapshot, not a live capability list.
Use `app_find` in the user's actual team, then require live `module_spec` for the
exact App/module and current version before configuring it. A matching name or
this guide does not prove deployment, permission, qualification or write authority.
If a module is unavailable, report it; do not switch Apps, credentials or environments.

The names below identify the Operations 25.x adoption modules. Resolve each name
under the user's confirmed App namespace. Keep the existing generic Make an API
Call capability for supported relative paths; it does not supply a missing
business operation or bypass a retired module's migration refusal.

## Demand contributions and quantity

Demand membership is now expressed as **contributions**. A card entity ID, a card
cycle reference and a contribution ID have different meanings; never rename or
substitute one for another because they share a UUID shape. Read current demand
output and map the contribution identity needed by the chosen operation.

- **Add contribution** and **Create with contribution** require exactly one of
  `card` or `external`. For an external contribution, supply its reference and
  typed quantity map from the live schema. Supplying both or neither is invalid.
- Non-null `seedQty` is no longer supported for demand creation. Leave it absent
  or null; quantity comes from the current contribution operations.
- **Edit contribution**, **Remove contribution** and **Detach withdrawn** address
  contributions. Distribute allocations and fills also use contribution IDs,
  rather than the former card IDs. Do not reuse saved card-keyed allocations.
- **Release cycle** addresses a card's request. A successful response can still
  have `leftOpen` and `releaseRefusal`: inspect these fields and the resulting
  demand state rather than claiming that the demand closed. Do not replay the
  removal because a subsequent closing release was refused.
- Updated Apps retain the old add-cycle, create-with-cycle, remove-cycle,
  adjust-qty and reset-qty module identities as **Retired** actions. These stop
  locally with migration guidance and send no request. Replace them deliberately;
  there is no automatic equivalent for resetting a whole demand's quantity.

Preserve the live explicit write acknowledgement. Inspect an uncertain original
execution before any retry; this migration does not add exactly-once semantics.

## Item attachments and external HTTP steps

Attachment upload returns a presigned upload URL, form fields and attachment
metadata. It does not upload the file or attach it to an item. Use a separate HTTP
step with the returned instructions and no Arda authorization or identity headers,
then deliberately store the attachment metadata through the intended item action.
Download returns a short-lived link for a stored item attachment; use a separate
HTTP download step, again without forwarding Arda credentials. Treat signed URLs
and form fields as credentials: do not paste them into chat or retain them in
shared test evidence. The connector does not follow these external URLs.

Use the exact filename, MIME and byte-count requirements in current module help.
The current attachment limit is 10 MiB; a returned upload instruction does not
prove that the upload completed or that the item contains the attachment.

For item updates, omitted or null `attachments` preserves the current attachments;
an explicit empty array `[]` clears them. Curated Create/Update Item uses the
explicit `setAttachments` choice: select it only for the intended attachment
replacement, supply the complete intended list, and retain current-record checks.
The disabled choice preserves existing attachments, including metadata fields not
shown in the editor. `attachmentsSpecified` is server output, not a writable flag.
Read the stored item afterward to verify the intended change.

## Other changed fields and reads

- A Kanban card **Request** action accepts an optional `quantityOverride`; an
  absent or null body keeps the normal request behavior. The override applies
  to that cycle, not the item's default quantity. Keep explicit write intent.
- Inventory pool creation may include a locator; **Place inventory pool** records
  the chosen locator for the whole pool's content. Use the pool log for its history.
- Demand, Order and Order Line query/history operations return the current typed
  payloads. Demand output contains `contributions`; do not expect the old
  membership/memberPools fields. Order/Order Line payloads no longer carry
  occurrence `kind`, `outcome` or `reason`; inspect the appropriate log instead.
  Occurrence output can include a dynamic `bindings` collection.
- Query and history pages are explicit. Preserve opaque continuation tokens,
  default to one result for initial qualification, use at most three workers and
  keep the entire search/list across pages to 100 aggregate results. Never turn
  a continuation token into a numeric offset or silently fan out pages.
- Updated legacy Item CSV upload-job modules retain their IDs but use canonical
  CSV job routes. Inspect each live schema and saved mapping after updating;
  do not replace CSV job IDs or assume a completed upload means processing passed.

## Operation names for live discovery

Discover the exact current schema before using any name in this table. Names
alone do not establish that the new App release is installed in the user's team.

| API operation | Module name |
| --- | --- |
| `GET /v1/item/item/{item-id}/attachments/{attachment-id}/download` | `opsGetItemItemItemIdAttachmentsAttachmentIdDownload6105e67a` |
| `GET /v1/operations/demand/demand-item/query/{page}` | `opsGetOperationsDemandDemandItemQueryPageecdb809a` |
| `GET /v1/operations/demand/demand-item/{entity-id}/history/{page}` | `opsGetOperationsDemandDemandItemEntityIdHistoryPage7c83ceec` |
| `GET /v1/procurement/order/order-line/query/{page}` | `opsGetProcurementOrderOrderLineQueryPage53a94620` |
| `GET /v1/procurement/order/order-line/{entity-id}/history/{page}` | `opsGetProcurementOrderOrderLineEntityIdHistoryPage39927fca` |
| `GET /v1/procurement/order/order/query/{page}` | `opsGetProcurementOrderOrderQueryPagea616b108` |
| `GET /v1/procurement/order/order/{entity-id}/history/{page}` | `opsGetProcurementOrderOrderEntityIdHistoryPagedac986f3` |
| `GET /v1/resources/inventory/inventory-pool/{entity-id}/log` | `opsGetResourcesInventoryInventoryPoolEntityIdLogfbc0914d` |
| `POST /v1/item/attachment-upload` | `opsPostItemAttachmentUpload2dac70e7` |
| `POST /v1/operations/demand/demand-item/add-contribution` | `opsPostOperationsDemandDemandItemAddContribution33bc33c0` |
| `POST /v1/operations/demand/demand-item/create-with-contribution` | `opsPostOperationsDemandDemandItemCreateWithContribu312253a4` |
| `POST /v1/operations/demand/demand-item/edit-contribution` | `opsPostOperationsDemandDemandItemEditContributionba43f29e` |
| `POST /v1/operations/demand/demand-item/query` | `opsPostOperationsDemandDemandItemQuery74435f18` |
| `POST /v1/operations/demand/demand-item/release-cycle` | `opsPostOperationsDemandDemandItemReleaseCycle5037005c` |
| `POST /v1/operations/demand/demand-item/remove-contribution` | `opsPostOperationsDemandDemandItemRemoveContribution23d49037` |
| `POST /v1/operations/demand/demand-item/{entity-id}/history` | `opsPostOperationsDemandDemandItemEntityIdHistorydb0486a7` |
| `POST /v1/procurement/order/order-line/query` | `opsPostProcurementOrderOrderLineQuery8e7b6e39` |
| `POST /v1/procurement/order/order-line/{entity-id}/history` | `opsPostProcurementOrderOrderLineEntityIdHistoryc1c03eaf` |
| `POST /v1/procurement/order/order/query` | `opsPostProcurementOrderOrderQuery156d3298` |
| `POST /v1/procurement/order/order/{entity-id}/history` | `opsPostProcurementOrderOrderEntityIdHistoryec7c8836` |
| `POST /v1/resources/inventory/inventory-pool/{entity-id}/place` | `opsPostResourcesInventoryInventoryPoolEntityIdPlace720050bd` |

## Operations 42 contract adoption

The following contract changes require the refreshed App modules. The published
catalog remains pinned to the verified release recorded in `modules.json`;
these instructions do not declare the Operations 42 adoption published. Discover
live `module_spec` before configuring any operation below. The planned adoption
adds twelve modules (221 declarations including five retired compatibility
placeholders), retaining the existing flat groups and generic API capability.

### Order replacements and saved scenarios

**Update Order Details and Update Order Line replace their editable fields.**
Omitted fields can clear existing data. A saved scenario that updates only an
assignee or quantity needs migration before it runs against the changed contract.
Inspect the current order/line, map the complete intended replacement and choose
clearing deliberately. Preserve the App's explicit replacement acknowledgment;
do not automatically enable it on an existing scenario. Read/merge/write is not
atomic: these two endpoints have no expected-version parameter, so a concurrent
edit can be overwritten. Do not invent a version pin or promise patch semantics.

The generated immutable identifier formerly named `orderNumber` is now
`orderCode`; the current `orderNumber` is a separate user-entered reference.
Review saved create/read/filter/sort mappings rather than renaming blindly.
Old order `notes` maps to `vendorNotes`; internal annotations changed from arrays
to nullable text. Use the current structured supplier-contact overrides and the
complete header, adjustment and line pricing/override fields. An order-line quantity
map permits zero or one unit-of-measure entry: `{}` or, for example, `{"ea":25}`
(subject to backend validation of the amount). It does not restrict the amount to
0 or 1. Multiple distinct unit keys are invalid for an order line; general
demand/inventory quantity maps have different rules. A free-form line needs its
own item-name override. Changes to a line's own fields can withdraw
vendor acknowledgment. Acknowledgment/confirmation also exposes substitution text.

### Submit, commit and side effects

**Submit Order** leaves the order submitted and editable. **Commit Order** moves
it to `IN_PROCESS` and starts production. Receipts/reversals require the committed
state. Never automatically commit to recover a refused receipt. Inspect current
status and the user's intended lifecycle before using either command.

**Record Production** no longer takes `item`; remove the obsolete mapping and use
the demand and delivery-pool references from the live schema. **Complete Demand**
requires placements when released pools still contain stock. Supply exactly one
placement arm, `forAll` or `perPool`, using the typed physical locator; do not
invent locator fields or substitute unrelated pool IDs.

Start Production and Complete can commit successfully while reporting
`pendingEffects`. Inspect that array and preserve the returned record even on
HTTP 200. Fix the cause, then explicitly use **Re-run Effects**; inspect its
`pending` result. Repeating the original action does not repair these effects.
**Force Detach Demand** is a deliberate repair write, never an automatic follow-up.

### New action discovery

Resolve these operations under the user's confirmed App namespace with live
schemas. The three occurrence searches are reads even though their HTTP verb is
POST. They return committed acts, distinct from version history or refusal logs;
use the entity-specific kinds, inclusive `from`, exclusive `until`, optional
recorded-as-of cutoff and bounded pagination.

| Area | New actions |
| --- | --- |
| Demand | Set User Notes; Set Work Order; Set Fulfillment Notes; Set Contribution Notes; Re-run Effects; List Demand Occurrences |
| Order | Commit Order; Record Order Email; Split Order; List Order Occurrences |
| Order Line | Force Detach Demand; List Order Line Occurrences |

The four note setters require the nullable value key to be present: explicit
`null` clears it; omission is invalid. Preserve that distinction in mappings.
**Split Order** requires the current parent's `parentRId` pin and one top-level
effective time; a stale pin is a refusal to resolve, not a reason to retry blindly.
Do not extrapolate this version-pin support to other update endpoints.
**Record Order Email** uses `send=false` and only records an email already sent.
Sending through this operation is unsupported (`send=true` returns 501). Use the
separate transactional-email capability only when its sending intent is authorized.

### Refusals, time and query typing

Preserve server refusal codes and details, including `RFutureDated`. Omitted
effective time uses the database clock; never fill it with the agent's clock or
silently rewrite an explicit future date. Numeric query operands must be JSON
numbers. Identifiers that resemble numbers, exponent notation or leading-zero
SKUs remain literal strings; do not coerce every query value. Inspect the richer
Order-by-ID and Order-Line-by-Order outputs instead of assuming the old payload
shape or interpreting an absent derived unit price as zero.

All manual beta limits, connection/environment binding and explicit business-write
intent still apply. Updating this plugin neither changes authentication nor
qualifies every endpoint in a user's environment.
