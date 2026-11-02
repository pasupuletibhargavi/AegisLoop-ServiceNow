# AegisLoop v1.2 — Release Notes

**Release classification:** Functionally complete, demo-ready portfolio build; packaging not fully validated.

## Delivered
- Incident recurrence detection and new/existing Problem routing
- Business Impact Assessment table
- Reusable `BusinessImpactScorer` Script Include
- Before-insert/update impact calculation Business Rule
- Executive Dashboard (four verified charts)
- Operations Dashboard (four verified charts)
- GitHub source-control integration

## Verification
New-Problem and existing-Problem workflow tests passed. Impact scoring was verified in sample assessment records. Both dashboards were confirmed working after restoration.

## Known release limitations
1. Twelve `PAR Dashboard Widget` deletion changes remain pending in Studio source control. They were **not** committed; their portability implications are unresolved.
2. The v1.2 update set is still **In progress** and includes dashboard deletion metadata and other updates. It is **not** certified as a clean deployment package.
3. Cross-instance deployment was not tested; only one ServiceNow PDI is available.
4. No claim is made of production rollout, high-volume performance qualification, or complete security impersonation testing.

## Safe handling
Do not commit the twelve deletion changes, restore deleted widgets, delete customer-update records, or mark the update set complete without a separate, evidence-based packaging decision.

## Source-control reference
Repository: `pasupuletibhargavi/AegisLoop-ServiceNow` (private). Previously verified checkpoint: `499b162` on `main`. This checkpoint does not by itself prove a deployable package or inclusion of every dashboard artifact.

## Future release gate
Validate a clean package and installation in an independent ServiceNow test instance when available, including dashboards, roles, flow activation, scoring, and rollback procedures.
