# Sales, CPQ, And Cart App Feature Specifications

Reviewed: 2026-06-07

This folder contains the build-ready feature specifications for the Sales, CPQ, And Cart app in Suite 02 BSS Commercial. Each specification defines concrete opportunity/qualification/quote/cart/channel attribution context lifecycle behavior, personas and decision rights, use cases, workflow controls, Given/When/Then acceptance criteria, TMF API fit, extension notes, integrations, NFRs, compliance controls, observability, and definition of done.

Parent app: [Sales, CPQ, And Cart App](../README.md)

## Suite 02 Domain Lenses

- Primary journey coverage: lead-to-order, assisted selling, partner/dealer selling, quote-to-cart, MACD, device financing, return, and commission handoff.
- BSS lens: lead-to-order commercial capture, order-to-activate pre-checks, partner-to-settle commission attribution, and govern-to-comply sales evidence.
- Data boundary: Sales, CPQ, And Cart owns sales opportunity, quote, cart, CPQ transaction snapshot, channel attribution, and commission trigger context while consuming customer, catalog, serviceability, credit, inventory, billing, and order masters.
- Integration handoffs: Customer And Party 360, Product And Offer Studio, Serviceability and resource reservation APIs, Credit/Fraud, Billing for deposits and payment terms, Order Management Hub, Inventory and Field Work for stock/appointment checks, partner platforms, e-signature, and commission/settlement feeds.
- Compliance focus: offer disclosure, discount approval, KYC/eIDV, fair credit treatment, PCI avoidance for payment data, e-signature evidence, channel/dealer entitlement, privacy, accessibility, localization, tenant isolation, and data residency.

## Feature Specification Index

| Feature specification | Commercial outcome | API basis | Evidence and control focus |
| --- | --- | --- | --- |
| [Channel, Dealer, And Commission Support](channel-dealer-and-commission-support.md) | Track channel, dealer, agent, reseller, campaign, and partner attribution for quotes, carts, and orders. Support commission eligibility, clawback signals, channel performance, sales targets, dealer quality controls, and handoff to partner settlement or finance systems. | TMF699, TMF668, TMF651, TMF622, TMF678, TMF736, TMF737, TMF738 | Channel, Dealer, And Commission Support must preserve lifecycle state, decision owner, correlation ID, exception queue, and reconciliation evidence for lead-to-order commercial capture, order-to-activate pre-checks, partner-to-settle commission attribution, and govern-to-comply sales evidence. |
| [Lead RFP Proposal And E-Signature](lead-rfp-proposal-and-e-signature.md) | Manage lead intake, enterprise RFPs, proposals, approvals, legal terms, and e-signature before a quote becomes an order. | TMF699, TMF648, TMF651, TMF667, TMF632 | Lead RFP Proposal And E-Signature must preserve lifecycle state, decision owner, correlation ID, exception queue, and reconciliation evidence for lead-to-order commercial capture, order-to-activate pre-checks, partner-to-settle commission attribution, and govern-to-comply sales evidence. |
| [MACD Device Financing Returns And Commission Feed](macd-device-financing-returns-and-commission-feed.md) | Support move, add, change, disconnect, device financing, trade-in, return cooling-off, and commission attribution as first-class sales journeys. | TMF663, TMF648, TMF622, TMF637, TMF687, TMF699 | MACD Device Financing Returns And Commission Feed must preserve lifecycle state, decision owner, correlation ID, exception queue, and reconciliation evidence for lead-to-order commercial capture, order-to-activate pre-checks, partner-to-settle commission attribution, and govern-to-comply sales evidence. |
| [Pre-Order Operational Checks](pre-order-operational-checks.md) | Perform serviceability, inventory, appointment, credit, fraud, deposit, contract, and delivery checks before cart submission. | TMF679, TMF645, TMF716, TMF646, TMF696, TMF663 | Pre-Order Operational Checks must preserve lifecycle state, decision owner, correlation ID, exception queue, and reconciliation evidence for lead-to-order commercial capture, order-to-activate pre-checks, partner-to-settle commission attribution, and govern-to-comply sales evidence. |
| [Product Offering Qualification](product-offering-qualification.md) | Check sellability by customer, address, site, channel, date, serviceability, capacity, risk, product state, campaign, and regulation. Return qualified products, alternatives, and disqualification reasons. | TMF679, TMF645 | Product Offering Qualification must preserve lifecycle state, decision owner, correlation ID, exception queue, and reconciliation evidence for lead-to-order commercial capture, order-to-activate pre-checks, partner-to-settle commission attribution, and govern-to-comply sales evidence. |
| [Quote Management](quote-management.md) | Create, price, revise, approve, accept, reject, expire, and convert quotes. Support enterprise, multi-site, discount approvals, assumptions, dependencies, and quote terms. | TMF648 | Quote Management must preserve lifecycle state, decision owner, correlation ID, exception queue, and reconciliation evidence for lead-to-order commercial capture, order-to-activate pre-checks, partner-to-settle commission attribution, and govern-to-comply sales evidence. |
| [Recommendation And Guided Selling](recommendation-and-guided-selling.md) | Recommend offers, bundles, upgrades, add-ons, retention actions, and next-best offers using customer, product, usage, campaign, serviceability, inventory, and pricing context. | TMF680 | Recommendation And Guided Selling must preserve lifecycle state, decision owner, correlation ID, exception queue, and reconciliation evidence for lead-to-order commercial capture, order-to-activate pre-checks, partner-to-settle commission attribution, and govern-to-comply sales evidence. |
| [Sales Opportunity](sales-opportunity.md) | Track leads, opportunities, pipeline, activities, stages, forecast, channel, partner source, expected close date, and links to customers, quotes, agreements, and orders. | TMF699 | Sales Opportunity must preserve lifecycle state, decision owner, correlation ID, exception queue, and reconciliation evidence for lead-to-order commercial capture, order-to-activate pre-checks, partner-to-settle commission attribution, and govern-to-comply sales evidence. |
| [Shopping Cart](shopping-cart.md) | Manage cart items, add/change/disconnect actions, configuration, pricing, eligibility, checkout readiness, appointments, dependencies, and conversion to product order. | TMF663 | Shopping Cart must preserve lifecycle state, decision owner, correlation ID, exception queue, and reconciliation evidence for lead-to-order commercial capture, order-to-activate pre-checks, partner-to-settle commission attribution, and govern-to-comply sales evidence. |

