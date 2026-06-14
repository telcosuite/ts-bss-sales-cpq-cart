# Sales Opportunity Feature Specification

Reviewed: 2026-06-07

Suite: BSS Commercial

App: [Sales, CPQ, And Cart App](../README.md)

Source module detail: [Modules And Features](../modules-and-features.md)

Feature area slug: `sales-opportunity`

## Feature Intent

Track leads, opportunities, pipeline, activities, stages, forecast, channel, partner source, expected close date, and links to customers, quotes, agreements, and orders.

Sales Opportunity turns that intent into a controlled lead-to-order, assisted selling, partner/dealer selling, quote-to-cart, MACD, device financing, return, and commission handoff capability: the app owns the sales opportunity lifecycle state, validates customer/account authority, product offering eligibility, serviceability, stock, appointment availability, price and discount approval, credit/deposit decision, fraud/KYC hold, contract term, channel/dealer entitlement, and commission attribution, and leaves customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission consumers with auditable status rather than spreadsheet or direct-database workarounds.

## Personas Covered

- Sales representative: builds quotes and closes opportunities.
- Retail agent: checks eligibility, configures offers, and submits carts.
- Dealer/channel manager: monitors dealer attribution, channel performance, and commission triggers.
- Contact center agent: handles upgrades, moves, disconnects, and retention actions.
- Digital commerce user: self-serves browse, configure, checkout, and change journeys.
- Sales manager: reviews approvals, discounts, pipeline, and conversion.

## Persona-Specific Outcomes

| Persona | Decision rights and jobs-to-be-done | Feature outcome |
| --- | --- | --- |
| Sales representative | Initiates or approves sales opportunity decisions inside lead conversion, guided recommendation, qualification result, quote price/discount approval, cart checkout readiness, channel attribution, and proposal acceptance decisions with channel, account, and offer evidence. | Sales representative can complete, approve, monitor, or audit sales opportunity with opportunity/qualification/quote/cart/channel attribution context state, customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission handoff status, and immutable policy/evidence trail. |
| Retail agent | Initiates or approves sales opportunity decisions inside lead conversion, guided recommendation, qualification result, quote price/discount approval, cart checkout readiness, channel attribution, and proposal acceptance decisions with channel, account, and offer evidence. | Retail agent can complete, approve, monitor, or audit sales opportunity with opportunity/qualification/quote/cart/channel attribution context state, customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission handoff status, and immutable policy/evidence trail. |
| Dealer/channel manager | Initiates or approves sales opportunity decisions inside lead conversion, guided recommendation, qualification result, quote price/discount approval, cart checkout readiness, channel attribution, and proposal acceptance decisions with channel, account, and offer evidence. | Dealer/channel manager can complete, approve, monitor, or audit sales opportunity with opportunity/qualification/quote/cart/channel attribution context state, customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission handoff status, and immutable policy/evidence trail. |
| Contact center agent | Uses sales opportunity context to resolve customer care, complaint, billing, order, or assurance handoff without bypassing the owning app. | Contact center agent can complete, approve, monitor, or audit sales opportunity with opportunity/qualification/quote/cart/channel attribution context state, customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission handoff status, and immutable policy/evidence trail. |
| Digital commerce user | Acts on sales opportunity only within lead conversion, guided recommendation, qualification result, quote price/discount approval, cart checkout readiness, channel attribution, and proposal acceptance decisions and role-based evidence visibility. | Digital commerce user can complete, approve, monitor, or audit sales opportunity with opportunity/qualification/quote/cart/channel attribution context state, customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission handoff status, and immutable policy/evidence trail. |
| Sales manager | Initiates or approves sales opportunity decisions inside lead conversion, guided recommendation, qualification result, quote price/discount approval, cart checkout readiness, channel attribution, and proposal acceptance decisions with channel, account, and offer evidence. | Sales manager can complete, approve, monitor, or audit sales opportunity with opportunity/qualification/quote/cart/channel attribution context state, customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission handoff status, and immutable policy/evidence trail. |

## Core User Journeys Covered

| Step | User or system intent | Feature responsibility |
| ---: | --- | --- |
| 1 | Qualify products using customer, location, serviceability, capacity, catalog, campaign, and policy context. | Sales Opportunity captures the intake and source authority for lead-to-order commercial capture, order-to-activate pre-checks, partner-to-settle commission attribution, and govern-to-comply sales evidence; it records sales opportunity state, correlation ID, source channel, owner, policy decision, and customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission handoff evidence. |
| 2 | Recommend offers, upgrades, add-ons, retention treatments, or alternatives. | Sales Opportunity validates eligibility, policy, and dependency state for lead-to-order commercial capture, order-to-activate pre-checks, partner-to-settle commission attribution, and govern-to-comply sales evidence; it records sales opportunity state, correlation ID, source channel, owner, policy decision, and customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission handoff evidence. |
| 3 | Configure quote and cart items with prices, discounts, appointments, contracts, and dependencies. | Sales Opportunity orchestrates owned lifecycle updates and downstream handoffs for lead-to-order commercial capture, order-to-activate pre-checks, partner-to-settle commission attribution, and govern-to-comply sales evidence; it records sales opportunity state, correlation ID, source channel, owner, policy decision, and customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission handoff evidence. |
| 4 | Route exceptions and discounts for approval. | Sales Opportunity routes fallout, approval, retry, cancellation, or compensation work for lead-to-order commercial capture, order-to-activate pre-checks, partner-to-settle commission attribution, and govern-to-comply sales evidence; it records sales opportunity state, correlation ID, source channel, owner, policy decision, and customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission handoff evidence. |
| 5 | Capture channel, dealer, partner, campaign, and commission attribution. | Sales Opportunity publishes completion, reconciliation, and evidence events for lead-to-order commercial capture, order-to-activate pre-checks, partner-to-settle commission attribution, and govern-to-comply sales evidence; it records sales opportunity state, correlation ID, source channel, owner, policy decision, and customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission handoff evidence. |
| 6 | Convert accepted quote or cart into a product order. | Sales Opportunity keeps operational reporting current for the journey owner for lead-to-order commercial capture, order-to-activate pre-checks, partner-to-settle commission attribution, and govern-to-comply sales evidence; it records sales opportunity state, correlation ID, source channel, owner, policy decision, and customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission handoff evidence. |

