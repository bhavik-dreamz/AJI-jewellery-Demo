# Module 11 — Customer accounts, follow-up with Zendesk and social selling
Proposal Sections 9.1 and 9.2 · BRD BR-11 · Client question 9

Status: planned, not implemented. Base scope integrates Zendesk instead of building a separate CRM. Medusa remains the source for customer and commerce records; Podium conversations remain in Podium; custom-order conversations remain in Module 6. Demo uses synthetic customers, a mock Zendesk adapter and local email/widget previews. No actual customer contact or external ticket creation.

## M11.01 — Customer authentication and account
- Email/password registration from header or checkout; sign-in, logout and password recovery.
- Use Medusa authentication/customer records where suitable. Verify email ownership and secure sessions; protect all account data by authenticated customer ownership.
- Account dashboard: order history, order details, shipment tracking, saved addresses, wishlist, saved rings with unique references, custom-order proposals and recently viewed products/diamonds.
- Address create/edit/remove, with shared address validation from Module 10.
- Link eligible guest purchases or proposals only after verified ownership; do not expose records based solely on a matching email or guessed reference.
- Responsive desktop/mobile account screens, loading/empty/error states.

## M11.02 — Saved items and cross-device synchronization
- Persist wishlist and saved-ring records to authenticated customer account; retrieve on other devices.
- Reuse Module 2 recently viewed history (last 12 items), saved ring reference, share and availability rules.
- Proposed demo behavior: merge anonymous saved items on verified sign-in, deduplicate and prevent cross-account leakage.
- Display unavailable/superseded saved ring components, compatible alternatives and current price/availability; saving does not reserve inventory or lock prices.
- Custom-order proposal list links to Module 6 secure portal; no duplicate custom-order messaging or quotation logic.
- Reuse Module 10 order/tracking records and Module 5 diamond favourites where applicable.

## M11.03 — Lead capture and Zendesk integration
- Common Zendesk ticket adapter with mock implementation and future live adapter. Validate real API fields, permissions and limits during discovery.
- Contact form (Module 3), Ask about this ring (Module 2/4), and appointment request each create a Zendesk ticket.
- Map name, email, phone, inquiry topic, source, message and reference; attach saved ring configuration when applicable. Do not transfer private costs, CAD or unnecessary customer data.
- Preserve local submission identifier and returned external ticket reference/status for linkage and error handling.
- Validate input, consent and spam controls; durable retry and deduplication prevent duplicate tickets on repeated submissions or uncertain responses.
- If external delivery fails, retain request for authorized staff follow-up and show accurate submission status; do not claim external delivery without confirmation.
- Podium widget remains separate. Staff manually create a Zendesk ticket from a Podium text when follow-up is required. No automated transcript sync or replacement CRM assumed.
- Custom-order communications remain under their existing custom-order reference in Module 6; do not automatically duplicate these conversations into Zendesk.

## M11.04 — Assignment and staff follow-up
- Configure Zendesk routing rules by inquiry topic, e.g. engagement/bridal inquiries to bridal staff, repairs to service desk; manager assignment/reassignment.
- Staff reply from Zendesk; customer receives email via Zendesk in production.
- Follow-up date, open/pending customer/solved statuses, internal notes and responsible agent.
- Confirm how follow-up dates and reminders are represented with AJI's selected Zendesk plan (custom fields, views, triggers or other supported features).
- Internal notes never exposed to customer. Keep staff replies and ticket lifecycle in Zendesk rather than building a separate full CRM.
- Demo: lightweight mock inbox/ticket detail and status/assignment actions for the client walkthrough only, not a commitment to replicate Zendesk's full interface.

## M11.05 — Manager reporting and conversion
- Zendesk reports/views for open tickets by staff member, response times and overdue follow-ups.
- Demo mock reports with explicit definitions: open ticket count by current assignee; response time from creation to first public staff reply; overdue follow-up when configured date passes on an unresolved ticket. Confirm definitions/timezone and plan support before production.
- Store saved-ring reference in ticket fields; authorized staff retrieve exact saved ring in Medusa Admin by reference.
- Revalidate configuration, current price and availability; send secure payment link (Module 10) or book appointment. No bypass of fit, payment or inventory checks.
- Link conversion to reference/order where available; do not infer an agreed conversion analytics feature beyond the requested reports.
- Appointment booking provider/availability workflow to be confirmed; demo uses a mock appointment request.

## M11.06 — Optional social selling (separately quoted; not base demo)
- Meta (Instagram/Facebook) catalog: publish a product feed for Commerce Manager, refresh automatically, allow AJI product tagging/catalog ads, link customers to AJI website checkout.
- TikTok catalog: publish compatible product feed for product ads and website checkout links.
- If separately approved, map product/variant identifiers, title, description, image, URL, currency, price, availability and supported category fields; validate feed, handle rejected/discontinued products and schedule refresh. Verify platform-specific requirements and account approval.
- TikTok Shop native checkout/order and stock connection is a separate discovery/quotation, conditional on platform approval for fine jewelry and any required documentation/fees. Do not promise eligibility or approval.
- Existing social profile links and Instagram feed on storefront remain included in Module 2; do not count again.
- No social account connection, catalog publication, ads or native shop transactions in the base demo. Optional feed previews can be scoped separately.
- Commercial amounts supplied in the proposal are intentionally not published in this public repository; maintain optional pricing and subscription fees in the private quotation. Confirm actual plan, fees and policies before production.

## Shared architecture and data
Use Medusa customer/auth, order, address and commerce data; extend wishlist, saved-ring associations and recent-view records only where needed. Add lead submission/outbox, external ticket reference, source/reference mapping and delivery audit. Mock Zendesk stores synthetic tickets, agent assignment, public replies/internal notes, follow-up timestamps and status. Production Zendesk owns support ticket conversations and staff follow-up. Restrict PII and credentials; redact sensitive logs; server-side integration only. Reuse Modules 2, 3, 4, 5, 6, 10 and 13.

## Demo acceptance tests
- [ ] Register/sign in from header and checkout; account data is isolated between customers.
- [ ] Account shows order/tracking, addresses, wishlist, saved ring references, proposals and recent views.
- [ ] Wishlist and saved rings persist across devices; unavailable components flagged and no stock reserved.
- [ ] Contact, ring inquiry and appointment request create distinct mock tickets with required source and customer/reference fields.
- [ ] Saved ring inquiry carries exact configuration without private costs; staff can retrieve it by reference.
- [ ] Ticket creation is idempotent and failed delivery remains visible/retryable.
- [ ] Topic routing and manager assignment work; staff can reply, set follow-up date/status and add internal notes.
- [ ] Customer email preview includes public reply only; internal notes restricted.
- [ ] Manager report shows open tickets by assignee, first response time and overdue follow-ups.
- [ ] Staff conversion uses current ring validation and mock payment link or appointment flow.
- [ ] Podium conversations and custom-order threads remain separate; staff manual ticket path demonstrated if needed.
- [ ] Optional social catalog/native shop work is excluded from base demo; Module 2 profile links/feed remain included.
- [ ] No live Zendesk ticket, Podium message, email, social publication, ad, payment or customer-data exposure.

## Dependencies and estimate
AJI supplies Zendesk account/API access, agent roles, routing topics, fields, reporting and follow-up rules; confirms selected subscription capabilities, Podium widget configuration, appointment flow, customer account policies, consent and retention requirements. If optional social selling approved, obtain platform business/catalog access and verify jewelry eligibility and feed requirements. No actual implementation hours recorded. Estimate shared account, saved-ring, contact, custom-order, checkout and permission tasks only once. Social catalog integrations and TikTok Shop remain separately scoped.
