# Sales, CPQ, And Cart Phase Discovery

## App Identity

| Field | Value |
| --- | --- |
| Suite | BSS Commercial |
| App | Sales, CPQ, And Cart |
| App slug | `sales-cpq-cart` |
| Implementation repo | `ts-bss-sales-cpq-cart` |
| Database | `ts_bss_commercial` |
| Schema | `sales_cpq_cart` |
| APIs | TMF679, TMF645, TMF680, TMF648, TMF663, TMF699, TMF668, TMF651, TMF622, TMF678, TMF736, TMF737, TMF738 |
| Generated date | 2026-06-17 |
| Phase/task signature | 6 phases / P01=14, P02=5, P03=5, P04=5, P05=3, P06=5 |

Phase count decision: 6 phases are evidence-derived from the current app-repo state, P01 runtime bootstrap requirements, and 9 build-ready feature files grouped by lifecycle, UI/API/data/event ownership, integration risk, and release gates.

Repeated skeleton audit: Evidence-derived and accepted for this app. Even when another app shares a phase/task-count signature, this discovery file cites this app's feature files, phase files, current repo state, and split/merge decisions; regenerate and split or merge phases if those inputs change.

## Input Evidence Inventory

| Evidence | Link | Status |
| --- | --- | --- |
| App implementation usage | [../implementation-file-usage.md](../implementation-file-usage.md) | Present |
| App README | [../README.md](../README.md) | Present |
| Modules and features | [../modules-and-features.md](../modules-and-features.md) | Present |
| Personas and journeys | [../personas-and-user-journeys.md](../personas-and-user-journeys.md) | Present |
| Suite data model | [../../data-model.md](../../data-model.md) | Present |
| Suite tech/UI guidance | [../../tech-and-ui-guidance.md](../../tech-and-ui-guidance.md) | Present |
| Suite implementation guide | [../../implementation-file-usage-guide.md](../../implementation-file-usage-guide.md) | Present |
| Repository strategy | [../../../../repository-strategy.md](../../../../repository-strategy.md) | Present |
| Feature: Channel, Dealer, And Commission Support | [../features/channel-dealer-and-commission-support.md](../features/channel-dealer-and-commission-support.md) | Present |
| Feature: Lead RFP Proposal And E-Signature | [../features/lead-rfp-proposal-and-e-signature.md](../features/lead-rfp-proposal-and-e-signature.md) | Present |
| Feature: MACD Device Financing Returns And Commission Feed | [../features/macd-device-financing-returns-and-commission-feed.md](../features/macd-device-financing-returns-and-commission-feed.md) | Present |
| Feature: Pre-Order Operational Checks | [../features/pre-order-operational-checks.md](../features/pre-order-operational-checks.md) | Present |
| Feature: Product Offering Qualification | [../features/product-offering-qualification.md](../features/product-offering-qualification.md) | Present |
| Feature: Quote Management | [../features/quote-management.md](../features/quote-management.md) | Present |
| Feature: Recommendation And Guided Selling | [../features/recommendation-and-guided-selling.md](../features/recommendation-and-guided-selling.md) | Present |
| Feature: Sales Opportunity | [../features/sales-opportunity.md](../features/sales-opportunity.md) | Present |
| Feature: Shopping Cart | [../features/shopping-cart.md](../features/shopping-cart.md) | Present |

## App Repository Current State Inventory

| Marker | Value |
| --- | --- |
| Repo exists | Yes |
| Runnable frontend: | No |
| Runnable backend: | No |
| App-specific migrations: | Yes |
| OpenAPI contract | Yes |
| Event contracts | Yes |
| Deployment skeleton | Yes |
| CI workflow | No |
| Current implementation conclusion: | Keep the zero-to-one foundation explicit until runnable frontend, backend, migrations, contracts, CI, deployment, and proof-slice evidence are all present in `ts-bss-sales-cpq-cart`. |

## Feature/Module Cluster Analysis

| Feature | Feature ID | Source detail carried into tasks | Implementing task IDs | Phase |
| --- | --- | --- | --- | --- |
| [Channel, Dealer, And Commission Support](../features/channel-dealer-and-commission-support.md) | F-sales-cpq-cart-001 |  | DT-02-sales-cpq-cart-P06-T001, DT-02-sales-cpq-cart-P06-T002, DT-02-sales-cpq-cart-P06-T005 | P06 - Channel Dealer Commission And Macd Handoff |
| [Lead RFP Proposal And E-Signature](../features/lead-rfp-proposal-and-e-signature.md) | F-sales-cpq-cart-001 |  | DT-02-sales-cpq-cart-P02-T003, DT-02-sales-cpq-cart-P02-T004, DT-02-sales-cpq-cart-P02-T005 | P02 - Lead Opportunity And Rfp Capture |
| [MACD Device Financing Returns And Commission Feed](../features/macd-device-financing-returns-and-commission-feed.md) | F-sales-cpq-cart-001 |  | DT-02-sales-cpq-cart-P06-T003, DT-02-sales-cpq-cart-P06-T004, DT-02-sales-cpq-cart-P06-T005 | P06 - Channel Dealer Commission And Macd Handoff |
| [Pre-Order Operational Checks](../features/pre-order-operational-checks.md) | F-sales-cpq-cart-001 |  | DT-02-sales-cpq-cart-P03-T003, DT-02-sales-cpq-cart-P03-T004, DT-02-sales-cpq-cart-P03-T005 | P03 - Product Offering Qualification And Pre Order Checks |
| [Product Offering Qualification](../features/product-offering-qualification.md) | F-sales-cpq-cart-001 |  | DT-02-sales-cpq-cart-P03-T001, DT-02-sales-cpq-cart-P03-T002, DT-02-sales-cpq-cart-P03-T005 | P03 - Product Offering Qualification And Pre Order Checks |
| [Quote Management](../features/quote-management.md) | F-sales-cpq-cart-001 |  | DT-02-sales-cpq-cart-P04-T001, DT-02-sales-cpq-cart-P04-T002, DT-02-sales-cpq-cart-P04-T005 | P04 - Quote Lifecycle Cart And Checkout |
| [Recommendation And Guided Selling](../features/recommendation-and-guided-selling.md) | F-sales-cpq-cart-001 |  | DT-02-sales-cpq-cart-P05-T001, DT-02-sales-cpq-cart-P05-T002, DT-02-sales-cpq-cart-P05-T003 | P05 - Recommendation And Guided Selling |
| [Sales Opportunity](../features/sales-opportunity.md) | F-sales-cpq-cart-001 |  | DT-02-sales-cpq-cart-P02-T001, DT-02-sales-cpq-cart-P02-T002, DT-02-sales-cpq-cart-P02-T005 | P02 - Lead Opportunity And Rfp Capture |
| [Shopping Cart](../features/shopping-cart.md) | F-sales-cpq-cart-001 |  | DT-02-sales-cpq-cart-P04-T003, DT-02-sales-cpq-cart-P04-T004, DT-02-sales-cpq-cart-P04-T005 | P04 - Quote Lifecycle Cart And Checkout |

