# AJI Jewellery — Standalone Interactive Ring Builder Demo

Status: plan only. This is the controlling initial demo scope and supersedes all earlier demo stack, implementation phases and estimates. Production proposal remains unchanged.

## Objective
Demonstrate how staff manage ring-specific stone positions, fitting dimensions, metal choices and prices, and how customers select compatible diamonds and see the total. The demonstration ends at a cart preview. It is not a production application.

## Technology
Plain HTML, CSS and JavaScript; synthetic JSON seed fixtures; browser localStorage to share edits and cart state between admin and customer views on the same browser/origin. No Medusa, Next.js, Node backend, database, authentication, API server, external integrations, package installation or application build required. Serve via any simple static HTTP server or static host. Browser-side validation is demonstration logic only, not secure production enforcement. No actual customer information or private supplier costs. 

Suggested files: index.html (customer builder and cart), admin.html (admin simulation), assets/styles.css, js/data.js (JSON-compatible seeds), js/store.js (persistence/reset), js/fit.js (shared fit rules), js/builder.js, js/admin.js. Seed fixtures may instead be JSON loaded over HTTP. Use authorized representative imagery or neutral diagrams.

## D01 — Demo data and shared state
- Seed at least two rings: solitaire (one main diamond), two-stone (main and independently selectable secondary diamond).
- Seed 3–4 metal variants (14K white/yellow, 18K white, platinum as applicable), supported ring sizes and exact combinations; at least one intentionally unsupported option.
- Seed 20–30 synthetic natural/lab-grown diamonds with unique IDs, shapes, length/width/depth mm, carat, colour, clarity, retail price and availability. Include incompatible, unavailable and missing-measurement examples.
- Store settings, metal variants, stone positions, fit rules, diamonds and cart in localStorage; seed/reset action. Admin changes appear in customer view on navigation/reload (storage-event refresh optional).
- No real supplier API or import service. Stuller-inspired JSON is illustrative and unverified.

## D02 — Admin simulation
- Ring list; add/edit/delete or unpublish ring, name, style, image reference and draft/live/fit-review state.
- Per-ring metal variants: metal/colour, price, ring size options, availability and supported combination definitions.
- Per variant/configuration, add/edit/remove stone positions (demo supports one or two required selectable positions). Stable position ID, label, role main/secondary, allowed shape and seat size, min/max length and width in mm, optional applicable depth/ratio limits. Show nominal dimensions and tolerance explicitly; validate ranges.
- Product-specific configuration: different rings and metal/configuration combinations may have different seat rules. Do not hardcode same diamond dimensions across all products. Prevent publishing if required position lacks valid fit data; keep in fit review.
- Diamond inventory list; create/edit unique diamond ID, natural/lab type, shape, dimensions, carat, colour, clarity, retail price and available/unavailable state. Preview compatible diamonds for each ring/position.
- Save edits to browser storage; reset seed. Admin is an explicitly labelled demo view, not authenticated. Only synthetic data.

## D03 — Customer builder
- Direct ring listing page, minimal navy/gold AJI design. No homepage.
- Select ring, metal and supported ring size/seat option if offered. Show setting price, representative photo/diagram and current seat details.
- Render selection steps from product positions: one main for solitaire; main and secondary for two-stone. Each position has own list of fitting diamonds. Allow choose/change/remove, basic natural/lab filter and shape/carat/price display.
- Shared fit function checks shape, actual dimensions, availability and optional ratio/depth as configured. Carat never determines fit. Missing dimensions/rules cannot qualify. Exclude same unique diamond ID from other position.
- On ring, metal or seat change, revalidate selected stones; keep valid selections, clear/flag invalid ones and offer compatible alternatives.
- Update price immediately: selected setting retail price + all selected diamond retail prices. USD minor-unit math; no double charging. Metal selection uses explicit variant price, not live metal feed.
- Complete ring preview with setting and each diamond, price breakdown and total; add to cart enabled only when required positions valid.

## D04 — Cart preview
- One line per complete ring, with ring, metal, size, diamond IDs/positions, price breakdown and total.
- Shared validation at add-to-cart, revalidate cart against admin edits when reopened; show changed price or unavailable/invalid selection and ask user to fix it.
- Remove/clear item, edit configuration, persist on refresh. Prevent duplicate diamond IDs across positions and cart lines in the current browser; no stock reservation.
- No checkout, payment, shipping, tax, order creation or actual purchase.

## D05 — Quality and client walkthrough
- Verify admin edits persist, ring-specific position count and dimensions, independent compatible lists, incompatible/missing/unavailable rejection, duplicate stone prevention, metal price updates, revalidation on changes, cart totals and persistence, reset and mobile/desktop usability.
- Demonstration: open admin, configure solitaire main round seat 6.5 mm; customer selects compatible stone. Open two-stone, configure oval 8×6 mm main and pear 5×3 mm secondary; customer picks both, changes metal, sees new price and adds to cart. Edit one seat range in admin, reopen customer builder and show changed compatible results. All tolerances synthetic, not approved physical fit specifications.
- Clearly label all screens demo; browser storage is not multiuser, secure or production-ready. No actual supplier calls or payments.

## Example synthetic retail prices
Solitaire setting: 14K white $450, 14K yellow $480, 18K white $590, platinum $750. Main diamond $650; white gold total $1,100, platinum $1,400 if fit unchanged.
Two-stone setting: 14K white $600, 18K white $780; main oval $650 and secondary pear $250; totals $1,500 and $1,680. Prices are illustrative, not a quotation or live supplier prices.

## Preliminary estimate
| Task | Hours |
|---|---:|
| D01 Static structure, fixture data and storage | 3 |
| D02 Admin ring/variant/position and diamond management | 7 |
| D03 Customer builder and compatibility/pricing | 7 |
| D04 Cart preview | 2 |
| D05 Responsive QA, reset and walkthrough | 3 |
| Total | 22 |

Estimate assumes basic UI, 2 seeded ring types, no backend or production infrastructure. Allow 3–4 working days for one developer including modest contingency; not a committed deadline. Actual hours not recorded.

## Excluded
Medusa, Next.js, PostgreSQL, backend, authentication, real supplier API/sync, automatic metal rate feed, full storefront/homepage, checkout, payments, tax/shipping, order/fulfillment, customer accounts, saved rings, custom orders, inventory procurement, CRM/social, try-at-home, full permissions/reports, production hosting/support. Diamond-first and advanced comparison are deferred. All original production requirements remain documented separately.
