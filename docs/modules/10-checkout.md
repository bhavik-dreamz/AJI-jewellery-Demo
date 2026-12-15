# Module 10 — Cart, checkout, payments, shipping, tax and fulfillment
Proposal Sections 5.3–5.6 and 9 · BRD BR-10

Status: planned, not implemented. Use Medusa v2 native commerce, payment, promotion, tax and fulfillment capabilities where suitable; extend workflows where jewellery-specific requirements demand it. Demo uses synthetic orders, mock payment/shipping/tax adapters and local notification previews. No real charges, shipments or messages.

## M10.01 — Cart and order summary
- Cart with normal jewellery products, loose diamonds, configured rings and approved custom-order items.
- Built ring shown as one line with setting and diamond details; retain separate internal component records (Modules 4/5).
- Quantity updates, removal, persistent cart and server-calculated subtotal, discount, shipping, tax and total.
- Discount-code input, clearly labelled mock Affirm monthly payment message and estimated delivery date.
- Preserve accepted custom-order proposal price/expiry and deposit terms (Module 6); do not silently apply standard metal repricing to a custom quote.
- No stock reservation from adding to cart (Module 7).

## M10.02 — Checkout contact and addresses
- Guest checkout or customer sign-in; contact and billing/shipping address fields.
- US and Canada address support, country/state/province validation and address suggestions via mock adapter.
- Allow manual address entry when suggestions are unavailable; preserve validated customer input.
- Region, currency and available shipping/payment options determined server-side. Confirm actual US/Canada currency policy, address provider and account requirements with AJI.
- For pickup, collect necessary contact/billing data without requiring a shipping destination.
- Responsive checkout with clear step states, validation, back navigation and recoverable errors.

## M10.03 — Shipping and pickup
- AJI-configurable shipping methods: free insured shipping, Express, Overnight and in-store pickup at Walden Galleria (illustrative options).
- Shipping eligibility rules by region, item/category, cart value and fine-jewellery insurance/signature requirement.
- Restrict fine jewellery to permitted insured, signature-required services; filter ineligible methods server-side.
- Show shipping cost and estimated delivery date before payment; combine product/supplier/production lead times with applicable service estimates.
- In-store pickup as separate fulfillment method, pickup instructions and ready notification.
- Mock rates, carriers, delivery estimates and tracking in demo; real carrier services, insurance and pickup policies require discovery.

## M10.04 — US and Canada tax
- Calculate tax on products and shipping according to AJI-configured tax rules for US states and Canadian provinces (GST, HST, PST as applicable).
- Admin-managed tax rates/rules supplied by AJI or accountant; no assumption of current statutory rates, nexus, registration, exemptions or shipping taxability.
- Recalculate after address, shipping or discount changes; retain tax breakdown and accepted order snapshot.
- Use synthetic tax fixtures clearly labelled for demo; verify actual jurisdiction, pickup sourcing, currency, rounding and refund tax rules before production.
- Server-side calculations; never accept client-supplied authoritative tax totals.

## M10.05 — Final price, fit, stock and supplier checks
- Recheck exact supplier settings/finished jewellery and diamonds before payment (Modules 5/9).
- Recheck published AJI prices (Module 8), ring compatibility (Module 4), promotion eligibility and showroom availability (Module 7).
- Show changed price or delivery date and obtain customer reconfirmation; unavailable items blocked with alternatives.
- Preserve configured ring integrity; never sell a partial ring by silently dropping its diamond or setting.
- Apply Module 9 proposed pending-confirmation policy when supplier unreachable; old/stale data cannot authorize a completed purchase without required live validation.
- Atomic inventory claim at payment step where required; no durable reservation or completed order after definitive payment failure. Use idempotency and reconciliation for uncertain payment outcomes.

## M10.06 — Payment methods and lifecycle
- Stripe card, Apple Pay and Google Pay; Affirm financing as eligible. Demo shows mock payment methods/financing clearly labelled; actual provider activation, region/device eligibility and supported capabilities are subject to discovery.
- Central payment adapter: authorize, capture, void/release, refund, status/reconcile; use native Medusa payment integration where suitable.
- Orders requiring supplier confirmation use authorization then capture, only after required confirmation (Modules 5/9). No live payments in demo.
- Affirm decline returns customer to choose another method; release temporary stock claim, no completed order or lasting reservation.
- Source business rule: uncaptured card authorizations released within seven days. Proposed implementation uses actual provider capture deadline and an earlier safe deadline if required; do not assume all cards/wallets/Affirm have a seven-day authorization window.
- Track authorization expiry, chase pending supplier confirmations before deadline, release/void if unresolved, and require fresh authorization or customer-approved payment link when necessary.
- Do not offer payment method for deferred-confirmation order unless its authorization/capture behavior supports required safeguards; confirm fallback policy with AJI.
- Idempotent payment callbacks, capture, refund and order creation; verify webhook authenticity in production, reconcile uncertain events before retrying.
- Prevent duplicate charges, double stock deductions and payment on outdated cart/quote.

## M10.07 — Order confirmation and staff processing
- Thank-you page and branded confirmation email: order number, item details, delivery estimate and policy links.
- New-order staff notification and order list with payment status; pending confirmation is distinct from paid/ready.
- Supplier procurement via Module 9 (automatic or manual depending on capabilities); preserve component references.
- Staff production states: Components ordered, In production, Setting, Quality check, Ready to ship.
- Map shared ring assembly and custom-order statuses from Modules 4/6/9 to one consistent order/fulfillment state model; retain component-level status and avoid contradictory transitions.
- Configurable customer email preview at each stage; audit status changes with staff identity and timestamp.

