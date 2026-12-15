# Engineering methodology — from problem to accountable release

This is a reusable documentation framework for owner-directed, AI-assisted development. It is not a claim that every portfolio project has completed every gate.

| Stage | Deliverable | Gate |
|---|---|---|
| Discovery | Problem statement, stakeholders, constraints | Confirm scope and success criteria. |
| Requirements | Functional and nonfunctional requirements | Trace each requirement to a need. |
| Design | Architecture, data flow, decision records | Record alternatives, trade-offs and risks. |
| Implementation | Bounded work items and change history | Keep original data and environments protected. |
| Verification | Reproduction steps, tests, evidence | Distinguish observed results from assumptions. |
| Acceptance | Issue register and acceptance matrix | Human approval of the candidate. |
| Deployment | Release manifest, migration and rollback plan | Separate explicit deployment authorization. |
| Maintenance | Handover, monitoring, incident and recovery procedures | Preserve traceability across versions. |

## Reusable decision record
- Decision ID and date
- Problem and constraints
- Alternatives considered
- Selected approach and rationale
- Risks and mitigation
- Verification evidence and unresolved limitations
- Owner and acceptance status

## Reusable defect record
- Issue ID, affected version and priority rationale
- Observed behavior and reproduction
- Expected behavior and acceptance criteria
- Root cause (verified or still hypothetical)
- Candidate repair and changed components
- Targeted and regression test evidence
- Remaining limitations
- Candidate acceptance, deployment and post-deployment verification as distinct states

## AI governance
Define each agent's purpose, input boundaries, permissions, expected outputs, evidence requirements, failure handling and escalation. Treat generated content as a candidate result until appropriately checked. Identify human decisions and AI-assisted work without assuming independent verification merely because multiple models participated.
