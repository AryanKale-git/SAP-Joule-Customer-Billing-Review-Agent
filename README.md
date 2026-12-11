# Customer Billing Review Agent

**SAP Joule Studio | Enterprise AI design case study**

Independent portfolio reconstruction based on a November 2026 SAP Joule Studio Developer certification design scenario. Not an official SAP export, executable agent, or live deployment. Examples and tests are newly authored; KPIs are targets, not measured results. No exam questions are included.

## Business objective
Review billing records, identify discrepancies, recommend corrections and route exceptions to the appropriate business team.

## Intended users
Finance, Customer Service and Billing Operations

## Capabilities
- Billing discrepancy detection
- Corrective-action recommendation
- Escalation routing
- Billing-review summary

## Architecture
![Conceptual architecture](docs/Architecture.svg)

## Workflow
![Conceptual workflow](docs/Workflow.svg)

## Design constraints
Proposed S/4HANA integration only. No credentials, live API calls, SAP exports or verified deployment are included.

## Target KPIs
| Metric | Target |
|---|---|
| Duplicate detection | ≥95% |
| Resolution time reduction | 50% |
| Discrepancy accuracy | ≥90% |
| Summary coverage | 100% |
| Manual effort reduction | 40% |
| Critical escalation coverage | 100% |

## Explore the case study
- [Agent specification](docs/Agent-Specification.md)
- [Business requirements](docs/Business-Requirements.md)
- [API integration](docs/API-Integration.md)
- [Security and governance](docs/Security-and-Governance.md)
- [KPI plan](docs/Business-KPIs.md)
- [Agent instructions](config/Agent-Instructions.md)
- [Illustrative skills](config/Agent-Skills.json)
- [Synthetic data](data/Sample-Data.json)
- [Proposed test cases](tests/Test-Cases.csv)
- [PDF case study](reports/Project-Case-Study.pdf)

## How to review
Read the specification, inspect synthetic data and compare expected outcomes in the test matrix. No SAP account is needed to review this repository. No tests have been executed against SAP.
