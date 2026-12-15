# AJI Jewellery Demo — Development Plan

Status: planning; no application implementation or deployment yet.

## Active initial demo scope

**[Standalone Interactive Ring Builder Demo](docs/RING-BUILDER-DEMO.md)** is the controlling scope for the client demonstration. Use plain HTML, CSS, JavaScript, synthetic JSON fixtures and browser localStorage only. Include customer ring selection, independently configurable main/secondary stone positions, admin editing of product-specific dimensions and metal prices, compatibility filtering and cart preview. No Medusa, Next.js, database, backend, authentication, homepage, checkout or real integrations. Preliminary estimate: 22 hours. The broader architecture and phases below are retained for future production reference, not demo implementation. No application code implemented yet.

## Goal
Build a functional mock-first Medusa v2 and Next.js jewellery storefront, ring builder and custom-order workflow. Use PostgreSQL, TypeScript, Tailwind, Medusa Admin, a pnpm workspace, Docker Compose and automated tests. Verify compatible versions before scaffolding. Use synthetic supplier data, private sample files, simulated payments and local email previews. No live supplier orders or payments. Replace provider adapters after actual API contracts and credentials are available; do not claim synthetic fit rules are bench-approved.

## Scope and module numbering
Use original proposal/BRD numbering. Shared functionality must be estimated once.

| Module | Scope | Requirements |
|---|---|---|
| 1 | Storefront browsing and product pages | Detailed |
| 2 | Shopping and marketing features | Detailed |
| 3 | Content, policy and contact pages | Detailed |
| 4 | Ring builder | Detailed |
| 5 | Diamond search and compatibility | Detailed |
| 6 | [Custom-order workflow](docs/modules/06-custom-orders.md) | Detailed |
| 7 | [Inventory and staff workflow](docs/modules/07-inventory.md) | Detailed |
| 8 | [Automatic metal-price feed and pricing](docs/modules/08-metal-pricing.md) | Detailed |
| 9 | [Supplier sync and ordering](docs/modules/09-supplier-sync.md) | Detailed |
| 10 | [Cart, checkout, payments and fulfilment](docs/modules/10-checkout.md) | Detailed |
| 11 | [Customer accounts, follow-up and social selling](docs/modules/11-customer-followup.md) | Detailed |
| 12 | [Try-at-home kit](docs/modules/12-try-at-home.md) | Optional; detailed; excluded from base demo |
| 13 | [Admin, staff roles, promotions and reports](docs/modules/13-admin-reports.md) | Detailed |
| 14 | Hosting, monitoring and support | Awaiting details |
| 15 | Project delivery journey | Awaiting details |

## Module 1 — Storefront (BR-01)
- Navy/gold original design, premium home, hero, setting/natural/lab-grown entry points, featured collections, education, reviews and Instagram placeholders.
- Responsive mega menu, engagement rings, wedding bands, diamonds, jewellery, gifts, education and about.
- Listing filters shape/style/metal/price, sort, swatches and incremental loading; sold-out/made-to-order handling.
- Product gallery, metal/size selection, dynamic price, labelled financing demo, specs, policies, related/matching bands, recently viewed, wishlist, cart, appointment and builder entry.
- Instant search across products, categories and articles. Admin-managed content, collections and banners.
- SEO URLs, metadata, product schema, sitemap, redirect support; mobile and browser QA.

## Module 2 — Shopping and marketing (BR-02)
- Last 12 recently viewed items, browser/account persistence, cross-device history, remove sold-out/unpublished.
- Related product rules and pinned Complete the Look/matching bands.
- Mock Google rating/reviews and Instagram posts, cache adapters, visibility and social links controls; no fabricated real testimonials.
- Delayed/exit-intent newsletter popup, consent, frequency cap, exclude checkout, optional welcome code, one mock marketing adapter with source tags.
- Saved ring reference, share link, confirmation email preview, inquiry with configuration, mock Zendesk ticket, admin lookup, appointment/payment-link simulation and availability recheck.

