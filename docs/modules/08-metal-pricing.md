# Module 8 — Automatic metal-price feed and pricing
Proposal Section 6.1 · BRD BR-08 · Client question 6

Status: planned, not implemented. Automatic feed and manual fallback are included in the base scope. Demo uses synthetic rates and no paid API account. MetalpriceAPI is the proposed production provider; verify its contract, supported currencies/units, rate limits and subscription during discovery.

## M08.01 — Product pricing eligibility
- Apply metal-based pricing to AJI-owned designs and made-to-order pieces with a stored metal weight.
- Do not reprice Stuller or Overnight products using this formula: their supplier prices already reflect metal costs.
- Do not reprice diamonds using metal rates; retain supplier diamond pricing and applicable markup.
- Store explicit pricing source/type and validate eligibility before recalculation. Missing required inputs must be reported, not treated as zero.
- Reuse existing pricing services and product admin; do not duplicate Modules 4, 5, 7 or 9.

## M08.02 — Metal rate provider and scheduling
- Define a MetalRateProvider interface, mock implementation and future production adapter.
- Retrieve gold, platinum and silver rates; normalize to explicit currency and price per gram of pure metal.
- Store source, source timestamp, retrieval timestamp, original unit/currency and normalized rate; validate positive finite values and required fields.
- Configurable scheduler; default 6 AM Eastern (America/New_York, daylight-saving aware), with frequency up to hourly.
- Manual run for demonstration; protect against concurrent runs and duplicate processing of rate snapshots.
- Keep 30-day rate history visible in admin; retain audit records under the agreed retention policy.
- No live provider requests or credentials in demo mode.

## M08.03 — Rate validation and last-known-good fallback
- Configurable percentage movement limit relative to the last accepted rate.
- Reject failed, missing, malformed or abnormal feed results; retain last-known-good rates, retry with bounded backoff and send staff email preview/notification.
- Log rejected rates and reasons separately from accepted rates. Do not silently replace invalid rates with zero.
- Display rate age, source, mode and degraded/stale status; if no good rate exists, require valid manual initialization before recalculating.
- Proposed safety design: use a complete validated rate snapshot for a recalculation run; avoid mixing new and stale rates unintentionally. Confirm initial-rate and exceptional-movement handling with AJI.

## M08.04 — Manual rate entry and mode management
- Metal Prices admin screen displays current rates, source, time, 30-day history and status.
- Authorized staff can switch Automatic / Manual mode, enter validated rates (e.g. fixed weekly rate) and switch back.
- Manual rates use the same normalized units, audit and product-price approval workflow; record actor and reason.
- Automatic job cannot overwrite manual rates while manual mode is active. Switching back triggers validated retrieval/recalculation according to configured schedule.
- Show last successful sync, last attempt, next run, retries and errors.

## M08.05 — Product formula and pricing inputs
- Admin fields: metal type, weight in grams, purity, loss factor, labour, setting cost, stone cost, other approved costs, markup method/value and rounding increment.
- Support configured markup on total cost or by part, subject to discovery approval. Use shared decimal/money rules and store currency explicitly.
- Default demo formula: metal value = weight × purity × pure-metal rate per gram × loss factor; cost = metal value + labour + setting + stones; retail = cost × markup multiplier; apply configured rounding.
- Changing product inputs triggers immediate server-side recalculation/preview and the applicable price approval policy; preserve the current published price until approved where required.
- Keep a versioned snapshot of inputs, rate and pricing rule for each calculation. Do not expose internal costs or markup to customers.

### Worked example (synthetic data from the requirement)
14K white gold band: 4.2 g, purity 58.5%, loss factor 1.08, labour USD 180, setting/stones USD 0, multiplier 2.2, nearest USD 5.

| Calculation | Initial | Gold +3% |
|---|---:|---:|
| Pure gold USD/g | 85.00 | 87.55 |
| Metal value | 225.55 | 232.32 |
| Total cost | 405.55 | 412.32 |
| Retail before nearest-5 rounding | 892.21 | 907.10 |
| Published retail (if approved) | 890.00 | 905.00 |

