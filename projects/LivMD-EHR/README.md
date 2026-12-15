# LivMD EHR — Electronic health record workflow and interoperability design

**Status:** Disconnected clinical interface prototype; documentation and blank design template only. Not for patient care.

## Objective
Explore how medication records, allergy and adverse-reaction information, monitoring results and clinical review could be organized in a governed health-record workflow.

## Historical implementation evidence
The 13 August 2026 architecture snapshot documents a browser-based HEMR prototype and a simulated record viewer. The snapshot reports JavaScript syntax and local file-server parser checks, not clinical validation. The December 2026 engineering reconciliation identifies live health-record integration, durable clinical persistence and governed write-back as unverified or absent.

SMART/FHIR behavior and agent activity in the prototype are simulations. No connection to a hospital EHR, national record system or production clinical endpoint is claimed. Reporting a simulated event is not proof of a completed external transaction.

## Conceptual target architecture (not implemented as a whole)
```mermaid
flowchart TD
    A[Authorized clinician] --> B[Clinical workspace]
    B --> C[Trusted application backend]
    C --> D[Identity and authorization boundary]
    D --> E[Approved interoperability adapter]
    E --> F[Authorized clinical record system]
    C --> G[Protected audit trail]
    C --> H[Review and validation]
    H --> I[Explicit approval of permitted write]
```

## Reusable blank design template
Fill these fields in privately for the intended organization and jurisdiction.

| Requirement | Specification |
|---|---|
| Clinical setting and workflow objective | |
| Users, roles and permissions | |
| Authoritative source systems | |
| Minimum necessary data and purpose | |
| Record identity and reconciliation rules | |
| Interoperability standard and version | |
| Authentication, consent and authorization | |
| Read-only versus permitted write-back operations | |
| Medication and allergy verification rules | |
| Clinical review and escalation authority | |
| Audit, retention and recovery requirements | |
| Failure, timeout and duplicate-action policy | |
| Validation criteria and deployment authority | |

### Blank acceptance matrix
| Requirement ID | Synthetic scenario | Expected behavior | Observed result | Reviewer |
|---|---|---|---|---|
| | | | | |
| | | | | |

Design gates: reject unauthorized access; distinguish missing from negative findings; retain provenance; do not silently overwrite records; never infer that an external write succeeded without authoritative evidence. Before real use, validate security, privacy, interoperability and clinical safety with responsible stakeholders.

## Contribution and publication boundary
Owner-directed clinical workflow and architecture requirements with AI-assisted development and review. This original summary contains no patient records, clinical datasets, internal source, operational screenshots or credentials. No compliance certification or production readiness is asserted.
