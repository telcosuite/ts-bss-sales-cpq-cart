| Field | Value |
| --- | --- |
| Feature ID | F-sales-cpq-cart-001 |
| App | Sales Cpq Cart |
| App slug | `sales-cpq-cart` |
| Module | Sales, CPQ, And Cart |
| Source slice | [modules-and-features.md](../modules-and-features.md) |
| Last refined | 2026-06-15 |
| Refiner verdict | Build-ready |

# Product Offering Qualification Feature Specification


Reviewed: 2026-06-07

Suite: BSS Commercial

App: [Sales, CPQ, And Cart App](../README.md)

Source module detail: [Modules And Features](../modules-and-features.md)

Feature area slug: `product-offering-qualification`

## Feature Intent

Check sellability by customer, address, site, channel, date, serviceability, capacity, risk, product state, campaign, and regulation. Return qualified products, alternatives, and disqualification reasons.

Product Offering Qualification turns that intent into a controlled lead-to-order, assisted selling, partner/dealer selling, quote-to-cart, MACD, device financing, return, and commission handoff capability: the app owns the product offering qualification lifecycle state, validates customer/account authority, product offering eligibility, serviceability, stock, appointment availability, price and discount approval, credit/deposit decision, fraud/KYC hold, contract term, channel/dealer entitlement, and commission attribution, and leaves customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission consumers with auditable status rather than spreadsheet or direct-database workarounds.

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
| Sales representative | Initiates or approves product offering qualification decisions inside lead conversion, guided recommendation, qualification result, quote price/discount approval, cart checkout readiness, channel attribution, and proposal acceptance decisions with channel, account, and offer evidence. | Sales representative can complete, approve, monitor, or audit product offering qualification with opportunity/qualification/quote/cart/channel attribution context state, customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission handoff status, and immutable policy/evidence trail. |
| Retail agent | Initiates or approves product offering qualification decisions inside lead conversion, guided recommendation, qualification result, quote price/discount approval, cart checkout readiness, channel attribution, and proposal acceptance decisions with channel, account, and offer evidence. | Retail agent can complete, approve, monitor, or audit product offering qualification with opportunity/qualification/quote/cart/channel attribution context state, customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission handoff status, and immutable policy/evidence trail. |
| Dealer/channel manager | Initiates or approves product offering qualification decisions inside lead conversion, guided recommendation, qualification result, quote price/discount approval, cart checkout readiness, channel attribution, and proposal acceptance decisions with channel, account, and offer evidence. | Dealer/channel manager can complete, approve, monitor, or audit product offering qualification with opportunity/qualification/quote/cart/channel attribution context state, customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission handoff status, and immutable policy/evidence trail. |
| Contact center agent | Uses product offering qualification context to resolve customer care, complaint, billing, order, or assurance handoff without bypassing the owning app. | Contact center agent can complete, approve, monitor, or audit product offering qualification with opportunity/qualification/quote/cart/channel attribution context state, customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission handoff status, and immutable policy/evidence trail. |
| Digital commerce user | Acts on product offering qualification only within lead conversion, guided recommendation, qualification result, quote price/discount approval, cart checkout readiness, channel attribution, and proposal acceptance decisions and role-based evidence visibility. | Digital commerce user can complete, approve, monitor, or audit product offering qualification with opportunity/qualification/quote/cart/channel attribution context state, customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission handoff status, and immutable policy/evidence trail. |
| Sales manager | Initiates or approves product offering qualification decisions inside lead conversion, guided recommendation, qualification result, quote price/discount approval, cart checkout readiness, channel attribution, and proposal acceptance decisions with channel, account, and offer evidence. | Sales manager can complete, approve, monitor, or audit product offering qualification with opportunity/qualification/quote/cart/channel attribution context state, customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission handoff status, and immutable policy/evidence trail. |

## Core User Journeys Covered

| Step | User or system intent | Feature responsibility |
| ---: | --- | --- |
| 1 | Qualify products using customer, location, serviceability, capacity, catalog, campaign, and policy context. | Product Offering Qualification captures the intake and source authority for lead-to-order commercial capture, order-to-activate pre-checks, partner-to-settle commission attribution, and govern-to-comply sales evidence; it records product offering qualification state, correlation ID, source channel, owner, policy decision, and customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission handoff evidence. |
| 2 | Recommend offers, upgrades, add-ons, retention treatments, or alternatives. | Product Offering Qualification validates eligibility, policy, and dependency state for lead-to-order commercial capture, order-to-activate pre-checks, partner-to-settle commission attribution, and govern-to-comply sales evidence; it records product offering qualification state, correlation ID, source channel, owner, policy decision, and customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission handoff evidence. |
| 3 | Configure quote and cart items with prices, discounts, appointments, contracts, and dependencies. | Product Offering Qualification orchestrates owned lifecycle updates and downstream handoffs for lead-to-order commercial capture, order-to-activate pre-checks, partner-to-settle commission attribution, and govern-to-comply sales evidence; it records product offering qualification state, correlation ID, source channel, owner, policy decision, and customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission handoff evidence. |
| 4 | Route exceptions and discounts for approval. | Product Offering Qualification routes fallout, approval, retry, cancellation, or compensation work for lead-to-order commercial capture, order-to-activate pre-checks, partner-to-settle commission attribution, and govern-to-comply sales evidence; it records product offering qualification state, correlation ID, source channel, owner, policy decision, and customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission handoff evidence. |
| 5 | Capture channel, dealer, partner, campaign, and commission attribution. | Product Offering Qualification publishes completion, reconciliation, and evidence events for lead-to-order commercial capture, order-to-activate pre-checks, partner-to-settle commission attribution, and govern-to-comply sales evidence; it records product offering qualification state, correlation ID, source channel, owner, policy decision, and customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission handoff evidence. |
| 6 | Convert accepted quote or cart into a product order. | Product Offering Qualification keeps operational reporting current for the journey owner for lead-to-order commercial capture, order-to-activate pre-checks, partner-to-settle commission attribution, and govern-to-comply sales evidence; it records product offering qualification state, correlation ID, source channel, owner, policy decision, and customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission handoff evidence. |

## Missing Use Cases And Scenarios

