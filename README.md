# Order-to-Cash Process Optimization

**Business Analysis | Process Improvement | Workflow Automation**

Independent portfolio project · Wholesale distribution · Finance and operations

**Core competencies:** Business requirements · Stakeholder analysis · BPMN · Process improvement · SQL · Power BI · Excel · Power Automate Desktop · Acceptance testing

## How to read this repository

| Reader | Reading path |
|---|---|
| Recruiter | This overview, then [dashboard and automation showcase](02-dashboard-showcase/README.md) |
| Business Analyst hiring manager | [Business analysis](01-business-analysis/README.md), [validation](03-validation/README.md) |
| Technical interviewer | [Technical implementation](04-technical-implementation/README.md) and [reproduction guide](04-technical-implementation/docs/technical_guide.md) |

## Project overview

I evaluated whether automated approval of routine customer orders could reduce the time between order receipt and cash collection for a fictional mid-size wholesale distributor. The project combines business requirements, process redesign, operational analysis and a working automation prototype.

**Recommendation:** Retain manual approval for now. The modeled solution brings cash in 0.84 days sooner, below the two-day target, and 2.4% of the orders it approves later have an exception, above the 1% limit. Investigate actual order-to-invoice delays before investing in automation.

## Business problem and objectives

Every order requires manual approval, creating administrative work and a potential delay in cash collection. Finance and operations teams need to determine whether automating routine approvals is financially worthwhile and maintains adequate controls.

| Objective | Success measure |
|---|---|
| Improve cash collection | Save at least 2 days |
| Maintain operational controls | At most 1% later exceptions among auto-approved orders |
| Reduce administrative workload | Measure approval capacity released |
| Support investment decisions | Evaluate costs, benefits and risk |

## My role and approach

I performed the business analysis, designed the proposed solution and evaluated its feasibility:

- Defined requirements, stakeholder responsibilities, user stories and acceptance criteria.
- Mapped current and proposed workflows using BPMN (Business Process Model and Notation).
- Analyzed transactional data with SQL to identify process delays, measure KPIs and evaluate improvement opportunities.
- Compared model findings with 6,981 public invoices from 190 suppliers in City of Los Angeles purchasing records.
- Developed a Power BI report to communicate operational performance and built an Excel-based Power Automate Desktop approval prototype.
- Evaluated financial feasibility, tested business rules and documented the management recommendation.

## Process design

The proposed workflow automatically approves orders of $2,500 or less only when no exception is flagged, credit information is available and no duplicate is identified. Other orders require review. Suspected duplicates remain on hold until resolved; invalid records cannot be automatically approved.

[Current-state BPMN](01-business-analysis/process-maps/as-is.png) · [Proposed BPMN](01-business-analysis/process-maps/to-be.png) · [Duplicate hold control](01-business-analysis/process-maps/duplicate-hold.png)

![Proposed approval workflow](01-business-analysis/process-maps/to-be-approval.png)

## Key findings

| Original medium simulation | Target | Modeled result |
|---|---:|---:|
| Time saved to cash | ≥2 days | 0.84 days |
| Later exception rate | ≤1% | 2.41% |
| Annual approval capacity released | Exploratory | ~1,137 hours |

Approval accounts for approximately one day of the modeled 46-day cycle. The exception rate is not incremental risk: the same orders have the same exceptions under the original process.

![Order-to-cash stage duration](04-technical-implementation/business-documents/images/where-the-days-go.png)

### Public-data comparison

Small invoices represented 64.2% of invoice count but only 7.0% of invoice value in the Los Angeles records. In the model, small orders represented about 29% of order value.

| Average days | Model | Los Angeles records |
|---|---:|---:|
| From order to invoice | 6.1 | 31.8 |
| From invoice to due date | 34.5 | 34.6 |
| Paid after the due date | 5.3 | 1.6 |

Payment timing is signed (early payments are negative). Order-to-invoice figures for Los Angeles cover one-off orders only and use invoice receipt dates. The public records cannot isolate approval delays. See [data analysis](04-technical-implementation/real-data-check/notes.md).

## Solution showcase

### Power BI — performance and scenario analysis

The report presents baseline KPIs, alternative approval scenarios and public-data comparisons.

![Power BI scenario comparison](02-dashboard-showcase/screenshots/page2.png)

[Executive overview](02-dashboard-showcase/screenshots/page1.png) · [Public-data comparison](02-dashboard-showcase/screenshots/page3.png) · [Power BI file](04-technical-implementation/powerbi/order_to_cash.pbix)

### Power Automate Desktop — approval prototype

The prototype validates Excel records, applies approval rules, routes exceptions, enforces duplicate holds and records decisions.

![Automation results](02-dashboard-showcase/screenshots/automation-results.png)

[Automation overview](04-technical-implementation/automation/README.md) · [Test evidence](04-technical-implementation/automation/test_results.md)

## Financial feasibility and business acceptance testing

The separate financial base case estimates about 22,000 dollars to build, 1,100 dollars a year in net benefit and 20 years to pay back. The optimistic case pays back in five months; the conservative case never recovers its cost. These are illustrative scenarios, not realized savings.

| Validation | Documented result |
|---|---|
| Initial desktop automation run | 40/40 orders matched expected results |
| Independent named automation checks | 16/16 passed |
| Simulated acceptance scenarios | 16/17 passed; one partial |

## Business recommendation

Retain the current approval process. Measure real order-to-invoice delays, review times and payment behavior before reconsidering the investment. Revisit the prototype only if operational evidence supports the financial case and risk requirements.

## Project deliverables

[**Explore the complete case study**](portfolio-summary.md) · [Business analysis](01-business-analysis/README.md) · [Solution showcase](02-dashboard-showcase/README.md) · [Validation](03-validation/README.md)

| Artifact | Evidence |
|---|---|
| Business requirements and stakeholder analysis | [Requirements](04-technical-implementation/docs/requirements.md) · [Stakeholders](04-technical-implementation/business-documents/2-stakeholders.md) |
| Process models and decision rules | [BPMN and rules](04-technical-implementation/process/) |
| Financial evaluation | [Business case](04-technical-implementation/financial-analysis/README.md) |
| Validation and traceability | [Testing](04-technical-implementation/testing/README.md) · [Traceability](04-technical-implementation/testing/traceability.csv) |
| Technical implementation | [Technical guide](04-technical-implementation/docs/technical_guide.md) |

## Skills and tools

| Business capability | Tools and deliverables |
|---|---|
| Requirements and stakeholder analysis | Requirements document, RACI, user stories |
| Process improvement and controls | BPMN, AS-IS/TO-BE maps, decision tables |
| Operational reporting | SQL, Power BI |
| Workflow automation | Excel, Power Automate Desktop |
| Validation and risk assessment | Acceptance scenarios, traceability, execution evidence |

**Supporting analytical methods:** Python was used for synthetic data generation, scenario modeling, financial calculations and automated validation. The [technical guide](04-technical-implementation/docs/technical_guide.md) and [testing report](04-technical-implementation/testing/README.md) contain the implementation details and reported software test results.

**Limitations:** Fictional company and synthetic operational data; public invoice records provide a limited external comparison. Success criteria were set after reviewing baseline results. No production deployment or real stakeholder sign-off. Full Power BI Desktop validation and one-working-day escalation implementation remain outstanding. See [limitations and risks](04-technical-implementation/business-documents/6-testing-risks-and-open-questions.md).
