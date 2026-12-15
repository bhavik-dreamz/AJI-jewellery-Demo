# Module 13 — Admin, staff roles, promotions and reports
Proposal Sections 5.1, 5.6 and 5.7 · BRD BR-07, BR-10

Status: planned, not implemented. Extend Medusa Admin as the central business interface, using native capabilities where appropriate. Reuse functionality from Modules 1–11; optional kit administration is conditional on Module 12 approval. Do not build a separate CRM to replace Zendesk.

## M13.01 — Staff authentication and authorization
- Individual staff accounts, sign-in, logout, secure sessions and account lifecycle management.
- Owner/manager and sales staff roles; configurable permissions where the requirement allows.
- Enforce permissions at the backend/API, workflow and export layers, not merely by hiding UI navigation.
- Audit sensitive reads and changes with actor, timestamp, entity and action; protect private costs, files and customer data.
- Owner-only stock value at cost report remains distinct from manager access to other permitted supplier costs.

| Area | Sales staff | Manager / owner |
|---|---|---|
| Products, content, banners, pages | Edit if allowed | Full |
| Orders, fulfillment, returns, payment links | Yes | Yes |
| Inventory, holds, CSV import | Yes | Yes |
| Saved rings, customer-facing custom requests | Yes | Yes |
| Supplier identities/costs, markups, margins | No | Yes |
| Factory discussions | If AJI allows | Yes |
| Custom-order costs | No by default | Yes |
| Metal prices, pricing rules, tolerance tables | View (non-sensitive permitted fields) | Full |
| Staff accounts/roles, settings, tax | No | Full |

Resolve overlapping permissions explicitly during discovery. In particular, sales read-only pricing-rule access must not reveal restricted markup, margin or supplier cost; provide a redacted view. Manager/owner distinction and allowed custom-cost exceptions must follow AJI-approved permissions, with deny-by-default behavior.

## M13.02 — Central staff dashboard and daily workflow
- Morning summary: new orders, supplier confirmation pending, nightly sync report, price changes awaiting approval (restricted to authorized approvers).
- Order work queues: supplier submission progress, production status, orders ready for fulfillment.
- Customer work queues: Zendesk ticket links, due custom-order follow-ups, saved-ring lookup by reference.
- Inventory work queues: deliveries, store sales, holds, returns/restock.
- Weekly manager links to sales, inventory and custom-order reports, and promotion planning.
- Deep link to authoritative module records; use role-filtered counters and actionable queues, not duplicate stores of truth.
- Demo uses synthetic seed records and mock integration state.

## M13.03 — Product and content management
- Create AJI-owned design with title, description, authorized images, categories, collections and SEO fields.
- Variants by metal, karat and size, unique SKU, inventory/pricing type, weight, labour and stones for eligible metal-based pricing (Module 8).
- Bulk-create/update products using CSV; validate required fields, variants, pricing eligibility and duplicate SKUs, preview changes before applying, report row-level results and prevent repeated import side effects.
- Draft, publish now and scheduled publish; use timezone-aware schedule and idempotent publication job.
- Supplier discontinued flags and visibility controls; preserve staff-owned content during supplier sync (Module 9).
- Reuse Module 1–3 product, banner, page and collection content controls; preserve role restrictions.

## M13.04 — Promotion administration
- Reuse Module 10 promotion engine: percentage, fixed amount, free shipping, buy-X-get-Y, code or automatic.
- Eligibility by products, collections, customer groups, minimum spend; dates and usage limits.
- Staff preview of eligible example cart and discount outcome before activation; authorized activation/deactivation and audit.
- Promotion report with usage and associated revenue; define treatment of canceled/refunded orders and multiple promotions before production.
- Sale and VIP price lists remain part of shared Module 10 pricing scope. Do not estimate a second engine.

