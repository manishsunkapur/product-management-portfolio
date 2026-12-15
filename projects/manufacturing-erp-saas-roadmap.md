# Three Manufacturing ERP Portfolio Projects Across Core Value Streams

This portfolio is organized around three end-to-end manufacturing ERP value streams: Plan-to-Produce, Procure-to-Pay, and Quote-to-Cash. The Amtech scheduling case already exists; the other two are planned concepts. All proposed data and outcomes are illustrative until validated.

## Portfolio thesis

Show that a Manufacturing Product Owner can understand how commercial demand, material supply, and production execution affect one another. Each project should center on a user decision inside one business process and make the handoffs to adjacent teams visible.

The existing Amtech APB case is a focused production-scheduling work sample. The two planned projects add procurement and customer-order workflows, with SAP S/4HANA as the main ERP reference and comparable product fit across Microsoft Dynamics 365, Oracle, Infor, Epicor, and Acumatica.

## How I arrived at these three

I selected the projects using four checks:

1. **Process coverage:** Use three recognizable end-to-end value streams rather than three unrelated features.
2. **Role fit:** Compare the work with current or recent manufacturing product-owner and application-owner responsibilities.
3. **Product fit:** Verify that the workflow exists in real ERP and manufacturing products.
4. **Portfolio proof:** Make each concept demonstrable through a user journey, exception, decision, acceptance criteria, and outcome measures.

The Amtech Bangalore Product Owner II role describes ownership of automated scheduling for labeling and corrugated ERP products. A published Metso Application Owner, Production role in Gurugram describes SAP S/4HANA production planning, embedded PP/DS, and configuration work. Product documentation from SAP and Microsoft describes procurement from requisition through receipt, invoice verification, and payment, and SAP's Quote-to-Cash material covers sales orders, delivery, billing, and invoicing. Manufacturing product configuration also affects BOMs, routings, production availability, and customer promises.

This is why the portfolio now spans production, supplier purchasing, and customer fulfillment. The common theme is manufacturing ERP product ownership; the project-specific product mappings are stated clearly.

## Selected top three

### 1. Plan-to-Produce · Amtech APB Downtime Recovery

**Status:** Existing portfolio work sample  
**Target fit:** Amtech Software and manufacturing ERP/APS product teams.

A packaging-line disruption forces a planner to assess schedule changes, delivery risk, setup impact, and constraints before acting. The current work sample demonstrates the scheduling decision point inside the broader Plan-to-Produce process.

**Current scope:** The prototype focuses on understanding and deciding on a downtime-driven schedule change. It should not be described as a full production-order lifecycle yet.

**Strong next extension:** Carry the approved recovery into production order dispatch, material readiness, operator progress, and production confirmation. That would show the handoff from schedule planning to shop-floor outcome.