For this fixture, round metal cost to cents before applying markup, matching the supplied example; confirm intermediate rounding policy with AJI. Unrounded arithmetic gives an initial retail of approximately 892.21572, so rounding only at the end can differ by one cent before nearest-5 rounding. The rounded retail increase is approximately 1.69%, below the illustrative 5% approval threshold. Labour, stones and markup remain unchanged. All rates and prices are demonstration values, not current market prices or approved client rules.

## M08.06 — Recalculation and approval workflow
- Process eligible products after an accepted rate snapshot, or after product pricing-input changes.
- Compare proposed rounded retail against current published retail. Configurable approval threshold (illustrative 5%); changes greater than threshold require approval. Confirm whether downward changes follow the same rule; demo uses absolute percentage movement.
- Publish changes within the threshold automatically; stage larger changes in a pending-price approval queue with old/new price, percent change, reason and formula inputs.
- Authorized approval/rejection, with actor and timestamp; rejected proposals leave current retail intact.
- Prevent stale approvals from overwriting newer inputs, rates or published prices; require recomputation/review when superseded.
- Handle zero/missing baseline, invalid product inputs and partial batch failures explicitly. Proposed demo behavior: route missing/zero baseline to review.
- Persist each product outcome; idempotent reruns and auditable batch summaries. Invalidate storefront price caches only after successful publication.

## M08.07 — Price reports, alerts and checkout
- Price-change report: product/SKU, old and new retail, percentage, rate snapshot, reason, status, date and approver if applicable.
- Rate history and price history, staff failure/abnormal movement emails and approval queue visibility.
- Staff-only reports; no internal cost exposure through storefront or customer notifications.
- Checkout rechecks currently published price before payment; no browsing/cart price lock. Show changes and obtain reconfirmation per shared checkout rules; retain immutable paid order price.
- Keep custom-order proposal expiry/approved-price behavior separate (Module 6); do not silently reprice approved custom quotes or paid orders.
- Reuse supplier pricing and payment workflows in Modules 9/10.

## Suggested data models
Metal rate snapshot, provider/schedule settings, manual rate entry, product pricing inputs/rule version, recalculation batch, product price proposal/approval, price history/audit. Link to Medusa product/variant and pricing records; avoid competing sources of published retail price.

## Demo acceptance tests
- [ ] Mock scheduled gold/platinum/silver fetch with source, timestamp, normalization and 30-day history; verify Eastern time scheduling.
- [ ] Reprice eligible AJI-owned/made-to-order designs only; supplier products and diamonds unchanged.
- [ ] Reproduce USD 890 initial and USD 905 after +3% gold fixture; unchanged labour/stone/markup.
- [ ] Invalid/missing/abnormal rates and simulated provider outage retain last good snapshot, retry and notify staff.
- [ ] Manual mode accepts validated input and is not overwritten by automatic jobs; switch back safely.
- [ ] Staff edit weight/labour/stones/markup; immediate recalculation uses the correct rule.
- [ ] Small changes publish; >5% illustrative threshold goes to approval; exact threshold behavior tested.
- [ ] Approval/rejection and superseded proposals preserve correct published price; unauthorized staff cannot approve.
- [ ] Repeat or concurrent jobs do not double apply changes; failed product rows are reported.
- [ ] Reports reconcile old/new prices and accepted/rejected rates with history and actor.
- [ ] Stale cart price is rechecked and reconfirmed before payment; paid orders and custom approved quotes unchanged.
- [ ] Demo produces no real provider requests, sends no real emails, and leaks no internal costs to customers.

## Dependencies, decisions and estimation
AJI confirms provider, currency, supported metals, purity mapping, weights, loss factor, markup method, rounding and rate/price approval thresholds, scheduling, permissions and alerts during discovery. Provider fees are not included here; verify current pricing before production. No actual hours recorded. Estimate this module once alongside shared pricing, supplier sync, checkout and admin/report functionality. No application code implemented.
