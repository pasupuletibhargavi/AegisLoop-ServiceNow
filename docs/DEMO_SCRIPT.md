# AegisLoop — ServiceNow Portfolio Demo Script

**Version:** v1.2  
**Duration:** 5–7 minutes

## 1. Introduction (45 seconds)

AegisLoop is an enterprise-style ServiceNow application developed to identify recurring incidents, associate them with Problem Management, and prioritize them based on business impact.

Its goal is to help IT teams move beyond repeatedly resolving the same incidents.

## 2. Incident Recurrence (1 minute)

Open the ServiceNow Incidents list and show:

- INC0010064
- INC0010065
- INC0010066

Explain that these incidents represent repeated failures affecting the same configuration item.

## 3. Automation Workflow (1–1.5 minutes)

Open **AegisLoop - Incident Recurrence Detection - Impact Scoring v1.2** in Workflow Studio.

Explain how the flow evaluates recurrence, checks for an existing active Problem, and creates or associates Problem records.

Mention that both functional paths were tested previously, while the latest execution's existing-Problem outcome remains unconfirmed.

## 4. Business Impact Scoring (1 minute)

Open a previously verified Business Impact Assessment.

Demonstrate:

- Users Affected: 500
- Downtime Cost Per Hour: 10,000
- Estimated Downtime Hours: 2
- Estimated Downtime Cost: 20,000
- Impact Score: 85
- Impact Level: Critical

Explain how the Business Rule invokes the BusinessImpactScorer Script Include.

## 5. Dashboards (1–1.5 minutes)

Show the **AegisLoop - Executive Business Impact Dashboard** and **AegisLoop - Operations Dashboard**.

Explain how the executive dashboard focuses on business impact, while the operations dashboard monitors recurring incidents and Problems.

## 6. Conclusion (30 seconds)

AegisLoop demonstrates Incident-to-Problem automation, business-impact scoring, and operational analytics in ServiceNow.

Automated Change Management remediation is a future enhancement.

The project was developed and tested in a ServiceNow Personal Developer Instance and version-controlled through GitHub.

## Demo Notes

- Reuse existing demonstration records.
- Do not create new incidents during the interview.
- Keep the v1.2 flow Active.
- Do not claim production deployment.
- Clearly distinguish implemented functionality from future enhancements.