| Scenario | Required behavior |
| --- | --- |
| Happy path | Product Offering Qualification must support this path for product offering qualification: A sales representative qualifies the customer, configures a quote/cart from approved catalog data, captures discount and contract terms, and converts the accepted cart to a product order. |
| Assisted path | Product Offering Qualification must support this path for product offering qualification: A care or retail agent resolves missing KYC, credit deposit, serviceability, stock, appointment, or discount approval before cart checkout. |
| Automated path | Product Offering Qualification must support this path for product offering qualification: A digital or API channel requests product offering qualification, receives price/configuration decisions, and submits an idempotent cart-to-order conversion. |
| Dealer path | Product Offering Qualification must support this path for product offering qualification: A dealer creates a qualified cart with partner entitlement, channel attribution, fraud controls, and commission trigger evidence. |
| Enterprise path | Product Offering Qualification must support this path for product offering qualification: An account manager manages RFP, proposal, multi-site quote, delegated buyer authority, and e-signature evidence before order capture. |
| MACD and returns path | Product Offering Qualification must support this path for product offering qualification: A sales/care user quotes add/change/move/disconnect, device financing, trade-in, return, or cooling-off action with billing and inventory impacts visible. |

## Core Workflow And Control Points

| Control point | Required behavior | Evidence captured |
| --- | --- | --- |
| Trigger | Start product offering qualification from a lead, RFP, customer inquiry, partner/dealer request, digital cart, MACD request, retention offer, device financing request, return request, or CPQ API call with source channel, actor, tenant, customer/account/product/order references where applicable, and idempotency key. | Intake timestamp, source, actor, correlation ID, initiating record, and submitted payload hash. |
| Validation | Validate customer/account authority, product offering eligibility, serviceability, stock, appointment availability, price and discount approval, credit/deposit decision, fraud/KYC hold, contract term, channel/dealer entitlement, and commission attribution before mutating opportunity/qualification/quote/cart/channel attribution context state or handing work to another app. | Validation result, policy decision, source authority, missing fields, and permitted next action. |
| Orchestration | Coordinate Customer And Party 360, Product And Offer Studio, Serviceability and resource reservation APIs, Credit/Fraud, Billing for deposits and payment terms, Order Management Hub, Inventory and Field Work for stock/appointment checks, partner platforms, e-signature, and commission/settlement feeds using APIs, events, workflow tasks, or governed projections while preserving app mastership: Sales, CPQ, And Cart owns sales opportunity, quote, cart, CPQ transaction snapshot, channel attribution, and commission trigger context while consuming customer, catalog, serviceability, credit, inventory, billing, and order masters. | Downstream owner, dependency state, request/response reference, retry counter, and event IDs. |
| Exception | Route product offering qualification fallout, policy failures, manual approvals, retries, rollback, compensation, and cancellation to accountable queues. | Queue owner, severity, due date, customer/revenue/compliance impact, reason code, comments, and evidence links. |
| Completion | Close product offering qualification only when owned lifecycle state, downstream handoffs, reconciliation, notifications, and reporting facts are complete or explicitly excepted. | Completion state, before/after values, reconciliation result, notification status, approver, and closure event. |
| Evidence | Preserve audit and regulatory evidence for offer disclosure, discount approval, KYC/eIDV, fair credit treatment, PCI avoidance for payment data, e-signature evidence, channel/dealer entitlement, privacy, accessibility, localization, tenant isolation, and data residency with role-aware masking and retention/legal-hold controls. | Audit log, policy version, document/evidence reference, retention class, legal hold flag, and export controls. |

## Detailed Feature Backlog

| Feature ID | Feature | Parent feature area | Priority guidance |
| --- | --- | --- | --- |
| F-product-offering-qualification-01 | Check sellability by customer | Product Offering Qualification | P2: required when check sellability by customer blocks lead-to-order, assisted selling, partner/dealer selling, quote-to-cart, MACD, device financing, return, and commission handoff; phase optimization after the app-owned lifecycle, handoff, and audit controls are stable. |
| F-product-offering-qualification-02 | Serviceability | Product Offering Qualification | P2: required when serviceability blocks lead-to-order, assisted selling, partner/dealer selling, quote-to-cart, MACD, device financing, return, and commission handoff; phase optimization after the app-owned lifecycle, handoff, and audit controls are stable. |
| F-product-offering-qualification-03 | Product state | Product Offering Qualification | P1: required when product state blocks lead-to-order, assisted selling, partner/dealer selling, quote-to-cart, MACD, device financing, return, and commission handoff; phase optimization after the app-owned lifecycle, handoff, and audit controls are stable. |
| F-product-offering-qualification-04 | regulation | Product Offering Qualification | P2: required when regulation blocks lead-to-order, assisted selling, partner/dealer selling, quote-to-cart, MACD, device financing, return, and commission handoff; phase optimization after the app-owned lifecycle, handoff, and audit controls are stable. |
| F-product-offering-qualification-05 | Return qualified products | Product Offering Qualification | P1: required when return qualified products blocks lead-to-order, assisted selling, partner/dealer selling, quote-to-cart, MACD, device financing, return, and commission handoff; phase optimization after the app-owned lifecycle, handoff, and audit controls are stable. |
| F-product-offering-qualification-06 | Alternatives | Product Offering Qualification | P2: required when alternatives blocks lead-to-order, assisted selling, partner/dealer selling, quote-to-cart, MACD, device financing, return, and commission handoff; phase optimization after the app-owned lifecycle, handoff, and audit controls are stable. |
| F-product-offering-qualification-07 | disqualification reasons | Product Offering Qualification | P2: required when disqualification reasons blocks lead-to-order, assisted selling, partner/dealer selling, quote-to-cart, MACD, device financing, return, and commission handoff; phase optimization after the app-owned lifecycle, handoff, and audit controls are stable. |

## Acceptance Criteria

### Record and lifecycle management

Feature detail: Create, search, view, update, retire, reinstate, and track lifecycle state for product offering qualification records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. For product offering qualification, this controls opportunity/qualification/quote/cart/channel attribution context through lead-to-order, assisted selling, partner/dealer selling, quote-to-cart, MACD, device financing, return, and commission handoff while respecting that Sales, CPQ, And Cart owns sales opportunity, quote, cart, CPQ transaction snapshot, channel attribution, and commission trigger context while consuming customer, catalog, serviceability, credit, inventory, billing, and order masters.

Acceptance criteria:

1. **AC-product-offering-qualification-01-01 Happy path:** Given a permitted Sales representative has valid opportunity/qualification/quote/cart/channel attribution context, when they complete record and lifecycle management for product offering qualification, then the app validates customer/account authority, product offering eligibility, serviceability, stock, appointment availability, price and discount approval, credit/deposit decision, fraud/KYC hold, contract term, channel/dealer entitlement, and commission attribution and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
2. **AC-product-offering-qualification-01-02 Assisted path:** Given product offering qualification needs manual review, when a persona resolves missing data, approval, or policy conflict in record and lifecycle management, then the app shows the blocking customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
3. **AC-product-offering-qualification-01-03 Automated path:** Given an API consumer or event submits product offering qualification data for record and lifecycle management, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
4. **AC-product-offering-qualification-01-04 Exception path:** Given validation, downstream response, or compliance control fails during record and lifecycle management, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
5. **AC-product-offering-qualification-01-05 Completion evidence:** Given record and lifecycle management is ready to close for product offering qualification, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.

