# LivMD Healthcare Solutions — Modular healthcare technology workspace

**Status:** Architecture case study and blank framework, not a distribution of the operational application.

## Objective
Organize separate healthcare software projects within a common desktop workspace while keeping their data, responsibilities and readiness boundaries distinct. The workspace is a development and coordination layer, not itself an operational EHR.

## Historical architecture evidence
The 13 August 2026 source snapshot identifies a packaged desktop shell (historically named LivMD Solutions), a separate HEMR prototype, an online consultation interface prototype and shared local tooling. The shell uses a renderer, restricted preload interface and privileged desktop process. A local agent bridge and separate product-specific tool entry points were documented.

The snapshot reports a successful shared tooling TypeScript build, seven automated tests passing, and ten external JavaScript files passing syntax checks across the copied projects. These are historical snapshot checks, not an end-to-end assessment of the current workspace.

## Design principle: preserve project boundaries
```mermaid
flowchart TD
    U[Authorized workspace user] --> W[Healthcare solutions workspace]
    W --> P[Project registry]
    W --> B[Restricted privileged interface]
    P --> E[EHR project]
    P --> C[Clinic workflow project]
    P --> O[Online workflow project]
    B --> T[Scoped local tooling]
    T --> G[Permission and approval policy]
    G --> R[Authorized project evidence]
```
This is a conceptual portfolio diagram. It does not indicate deployed connections or imply that all listed projects share one database.

## Reusable blank workspace template
| Requirement | Specification |
|---|---|
| Workspace name and purpose | |
| Target users and roles | |
| Projects included and excluded | |
| Project boundaries and ownership | |
| Allowed local operations | |
| Agent and tool permissions | |
| Human approval and escalation rules | |
| Integration interfaces and versions | |
| Data isolation and retention | |
| Credential handling | |
| Resource and cost limits | |
| Release and recovery policy | |

### Blank project registry
| Project ID | Objective | Source of truth | Dependencies | Maturity | Verification evidence | Owner |
|---|---|---|---|---|---|---|
| | | | | | | |
| | | | | | | |

### Blank integration acceptance matrix
| Integration ID | Authorized scope | Test scenario | Expected result | Observed result | Approval |
|---|---|---|---|---|---|
| | | | | | |

## Known limitations and gates
The historical custom agent bridge did not support the full approval and request protocol, and several product-specific tooling entry points were not individually registered. Broad historical agent permissions require particular attention before use. A restricted interface alone is not proof of least privilege. Current build lineage, integration readiness and security must be reverified. No live clinical connection is claimed.

## Contribution and publication boundary
Owner-directed modular architecture and governance design with AI-assisted implementation and review. The public document uses the requested portfolio name and describes the historically documented LivMD Solutions shell. No source bundle, personal settings, clinical content, credentials or private project records are distributed.