## Missing Use Cases And Scenarios

| Scenario | Required behavior |
| --- | --- |
| Happy path | Sales Opportunity must support this path for sales opportunity: A sales representative qualifies the customer, configures a quote/cart from approved catalog data, captures discount and contract terms, and converts the accepted cart to a product order. |
| Assisted path | Sales Opportunity must support this path for sales opportunity: A care or retail agent resolves missing KYC, credit deposit, serviceability, stock, appointment, or discount approval before cart checkout. |
| Automated path | Sales Opportunity must support this path for sales opportunity: A digital or API channel requests product offering qualification, receives price/configuration decisions, and submits an idempotent cart-to-order conversion. |
| Dealer path | Sales Opportunity must support this path for sales opportunity: A dealer creates a qualified cart with partner entitlement, channel attribution, fraud controls, and commission trigger evidence. |
| Enterprise path | Sales Opportunity must support this path for sales opportunity: An account manager manages RFP, proposal, multi-site quote, delegated buyer authority, and e-signature evidence before order capture. |
| MACD and returns path | Sales Opportunity must support this path for sales opportunity: A sales/care user quotes add/change/move/disconnect, device financing, trade-in, return, or cooling-off action with billing and inventory impacts visible. |

## Core Workflow And Control Points

| Control point | Required behavior | Evidence captured |
| --- | --- | --- |
| Trigger | Start sales opportunity from a lead, RFP, customer inquiry, partner/dealer request, digital cart, MACD request, retention offer, device financing request, return request, or CPQ API call with source channel, actor, tenant, customer/account/product/order references where applicable, and idempotency key. | Intake timestamp, source, actor, correlation ID, initiating record, and submitted payload hash. |
| Validation | Validate customer/account authority, product offering eligibility, serviceability, stock, appointment availability, price and discount approval, credit/deposit decision, fraud/KYC hold, contract term, channel/dealer entitlement, and commission attribution before mutating opportunity/qualification/quote/cart/channel attribution context state or handing work to another app. | Validation result, policy decision, source authority, missing fields, and permitted next action. |
| Orchestration | Coordinate Customer And Party 360, Product And Offer Studio, Serviceability and resource reservation APIs, Credit/Fraud, Billing for deposits and payment terms, Order Management Hub, Inventory and Field Work for stock/appointment checks, partner platforms, e-signature, and commission/settlement feeds using APIs, events, workflow tasks, or governed projections while preserving app mastership: Sales, CPQ, And Cart owns sales opportunity, quote, cart, CPQ transaction snapshot, channel attribution, and commission trigger context while consuming customer, catalog, serviceability, credit, inventory, billing, and order masters. | Downstream owner, dependency state, request/response reference, retry counter, and event IDs. |
| Exception | Route sales opportunity fallout, policy failures, manual approvals, retries, rollback, compensation, and cancellation to accountable queues. | Queue owner, severity, due date, customer/revenue/compliance impact, reason code, comments, and evidence links. |
| Completion | Close sales opportunity only when owned lifecycle state, downstream handoffs, reconciliation, notifications, and reporting facts are complete or explicitly excepted. | Completion state, before/after values, reconciliation result, notification status, approver, and closure event. |
| Evidence | Preserve audit and regulatory evidence for offer disclosure, discount approval, KYC/eIDV, fair credit treatment, PCI avoidance for payment data, e-signature evidence, channel/dealer entitlement, privacy, accessibility, localization, tenant isolation, and data residency with role-aware masking and retention/legal-hold controls. | Audit log, policy version, document/evidence reference, retention class, legal hold flag, and export controls. |

## Detailed Feature Backlog

