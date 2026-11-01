# AegisLoop — ServiceNow Technical Interview Q&A

**Project:** AegisLoop — Closed-Loop Service Resilience  
**Version:** v1.2

## 1. What business problem does AegisLoop solve?

AegisLoop addresses recurring IT incidents that are repeatedly handled as individual tickets without sufficient attention to permanent remediation.

It detects recurring failures, connects them with Problem Management, and evaluates their potential business impact.

## 2. Why did you develop a scoped application?

I used a scoped application to organize custom tables, scripts, automation, and application-specific permissions within a defined application boundary.

This supports maintainability and separation from unrelated ServiceNow customizations.

## 3. How does recurrence detection work?

The implemented flow is triggered by qualifying demonstration incidents.

It looks up related incidents associated with the same configuration item and evaluates whether the configured recurrence threshold is met.

Once the threshold is met, it proceeds to Problem lookup and handling.

## 4. Why did you use Flow Designer?

Flow Designer coordinates the recurrence evaluation, Problem lookup, record creation or association, and business-impact assessment process.

It provides a visual workflow that can be inspected and tested using Workflow Studio execution details.

## 5. How does AegisLoop avoid duplicate Problems?

The flow searches for an active Problem associated with the incident's configuration item.

When a matching Problem is found, the existing-Problem branch is intended to reuse it. Otherwise, the flow can create a new Problem.

The existing-Problem functionality passed an earlier test. Its behavior in the latest execution was not conclusively verified.

## 6. What is the Business Impact Assessment table?

It is a custom scoped table storing business-impact inputs and calculated results.

Important fields include service criticality, users affected, downtime cost per hour, estimated downtime hours, estimated downtime cost, impact score, and impact level.

## 7. Why did you use a Script Include and Business Rule?

The **BusinessImpactScorer** Script Include centralizes the impact calculation logic.

The **AegisLoop - Calculate Business Impact** Business Rule invokes the scorer during assessment insert and update operations.

This avoids relying on the Flow Designer to calculate every derived field.

## 8. How did you verify impact scoring?

I tested the scoring logic using a Business Impact Assessment with:

- Service Criticality: 1
- Users Affected: 500
- Downtime Cost Per Hour: 10,000
- Estimated Downtime Hours: 2

The verified results were:

- Estimated Downtime Cost: 20,000
- Impact Score: 85
- Impact Level: Critical

## 9. What dashboards did you create?

I created two dashboards:

**Executive Business Impact Dashboard:** Shows assessment counts, impact distribution, estimated downtime costs, and cost by Problem.

**Operations Dashboard:** Shows demonstration incident volume, recurring incidents by configuration item, and Problems by priority and state.

## 10. How did you test the application?

I used controlled incidents, configuration items, Problem records, Business Impact Assessment records, and Workflow Studio executions.

I verified automatic Problem creation, previously tested existing-Problem handling, business-impact calculations, and dashboard visualizations.

The latest flow execution completed, but its existing-Problem branch outcome remained unconfirmed from the available execution view.

## 11. What technical challenges did you encounter?

One challenge was ensuring business-impact calculations occurred consistently when assessment records were created or updated.

I addressed this by centralizing the calculation logic in a Script Include and invoking it through a Business Rule.

Another challenge was validating different Problem-handling branches using Workflow Studio execution details.

## 12. What would you improve before production deployment?

I would strengthen configurable recurrence rules, reference-data validation, automated regression testing, exception handling, access controls, and operational monitoring.

I would also extend the solution toward automated Problem-to-Change remediation.

## 13. How did you manage version control?

I used GitHub source control with the ServiceNow scoped application and maintained documentation alongside the implementation.

The project also uses ServiceNow Update Sets for development backups.

## 14. Is AegisLoop deployed in production?

No. AegisLoop is a portfolio implementation developed and tested in a ServiceNow Personal Developer Instance.

It demonstrates enterprise-style design patterns but has not been production deployed.

## 15. What makes AegisLoop different from a basic ITSM project?

AegisLoop combines recurrence detection, automated Problem handling, custom business-impact scoring, and executive and operational analytics.

Its distinguishing focus is evaluating repeated incidents through their potential business consequences rather than treating every incident independently.
