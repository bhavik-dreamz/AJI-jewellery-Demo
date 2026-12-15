# Module 9 — Supplier sync and ordering
Proposal Sections 5.3 and 6.2 · BRD BR-09 · Client question 5

Status: planned, not implemented. Demo uses deterministic mock Stuller, Overnight Mountings and diamond supplier adapters and simulated payments/orders only. Production contracts, capabilities and credentials must be verified during discovery. Stuller automatic order submission is included; Overnight and diamond ordering automation is conditional on API support.

## M09.01 — Supplier mapping and provider architecture
- Manage mapped supplier settings and finished-jewellery items, external series/item IDs, exact configuration IDs, supplier-specific stock locations and provider capability flags.
- Common provider interfaces for item retrieval, configured pricing, availability, and order submission where supported. Use normalized validated responses and separate mock/live implementations.
- Store supplier cost, currency, availability, lead time, last successful item refresh and provider references; restrict sensitive fields to owners/managers.
- Preserve AJI-owned titles, descriptions and images in separate fields; never overwrite them on import.
- Reuse Module 4 option matrix and Module 7 supplier inventory locations rather than duplicate them.

## M09.02 — Scheduled and manual synchronization
- Nightly job at 2 AM Eastern (America/New_York, daylight-saving aware); allow staff to run Sync now.
- Retrieve current price and availability for every mapped Stuller and Overnight item, including exact variants/configurations where applicable.
- Identify new and discontinued items within mapped series/catalog scope; flag discontinued items for staff, hide or mark unavailable as configured.
- Apply AJI markup rules by supplier, category or price band; publish valid retail price and stock updates to website.
- Define deterministic markup precedence and rounding; discovery must confirm overlapping rules. Demo proposal: select most-specific applicable rule rather than stacking rules accidentally.
- Use bounded batches/pagination, retry transient errors, protect concurrent jobs and make updates idempotent. Verify actual supplier limits before production.
- Retain the last successful item snapshot on error; invalidate storefront caches after successful updates.
- New items requiring ring-fit review remain unpublished until approved under Module 4.

## M09.03 — Sync report and staff alerts
- Report price changes, stock changes, new items, discontinued items, errors and per-item last successful refresh.
- Admin sync history: provider, start/end, trigger (scheduled/manual), counts, old/new values, failure reasons and retry outcome.
- Staff email preview on failures; configurable recipients in production.
- Surface stale items, failed rows and items requiring review; support safe reruns without duplicating records or altering custom content.
- Record actor and timestamps for manual runs and markup changes.

## M09.04 — Live supplier validation at checkout
- Before payment, recheck each exact supplier setting and finished-jewellery item in cart; reuse configured ring and diamond checks from Modules 4/5.
- Same price and availability: continue.
- Changed price: calculate new retail, show difference and require customer confirmation before payment.
- Unavailable: exclude unavailable item from the proposed order, show reason and suggest similar valid items. For a configured ring, do not silently remove one component while selling an incomplete ring.
- Recalculate totals and obtain confirmation before proceeding with remaining items.
- Do not expose supplier costs in customer APIs; server owns price and availability decisions.
- Revalidate on subsequent checkout attempts and use immutable accepted price/order snapshots.

## M09.05 — Feed outage and stale-data policy
Source requirements: retain last good data on feed failure, log errors and email staff; items not refreshed for more than 48 hours can only be bought after a successful live check. If live supplier check cannot reach the supplier, an order can still be placed as Supplier confirmation pending, with staff confirmation required before production.

These requirements need an explicit precedence/payment policy. Proposed conservative demo interpretation (not yet approved by AJI):
- Last good snapshot remains available for browsing, labelled stale in admin.
- If item age exceeds 48 hours, block purchase/completed paid order until a successful live check. Allow a pending request without capture if staff follow-up is needed.
- If age is at most 48 hours and live check fails, allow a pending order/request with a simulated authorization or unpaid state; no capture or production until availability and current price are confirmed. If authorization expires, reauthorize with customer consent or send a payment link.
- If the live check confirms unavailable, block regardless of snapshot age. Do not treat an unreachable supplier as confirmed available.
- Staff review queue: supplier confirmation pending, age, affected items, last error, retry/check result, customer reconfirmation for changed price, confirm or cancel.
- No pending order may enter production or trigger supplier purchase based on an unverified snapshot. Confirm actual payment timing and policy with AJI and reconcile with Module 5 diamond confirmation and Module 10 payment rules.

