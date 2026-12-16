# Order-to-Production Control Tower

An independent ERP/MES product concept for a discrete manufacturer. It helps a planner answer: **Can we make this customer order on time, and what could change that?**

**Prototype:** [Open the single-file demo](index.html) · **Status:** interactive concept · **Orders, machines, and readings:** fictional · **Outcomes:** targets, not measured results.

## Product framing

Treat an incoming customer PO as demand for finished goods. The ERP converts it into a production order with an approved route, required quantity, and due time. The control tower then makes a short-horizon plan across qualified machines and shifts, monitors progress and process readings, and surfaces projected delivery risk while the planner can still respond.

Supplier purchase orders remain a separate material-readiness input: a machine plan is not feasible when required material will arrive after the operation needs it.

This is the product's broader second iteration. The earlier [Material Readiness Control Tower](https://github.com/manishsunkapur/product-management-portfolio/blob/main/projects/material-readiness-control-tower/index.html) focused on stock cover and inbound timing; this version carries that signal into customer-order feasibility, finite machine/shift capacity, and delivery-risk decisions.

This concept focuses on one plant, one discrete product family, a 48-hour horizon, a small machine group, and a small set of routes. It is a decision-support slice across finite-capacity scheduling and shop-floor execution, not a replacement for a full APS, MES, ERP, or quality system.

## Why this problem is credible

Current manufacturing products treat these as connected operational needs. Siemens describes order-based, multi-constraint scheduling around resource availability, run speeds, setup/changeover, material usage, operation progression, and order tracking. Infor LN Scheduler+ includes machine, labor, tool, qualified-skill, predecessor-operation, material, calendar, and shift constraints. Oracle's production-line monitoring covers shift capacity, completed output, OEE, downtime, quality, open exceptions, and rescheduling. Oracle also documents process parameters such as temperature and pressure recorded by operators or connected equipment.

These vendor capabilities are evidence that the problem space is established. They do **not** establish market size, prove customer demand for this specific concept, or show that this portfolio prototype has business results.

## Users and decisions

- **Production planner:** decide whether the route can meet the customer due time; choose a qualified machine/shift assignment; assess a recovery option.
- **Shift supervisor:** compare actual good output with plan, inspect machine warnings, and own follow-up.
- **Buyer:** resolve material timing constraints that affect production readiness.
- **Quality lead:** review out-of-range readings, hold affected work when required, and follow the plant's disposition process.

### End-to-end flow

1. Receive a customer PO for a finished product, quantity, priority, and requested date.
2. Create or select the ERP production order and its approved routing.
3. Check each operation against machine capability, shift calendar, remaining capacity, material availability, and sequence dependencies.
4. Assign or split work only where parallel processing is allowed and lot traceability can be maintained.
5. Compare planned output with reported good quantity, downtime, scrap, and operation readings.
6. Project completion against the due time. Explain the cause, affected order/operation, evidence freshness, and next action.
7. Let an authorized planner review and approve a recovery scenario; log the decision and its downstream effect.

## Market-grounded product scope

### MVP for the portfolio demo

- One plant, three customer orders, three operation types, five resources, and two shifts.
- Customer PO to production order to route view.
- Resource eligibility and shift capacity visible next to each assignment.
- A schedule-risk alert for a resource overload, with a planner-approved what-if split across two qualified machines.
- Actual-versus-plan progress and process-parameter watch values with limits, affected order, named owner, and troubleshooting prompt.
- A transparent forecast comparison: projected finish versus customer due time.
- In-memory actions and an activity log; no live integrations or machine controls.

### Defer until discovery and data readiness

- Full finite-scheduling optimization, sequence-dependent setup matrices, labor rosters, tooling constraints, alternate routings, and multi-plant planning.
- Live PLC/IoT ingestion, advanced statistical process control, automated machine stops, or machine-learning predictions.
- Automated customer promise changes, automatic production release, supplier messaging, and automatic quality disposition.
- Broad ERP/MES/WMS/QMS integration and configurable approval policies.

This boundary keeps the prototype focused on planner decisions while showing that the real domain includes more constraints than machine hours alone.

## Risk and forecast behavior

The prototype compares a seeded projected finish with an order's due time. Applying the sample recovery scenario moves 48 pump housings from GRD-01 to GRD-02, provided the route permits the split and both cells are qualified. The projected finish changes from 35 hours to 27 hours against a 30-hour due time. The action changes demo state only; it does not dispatch a real instruction.

A production-grade forecast should use:

- Remaining **good** quantity and recent effective rate by operation/resource.
- Queue, setup/changeover, available capacity, shift calendars, maintenance, and downtime.
- Route precedence, allowed overlap, transfer/batch rules, and downstream capacity.
- Material availability and supplier ETA confidence.
- Quality holds, scrap/rework, and process readings against configured limits.
- Timestamp and source freshness, plus a visible forecast range when data is uncertain.

An order becomes at risk when projected completion is later than the committed due time or its agreed buffer. Alerts should state the trigger, evidence, affected order/operation/quantity, owner, age, and suggested next step. Recommendations remain explainable and planner-controlled. A process warning should not be treated as a quality release or machine-stop command.

