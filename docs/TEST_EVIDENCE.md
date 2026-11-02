# AegisLoop v1.2 — Test Evidence Register

| Test | Evidence / observed outcome | Result |
|---|---|---|
| New Problem path | Incident `INC0010063`; workflow created `PRB0040005` and linked Business Impact Assessment | Passed |
| Existing Problem path | Existing Problem `PRB0040002`; assessment linked and calculated | Passed |
| Scoring | Service criticality 1, users 500, cost/hour 10,000, downtime 2, cost 20,000, score 85, Critical | Passed |
| Script Include background test | Logged saved score 100 and level Critical for a separate test assessment | Passed |
| Executive Dashboard | Four charts verified working | Passed |
| Operations Dashboard | Four charts verified working | Passed |
| Studio artifact visibility | Table, Script Include, Business Rule, flows found | Confirmed |
| Source-control checkpoint | Private GitHub repo, main, commit `499b162` previously verified | Confirmed |
| Clean source-control state | Twelve deleted dashboard-widget changes still pending | Not passed / pending review |
| Cross-instance installation | Only one PDI available | Not tested |
| Full ACL impersonation suite | No confirmed evidence | Not tested |
| Automated regression / performance | No confirmed evidence | Not tested |

**Evidence basis:** previously reported Workflow Studio outcomes and user-verified ServiceNow screenshots. This register is a portfolio record, not an exported automated test report.
