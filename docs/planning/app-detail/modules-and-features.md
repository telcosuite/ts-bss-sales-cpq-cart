# Sales, CPQ, And Cart App Modules And Features

Reviewed: 2026-06-06

This document expands each app module into feature-level planning guidance. It should be used to create epics, stories, API contracts, event contracts, screens, permissions, and test cases.

Source overview: [sales-cpq-cart.md](../sales-cpq-cart.md)

## App-Level Feature Principles

- Every feature must have an owning module and an owning app API.
- UI actions must call app APIs rather than writing directly to shared data stores.
- Cross-app reads should use APIs, subscribed events, governed projections, or data products.
- Each module should expose enough lifecycle state for operations, audit, automation, and customer/partner visibility.
- Feature design must include happy path, exception path, audit path, and reporting path.

## App Data Ownership Context

Owns qualification requests/results, recommendations used in sales context, quotes, carts, sales opportunities, channel attribution, dealer attribution, commission trigger context, approval state, and checkout readiness. Customer, catalog, serviceability, inventory, campaign, billing, and risk data are referenced.

## First Release Context

Deliver product qualification, quote, cart, pricing display, discount approval, channel/dealer attribution, and product order submission. Add advanced enterprise CPQ, guided solution design, commission automation, and AI-assisted selling later.

## Module 1: Product Offering Qualification

Anchor: `product-offering-qualification`

### Capability Intent

Check sellability by customer, address, site, channel, date, serviceability, capacity, risk, product state, campaign, and regulation. Return qualified products, alternatives, and disqualification reasons.

### Primary Personas Supported

- Sales representative: builds quotes and closes opportunities.
- Retail agent: checks eligibility, configures offers, and submits carts.
- Dealer/channel manager: monitors dealer attribution, channel performance, and commission triggers.
- Contact center agent: handles upgrades, moves, disconnects, and retention actions.
- Digital commerce user: self-serves browse, configure, checkout, and change journeys.
- Sales manager: reviews approvals, discounts, pipeline, and conversion.

### Feature Backlog Candidates

- Check sellability by customer.
- Serviceability.
- Product state.
- And regulation.
- Return qualified products.
- Alternatives.
- And disqualification reasons.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for product offering qualification records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate product offering qualification changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for product offering qualification work. |
| API and event behavior | Expose command, query, and event contracts for product offering qualification so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Product Offering Qualification | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate product offering qualification state available through APIs |
| Handle Product Offering Qualification exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Product Offering Qualification performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF679](../../../../references/tmforum-open-apis/openapi-specs/TMF679_ProductOfferingQualification), [TMF645](../../../../references/tmforum-open-apis/openapi-specs/TMF645_ServiceQualification)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.

## Module 2: Recommendation And Guided Selling

Anchor: `recommendation-and-guided-selling`

### Capability Intent

Recommend offers, bundles, upgrades, add-ons, retention actions, and next-best offers using customer, product, usage, campaign, serviceability, inventory, and pricing context.

### Primary Personas Supported

- Sales representative: builds quotes and closes opportunities.
- Retail agent: checks eligibility, configures offers, and submits carts.
- Dealer/channel manager: monitors dealer attribution, channel performance, and commission triggers.
- Contact center agent: handles upgrades, moves, disconnects, and retention actions.
- Digital commerce user: self-serves browse, configure, checkout, and change journeys.
- Sales manager: reviews approvals, discounts, pipeline, and conversion.

### Feature Backlog Candidates

- Recommend offers.
- Retention actions.
- And next-best offers using customer.
- Serviceability.
- And pricing context.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for recommendation and guided selling records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate recommendation and guided selling changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for recommendation and guided selling work. |
| API and event behavior | Expose command, query, and event contracts for recommendation and guided selling so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Recommendation And Guided Selling | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate recommendation and guided selling state available through APIs |
| Handle Recommendation And Guided Selling exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Recommendation And Guided Selling performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF680](../../../../references/tmforum-open-apis/openapi-specs/TMF680_Recommendation)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.

## Module 3: Quote Management

Anchor: `quote-management`

### Capability Intent

Create, price, revise, approve, accept, reject, expire, and convert quotes. Support enterprise, multi-site, discount approvals, assumptions, dependencies, and quote terms.

### Primary Personas Supported

- Sales representative: builds quotes and closes opportunities.
- Retail agent: checks eligibility, configures offers, and submits carts.
- Dealer/channel manager: monitors dealer attribution, channel performance, and commission triggers.
- Contact center agent: handles upgrades, moves, disconnects, and retention actions.
- Digital commerce user: self-serves browse, configure, checkout, and change journeys.
- Sales manager: reviews approvals, discounts, pipeline, and conversion.