### Validation, policy, and eligibility

Feature detail: Validate product offering qualification changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. For product offering qualification, this controls opportunity/qualification/quote/cart/channel attribution context through lead-to-order, assisted selling, partner/dealer selling, quote-to-cart, MACD, device financing, return, and commission handoff while respecting that Sales, CPQ, And Cart owns sales opportunity, quote, cart, CPQ transaction snapshot, channel attribution, and commission trigger context while consuming customer, catalog, serviceability, credit, inventory, billing, and order masters.

Acceptance criteria:

1. **AC-product-offering-qualification-02-01 Happy path:** Given a permitted Sales representative has valid opportunity/qualification/quote/cart/channel attribution context, when they complete validation, policy, and eligibility for product offering qualification, then the app validates customer/account authority, product offering eligibility, serviceability, stock, appointment availability, price and discount approval, credit/deposit decision, fraud/KYC hold, contract term, channel/dealer entitlement, and commission attribution and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
2. **AC-product-offering-qualification-02-02 Assisted path:** Given product offering qualification needs manual review, when a persona resolves missing data, approval, or policy conflict in validation, policy, and eligibility, then the app shows the blocking customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
3. **AC-product-offering-qualification-02-03 Automated path:** Given an API consumer or event submits product offering qualification data for validation, policy, and eligibility, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
4. **AC-product-offering-qualification-02-04 Exception path:** Given validation, downstream response, or compliance control fails during validation, policy, and eligibility, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
5. **AC-product-offering-qualification-02-05 Completion evidence:** Given validation, policy, and eligibility is ready to close for product offering qualification, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.

### Work queues and approvals

Feature detail: Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. For product offering qualification, this controls opportunity/qualification/quote/cart/channel attribution context through lead-to-order, assisted selling, partner/dealer selling, quote-to-cart, MACD, device financing, return, and commission handoff while respecting that Sales, CPQ, And Cart owns sales opportunity, quote, cart, CPQ transaction snapshot, channel attribution, and commission trigger context while consuming customer, catalog, serviceability, credit, inventory, billing, and order masters.

Acceptance criteria:

1. **AC-product-offering-qualification-03-01 Happy path:** Given a permitted Sales representative has valid opportunity/qualification/quote/cart/channel attribution context, when they complete work queues and approvals for product offering qualification, then the app validates customer/account authority, product offering eligibility, serviceability, stock, appointment availability, price and discount approval, credit/deposit decision, fraud/KYC hold, contract term, channel/dealer entitlement, and commission attribution and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
2. **AC-product-offering-qualification-03-02 Assisted path:** Given product offering qualification needs manual review, when a persona resolves missing data, approval, or policy conflict in work queues and approvals, then the app shows the blocking customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
3. **AC-product-offering-qualification-03-03 Automated path:** Given an API consumer or event submits product offering qualification data for work queues and approvals, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
4. **AC-product-offering-qualification-03-04 Exception path:** Given validation, downstream response, or compliance control fails during work queues and approvals, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
5. **AC-product-offering-qualification-03-05 Completion evidence:** Given work queues and approvals is ready to close for product offering qualification, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.

### Search, timeline, and operational views

Feature detail: Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for product offering qualification work. For product offering qualification, this controls opportunity/qualification/quote/cart/channel attribution context through lead-to-order, assisted selling, partner/dealer selling, quote-to-cart, MACD, device financing, return, and commission handoff while respecting that Sales, CPQ, And Cart owns sales opportunity, quote, cart, CPQ transaction snapshot, channel attribution, and commission trigger context while consuming customer, catalog, serviceability, credit, inventory, billing, and order masters.

Acceptance criteria:

1. **AC-product-offering-qualification-04-01 Happy path:** Given a permitted Sales representative has valid opportunity/qualification/quote/cart/channel attribution context, when they complete search, timeline, and operational views for product offering qualification, then the app validates customer/account authority, product offering eligibility, serviceability, stock, appointment availability, price and discount approval, credit/deposit decision, fraud/KYC hold, contract term, channel/dealer entitlement, and commission attribution and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
2. **AC-product-offering-qualification-04-02 Assisted path:** Given product offering qualification needs manual review, when a persona resolves missing data, approval, or policy conflict in search, timeline, and operational views, then the app shows the blocking customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
3. **AC-product-offering-qualification-04-03 Automated path:** Given an API consumer or event submits product offering qualification data for search, timeline, and operational views, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
4. **AC-product-offering-qualification-04-04 Exception path:** Given validation, downstream response, or compliance control fails during search, timeline, and operational views, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
5. **AC-product-offering-qualification-04-05 Completion evidence:** Given search, timeline, and operational views is ready to close for product offering qualification, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.

### API and event behavior

Feature detail: Expose command, query, and event contracts for product offering qualification so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. For product offering qualification, this controls opportunity/qualification/quote/cart/channel attribution context through lead-to-order, assisted selling, partner/dealer selling, quote-to-cart, MACD, device financing, return, and commission handoff while respecting that Sales, CPQ, And Cart owns sales opportunity, quote, cart, CPQ transaction snapshot, channel attribution, and commission trigger context while consuming customer, catalog, serviceability, credit, inventory, billing, and order masters.

Acceptance criteria:

1. **AC-product-offering-qualification-05-01 Happy path:** Given a permitted Sales representative has valid opportunity/qualification/quote/cart/channel attribution context, when they complete API and event behavior for product offering qualification, then the app validates customer/account authority, product offering eligibility, serviceability, stock, appointment availability, price and discount approval, credit/deposit decision, fraud/KYC hold, contract term, channel/dealer entitlement, and commission attribution and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
2. **AC-product-offering-qualification-05-02 Assisted path:** Given product offering qualification needs manual review, when a persona resolves missing data, approval, or policy conflict in API and event behavior, then the app shows the blocking customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
3. **AC-product-offering-qualification-05-03 Automated path:** Given an API consumer or event submits product offering qualification data for API and event behavior, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
4. **AC-product-offering-qualification-05-04 Exception path:** Given validation, downstream response, or compliance control fails during API and event behavior, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
5. **AC-product-offering-qualification-05-05 Completion evidence:** Given API and event behavior is ready to close for product offering qualification, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.

### Audit, evidence, and reporting

