# AegisLoop — Closed-Loop Service Resilience

**Detect it. Connect it. Fix it for good.**

## Project Overview

AegisLoop is an enterprise-style ServiceNow application designed to identify recurring IT incidents, evaluate their business impact, and automate the creation or association of Problem Management records.

Instead of treating recurring incidents as isolated tickets, AegisLoop identifies repeated failures and prioritizes remediation using business-impact indicators.

## Business Problem

Traditional IT support operations can repeatedly resolve similar incidents without addressing their underlying causes.

This creates recurring service disruption, increases operational workload, and makes it difficult to prioritize problems based on business consequences.

## Solution

AegisLoop introduces an automated recurrence-detection and business-impact assessment process.

Its implemented capabilities include:

- Detecting recurring incidents associated with a configuration item.
- Checking whether an active Problem already exists.
- Creating a Problem when appropriate.
- Associating recurring incidents with Problem records.
- Calculating estimated downtime cost and an impact score.
- Classifying business impact as Critical, High, Medium, or Low.
- Providing executive and operational dashboards for visibility.

## Technology Stack

- ServiceNow ITSM
- ServiceNow Studio and Workflow Studio
- Flow Designer
- Scoped Application Development
- Script Includes
- Business Rules
- Custom Tables
- Platform Analytics
- GitHub Source Control

## Current Implementation

**Version:** v1.2

**Status:** Core automation implemented and functionally tested.

The recurrence-detection flow, business-impact scoring logic, and executive and operational dashboards have been implemented and tested.

The latest end-to-end execution completed, although its existing-Problem branch outcome could not be conclusively verified from the available execution details.

## Project Scope

This is a portfolio implementation developed in a ServiceNow Personal Developer Instance using controlled demonstration data. It is not presented as a production deployment.
## Technical Architecture
[View AegisLoop Architecture Diagram](docs/ARCHITECTURE.md)

AegisLoop is implemented as a scoped application within ServiceNow.

### Automation Workflow

1. **Incident Trigger:** A new incident initiates the recurrence-detection flow.
2. **Recurrence Detection:** The flow evaluates related incidents against a configured recurrence threshold.
3. **Problem Lookup:** The application checks for an active Problem associated with the configuration item.
4. **Problem Management:** If no matching active Problem is found, the flow creates one. Otherwise, the existing-Problem handling branch processes the match.
5. **Business Impact Assessment:** A custom assessment record stores service criticality, affected users, estimated downtime, and financial impact.
6. **Impact Calculation:** The BusinessImpactScorer Script Include calculates derived values through a Business Rule.
7. **Analytics:** Executive and operational dashboards visualize incident recurrence, Problem distribution, and business impact.

### Main Components

| Component | Purpose |
|---|---|
| Recurrence Detection Flow v1.2 | Incident analysis and Problem automation |
| Business Impact Assessment Table | Stores business-impact information |
| BusinessImpactScorer | Calculates impact metrics |
| AegisLoop - Calculate Business Impact | Automates assessment calculations |
| Executive Business Impact Dashboard | Business-impact visibility |
| Operations Dashboard | Incident and Problem monitoring |

### Architecture Scope

The current implementation demonstrates automated Incident-to-Problem handling and impact assessment. A fully automated Problem-to-Change remediation cycle is a future enhancement.
## Testing and Validation

AegisLoop was tested in a ServiceNow Personal Developer Instance using controlled demonstration incidents and configuration items.

| Test Scenario | Result |
|---|---|
| Recurring incident detection | Passed |
| Automatic Problem creation | Passed |
| Existing-Problem handling | Passed in earlier testing |
| Business impact score calculation | Passed |
| Estimated downtime cost calculation | Passed |
| Executive dashboard | Verified |
| Operations dashboard | Verified |
| Latest flow execution | Completed; branch outcome not conclusively verified |

### Verified Business Impact Example

- Service Criticality: 1
- Users Affected: 500
- Downtime Cost Per Hour: 10,000
- Estimated Downtime: 2 hours
- Estimated Downtime Cost: 20,000
- Impact Score: 85
- Impact Level: Critical

### Known Validation Limitation

The latest execution completed successfully, but the available execution-details view did not expose the actual Problem lookup count. Therefore, reuse of an existing Problem in that specific execution remains unconfirmed. Earlier existing-Problem functionality testing was successful.

## Future Enhancements

- Closed-loop integration with Change Management
- Configurable recurrence thresholds and impact profiles
- Improved Problem prioritization based on business impact
- Production-oriented monitoring, auditability, and exception handling
- Broader automated regression testing
## AegisLoop v1.2 Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Test Evidence](docs/TEST_EVIDENCE.md)
- [Release Notes](docs/RELEASE_NOTES.md)
- [Completion Checklist](docs/COMPLETION_CHECKLIST.md)

**Release status:** Functionally tested in one ServiceNow PDI. Cross-instance deployment remains untested, and 12 dashboard widget deletion changes are intentionally uncommitted pending review.