| Feature ID | Feature | Parent feature area | Priority guidance |
| --- | --- | --- | --- |
| F-sales-opportunity-01 | Opportunities | Sales Opportunity | P2: required when opportunities blocks lead-to-order, assisted selling, partner/dealer selling, quote-to-cart, MACD, device financing, return, and commission handoff; phase optimization after the app-owned lifecycle, handoff, and audit controls are stable. |
| F-sales-opportunity-02 | Partner source | Sales Opportunity | P2: required when partner source blocks lead-to-order, assisted selling, partner/dealer selling, quote-to-cart, MACD, device financing, return, and commission handoff; phase optimization after the app-owned lifecycle, handoff, and audit controls are stable. |
| F-sales-opportunity-03 | Expected close date | Sales Opportunity | P2: required when expected close date blocks lead-to-order, assisted selling, partner/dealer selling, quote-to-cart, MACD, device financing, return, and commission handoff; phase optimization after the app-owned lifecycle, handoff, and audit controls are stable. |
| F-sales-opportunity-04 | links to customers | Sales Opportunity | P2: required when links to customers blocks lead-to-order, assisted selling, partner/dealer selling, quote-to-cart, MACD, device financing, return, and commission handoff; phase optimization after the app-owned lifecycle, handoff, and audit controls are stable. |

## Acceptance Criteria

### Record and lifecycle management

Feature detail: Create, search, view, update, retire, reinstate, and track lifecycle state for sales opportunity records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. For sales opportunity, this controls opportunity/qualification/quote/cart/channel attribution context through lead-to-order, assisted selling, partner/dealer selling, quote-to-cart, MACD, device financing, return, and commission handoff while respecting that Sales, CPQ, And Cart owns sales opportunity, quote, cart, CPQ transaction snapshot, channel attribution, and commission trigger context while consuming customer, catalog, serviceability, credit, inventory, billing, and order masters.

Acceptance criteria:

1. **AC-sales-opportunity-01-01 Happy path:** Given a permitted Sales representative has valid opportunity/qualification/quote/cart/channel attribution context, when they complete record and lifecycle management for sales opportunity, then the app validates customer/account authority, product offering eligibility, serviceability, stock, appointment availability, price and discount approval, credit/deposit decision, fraud/KYC hold, contract term, channel/dealer entitlement, and commission attribution and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
2. **AC-sales-opportunity-01-02 Assisted path:** Given sales opportunity needs manual review, when a persona resolves missing data, approval, or policy conflict in record and lifecycle management, then the app shows the blocking customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
3. **AC-sales-opportunity-01-03 Automated path:** Given an API consumer or event submits sales opportunity data for record and lifecycle management, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
4. **AC-sales-opportunity-01-04 Exception path:** Given validation, downstream response, or compliance control fails during record and lifecycle management, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
5. **AC-sales-opportunity-01-05 Completion evidence:** Given record and lifecycle management is ready to close for sales opportunity, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.

### Validation, policy, and eligibility

Feature detail: Validate sales opportunity changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. For sales opportunity, this controls opportunity/qualification/quote/cart/channel attribution context through lead-to-order, assisted selling, partner/dealer selling, quote-to-cart, MACD, device financing, return, and commission handoff while respecting that Sales, CPQ, And Cart owns sales opportunity, quote, cart, CPQ transaction snapshot, channel attribution, and commission trigger context while consuming customer, catalog, serviceability, credit, inventory, billing, and order masters.

Acceptance criteria:

1. **AC-sales-opportunity-02-01 Happy path:** Given a permitted Sales representative has valid opportunity/qualification/quote/cart/channel attribution context, when they complete validation, policy, and eligibility for sales opportunity, then the app validates customer/account authority, product offering eligibility, serviceability, stock, appointment availability, price and discount approval, credit/deposit decision, fraud/KYC hold, contract term, channel/dealer entitlement, and commission attribution and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
2. **AC-sales-opportunity-02-02 Assisted path:** Given sales opportunity needs manual review, when a persona resolves missing data, approval, or policy conflict in validation, policy, and eligibility, then the app shows the blocking customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
3. **AC-sales-opportunity-02-03 Automated path:** Given an API consumer or event submits sales opportunity data for validation, policy, and eligibility, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
4. **AC-sales-opportunity-02-04 Exception path:** Given validation, downstream response, or compliance control fails during validation, policy, and eligibility, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
5. **AC-sales-opportunity-02-05 Completion evidence:** Given validation, policy, and eligibility is ready to close for sales opportunity, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.

### Work queues and approvals

Feature detail: Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. For sales opportunity, this controls opportunity/qualification/quote/cart/channel attribution context through lead-to-order, assisted selling, partner/dealer selling, quote-to-cart, MACD, device financing, return, and commission handoff while respecting that Sales, CPQ, And Cart owns sales opportunity, quote, cart, CPQ transaction snapshot, channel attribution, and commission trigger context while consuming customer, catalog, serviceability, credit, inventory, billing, and order masters.

Acceptance criteria:

1. **AC-sales-opportunity-03-01 Happy path:** Given a permitted Sales representative has valid opportunity/qualification/quote/cart/channel attribution context, when they complete work queues and approvals for sales opportunity, then the app validates customer/account authority, product offering eligibility, serviceability, stock, appointment availability, price and discount approval, credit/deposit decision, fraud/KYC hold, contract term, channel/dealer entitlement, and commission attribution and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
2. **AC-sales-opportunity-03-02 Assisted path:** Given sales opportunity needs manual review, when a persona resolves missing data, approval, or policy conflict in work queues and approvals, then the app shows the blocking customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
3. **AC-sales-opportunity-03-03 Automated path:** Given an API consumer or event submits sales opportunity data for work queues and approvals, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
4. **AC-sales-opportunity-03-04 Exception path:** Given validation, downstream response, or compliance control fails during work queues and approvals, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
5. **AC-sales-opportunity-03-05 Completion evidence:** Given work queues and approvals is ready to close for sales opportunity, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.

