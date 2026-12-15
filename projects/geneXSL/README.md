# geneXSL — Scientific workflow integrity

**Status:** Research software prototype; design and engineering-verification case study only.

## Problem
Research automation must preserve distinctions between missing values, observed zero, explicit negative results, uncertainty and unsupported output. A generated file is not automatically evidence that the requested scientific analysis or format is correct.

## Design principles
| Principle | Intended behavior |
|---|---|
| Preserve extraction | Keep source-reported facts distinct from appraisal and interpretation. |
| Represent missingness | Do not replace absent numeric or Boolean values with zero or false. |
| Preserve review state | Do not elevate unreviewed or flagged material into accepted evidence. |
| Validate artifact type | Reject unsupported or misleading output rather than report a false success. |
| Separate acceptance | Engineering test success is not scientific validation. |

```mermaid
flowchart LR
    A[Source evidence] --> B[Structured extraction]
    B --> C[Presence and consistency checks]
    C --> D[Independent appraisal]
    D --> E[Reviewed scientific packet]
    E --> F[Analysis / rendering]
    F --> G[Format and output verification]
    G --> H[Human scientific acceptance]
```

## Isolated repair evidence
The internal combined regression record of 10 December 2026 reports:
| Suite | Baseline | Combined candidate |
|---|---:|---:|
| Targeted checks | 10/18 | 18/18 |
| Selected regression | 24/24 | 24/24 |

The report records 12 passing regression subtests and all 11 original allowlisted source/test hashes unchanged. These selected checks tested two isolated patches together using synthetic fixtures. They did not establish full renderer integration, packaged build parity or scientific validity. A later 13 December functional audit reported unavailable chart dependencies and an unverified reviewed manuscript export. No production or clinical use is claimed.

## Contribution and boundary
Owner-directed scientific integrity requirements and AI-assisted implementation and review. No manuscript, study dataset, commercial reference content, production code or statistical result is published here.