## M13.05 — Sales and inventory reports
- Sales by day, product, category and channel; average order value; Affirm share.
- Stock on hand, low stock, holds; owner-only stock value at cost.
- Reuse inventory records/history from Module 7 and order/payment data from Module 10.
- Date range, consistent business timezone, currency and filters. Proposed demo definitions: net merchandise revenue after discounts/refunds excluding tax and shipping; average order value = selected net merchandise revenue / qualifying paid orders; Affirm share = qualifying orders paid with Affirm / qualifying paid orders. Confirm definitions, partial refunds, deposits, mixed currencies and channel attribution with AJI.
- Inventory value = physical on-hand quantity × approved unit cost, using AJI-approved valuation method; avoid mixing supplier inventory into owned valuation.
- Role-restricted reports and CSV export where applicable; use source records and reconcile totals to synthetic fixtures.

## M13.06 — Ring builder and custom-order reports
- Most-viewed settings and diamond shapes, saved rings and conversions.
- Custom requests by status, time to proposal and approval rate.
- Reuse Module 6 weekly report definitions and Module 2/4 saved-ring references; distinguish approval from paid conversion.
- Proposed demo definitions: count deduplicated view events; saved-ring conversion = qualifying paid ring orders linked to saved-ring references / saved rings in selected cohort; approval rate = requests with valid approval / requests sent a proposal in defined cohort. Confirm denominators, attribution window and event rules with AJI.
- Track only necessary analytics events, avoid private costs/customer identifiers in browser analytics.

## M13.07 — GA4 and Meta tracking
- Integrate storefront traffic and marketing tracking using configured GA4 and Meta identifiers, subject to approved consent and privacy rules.
- Proposed commerce events: product/list views, ring-builder interactions, add to cart, begin checkout and purchase; agree event mapping with AJI.
- Deduplicate purchase events with stable non-sensitive transaction identifier; do not send private supplier cost, CAD, custom-order discussions or unauthorized personal data.
- Demo uses local event preview/debug logging only; no live analytics requests or ads. Verify real tracking configuration, consent, platform requirements and reporting before production.
- Meta marketing tracking is distinct from optional social product catalog integrations in Module 11.

## Shared architecture and estimation
Use native Medusa product, customer, inventory, order, pricing, promotion and admin facilities where suitable; verify actual role/extension support during implementation. Add custom admin pages, permission enforcement, reports and audit only where required. Keep Zendesk as support system, custom-order discussions in Module 6 and supplier procurement in Module 9. Proposed extensions: staff permission policy, dashboard queries, report definitions, scheduled publishing and analytics event records. All actual development hours are unrecorded; consolidate cross-module implementation estimates to avoid double counting.

## Acceptance tests
- [ ] Individual staff sign-in and correct role-specific navigation.
- [ ] Sales cannot retrieve supplier identities/costs, margins, restricted custom costs, staff settings or tax via direct API or export.
- [ ] Authorized manager can manage pricing, fit rules and permitted product/content operations; sales view is redacted.
- [ ] Owner-only inventory value report protected from unauthorized users, including managers without owner permission.
- [ ] Dashboard shows correct new orders, pending confirmations, sync results, approval counts and relevant follow-ups.
- [ ] Staff can navigate to order, saved ring, Zendesk/mock ticket, custom request and inventory records without duplicated state.
- [ ] Create AJI design with variants, pricing inputs, SEO and collections; validate fields and unique SKU.
- [ ] CSV preview does not mutate; confirmed valid import applies once; errors are reported.
- [ ] Draft, immediate and scheduled publishing; discontinued supplier flags preserve AJI content.
- [ ] Promotion preview, activation, usage limits and revenue report reconcile with checkout records.
- [ ] Sales, AOV, Affirm share and inventory reports reconcile with seeded records and permission rules.
- [ ] Ring-builder views/saved conversions and custom-order status/time/approval reports reconcile with seed events.
- [ ] GA4/Meta mock event preview respects consent, deduplicates purchase and excludes restricted data.
- [ ] No live analytics, payment, supplier order, CRM communication or real customer data in demo.

## Dependencies
AJI confirms exact staff permission matrix, owner/manager distinctions, dashboard priorities, product CSV fields, scheduling timezone, promotion policies, report formulas, channel attribution, valuation method and analytics/consent requirements. Production GA4 and Meta configuration requires AJI account access and verified tracking setup.
