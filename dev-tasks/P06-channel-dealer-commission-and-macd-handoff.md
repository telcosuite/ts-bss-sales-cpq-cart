# Sales, CPQ, And Cart P06 - Channel Dealer Commission And Macd Handoff Development Tasks

Suite: BSS Commercial

App: Sales, CPQ, And Cart

App slug: `sales-cpq-cart`

Implementation repository: `ts-bss-sales-cpq-cart`

Phase: P06 - Channel Dealer Commission And Macd Handoff

Phase file: `P06-channel-dealer-commission-and-macd-handoff.md`

Phase rationale: Build the Channel, Dealer, And Commission Support, MACD Device Financing Returns And Commission Feed capability cluster for Sales, CPQ, And Cart, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work.

Phase exit gate: Sales, CPQ, And Cart can execute the Channel, Dealer, And Commission Support, MACD Device Financing Returns And Commission Feed workflows through UI, API, `sales_cpq_cart` persistence, outbox events, audit evidence, and release tests.

Out of scope for this phase: Runtime bootstrap is in P01; unrelated feature clusters and post-launch operations remain in their own phases.

Source tracker: [development-task-tracker.md](development-task-tracker.md)

Repository strategy: [TelcoSuite Repository Strategy](../../../../repository-strategy.md)

## Phase Coverage

- [Channel, Dealer, And Commission Support](../features/channel-dealer-and-commission-support.md)
- [MACD Device Financing Returns And Commission Feed](../features/macd-device-financing-returns-and-commission-feed.md)

## Phase Tasks

### DT-02-sales-cpq-cart-P06-T001: Build Channel, Dealer, And Commission Support API, data model, workflow, and event spine