## Phase Decision Matrix

| Phase file | Task count | Evidence basis | Exit gate |
| --- | --- | --- | --- |
| [P01-from-scratch-app-foundation-and-delivery-runtime.md](P01-from-scratch-app-foundation-and-delivery-runtime.md) | 14 | The planning pack and local repo inspection do not prove a complete runnable implementation for `ts-bss-sales-cpq-cart`; this from-scratch foundation phase creates the app-root runtime, governance, contracts, data, CI, deployment, observability, and proof slice before feature delivery. | A clean checkout of `ts-bss-sales-cpq-cart` can run Angular and Spring Boot, apply `sales_cpq_cart` migrations, validate contracts/events, run Docker Compose and Helm checks, and prove one UI/API/data/event slice. |
| [P02-lead-opportunity-and-rfp-capture.md](P02-lead-opportunity-and-rfp-capture.md) | 5 | Build the Sales Opportunity, Lead RFP Proposal And E-Signature capability cluster for Sales, CPQ, And Cart, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | Sales, CPQ, And Cart can execute the Sales Opportunity, Lead RFP Proposal And E-Signature workflows through UI, API, `sales_cpq_cart` persistence, outbox events, audit evidence, and release tests. |
| [P03-product-offering-qualification-and-pre-order-checks.md](P03-product-offering-qualification-and-pre-order-checks.md) | 5 | Build the Product Offering Qualification, Pre-Order Operational Checks capability cluster for Sales, CPQ, And Cart, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | Sales, CPQ, And Cart can execute the Product Offering Qualification, Pre-Order Operational Checks workflows through UI, API, `sales_cpq_cart` persistence, outbox events, audit evidence, and release tests. |
| [P04-quote-lifecycle-cart-and-checkout.md](P04-quote-lifecycle-cart-and-checkout.md) | 5 | Build the Quote Management, Shopping Cart capability cluster for Sales, CPQ, And Cart, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | Sales, CPQ, And Cart can execute the Quote Management, Shopping Cart workflows through UI, API, `sales_cpq_cart` persistence, outbox events, audit evidence, and release tests. |
| [P05-recommendation-and-guided-selling.md](P05-recommendation-and-guided-selling.md) | 3 | Build the Recommendation And Guided Selling capability cluster for Sales, CPQ, And Cart, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | Sales, CPQ, And Cart can execute the Recommendation And Guided Selling workflows through UI, API, `sales_cpq_cart` persistence, outbox events, audit evidence, and release tests. |
| [P06-channel-dealer-commission-and-macd-handoff.md](P06-channel-dealer-commission-and-macd-handoff.md) | 5 | Build the Channel, Dealer, And Commission Support, MACD Device Financing Returns And Commission Feed capability cluster for Sales, CPQ, And Cart, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | Sales, CPQ, And Cart can execute the Channel, Dealer, And Commission Support, MACD Device Financing Returns And Commission Feed workflows through UI, API, `sales_cpq_cart` persistence, outbox events, audit evidence, and release tests. |

## Split/Merge Decisions

- P01 remains the app-runtime foundation because the local repo inspection does not prove a complete runnable implementation for `ts-bss-sales-cpq-cart`.
- Feature phases are grouped from source `features/*.md` files by lifecycle ownership, UI workbench/API/data/event coupling, security/privacy controls, observability, and release-test needs.
- Every feature file appears in task `Source evidence`, the tracker coverage matrix, and this discovery artifact; tracker-only feature references are not accepted as coverage.
- Generic phase names from older task packs are retired by this refresh and replaced with feature-derived phase names.

## Validator and Regeneration Notes

- Run `python3 telcosuite-skills/skills/tmf-dev-task-planner/scripts/validate_dev_tasks.py --root ts-planning/planning/suite-details/02-bss-commercial/sales-cpq-cart --strict` after refresh.
- Re-run the mirror driver after validation so `ts-bss-sales-cpq-cart/dev-tasks/` remains byte-identical to the planning source.
- If a source feature changes, refresh this app pack and verify phase count, feature coverage, task detail quality, and mirror parity again.