Feature detail: Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. For product offering qualification, this controls opportunity/qualification/quote/cart/channel attribution context through lead-to-order, assisted selling, partner/dealer selling, quote-to-cart, MACD, device financing, return, and commission handoff while respecting that Sales, CPQ, And Cart owns sales opportunity, quote, cart, CPQ transaction snapshot, channel attribution, and commission trigger context while consuming customer, catalog, serviceability, credit, inventory, billing, and order masters.

Acceptance criteria:

1. **AC-product-offering-qualification-06-01 Happy path:** Given a permitted Sales representative has valid opportunity/qualification/quote/cart/channel attribution context, when they complete audit, evidence, and reporting for product offering qualification, then the app validates customer/account authority, product offering eligibility, serviceability, stock, appointment availability, price and discount approval, credit/deposit decision, fraud/KYC hold, contract term, channel/dealer entitlement, and commission attribution and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
2. **AC-product-offering-qualification-06-02 Assisted path:** Given product offering qualification needs manual review, when a persona resolves missing data, approval, or policy conflict in audit, evidence, and reporting, then the app shows the blocking customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
3. **AC-product-offering-qualification-06-03 Automated path:** Given an API consumer or event submits product offering qualification data for audit, evidence, and reporting, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
4. **AC-product-offering-qualification-06-04 Exception path:** Given validation, downstream response, or compliance control fails during audit, evidence, and reporting, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
5. **AC-product-offering-qualification-06-05 Completion evidence:** Given audit, evidence, and reporting is ready to close for product offering qualification, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.

## Negative Scenarios

| Scenario | Expected behavior |
| --- | --- |
| Unauthorized product offering qualification access or mutation | Reject the request, mask opportunity/qualification/quote/cart/channel attribution context data, and record actor, channel, tenant, policy decision, and correlation ID. |
| Missing mandatory product offering qualification context | Keep product offering qualification in draft, blocked, or rejected state with field-level errors for customer/account authority, product offering eligibility, serviceability, stock, appointment availability, price and discount approval, credit/deposit decision, fraud/KYC hold, contract term, channel/dealer entitlement, and commission attribution and do not publish downstream handoff events. |
| Invalid product offering qualification lifecycle transition | Block the transition, show allowed next states, preserve prior state/version, and require permitted role or automated policy to resubmit. |
| Conflicting master data for product offering qualification | Route correction to the owning app named by data mastery and prevent local shadow updates to customer, catalog, order, inventory, billing, usage, risk, or partner masters. |
| Downstream customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission dependency unavailable | Fail fast for synchronous decisions or queue controlled retry with owner, due date, backoff policy, and customer/revenue impact flag. |
| Duplicate, stale, or out-of-order product offering qualification request | Use optimistic locking, event version, source timestamp, and idempotency key so retries cannot duplicate work or corrupt current state. |
| Policy, consent, regulatory, or geography breach | Stop the transaction, preserve the policy decision, notify only permitted roles, and enforce offer disclosure, discount approval, KYC/eIDV, fair credit treatment, PCI avoidance for payment data, e-signature evidence, channel/dealer entitlement, privacy, accessibility, localization, tenant isolation, and data residency. |
| Manual override for product offering qualification | Require approval role, reason code, expiry, compensating action, post-action review, and searchable audit evidence. |
| Sensitive evidence requested for product offering qualification | Mask or deny restricted KYC, payment, fraud, complaint, usage, tax, or legal evidence while keeping operational task status visible. |
| Reconciliation mismatch after product offering qualification completion | Reopen or hold closure until customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission state agrees or an approved exception with finance/customer/compliance impact is recorded. |

## Edge Cases

| Edge case | Expected handling |
| --- | --- |
| Bulk or project-scale product offering qualification processing | Support validation preview, staged commit, partial failure report, throttling, replay, and rollback or repair plan before production release. |
| Long-running product offering qualification journey | Expose waiting, blocked, retrying, escalated, compensated, corrected, and completed states with timers, owners, and customer/revenue impact. |
| Historical product offering qualification correction | Allow effective-dated correction with reason, old/new values, approver, downstream recalculation trigger, and retention/legal-hold validation. |
| Multi-brand, multi-tenant, or data-residency boundary | Apply tenant, brand, market, geography, language, currency, and data-residency controls consistently in UI, API, event, and reporting paths. |
| High-volume operational period for product offering qualification | Protect critical flows with pagination, async export, queue back-pressure, circuit breakers, dashboard filters, and runbook-defined load-shedding. |
| Serviceability changes before checkout | Re-run qualification, preserve prior quote evidence, and require customer-visible confirmation of changed appointment, price, or eligibility. |
| Discount exceeds authority | Hold the quote/cart in approval state with pricing manager decision, expiry, and reason before order conversion. |
| Dealer submits duplicate order | Use idempotency, channel attribution, and fraud checks to prevent duplicate cart/order and commission leakage. |
| Device financing declined | Offer permitted alternatives, deposit rules, or manual credit review without exposing bureau data to unauthorized personas. |
| Cart contains incompatible MACD actions | Block checkout until product inventory, billing, and dependency conflicts are resolved or decomposed into separate orders. |

## Suite Gap Review Closure Addendum

Source review: [02 Bss Commercial Gap Review](../../../../suite-gap-reviews/02-bss-commercial-gap-review.md)

This addendum applies the suite gap-review findings tied to this feature file. It supplements the baseline feature specification and should be carried into epic, story, API, event, data, and test refinement.

### Review Backlog Items Addressed

| Severity | Gap-review item | Closure expectation |
| --- | --- | --- |
| Critical | Enterprise quote assumption and feasibility tracker. | Add concrete happy path, negative path, edge-case, API/event/data control, reporting, and test evidence for this feature area. |
| High | Operational feasibility cache with freshness/confidence. | Add concrete happy path, negative path, edge-case, API/event/data control, reporting, and test evidence for this feature area. |

### Acceptance Criteria Additions

1. Given an enterprise quote has multiple sites, when it is approved, then each assumption for serviceability, capacity, appointment, delivery, credit, price, tax, contract, and fulfillment dependency has owner, freshness, confidence, and expiry.
2. Given a cart is submitted, when any qualification or pre-order check is stale or failed, then order submission is blocked or accepted only as an approved exception with customer-facing reason.
3. Given commission eligibility is calculated, when the order cancels, returns, chargebacks, or fraud occurs, then clawback or hold status is published to settlement with evidence.

### Negative Scenario Additions

1. Serviceability expires between quote and order; require requalification before order capture.
2. Dealer submits many high-risk device-finance orders; hold commission eligibility and notify fraud.
3. E-signature completes with terms version different from quote; block conversion until terms are reconciled.

### API, Event, Data, And Reporting Updates

