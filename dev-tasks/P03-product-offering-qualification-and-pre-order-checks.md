# Sales, CPQ, And Cart P03 - Product Offering Qualification And Pre Order Checks Development Tasks

Suite: BSS Commercial

App: Sales, CPQ, And Cart

App slug: `sales-cpq-cart`

Implementation repository: `ts-bss-sales-cpq-cart`

Phase: P03 - Product Offering Qualification And Pre Order Checks

Phase file: `P03-product-offering-qualification-and-pre-order-checks.md`

Phase rationale: Build the Product Offering Qualification, Pre-Order Operational Checks capability cluster for Sales, CPQ, And Cart, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work.

Phase exit gate: Sales, CPQ, And Cart can execute the Product Offering Qualification, Pre-Order Operational Checks workflows through UI, API, `sales_cpq_cart` persistence, outbox events, audit evidence, and release tests.

Out of scope for this phase: Runtime bootstrap is in P01; unrelated feature clusters and post-launch operations remain in their own phases.

Source tracker: [development-task-tracker.md](development-task-tracker.md)

Repository strategy: [TelcoSuite Repository Strategy](../../../../repository-strategy.md)

## Phase Coverage

- [Product Offering Qualification](../features/product-offering-qualification.md)
- [Pre-Order Operational Checks](../features/pre-order-operational-checks.md)

## Phase Tasks

### DT-02-sales-cpq-cart-P03-T001: Build Product Offering Qualification API, data model, workflow, and event spine

