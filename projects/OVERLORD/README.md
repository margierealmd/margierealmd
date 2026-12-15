# OVERLORD — AI-assisted engineering governance

**Status:** Local, single-user engineering prototype. Documentation-only portfolio case study.

## Problem and objective
Coordinating AI-assisted software development across multiple projects requires more than prompting a model. Assignments, evidence, permissions, costs, disagreements and release decisions must be traceable.

## Design
OVERLORD separates project evidence collection, task execution, review and reconciliation from the human decision to accept a result. Existing applications are treated as read-only evidence sources during audits.

```mermaid
flowchart TD
    H[Human owner and approval] --> C[Local control plane]
    C --> L[Task and evidence ledger]
    C --> P[Permission and budget policy]
    L --> W[Bounded worker adapters]
    P --> W
    W --> E[Read-only project evidence]
    W --> R[Structured review and reconciliation]
    R --> L
    L --> D[Status and audit reports]
    D --> H
```

## Engineering decisions
| Decision | Rationale |
|---|---|
| Structured task and result contracts | Make evidence and assignment identity inspectable. |
| Local persistent ledger | Retain work history and distinguish completion from verification. |
| Read-only audit boundary | Separate assessment from remediation. |
| Explicit human approval | Prevent unsupported findings or agent agreement from authorizing deployment. |
| Paid routes disabled by default | Keep cost decisions with the owner. |
| Bounded retries and cooperative stopping | Avoid runaway retries and unnecessary interruption. |
| Explicit unknown and blocked states | Do not treat missing evidence as success. |
| Recovery on isolated copies | Validate restoration without disturbing working data. |

## Evidence and limitations
The internal release handover dated 13 December 2026 reports isolated database recovery, synthetic queue and delivery tests, local authorization checks, and a live synthetic Codex communication and review check. At that handover Claude subscription access was unavailable; actual dual-agent agreement and paid arbitration had not been exercised. These are historical, internally reported checks, not a fresh independent validation or a security certification.

## Contributions
Owner-directed problem definition, workflow requirements and acceptance decisions, with AI-assisted implementation and review. This public case study describes the design approach rather than distributing the operational application.

No operational source, credentials, personal records, logs, or live integrations are included.
