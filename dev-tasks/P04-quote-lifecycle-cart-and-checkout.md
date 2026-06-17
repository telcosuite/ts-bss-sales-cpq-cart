# Sales, CPQ, And Cart P04 - Quote Lifecycle Cart And Checkout Development Tasks

Suite: BSS Commercial

App: Sales, CPQ, And Cart

App slug: `sales-cpq-cart`

Implementation repository: `ts-bss-sales-cpq-cart`

Phase: P04 - Quote Lifecycle Cart And Checkout

Phase file: `P04-quote-lifecycle-cart-and-checkout.md`

Phase rationale: Build the Quote Management, Shopping Cart capability cluster for Sales, CPQ, And Cart, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work.

Phase exit gate: Sales, CPQ, And Cart can execute the Quote Management, Shopping Cart workflows through UI, API, `sales_cpq_cart` persistence, outbox events, audit evidence, and release tests.

Out of scope for this phase: Runtime bootstrap is in P01; unrelated feature clusters and post-launch operations remain in their own phases.

Source tracker: [development-task-tracker.md](development-task-tracker.md)

Repository strategy: [TelcoSuite Repository Strategy](../../../../repository-strategy.md)

## Phase Coverage

- [Quote Management](../features/quote-management.md)
- [Shopping Cart](../features/shopping-cart.md)

## Phase Tasks

### DT-02-sales-cpq-cart-P04-T001: Build Quote Management API, data model, workflow, and event spine

