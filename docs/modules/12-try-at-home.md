# Module 12 — Try-at-home kit (optional)
Proposal Section 12 · BRD BR-12 · Client question 7

Status: optional, planned only; excluded from the base demo and base implementation unless separately approved. The supplied commercial amount is kept in the private quotation, not this public repository. The proposed customer journey is based on the reference approach supplied by AJI; no claim of independently verified competitor functionality.

## M12.01 — Eligibility and kit builder
- Try at Home information page and CTA on eligible product pages.
- Select up to five styles by default; configurable limit, ring size or ring sizer.
- Maintain dedicated sample/replica kit inventory per style and size, separate from retail stock.
- Prevent adding styles with insufficient kit stock; one active kit per customer by default, configurable.
- Confirm kit contents, eligibility, customer identity policy, service area and commercial terms with AJI.

## M12.02 — Request and payment
- Collect customer contact, shipping address and payment method through secure checkout.
- Configurable refundable authorization or captured refundable deposit, plus any separate kit fee.
- Clearly disclose amount, try-on period, return terms and missing/damaged-item policy before consent.
- Atomically allocate kit inventory when request is accepted; reject competing allocation and unwind any payment claim.
- Track authorization, deposit, fee, refund and damage charge independently with idempotency and audit history.
- Default proposed try-on duration is five days. Start point (delivery or another event), grace period and active-kit release rules require AJI approval.
- Authorization validity depends on actual provider capture deadline, not a guaranteed seven days. Use a refundable deposit where expected shipment/try-on/return duration exceeds a safe authorization window; never capture an expired authorization. Confirm payment provider rules and customer authorization for damage charges.

## M12.03 — Staff kit dashboard and dispatch
- List kit requests, selected pieces, customer, size, payment status, due date, staff actions and overdue indicators.
- Pick and verify pieces; Ship action creates outbound and prepaid return labels using EasyPost or Shippo with AJI's FedEx/USPS account, subject to supported services.
- Store both label references and tracking numbers; avoid duplicate label purchase on retry; reconcile uncertain carrier responses.
- Dispatch email includes tracking and prepaid return instructions.
- Demo if separately approved: simulate labels, tracking and email; no real shipments or carrier charges.

## M12.04 — Try-on, tracking and return workflow
- Lifecycle: Requested → Dispatched → With customer → Returning → Received complete (or exception review for missing/damaged items) → Closed.
- Tracking updates from carrier events, with deduplication and safe handling of out-of-order events.
- During try-on period send configurable reminders linking to eligible products and appointment booking.
- Returning status triggered by return label scan; maintain audit trail and allow authorized staff correction.
- On physical receipt check every piece; mark complete or record missing/damaged pieces and condition.
- Release authorization or refund captured refundable deposit after satisfactory check-in; send confirmation.
- For missing/damaged items, staff review and charge only the agreed amount under the approved terms and valid payment authorization; do not automatically assume full deposit forfeiture.
- Return only usable, checked-in sample pieces to available kit stock; damaged/missing pieces remain unavailable.
- Highlight overdue kits, send reminders and staff alerts; define escalation policy with AJI.

## M12.05 — Conversion and reports
- Link kit to subsequent ring order or appointment.
- Optional kit fee credit against purchase if enabled; validate eligibility and prevent repeated credit/redemption.
- Report kits out, overdue, returned, sample stock per style/size and conversion to sales.
- Proposed conversion metric: kits with linked qualifying purchase divided by dispatched kits in a selected cohort; confirm attribution window with AJI.
- Reuse Module 10 checkout/payment/fulfillment, Module 7 inventory patterns, and Module 13 reports/permissions; do not duplicate base commerce tasks.

## Data and acceptance plan (if separately approved)
Proposed data: kit, kit item, sample stock allocation, authorization/deposit/fee, label/tracking, inspection, reminder and credit records. Use isolated sample stock and durable transitions.
- [ ] Eligible CTA, size/ring-sizer choice and configurable five-style limit.
- [ ] Out-of-stock kit style and concurrent last-sample allocation blocked.
- [ ] One-active-kit limit and authorized override/configuration.
- [ ] Mock authorization/deposit and separate fee, no duplicate charge.
- [ ] Staff pick/dispatch generates mock outbound and return labels once.
- [ ] Tracking advances lifecycle without duplicate/out-of-order regression.
- [ ] Five-day configurable reminders and overdue staff alerts.
- [ ] Complete inspection releases/refunds deposit and returns usable stock once.
- [ ] Missing/damaged pieces require review; only authorized amount charged; stock remains unavailable.
- [ ] Authorization expiry handled safely; no charge using expired authorization.
- [ ] Optional fee credit applies once and reports reconcile to kit records.
- [ ] No live payment, label purchase, shipment or email in demo.

## Dependencies and scope boundaries
AJI approves kit contents, maximum styles, sizing, deposit/fee, try-on timing, return and damage terms, service region, carrier account, insurance and jewelry restrictions, reminder schedule and conversion credit. Carrier label charges are separate at AJI's rates. Replica/sample pieces are recommended in the supplied scope to reduce risk. Verify carrier and payment contracts before production. No implementation hours recorded; estimate separately from the base demo and fixed-scope modules.
