# Material Readiness Control Tower

An independent product concept for a mid-sized automotive component plant. It helps a production planner answer: **What could stop production in the next 48 hours?**

**Prototype:** [Open the single-file demo](index.html) · **Status:** clickable concept · **Data:** fictional · **Outcomes:** targets only, not measured results.

## Why this problem

Inventory quantity alone does not tell a planner whether a work order is in danger. The decision depends on stock cover, supplier timing, and which scheduled orders need the part. The control tower brings those signals together and makes the operational consequence visible.

This is a manufacturing-domain sample for transferable B2B SaaS product work. It shows how to turn inventory, purchasing, and production dependencies into a focused user decision. It is not a representation of any real ERP vendor or plant.

## Users and job to be done

- **Production planner:** identify material constraints and affected work orders before a line is disrupted.
- **Buyer:** see which late or poorly timed inbound orders need follow-up.
- **Inventory controller:** schedule a cycle count and reconcile a variance.

When an upcoming work order may run short, the planner needs to know which part is the constraint, how soon current stock runs out, which order is affected, and who should act next.

## Product decisions and assumptions

1. Lead with work-order and line impact so the user can connect an inventory exception to production.
2. Use a visible 48-hour horizon and order shortages by lowest cover; list count mismatches after shortages.
3. Distinguish **low cover** from **at risk**. A part with low cover is at risk only when there is no open PO or its ETA is later than current cover.
4. Keep actions human-directed. The prototype marks a buyer alert, applies the supplied expedited ETA, or records a count action; it does not contact suppliers or dispatch production.
5. Label the important shortcuts. A real product would use confirmed supplier commitments, scheduled demand, allocations, lot and quality holds, and controlled count posting.

The demo uses fictional Pune Plant 2 powertrain data. Cover is system quantity divided by a flat hourly-use rate. It does not allocate inventory to work orders or model BOM quantities, reservations, production schedule timing, supplier ETA confidence, or quality status. Those are discovery and integration questions, not validated facts.

## MVP scope

**In scope:** a line-level control tower; stock accuracy and exception measures; part inventory and estimated cover; inbound PO promise versus ETA; work-order material impact; guided buyer/count actions; a timestamped activity log; and a resettable demo.

**Later:** allocated and scheduled demand, supplier-confirmed ETA history, lot/quality holds, role permissions, ERP/WMS integration, notification delivery, and analytics instrumentation against a baseline.

## Initial decision snapshot

Under the prototype rules and sample data, the starting view should show:

- 6 of 8 parts with zero count variance: **75% stock accuracy**.
- 3 parts at risk: SB-204, VSR-118, and ECU-9.
- 3 late POs: PO-4471, PO-4502, and PO-4515.
- 3 blocked work orders: WO-1182, WO-1204, and WO-1230.
- All three lines red because each has at least one blocked work order.

These are computed from synthetic seed data, not operational results. Expediting a PO changes the demo ETA immediately. For example, the expedited ETA for PO-4471 becomes 30 hours; SB-204 has 36 hours of cover, so it no longer meets the demo's at-risk rule, although it remains later than the original 24-hour promise.

## Core rules and acceptance criteria

### Epic: make material readiness actionable

**Story 1 — See risk by part**

As a production planner, I want to see stock cover and inbound timing together so that I can identify parts likely to constrain production.

- Given a part's system quantity and hourly use, when the inventory view loads, then cover is shown as `system quantity ÷ hourly use` in hours.
- Given cover below 48 hours and no open PO, when risk is calculated, then the part is at risk.
- Given cover below 48 hours and an open PO with ETA later than cover, when risk is calculated, then the part is at risk.
- Given cover below 48 hours and PO ETA equal to or earlier than cover, when risk is calculated, then the part is not at risk, while its low-cover state remains visible.
- Given cover of exactly 48 hours, when risk is calculated, then the part is not low cover because the threshold is strictly less than 48.

**Story 2 — See production impact**

As a planner, I want each work order and line to reflect its material state so that I can focus on production consequences.

- Given any required part is at risk, when work-order status is calculated, then the order is Blocked.
- Given no required part is at risk but at least one has low cover or a count variance, then the order is At risk; otherwise it is Ready.
- Given any line work order is Blocked, then the line is red. Otherwise, given any line part has low cover or a count variance, then the line is amber; otherwise it is green.
- Given a material exception appears in Needs action now, then its affected blocked work orders are listed; if none are blocked, show the at-risk order or clearly state there is no blocked order.

**Story 3 — Follow up inbound risk**

As a buyer, I want late POs and their next actions visible so that I can prioritize supplier follow-up.

