# Project deliverables

[Project overview](../README.md) · [Full business case study](case-study.md)

This page provides a direct review path for hiring managers. The original files remain in their existing locations to preserve reproducibility.

| Business Analyst artifact | Final deliverable |
|---|---|
| Business case and scope | [Business case](../business-documents/1-business-case.md) |
| Stakeholder analysis and RACI | [Stakeholder responsibilities](../business-documents/2-stakeholders.md) |
| Business requirements and acceptance criteria | [Requirements document](../docs/requirements.md) |
| Current and proposed workflows | [AS-IS BPMN](../process/as-is.png) · [TO-BE BPMN](../process/to-be.png) |
| Approval decision rules and controls | [Decision rules](../process/approval-rules.md) · [Duplicate hold](../duplicate-control/README.md) |
| Business intelligence | [Power BI report](../powerbi/order_to_cash.pbix) · [Overview](../powerbi/screenshots/page1.png) · [Scenarios](../powerbi/screenshots/page2.png) · [Public data](../powerbi/screenshots/page3.png) |
| Automation | [Prototype overview](../automation/README.md) · [Results workbook](../automation/results.xlsx) · [Execution evidence](../automation/test_results.md) |
| Financial feasibility | [Business case](../financial-analysis/README.md) |
| Acceptance testing and traceability | [Simulated UAT](../docs/uat_results.md) · [Traceability matrix](../testing/traceability.csv) · [Testing summary](../testing/README.md) |
| Management recommendation | [Options and recommendation](../business-documents/5-options-and-recommendation.md) |

## Technical evidence

For reviewers who want to reproduce the analysis, start with the [technical guide](../docs/technical_guide.md). Python supports synthetic data generation, scenario modeling, financial calculations and independent validation; the primary business deliverables are listed above. Source code, configuration, data, scripts and detailed test evidence are retained in their original directories.

All business outcomes are simulated or illustrative unless explicitly described as public-data observations. No production deployment or actual stakeholder sign-off is claimed.
