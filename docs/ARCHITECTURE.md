# AegisLoop v1.2 — Architecture and Implementation

## Application boundary
Scoped application with prefix `x_2141969_aegisl_0_`. The project uses standard ServiceNow Incident and Problem records alongside a custom Business Impact Assessment table.

## Processing flow
1. Incident recurrence evaluation in Flow Designer.
2. Threshold decision to determine whether recurrence warrants further processing.
3. Matching Problem lookup.
4. Existing-Problem path: use the existing Problem and look up the linked Business Impact Assessment (configured max result: 1).
5. New-Problem path: create a Problem, then create a linked Business Impact Assessment.
6. Business Impact Assessment before-insert/update Business Rule invokes `BusinessImpactScorer` to calculate derived fields.
7. Dashboards present operational and business impact views.

## Business Impact Assessment fields
- Problem (reference)
- Business Service (reference)
- Service Criticality (integer)
- Users Affected (integer)
- Downtime Cost Per Hour (decimal)
- Estimated Downtime Hours (decimal)
- Estimated Downtime Cost (derived decimal)
- Impact Score (derived integer)
- Impact Level (choice: Critical, High, Medium, Low)

The observed demo result was estimated downtime cost 20,000, impact score 85, and level Critical. The full scoring formula and thresholds are not reproduced here because their exact source code was not included in the verified documentation context.

## Security
App administration role was configured for table CRUD, and app user role for read-only access. Comprehensive ACL/impersonation validation is not yet established; avoid claiming production-grade authorization testing.

## Observability and scale — future work
Add structured logging, retries for recoverable errors, index-aware recurrence queries, race-condition controls for Problem creation, Automated Test Framework tests, and load/performance validation.

## Design rationale
Flow Designer keeps workflow routing visible; Script Include centralizes reusable scoring logic; the Business Rule ensures derived fields are calculated when impact assessments are inserted or updated independently of the flow.