- Add or refine command/query APIs so the owning app remains the system of record and consumers do not bypass app APIs.
- Add lifecycle events for the reviewed gap, including created, validated, blocked, approved, completed, failed, corrected, replayed, and reconciliation-failed variants where applicable.
- Capture idempotency keys, correlation IDs, source freshness, lineage, confidence, policy version, owner, SLA/OLA timers, and audit evidence.
- Add dashboards or operational reports for aging, failure reason, confidence/quality, consumer impact, exception backlog, and closure proof.
- Extend the test approach with happy-path, negative, edge-case, contract, event replay, data reconciliation, security, accessibility, and operational-readiness tests for the listed review items.

## API, Event, And Data Requirements

Related APIs and API areas: [TMF679](../../../../../references/tmforum-open-apis/openapi-specs/TMF679_ProductOfferingQualification), [TMF645](../../../../../references/tmforum-open-apis/openapi-specs/TMF645_ServiceQualification)

TMF API fit and extension notes:

- Use TMF679, TMF645 for the TMF resource areas already identified in this feature specification; do not replace those resources with local-only contracts when the TMF API covers the lifecycle or query behavior.
- Extension APIs are allowed only for guided-selling decision capture, RFP/proposal workflow, e-signature orchestration, device-financing package, return/cooling-off workflow, dealer commission attribution, and pre-order operational readiness checks where no direct TMF resource exists; each extension must be explicitly labelled non-TMF, documented with OpenAPI, and aligned to TMF-style id, href, lifecycle state, relatedParty, relatedEntity, error, pagination, and event-envelope patterns where practical.
- Command APIs for product offering qualification must cover create/initiate, validate, update, approve/reject, hold/release, cancel, rollback or compensate where applicable, retry, correct, and close.
- Query APIs for product offering qualification must cover search, detail, timeline, related opportunity/qualification/quote/cart/channel attribution context references, dependency graph, work queue, metrics, and audit/evidence retrieval with role-aware masking.
- Domain events for product offering qualification must include created, validated, blocked, approved, rejected, updated, handoff requested, exception raised, exception resolved, cancelled, compensated, completed, corrected, and reconciliation failed where the lifecycle uses those states.

Data and ownership requirements:

- Sales, CPQ, And Cart owns sales opportunity, quote, cart, CPQ transaction snapshot, channel attribution, and commission trigger context while consuming customer, catalog, serviceability, credit, inventory, billing, and order masters; other apps consume product offering qualification state through APIs, events, governed projections, workflow tasks, or certified data products.
- Store source channel, actor, tenant/brand/market, external references, status reason, timestamps, policy decision, before/after values, related customer/account/product/order/bill/usage/ticket references where applicable, and evidence links.
- Keep read projections, analytics extracts, and DWH/lakehouse outputs separate from operational writes so Product Offering Qualification does not create shadow mastership.
- Provide reconciliation outputs that prove customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission dependencies have completed, failed, or remain explicitly owned.

Integration and handoff requirements:

- Product Offering Qualification must exchange product offering qualification state or evidence with Customer And Party 360 through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Product Offering Qualification must exchange product offering qualification state or evidence with Product And Offer Studio through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Product Offering Qualification must exchange product offering qualification state or evidence with Serviceability and resource reservation APIs through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Product Offering Qualification must exchange product offering qualification state or evidence with Credit/Fraud through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Product Offering Qualification must exchange product offering qualification state or evidence with Billing for deposits and payment terms through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Product Offering Qualification must exchange product offering qualification state or evidence with Order Management Hub through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Product Offering Qualification must exchange product offering qualification state or evidence with Inventory and Field Work for stock/appointment checks through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Product Offering Qualification must exchange product offering qualification state or evidence with partner platforms through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Product Offering Qualification must exchange product offering qualification state or evidence with e-signature through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Product Offering Qualification must exchange product offering qualification state or evidence with commission/settlement feeds through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.

## Non-Functional Requirements

- Scale and latency: qualification and cart pricing P95 below 500 ms for digital/retail paths, quote search P95 below 2 seconds, 99.9% CPQ API availability during selling hours, resilient checkout-to-order conversion, and full audit for discounts and channel attribution.
- Availability and resilience: Product Offering Qualification must support 99.9% or higher availability for interactive and API paths that gate lead-to-order commercial capture, order-to-activate pre-checks, partner-to-settle commission attribution, and govern-to-comply sales evidence, with queue back-pressure, retry, replay, and circuit-breaker controls for downstream integrations.
- Auditability and retention: product offering qualification history must preserve actor, channel, reason, old/new value, policy version, approval, event ID, external reference, and retention/legal-hold class for offer disclosure, discount approval, KYC/eIDV, fair credit treatment, PCI avoidance for payment data, e-signature evidence, channel/dealer entitlement, privacy, accessibility, localization, tenant isolation, and data residency.
- Localization and accessibility: Product Offering Qualification user tasks, customer/partner communications, currency/date formats, invoice or offer disclosures where applicable, and error messages must support market localization, WCAG-aligned accessibility, and role-aware data masking.
- Data protection: API, event, export, and dashboard paths must enforce tenant isolation, data residency, purpose limitation, least privilege, field-level masking, and secure evidence storage for opportunity/qualification/quote/cart/channel attribution context.

## Compliance, Security, And Privacy

- Product Offering Qualification must enforce offer disclosure for product offering qualification records, UI actions, API payloads, events, reports, and evidence exports.
- Product Offering Qualification must enforce discount approval for product offering qualification records, UI actions, API payloads, events, reports, and evidence exports.
- Product Offering Qualification must enforce KYC/eIDV for product offering qualification records, UI actions, API payloads, events, reports, and evidence exports.
- Product Offering Qualification must enforce fair credit treatment for product offering qualification records, UI actions, API payloads, events, reports, and evidence exports.
- Product Offering Qualification must enforce PCI avoidance for payment data for product offering qualification records, UI actions, API payloads, events, reports, and evidence exports.
- Product Offering Qualification must enforce e-signature evidence for product offering qualification records, UI actions, API payloads, events, reports, and evidence exports.
- Product Offering Qualification must enforce channel/dealer entitlement for product offering qualification records, UI actions, API payloads, events, reports, and evidence exports.
- Product Offering Qualification must enforce privacy for product offering qualification records, UI actions, API payloads, events, reports, and evidence exports.
- Product Offering Qualification must enforce accessibility for product offering qualification records, UI actions, API payloads, events, reports, and evidence exports.
- Product Offering Qualification must enforce localization for product offering qualification records, UI actions, API payloads, events, reports, and evidence exports.
- Product Offering Qualification must enforce tenant isolation for product offering qualification records, UI actions, API payloads, events, reports, and evidence exports.
- Product Offering Qualification must enforce data residency for product offering qualification records, UI actions, API payloads, events, reports, and evidence exports.
- Privileged actions on product offering qualification require role-based approval, reason code, expiration where relevant, and post-action review by sales operations, CPQ operations, channel operations, dealer management, and commercial assurance.
- Sensitive opportunity/qualification/quote/cart/channel attribution context evidence must be masked in search, timelines, exports, analytics, partner views, and operational dashboards unless the persona has a permitted purpose.