## M09.06 — Stuller automatic procurement
- After payment and required confirmations, create Stuller order automatically through provider order adapter (mock in demo).
- Include exact item number, selected ring size, full configuration, applicable accents, centre location marked customer-supplied, ship-to AJI, and AJI order number/PO reference.
- Do not charge for centre stone twice. Preserve accepted component configuration and supplier cost snapshots.
- Configurable staff review before submission; review queue, approve/send and reject/cancel actions.
- Record supplier confirmation number, submission state, cost and tracking; display in restricted order procurement screen.
- Protect retries with stable procurement/idempotency references, durable job state and reconciliation; if remote response is uncertain, verify before resubmitting. Never simulate success for a rejected order.
- Track order submission failures and staff follow-up; distinguish customer paid status from supplier ordered status.

## M09.07 — Overnight, diamond and workshop procurement
| Supplier | Automation | Staff action |
|---|---|---|
| Stuller | Automatic order submission after payment/confirmation; optional review | Review confirmation and tracking |
| Overnight Mountings | Automatic only if ordering API supports it (discovery) | Otherwise place order manually using order details |
| Diamond suppliers | Hold/purchase where API supports it | Otherwise manually confirm/place purchase from order screen |
| AJI workshop/factory | No supplier-order automation | Move production statuses manually |

- Capability-driven dispatch; do not call unsupported API operations.
- Demo seed Overnight manual ordering path and optional mock automated capability to exercise architecture; do not claim actual API support.
- Reuse Module 5 diamond authorization/hold/purchase/confirmation workflow; do not purchase twice after payment.
- Manual procurement task includes required item/configuration details, status, staff actor, confirmation/tracking entry and audit history.
- Store separate component procurement records so mixed-source orders can be tracked individually.
- Workshop production remains staff-managed and starts only when required confirmations are complete.

## M09.08 — Admin procurement and permissions
- Supplier settings/mappings, markup management, sync now, sync report, stale item queue, pending confirmation queue, supplier order review and procurement details.
- Supplier confirmation numbers, costs and tracking visible only to owners/managers, as specified. Enforce server-side permissions including API responses and exports.
- Customer order status must not expose supplier-internal details. Any separate customer-facing shipment tracking follows Module 10.
- Manual procurement access for other staff requires explicit AJI role decision; restricted fields remain protected.
- Audit actions, confirmation and status changes; show authorized staff exact order linkage and error states.

## Data and integration plan
Reuse existing series/configuration, supplier/stock location, pricing and order component records. Proposed extensions: supplier capabilities, mapped item snapshot, sync run/result, supplier markup rule, pending confirmation record, procurement job/attempt, confirmation and tracking reference. Medusa workflows own trusted pricing and procurement state; Next.js only calls Medusa APIs. No competing inventory/pricing source of truth.

Mock scenarios: unchanged item, changed price, sold-out item, new/discontinued item, feed failure, last refresh older than 48 hours, live timeout, pending confirmation resolved/cancelled, Stuller auto/review submission, uncertain submission response, Overnight manual path, diamond hold/no-hold and mixed-source order. Use synthetic identifiers and no real credentials, payments, orders or emails.

## Acceptance tests
- [ ] Nightly 2 AM Eastern scheduling and Sync now both process mapped items without overlapping/double updates.
- [ ] Supplier/category/price-band markup computes correct retail and does not apply Module 8 metal repricing.
- [ ] Price/stock changes publish; new/discontinued items flagged; AJI names/descriptions/images unchanged.
- [ ] Sync report and failure notification contain old/new values, status and last successful refresh.
- [ ] Feed failure retains last good data; partial errors and retries do not erase valid stock or overwrite good snapshots.
- [ ] Checkout checks every exact supplier item and diamond; unchanged price continues.
- [ ] Changed price requires reconfirmation; unavailable item excluded with alternatives and no incomplete ring sale.
- [ ] Item older than 48 hours cannot complete paid purchase without successful live check.
- [ ] Live timeout creates pending confirmation under proposed policy; no capture/production/order submission until resolved.
- [ ] Staff confirms availability/price or cancels; revised retail requires consent and expired authorizations handled.
- [ ] Stuller mock order includes exact configuration, customer-supplied centre, AJI ship-to/order reference; confirmation stored.
- [ ] Staff review prevents sending until approved; retry or uncertain response does not duplicate procurement.
- [ ] Overnight manual/conditional automated paths, diamond hold capability and workshop manual production behave independently.
- [ ] Mixed-source order retains separate procurement status, cost and tracking; unauthorized staff/customer cannot access restricted fields.
- [ ] No live supplier request, payment, procurement or actual notification occurs in demo.

## Dependencies and estimation
Confirm Stuller and Overnight API access, mapped catalog scope, supported order operations, price/stock semantics, limits, idempotency/reconciliation, markup precedence, rounding, stale-data and pending-payment policy, staff review settings, AJI ship-to address, roles and notification recipients. Live supplier order automation must be tested against verified contracts before launch. No actual hours recorded. Estimate shared supplier sync, diamond procurement, stock, pricing, checkout and admin/report tasks only once across Modules 4, 5, 7, 8, 9, 10 and 13.
