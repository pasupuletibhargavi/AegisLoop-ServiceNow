# AegisLoop — Architecture Decision Log

**Project:** AegisLoop — Closed-Loop Service Resilience  
**Tagline:** Detect it. Connect it. Fix it for good.  
**Platform:** ServiceNow Australia Release  
**Application scope:** `x_2141969_aegisl_0`  
**Status:** Phase 1 — Foundation

## Project Objective

AegisLoop is an enterprise-style ServiceNow portfolio project designed to detect recurring IT incidents, evaluate their business impact, correlate related failures, and support permanent remediation through Problem Management.

The fictional business scenario is a pharmaceutical cold-chain logistics company where repeated technology failures can disrupt temperature-controlled deliveries.

## ADR-001: Reuse Existing ITSM Tables

**Decision:** Reuse ServiceNow's out-of-box Incident, Problem, and Change Request tables.

**Rationale:**
- Preserve standard ITSM workflows.
- Avoid duplicating existing platform functionality.
- Maintain compatibility with established ServiceNow processes.

**Implementation:** Planned — not yet configured for AegisLoop.

**Classification:** OOB configuration.

## ADR-002: Reuse the CMDB and Service Records

**Decision:** Use existing Configuration Item and Service tables, including `cmdb_ci_service`.

**Evidence:** The instance contains existing service records with Business criticality, operational status, and ownership information.

**Rationale:** Service criticality can contribute to business impact scoring without creating a duplicate service database.

**Implementation:** Existing platform capability verified; AegisLoop-specific service configuration pending.

**Classification:** OOB configuration.

## ADR-003: Alert Intake Architecture

**Provisional decision:** Evaluate the out-of-box Import Set API and Transform Maps before creating a custom alert intake table.

**Rationale:** Standard data import functionality may reduce custom development and maintenance.

**Status:** Pending technical validation in Phase 7.

**Classification:** Integration/mock.

## ADR-004: Service Impact Profile

**Provisional decision:** Evaluate extending existing service records with a small number of business impact attributes rather than creating a separate custom table.

**Potential attributes:**
- Estimated users affected
- Estimated downtime cost per hour
- Business impact weighting

**Status:** Pending data model review in Phase 2.

**Classification:** Custom configuration, if required.

## ADR-005: Recurring Incident Detection

**Provisional decision:** Implement a configurable recurrence detection mechanism only after checking whether existing platform functionality meets the requirements.

**Proposed behavior:**
- Group related incidents by relevant CI, service, or failure signature.
- Evaluate recurrence within a configurable time window.
- Combine recurrence evidence with business impact.
- Recommend or create Problem records with supporting evidence.
- Prevent duplicate Problem creation.

**Status:** Planned for Phase 6; design not finalized.

**Classification:** Custom configuration and potentially custom scripting.

## ADR-006: Problem Candidate Records

**Provisional decision:** Prefer the existing Problem table over a separate custom Problem Candidate table.

**Rationale:** Avoid creating an additional lifecycle when ServiceNow Problem Management may already support the required review and investigation process.

**Status:** Finalize during the Problem Management design.

**Classification:** OOB configuration with possible custom automation.

## ADR-007: Application Scope and Source Control

**Decision:** Develop AegisLoop as a scoped application and maintain its source in a private GitHub repository.

**Evidence:**
- AegisLoop scoped application created in ServiceNow Studio.
- GitHub source control linked successfully.
- Initial application commit verified in GitHub.

**Status:** Completed for the foundation setup.

**Classification:** Platform configuration.

## Development Principles

1. Reuse out-of-box capabilities wherever practical.
2. Prefer configuration and Flow Designer before custom scripting.
3. Use custom tables only when an existing table cannot reasonably meet the requirements.
4. Apply role-based access controls and least-privilege permissions.
5. Use fictional, clearly labeled demonstration data.
6. Document architectural decisions and implementation limitations.
7. Distinguish completed functionality from planned and simulated functionality.

## Deployment Limitations

AegisLoop is currently developed in a single ServiceNow Personal Developer Instance.

GitHub provides source control and version history. A multi-instance development, test, and production deployment pipeline has not been implemented.

## Decision Review

This log will be updated as the data model, security, recurrence engine, integrations, and reporting components are designed and tested.