### Search, timeline, and operational views

Feature detail: Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for sales opportunity work. For sales opportunity, this controls opportunity/qualification/quote/cart/channel attribution context through lead-to-order, assisted selling, partner/dealer selling, quote-to-cart, MACD, device financing, return, and commission handoff while respecting that Sales, CPQ, And Cart owns sales opportunity, quote, cart, CPQ transaction snapshot, channel attribution, and commission trigger context while consuming customer, catalog, serviceability, credit, inventory, billing, and order masters.

Acceptance criteria:

1. **AC-sales-opportunity-04-01 Happy path:** Given a permitted Sales representative has valid opportunity/qualification/quote/cart/channel attribution context, when they complete search, timeline, and operational views for sales opportunity, then the app validates customer/account authority, product offering eligibility, serviceability, stock, appointment availability, price and discount approval, credit/deposit decision, fraud/KYC hold, contract term, channel/dealer entitlement, and commission attribution and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
2. **AC-sales-opportunity-04-02 Assisted path:** Given sales opportunity needs manual review, when a persona resolves missing data, approval, or policy conflict in search, timeline, and operational views, then the app shows the blocking customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
3. **AC-sales-opportunity-04-03 Automated path:** Given an API consumer or event submits sales opportunity data for search, timeline, and operational views, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
4. **AC-sales-opportunity-04-04 Exception path:** Given validation, downstream response, or compliance control fails during search, timeline, and operational views, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
5. **AC-sales-opportunity-04-05 Completion evidence:** Given search, timeline, and operational views is ready to close for sales opportunity, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.

### API and event behavior

Feature detail: Expose command, query, and event contracts for sales opportunity so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. For sales opportunity, this controls opportunity/qualification/quote/cart/channel attribution context through lead-to-order, assisted selling, partner/dealer selling, quote-to-cart, MACD, device financing, return, and commission handoff while respecting that Sales, CPQ, And Cart owns sales opportunity, quote, cart, CPQ transaction snapshot, channel attribution, and commission trigger context while consuming customer, catalog, serviceability, credit, inventory, billing, and order masters.

Acceptance criteria:

1. **AC-sales-opportunity-05-01 Happy path:** Given a permitted Sales representative has valid opportunity/qualification/quote/cart/channel attribution context, when they complete API and event behavior for sales opportunity, then the app validates customer/account authority, product offering eligibility, serviceability, stock, appointment availability, price and discount approval, credit/deposit decision, fraud/KYC hold, contract term, channel/dealer entitlement, and commission attribution and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
2. **AC-sales-opportunity-05-02 Assisted path:** Given sales opportunity needs manual review, when a persona resolves missing data, approval, or policy conflict in API and event behavior, then the app shows the blocking customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
3. **AC-sales-opportunity-05-03 Automated path:** Given an API consumer or event submits sales opportunity data for API and event behavior, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
4. **AC-sales-opportunity-05-04 Exception path:** Given validation, downstream response, or compliance control fails during API and event behavior, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
5. **AC-sales-opportunity-05-05 Completion evidence:** Given API and event behavior is ready to close for sales opportunity, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.

### Audit, evidence, and reporting

Feature detail: Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. For sales opportunity, this controls opportunity/qualification/quote/cart/channel attribution context through lead-to-order, assisted selling, partner/dealer selling, quote-to-cart, MACD, device financing, return, and commission handoff while respecting that Sales, CPQ, And Cart owns sales opportunity, quote, cart, CPQ transaction snapshot, channel attribution, and commission trigger context while consuming customer, catalog, serviceability, credit, inventory, billing, and order masters.

Acceptance criteria:

1. **AC-sales-opportunity-06-01 Happy path:** Given a permitted Sales representative has valid opportunity/qualification/quote/cart/channel attribution context, when they complete audit, evidence, and reporting for sales opportunity, then the app validates customer/account authority, product offering eligibility, serviceability, stock, appointment availability, price and discount approval, credit/deposit decision, fraud/KYC hold, contract term, channel/dealer entitlement, and commission attribution and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
2. **AC-sales-opportunity-06-02 Assisted path:** Given sales opportunity needs manual review, when a persona resolves missing data, approval, or policy conflict in audit, evidence, and reporting, then the app shows the blocking customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
3. **AC-sales-opportunity-06-03 Automated path:** Given an API consumer or event submits sales opportunity data for audit, evidence, and reporting, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
4. **AC-sales-opportunity-06-04 Exception path:** Given validation, downstream response, or compliance control fails during audit, evidence, and reporting, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
5. **AC-sales-opportunity-06-05 Completion evidence:** Given audit, evidence, and reporting is ready to close for sales opportunity, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.

## Negative Scenarios