## Observability And Operations

- Metrics: track product offering qualification intake volume, validation failure rate, policy rejection rate, automation rate, manual override rate, queue aging, retry count, cancellation/rollback/compensation count, reconciliation mismatch, and completion quality by tenant, market, channel, product, partner, and owning team.
- Queues: provide work queues for draft, pending validation, pending approval, blocked dependency, exception, retrying, customer-impacting, revenue-impacting, compliance-impacting, compensated, corrected, completed, and archived product offering qualification records.
- Alerts: alert sales operations, CPQ operations, channel operations, dealer management, and commercial assurance when product offering qualification queue aging, downstream failure, event publication failure, reconciliation mismatch, abnormal policy override, or SLA/OLA breach risk exceeds threshold.
- Runbooks: document triage, retry, replay, rollback, compensation, manual approval, customer/partner communication, evidence export, and reconciliation steps for Product Offering Qualification.
- Replay and reconciliation: support idempotent replay for events, files, callbacks, and workflow tasks so Product Offering Qualification can recover without duplicate opportunity/qualification/quote/cart/channel attribution context state or lost audit history.
- Ownership: sales operations, CPQ operations, channel operations, dealer management, and commercial assurance owns first-line operational health; architecture, data, security, and compliance teams own policy and conformance review for the product offering qualification lifecycle.

## Test Approach

| Test layer | Required coverage |
| --- | --- |
| Unit tests | Field rules, lifecycle transitions, policy decisions, duplicate detection, effective dating, masking, and opportunity/qualification/quote/cart/channel attribution context state calculations for product offering qualification. |
| API contract tests | Commands, queries, errors, idempotency, pagination, filtering, version compatibility, and TMF-aligned payloads for TMF679, TMF645 plus documented extension APIs. |
| Event contract tests | product offering qualification event names, payload shape, changed fields, correlation ID, idempotency key, ordering metadata, replay behavior, and subscriber compatibility. |
| Workflow tests | Happy path, assisted path, automated path, partner/channel path, approval, exception, timeout, retry, cancellation, rollback, compensation, correction, and closure for lead-to-order, assisted selling, partner/dealer selling, quote-to-cart, MACD, device financing, return, and commission handoff. |
| Integration tests | Handoffs with customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission owners, external provider unavailability, eventual consistency, reconciliation, and no direct database access. |
| Security and privacy tests | Tenant isolation, role permissions, consent/purpose checks, sensitive-data masking, malicious payloads, audit logging, legal hold, retention, and export controls for offer disclosure, discount approval, KYC/eIDV, fair credit treatment, PCI avoidance for payment data, e-signature evidence, channel/dealer entitlement, privacy, accessibility, localization, tenant isolation, and data residency. |
| Data tests | Source authority, referential integrity, historical correction, projection refresh, DWH/lakehouse extract, reporting metrics, and data-quality stewardship for opportunity/qualification/quote/cart/channel attribution context. |
| Performance and resilience tests | Search, list, bulk import/export, queue throughput, API throughput, event replay, retry storm, downstream outage, and batch recovery under realistic telecom volumes. |
| Operational acceptance tests | Dashboards, alerts, runbooks, queue ownership, SLA/OLA reporting, reconciliation reports, and evidence export for sales operations, CPQ operations, channel operations, dealer management, and commercial assurance. |

## Out Of Scope And Dependencies

- Product Offering Qualification does not master entities assigned to another app in the data mastery document; it stores only its app-owned product offering qualification state, transaction snapshots, references, projections, and evidence.
- Direct writes to another app database, reference database, external engine, payment gateway, tax engine, credit bureau, fraud provider, clearinghouse, ERP, network controller, or partner platform remain out of scope.
- Downstream execution by customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission owners remains with those apps; Product Offering Qualification must track dependency state, retry status, and reconciliation evidence.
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

This refinement converts the feature review material for Product Offering Qualification into delivery slices that can become epics, stories, API contracts, migrations, and test cases. Treat Sales, CPQ, And Cart App as the owning application for this feature within Suite BSS Commercial and schema `sales_cpq_cart`.

| Workstream | Build-ready delivery guidance |
| --- | --- |
| UX and workflow | Build the Product Offering Qualification workbench for Sales representative, Retail agent, Dealer/channel manager, Contact center agent, Digital commerce user, Sales manager. Include search or intake, guided validation, detail view, lifecycle timeline, decision panel, evidence drawer, exception queue, bulk or replay controls where relevant, saved filters, SLA/OLA aging, empty/error states, and role-aware masking. The UI must expose create, validate, approve, correct, close, and audit product offering qualification state and block closure when required evidence, approval, reconciliation, or downstream acknowledgement is missing. |
| API and events | Implement command and query APIs around product-offering-qualification using TMF679, TMF645. Command APIs for product offering qualification must cover create/initiate, validate, update, approve/reject, hold/release, cancel, rollback or compensate where applicable, retry, correct, and close. Query APIs for product offering qualification must cover search, detail, timeline, related opportunity/qualification/quote/cart/channel attribution context references, dependency graph, work queue, metrics, and... Domain events for product offering qualification must include created, validated, blocked, approved, rejected, updated, handoff requested, exception raised, exception resolved, cancelled, compensated, completed... Extension APIs are allowed only for guided-selling decision capture, RFP/proposal workflow, e-signature orchestration, device-financing package, return/cooling-off workflow, dealer commission attribution, and pre-order... Every command, query, and event must carry tenant/brand/market where applicable, actor, source channel, reason code, idempotency key, correlation ID, external reference, lifecycle state, and version metadata. |
| Data and controls | Persist product offering qualification record inside `sales_cpq_cart` with typed lifecycle, owner, status reason, timestamps, policy decision, source freshness, confidence, old/new value, evidence, and reconciliation fields. Sales, CPQ, And Cart owns sales opportunity, quote, cart, CPQ transaction snapshot, channel attribution, and commission trigger context while consuming customer, catalog, serviceability, credit, inventory, billing, and order masters; other... Keep TMF payloads, extension characteristics, imported evidence, and low-stability metadata in JSONB while promoting operationally searched lifecycle fields to typed columns. |
| Integration and handoff | Exchange not yet specified with the upstream and downstream owners named in the app README, modules-and-features, suite data model, TMF review, and DDL traceability files only through APIs, events, workflow tasks, governed projections, adapters, evidence packages, or certified data products. Show source owner, freshness, confidence, dependency state, retry status, blocked consumer, and completion evidence so the app does not create shadow mastership or direct cross-schema coupling. |
| Security, privacy, and compliance | Enforce RBAC/ABAC, tenant and residency boundaries, least privilege, separation of duties, masking, purpose limitation, retention, legal hold, export control, manual override expiry, immutable audit, and evidence chain of custody for Product Offering Qualification. Sensitive customer, revenue, partner, security, network, credential, or regulatory evidence must be masked unless the persona has explicit operational purpose. |
| Tests and operations | Create unit, API contract, event replay/idempotency, workflow, integration, migration, data reconciliation, security/privacy, accessibility/localization, performance, dashboard, alert, and runbook tests for Product Offering Qualification. Cover happy path, assisted path, automated path, exception path, bulk/project path, stale or duplicate input, downstream outage, policy denial, manual override, and reconciliation mismatch. Use the existing review scope - qualification, serviceability and risk gating, guided selling, quote/cart snapshots, approval workflows, and channel or dealer attribution. - as mandatory backlog and test evidence. |