| Field | Value |
| --- | --- |
| Phase | P06 - Channel Dealer Commission And Macd Handoff |
| Priority | P0 |
| Source evidence | [Channel, Dealer, And Commission Support](../features/channel-dealer-and-commission-support.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../sales-cpq-cart.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Channel, Dealer, And Commission Support |
| Build area | API/Data/Event/Workflow/Security/Test |
| Target artifact | `backend/src/main/java/com/telcosuite/bsscommercial/salescpqcart/ChannelDealerAndCommissionSupportController.java`, `sales_cpq_cart.channel_dealer_and_commission_support`, `contracts/events/ChannelDealerAndCommissionSupportStateChangedEvent.json`, and `/api/02-bss-commercial/sales-cpq-cart/v1/channel-dealer-and-commission-support` |
| Dependencies | DT-02-sales-cpq-cart-P01-T013 |
| Outputs | `ChannelDealerAndCommissionSupportController`, `ChannelDealerAndCommissionSupportService`, `sales_cpq_cart.channel_dealer_and_commission_support` migration, `ChannelDealerAndCommissionSupportStateChangedEvent` outbox schema, OpenAPI operations, unit/contract/migration/event replay tests |
| Missing evidence | No |

#### Implementation Notes

- Implement command and query APIs for `/api/02-bss-commercial/sales-cpq-cart/v1/channel-dealer-and-commission-support` using TMF622, TMF645, TMF648, TMF651, TMF663, TMF668, TMF678, TMF679, TMF680, TMF699, TMF736, TMF737, TMF738, with create, update, search, detail, lifecycle transition, timeline, evidence, and exception endpoints where the feature lifecycle requires them.
- Persist `Channel, Dealer, And Commission Support` state in `sales_cpq_cart.channel_dealer_and_commission_support` with tenant, brand/market, lifecycle state, source authority, idempotency key, correlation ID, actor, reason code, audit fields, and `tmf_payload` JSONB.
- Publish `ChannelDealerAndCommissionSupportStateChangedEvent` through the transactional outbox with changed fields, replay metadata, consumer acknowledgement state, and reconciliation status for workflows: create or update, validate, close.
- Carry source details into code and tests for personas authorized operator and objects channel dealer and commission support; keep cross-app references read-only unless they arrive through governed APIs/events/projections.

#### Acceptance Criteria

1. Given an authorized persona submits `POST /api/02-bss-commercial/sales-cpq-cart/v1/channel-dealer-and-commission-support`, when required fields and policy checks pass, then the API returns `201` with `$.state`, persists `sales_cpq_cart.channel_dealer_and_commission_support.id`, and appends `ChannelDealerAndCommissionSupportStateChangedEvent` to `sales_cpq_cart.event_outbox`.
2. Given a stale, duplicate, or out-of-order request hits `PATCH /api/02-bss-commercial/sales-cpq-cart/v1/channel-dealer-and-commission-support/{id}`, when optimistic locking or idempotency validation fails, then the API returns `409` with `$.error.code='stale-or-duplicate-command'` and no second event is emitted.
3. Given another app needs `Channel, Dealer, And Commission Support` state, when it requests data, then it receives TMF-aligned API/event/projection output and no direct database access to `sales_cpq_cart.channel_dealer_and_commission_support` is required.

#### Definition Of Done

- `ChannelDealerAndCommissionSupportController`, service, repository, DTOs, validation, error model, and migration for `sales_cpq_cart.channel_dealer_and_commission_support` are committed under `ts-bss-sales-cpq-cart`.
- OpenAPI contract tests, unit tests, Flyway migration tests, event schema tests, and event replay tests cover `/api/02-bss-commercial/sales-cpq-cart/v1/channel-dealer-and-commission-support`, `sales_cpq_cart.channel_dealer_and_commission_support`, and `ChannelDealerAndCommissionSupportStateChangedEvent`.
- `development-task-tracker.md` records command output, source feature link, PR/evidence links, and any blocked downstream consumer.

#### Negative Scenarios

- Unauthorized, cross-tenant, or wrong-purpose requests to `/api/02-bss-commercial/sales-cpq-cart/v1/channel-dealer-and-commission-support` return `403` and write a denial audit row instead of exposing `Channel, Dealer, And Commission Support` data.
- Missing source authority, stale dependency state, invalid lifecycle transition, or failed policy decision keeps `sales_cpq_cart.channel_dealer_and_commission_support` in blocked/exception state with owner and due date.
- Downstream outage or consumer rejection queues retry/replay for `ChannelDealerAndCommissionSupportStateChangedEvent` and prevents silent completion.

#### Edge Cases

- Bulk or project-scale updates to `Channel, Dealer, And Commission Support` use preview, partial-failure reporting, idempotency keys, rollback/repair notes, and async export where needed.
- Historical correction preserves previous `sales_cpq_cart.channel_dealer_and_commission_support` values, audit reason, source timestamp, actor, and downstream recalculation/replay instructions.
- Multi-tenant, market, residency, localization, and high-volume queue cases include pagination, back-pressure, circuit breaker, and replay controls.

#### Test Expectations

- `mvn test` covers `ChannelDealerAndCommissionSupportService`, validation, authorization, idempotency, and lifecycle transition rules.
- OpenAPI contract tests call `POST/GET/PATCH /api/02-bss-commercial/sales-cpq-cart/v1/channel-dealer-and-commission-support` and verify `$.state`, `$.id`, error payloads, and pagination/filter behavior.
- Flyway migration tests verify `sales_cpq_cart.channel_dealer_and_commission_support` columns and indexes; event replay tests validate `contracts/events/ChannelDealerAndCommissionSupportStateChangedEvent.json` and `sales_cpq_cart.event_outbox` ordering.

### DT-02-sales-cpq-cart-P06-T002: Build Channel, Dealer, And Commission Support workbench, controls, observability, and release tests

| Field | Value |
| --- | --- |
| Phase | P06 - Channel Dealer Commission And Macd Handoff |
| Priority | P1 |
| Source evidence | [Channel, Dealer, And Commission Support](../features/channel-dealer-and-commission-support.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../sales-cpq-cart.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Channel, Dealer, And Commission Support |
| Build area | UI/Security/Ops/Test |
| Target artifact | `frontend/src/app/pages/channel-dealer-and-commission-support/`, `tests/e2e/channel-dealer-and-commission-support.spec.ts`, Grafana panel `channel-dealer-and-commission-support`, and `docs/operations-runbook.md#channel-dealer-and-commission-support` |
| Dependencies | DT-02-sales-cpq-cart-P06-T001 |
| Outputs | Angular workbench, queue/detail/timeline/evidence panels, role-aware guards, accessibility states, E2E tests, dashboard JSON, alert rules, runbook section |
| Missing evidence | No |

#### Implementation Notes

- Create `frontend/src/app/pages/channel-dealer-and-commission-support/` with search/intake, detail, lifecycle timeline, exception queue, evidence drawer, dependency freshness panel, and allowed-next-action controls for personas authorized operator.
- Wire route guards, tenant/brand/market context, masking, no-permission states, keyboard navigation, PrimeNG table/form patterns, and saved filters using `ts-shared-ui-design-system`.
- Add dashboard metrics and runbook steps for workflows create or update, validate, close, event replay backlog, queue aging, policy denials, consumer lag, and completion quality.

#### Acceptance Criteria

1. Given an authorized persona opens `/app/sales-cpq-cart/channel-dealer-and-commission-support`, when records exist, then the workbench returns `$.uiState='ready'` and renders `Channel, Dealer, And Commission Support` rows with lifecycle state, owner, freshness, SLA/OLA timer, and action menu.
2. Given the persona lacks permission, when the same route loads, then the UI shows a no-permission state and the backend returns `403` with `$.error.code='access-denied'`.
3. Given replay backlog or queue aging exceeds threshold, when Grafana dashboard `channel-dealer-and-commission-support` refreshes, then it shows the metric and links to `docs/operations-runbook.md#channel-dealer-and-commission-support`.

#### Definition Of Done

- `frontend/src/app/pages/channel-dealer-and-commission-support/` includes route, component, service, state, fixtures, empty/loading/error/no-permission states, and accessibility labels.
- `tests/e2e/channel-dealer-and-commission-support.spec.ts`, accessibility checks, security tests, dashboard checks, and runbook review pass and are linked from the tracker.
- `development-task-tracker.md` captures screenshots, command output, PR links, dashboard/runbook links, and unresolved blockers.

#### Negative Scenarios

- Do not render `Channel, Dealer, And Commission Support` details across tenant/residency boundaries; masked values stay masked in table, detail, export, timeline, and dashboard paths.
- Do not close UI actions when backend validation, event publication, reconciliation, or required evidence is incomplete.
- Do not hide downstream outage, stale source data, policy denial, or manual override behind a generic success toast.

#### Edge Cases

- Mobile or constrained layouts for `Channel, Dealer, And Commission Support` collapse tables into accessible cards without losing lifecycle, owner, SLA/OLA, or evidence fields.
- Bulk/replay actions require preview, explicit confirmation, partial-failure details, rollback/repair notes, and operator evidence.
- High-volume dashboard and queue views use pagination, saved filters, async export, trace IDs, and back-pressure indicators.

#### Test Expectations

- `npm run lint`, `npm test`, and `tests/e2e/channel-dealer-and-commission-support.spec.ts` validate route, forms, guards, workbench states, and API integration.
- Accessibility tests cover keyboard navigation, focus order, screen-reader labels, color contrast, density, and responsive layout.
- Operational-readiness tests validate Grafana dashboard JSON, alert rules, event replay panel, runbook links, and release evidence.

### DT-02-sales-cpq-cart-P06-T003: Build MACD Device Financing Returns And Commission Feed API, data model, workflow, and event spine

| Field | Value |
| --- | --- |
| Phase | P06 - Channel Dealer Commission And Macd Handoff |
| Priority | P0 |
| Source evidence | [MACD Device Financing Returns And Commission Feed](../features/macd-device-financing-returns-and-commission-feed.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../sales-cpq-cart.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | MACD Device Financing Returns And Commission Feed |
| Build area | API/Data/Event/Workflow/Security/Test |
| Target artifact | `backend/src/main/java/com/telcosuite/bsscommercial/salescpqcart/MacdDeviceFinancingReturnsAndCommissionFeedController.java`, `sales_cpq_cart.macd_device_financing_returns_and_commission_feed`, `contracts/events/MacdDeviceFinancingReturnsAndCommissionFeedStateChangedEvent.json`, and `/api/02-bss-commercial/sales-cpq-cart/v1/macd-device-financing-returns-and-commission-feed` |
| Dependencies | DT-02-sales-cpq-cart-P06-T001 |
| Outputs | `MacdDeviceFinancingReturnsAndCommissionFeedController`, `MacdDeviceFinancingReturnsAndCommissionFeedService`, `sales_cpq_cart.macd_device_financing_returns_and_commission_feed` migration, `MacdDeviceFinancingReturnsAndCommissionFeedStateChangedEvent` outbox schema, OpenAPI operations, unit/contract/migration/event replay tests |
| Missing evidence | No |

#### Implementation Notes

- Implement command and query APIs for `/api/02-bss-commercial/sales-cpq-cart/v1/macd-device-financing-returns-and-commission-feed` using TMF622, TMF637, TMF645, TMF648, TMF651, TMF663, TMF668, TMF678, TMF679, TMF680, TMF687, TMF699, TMF736, TMF737, TMF738, with create, update, search, detail, lifecycle transition, timeline, evidence, and exception endpoints where the feature lifecycle requires them.
- Persist `MACD Device Financing Returns And Commission Feed` state in `sales_cpq_cart.macd_device_financing_returns_and_commission_feed` with tenant, brand/market, lifecycle state, source authority, idempotency key, correlation ID, actor, reason code, audit fields, and `tmf_payload` JSONB.
- Publish `MacdDeviceFinancingReturnsAndCommissionFeedStateChangedEvent` through the transactional outbox with changed fields, replay metadata, consumer acknowledgement state, and reconciliation status for workflows: create or update, validate, close.
- Carry source details into code and tests for personas authorized operator and objects macd device financing returns and commission feed; keep cross-app references read-only unless they arrive through governed APIs/events/projections.

#### Acceptance Criteria

1. Given an authorized persona submits `POST /api/02-bss-commercial/sales-cpq-cart/v1/macd-device-financing-returns-and-commission-feed`, when required fields and policy checks pass, then the API returns `201` with `$.state`, persists `sales_cpq_cart.macd_device_financing_returns_and_commission_feed.id`, and appends `MacdDeviceFinancingReturnsAndCommissionFeedStateChangedEvent` to `sales_cpq_cart.event_outbox`.
2. Given a stale, duplicate, or out-of-order request hits `PATCH /api/02-bss-commercial/sales-cpq-cart/v1/macd-device-financing-returns-and-commission-feed/{id}`, when optimistic locking or idempotency validation fails, then the API returns `409` with `$.error.code='stale-or-duplicate-command'` and no second event is emitted.
3. Given another app needs `MACD Device Financing Returns And Commission Feed` state, when it requests data, then it receives TMF-aligned API/event/projection output and no direct database access to `sales_cpq_cart.macd_device_financing_returns_and_commission_feed` is required.

#### Definition Of Done

- `MacdDeviceFinancingReturnsAndCommissionFeedController`, service, repository, DTOs, validation, error model, and migration for `sales_cpq_cart.macd_device_financing_returns_and_commission_feed` are committed under `ts-bss-sales-cpq-cart`.
- OpenAPI contract tests, unit tests, Flyway migration tests, event schema tests, and event replay tests cover `/api/02-bss-commercial/sales-cpq-cart/v1/macd-device-financing-returns-and-commission-feed`, `sales_cpq_cart.macd_device_financing_returns_and_commission_feed`, and `MacdDeviceFinancingReturnsAndCommissionFeedStateChangedEvent`.
- `development-task-tracker.md` records command output, source feature link, PR/evidence links, and any blocked downstream consumer.

#### Negative Scenarios

- Unauthorized, cross-tenant, or wrong-purpose requests to `/api/02-bss-commercial/sales-cpq-cart/v1/macd-device-financing-returns-and-commission-feed` return `403` and write a denial audit row instead of exposing `MACD Device Financing Returns And Commission Feed` data.
- Missing source authority, stale dependency state, invalid lifecycle transition, or failed policy decision keeps `sales_cpq_cart.macd_device_financing_returns_and_commission_feed` in blocked/exception state with owner and due date.
- Downstream outage or consumer rejection queues retry/replay for `MacdDeviceFinancingReturnsAndCommissionFeedStateChangedEvent` and prevents silent completion.

#### Edge Cases

- Bulk or project-scale updates to `MACD Device Financing Returns And Commission Feed` use preview, partial-failure reporting, idempotency keys, rollback/repair notes, and async export where needed.
- Historical correction preserves previous `sales_cpq_cart.macd_device_financing_returns_and_commission_feed` values, audit reason, source timestamp, actor, and downstream recalculation/replay instructions.
- Multi-tenant, market, residency, localization, and high-volume queue cases include pagination, back-pressure, circuit breaker, and replay controls.

#### Test Expectations

- `mvn test` covers `MacdDeviceFinancingReturnsAndCommissionFeedService`, validation, authorization, idempotency, and lifecycle transition rules.
- OpenAPI contract tests call `POST/GET/PATCH /api/02-bss-commercial/sales-cpq-cart/v1/macd-device-financing-returns-and-commission-feed` and verify `$.state`, `$.id`, error payloads, and pagination/filter behavior.
- Flyway migration tests verify `sales_cpq_cart.macd_device_financing_returns_and_commission_feed` columns and indexes; event replay tests validate `contracts/events/MacdDeviceFinancingReturnsAndCommissionFeedStateChangedEvent.json` and `sales_cpq_cart.event_outbox` ordering.

### DT-02-sales-cpq-cart-P06-T004: Build MACD Device Financing Returns And Commission Feed workbench, controls, observability, and release tests

| Field | Value |
| --- | --- |
| Phase | P06 - Channel Dealer Commission And Macd Handoff |
| Priority | P1 |
| Source evidence | [MACD Device Financing Returns And Commission Feed](../features/macd-device-financing-returns-and-commission-feed.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../sales-cpq-cart.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | MACD Device Financing Returns And Commission Feed |
| Build area | UI/Security/Ops/Test |
| Target artifact | `frontend/src/app/pages/macd-device-financing-returns-and-commission-feed/`, `tests/e2e/macd-device-financing-returns-and-commission-feed.spec.ts`, Grafana panel `macd-device-financing-returns-and-commission-feed`, and `docs/operations-runbook.md#macd-device-financing-returns-and-commission-feed` |
| Dependencies | DT-02-sales-cpq-cart-P06-T003 |
| Outputs | Angular workbench, queue/detail/timeline/evidence panels, role-aware guards, accessibility states, E2E tests, dashboard JSON, alert rules, runbook section |
| Missing evidence | No |

#### Implementation Notes

- Create `frontend/src/app/pages/macd-device-financing-returns-and-commission-feed/` with search/intake, detail, lifecycle timeline, exception queue, evidence drawer, dependency freshness panel, and allowed-next-action controls for personas authorized operator.
- Wire route guards, tenant/brand/market context, masking, no-permission states, keyboard navigation, PrimeNG table/form patterns, and saved filters using `ts-shared-ui-design-system`.
- Add dashboard metrics and runbook steps for workflows create or update, validate, close, event replay backlog, queue aging, policy denials, consumer lag, and completion quality.

#### Acceptance Criteria

1. Given an authorized persona opens `/app/sales-cpq-cart/macd-device-financing-returns-and-commission-feed`, when records exist, then the workbench returns `$.uiState='ready'` and renders `MACD Device Financing Returns And Commission Feed` rows with lifecycle state, owner, freshness, SLA/OLA timer, and action menu.
2. Given the persona lacks permission, when the same route loads, then the UI shows a no-permission state and the backend returns `403` with `$.error.code='access-denied'`.
3. Given replay backlog or queue aging exceeds threshold, when Grafana dashboard `macd-device-financing-returns-and-commission-feed` refreshes, then it shows the metric and links to `docs/operations-runbook.md#macd-device-financing-returns-and-commission-feed`.

#### Definition Of Done

- `frontend/src/app/pages/macd-device-financing-returns-and-commission-feed/` includes route, component, service, state, fixtures, empty/loading/error/no-permission states, and accessibility labels.
- `tests/e2e/macd-device-financing-returns-and-commission-feed.spec.ts`, accessibility checks, security tests, dashboard checks, and runbook review pass and are linked from the tracker.
- `development-task-tracker.md` captures screenshots, command output, PR links, dashboard/runbook links, and unresolved blockers.

#### Negative Scenarios

- Do not render `MACD Device Financing Returns And Commission Feed` details across tenant/residency boundaries; masked values stay masked in table, detail, export, timeline, and dashboard paths.
- Do not close UI actions when backend validation, event publication, reconciliation, or required evidence is incomplete.
- Do not hide downstream outage, stale source data, policy denial, or manual override behind a generic success toast.

#### Edge Cases

- Mobile or constrained layouts for `MACD Device Financing Returns And Commission Feed` collapse tables into accessible cards without losing lifecycle, owner, SLA/OLA, or evidence fields.
- Bulk/replay actions require preview, explicit confirmation, partial-failure details, rollback/repair notes, and operator evidence.
- High-volume dashboard and queue views use pagination, saved filters, async export, trace IDs, and back-pressure indicators.

#### Test Expectations

- `npm run lint`, `npm test`, and `tests/e2e/macd-device-financing-returns-and-commission-feed.spec.ts` validate route, forms, guards, workbench states, and API integration.
- Accessibility tests cover keyboard navigation, focus order, screen-reader labels, color contrast, density, and responsive layout.
- Operational-readiness tests validate Grafana dashboard JSON, alert rules, event replay panel, runbook links, and release evidence.

### DT-02-sales-cpq-cart-P06-T005: Prove Channel Dealer Commission And Macd Handoff release gate, replay, and handoff evidence

| Field | Value |
| --- | --- |
| Phase | P06 - Channel Dealer Commission And Macd Handoff |
| Priority | P1 |
| Source evidence | [Channel, Dealer, And Commission Support](../features/channel-dealer-and-commission-support.md), [MACD Device Financing Returns And Commission Feed](../features/macd-device-financing-returns-and-commission-feed.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../sales-cpq-cart.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Channel Dealer Commission And Macd Handoff |
| Build area | Test/Ops/Release/Event |
| Target artifact | `tests/release/channel-dealer-commission-and-macd-handoff.spec.ts`, `docs/release-notes/channel-dealer-commission-and-macd-handoff.md`, Grafana dashboard `channel-dealer-commission-and-macd-handoff`, and replay fixtures |
| Dependencies | DT-02-sales-cpq-cart-P06-T002, DT-02-sales-cpq-cart-P06-T004 |
| Outputs | Release-gate test, replay/reconciliation evidence, accessibility/security/performance reports, dashboard/runbook links, support handoff notes |
| Missing evidence | No |

#### Implementation Notes

- Create a release-gate checklist for `channel-dealer-commission-and-macd-handoff` covering Channel, Dealer, And Commission Support, MACD Device Financing Returns And Commission Feed, with happy path, assisted path, negative path, edge cases, event replay, data reconciliation, security, accessibility, performance, and support evidence.
- Record producer and consumer acknowledgements for phase events, reconcile `sales_cpq_cart.event_outbox`, and link replay fixtures and correlation IDs.
- Update `docs/operations-runbook.md`, `docs/release-notes/channel-dealer-commission-and-macd-handoff.md`, and `development-task-tracker.md` with release evidence and unresolved blockers.

#### Acceptance Criteria

1. Given all tasks in `P06-channel-dealer-commission-and-macd-handoff.md` are complete, when `tests/release/channel-dealer-commission-and-macd-handoff.spec.ts` runs, then it returns exit code `0` and links evidence for UI, API, data, event, security, ops, and test gates.
2. Given a consumer rejects an event from `channel-dealer-commission-and-macd-handoff`, when replay is triggered, then the replay fixture preserves `$.correlationId`, `$.eventId`, and consumer acknowledgement state.
3. Given release notes are generated, when support reviews `docs/release-notes/channel-dealer-commission-and-macd-handoff.md`, then open blockers, rollback steps, runbook links, and ownership contacts are present.

#### Definition Of Done

- `tests/release/channel-dealer-commission-and-macd-handoff.spec.ts`, replay fixtures, dashboard/runbook links, and release notes are committed.
- Accessibility, security, contract, migration, event replay, performance, and operational-readiness evidence is linked from the tracker.
- Open blockers have owner, due date, target increment, and rollback or removal criteria.

#### Negative Scenarios

- Do not mark the phase Done if event replay, reconciliation, accessibility, security, or downstream acknowledgement evidence is missing.
- Do not release `channel-dealer-commission-and-macd-handoff` with unresolved cross-app writes, direct schema coupling, or stale source authority assumptions.
- Do not suppress failed release gates; record failures with owner, due date, and target increment.

#### Edge Cases

- Coordinated release gates may require downstream app windows; record scheduling, owner, and fallback route in release notes.
- Historical backfill, replay, bulk update, or migration repair runs must include preview, partial failure report, and rollback evidence.
- High-volume launch periods require dashboard thresholds, alert owners, queue back-pressure, and support escalation paths.

#### Test Expectations

- `tests/release/channel-dealer-commission-and-macd-handoff.spec.ts`, `mvn test`, OpenAPI/event replay tests, Flyway checks, Playwright/Cypress E2E, accessibility, security, and k6/performance gates pass.
- `docker compose config`, clean-checkout smoke, `helm lint`, Kubernetes dry-run, dashboard JSON validation, and runbook link checks pass.
- Tracker evidence links command output, PRs, screenshots, replay payloads, dashboards, release notes, and support handoff notes.