- [Case study](https://manishsunkapur.github.io/amtech-apb/case-study.html)
- [Prototype](https://manishsunkapur.github.io/amtech-apb/prototype/)
- [Project artifacts](https://github.com/manishsunkapur/product-management-portfolio/tree/main/projects/amtech-apb-scheduling)
- [Amtech Senior Product Owner role](https://job-boards.greenhouse.io/amtechsoftware/jobs/4473687009)
- [Amtech Product Owner II role](https://job-boards.greenhouse.io/amtechsoftware/jobs/4381512009)
- [GSK Senior Product Owner (GLAMS), Bengaluru listing](https://gsk.wd5.myworkdayjobs.com/en-US/GSKCareers/job/Senior-Product-Owner--GLAMS-_449116)
- [GSK Senior Product Owner — Mendix, Bengaluru job search result](https://jobs.gsk.com/be/en/search-results?from=40&s=1)

### 2. Procure-to-Pay · Material Shortage to Supplier Settlement

**Status:** Planned  
**Target fit:** SAP S/4HANA Sourcing and Procurement, Microsoft Dynamics 365 Supply Chain Management, Oracle Cloud Procurement, and manufacturing ERP teams at Infor, Epicor, or Acumatica.

**Scenario:** A component shortage threatens a production order. The material planner raises a purchase requisition; the buyer compares suppliers and obtains approval; a purchase order is sent; the supplier confirms or revises the date; receiving records a partial delivery and inspection; Accounts Payable resolves a quantity or price mismatch before payment.

**MVP:** One component and one production order, with a shortage signal, requisition and approval, supplier selection, PO status, promise-date change, partial receipt, quality hold, invoice match, and exception resolution. Show the impact on the production order's material-ready date.

**Product evidence to show:** Buyer and receiver workflows, approval rules, PO and receipt state transitions, an exception backlog, acceptance criteria for partial deliveries and invoice mismatches, and a metric plan.

**Success measures to propose:** Time from requisition to approved PO, supplier promise adherence, shortage resolution before scheduled start, first-pass invoice match, and overdue exceptions. Define baselines before making improvement claims.

### 3. Quote-to-Cash · Configure-to-Order Packaging Promise

**Status:** Planned  
**Target fit:** SAP CPQ and SAP S/4HANA Sales, Microsoft Dynamics 365 product configuration, and manufacturing ERP products such as Epicor and Acumatica.

**Scenario:** A customer requests a custom corrugated or printed packaging order with a delivery date. Sales configures board grade, dimensions, print options, and quantity; the order references the approved artwork revision. The system derives the BOM and routing, estimates price and margin, checks material and capacity availability, and proposes a feasible promise date. After approval, the quote becomes a sales order that flows to production, shipment, invoice, and payment status.

**MVP:** A guided packaging configuration and quote workflow with invalid-option handling, artwork-revision readiness, price/margin summary, material and capacity checks, two promise-date choices, quote approval, order conversion, and simulated delivery-to-invoice status.

**Product evidence to show:** Configuration rules and edge cases, artwork revision control, quote-to-order state model, availability and pricing assumptions, approval acceptance criteria, and the effect of order changes on production planning.

**Success measures to propose:** Quote turnaround, quote-to-order conversion, promise-date accuracy, margin exceptions, and time from shipment to payment. Keep simulated values labeled as demo data.

## Target-company map

| Target | Best-matched process | Evidence basis |
|---|---|---|
| Amtech Software | Plan-to-Produce | Its Product Owner II posting covers automated scheduling across labeling and corrugated ERP products; APB publicly describes converting scheduling. |
| Metso | Plan-to-Produce and product configuration | Its published Gurugram Application Owner role describes SAP S/4HANA PP, PP/DS, and Advanced Variant Configuration. The posting end date is 15 December 2026, so use it as role-shape evidence and check current openings separately. |
| GSK | Artwork, packaging, and regulated product lifecycle | A recent Bengaluru Senior Product Owner (GLAMS) listing covers discovery, measurable outcomes, backlog decisions, validation, release readiness, GxP, and operational ownership. Its live application status was not independently confirmed during this check. |
| SAP | All three | SAP product documentation spans Digital Manufacturing, Sourcing and Procurement, and Quote-to-Cash. |
| Microsoft Dynamics 365 | Procure-to-Pay and Quote-to-Cash | Microsoft Learn documents procurement through invoicing/payment and configurable products on sales quotations and orders. |
| Oracle, Infor, Epicor, Acumatica | Procure-to-Pay and Quote-to-Cash | These manufacturing ERP portfolios connect purchasing, inventory, order management, production, and finance; tailor the product mapping to the specific role before applying. |

## Build order

1. Keep Amtech APB as the lead production case, and clearly label its current scope as scheduling recovery.
2. Build Procure-to-Pay next, with a supplier delay or invoice mismatch that visibly affects production readiness.
3. Build Quote-to-Cash after that, showing how configuration, cost, material, and capacity constrain the customer promise.

Use one fictional industrial manufacturer for the two planned concepts so procurement and customer-order scenarios share products, suppliers, BOMs, and production capacity. Keep the Amtech case packaging-specific because it is the direct product-vendor fit.

For every project, publish the problem framing, personas, process map, MVP scope, trade-offs, backlog and acceptance criteria, clickable demo, and measurement plan. Separate product facts, assumptions, and simulated results.

## What Bengaluru product-owner vacancies say

I reviewed role descriptions from manufacturing SaaS and a large manufacturer to see what the portfolio needs to prove. These roles do not describe one universal Product Owner job.

### Amtech Software — Senior Product Owner, Bangalore

The employer's posting is directly tied to the labeling ERP product line and coordination across labeling and corrugated products. It expects roadmap work to become epics, user stories, a prioritized backlog, and multi-month sprint plans. It also calls for PI/sprint facilitation, strong product artifacts, acceptance quality, and coordination with engineering, QA, UX, architecture, support, implementation, and sales. Product strategy and market-facing direction are set with in-market leadership; the Senior PO executes and improves delivery within those guardrails.

**Portfolio implication:** Show sound product judgment and crisp delivery artifacts, but be accurate about decision rights. Include an initiative brief, prioritization rationale, process map, well-formed stories and acceptance criteria, a release/enablement plan, and measurable operational outcomes.

### Amtech Software — Product Owner II, Bangalore

The recently indexed PO II description focuses on automated scheduling across labeling and corrugated ERP. It asks the owner to understand manufacturing and scheduling workflows, turn roadmap initiatives into epics and stories, prioritize customer needs and bugs, work with customers and support, coordinate multi-team planning, and validate releases. The employer job search surfaced this role; recheck the application page before applying because its current status was less clear than the Senior PO posting.

**Portfolio implication:** The existing APB downtime-recovery case is the closest evidence. Strengthen it by tracing the decision from a machine interruption through schedule alternatives, material/capacity constraints, delivery impact, planner approval, and production confirmation.

### GSK — Senior Product Owner (GLAMS), Bengaluru

A recent GSK listing for Artwork & Packaging describes outcome ownership across discovery, backlog, validation, testing, release, and operation. It emphasizes evidence-backed continue/adapt/stop decisions; measures for adoption, process outcomes, stability, service effort, and realized value; and early attention to GxP, security, data governance, privacy, validation, and support readiness. The application status could not be confirmed from the accessible employer page, so this is role-shape evidence rather than a confirmed open vacancy.

**Portfolio implication:** The packaging quote-to-cash concept should include an approved artwork revision and a clear hold/release rule, then carry that decision into order conversion and delivery promise. Show validation and operational readiness as product requirements, not afterthoughts.

### A different role family: GSK Senior Product Owner — Mendix MES

GSK also surfaced a Mendix MES PO listing. Its responsibilities require hands-on Mendix application development, SQL, integrations, security, deployment, and regulated-manufacturing controls. That is a technical platform-owner role. A process/product portfolio helps explain the domain, but would not replace the named platform experience.

### Shared hiring signals

Across the closer SaaS and enterprise roles, the portfolio should demonstrate:

- Manufacturing process fluency: scheduling, packaging, material readiness, order promises, and exceptions.
- Translation from strategy or user evidence into a clear backlog with testable acceptance criteria.
- Prioritization across customer value, cost, risk, dependencies, operational impact, and scalability.
- Cross-functional delivery through refinement, planning, testing, acceptance, release, training, and support.
- Product measurement: adoption, process outcomes, service/stability, and value realization.
- Enterprise readiness: integrations, data, security, quality, validation, and compliance where the product requires them.

The postings also clarify that a PO usually owns a defined product line, capability, or platform backlog within agreed strategy and governance. The role is not inherently limited to one ERP vendor for an entire career; domain and process depth transfer, while a particular company may expect familiarity with its own product stack.

## Sources checked on 15 December 2026

- [Amtech Senior Product Owner role](https://job-boards.greenhouse.io/amtechsoftware/jobs/4473687009)
- [GSK Senior Product Owner (GLAMS), Bengaluru listing](https://gsk.wd5.myworkdayjobs.com/en-US/GSKCareers/job/Senior-Product-Owner--GLAMS-_449116)
- [GSK Senior Product Owner — Mendix, Bengaluru job search result](https://jobs.gsk.com/be/en/search-results?from=40&s=1)

- [Amtech Product Owner II role](https://job-boards.greenhouse.io/amtechsoftware/jobs/4381512009)
- [Amtech APB converting scheduling](https://www.amtechsoftware.com/solutions/manufacturing-execution/converting-scheduling/)
- [Metso Application Owner, Production role](https://careers.metso.com/job/Application-Owner%2C-Production/161388-en_US/)
- [SAP S/4HANA procurement overview](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/af9ef57f504840d2b81be8667206d485/287eb65334e6b54ce10000000a174cb4.html)
- [Microsoft Dynamics 365 procurement and sourcing](https://learn.microsoft.com/dynamics365/supply-chain/procurement/procurement-sourcing-overview)
- [SAP Quote-to-Cash](https://help.sap.com/docs/portfolio-category/QUOTE-TO-CASH)
- [Microsoft Dynamics 365 configurable products on sales orders](https://learn.microsoft.com/en-us/dynamics365/supply-chain/pim/tasks/create-sales-order-configurable-product)
- [SAP Digital Manufacturing integration guide](https://help.sap.com/docs/sap-digital-manufacturing/integration-guide/business-integration-with-sap-s-4hana-or-sap-erp)