## Implementation Guardrails

- Keep app-owned writes inside the app boundary; other apps use APIs, events, governed projections, workflow tasks, or certified data products.
- Preserve the TMF API references already identified in each feature file and label any non-TMF extension API explicitly.
- Validate customer/account authority, product offering eligibility, serviceability, stock, appointment availability, price and discount approval, credit/deposit decision, fraud/KYC hold, contract term, channel/dealer entitlement, and commission attribution before accepting work that affects opportunity/qualification/quote/cart/channel attribution context state.
- Record source channel, actor, tenant/market, related entity references, policy decision, before/after values, correlation ID, and evidence links for every material opportunity/qualification/quote/cart/channel attribution context change.
- Route unresolved customer, catalog, serviceability, risk, billing, order, inventory, field, partner, e-signature, and commission dependencies to visible queues with owner, severity, due date, retry/rollback/compensation path, and customer/revenue/compliance impact.
- Enforce offer disclosure, discount approval, KYC/eIDV, fair credit treatment, PCI avoidance for payment data, e-signature evidence, channel/dealer entitlement, privacy, accessibility, localization, tenant isolation, and data residency in UI, API, event, dashboard, export, and evidence-retrieval paths.

## Definition Of Feature Completion

A feature specification in this folder is implementation-ready only when product, architecture, QA, operations, data, security, and compliance owners can trace the feature from persona decision rights through API/event contracts, negative scenarios, NFRs, observability, evidence retention, and cross-app handoff closure.

## Feature Detail Review Alignment (2026-06-14)

Source: [Suite Feature Detail Review](../../feature-detail-review.md) and [Critical Feature Review Enhancements](../modules-and-features.md#critical-feature-review-enhancements-2026-06-14).

The 2026-06-14 review upgrades this app feature set with required scope: qualification, serviceability and risk gating, guided selling, quote/cart snapshots, approval workflows, and channel or dealer attribution.

Apply this scope when refining the feature specifications in this folder:

- Add or update epics, stories, UI workbenches, APIs, events, app-owned data fields, DDL gaps, test cases, observability, runbooks, and definition-of-done evidence for the review scope.
- Preserve the app data ownership boundary. Cross-app access must use APIs, events, workflow tasks, governed projections, or certified data products rather than direct database sharing.
- If this scope needs technology beyond Angular, Spring Boot, PostgreSQL, and PrimeNG, offer open-source options with pros, cons, and a recommendation before implementation.
