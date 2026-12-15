# Module 7 — Inventory and staff workflow
Proposal Section 5.2 · BRD BR-07 · Client question 5

Status: planned, not implemented. Use Medusa v2 inventory, stock locations, reservations, orders and payment workflows where suitable; extend them for jewellery-specific stock types, holds, audit and staff UI. Validate actual framework behavior during implementation. Demo uses synthetic stock, supplier fixtures and simulated payments only.

## M07.01 — Inventory types and locations

| Type | Example | Source | Tracking |
|---|---|---|---|
| AJI-owned | 14K white gold band sizes 5–9; unique vintage ring | Staff or CSV | Quantity per variant at AJI Showroom; unique pieces have quantity 1, their own SKU and photos |
| Supplier | Stuller settings, Overnight Mountings styles | Nightly sync and live supplier check | Separate supplier locations; never combine with AJI-owned stock |
| Made-to-order | AJI designs manufactured after order | Staff product configuration | No finite stock tracking; available with production lead time displayed |

- Product inventory-type assignment and validation; SKU uniqueness; stock location mapping.
- Storefront availability by type; display production lead time for made-to-order.
- Separate supplier inventory from showroom quantities. Reuse Module 4/9 provider and sync work; do not estimate twice.
- Use manual demo sync and deterministic simulated live supplier check until credentials are available.
- Unique item must not be made available twice across variants or locations.

## M07.02 — Stock receiving and quantity adjustments
- Admin Inventory > Receive flow; scan SKU with supported input/scanner or search SKU.
- Create new one-of-a-kind piece, unique SKU, photos and quantity 1.
- Enter received quantity and reference (e.g. vendor invoice); update storefront availability after successful commit.
- Quantity adjustment screen with reason: count correction, damaged, sent for repair, other; record reference and actor.
- Validate quantities, prevent negative available stock, and detect concurrent edits.
- CSV template download, import validation, preview old/new quantities and errors before applying, confirm changes, report row results; prevent duplicate import effects.
- Phone/tablet-friendly staff controls.

## M07.03 — Manual stock holds
- Hold item/quantity for customer name, note and expiry date; record staff identity.
- Active holds reduce sellable quantity, not physical on-hand quantity.
- Current holds list, expiry and staff owner; release manually or automatically at expiry.
- Idempotent expiry job and server-side check of hold validity.
- Prevent holding unavailable quantity or double releasing. Restrict customer information to authorized staff.

## M07.04 — Returns and cancellations
- Order-linked return screen; restock (back to available) or not resaleable (repair/write-off).
- Support recording returned quantity and reason, prevent repeat restocking.
- Issue simulated refund from same screen, track refund reference/status.
- Cancellation releases allocated stock automatically when appropriate, voids uncaptured authorization or refunds captured payment.
- Do not restock physical items twice; cancellation after fulfilment must follow the return policy. Payment and stock retry operations must be idempotent.
- Reuse shared order/payment logic in Module 10.

## M07.05 — Payment-time inventory protection
Business requirement: adding to cart reserves nothing; failed/abandoned payment leaves no completed order or enduring reservation. Reduce sellable stock on successful paid order; only one customer can buy the last available item; losing customer must not be charged.

Proposed implementation (engineering design, subject to Medusa/payment-provider verification):
1. At final checkout, authorize (do not capture) the payment when supported.
2. Atomically claim the required available inventory with database transaction/locking or equivalent supported reservation workflow, including active staff holds. Only one concurrent claim for the last item succeeds.
3. Reject the losing checkout and release its authorization; return clear unavailable message. A temporary payment-time claim is not a cart reservation.
4. Complete capture/order allocation for the winner with idempotency, durable state and reconciliation; roll back/release on definitive failure. Handle uncertain external outcomes via reconciliation rather than blindly retrying or releasing stock.
5. Expire abandoned temporary claims safely; no completed order on failed payment; prevent duplicate capture/stock deduction from repeated events.
6. Supplier availability needs a fresh check/hold where supported; do not promise the same atomic guarantee across independent external suppliers or physical showroom sales not recorded in the system.