| Scenario | Expected behavior |
| --- | --- |
| Unauthorized sales opportunity access or mutation | Reject the request, mask opportunity/qualification/quote/cart/channel attribution context data, and record actor, channel, tenant, policy decision, and correlation ID. |
| Missing mandatory sales opportunity context | Keep sales opportunity in draft, blocked, or rejected state with field-level errors for customer/account authority, product offering eligibility, serviceability, stock, appointment availability, price and discount approval, credit/deposit decision, fraud/KYC hold, contract term, channel/dealer entitlement, and commission attribution and do not publish downstream handoff events. |
| Invalid sales opportunity lifecycle transition | Block the transition, show allowed next states, preserve prior state/version, and require permitted role or automated policy to resubmit. |
| Conflicting master data for sales opportunity | Route correction to the owning app named by data mastery and prevent local shadow updates to customer, catalog, order, inventory, billing, usage, risk, or partner masters. |
| Downstream customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission dependency unavailable | Fail fast for synchronous decisions or queue controlled retry with owner, due date, backoff policy, and customer/revenue impact flag. |
| Duplicate, stale, or out-of-order sales opportunity request | Use optimistic locking, event version, source timestamp, and idempotency key so retries cannot duplicate work or corrupt current state. |
| Policy, consent, regulatory, or geography breach | Stop the transaction, preserve the policy decision, notify only permitted roles, and enforce offer disclosure, discount approval, KYC/eIDV, fair credit treatment, PCI avoidance for payment data, e-signature evidence, channel/dealer entitlement, privacy, accessibility, localization, tenant isolation, and data residency. |
| Manual override for sales opportunity | Require approval role, reason code, expiry, compensating action, post-action review, and searchable audit evidence. |
| Sensitive evidence requested for sales opportunity | Mask or deny restricted KYC, payment, fraud, complaint, usage, tax, or legal evidence while keeping operational task status visible. |
| Reconciliation mismatch after sales opportunity completion | Reopen or hold closure until customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission state agrees or an approved exception with finance/customer/compliance impact is recorded. |

## Edge Cases

| Edge case | Expected handling |
| --- | --- |
| Bulk or project-scale sales opportunity processing | Support validation preview, staged commit, partial failure report, throttling, replay, and rollback or repair plan before production release. |
| Long-running sales opportunity journey | Expose waiting, blocked, retrying, escalated, compensated, corrected, and completed states with timers, owners, and customer/revenue impact. |
| Historical sales opportunity correction | Allow effective-dated correction with reason, old/new values, approver, downstream recalculation trigger, and retention/legal-hold validation. |
| Multi-brand, multi-tenant, or data-residency boundary | Apply tenant, brand, market, geography, language, currency, and data-residency controls consistently in UI, API, event, and reporting paths. |
| High-volume operational period for sales opportunity | Protect critical flows with pagination, async export, queue back-pressure, circuit breakers, dashboard filters, and runbook-defined load-shedding. |
| Serviceability changes before checkout | Re-run qualification, preserve prior quote evidence, and require customer-visible confirmation of changed appointment, price, or eligibility. |
| Discount exceeds authority | Hold the quote/cart in approval state with pricing manager decision, expiry, and reason before order conversion. |
| Dealer submits duplicate order | Use idempotency, channel attribution, and fraud checks to prevent duplicate cart/order and commission leakage. |
| Device financing declined | Offer permitted alternatives, deposit rules, or manual credit review without exposing bureau data to unauthorized personas. |
| Cart contains incompatible MACD actions | Block checkout until product inventory, billing, and dependency conflicts are resolved or decomposed into separate orders. |

## API, Event, And Data Requirements

Related APIs and API areas: [TMF699](../../../../../references/tmforum-open-apis/openapi-specs/TMF699_Sales)

TMF API fit and extension notes:

- Use TMF699 for the TMF resource areas already identified in this feature specification; do not replace those resources with local-only contracts when the TMF API covers the lifecycle or query behavior.
- Extension APIs are allowed only for guided-selling decision capture, RFP/proposal workflow, e-signature orchestration, device-financing package, return/cooling-off workflow, dealer commission attribution, and pre-order operational readiness checks where no direct TMF resource exists; each extension must be explicitly labelled non-TMF, documented with OpenAPI, and aligned to TMF-style id, href, lifecycle state, relatedParty, relatedEntity, error, pagination, and event-envelope patterns where practical.
- Command APIs for sales opportunity must cover create/initiate, validate, update, approve/reject, hold/release, cancel, rollback or compensate where applicable, retry, correct, and close.
- Query APIs for sales opportunity must cover search, detail, timeline, related opportunity/qualification/quote/cart/channel attribution context references, dependency graph, work queue, metrics, and audit/evidence retrieval with role-aware masking.
- Domain events for sales opportunity must include created, validated, blocked, approved, rejected, updated, handoff requested, exception raised, exception resolved, cancelled, compensated, completed, corrected, and reconciliation failed where the lifecycle uses those states.

Data and ownership requirements:

- Sales, CPQ, And Cart owns sales opportunity, quote, cart, CPQ transaction snapshot, channel attribution, and commission trigger context while consuming customer, catalog, serviceability, credit, inventory, billing, and order masters; other apps consume sales opportunity state through APIs, events, governed projections, workflow tasks, or certified data products.
- Store source channel, actor, tenant/brand/market, external references, status reason, timestamps, policy decision, before/after values, related customer/account/product/order/bill/usage/ticket references where applicable, and evidence links.
- Keep read projections, analytics extracts, and DWH/lakehouse outputs separate from operational writes so Sales Opportunity does not create shadow mastership.
- Provide reconciliation outputs that prove customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission dependencies have completed, failed, or remain explicitly owned.