## Acceptance examples

**Story — identify a feasible machine assignment**

- Given a routed operation, when the planner opens eligible resources, then only machines with the required capability are offered.
- Given a machine's remaining shift capacity is lower than required run plus setup time, then show the overload and next available capacity window.
- Given an operation is not approved for parallel execution, then the user cannot split its quantity across machines.
- Given a split is allowed, then assigned quantities must add to the production-order quantity and preserve the configured lot/traceability relationship.

**Story — surface delivery risk early**

- Given projected finish is later than the due time, then the order is at risk and shows hours late, the constraining operation/resource, and the inputs used.
- Given an input is stale or missing, then label the forecast as incomplete and show the missing source rather than presenting false precision.
- Given a planner applies an eligible recovery scenario, then recalculate downstream load and projected finish before confirming the scenario.
- Given the planner confirms, then update the demo plan, show before/after impact, and write a timestamped activity entry.

**Story — monitor a process parameter**

- Given a value crosses its warning threshold but remains inside the stop/spec limit, then show a warning and route it to the designated owner.
- Given a value crosses a configured quality limit, then flag the affected work and show the required hold/review path; do not silently release it.
- Given a warning is acknowledged, then retain the signal, owner, and acknowledgement in the activity history.

## Product Owner delivery simulation

This is a hypothetical plan, not a claim that a real team delivered this feature.

| Sprint | Goal | Vertical slice | Review evidence |
|---|---|---|---|
| 1 · Feasible order plan | A planner can see whether a customer order fits its route, machines, and shifts. | Customer PO, production order, routing, capability mapping, shift capacity, material readiness, and initial dispatch. | Walk one order through all operations; show an eligible and ineligible resource, a shift overload, and a material constraint. |
| 2 · Early risk signal | A planner and supervisor can see a delay risk and understand why it changed. | Actual-versus-plan output, seeded downtime and process readings, due-time forecast, alert evidence, and owner. | Show forecast inputs, stale-data behavior, threshold warning, and an out-of-range quality hold path. |
| 3 · Controlled recovery | A planner can review a safe what-if and see downstream impact. | Eligible machine reassignment/split, downstream capacity recalculation, confirmation, and audit trail. | Compare before/after finish and machine load; ensure the order quantity and route remain valid. |

The Product Owner orders the backlog, clarifies decisions and acceptance, and works with users and the team. The Scrum Master supports Scrum effectiveness and team improvement. Developers estimate and choose implementation details. A real employment example should separately evidence actual team-delivery experience.

### Definition of Done for a production increment

- Route and resource constraints reviewed with a planner and supervisor.
- Forecast inputs, source timestamps, and missing data are visible.
- Assignment and split rules preserve quantity, route dependencies, and traceability.
- Alerts distinguish advisory process warnings from quality holds and machine-stop controls.
- Role permissions, audit events, keyboard use, responsive layout, and failure states are reviewed.
- Analytics, support ownership, rollout cohort, rollback/disable path, and post-release review are ready.

## Targets to validate

These are target directions, **not results**. Baselines and event definitions need plant validation.

- Increase the share of customer orders with delivery risk identified before the due date.
- Increase at-risk orders with an approved recovery owner/action before the next bottleneck operation.
- Improve schedule adherence while tracking reschedule churn and downstream overload as guardrails.
- Reduce time from an exception signal to a confirmed owner and diagnosis.
- Track forecast error, stale-input rate, false alerts, scrap/rework, and quality-hold age.

Do not claim a reduction in late orders until the team compares a defined baseline and pilot period and validates changes with operations.

## Product evidence

- [Siemens Opcenter Scheduling](https://www.siemens.com/en-gb/products/opcenter/advanced-planning-scheduling-aps/advanced-scheduling-software/) — order-based multi-constraint scheduling, resource availability, run speeds, material usage, and order progression.
- [Infor LN Scheduler+](https://docs.infor.com/ln/2026.11/en-us/lnolh/plschug/plom002.html) — finite-capacity scheduling constraints including qualified resources, predecessors, materials, calendars, and shifts.
- [Oracle production-line monitoring](https://docs.oracle.com/en/cloud/saas/supply-chain-and-manufacturing/25c/faumf/how-you-monitor-and-manage-your-production-lines.html) — line capacity, completed output, OEE, downtime, exceptions, and rescheduling.
- [Oracle process operational parameters](https://docs.oracle.com/en/cloud/saas/supply-chain-and-manufacturing/26a/faumf/create-and-use-process-operational-parameters-in-work-definitions.html) — temperature/pressure readings recorded by operators or connected equipment and retained with production records.
- [SAP resource orchestration](https://help.sap.com/docs/sap_digital_manufacturing/066baf723b0f40d7bce61590ebcec2ef) — dispatching operations to resources and responding to machine or labor availability events.

## Implementation

`index.html` is a standalone HTML/CSS/vanilla JavaScript demo. It uses fictional in-memory state, no framework, no external library, and no ERP/MES/IoT connection.
