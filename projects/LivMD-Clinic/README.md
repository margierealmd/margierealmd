# LivMD Clinic — Clinical workflow and information governance

**Status:** Clinical software prototype; design case study only. Not for clinical use.

## Problem
Clinical documentation can involve repeated entry of the same encounter facts into multiple records. A structured encounter model can reduce unnecessary duplication while preserving the clinician's responsibility to verify the record.

## Conceptual architecture
```mermaid
flowchart TD
    A[Authorized encounter capture] --> B[Structured encounter data]
    B --> C[Deterministic document rendering]
    C --> D[Clinician review and approval]
    D --> E[Authorized document output]
    F[Access and audit policy] -.-> A
    F -.-> D
    F -.-> E
```

## Design principles
| Principle | Intended control |
|---|---|
| Single encounter dataset | Consistent facts across documents. |
| Missing is not negative | Avoid inventing absent clinical findings. |
| Explicit approval | Keep responsibility with an authorized clinician. |
| Role-based access | Limit access to the purpose of each role. |
| Auditability | Record access and document actions. |
| Synthetic testing | Avoid exposing patient information in engineering demonstrations. |

## Evidence and limitations
The December 2026 engineering reconciliation identifies a packaged prototype and documentation of clinical workflows and access controls. Persistence, permissions, patient authorization and the write audit trail have not been proven by that review. No regulatory compliance, clinical validation, production integration or patient-safety certification is claimed.

Owner-directed clinical requirements and workflow design, with AI-assisted implementation and review. This documentation contains no patient records, clinical reference datasets, production source or operational screenshots.
