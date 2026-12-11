# Agent specification

Independent portfolio reconstruction based on a November 2026 SAP Joule Studio Developer certification design scenario. Not an official SAP export, executable agent, or live deployment. Examples and tests are newly authored; KPIs are targets, not measured results. No exam questions are included.

## Objective
Review billing records, identify discrepancies, recommend corrections and route exceptions to the appropriate business team.

## Inputs and outputs
Authorized business context in; evidence-backed findings, recommendations, escalation and summary out.

## Capabilities
- Billing discrepancy detection
- Corrective-action recommendation
- Escalation routing
- Billing-review summary

## Decision rules
- Compare document identifiers and business keys to flag potential duplicates; distinguish suspected from confirmed duplicates.
- Compare billed price with authorized reference price.
- Flag missing mandatory fields without inventing values.
- Compare tax against approved tax reference; escalate discrepancies.
- Compare recipient with authorized customer; escalate mismatches.
- Flag unpaid invoices past their due date.
- Escalate confirmed duplicates, tax errors and wrong recipients; require human approval before any credit/debit memo request.

## Constraints
Proposed S/4HANA integration only. No credentials, live API calls, SAP exports or verified deployment are included.