Integration and handoff requirements:

- Sales Opportunity must exchange sales opportunity state or evidence with Customer And Party 360 through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Sales Opportunity must exchange sales opportunity state or evidence with Product And Offer Studio through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Sales Opportunity must exchange sales opportunity state or evidence with Serviceability and resource reservation APIs through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Sales Opportunity must exchange sales opportunity state or evidence with Credit/Fraud through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Sales Opportunity must exchange sales opportunity state or evidence with Billing for deposits and payment terms through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Sales Opportunity must exchange sales opportunity state or evidence with Order Management Hub through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Sales Opportunity must exchange sales opportunity state or evidence with Inventory and Field Work for stock/appointment checks through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Sales Opportunity must exchange sales opportunity state or evidence with partner platforms through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Sales Opportunity must exchange sales opportunity state or evidence with e-signature through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Sales Opportunity must exchange sales opportunity state or evidence with commission/settlement feeds through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.

## Non-Functional Requirements

- Scale and latency: qualification and cart pricing P95 below 500 ms for digital/retail paths, quote search P95 below 2 seconds, 99.9% CPQ API availability during selling hours, resilient checkout-to-order conversion, and full audit for discounts and channel attribution.
- Availability and resilience: Sales Opportunity must support 99.9% or higher availability for interactive and API paths that gate lead-to-order commercial capture, order-to-activate pre-checks, partner-to-settle commission attribution, and govern-to-comply sales evidence, with queue back-pressure, retry, replay, and circuit-breaker controls for downstream integrations.
- Auditability and retention: sales opportunity history must preserve actor, channel, reason, old/new value, policy version, approval, event ID, external reference, and retention/legal-hold class for offer disclosure, discount approval, KYC/eIDV, fair credit treatment, PCI avoidance for payment data, e-signature evidence, channel/dealer entitlement, privacy, accessibility, localization, tenant isolation, and data residency.
- Localization and accessibility: Sales Opportunity user tasks, customer/partner communications, currency/date formats, invoice or offer disclosures where applicable, and error messages must support market localization, WCAG-aligned accessibility, and role-aware data masking.
- Data protection: API, event, export, and dashboard paths must enforce tenant isolation, data residency, purpose limitation, least privilege, field-level masking, and secure evidence storage for opportunity/qualification/quote/cart/channel attribution context.

## Compliance, Security, And Privacy

- Sales Opportunity must enforce offer disclosure for sales opportunity records, UI actions, API payloads, events, reports, and evidence exports.
- Sales Opportunity must enforce discount approval for sales opportunity records, UI actions, API payloads, events, reports, and evidence exports.
- Sales Opportunity must enforce KYC/eIDV for sales opportunity records, UI actions, API payloads, events, reports, and evidence exports.
- Sales Opportunity must enforce fair credit treatment for sales opportunity records, UI actions, API payloads, events, reports, and evidence exports.
- Sales Opportunity must enforce PCI avoidance for payment data for sales opportunity records, UI actions, API payloads, events, reports, and evidence exports.
- Sales Opportunity must enforce e-signature evidence for sales opportunity records, UI actions, API payloads, events, reports, and evidence exports.
- Sales Opportunity must enforce channel/dealer entitlement for sales opportunity records, UI actions, API payloads, events, reports, and evidence exports.
- Sales Opportunity must enforce privacy for sales opportunity records, UI actions, API payloads, events, reports, and evidence exports.
- Sales Opportunity must enforce accessibility for sales opportunity records, UI actions, API payloads, events, reports, and evidence exports.
- Sales Opportunity must enforce localization for sales opportunity records, UI actions, API payloads, events, reports, and evidence exports.
- Sales Opportunity must enforce tenant isolation for sales opportunity records, UI actions, API payloads, events, reports, and evidence exports.
- Sales Opportunity must enforce data residency for sales opportunity records, UI actions, API payloads, events, reports, and evidence exports.
- Privileged actions on sales opportunity require role-based approval, reason code, expiration where relevant, and post-action review by sales operations, CPQ operations, channel operations, dealer management, and commercial assurance.
- Sensitive opportunity/qualification/quote/cart/channel attribution context evidence must be masked in search, timelines, exports, analytics, partner views, and operational dashboards unless the persona has a permitted purpose.

## Observability And Operations

- Metrics: track sales opportunity intake volume, validation failure rate, policy rejection rate, automation rate, manual override rate, queue aging, retry count, cancellation/rollback/compensation count, reconciliation mismatch, and completion quality by tenant, market, channel, product, partner, and owning team.
- Queues: provide work queues for draft, pending validation, pending approval, blocked dependency, exception, retrying, customer-impacting, revenue-impacting, compliance-impacting, compensated, corrected, completed, and archived sales opportunity records.
- Alerts: alert sales operations, CPQ operations, channel operations, dealer management, and commercial assurance when sales opportunity queue aging, downstream failure, event publication failure, reconciliation mismatch, abnormal policy override, or SLA/OLA breach risk exceeds threshold.
- Runbooks: document triage, retry, replay, rollback, compensation, manual approval, customer/partner communication, evidence export, and reconciliation steps for Sales Opportunity.
- Replay and reconciliation: support idempotent replay for events, files, callbacks, and workflow tasks so Sales Opportunity can recover without duplicate opportunity/qualification/quote/cart/channel attribution context state or lost audit history.
- Ownership: sales operations, CPQ operations, channel operations, dealer management, and commercial assurance owns first-line operational health; architecture, data, security, and compliance teams own policy and conformance review for the sales opportunity lifecycle.