Demo uses mock authorization/capture, deterministic success/failure and concurrent checkout tests. Production payment methods (including those without separate authorization/capture) require separate verification before promising no charge for losing checkout.

## M07.06 — In-store sales (launch without The Edge)
- Quick Mark Sold / Hold action on mobile/tablet; record SKU, quantity, staff and reference.
- Daily store-sales CSV upload with preview, validation and idempotent processing.
- Availability updates immediately once staff records sale/hold. Aim for roughly 30-second staff interaction, not a verified performance result.
- Limitation: until staff records an in-store sale, online availability may be stale. Recommend immediate entry for unique items.
- Order acknowledgement states availability is confirmed by AJI (wording to be approved).
- When an online order conflicts with an earlier unrecorded in-store sale, staff can cancel and trigger refund or offer an alternative. Correct the inventory ledger without reintroducing already sold stock.
- The Edge two-way integration is optional Phase 2, estimated after API review; excluded from base/demo integration.

## M07.07 — Reports, permissions and audit
- Stock on hand, low stock threshold per item, sold out, active holds.
- Stock value at cost restricted to owners; prevent leakage via APIs/exports.
- Per-item movement history: actor, timestamp, old/new quantity, reason and reference; retain receiving, adjustments, holds, orders, returns, cancellation and CSV movements as applicable.
- CSV exports with role checks; distinguish on-hand, held/allocated and available quantities.
- Proposed demo model extensions: inventory type, low-stock threshold, stock movement/audit, staff hold, import batch/row results; use native Medusa records where feasible. Avoid duplicate sources of truth.
- Every stock-changing action updates availability from committed state; cache invalidation and error reporting.

## Demo seed and scenarios
Use synthetic AJI Showroom bands in sizes 5–9, a unique vintage ring (quantity 1), supplier setting items in separate locations and a made-to-order design. Seed low-stock items and current/expired staff holds. Use authorized sample images, no customer PII.

## Acceptance tests
- [ ] All three inventory types have distinct availability behavior; supplier stock never changes showroom stock.
- [ ] Receive stock using SKU search/scan; create unique item; storefront updates; audit contains actor/reason/reference and old/new quantity.
- [ ] Adjust quantity with reason; CSV preview does not mutate; confirm valid batch, reject invalid rows and prevent repeated application.
- [ ] Staff hold removes sellable quantity; manual release and expiry each restore availability once.
- [ ] Adding to cart reserves nothing; abandon cart/payment and verify no enduring claim or completed order.
- [ ] Two concurrent checkout attempts for quantity 1: exactly one completed paid order and one unsuccessful checkout with no capture; inventory never negative.
- [ ] Retry payment callback or workflow after interruption: no duplicate stock reduction, capture or order.
- [ ] Cancel order and verify allocation release and mock void/refund; repeated cancellation does not restock twice.
- [ ] Process returns with Restock and Not resaleable outcomes; only resaleable units return to available stock; refund history is linked.
- [ ] Mark unique item sold in showroom and verify it disappears/becomes unavailable online; test CSV store-sale import.
- [ ] Simulate delayed in-store update conflict; cancel/refund or offer alternative without restoring physically sold item.
- [ ] Low stock, sold out, current holds, inventory history and CSV export reconcile to seeded stock; cost reports visible to owner only.
- [ ] Made-to-order item remains available with lead time; fresh supplier check blocks unavailable supplier configuration.
- [ ] No live payment, supplier call or The Edge connection during demo.

## Estimate and dependencies
No actual development hours recorded. Estimate after consolidating Modules 4, 7, 9, 10 and 13 to avoid charging twice for supplier sync, payment workflows, roles and reports. Confirm AJI stock locations, SKU/barcode format, import fields, reasons, low-stock thresholds, owner role and payment/return policies. Production implementation requires verified supplier and payment contracts. The Edge integration is optional and separately estimated.