Implementation notes:

- Treat Sales, CPQ, And Cart App as the lifecycle owner for product offering qualification record; referenced data such as not yet specified must remain references, snapshots, projections, evidence packages, or consumer acknowledgements unless the source file explicitly gives this app mastership.
- Make TMF alignment visible in every story: use named TMF resources where they fit, document non-TMF extension APIs with OpenAPI, and keep extension payloads compatible with TMF-style identifiers, lifecycle state, related entities, pagination, errors, and event envelopes.
- Build UI and API behavior around decision evidence, not only CRUD: surface the permitted next actions, policy decision, state reason, owner, SLA/OLA timer, blocked dependency, retry or compensation path, and closure proof.
- Add development tasks for route/page/component work, command/query handlers, DTO validation, entity/repository/migration changes, outbox/event contracts, projection refresh, privacy/security checks, and operational dashboards.
- Definition-of-done evidence must show downstream consumers can use published state through APIs, events, projections, workflow tasks, or certified data products without direct database reads or manual spreadsheet reconciliation.

## Definition Of Done

1. Product owner has approved Product Offering Qualification scope for lead-to-order commercial capture, order-to-activate pre-checks, partner-to-settle commission attribution, and govern-to-comply sales evidence with personas, decision rights, happy path, assisted path, automated path, partner/channel path, and back-office path covered.
2. Architecture owner has approved ODA boundaries, TMF679, TMF645 usage, extension API notes, event contracts, integration handoffs, and private app database assumptions for product offering qualification.
3. QA owner has automated or explicitly documented acceptance, negative, edge, API, event, workflow, integration, security, privacy, data, performance, resilience, and regression tests for product offering qualification.
4. Operations owner has dashboards, queues, alerts, runbooks, replay/reconciliation procedures, SLA/OLA measures, and ownership model ready for sales operations, CPQ operations, channel operations, dealer management, and commercial assurance.
5. Data owner has confirmed source authority, app-owned fields, related entity references, projection/data-product behavior, lineage, retention, legal hold, and reporting measures for opportunity/qualification/quote/cart/channel attribution context.
6. Compliance and security owners have approved offer disclosure, discount approval, KYC/eIDV, fair credit treatment, PCI avoidance for payment data, e-signature evidence, channel/dealer entitlement, privacy, accessibility, localization, tenant isolation, and data residency controls, evidence retention, masking, tenant/data-residency enforcement, and privileged-action review.


## Build-Ready Refinement (2026-06-15)

Header added at the top of this file. The 8 build-ready sections below synthesise content from the existing 19-section narrative and are the contract `tmf-dev-task-planner` reads. Source citations are inline.

## Persona & decision

- Not applicable — feature has no separate persona (single shared workflow).

## Lifecycle ownership

- This app owns the lifecycle state of the planning record listed in the source `## Telecom Objects And Decision Rights`. The state machine is recorded in the suite's `## Core Workflows` (Trigger, Validation, Orchestration, Exception, Completion). The app references — never masters — customer, product, order, billing, usage, sales, serviceability, inventory, resource, build, and ERP data.
- Source: [features/<this>.md §Telecom Objects And Decision Rights | anchor: lifecycle-owner] | [features/<this>.md §Core Workflows | anchor: lifecycle-states]

## TMF fit

- TMF API baseline for this app: TMF679, TMF645, TMF680, TMF648, TMF663, TMF699, TMF668, TMF651, TMF622, TMF678, TMF736, TMF737, TMF738.
- Conforms to TMF-style id/href/relatedParty/event envelope; extension APIs declared explicitly when TMF does not cover the planning lifecycle.
- Source: [planning/suite-details/tmf-api-ddl-reviews/sales-cpq-cart.md | anchor: tmf-fit]

## Data fit

- Owns schema `sales_cpq_cart`; the V001 migration lists the owned tables: `sales_opportunity`, `channel_attribution`, `commission_trigger_context`, `offering_qualification`, `recommendation_usage`, `quote`, `quote_item_snapshot`, `shopping_cart`, `cart_item_snapshot`, `event_outbox`.
- Source: [database/postgres/suites/ts_bss_commercial/V001__create_app_schemas_and_starter_tables.sql §schema | anchor: schema-list]

## Path coverage

- Happy path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Assisted path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Automated path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Exception path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Bulk path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Historical path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Multi-tenant path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Regulatory path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Source: [features/<this>.md §Edge Cases | anchor: paths] | [features/<this>.md §Missing Use Cases And Scenarios | anchor: paths]

## UI implications

