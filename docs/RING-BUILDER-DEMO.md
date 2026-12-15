# Focused ring builder demo — active implementation scope

This document supersedes the earlier broad demo phases in README for the initial client demonstration only. All production proposal modules remain intact. Based on BR-04, BR-05 and limited BR-07/08/09/10/13 requirements, plus the latest clarification: independently selectable main and secondary stones, admin management, setting-first customer journey, dynamic metal price and cart preview. No application code implemented yet.

## Scope
Real Medusa v2 backend + Next.js storefront + PostgreSQL, authenticated Medusa Admin extensions, deterministic mock supplier adapters and persistent configuration/cart. Direct entry /ring-builder, no full homepage, no checkout, no payment/order creation or procurement (even simulated). Stop at cart. No live supplier credentials, scheduled feed, external messages or analytics. Mock JSON contracts are illustrative; demo tolerances are synthetic, not bench-approved. Use authorized representative photographs with labels; no generated ring renderings.

## D01 — Foundation
- Set up TypeScript workspace, Medusa backend, Next.js App Router, database, migrations, environment validation, seed/reset, one demo admin login.
- Verify compatible versions before scaffolding; use supported Medusa APIs where appropriate. Separate store/admin APIs. Demo-only provider configuration; no live supplier calls.
- Suggested structure apps/backend, apps/storefront, packages/shared-types, packages/supplier-contracts, packages/mock-data, tests, docs.

## D02 — Synthetic supplier data
- Stuller-like products and configure-product JSON fixtures (series/item, supported metal/color, ring size, seat locations/count/shape/size/dimensions, configured setting retail inputs, availability, image reference). One mock provider for settings and one for diamonds.
- Import selected series on demand; derive exact valid option matrix from fixtures, not a Cartesian product. Preserve admin titles/images, fit rules and deliberate price overrides on reimport; separate source price from override.
- Seed two published styles: solitaire (one required main diamond), two-stone/Toi et Moi (one main plus one secondary, independently required). Include a hidden Fit Review setting or configuration. Use 3–4 metal options across supported configurations, a few ring sizes, 24–40 synthetic natural/lab-grown diamonds including valid, incompatible, missing dimensions and unavailable examples. Demo fixtures, not actual supplier data.
- Seed intentionally unsupported combinations; e.g. one shape or size not available in a particular metal.

## D03 — Admin settings and stone positions
- Ring Settings list/create/edit, name, image, style, draft/fit-review/live, ring sizes, metal options and prices, external series/item mapping for imported settings.
- Stone positions data-driven per setting configuration, not a hardcoded main/side pair. Each has stable position ID/number, display label, role main/secondary, order, required flag, source treatment (customer-selectable loose diamond or included fixed accent), setting type, allowed shape(s), seat dimensions and approved demo fit rule references.
- Demo implements one or two required selectable positions, one stone per position. Model can extend to more positions later; paired accent groups, optional extra stones and matched sets beyond two are not part of this demo. Included fixed accents are not separately selectable/charged.
- Imported supported combinations remain constrained to source fixture options. Admin can enable subset/edit fit rules and price overrides; cannot invent supplier-supported combinations. Manually managed AJI styles may define their own configurations.
- Fit rule fields per position/configuration: shape, minimum/maximum length and width in mm, optional applicable ratio/depth limits; approve demo fit rules. Missing required seat/rule data stays in Fit Review, not available to customer.
- Admin option matrix/position editor and publish validation. Changes persist and affect storefront without code edits.

## D04 — Admin diamond inventory
- List/search/filter/create/edit diamonds; unique supplier stone ID, natural/lab-grown, shape, carat, color, clarity, cut where applicable, length/width/depth mm, retail price or private cost and configurable markup, availability, sample photo/certificate reference.
- Mark available/unavailable; incomplete data flagged; do not present missing measurements as compatible.
- One diamond inventory reused across all positions. Position role controls fit, not an arbitrary permanent main/secondary label on the stone. Allow admin preview of stones compatible with selected position and rule.
- Diamonds represent unique physical stones; the same ID cannot fill both positions or multiple cart lines simultaneously. Cart does not reserve stock.

## D05 — Compatibility and pricing service
- Single server-side fit engine per exact configuration and position: normalized shape and actual dimensions, applicable ratio/depth; carat is display/filter only. Reject missing/invalid measurements, rules, unavailable stone, duplicate stone ID, unsupported variant or wrong position.
- Return position-specific compatible results; exclude already selected stone IDs from other slots. On metal/size/shape changes, revalidate each selected stone independently; retain valid choices, flag/clear invalid choice with reason and alternatives.
- Setting price varies by exact metal/item and ring size. Admin-editable setting retail prices or private cost + simple markup. Diamond retail stored or derived from simple markup; use one defined source, no double markup.
- Price = configured setting retail + retail of each selectable diamond + optional fixed assembly fee (default zero). Included accents and sizing included once. Use integer minor units and USD for demo. No external metal feed, automatic formula, scheduled rates or complex pricing approvals. Supplier settings use configured supplier-derived prices, not AJI metal-weight repricing.
- Recompute totals server-side on changes and add-to-cart. Do not expose private costs or trust client totals.