| Field | Value |
| --- | --- |
| Phase | P04 - Quote Lifecycle Cart And Checkout |
| Priority | P0 |
| Source evidence | [Quote Management](../features/quote-management.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../sales-cpq-cart.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Quote Management |
| Build area | API/Data/Event/Workflow/Security/Test |
| Target artifact | `backend/src/main/java/com/telcosuite/bsscommercial/salescpqcart/QuoteManagementController.java`, `sales_cpq_cart.quote_management`, `contracts/events/QuoteManagementStateChangedEvent.json`, and `/api/02-bss-commercial/sales-cpq-cart/v1/quote-management` |
| Dependencies | DT-02-sales-cpq-cart-P01-T013 |
| Outputs | `QuoteManagementController`, `QuoteManagementService`, `sales_cpq_cart.quote_management` migration, `QuoteManagementStateChangedEvent` outbox schema, OpenAPI operations, unit/contract/migration/event replay tests |
| Missing evidence | No |

#### Implementation Notes

- Implement command and query APIs for `/api/02-bss-commercial/sales-cpq-cart/v1/quote-management` using TMF622, TMF645, TMF648, TMF651, TMF663, TMF668, TMF678, TMF679, TMF680, TMF699, TMF736, TMF737, TMF738, with create, update, search, detail, lifecycle transition, timeline, evidence, and exception endpoints where the feature lifecycle requires them.
- Persist `Quote Management` state in `sales_cpq_cart.quote_management` with tenant, brand/market, lifecycle state, source authority, idempotency key, correlation ID, actor, reason code, audit fields, and `tmf_payload` JSONB.
- Publish `QuoteManagementStateChangedEvent` through the transactional outbox with changed fields, replay metadata, consumer acknowledgement state, and reconciliation status for workflows: create or update, validate, close.
- Carry source details into code and tests for personas authorized operator and objects quote management; keep cross-app references read-only unless they arrive through governed APIs/events/projections.

#### Acceptance Criteria

1. Given an authorized persona submits `POST /api/02-bss-commercial/sales-cpq-cart/v1/quote-management`, when required fields and policy checks pass, then the API returns `201` with `$.state`, persists `sales_cpq_cart.quote_management.id`, and appends `QuoteManagementStateChangedEvent` to `sales_cpq_cart.event_outbox`.
2. Given a stale, duplicate, or out-of-order request hits `PATCH /api/02-bss-commercial/sales-cpq-cart/v1/quote-management/{id}`, when optimistic locking or idempotency validation fails, then the API returns `409` with `$.error.code='stale-or-duplicate-command'` and no second event is emitted.
3. Given another app needs `Quote Management` state, when it requests data, then it receives TMF-aligned API/event/projection output and no direct database access to `sales_cpq_cart.quote_management` is required.

#### Definition Of Done

- `QuoteManagementController`, service, repository, DTOs, validation, error model, and migration for `sales_cpq_cart.quote_management` are committed under `ts-bss-sales-cpq-cart`.
- OpenAPI contract tests, unit tests, Flyway migration tests, event schema tests, and event replay tests cover `/api/02-bss-commercial/sales-cpq-cart/v1/quote-management`, `sales_cpq_cart.quote_management`, and `QuoteManagementStateChangedEvent`.
- `development-task-tracker.md` records command output, source feature link, PR/evidence links, and any blocked downstream consumer.

#### Negative Scenarios

- Unauthorized, cross-tenant, or wrong-purpose requests to `/api/02-bss-commercial/sales-cpq-cart/v1/quote-management` return `403` and write a denial audit row instead of exposing `Quote Management` data.
- Missing source authority, stale dependency state, invalid lifecycle transition, or failed policy decision keeps `sales_cpq_cart.quote_management` in blocked/exception state with owner and due date.
- Downstream outage or consumer rejection queues retry/replay for `QuoteManagementStateChangedEvent` and prevents silent completion.

#### Edge Cases

- Bulk or project-scale updates to `Quote Management` use preview, partial-failure reporting, idempotency keys, rollback/repair notes, and async export where needed.
- Historical correction preserves previous `sales_cpq_cart.quote_management` values, audit reason, source timestamp, actor, and downstream recalculation/replay instructions.
- Multi-tenant, market, residency, localization, and high-volume queue cases include pagination, back-pressure, circuit breaker, and replay controls.

#### Test Expectations

- `mvn test` covers `QuoteManagementService`, validation, authorization, idempotency, and lifecycle transition rules.
- OpenAPI contract tests call `POST/GET/PATCH /api/02-bss-commercial/sales-cpq-cart/v1/quote-management` and verify `$.state`, `$.id`, error payloads, and pagination/filter behavior.
- Flyway migration tests verify `sales_cpq_cart.quote_management` columns and indexes; event replay tests validate `contracts/events/QuoteManagementStateChangedEvent.json` and `sales_cpq_cart.event_outbox` ordering.

### DT-02-sales-cpq-cart-P04-T002: Build Quote Management workbench, controls, observability, and release tests

| Field | Value |
| --- | --- |
| Phase | P04 - Quote Lifecycle Cart And Checkout |
| Priority | P1 |
| Source evidence | [Quote Management](../features/quote-management.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../sales-cpq-cart.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Quote Management |
| Build area | UI/Security/Ops/Test |
| Target artifact | `frontend/src/app/pages/quote-management/`, `tests/e2e/quote-management.spec.ts`, Grafana panel `quote-management`, and `docs/operations-runbook.md#quote-management` |
| Dependencies | DT-02-sales-cpq-cart-P04-T001 |
| Outputs | Angular workbench, queue/detail/timeline/evidence panels, role-aware guards, accessibility states, E2E tests, dashboard JSON, alert rules, runbook section |
| Missing evidence | No |

#### Implementation Notes

- Create `frontend/src/app/pages/quote-management/` with search/intake, detail, lifecycle timeline, exception queue, evidence drawer, dependency freshness panel, and allowed-next-action controls for personas authorized operator.
- Wire route guards, tenant/brand/market context, masking, no-permission states, keyboard navigation, PrimeNG table/form patterns, and saved filters using `ts-shared-ui-design-system`.
- Add dashboard metrics and runbook steps for workflows create or update, validate, close, event replay backlog, queue aging, policy denials, consumer lag, and completion quality.

#### Acceptance Criteria

1. Given an authorized persona opens `/app/sales-cpq-cart/quote-management`, when records exist, then the workbench returns `$.uiState='ready'` and renders `Quote Management` rows with lifecycle state, owner, freshness, SLA/OLA timer, and action menu.
2. Given the persona lacks permission, when the same route loads, then the UI shows a no-permission state and the backend returns `403` with `$.error.code='access-denied'`.
3. Given replay backlog or queue aging exceeds threshold, when Grafana dashboard `quote-management` refreshes, then it shows the metric and links to `docs/operations-runbook.md#quote-management`.

#### Definition Of Done

- `frontend/src/app/pages/quote-management/` includes route, component, service, state, fixtures, empty/loading/error/no-permission states, and accessibility labels.
- `tests/e2e/quote-management.spec.ts`, accessibility checks, security tests, dashboard checks, and runbook review pass and are linked from the tracker.
- `development-task-tracker.md` captures screenshots, command output, PR links, dashboard/runbook links, and unresolved blockers.

#### Negative Scenarios

- Do not render `Quote Management` details across tenant/residency boundaries; masked values stay masked in table, detail, export, timeline, and dashboard paths.
- Do not close UI actions when backend validation, event publication, reconciliation, or required evidence is incomplete.
- Do not hide downstream outage, stale source data, policy denial, or manual override behind a generic success toast.

#### Edge Cases

- Mobile or constrained layouts for `Quote Management` collapse tables into accessible cards without losing lifecycle, owner, SLA/OLA, or evidence fields.
- Bulk/replay actions require preview, explicit confirmation, partial-failure details, rollback/repair notes, and operator evidence.
- High-volume dashboard and queue views use pagination, saved filters, async export, trace IDs, and back-pressure indicators.

#### Test Expectations

- `npm run lint`, `npm test`, and `tests/e2e/quote-management.spec.ts` validate route, forms, guards, workbench states, and API integration.
- Accessibility tests cover keyboard navigation, focus order, screen-reader labels, color contrast, density, and responsive layout.
- Operational-readiness tests validate Grafana dashboard JSON, alert rules, event replay panel, runbook links, and release evidence.

### DT-02-sales-cpq-cart-P04-T003: Build Shopping Cart API, data model, workflow, and event spine

| Field | Value |
| --- | --- |
| Phase | P04 - Quote Lifecycle Cart And Checkout |
| Priority | P0 |
| Source evidence | [Shopping Cart](../features/shopping-cart.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../sales-cpq-cart.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Shopping Cart |
| Build area | API/Data/Event/Workflow/Security/Test |
| Target artifact | `backend/src/main/java/com/telcosuite/bsscommercial/salescpqcart/ShoppingCartController.java`, `sales_cpq_cart.shopping_cart`, `contracts/events/ShoppingCartStateChangedEvent.json`, and `/api/02-bss-commercial/sales-cpq-cart/v1/shopping-cart` |
| Dependencies | DT-02-sales-cpq-cart-P04-T001 |
| Outputs | `ShoppingCartController`, `ShoppingCartService`, `sales_cpq_cart.shopping_cart` migration, `ShoppingCartStateChangedEvent` outbox schema, OpenAPI operations, unit/contract/migration/event replay tests |
| Missing evidence | No |

#### Implementation Notes

- Implement command and query APIs for `/api/02-bss-commercial/sales-cpq-cart/v1/shopping-cart` using TMF622, TMF645, TMF648, TMF651, TMF663, TMF668, TMF678, TMF679, TMF680, TMF699, TMF736, TMF737, TMF738, with create, update, search, detail, lifecycle transition, timeline, evidence, and exception endpoints where the feature lifecycle requires them.
- Persist `Shopping Cart` state in `sales_cpq_cart.shopping_cart` with tenant, brand/market, lifecycle state, source authority, idempotency key, correlation ID, actor, reason code, audit fields, and `tmf_payload` JSONB.
- Publish `ShoppingCartStateChangedEvent` through the transactional outbox with changed fields, replay metadata, consumer acknowledgement state, and reconciliation status for workflows: create or update, validate, close.
- Carry source details into code and tests for personas authorized operator and objects shopping cart; keep cross-app references read-only unless they arrive through governed APIs/events/projections.

#### Acceptance Criteria

1. Given an authorized persona submits `POST /api/02-bss-commercial/sales-cpq-cart/v1/shopping-cart`, when required fields and policy checks pass, then the API returns `201` with `$.state`, persists `sales_cpq_cart.shopping_cart.id`, and appends `ShoppingCartStateChangedEvent` to `sales_cpq_cart.event_outbox`.
2. Given a stale, duplicate, or out-of-order request hits `PATCH /api/02-bss-commercial/sales-cpq-cart/v1/shopping-cart/{id}`, when optimistic locking or idempotency validation fails, then the API returns `409` with `$.error.code='stale-or-duplicate-command'` and no second event is emitted.
3. Given another app needs `Shopping Cart` state, when it requests data, then it receives TMF-aligned API/event/projection output and no direct database access to `sales_cpq_cart.shopping_cart` is required.

#### Definition Of Done

- `ShoppingCartController`, service, repository, DTOs, validation, error model, and migration for `sales_cpq_cart.shopping_cart` are committed under `ts-bss-sales-cpq-cart`.
- OpenAPI contract tests, unit tests, Flyway migration tests, event schema tests, and event replay tests cover `/api/02-bss-commercial/sales-cpq-cart/v1/shopping-cart`, `sales_cpq_cart.shopping_cart`, and `ShoppingCartStateChangedEvent`.
- `development-task-tracker.md` records command output, source feature link, PR/evidence links, and any blocked downstream consumer.

#### Negative Scenarios

- Unauthorized, cross-tenant, or wrong-purpose requests to `/api/02-bss-commercial/sales-cpq-cart/v1/shopping-cart` return `403` and write a denial audit row instead of exposing `Shopping Cart` data.
- Missing source authority, stale dependency state, invalid lifecycle transition, or failed policy decision keeps `sales_cpq_cart.shopping_cart` in blocked/exception state with owner and due date.
- Downstream outage or consumer rejection queues retry/replay for `ShoppingCartStateChangedEvent` and prevents silent completion.

#### Edge Cases

- Bulk or project-scale updates to `Shopping Cart` use preview, partial-failure reporting, idempotency keys, rollback/repair notes, and async export where needed.
- Historical correction preserves previous `sales_cpq_cart.shopping_cart` values, audit reason, source timestamp, actor, and downstream recalculation/replay instructions.
- Multi-tenant, market, residency, localization, and high-volume queue cases include pagination, back-pressure, circuit breaker, and replay controls.

#### Test Expectations

- `mvn test` covers `ShoppingCartService`, validation, authorization, idempotency, and lifecycle transition rules.
- OpenAPI contract tests call `POST/GET/PATCH /api/02-bss-commercial/sales-cpq-cart/v1/shopping-cart` and verify `$.state`, `$.id`, error payloads, and pagination/filter behavior.
- Flyway migration tests verify `sales_cpq_cart.shopping_cart` columns and indexes; event replay tests validate `contracts/events/ShoppingCartStateChangedEvent.json` and `sales_cpq_cart.event_outbox` ordering.

### DT-02-sales-cpq-cart-P04-T004: Build Shopping Cart workbench, controls, observability, and release tests

| Field | Value |
| --- | --- |
| Phase | P04 - Quote Lifecycle Cart And Checkout |
| Priority | P1 |
| Source evidence | [Shopping Cart](../features/shopping-cart.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../sales-cpq-cart.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Shopping Cart |
| Build area | UI/Security/Ops/Test |
| Target artifact | `frontend/src/app/pages/shopping-cart/`, `tests/e2e/shopping-cart.spec.ts`, Grafana panel `shopping-cart`, and `docs/operations-runbook.md#shopping-cart` |
| Dependencies | DT-02-sales-cpq-cart-P04-T003 |
| Outputs | Angular workbench, queue/detail/timeline/evidence panels, role-aware guards, accessibility states, E2E tests, dashboard JSON, alert rules, runbook section |
| Missing evidence | No |

#### Implementation Notes

- Create `frontend/src/app/pages/shopping-cart/` with search/intake, detail, lifecycle timeline, exception queue, evidence drawer, dependency freshness panel, and allowed-next-action controls for personas authorized operator.
- Wire route guards, tenant/brand/market context, masking, no-permission states, keyboard navigation, PrimeNG table/form patterns, and saved filters using `ts-shared-ui-design-system`.
- Add dashboard metrics and runbook steps for workflows create or update, validate, close, event replay backlog, queue aging, policy denials, consumer lag, and completion quality.

#### Acceptance Criteria

1. Given an authorized persona opens `/app/sales-cpq-cart/shopping-cart`, when records exist, then the workbench returns `$.uiState='ready'` and renders `Shopping Cart` rows with lifecycle state, owner, freshness, SLA/OLA timer, and action menu.
2. Given the persona lacks permission, when the same route loads, then the UI shows a no-permission state and the backend returns `403` with `$.error.code='access-denied'`.
3. Given replay backlog or queue aging exceeds threshold, when Grafana dashboard `shopping-cart` refreshes, then it shows the metric and links to `docs/operations-runbook.md#shopping-cart`.

#### Definition Of Done

- `frontend/src/app/pages/shopping-cart/` includes route, component, service, state, fixtures, empty/loading/error/no-permission states, and accessibility labels.
- `tests/e2e/shopping-cart.spec.ts`, accessibility checks, security tests, dashboard checks, and runbook review pass and are linked from the tracker.
- `development-task-tracker.md` captures screenshots, command output, PR links, dashboard/runbook links, and unresolved blockers.

#### Negative Scenarios

- Do not render `Shopping Cart` details across tenant/residency boundaries; masked values stay masked in table, detail, export, timeline, and dashboard paths.
- Do not close UI actions when backend validation, event publication, reconciliation, or required evidence is incomplete.
- Do not hide downstream outage, stale source data, policy denial, or manual override behind a generic success toast.

#### Edge Cases

- Mobile or constrained layouts for `Shopping Cart` collapse tables into accessible cards without losing lifecycle, owner, SLA/OLA, or evidence fields.
- Bulk/replay actions require preview, explicit confirmation, partial-failure details, rollback/repair notes, and operator evidence.
- High-volume dashboard and queue views use pagination, saved filters, async export, trace IDs, and back-pressure indicators.

#### Test Expectations

- `npm run lint`, `npm test`, and `tests/e2e/shopping-cart.spec.ts` validate route, forms, guards, workbench states, and API integration.
- Accessibility tests cover keyboard navigation, focus order, screen-reader labels, color contrast, density, and responsive layout.
- Operational-readiness tests validate Grafana dashboard JSON, alert rules, event replay panel, runbook links, and release evidence.

### DT-02-sales-cpq-cart-P04-T005: Prove Quote Lifecycle Cart And Checkout release gate, replay, and handoff evidence

| Field | Value |
| --- | --- |
| Phase | P04 - Quote Lifecycle Cart And Checkout |
| Priority | P1 |
| Source evidence | [Quote Management](../features/quote-management.md), [Shopping Cart](../features/shopping-cart.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../sales-cpq-cart.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Quote Lifecycle Cart And Checkout |
| Build area | Test/Ops/Release/Event |
| Target artifact | `tests/release/quote-lifecycle-cart-and-checkout.spec.ts`, `docs/release-notes/quote-lifecycle-cart-and-checkout.md`, Grafana dashboard `quote-lifecycle-cart-and-checkout`, and replay fixtures |
| Dependencies | DT-02-sales-cpq-cart-P04-T002, DT-02-sales-cpq-cart-P04-T004 |
| Outputs | Release-gate test, replay/reconciliation evidence, accessibility/security/performance reports, dashboard/runbook links, support handoff notes |
| Missing evidence | No |

#### Implementation Notes

- Create a release-gate checklist for `quote-lifecycle-cart-and-checkout` covering Quote Management, Shopping Cart, with happy path, assisted path, negative path, edge cases, event replay, data reconciliation, security, accessibility, performance, and support evidence.
- Record producer and consumer acknowledgements for phase events, reconcile `sales_cpq_cart.event_outbox`, and link replay fixtures and correlation IDs.
- Update `docs/operations-runbook.md`, `docs/release-notes/quote-lifecycle-cart-and-checkout.md`, and `development-task-tracker.md` with release evidence and unresolved blockers.

#### Acceptance Criteria

1. Given all tasks in `P04-quote-lifecycle-cart-and-checkout.md` are complete, when `tests/release/quote-lifecycle-cart-and-checkout.spec.ts` runs, then it returns exit code `0` and links evidence for UI, API, data, event, security, ops, and test gates.
2. Given a consumer rejects an event from `quote-lifecycle-cart-and-checkout`, when replay is triggered, then the replay fixture preserves `$.correlationId`, `$.eventId`, and consumer acknowledgement state.
3. Given release notes are generated, when support reviews `docs/release-notes/quote-lifecycle-cart-and-checkout.md`, then open blockers, rollback steps, runbook links, and ownership contacts are present.

#### Definition Of Done

- `tests/release/quote-lifecycle-cart-and-checkout.spec.ts`, replay fixtures, dashboard/runbook links, and release notes are committed.
- Accessibility, security, contract, migration, event replay, performance, and operational-readiness evidence is linked from the tracker.
- Open blockers have owner, due date, target increment, and rollback or removal criteria.

#### Negative Scenarios

- Do not mark the phase Done if event replay, reconciliation, accessibility, security, or downstream acknowledgement evidence is missing.
- Do not release `quote-lifecycle-cart-and-checkout` with unresolved cross-app writes, direct schema coupling, or stale source authority assumptions.
- Do not suppress failed release gates; record failures with owner, due date, and target increment.

#### Edge Cases

- Coordinated release gates may require downstream app windows; record scheduling, owner, and fallback route in release notes.
- Historical backfill, replay, bulk update, or migration repair runs must include preview, partial failure report, and rollback evidence.
- High-volume launch periods require dashboard thresholds, alert owners, queue back-pressure, and support escalation paths.

#### Test Expectations

- `tests/release/quote-lifecycle-cart-and-checkout.spec.ts`, `mvn test`, OpenAPI/event replay tests, Flyway checks, Playwright/Cypress E2E, accessibility, security, and k6/performance gates pass.
- `docker compose config`, clean-checkout smoke, `helm lint`, Kubernetes dry-run, dashboard JSON validation, and runbook link checks pass.
- Tracker evidence links command output, PRs, screenshots, replay payloads, dashboards, release notes, and support handoff notes.