## M10.08 — Fulfillment, shipment and pickup
- Staff create full or partial fulfillments with items/quantities, carrier and tracking number.
- Validate unfulfilled quantities; avoid duplicate shipment, track multiple fulfillment records and remaining items.
- Send shipping email with customer shipment tracking and items shipped; supplier-internal tracking remains restricted under Module 9.
- Pickup: Ready for pickup email, staff confirmation of collection, completion status.
- Delivery and fulfillment history on order; no real carrier booking or label purchase in demo. Carrier automation beyond the described manual tracking workflow is not assumed.

## M10.09 — Post-order service and staff payment links
- Returns, exchanges, full/partial refunds and order edits via order screen.
- Reuse Module 7 return/restock/cancellation and refund rules; prevent double refunds, restocks or allocations.
- Recalculate financial/tax/shipping impact of order edits as applicable; require approval/payment for added charges and preserve original transaction history.
- Staff create customer order after appointment, or balance request linked to custom-order reference (Module 6).
- Generate secure expiring payment link, tied to authoritative amount, currency and order/quote version; preview email or text in demo.
- Validate link status and eligibility before payment; prevent expired/revoked/superseded or duplicate link payments.
- Production email/SMS transport and text consent/provider to confirm. Text payment-link delivery does not imply optional SMS/Podium custom-order status automation is included.

## M10.10 — Discounts, promotions and special price lists
- Percentage, fixed amount, free shipping and buy-X-get-Y promotions; code-based or automatic.
- Eligibility by product, collection, category, customer group, minimum spend, start/end dates and usage limits.
- Sale price lists and special group prices (e.g. VIP).
- Admin create/edit/activate/deactivate; storefront display and checkout revalidation.
- Enforce eligibility, limits and expiry server-side; protect concurrent redemption; calculate discount allocations consistently for partial refunds.
- Proposed design: explicit stacking/priority rules; confirm compatibility with supplier-funded prices, configured ring lines, custom quotes/deposits and tax treatment with AJI. Do not assume all promotions can stack.

## Admin screens and shared data
Use Medusa cart, customer, region, pricing, promotion, order, payment, fulfillment and inventory records where appropriate. Extend only where required: jewellery configuration/price snapshot, supplier confirmation/claim state, production events, shipping insurance/signature eligibility, payment-link record, tax-rule configuration and notification audit. Staff order screen shows payment/fulfillment/production status, customer-visible item details and role-restricted internal data. Reuse Module 13 roles and reports.

## Demo fixtures
Synthetic US and Canadian customers/addresses; showroom band, unique item, supplier setting, configured ring, loose diamond and custom quote balance. Mock free/express/overnight/pickup options, insured/signature flags, tax fixtures, percentage/fixed/free-shipping/BXGY and VIP promotion, changed-price/out-of-stock/timeout scenarios, successful and declined payment, expiring authorization, partial shipment and return.

## Acceptance tests
- [ ] Cart shows one configured ring line with setting/diamond details, discount, estimated date and correct server total.
- [ ] Guest and signed-in checkout, US/Canada validation, address suggestions and manual fallback.
- [ ] Fine jewellery only shows eligible insured/signature options; pickup and shipping rates/estimates validated.
- [ ] Synthetic US and Canadian taxes recompute correctly for shipping, discounts and address changes.
- [ ] Supplier price/availability and diamond fit rechecked; changed price reconfirmed; unavailable ring blocked without component loss.
- [ ] AJI price changes, promotion expiry and showroom stock rechecked at payment.
- [ ] Mock card/wallet/financing success and decline; Affirm decline permits alternate method without enduring reservation.
- [ ] Pending supplier confirmation authorizes but does not capture under agreed demo policy; capture after confirmation only.
- [ ] Expired authorization safely released; earlier provider deadline honored; no duplicate capture or stock change.
- [ ] Concurrent last-item checkout allows one paid order; failed checkout not captured.
- [ ] Branded order confirmation and staff notification contain correct order details and no private costs.
- [ ] Staff production states and notification previews follow valid transitions.
- [ ] Full/partial shipment tracks correct quantities and customer tracking; pickup readiness and collection handled.
- [ ] Return/exchange/refund/order edit preserve stock and financial history; no double refund/restock.
- [ ] Secure staff payment link and custom-order balance checkout use approved price, expire and cannot be paid twice.
- [ ] All four promotion types, automatic/code eligibility, dates, usage limits and VIP prices work; unauthorized use rejected.
- [ ] No real payment, shipping, supplier procurement, email or SMS in demo.

## Dependencies and estimation
AJI confirms shipping services, rates, insurance/signature rules, pickup workflow, delivery estimates, regions/currencies, tax rates and accountant guidance, payment methods/authorization deadlines, promotions and stacking, refund/exchange/order-edit policies, notification channels and role permissions. Source supplied ends at tax rates set by AJI or its accountant; no additional tax or operational policy inferred as agreed. Mock demo rules above are proposed engineering decisions. Estimate once with Modules 4–9 and 13; no actual implementation hours recorded.