## Module 3 — CMS and contact (BR-03)
- About, Contact, Book Appointment, FAQ, Custom Design, Financing, Shipping, Returns and Exchanges, Warranty and Care, Ring Size Guide, Privacy, Terms, Accessibility, 4Cs, Metals, Lab vs Natural and Setting Styles.
- Custom About/Appointment layouts and reusable CMS templates, admin editing/publishing/navigation.
- Contact topic, name, email, phone, optional order number/message/photo, validation, spam protection and acknowledgement; mock Zendesk topic tags and assignment.
- Policy links in footer, checkout and emails. Use placeholder client wording until supplied.

## Module 4 — Ring builder (BR-04)
- Common setting provider abstraction for Stuller, Overnight and AJI-owned styles; synthetic Stuller fixtures, manual AJI fit data; defer live integrations.
- Import selected series, all supported exact items, metal quality/color, seat shape/size/dimensions, ring sizes, accents, stock, cost, lead time and configuration details. Derive option matrix only from supported combinations; no Cartesian product.
- Rule sets for solitaire, halo, three-stone, side-stone/pave and bands. Draft -> Fit Review -> Live; hide missing seat/rule data and discontinued items. Preserve AJI titles/descriptions/photos on sync; manual sync, logs and simulated nightly refresh.
- Setting-first and diamond-first flow; dependent options, hide unsupported side/band controls; exact item mapping; dynamic price, imagery, availability, ship estimate and recheck after changes.
- Exact approved image -> labelled same-style representative -> opt-in supplier fallback. Missing image report and optional hiding; no synthetic/recoloured product photos.
- Combined ring review, save/share/inquire/appointment/custom request, add to cart. Server rejects tampered or incompatible configurations; cached browsing fallback only, live/mock fresh check before payment.

## Module 5 — Diamond search and compatibility (BR-05)
- One synthetic diamond supplier adapter initially; natural/lab-grown, shape, carat, cut, colour, clarity, retail price, lab, polish, symmetry, fluorescence, dimensions, depth, table and ratio filters, media/certificate, favourites and compare up to four.
- One server-side fit engine: shape, length/width in mm, approved tolerance, applicable ratio/depth. Carat never determines fit. Missing dimensions/rules fail closed.
- Both directions, revalidate on change/add-to-cart/checkout, explain conflict and suggest fitting alternatives. Allow browsing non-fitting stones but prevent selecting them for current setting.
- Pricing: configured setting price including sizing/accents once, setting markup, diamond markup by type and price band, applicable labour, extras and rounding. Money in minor units and currency. Exclude centre-inclusive settings; customer-supplied centre flag. Never expose costs/margins in Store APIs.
- One cart ring with immutable separate setting/diamond/labour/markup snapshots, supplier identifiers, grading, fit dimensions, confirmation and hold references.
- Fresh price/availability/lead-time check; reconfirm changes, block unavailable items; simulate authorization, hold if supported, purchase confirmation, capture or release. Manual pending-confirmation path if hold unsupported. Idempotency and valid transitions. Mock Stuller submission; assembly states setting ordered, diamond secured, both received, bench, QC, shipped.