- Given ETA is later than promised hours, when inbound POs load, then show the number of late hours; otherwise show that the PO is within promise.
- When I choose Expedite PO, then the displayed ETA changes to the supplied expedited ETA, dependent risk and line measures recalculate, and a timestamped log entry is added.
- When I choose Alert buyer, then the PO is marked as alerted, the action is no longer offered, and a timestamped log entry is added. The demo sends no message.

**Story 4 — Reconcile a count mismatch**

As an inventory controller, I want to schedule and post a cycle-count adjustment so that the demo state reflects the corrected on-hand quantity.

- Given nonzero count variance, when I trigger a cycle count, then the count is marked scheduled and the pending variance remains visible.
- Given a count is scheduled, when I post the count, then system quantity changes by the variance, variance becomes zero, dependent cover and statuses recalculate, and the activity log records the adjustment.
- Given variance is zero, then cycle-count and post-count actions are unavailable.

## Product Owner delivery simulation

This is a **hypothetical Scrum plan**, not a claim that a real team delivered the feature. The PO orders work around an independently useful user outcome, clarifies acceptance and decisions, and collaborates with a Scrum Master. The Scrum Team owns estimates and implementation choices.

| Sprint | Sprint goal | Candidate vertical slices | Evidence at review |
|---|---|---|---|
| 1 · Decision clarity | A planner can find a risky part and see its line/work-order impact. | Seeded inventory and cover; risk rule; work-order and line status; Needs action now; inventory filters. | Walk through SB-204, VSR-118, and ECU-9 from part to affected order; verify boundary cases at 48 hours and ETA equal to cover. |
| 2 · Action loop | A buyer or controller can record the next step and see its effect. | PO expedite and buyer alert; cycle-count schedule and post; activity history; reset; keyboard and mobile review. | Demonstrate updated risk after expedite, controlled count sequence, timestamped changes, and responsive/keyboard flows. |

### Working agreements and operating rhythm

- **Before planning:** refine the next stories with a planner, buyer, designer, engineers, and QA; agree on example data, dependencies, and acceptance examples.
- **Sprint planning:** discuss the goal and capacity. The team forecasts a slice; the PO explains priority and scope, while engineers choose the technical approach.
- **Daily Scrum:** the Developers inspect progress toward the goal. The PO follows up on decisions or external dependencies without turning the meeting into an individual status report.
- **If a supplier-data dependency slips:** make the missing confirmation visible, ask the team to assess an alternative, and decide with stakeholders whether to preserve the sprint goal or reorder scope. Do not silently substitute an unconfirmed ETA in production.
- **Sprint review:** demonstrate accepted behavior to representative users; capture feedback as ordered backlog items rather than treating feedback as a commitment to immediate scope.
- **Retrospective:** the Scrum Master facilitates the team's inspection and improvement. Example improvement to test: add a shared boundary-case checklist for cover/ETA rules; inspect its usefulness at the next retrospective.

### Definition of Done for a production increment

- Acceptance criteria and boundary examples pass with domain users.
- Data source, freshness, and calculation are visible and traceable.
- Authorized actions create an audit event and handle failures without losing the user's work.
- Keyboard access, readable status labels, mobile behavior, and supported browsers are reviewed.
- Analytics events and baseline definitions are agreed; no success claim is made before measurement.
- Support, rollout cohort, rollback/disable path, and owner for post-release monitoring are ready.

## Outcomes to validate

These are target directions, **not results**. First establish baselines and confirm event definitions with users:

- Reduce median time from opening the control tower to identifying the constrained part and affected order.
- Increase the share of at-risk work orders with an owner and action before material need time.
- Reduce material-related line stops and the age of unresolved count mismatches.
- Track risk alert precision and the rate of exceptions users dismiss as non-actionable.

For a pilot, pair workflow measures with guardrails: stale-data rate, false-positive rate, count adjustments reversed, unauthorized-action attempts, and supplier ETA changes without confirmation. A reduction in line stops should only be claimed after a defined baseline, comparison window, and operational review.

## Release and discovery next steps

1. Review the risk rule, hourly-use estimate, and work-order interpretation with planners and buyers.
2. Map source-of-truth fields and freshness expectations across ERP, WMS, and supplier confirmations.
3. Validate roles, audit requirements, notification ownership, and count-post approval with IT and plant controls.
4. Pilot with one line and a small planner/buyer cohort; monitor data quality and alert usefulness before expanding.

## Implementation

`index.html` is a single-file HTML/CSS/vanilla JavaScript prototype. It has no frameworks, external libraries, network calls, or persistent browser storage. All interactions update in-memory demo state and reset on refresh.