## Test Approach

| Test layer | Required coverage |
| --- | --- |
| Unit tests | Field rules, lifecycle transitions, policy decisions, duplicate detection, effective dating, masking, and opportunity/qualification/quote/cart/channel attribution context state calculations for sales opportunity. |
| API contract tests | Commands, queries, errors, idempotency, pagination, filtering, version compatibility, and TMF-aligned payloads for TMF699 plus documented extension APIs. |
| Event contract tests | sales opportunity event names, payload shape, changed fields, correlation ID, idempotency key, ordering metadata, replay behavior, and subscriber compatibility. |
| Workflow tests | Happy path, assisted path, automated path, partner/channel path, approval, exception, timeout, retry, cancellation, rollback, compensation, correction, and closure for lead-to-order, assisted selling, partner/dealer selling, quote-to-cart, MACD, device financing, return, and commission handoff. |
| Integration tests | Handoffs with customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission owners, external provider unavailability, eventual consistency, reconciliation, and no direct database access. |
| Security and privacy tests | Tenant isolation, role permissions, consent/purpose checks, sensitive-data masking, malicious payloads, audit logging, legal hold, retention, and export controls for offer disclosure, discount approval, KYC/eIDV, fair credit treatment, PCI avoidance for payment data, e-signature evidence, channel/dealer entitlement, privacy, accessibility, localization, tenant isolation, and data residency. |
| Data tests | Source authority, referential integrity, historical correction, projection refresh, DWH/lakehouse extract, reporting metrics, and data-quality stewardship for opportunity/qualification/quote/cart/channel attribution context. |
| Performance and resilience tests | Search, list, bulk import/export, queue throughput, API throughput, event replay, retry storm, downstream outage, and batch recovery under realistic telecom volumes. |
| Operational acceptance tests | Dashboards, alerts, runbooks, queue ownership, SLA/OLA reporting, reconciliation reports, and evidence export for sales operations, CPQ operations, channel operations, dealer management, and commercial assurance. |

## Out Of Scope And Dependencies

- Sales Opportunity does not master entities assigned to another app in the data mastery document; it stores only its app-owned sales opportunity state, transaction snapshots, references, projections, and evidence.
- Direct writes to another app database, reference database, external engine, payment gateway, tax engine, credit bureau, fraud provider, clearinghouse, ERP, network controller, or partner platform remain out of scope.
- Downstream execution by customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission owners remains with those apps; Sales Opportunity must track dependency state, retry status, and reconciliation evidence.
- Platform identity, authorization, policy, audit, notification, eventing, API gateway, workflow, reporting, data retention, and data residency capabilities must be available before production rollout.
- Any non-TMF extension API must be documented, reviewed by architecture, and tested alongside TMF Open API contracts before external exposure.

## Feature Detail Review Implementation Alignment (2026-06-14)

