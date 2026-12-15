# geneXSME — Evidence traceability and subject-matter workflow

**Status:** Research workflow prototype; documentation-only case study. No research corpus or operational implementation is distributed.

## Problem
A subject-matter workflow must distinguish retrieved evidence from interpretation, preserve its provenance, and avoid silently substituting another source when a reference becomes unavailable.

## Design
```mermaid
flowchart TD
    A[Question and scope] --> B[Registered evidence]
    B --> C[Source identity and integrity check]
    C -->|Verified| D[Structured extraction]
    C -->|Missing or inconsistent| E[Blocked / human review]
    D --> F[Independent appraisal]
    F --> G[Reviewed synthesis]
```

## Example decision: recover a relocated reference without changing evidence
A synthetic source is registered with an identifier and a content fingerprint. When the original location is unavailable, a candidate replacement is accepted only when it matches the registered identity, allowed location and fingerprint. Otherwise the request fails closed. The proposed read-time recovery avoids silently mutating the source registry or review status.

## Verification record
The internal 13 December 2026 isolated repair record reports:
| Check | Baseline | Candidate |
|---|---:|---:|
| Targeted reference checks | 7/10 | 10/10 |
| Project regression checks | 13/13 | 13/13 |

The record reports all 14 allowlisted original source hashes unchanged. The candidate was tested with synthetic references; it was not merged or deployed. Combined repair regression, actual document navigation, concurrent-change handling and index/cache consistency remained open.

## Contribution and boundary
Owner-directed evidence requirements and acceptance criteria, with AI-assisted engineering and review. This original portfolio summary contains no source corpus, licensed articles, operational database, actual reference paths or proprietary implementation. It is not a validated research service.
