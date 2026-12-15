# Engineering review — reusable skill specifications

These newly authored public templates describe repeatable engineering work. They are not installed agent skills or a claim of verified automation.

| Skill | Input | Required output | Stop / acceptance rule |
|---|---|---|---|
| Project management | Problem, constraints, agreed scope | Requirements, milestones, risk and decision register | Escalate scope changes and unresolved decisions |
| Software documentation | Source evidence, architecture and release records | Developer handover, dependencies, workflow, version history | Mark undocumented behavior as unknown |
| Independent audit | Allowlisted source and test evidence | Findings, severity rationale, evidence references, limitations | Read-only by default; do not repair without separate authorization |
| Release acceptance | Candidate, baseline, tests and acceptance criteria | Traceable acceptance matrix and remaining risks | Separate candidate acceptance from deployment approval |
| Interview preparation | Approved profile and role requirements | Evidence-backed competency map and draft practice responses | Never invent experience or credentials |
| Study preparation | Objectives and authorized sources | Prioritized study plan and original practice tasks | Verify claims and preserve uncertainty |

## Review procedure
1. Identify the authoritative source and scope.
2. Record observed evidence before interpretation.
3. Test or reproduce only within an approved isolated boundary.
4. Report observed results, unresolved findings and limitations.
5. Escalate consequential actions to the responsible human.
6. Record acceptance and deployment separately.

See [engineering methodology](../engineering-methodology/README.md) for the broader lifecycle framework.