### Feature Backlog Candidates

- And convert quotes.
- Support enterprise.
- Discount approvals.
- Dependencies.
- And quote terms.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for quote management records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate quote management changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for quote management work. |
| API and event behavior | Expose command, query, and event contracts for quote management so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Quote Management | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate quote management state available through APIs |
| Handle Quote Management exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Quote Management performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF648](../../../../references/tmforum-open-apis/openapi-specs/TMF648_QuoteManagement)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.

## Module 4: Shopping Cart

Anchor: `shopping-cart`

### Capability Intent

Manage cart items, add/change/disconnect actions, configuration, pricing, eligibility, checkout readiness, appointments, dependencies, and conversion to product order.

### Primary Personas Supported

- Sales representative: builds quotes and closes opportunities.
- Retail agent: checks eligibility, configures offers, and submits carts.
- Dealer/channel manager: monitors dealer attribution, channel performance, and commission triggers.
- Contact center agent: handles upgrades, moves, disconnects, and retention actions.
- Digital commerce user: self-serves browse, configure, checkout, and change journeys.
- Sales manager: reviews approvals, discounts, pipeline, and conversion.

### Feature Backlog Candidates

- Manage cart items.
- Add/change/disconnect actions.
- Configuration.
- Checkout readiness.
- Appointments.
- Dependencies.
- And conversion to product order.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for shopping cart records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate shopping cart changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for shopping cart work. |
| API and event behavior | Expose command, query, and event contracts for shopping cart so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Shopping Cart | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate shopping cart state available through APIs |
| Handle Shopping Cart exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Shopping Cart performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF663](../../../../references/tmforum-open-apis/openapi-specs/TMF663_ShoppingCart)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.

## Module 5: Sales Opportunity

Anchor: `sales-opportunity`

### Capability Intent

Track leads, opportunities, pipeline, activities, stages, forecast, channel, partner source, expected close date, and links to customers, quotes, agreements, and orders.

### Primary Personas Supported

- Sales representative: builds quotes and closes opportunities.
- Retail agent: checks eligibility, configures offers, and submits carts.
- Dealer/channel manager: monitors dealer attribution, channel performance, and commission triggers.
- Contact center agent: handles upgrades, moves, disconnects, and retention actions.
- Digital commerce user: self-serves browse, configure, checkout, and change journeys.
- Sales manager: reviews approvals, discounts, pipeline, and conversion.

### Feature Backlog Candidates

- Opportunities.
- Partner source.
- Expected close date.
- And links to customers.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for sales opportunity records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate sales opportunity changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for sales opportunity work. |
| API and event behavior | Expose command, query, and event contracts for sales opportunity so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Sales Opportunity | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate sales opportunity state available through APIs |
| Handle Sales Opportunity exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Sales Opportunity performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF699](../../../../references/tmforum-open-apis/openapi-specs/TMF699_Sales)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.

## Module 6: Channel, Dealer, And Commission Support

Anchor: `channel-dealer-and-commission-support`

### Capability Intent

Track channel, dealer, agent, reseller, campaign, and partner attribution for quotes, carts, and orders. Support commission eligibility, clawback signals, channel performance, sales targets, dealer quality controls, and handoff to partner settlement or finance systems.

### Primary Personas Supported

- Sales representative: builds quotes and closes opportunities.
- Retail agent: checks eligibility, configures offers, and submits carts.
- Dealer/channel manager: monitors dealer attribution, channel performance, and commission triggers.
- Contact center agent: handles upgrades, moves, disconnects, and retention actions.
- Digital commerce user: self-serves browse, configure, checkout, and change journeys.
- Sales manager: reviews approvals, discounts, pipeline, and conversion.

### Feature Backlog Candidates

