# Three Manufacturing ERP and SaaS Work Samples, Chosen from Role Evidence

This roadmap selects three portfolio projects for manufacturing ERP and SaaS Product Owner roles. One already exists in the portfolio; the other two are planned concepts. All proposed factory data and outcomes are illustrative, not customer research or measured results.

## Portfolio thesis

Show product ownership across the manufacturing flow from a feasible plan to controlled shop-floor execution. Use the existing Amtech scheduling work as a focused product-vendor case, then use SAP S/4HANA manufacturing and SAP Digital Manufacturing as the anchor ecosystem for the next two projects. The concepts should show transferable product judgment without claiming hands-on experience with every ERP.

## How I arrived at these three

I used four selection checks:

1. **Role evidence:** Look for current or recent manufacturing product-owner and application-owner responsibilities, especially in India.
2. **Real product evidence:** Confirm that the workflow exists in the named company's actual manufacturing product.
3. **Portfolio coverage:** Pick distinct surfaces across scheduling, production planning, and shop-floor execution/integration.
4. **Demonstrability:** Choose scenarios that can be prototyped with fictional data and reviewed through a clear user decision and measurable product outcome.

The strongest direct role signal was Amtech's Bangalore Product Owner II opening, which describes backlog ownership and automated scheduling across labeling and corrugated ERP products. A second role signal was Metso's Application Owner, Production posting for Gurugram, which names SAP S/4HANA Production Planning, embedded PP/DS, Advanced Variant Configuration, and CTO/ETO processes. SAP's product documentation confirms that SAP Digital Manufacturing connects ERP master and transaction data with shop-floor execution and WIP. Together, these signals support a focused portfolio path rather than three unrelated ERP demos.

## Selected top three

### 1. Amtech APB · Downtime Recovery

**Status:** Existing portfolio work sample  
**Target:** Amtech Software and manufacturing SaaS teams working on ERP scheduling or APS.

A packaging-line disruption forces a planner to assess the changed lineup, delivery risk, setup impact, and constraints before acting. The current concept already includes a clickable prototype, product artifacts, and explicit evidence boundaries.

**Why it stays at number one:** It maps directly to the Amtech Product Owner II role and shows backlog, workflow, and manufacturing scheduling judgment. It is not a claim that Amtech APB has a product gap or that Amtech customers validated this concept.

- [Case study](https://manishsunkapur.github.io/amtech-apb/case-study.html)
- [Prototype](https://manishsunkapur.github.io/amtech-apb/prototype/)
- [Project artifacts](https://github.com/manishsunkapur/product-management-portfolio/tree/main/projects/amtech-apb-scheduling)

### 2. Variant-to-Plan · Configure-to-Order Planning

**Status:** Planned  
**Target:** Metso application/product ownership roles; SAP S/4HANA manufacturing and industrial machinery teams.

**Scenario:** A configure-to-order or engineer-to-order machine order needs a valid product configuration, matching BOM and routing, available material, and a feasible production plan. The user checks a configuration, sees the resulting production constraints, compares a small number of schedule options, and approves a plan.

**MVP:** A guided order-to-plan workflow with configurable options, invalid-combination handling, BOM/routing version visibility, material and work-center constraints, finite-capacity alternatives, and an approval history. Keep the SAP terms as a clearly labeled domain mapping; this is a simulation, not an SAP AVC or PP/DS integration.

**Product evidence to show:** A short discovery brief, configuration rules and failure cases, workflow/state model, prioritized backlog, acceptance criteria, a planning-option comparison, and metric definitions.

**Success measures to propose:** Time to resolve a valid configuration, percentage of orders with a feasible planned date, schedule changes after approval, and master-data exceptions. Establish baselines before claiming improvement.

### 3. Shopfloor Loop · SAP Digital Manufacturing Execution and ERP Reconciliation

**Status:** Planned  
**Target:** SAP Digital Manufacturing and adjacent MES/MOM product teams, including Siemens Opcenter and Tulip.

**Scenario:** A released ERP order appears on an operator worklist. The operator starts the job, records material use and good/scrap quantities, and encounters a quality hold or temporary connection loss. The supervisor can see which events are pending, resolve a conflict, and confirm what was posted back to ERP.

**MVP:** One end-to-end work order with operator and supervisor views, material and quality checks, event timestamps, a simulated offline queue, duplicate-safe retry, reconciliation, and an audit trail. Use a documented SAP-style message mapping as a reference; do not imply a live SAP connector.

**Product evidence to show:** The ERP-to-MES event map, operator workflow, exception states, role permissions, acceptance criteria for duplicate/out-of-order/failed events, and a reconciliation dashboard.

**Success measures to propose:** Event delivery and reconciliation rates, duplicate prevention, time from operator confirmation to ERP-visible status, and completion of required quality checks. Treat all demo values as simulated.

## Target-company map

| Target | Best-matched work sample | Evidence basis |
|---|---|---|
| Amtech Software | 1. Downtime Recovery | Current/recent Bangalore Product Owner II role describes automated scheduling for labeling and corrugated ERP products; APB's public product page describes converting scheduling. |
| Metso | 2. Variant-to-Plan | Published Gurugram Application Owner, Production role names SAP S/4HANA PP, embedded PP/DS, AVC, and CTO/ETO work. The posting's end date was 15 December 2026, so treat it as role-shape evidence, not a claim that the vacancy remains open. |
| SAP | 2 and 3 | SAP S/4HANA manufacturing and SAP Digital Manufacturing product and integration documentation. |
| Siemens / Tulip | 3 | Opcenter and Composable MES product documentation covers execution, quality, traceability, and production workflows. These are product-fit targets, not claims about a specific open Product Owner vacancy. |

## Build order

1. Keep Amtech APB as the lead project and maintain its current concept-only evidence boundary.
2. Build Variant-to-Plan as the next case study to show ERP planning and product-configuration decisions.
3. Build Shopfloor Loop after that to show execution, integrations, and resilient exception handling.

For each new concept, publish the problem framing, persona, workflow, MVP scope, trade-offs, backlog and acceptance criteria, clickable demo, and measurement plan. Keep a visible distinction between product facts, assumptions, and simulated results.

## Sources checked on 15 December 2026

- [Amtech Product Owner II role](https://job-boards.greenhouse.io/amtechsoftware/jobs/4381512009)
- [Amtech APB converting scheduling](https://www.amtechsoftware.com/solutions/manufacturing-execution/converting-scheduling/)
- [Metso Application Owner, Production role](https://careers.metso.com/job/Application-Owner%2C-Production/161388-en_US/)
- [SAP Digital Manufacturing](https://www.sap.com/products/scm/digital-manufacturing.html)
- [SAP Digital Manufacturing integration guide](https://help.sap.com/docs/sap-digital-manufacturing/integration-guide/business-integration-with-sap-s-4hana-or-sap-erp)
- [Siemens Opcenter Execution Process](https://www.siemens.com/en-gb/products/opcenter/execution/process/)
- [Tulip Composable MES](https://support.tulip.co/docs/en/composable-mes-overview)
