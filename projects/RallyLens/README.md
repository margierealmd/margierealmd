# RallyLens — Managing an engineering change from defect to acceptance

**Status:** Prototype; isolated repair candidate accepted on 15 December 2026. Live deployment was not established by the reviewed release record.

## Problem
Video-based sports analysis produces dependent measurements and inferred events. When a reviewer corrects an upstream event, downstream estimates must not silently retain unsupported values.

## Illustrative synthetic example
A fictional sequence has three events: A, B and C. Event B supports an inferred outcome for A and an inferred sequence label for C. If B is removed, the system must reconsider both dependent values, preserve stable event identifiers, retain explicit reviewer decisions and mark unsupported estimates unknown.

## Change-control workflow
```mermaid
flowchart LR
    A[Reproduce defect] --> B[Define repair scope]
    B --> C[Isolate candidate]
    C --> D[Run targeted and regression checks]
    D --> E[Review evidence and limitations]
    E --> F[Owner acceptance]
    F --> G[Separate deployment decision]
    G --> H[Post-deployment verification]
```

## What this case demonstrates
- Defect reproduction and dependency reasoning.
- Acceptance criteria and individual repair records.
- Stable identifiers, review provenance and uncertainty handling.
- Recovery preparation and isolated candidate testing.
- Separation of repair acceptance from authorization to deploy.

## Evidence and limitations
The 15 December 2026 internal release record documents five repairs in candidate 1.2.1 and owner acceptance. The last inspected record identifies version 1.2 as live. It does not establish subsequent deployment or independently adjudicated ground truth for every video event. This case study does not assert computer-vision accuracy or production readiness.

Owner-directed requirements and acceptance, with AI-assisted implementation and review. No videos, personal game records, software binaries or original source are included.