## Module 6 — Custom-order workflow (BR-06)
- Design Your Own page and ring/product entry points; automatically attach selected setting/configuration/diamond.
- Form: piece type, description, metal, stone preference, optional ring size, budget, required date, inspiration links, contact name/email/phone/method/consent. Up to 10 JPG/PNG/HEIC/PDF files, 10 MB each; validate content and size, private storage, spam protection. Unique AJI-C reference and acknowledgement.
- Admin queue search reference/name/email/phone, filters status/staff/piece/date, assign owner, priority, follow-up, tags and notifications.
- Statuses: New, In review, Awaiting customer information, With factory, Proposal sent, Revision requested, Approved, Paid, In production, Ready for pickup or shipping, Completed, Closed. Single timeline for messages, files, version/quote/status changes, approval, payment and order.
- Numbered design versions, images/videos, STL/3DM internal by default, change notes, per-file visibility, retained history. Separate internal factory discussion; staff upload files, not factory login.
- Private manufacturing/metal/stone/labour/finishing/shipping cost lines; fixed/percentage line or overall markup, rounding, manager override/discount; authorized staff only.
- Customer proposal: specs, selected renderings, retail, terms (full/deposit), delivery and expiry, secure link, PDF and email preview. No costs/margins in customer APIs, PDFs or emails. Refresh expired quote.
- Guest secure proposal access or account, rendering zoom, comments and image attachments, revision requests, staff notifications, updated version/proposal, revision limits and additional charges.
- Immutable approval records exact design/quote versions, customer name, timestamp and price. New revision invalidates prior approval for subsequent payment; prevent stale or expired payment.
- Approved custom item through Medusa checkout; simulate full or deposit and linked balance payment, tax/order confirmation, production/ready/shipped/pickup notices.
- Role-based access enforced server-side; customers see only their visible content, internal notes configurable for sales, manager-only costing unless granted; short-lived private file URLs, staff read/write audit, token expiry/revocation and no public CAD files.

## Architecture
apps/backend (Medusa modules, APIs, workflows, admin); apps/storefront (Next.js); packages/shared-types, supplier-contracts and mock-data; tests; docs.
Domain models: series/settings/configurations/locations/sizes/ring-type rules/fit tolerances/images; suppliers/diamonds; pricing/labour; ring configurations/order components/supplier transactions/sync logs; custom requests/messages/files/design versions/cost lines/quotes/approvals/payment links/audit events.
Use normalized provider contracts and runtime schema validation. Medusa backend owns trusted fit, price and order state. Storefront never calls suppliers directly. Demo mode fails closed if live provider is selected.

## Demo phases and acceptance
1. Foundation: scaffold apps, DB migrations and deterministic seed/reset.
2. Mock Stuller/diamond providers, settings sync, exact option matrix.
3. Fit and pricing engines with unit/integration coverage.
4. Premium storefront, both ring journeys, diamond search and imagery.
5. Admin settings, fit review, pricing and content management.
6. Commerce and simulated procurement with split components and rechecks.
7. Custom-order request through design versions, private costs, quote/PDF, revision, approval, deposit/full-payment simulation and order.
8. Final QA, staging and demo script.

Client demo A: premium storefront. Demo B: valid ring, incompatible rejection, change-induced conflict, diamond-first, missing-fit review, price/availability changes, split order record. Demo C: submit request, staff upload version, private cost, secure quote, customer revision and approval, simulated payment and production. Test that internal files/costs never leak, stale approvals cannot pay, and no live requests occur. Run lint/typechecks/tests each phase and final build/staging checks.

## Mock adapters and fixtures
Stuller: Products GET/POST, Configure Product, Stone Families/Best Fit, Metal Rates, Submit Order semantics. Diamond: search/get/capabilities/hold/purchase/release. Payment: authorize/capture/release. Mock APIs are illustrative contracts, not exact vendor responses. Seed valid and invalid combinations, missing measurements/seat data, unavailable/discontinued items, price changes and supplier failure. Demo-only credentials, references and certificates; no real customer records.

## Scope boundaries
Optional separately: factory portal, interactive CAD viewer, SMS/Podium, formal e-signatures, abandoned-cart automation, loyalty, extra diamond suppliers and try-at-home. CAD/rendering creation is not included; AJI supplies assets. Google/Instagram/Zendesk/email/financing are mocked until real authorization and terms are confirmed.

## Estimate and time log
Prior 88-hour ring-builder-only estimate does not cover expanded storefront and custom-order scope. Re-estimate after remaining module details and demo/production split. Do not publish confidential quotation rates in this public repository. Track phase/module/task, estimate, actual hours, status, evidence and blockers; all actual hours currently unrecorded. No implementation is represented as complete.