- Pages / workbenches (per the app's `Required app screens / workbenches` block in `dev-tasks/development-task-tracker.md`):
  - (No workbench list captured in the app tracker; reuse the app's primary workbench route under `/strategy-investment-capacity/<app>/`.)
- States (inline): empty, loading, error, no-permission, stale, masked, legal-hold.
- Accessibility, keyboard, density, and light/dark theme follow the suite `telcosuite-ui-design-system` plus `ts-shared-ui-design-system`.
- Source: [development-task-tracker.md §Required app screens/workbenches | anchor: screens] | [telcosuite-ui-design-system.md | anchor: ux-baseline]

## Acceptance & tests

- AC1 (AC-product-offering-qualification-01-01): Given a permitted Sales representative has valid opportunity/qualification/quote/cart/channel attribution context, when they complete record and lifecycle management for product offering qualification, then the app validates customer/account authority, product offering eligibility, serviceability, stock, appointment availability, price and discount approval, credit/deposit decision, fraud/KYC hold, contract term, channel/dealer entitlement, and commission attribution and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
- AC2 (AC-product-offering-qualification-01-02): Given product offering qualification needs manual review, when a persona resolves missing data, approval, or policy conflict in record and lifecycle management, then the app shows the blocking customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
- AC3 (AC-product-offering-qualification-01-03): Given an API consumer or event submits product offering qualification data for record and lifecycle management, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
- AC4 (AC-product-offering-qualification-01-04): Given validation, downstream response, or compliance control fails during record and lifecycle management, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
- AC5 (AC-product-offering-qualification-01-05): Given record and lifecycle management is ready to close for product offering qualification, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.
- AC6 (AC-product-offering-qualification-02-01): Given a permitted Sales representative has valid opportunity/qualification/quote/cart/channel attribution context, when they complete validation, policy, and eligibility for product offering qualification, then the app validates customer/account authority, product offering eligibility, serviceability, stock, appointment availability, price and discount approval, credit/deposit decision, fraud/KYC hold, contract term, channel/dealer entitlement, and commission attribution and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
- AC7 (AC-product-offering-qualification-02-02): Given product offering qualification needs manual review, when a persona resolves missing data, approval, or policy conflict in validation, policy, and eligibility, then the app shows the blocking customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
- AC8 (AC-product-offering-qualification-02-03): Given an API consumer or event submits product offering qualification data for validation, policy, and eligibility, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
- AC9 (AC-product-offering-qualification-02-04): Given validation, downstream response, or compliance control fails during validation, policy, and eligibility, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
- AC10 (AC-product-offering-qualification-02-05): Given validation, policy, and eligibility is ready to close for product offering qualification, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.
- AC11 (AC-product-offering-qualification-03-01): Given a permitted Sales representative has valid opportunity/qualification/quote/cart/channel attribution context, when they complete work queues and approvals for product offering qualification, then the app validates customer/account authority, product offering eligibility, serviceability, stock, appointment availability, price and discount approval, credit/deposit decision, fraud/KYC hold, contract term, channel/dealer entitlement, and commission attribution and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
- AC12 (AC-product-offering-qualification-03-02): Given product offering qualification needs manual review, when a persona resolves missing data, approval, or policy conflict in work queues and approvals, then the app shows the blocking customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
- AC13 (AC-product-offering-qualification-03-03): Given an API consumer or event submits product offering qualification data for work queues and approvals, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
- AC14 (AC-product-offering-qualification-03-04): Given validation, downstream response, or compliance control fails during work queues and approvals, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
- AC15 (AC-product-offering-qualification-03-05): Given work queues and approvals is ready to close for product offering qualification, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.
- AC16 (AC-product-offering-qualification-04-01): Given a permitted Sales representative has valid opportunity/qualification/quote/cart/channel attribution context, when they complete search, timeline, and operational views for product offering qualification, then the app validates customer/account authority, product offering eligibility, serviceability, stock, appointment availability, price and discount approval, credit/deposit decision, fraud/KYC hold, contract term, channel/dealer entitlement, and commission attribution and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
- AC17 (AC-product-offering-qualification-04-02): Given product offering qualification needs manual review, when a persona resolves missing data, approval, or policy conflict in search, timeline, and operational views, then the app shows the blocking customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
- AC18 (AC-product-offering-qualification-04-03): Given an API consumer or event submits product offering qualification data for search, timeline, and operational views, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
- AC19 (AC-product-offering-qualification-04-04): Given validation, downstream response, or compliance control fails during search, timeline, and operational views, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
- AC20 (AC-product-offering-qualification-04-05): Given search, timeline, and operational views is ready to close for product offering qualification, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.
- AC21 (AC-product-offering-qualification-05-01): Given a permitted Sales representative has valid opportunity/qualification/quote/cart/channel attribution context, when they complete API and event behavior for product offering qualification, then the app validates customer/account authority, product offering eligibility, serviceability, stock, appointment availability, price and discount approval, credit/deposit decision, fraud/KYC hold, contract term, channel/dealer entitlement, and commission attribution and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
- AC22 (AC-product-offering-qualification-05-02): Given product offering qualification needs manual review, when a persona resolves missing data, approval, or policy conflict in API and event behavior, then the app shows the blocking customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
- AC23 (AC-product-offering-qualification-05-03): Given an API consumer or event submits product offering qualification data for API and event behavior, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
- AC24 (AC-product-offering-qualification-05-04): Given validation, downstream response, or compliance control fails during API and event behavior, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
- AC25 (AC-product-offering-qualification-05-05): Given API and event behavior is ready to close for product offering qualification, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.
- AC26 (AC-product-offering-qualification-06-01): Given a permitted Sales representative has valid opportunity/qualification/quote/cart/channel attribution context, when they complete audit, evidence, and reporting for product offering qualification, then the app validates customer/account authority, product offering eligibility, serviceability, stock, appointment availability, price and discount approval, credit/deposit decision, fraud/KYC hold, contract term, channel/dealer entitlement, and commission attribution and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
- AC27 (AC-product-offering-qualification-06-02): Given product offering qualification needs manual review, when a persona resolves missing data, approval, or policy conflict in audit, evidence, and reporting, then the app shows the blocking customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
- AC28 (AC-product-offering-qualification-06-03): Given an API consumer or event submits product offering qualification data for audit, evidence, and reporting, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
- AC29 (AC-product-offering-qualification-06-04): Given validation, downstream response, or compliance control fails during audit, evidence, and reporting, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
- AC30 (AC-product-offering-qualification-06-05): Given audit, evidence, and reporting is ready to close for product offering qualification, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.
- Proved by: unit, contract, integration, E2E, accessibility, security, performance, event-replay, and migration tests, with the suite gap-review closure addendum scenarios as mandatory cases when present.
- Source: [features/<this>.md §Acceptance Criteria | anchor: ac-list]

## Dependencies & release gate

- Depends on: dev-tasks tracker `Required app screens/workbenches` block; the suite's P01 foundation tasks; cross-app TMF and event contracts listed under `## API, Event, And Data Requirements`.
- Out of scope:
  - Cross-app reconciliation
  - Detailed engineering design
  - Detailed build execution
- Release gate: MVP requires header table + 8 build-ready sections + ≥ 3 ACs; Beta requires at least one source-cited path-coverage bullet per path keyword; GA requires that the negative scenarios and edge cases above are covered by automated tests in `validate_dev_tasks.py`.
- Source: [development-task-tracker.md | anchor: release-gate]