Source: [App Feature Detail Review Alignment](README.md#feature-detail-review-alignment-2026-06-14) and [Suite Feature Detail Review](../../feature-detail-review.md).

Apply this app review scope to this feature: qualification, serviceability and risk gating, guided selling, quote/cart snapshots, approval workflows, and channel or dealer attribution.

Implementation updates required for this feature:

- Re-check the core workflows and add or adjust happy paths, approval paths, exception queues, rollback or compensation behavior, and handoffs so the review scope is directly represented in build stories.
- Add or refine UI workbench expectations, including operator queues, evidence panels, policy decision traces, preview/simulation views, and status dashboards where this feature owns the behavior.
- Add or refine command APIs, query APIs, events, app-owned data fields, DDL gap notes, and integration handoffs needed to support the review scope without crossing app data ownership boundaries.
- Add acceptance criteria for source authority, tenant and residency controls, lifecycle state, approval evidence, idempotency, correlation IDs, SLA/OLA timers, and downstream acknowledgement where applicable.
- Add negative scenarios for stale data, duplicate events, policy denial, missing evidence, downstream outage, unauthorized access, bulk/replay risk, and manual override misuse.
- Extend tests to include happy path, negative path, edge case, API contract, event replay, data reconciliation, security, accessibility, observability, runbook, and release-gate evidence for the review scope.

## Build-Ready Refinement (2026-06-14)

This refinement converts the feature review material for Sales Opportunity into delivery slices that can become epics, stories, API contracts, migrations, and test cases. Treat Sales, CPQ, And Cart App as the owning application for this feature within Suite BSS Commercial and schema `sales_cpq_cart`.

| Workstream | Build-ready delivery guidance |
| --- | --- |
| UX and workflow | Build the Sales Opportunity workbench for Sales representative, Retail agent, Dealer/channel manager, Contact center agent, Digital commerce user, Sales manager. Include search or intake, guided validation, detail view, lifecycle timeline, decision panel, evidence drawer, exception queue, bulk or replay controls where relevant, saved filters, SLA/OLA aging, empty/error states, and role-aware masking. The UI must expose create, validate, approve, correct, close, and audit sales opportunity state and block closure when required evidence, approval, reconciliation, or downstream acknowledgement is missing. |
| API and events | Implement command and query APIs around sales-opportunity using TMF699. Command APIs for sales opportunity must cover create/initiate, validate, update, approve/reject, hold/release, cancel, rollback or compensate where applicable, retry, correct, and close. Query APIs for sales opportunity must cover search, detail, timeline, related opportunity/qualification/quote/cart/channel attribution context references, dependency graph, work queue, metrics, and audit/evidence... Domain events for sales opportunity must include created, validated, blocked, approved, rejected, updated, handoff requested, exception raised, exception resolved, cancelled, compensated, completed, corrected, and... Extension APIs are allowed only for guided-selling decision capture, RFP/proposal workflow, e-signature orchestration, device-financing package, return/cooling-off workflow, dealer commission attribution, and pre-order... Every command, query, and event must carry tenant/brand/market where applicable, actor, source channel, reason code, idempotency key, correlation ID, external reference, lifecycle state, and version metadata. |
| Data and controls | Persist sales opportunity record inside `sales_cpq_cart` with typed lifecycle, owner, status reason, timestamps, policy decision, source freshness, confidence, old/new value, evidence, and reconciliation fields. Sales, CPQ, And Cart owns sales opportunity, quote, cart, CPQ transaction snapshot, channel attribution, and commission trigger context while consuming customer, catalog, serviceability, credit, inventory, billing, and order masters; other... Keep TMF payloads, extension characteristics, imported evidence, and low-stability metadata in JSONB while promoting operationally searched lifecycle fields to typed columns. |
| Integration and handoff | Exchange not yet specified with the upstream and downstream owners named in the app README, modules-and-features, suite data model, TMF review, and DDL traceability files only through APIs, events, workflow tasks, governed projections, adapters, evidence packages, or certified data products. Show source owner, freshness, confidence, dependency state, retry status, blocked consumer, and completion evidence so the app does not create shadow mastership or direct cross-schema coupling. |
| Security, privacy, and compliance | Enforce RBAC/ABAC, tenant and residency boundaries, least privilege, separation of duties, masking, purpose limitation, retention, legal hold, export control, manual override expiry, immutable audit, and evidence chain of custody for Sales Opportunity. Sensitive customer, revenue, partner, security, network, credential, or regulatory evidence must be masked unless the persona has explicit operational purpose. |
| Tests and operations | Create unit, API contract, event replay/idempotency, workflow, integration, migration, data reconciliation, security/privacy, accessibility/localization, performance, dashboard, alert, and runbook tests for Sales Opportunity. Cover happy path, assisted path, automated path, exception path, bulk/project path, stale or duplicate input, downstream outage, policy denial, manual override, and reconciliation mismatch. Use the existing review scope - qualification, serviceability and risk gating, guided selling, quote/cart snapshots, approval workflows, and channel or dealer attribution. - as mandatory backlog and test evidence. |

Implementation notes:

- Treat Sales, CPQ, And Cart App as the lifecycle owner for sales opportunity record; referenced data such as not yet specified must remain references, snapshots, projections, evidence packages, or consumer acknowledgements unless the source file explicitly gives this app mastership.
- Make TMF alignment visible in every story: use named TMF resources where they fit, document non-TMF extension APIs with OpenAPI, and keep extension payloads compatible with TMF-style identifiers, lifecycle state, related entities, pagination, errors, and event envelopes.
- Build UI and API behavior around decision evidence, not only CRUD: surface the permitted next actions, policy decision, state reason, owner, SLA/OLA timer, blocked dependency, retry or compensation path, and closure proof.
- Add development tasks for route/page/component work, command/query handlers, DTO validation, entity/repository/migration changes, outbox/event contracts, projection refresh, privacy/security checks, and operational dashboards.
- Definition-of-done evidence must show downstream consumers can use published state through APIs, events, projections, workflow tasks, or certified data products without direct database reads or manual spreadsheet reconciliation.

## Definition Of Done

1. Product owner has approved Sales Opportunity scope for lead-to-order commercial capture, order-to-activate pre-checks, partner-to-settle commission attribution, and govern-to-comply sales evidence with personas, decision rights, happy path, assisted path, automated path, partner/channel path, and back-office path covered.
2. Architecture owner has approved ODA boundaries, TMF699 usage, extension API notes, event contracts, integration handoffs, and private app database assumptions for sales opportunity.
3. QA owner has automated or explicitly documented acceptance, negative, edge, API, event, workflow, integration, security, privacy, data, performance, resilience, and regression tests for sales opportunity.
4. Operations owner has dashboards, queues, alerts, runbooks, replay/reconciliation procedures, SLA/OLA measures, and ownership model ready for sales operations, CPQ operations, channel operations, dealer management, and commercial assurance.
5. Data owner has confirmed source authority, app-owned fields, related entity references, projection/data-product behavior, lineage, retention, legal hold, and reporting measures for opportunity/qualification/quote/cart/channel attribution context.
6. Compliance and security owners have approved offer disclosure, discount approval, KYC/eIDV, fair credit treatment, PCI avoidance for payment data, e-signature evidence, channel/dealer entitlement, privacy, accessibility, localization, tenant isolation, and data residency controls, evidence retention, masking, tenant/data-residency enforcement, and privileged-action review.
