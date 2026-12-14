# Dashboard and automation showcase

[Project overview](../README.md)

## Power BI

| Page | Business purpose |
|---|---|
| [Executive overview](screenshots/page1.png) | Baseline process performance and open balances |
| [Scenario comparison](screenshots/page2.png) | Compare approval alternatives against business targets |
| [Public-data comparison](screenshots/page3.png) | Compare modeled findings with Los Angeles invoice records |

![Scenario comparison](screenshots/page2.png)

[Download Power BI report](../04-technical-implementation/powerbi/order_to_cash.pbix)

## Power Automate Desktop and Excel

The desktop prototype validates orders, routes approvals and exceptions, holds suspected duplicates and records decisions. The initial 40 synthetic order results matched expected answers.

![Automation results](screenshots/automation-results.png)

[Prototype overview](../04-technical-implementation/automation/README.md) · [Results workbook](../04-technical-implementation/automation/results.xlsx) · [Execution evidence](../04-technical-implementation/automation/test_results.md)

The report has not received full Power BI Desktop validation. The automation is a prototype, not a production deployment.