## D06 — Customer storefront (setting-first only)
- Minimal AJI navy/gold branded header, ring listing and responsive configurator; no full website homepage.
- Select setting, then supported metal/color, ring size and available seat/shape/size options. Show representative image, exact configured setting price and available choices. Disable/hide invalid options.
- Generate selection steps from required stone positions: solitaire shows Main Diamond only; two-stone shows Main Diamond and Secondary Diamond independently.
- Open position-specific diamond list with compatible shapes/dimensions and natural/lab-grown, price and carat filters. Show price, carat, shape, dimensions and grading; pick/change stone.
- Show progress, selected component summaries, live total, explicit conflict explanation and compatible alternatives. Complete ring review only when all required positions valid. No diamond-first journey, wishlist, comparison, account, saved-ring references, appointment or custom request in initial demo.
- Use representative photographs, not fabricated composite renderings; images are not a proof of physical fit.

## D07 — Cart preview
- Use actual Medusa-backed guest cart or compatible custom line-item workflow; verify integration with selected version. One configured ring = one line with setting, selected metal/size, all selected stone positions/IDs, retail component breakdown and total.
- Store server-validated configuration snapshot and references; add only when all required positions valid, block modified client price/IDs and duplicate unique stones. Revalidate when adding/viewing stale configuration; display change and require reselection/reconfirmation.
- Remove item, return to edit and clear cart; persist across refresh. Quantity one per uniquely identified diamond configuration. No checkout button that initiates payment, no order creation, no reservations, taxes, shipping or discounts. Label cart preview as demo endpoint.

## D08 — QA and walkthrough
- Tests: fixture import idempotent; admin edits persist; one/two position UI; metal variant price changes; unsupported options hidden; separate compatible lists; duplicate ID rejected; invalid or incomplete seat/diamond excluded; both required positions enforced; change revalidates affected stones and total; server rejects tampered cart; one line retains distinct components; cart refresh/edit/remove; admin endpoints protected; no live requests/checkout/order creation.
- Local/staging demo setup with reset command and sample admin credentials supplied privately; final build and smoke test. Test mobile/desktop. No production deployment or hosting/support program.
- Walkthrough: admin opens solitaire, edits metal price and fit rule, customer selects setting and stone; admin opens two-stone and configures distinct oval main/pear secondary; customer selects both, changes metal, sees updated retail, attempts incompatible or duplicate diamond, fixes conflict, adds one complete line to cart. Show missing-fit configuration held for review.

## Example demo fixture (USD, illustrative)
Solitaire: 14K white 450, 14K yellow 480, 18K white 590, platinum 750; main round seat 6.5 mm, demo allowed diameter 6.4–6.6 mm. Round diamond 650 -> totals 1100, 1130, 1240, 1400 if fit remains valid.
Two-stone: 14K white setting 600, 18K white 780; main oval 8×6 mm, allowed 7.9–8.1 by 5.9–6.1; secondary pear 5×3 mm, allowed 4.9–5.1 by 2.9–3.1; illustrative applicable ratio/depth limits configured. Main diamond 650, secondary 250 -> total 1500 or 1680. Distinct IDs. Example prices already retail, no extra markup/fee. All examples synthetic and not manufacturing guidance.

## Preliminary engineering estimate
| Task | Hours |
|---|---:|
| D01 Foundation | 5 |
| D02 Fixtures/import | 5 |
| D03 Admin ring settings/positions | 10 |
| D04 Admin diamond inventory | 5 |
| D05 Fit and price service | 9 |
| D06 Storefront flow | 12 |
| D07 Cart preview | 5 |
| D08 Tests, staging setup and walkthrough | 5 |
| Total | 56 |
15% contingency = 8.4h, total 64.4h. Roughly 7–8 working days at 8h/day (64.4h slightly exceeds 8 full days); estimate 7–9 days allowing contingency. Assumes basic admin extensions, only two seeded ring types, no production hardening or live integration. Actual hours unrecorded; re-estimate after scaffolding. Track estimate, actual, status, evidence and blockers per D task.

## Production scope explicitly deferred
Full storefront/home/mega menu/catalog/CMS/SEO/marketing; diamond-first, compare/favourites, saved rings and accounts; full custom-order CAD/proposal workflow; showroom stock/holds/CSV, returns and reports; live Stuller/Overnight/diamond API sync, scheduled jobs, procurement; automatic metal feed/approvals, complex markups; checkout, tax, shipping, payment/financing, orders/fulfillment/refunds/promotions; Zendesk/Podium/social catalogs; optional try-at-home; full staff RBAC/reports/GA4/Meta; production hosting, monitoring and support. Original proposal requirements remain documented, not removed from production scope. Modules 14/15 detailed requirements not yet supplied.

## Implementation order
D01 -> D02 -> D03/D04 -> D05 -> D06 -> D07 -> D08. Use lint/typecheck/focused tests during development. Do not build unrelated modules or enable external transactions. Final client demo ends at cart preview.