- Track channel.
- And partner attribution for quotes.
- Support commission eligibility.
- Clawback signals.
- Channel performance.
- Sales targets.
- Dealer quality controls.
- And handoff to partner settlement or finance systems.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for channel, dealer, and commission support records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate channel, dealer, and commission support changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for channel, dealer, and commission support work. |
| API and event behavior | Expose command, query, and event contracts for channel, dealer, and commission support so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Channel, Dealer, And Commission Support | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate channel, dealer, and commission support state available through APIs |
| Handle Channel, Dealer, And Commission Support exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Channel, Dealer, And Commission Support performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF699](../../../../references/tmforum-open-apis/openapi-specs/TMF699_Sales), [TMF668](../../../../references/tmforum-open-apis/openapi-specs/TMF668_PartnershipType), [TMF651](../../../../references/tmforum-open-apis/openapi-specs/TMF651_AgreementManagement), [TMF622](../../../../references/tmforum-open-apis/openapi-specs/TMF622_ProductOrder), [TMF678](../../../../references/tmforum-open-apis/openapi-specs/TMF678_CustomerBill), [TMF736](../../../../references/tmforum-open-apis/openapi-specs/TMF736_RevenueSharingAlgorithmManagement), [TMF737](../../../../references/tmforum-open-apis/openapi-specs/TMF737_RevenueSharingReportManagement), [TMF738](../../../../references/tmforum-open-apis/openapi-specs/TMF738_RevenueSharingModelManagement)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.

## Critical Feature Review Enhancements (2026-06-14)

### Critical Assessment

The baseline has the right sales modules, but a CPQ app cannot be generic. It must orchestrate qualification, serviceability, risk, pricing, discount authority, quote/cart state, approval evidence, channel attribution, and immutable checkout snapshots before an order is created.

### Enhancements To Add

| Enhancement | Modules | Implementation need |
| --- | --- | --- |
| Qualification orchestration panel | Product Offering Qualification | Combine customer/account context, consent, catalog eligibility, serviceability, capacity, credit/fraud risk, location, channel, and appointment prerequisites into a visible decision result. |
| Guided selling guardrails | Recommendation And Guided Selling | Show recommendation reason, eligibility caveats, consent basis, margin impact, inventory/serviceability blockers, and fallback offers. |
| Quote versioning and approval workflow | Quote Management | Version quotes, compare revisions, lock accepted versions, enforce discount/term approval, track expiration, and preserve customer-visible documents. |
| Cart checkout readiness gate | Shopping Cart | Validate item compatibility, pricing, taxes, promotions, serviceability, appointment need, risk, payment method, agreement acceptance, and fulfillment readiness before submit. |
| Transaction snapshot pack | Quote Management; Shopping Cart | Snapshot customer, account, consent, offer, price, promotion, serviceability, risk, channel, agreement, and payment context at quote acceptance/checkout. |
| Channel and commission evidence | Channel, Dealer, And Commission Support | Capture dealer, partner, agent, channel, campaign, attribution, commission trigger, clawback condition, and dispute evidence. |
| Opportunity-to-order handoff | Sales Opportunity; Shopping Cart | Convert accepted quote/cart to product order with correlation ID, source channel, customer promise, commercial terms, and order exceptions. |

### Required Screens

| Screen | Required behavior |
| --- | --- |
| CPQ workspace | Customer/account header, eligibility results, product configurator, pricing summary, margin/risk indicators, and approval state. |
| Quote comparison | Revision diff, price/discount/term changes, approval history, expiration, customer acceptance, and order conversion readiness. |
| Cart readiness checklist | Blocking validations, serviceability/risk/payment/agreement status, customer promise date, and submit-to-order action. |
| Channel attribution view | Dealer/partner/agent/campaign attribution, commission basis, trigger status, and dispute notes. |

### Open-Source Decision Points

| Need | Candidate options | Decision prompt |
| --- | --- | --- |
| CPQ eligibility/pricing rules | Spring/PostgreSQL rules; Drools/Kogito; simple rule tables | Ask before adding a rule engine; use one only if rule complexity and business ownership require it. |
| Quote document generation | Server-side templates; LibreOffice headless; PDFBox | Ask before adding document-generation tooling for quote or contract PDFs. |
| Recommendation logic | Deterministic rules; PostgreSQL scoring; governed ML service later | Do not add ML by default; start with explainable rules and event feedback. |

### API/Event/Data Additions

| Area | Additions |
| --- | --- |
| APIs | Qualification check/query, guided recommendation, quote clone/revise/approve/accept, cart validate/checkout, channel attribution update, order handoff. |
| Events | `QualificationCompleted`, `RecommendationPresented`, `QuoteApproved`, `QuoteAccepted`, `CartValidated`, `CartCheckedOut`, `SalesOrderHandoffReady`, `CommissionTriggerCaptured`. |
| Data | Quotes and carts must store immutable transaction snapshots; catalog/customer/billing/risk details remain mastered by owning apps. |

### First Release Scope

Include qualification orchestration, guided selling with explicit reasons, quote versioning, cart readiness gates, checkout snapshot, and order handoff. Defer advanced negotiation automation, AI recommendations, and commission settlement calculation.
