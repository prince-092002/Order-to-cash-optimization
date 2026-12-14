# Order-to-Cash Process Optimization — Business Analyst Case Study

[Project overview](README.md) · [Business deliverables](01-business-analysis/README.md)

**Author:** Abel Prince Puthenpurackal  
**Domain:** Wholesale distribution | Finance and operations  
**Project type:** Independent portfolio case study

## Executive summary

A fictional Chicago wholesale distributor requires manual approval for every order. I evaluated whether rule-based approval could accelerate cash collection and reduce administrative work without compromising controls. The modeled solution failed both original pilot criteria. A working desktop prototype demonstrates the proposed workflow, but the financial and operational evidence does not support a business rollout at this stage.

## Business context and scope

Finance needs visibility into cash collection and operational risk. Sales and credit teams need a consistent approval process, while accounts receivable needs reliable order-to-invoice and payment records.

The scope covers order approval, fulfillment, invoicing, payment, exception handling and reporting. Live ERP integration, production deployment and actual stakeholder sign-off are outside the scope.

| Objective | Acceptance threshold |
|---|---|
| Shorter order-to-cash cycle | At least 2 days saved |
| Controlled approval risk | At most 1% later exceptions among auto-approved orders |
| Operational efficiency | Measure review capacity released |
| Financial viability | Compare implementation and recurring benefits |

## Business analysis and solution design

I defined stakeholder responsibilities, documented 11 user stories and 26 acceptance criteria, mapped the existing and proposed workflows, and developed a decision table for approval routing.

![Current approval process](04-technical-implementation/process/as-is-approval.png)

![Proposed approval process](04-technical-implementation/process/to-be-approval.png)

Routine orders qualify for automatic approval only if their value is $2,500 or less, no exception is flagged, credit information exists and the order is not a duplicate. Other orders require manual review. The enhanced duplicate control prevents release until a suspected duplicate is resolved. Invalid records remain on hold.

Supporting artifacts: [Requirements](04-technical-implementation/docs/requirements.md), [stakeholder responsibilities](04-technical-implementation/business-documents/2-stakeholders.md), [decision rules](04-technical-implementation/process/approval-rules.md), [duplicate hold](04-technical-implementation/duplicate-control/README.md).

## Data analysis and findings

I analyzed transactional data with SQL to measure process performance and identify bottlenecks. A supporting simulation compared the current and proposed approval processes across 30 modeled years. The original medium scenario produced the following results.

| Measure | Target | Result |
|---|---:|---:|
| Days saved to cash | ≥2.0 | 0.84 |
| Later exceptions among auto-approved orders | ≤1% | 2.41% |
| Annual approval capacity released | Exploratory | ~1,137 hours |

![Stage duration](04-technical-implementation/business-documents/images/where-the-days-go.png)

Approval represents approximately one day of the modeled 46-day cycle. The exception rate measures total later exceptions, not incremental risk caused by automation.

I also analyzed 6,981 public invoices from 190 suppliers in City of Los Angeles purchasing records. Small invoices accounted for 64.2% of invoices but 7.0% of value. The mean order-to-invoice interval for one-off orders was 31.8 days, compared with 6.1 in the model. About 90.3% of public invoices were paid by the recorded due date. The data cannot isolate supplier approval time or directly validate the proposed rule.

![Public invoice value comparison](04-technical-implementation/real-data-check/images/small-orders.png)

## Solution deliverables

The Power BI report presents current-state KPIs, scenario comparisons and public-data findings.

![Power BI scenario analysis](04-technical-implementation/powerbi/screenshots/page2.png)

The Power Automate Desktop prototype reads Excel order records, applies approval logic, routes exceptions, enforces duplicate holds and logs decisions.

![Automation results](04-technical-implementation/automation/evidence/screenshots/3-results.png)

[Power BI report](04-technical-implementation/powerbi/order_to_cash.pbix) · [Automation evidence](04-technical-implementation/automation/test_results.md)

## Financial feasibility and validation

The secondary business case evaluates cost and operational capacity under separate assumptions.

| Financial scenario | Annual net benefit | Payback |
|---|---:|---:|
| Conservative | -$10,504 | Not recoverable |
| Base | $1,085 | 245 months |
| Optimistic | $27,912 | 4.8 months |

The released capacity is not actual payroll savings. One-time working capital release is separate from recurring benefits.

| Validation | Documented outcome |
|---|---|
| Initial desktop run | 40/40 orders matched expected results |
| Independent named automation checks | 16/16 passed |
| Simulated acceptance cases | 16/17 passed; one partial |

[Financial model](04-technical-implementation/financial-analysis/README.md) · [Testing and traceability](04-technical-implementation/testing/README.md)

Supporting Python scripts generate synthetic data, model scenarios, calculate financial outcomes and independently validate the analysis and automation. Detailed software test results remain in the testing report.

## Management recommendation

Retain manual approval for now. Collect actual order, invoice and payment records; measure review times, order-to-invoice delays and late payment by customer; and validate the risk thresholds with the proposed Finance Controller. Revisit the automation only when evidence supports the original risk and speed criteria and a viable financial case.

## Limitations

The company is fictional, operational data is synthetic, and public records represent one government customer. The success thresholds were set after baseline results were reviewed. Public invoice receipt dates and inferred payment dates are imperfect proxies. The desktop prototype is not a production system; one-working-day escalation is not built, Power BI Desktop validation remains outstanding, and no actual stakeholder has signed off. Detailed assumptions, prior experiments and defects remain in the [technical guide](04-technical-implementation/docs/technical_guide.md) and [testing evidence](04-technical-implementation/testing/README.md).