| Field | Value |
| --- | --- |
| Phase | P03 - Product Offering Qualification And Pre Order Checks |
| Priority | P0 |
| Source evidence | [Product Offering Qualification](../features/product-offering-qualification.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../sales-cpq-cart.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Product Offering Qualification |
| Build area | API/Data/Event/Workflow/Security/Test |
| Target artifact | `backend/src/main/java/com/telcosuite/bsscommercial/salescpqcart/ProductOfferingQualificationController.java`, `sales_cpq_cart.product_offering_qualification`, `contracts/events/ProductOfferingQualificationStateChangedEvent.json`, and `/api/02-bss-commercial/sales-cpq-cart/v1/product-offering-qualification` |
| Dependencies | DT-02-sales-cpq-cart-P01-T013 |
| Outputs | `ProductOfferingQualificationController`, `ProductOfferingQualificationService`, `sales_cpq_cart.product_offering_qualification` migration, `ProductOfferingQualificationStateChangedEvent` outbox schema, OpenAPI operations, unit/contract/migration/event replay tests |
| Missing evidence | No |

#### Implementation Notes

- Implement command and query APIs for `/api/02-bss-commercial/sales-cpq-cart/v1/product-offering-qualification` using TMF622, TMF645, TMF648, TMF651, TMF663, TMF668, TMF678, TMF679, TMF680, TMF699, TMF736, TMF737, TMF738, with create, update, search, detail, lifecycle transition, timeline, evidence, and exception endpoints where the feature lifecycle requires them.
- Persist `Product Offering Qualification` state in `sales_cpq_cart.product_offering_qualification` with tenant, brand/market, lifecycle state, source authority, idempotency key, correlation ID, actor, reason code, audit fields, and `tmf_payload` JSONB.
- Publish `ProductOfferingQualificationStateChangedEvent` through the transactional outbox with changed fields, replay metadata, consumer acknowledgement state, and reconciliation status for workflows: create or update, validate, close.
- Carry source details into code and tests for personas authorized operator and objects product offering qualification; keep cross-app references read-only unless they arrive through governed APIs/events/projections.

#### Acceptance Criteria

1. Given an authorized persona submits `POST /api/02-bss-commercial/sales-cpq-cart/v1/product-offering-qualification`, when required fields and policy checks pass, then the API returns `201` with `$.state`, persists `sales_cpq_cart.product_offering_qualification.id`, and appends `ProductOfferingQualificationStateChangedEvent` to `sales_cpq_cart.event_outbox`.
2. Given a stale, duplicate, or out-of-order request hits `PATCH /api/02-bss-commercial/sales-cpq-cart/v1/product-offering-qualification/{id}`, when optimistic locking or idempotency validation fails, then the API returns `409` with `$.error.code='stale-or-duplicate-command'` and no second event is emitted.
3. Given another app needs `Product Offering Qualification` state, when it requests data, then it receives TMF-aligned API/event/projection output and no direct database access to `sales_cpq_cart.product_offering_qualification` is required.

#### Definition Of Done

- `ProductOfferingQualificationController`, service, repository, DTOs, validation, error model, and migration for `sales_cpq_cart.product_offering_qualification` are committed under `ts-bss-sales-cpq-cart`.
- OpenAPI contract tests, unit tests, Flyway migration tests, event schema tests, and event replay tests cover `/api/02-bss-commercial/sales-cpq-cart/v1/product-offering-qualification`, `sales_cpq_cart.product_offering_qualification`, and `ProductOfferingQualificationStateChangedEvent`.
- `development-task-tracker.md` records command output, source feature link, PR/evidence links, and any blocked downstream consumer.

#### Negative Scenarios

- Unauthorized, cross-tenant, or wrong-purpose requests to `/api/02-bss-commercial/sales-cpq-cart/v1/product-offering-qualification` return `403` and write a denial audit row instead of exposing `Product Offering Qualification` data.
- Missing source authority, stale dependency state, invalid lifecycle transition, or failed policy decision keeps `sales_cpq_cart.product_offering_qualification` in blocked/exception state with owner and due date.
- Downstream outage or consumer rejection queues retry/replay for `ProductOfferingQualificationStateChangedEvent` and prevents silent completion.

#### Edge Cases

- Bulk or project-scale updates to `Product Offering Qualification` use preview, partial-failure reporting, idempotency keys, rollback/repair notes, and async export where needed.
- Historical correction preserves previous `sales_cpq_cart.product_offering_qualification` values, audit reason, source timestamp, actor, and downstream recalculation/replay instructions.
- Multi-tenant, market, residency, localization, and high-volume queue cases include pagination, back-pressure, circuit breaker, and replay controls.

#### Test Expectations

- `mvn test` covers `ProductOfferingQualificationService`, validation, authorization, idempotency, and lifecycle transition rules.
- OpenAPI contract tests call `POST/GET/PATCH /api/02-bss-commercial/sales-cpq-cart/v1/product-offering-qualification` and verify `$.state`, `$.id`, error payloads, and pagination/filter behavior.
- Flyway migration tests verify `sales_cpq_cart.product_offering_qualification` columns and indexes; event replay tests validate `contracts/events/ProductOfferingQualificationStateChangedEvent.json` and `sales_cpq_cart.event_outbox` ordering.

### DT-02-sales-cpq-cart-P03-T002: Build Product Offering Qualification workbench, controls, observability, and release tests

| Field | Value |
| --- | --- |
| Phase | P03 - Product Offering Qualification And Pre Order Checks |
| Priority | P1 |
| Source evidence | [Product Offering Qualification](../features/product-offering-qualification.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../sales-cpq-cart.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Product Offering Qualification |
| Build area | UI/Security/Ops/Test |
| Target artifact | `frontend/src/app/pages/product-offering-qualification/`, `tests/e2e/product-offering-qualification.spec.ts`, Grafana panel `product-offering-qualification`, and `docs/operations-runbook.md#product-offering-qualification` |
| Dependencies | DT-02-sales-cpq-cart-P03-T001 |
| Outputs | Angular workbench, queue/detail/timeline/evidence panels, role-aware guards, accessibility states, E2E tests, dashboard JSON, alert rules, runbook section |
| Missing evidence | No |

#### Implementation Notes

- Create `frontend/src/app/pages/product-offering-qualification/` with search/intake, detail, lifecycle timeline, exception queue, evidence drawer, dependency freshness panel, and allowed-next-action controls for personas authorized operator.
- Wire route guards, tenant/brand/market context, masking, no-permission states, keyboard navigation, PrimeNG table/form patterns, and saved filters using `ts-shared-ui-design-system`.
- Add dashboard metrics and runbook steps for workflows create or update, validate, close, event replay backlog, queue aging, policy denials, consumer lag, and completion quality.

#### Acceptance Criteria

1. Given an authorized persona opens `/app/sales-cpq-cart/product-offering-qualification`, when records exist, then the workbench returns `$.uiState='ready'` and renders `Product Offering Qualification` rows with lifecycle state, owner, freshness, SLA/OLA timer, and action menu.
2. Given the persona lacks permission, when the same route loads, then the UI shows a no-permission state and the backend returns `403` with `$.error.code='access-denied'`.
3. Given replay backlog or queue aging exceeds threshold, when Grafana dashboard `product-offering-qualification` refreshes, then it shows the metric and links to `docs/operations-runbook.md#product-offering-qualification`.

#### Definition Of Done

- `frontend/src/app/pages/product-offering-qualification/` includes route, component, service, state, fixtures, empty/loading/error/no-permission states, and accessibility labels.
- `tests/e2e/product-offering-qualification.spec.ts`, accessibility checks, security tests, dashboard checks, and runbook review pass and are linked from the tracker.
- `development-task-tracker.md` captures screenshots, command output, PR links, dashboard/runbook links, and unresolved blockers.

#### Negative Scenarios

- Do not render `Product Offering Qualification` details across tenant/residency boundaries; masked values stay masked in table, detail, export, timeline, and dashboard paths.
- Do not close UI actions when backend validation, event publication, reconciliation, or required evidence is incomplete.
- Do not hide downstream outage, stale source data, policy denial, or manual override behind a generic success toast.

#### Edge Cases

- Mobile or constrained layouts for `Product Offering Qualification` collapse tables into accessible cards without losing lifecycle, owner, SLA/OLA, or evidence fields.
- Bulk/replay actions require preview, explicit confirmation, partial-failure details, rollback/repair notes, and operator evidence.
- High-volume dashboard and queue views use pagination, saved filters, async export, trace IDs, and back-pressure indicators.

#### Test Expectations

- `npm run lint`, `npm test`, and `tests/e2e/product-offering-qualification.spec.ts` validate route, forms, guards, workbench states, and API integration.
- Accessibility tests cover keyboard navigation, focus order, screen-reader labels, color contrast, density, and responsive layout.
- Operational-readiness tests validate Grafana dashboard JSON, alert rules, event replay panel, runbook links, and release evidence.

### DT-02-sales-cpq-cart-P03-T003: Build Pre-Order Operational Checks API, data model, workflow, and event spine

| Field | Value |
| --- | --- |
| Phase | P03 - Product Offering Qualification And Pre Order Checks |
| Priority | P0 |
| Source evidence | [Pre-Order Operational Checks](../features/pre-order-operational-checks.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../sales-cpq-cart.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Pre-Order Operational Checks |
| Build area | API/Data/Event/Workflow/Security/Test |
| Target artifact | `backend/src/main/java/com/telcosuite/bsscommercial/salescpqcart/PreOrderOperationalChecksController.java`, `sales_cpq_cart.pre_order_operational_checks`, `contracts/events/PreOrderOperationalChecksStateChangedEvent.json`, and `/api/02-bss-commercial/sales-cpq-cart/v1/pre-order-operational-checks` |
| Dependencies | DT-02-sales-cpq-cart-P03-T001 |
| Outputs | `PreOrderOperationalChecksController`, `PreOrderOperationalChecksService`, `sales_cpq_cart.pre_order_operational_checks` migration, `PreOrderOperationalChecksStateChangedEvent` outbox schema, OpenAPI operations, unit/contract/migration/event replay tests |
| Missing evidence | No |

#### Implementation Notes

- Implement command and query APIs for `/api/02-bss-commercial/sales-cpq-cart/v1/pre-order-operational-checks` using TMF622, TMF645, TMF646, TMF648, TMF651, TMF663, TMF668, TMF678, TMF679, TMF680, TMF696, TMF699, TMF716, TMF736, TMF737, TMF738, with create, update, search, detail, lifecycle transition, timeline, evidence, and exception endpoints where the feature lifecycle requires them.
- Persist `Pre-Order Operational Checks` state in `sales_cpq_cart.pre_order_operational_checks` with tenant, brand/market, lifecycle state, source authority, idempotency key, correlation ID, actor, reason code, audit fields, and `tmf_payload` JSONB.
- Publish `PreOrderOperationalChecksStateChangedEvent` through the transactional outbox with changed fields, replay metadata, consumer acknowledgement state, and reconciliation status for workflows: create or update, validate, close.
- Carry source details into code and tests for personas authorized operator and objects pre order operational checks; keep cross-app references read-only unless they arrive through governed APIs/events/projections.

#### Acceptance Criteria

1. Given an authorized persona submits `POST /api/02-bss-commercial/sales-cpq-cart/v1/pre-order-operational-checks`, when required fields and policy checks pass, then the API returns `201` with `$.state`, persists `sales_cpq_cart.pre_order_operational_checks.id`, and appends `PreOrderOperationalChecksStateChangedEvent` to `sales_cpq_cart.event_outbox`.
2. Given a stale, duplicate, or out-of-order request hits `PATCH /api/02-bss-commercial/sales-cpq-cart/v1/pre-order-operational-checks/{id}`, when optimistic locking or idempotency validation fails, then the API returns `409` with `$.error.code='stale-or-duplicate-command'` and no second event is emitted.
3. Given another app needs `Pre-Order Operational Checks` state, when it requests data, then it receives TMF-aligned API/event/projection output and no direct database access to `sales_cpq_cart.pre_order_operational_checks` is required.

#### Definition Of Done

- `PreOrderOperationalChecksController`, service, repository, DTOs, validation, error model, and migration for `sales_cpq_cart.pre_order_operational_checks` are committed under `ts-bss-sales-cpq-cart`.
- OpenAPI contract tests, unit tests, Flyway migration tests, event schema tests, and event replay tests cover `/api/02-bss-commercial/sales-cpq-cart/v1/pre-order-operational-checks`, `sales_cpq_cart.pre_order_operational_checks`, and `PreOrderOperationalChecksStateChangedEvent`.
- `development-task-tracker.md` records command output, source feature link, PR/evidence links, and any blocked downstream consumer.

#### Negative Scenarios

- Unauthorized, cross-tenant, or wrong-purpose requests to `/api/02-bss-commercial/sales-cpq-cart/v1/pre-order-operational-checks` return `403` and write a denial audit row instead of exposing `Pre-Order Operational Checks` data.
- Missing source authority, stale dependency state, invalid lifecycle transition, or failed policy decision keeps `sales_cpq_cart.pre_order_operational_checks` in blocked/exception state with owner and due date.
- Downstream outage or consumer rejection queues retry/replay for `PreOrderOperationalChecksStateChangedEvent` and prevents silent completion.

#### Edge Cases

- Bulk or project-scale updates to `Pre-Order Operational Checks` use preview, partial-failure reporting, idempotency keys, rollback/repair notes, and async export where needed.
- Historical correction preserves previous `sales_cpq_cart.pre_order_operational_checks` values, audit reason, source timestamp, actor, and downstream recalculation/replay instructions.
- Multi-tenant, market, residency, localization, and high-volume queue cases include pagination, back-pressure, circuit breaker, and replay controls.

#### Test Expectations

- `mvn test` covers `PreOrderOperationalChecksService`, validation, authorization, idempotency, and lifecycle transition rules.
- OpenAPI contract tests call `POST/GET/PATCH /api/02-bss-commercial/sales-cpq-cart/v1/pre-order-operational-checks` and verify `$.state`, `$.id`, error payloads, and pagination/filter behavior.
- Flyway migration tests verify `sales_cpq_cart.pre_order_operational_checks` columns and indexes; event replay tests validate `contracts/events/PreOrderOperationalChecksStateChangedEvent.json` and `sales_cpq_cart.event_outbox` ordering.

### DT-02-sales-cpq-cart-P03-T004: Build Pre-Order Operational Checks workbench, controls, observability, and release tests

| Field | Value |
| --- | --- |
| Phase | P03 - Product Offering Qualification And Pre Order Checks |
| Priority | P1 |
| Source evidence | [Pre-Order Operational Checks](../features/pre-order-operational-checks.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../sales-cpq-cart.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Pre-Order Operational Checks |
| Build area | UI/Security/Ops/Test |
| Target artifact | `frontend/src/app/pages/pre-order-operational-checks/`, `tests/e2e/pre-order-operational-checks.spec.ts`, Grafana panel `pre-order-operational-checks`, and `docs/operations-runbook.md#pre-order-operational-checks` |
| Dependencies | DT-02-sales-cpq-cart-P03-T003 |
| Outputs | Angular workbench, queue/detail/timeline/evidence panels, role-aware guards, accessibility states, E2E tests, dashboard JSON, alert rules, runbook section |
| Missing evidence | No |

#### Implementation Notes

- Create `frontend/src/app/pages/pre-order-operational-checks/` with search/intake, detail, lifecycle timeline, exception queue, evidence drawer, dependency freshness panel, and allowed-next-action controls for personas authorized operator.
- Wire route guards, tenant/brand/market context, masking, no-permission states, keyboard navigation, PrimeNG table/form patterns, and saved filters using `ts-shared-ui-design-system`.
- Add dashboard metrics and runbook steps for workflows create or update, validate, close, event replay backlog, queue aging, policy denials, consumer lag, and completion quality.

#### Acceptance Criteria

1. Given an authorized persona opens `/app/sales-cpq-cart/pre-order-operational-checks`, when records exist, then the workbench returns `$.uiState='ready'` and renders `Pre-Order Operational Checks` rows with lifecycle state, owner, freshness, SLA/OLA timer, and action menu.
2. Given the persona lacks permission, when the same route loads, then the UI shows a no-permission state and the backend returns `403` with `$.error.code='access-denied'`.
3. Given replay backlog or queue aging exceeds threshold, when Grafana dashboard `pre-order-operational-checks` refreshes, then it shows the metric and links to `docs/operations-runbook.md#pre-order-operational-checks`.

#### Definition Of Done

- `frontend/src/app/pages/pre-order-operational-checks/` includes route, component, service, state, fixtures, empty/loading/error/no-permission states, and accessibility labels.
- `tests/e2e/pre-order-operational-checks.spec.ts`, accessibility checks, security tests, dashboard checks, and runbook review pass and are linked from the tracker.
- `development-task-tracker.md` captures screenshots, command output, PR links, dashboard/runbook links, and unresolved blockers.

#### Negative Scenarios

- Do not render `Pre-Order Operational Checks` details across tenant/residency boundaries; masked values stay masked in table, detail, export, timeline, and dashboard paths.
- Do not close UI actions when backend validation, event publication, reconciliation, or required evidence is incomplete.
- Do not hide downstream outage, stale source data, policy denial, or manual override behind a generic success toast.

#### Edge Cases

- Mobile or constrained layouts for `Pre-Order Operational Checks` collapse tables into accessible cards without losing lifecycle, owner, SLA/OLA, or evidence fields.
- Bulk/replay actions require preview, explicit confirmation, partial-failure details, rollback/repair notes, and operator evidence.
- High-volume dashboard and queue views use pagination, saved filters, async export, trace IDs, and back-pressure indicators.

#### Test Expectations

- `npm run lint`, `npm test`, and `tests/e2e/pre-order-operational-checks.spec.ts` validate route, forms, guards, workbench states, and API integration.
- Accessibility tests cover keyboard navigation, focus order, screen-reader labels, color contrast, density, and responsive layout.
- Operational-readiness tests validate Grafana dashboard JSON, alert rules, event replay panel, runbook links, and release evidence.

### DT-02-sales-cpq-cart-P03-T005: Prove Product Offering Qualification And Pre Order Checks release gate, replay, and handoff evidence

| Field | Value |
| --- | --- |
| Phase | P03 - Product Offering Qualification And Pre Order Checks |
| Priority | P1 |
| Source evidence | [Product Offering Qualification](../features/product-offering-qualification.md), [Pre-Order Operational Checks](../features/pre-order-operational-checks.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../sales-cpq-cart.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Product Offering Qualification And Pre Order Checks |
| Build area | Test/Ops/Release/Event |
| Target artifact | `tests/release/product-offering-qualification-and-pre-order-checks.spec.ts`, `docs/release-notes/product-offering-qualification-and-pre-order-checks.md`, Grafana dashboard `product-offering-qualification-and-pre-order-checks`, and replay fixtures |
| Dependencies | DT-02-sales-cpq-cart-P03-T002, DT-02-sales-cpq-cart-P03-T004 |
| Outputs | Release-gate test, replay/reconciliation evidence, accessibility/security/performance reports, dashboard/runbook links, support handoff notes |
| Missing evidence | No |

#### Implementation Notes

- Create a release-gate checklist for `product-offering-qualification-and-pre-order-checks` covering Product Offering Qualification, Pre-Order Operational Checks, with happy path, assisted path, negative path, edge cases, event replay, data reconciliation, security, accessibility, performance, and support evidence.
- Record producer and consumer acknowledgements for phase events, reconcile `sales_cpq_cart.event_outbox`, and link replay fixtures and correlation IDs.
- Update `docs/operations-runbook.md`, `docs/release-notes/product-offering-qualification-and-pre-order-checks.md`, and `development-task-tracker.md` with release evidence and unresolved blockers.

#### Acceptance Criteria

1. Given all tasks in `P03-product-offering-qualification-and-pre-order-checks.md` are complete, when `tests/release/product-offering-qualification-and-pre-order-checks.spec.ts` runs, then it returns exit code `0` and links evidence for UI, API, data, event, security, ops, and test gates.
2. Given a consumer rejects an event from `product-offering-qualification-and-pre-order-checks`, when replay is triggered, then the replay fixture preserves `$.correlationId`, `$.eventId`, and consumer acknowledgement state.
3. Given release notes are generated, when support reviews `docs/release-notes/product-offering-qualification-and-pre-order-checks.md`, then open blockers, rollback steps, runbook links, and ownership contacts are present.

#### Definition Of Done

- `tests/release/product-offering-qualification-and-pre-order-checks.spec.ts`, replay fixtures, dashboard/runbook links, and release notes are committed.
- Accessibility, security, contract, migration, event replay, performance, and operational-readiness evidence is linked from the tracker.
- Open blockers have owner, due date, target increment, and rollback or removal criteria.

#### Negative Scenarios

- Do not mark the phase Done if event replay, reconciliation, accessibility, security, or downstream acknowledgement evidence is missing.
- Do not release `product-offering-qualification-and-pre-order-checks` with unresolved cross-app writes, direct schema coupling, or stale source authority assumptions.
- Do not suppress failed release gates; record failures with owner, due date, and target increment.

#### Edge Cases

- Coordinated release gates may require downstream app windows; record scheduling, owner, and fallback route in release notes.
- Historical backfill, replay, bulk update, or migration repair runs must include preview, partial failure report, and rollback evidence.
- High-volume launch periods require dashboard thresholds, alert owners, queue back-pressure, and support escalation paths.

#### Test Expectations

- `tests/release/product-offering-qualification-and-pre-order-checks.spec.ts`, `mvn test`, OpenAPI/event replay tests, Flyway checks, Playwright/Cypress E2E, accessibility, security, and k6/performance gates pass.
- `docker compose config`, clean-checkout smoke, `helm lint`, Kubernetes dry-run, dashboard JSON validation, and runbook link checks pass.
- Tracker evidence links command output, PRs, screenshots, replay payloads, dashboards, release notes, and support handoff notes.
