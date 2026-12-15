# Module 6 — Custom-order workflow
Proposal Section 8 · BRD BR-06 · Client question 3

Status: requirements and implementation plan only. Complements the master README; no application implementation implied.

## Demonstration scenario: AJI-C-27-0001

All names, dates, files and transaction values in this scenario are synthetic demonstration data, not real customer records or commercial quotation rates. Relative days are illustrative, not delivery commitments.

| Day | Actor | Action | Result |
|---|---|---|---|
| 1 | Customer | Submit oval halo ring request, three inspiration photos, USD 6,000–8,000 budget, needed by 14 February | Unique reference, customer acknowledgement, staff email; New |
| 1 | Sales | Assign request to self, set follow-up date, review details | In review |
| 1 | Sales/customer | Ask for missing information; customer replies through secure email link | Awaiting customer information; timeline captures both messages |
| 2 | Sales | Prepare factory brief in private factory thread and attach photos | With factory |
| 6 | Sales | Upload CAD and renderings as Version 1; CAD internal, renderings visible | Design version saved |
| 6 | Manager | Enter cost lines, apply markup, round retail, set 50% deposit and 14-day quote expiry; send proposal | Proposal sent |
| 7 | Customer | Request thinner band | Revision requested; assigned staff notified |
| 9 | Sales/manager | Upload Version 2, revise price, send updated proposal | Proposal sent; prior versions retained |
| 10 | Customer | Approve Version 2; pay deposit in mock checkout | Immutable approval; Paid (deposit received); In production |
| Later | Sales/customer | Send balance payment link when ring is ready, collect balance, notify pickup or shipment, complete request | Ready for pickup or shipping; Completed |

### Synthetic pricing fixture
Manufacturing USD 1,900; centre stone USD 2,600; accents USD 350; finishing/shipping USD 150. Total cost USD 5,000. Manager-rounded retail USD 7,450; 50% deposit USD 3,725; remaining balance USD 3,725. Markup rule itself is not specified by the source; use a configurable demo rule and explicit override rather than asserting an AJI-approved percentage.

The example says Version 2 has an updated price but gives a USD 3,725 deposit. To preserve a consistent test fixture, assume Version 2 final retail is USD 7,450 (e.g. revised draft price rounded back to that value). If actual retail differs, recalculate deposit and balance from the approved Version 2 price. Never carry a stale deposit forward.

## Implementation tasks (Medusa + Next.js)

### M06.01 Customer request and communications
- Seed the example request via the actual public form, with three safe private sample attachments.
- Generate collision-safe unique reference; acknowledgement email preview and new-request staff notification.
- Support staff questions and customer responses via secure expiring link; record chronological public messages separately from factory notes.

### M06.02 Daily staff dashboard
- Assigned to me filter using authenticated staff identity.
- Follow-up due today filter based on configured business timezone; highlight overdue items separately.
- Highlight new/unread customer comments; show factory-waiting queue.
- Assign/reassign owner, set priority, follow-up date and tags; log changes.
- Staff takeover with full request history; no loss of messages or attachments.

### M06.03 Factory brief and design revisions
- Private factory thread, brief and attachments.
- Staff upload numbered immutable design versions with change notes.
- Per-file visibility, customer-rendering gallery, private CAD delivery for authorized staff only.
- Revision request and staff notification; next version and superseding proposal. Retain previous versions.

### M06.04 Manager costing and proposals
- Private cost lines, configurable markup, rounding and manager override; calculate in integer minor units.
- Proposal version linked to exact design version and price; renderings, specification, payment terms, delivery and expiry.
- 50% deposit fixture and 14-day expiry; secure proposal link, PDF and email preview.
- Keep all private costs and factory discussions out of customer APIs, PDFs and emails.

### M06.05 Approval and payment
- Immutable approval: name, timestamp, exact proposal/design version, currency and approved amount.
- Require current unexpired approved quote before creating checkout; superseded or expired proposals cannot pay.
- Use standard Medusa checkout with mock payment only; payment idempotency and reference linkage.
- Track deposit received vs fully settled separately, even if the workflow label is Paid after the deposit as in the example.
- Calculate outstanding balance from approved total minus successful linked payments. Issue mock balance link; prevent overpayment and duplicate capture.
- In production, ready for pickup/shipping, shipped/pickup notifications, Completed; preserve order and payment history. Exact release policy for unpaid balance to be confirmed with AJI.

### M06.06 Closure, audit and handover
- Closed (not proceeding) requires a reason; retain for reporting.
- Single append-only timeline: request, assignment, status, communications, files, design/quote versions, approval, payment and order events.
- Role-based permissions, short-lived private file URLs, audit staff reads and writes; no customer access to factory/CAD/cost data.
- Expired proposal refresh creates a new version; require new approval if price/design changes.

### M06.07 Weekly manager reporting
- Open requests grouped by status.
- Current proposals awaiting approval.
- Conversion rate and average time to proposal.
- Filter by date range; document metric definitions and avoid double-counting revisions. Proposed demo definitions (confirm with AJI): conversion = requests with a successful first payment / requests submitted in the selected cohort; time to proposal = first proposal sent timestamp minus request creation timestamp, for requests with a sent proposal. Use a consistent timezone and show denominator/sample count.

## Acceptance tests

- [ ] Submit scenario; unique reference, three private photos, two email previews, New state.
- [ ] Sales self-assigns, follows up, requests missing info; customer reply appears and is highlighted.
- [ ] Assigned-to-me and follow-up-due-today filters return correct requests; other staff can take over with history.
- [ ] Private factory brief and CAD cannot be read using customer link or guessed file ID.
- [ ] Version 1 renders only visible images; manager cost/markup and PDF secrecy verified.
- [ ] Proposal expiry and 50% deposit calculated from authoritative versioned price.
- [ ] Customer requests thinner band, staff notified, Version 2 and updated proposal retained alongside Version 1.
- [ ] Superseded and expired proposals rejected on server; no payment from old links.
- [ ] Version 2 approved, approval immutable, mock deposit USD 3,725 on USD 7,450 approved total.
- [ ] Balance USD 3,725, linked payment and production/ready/shipped or pickup notices; duplicate payment retries do not double charge.
- [ ] Close a separate request with reason; weekly status, waiting proposals, conversion and time-to-proposal reports reconcile against seeded records.
- [ ] All lifecycle events remain visible to authorized staff; no live payments, factory calls or real emails.

## Scope and estimation
This is an extension of the existing BR-06 backlog, not a separate duplicate module. Estimate incremental work only after consolidating the full custom-order scope; no actual development hours recorded. Optional factory portal, 3D viewer, SMS/Podium and formal e-signature remain excluded from base scope. AJI supplies real CAD/renderings and confirms pricing and reporting definitions before production.
