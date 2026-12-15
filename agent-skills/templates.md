# Reusable skills — blank customization templates

These templates are original, generic specifications for adapting the portfolio workflows. Fill in the blank fields locally; do not commit personal, patient, employer-confidential or licensed data. They do not require access to the original applications. No runtime, connector or autonomous execution is implied.

## 1. geneXSME — evidence traceability
```text
Research question: [ ]
Authorized source set: [ ]
Inclusion/exclusion criteria: [ ]
Source identity and integrity requirements: [ ]
Extraction schema: [ ]
Appraisal framework and version: [ ]
Review authority: [ ]
Expected deliverable: [ ]
```
Procedure: register authorized evidence; verify identity; extract source-reported facts separately from interpretation; retain provenance; flag missing or conflicting evidence; require review before synthesis.

Blank output:
| Source ID | Evidence location | Reported fact | Interpretation | Review status |
|---|---|---|---|---|
| | | | | |

Acceptance checks: missing or mismatched sources fail closed; a relocated source is not silently substituted; review status is preserved.

## 2. geneXSL — scientific workflow integrity
```text
Research design and question: [ ]
Authorized dataset or document set: [ ]
Data dictionary / extraction fields: [ ]
Missing-value representation: [ ]
Analysis method and rationale: [ ]
Required output format: [ ]
Scientific reviewer: [ ]
Acceptance criteria: [ ]
```
Procedure: retain original evidence; validate type, unit and missingness; separate extraction and appraisal; use only the approved analysis method; verify artifact type and content; record uncertainty and obtain review.

| Variable | Source-reported value | Unit | Missingness / flag | Reviewer decision |
|---|---|---|---|---|
| | | | | |

Acceptance checks: zero is not missing; false is not unknown; flagged data are not silently accepted; unsupported output must not be marked successful. This template does not establish statistical validity.

## 3. Personalized dashboard — requirements
```text
Primary workflow objective: [ ]
User roles: [ ]
Modules and priority: [ ]
Data sources and permissions: [ ]
Layout / navigation: [ ]
Persistent versus temporary data: [ ]
Integration and resource limits: [ ]
Backup and export requirements: [ ]
Acceptance criteria: [ ]
```
Separate UI, privileged actions and storage; grant only necessary permissions; make integrations optional; keep operational data out of demonstrations. See the separate dashboard repository for a blank module register.

## 4. Cerebrum — knowledge and study workflow
```text
Learning objective: [ ]
Authorized reference library: [ ]
Topic taxonomy: [ ]
Review interval / available time: [ ]
Original practice format: [ ]
Mastery measure and limitations: [ ]
Output destination: [ ]
```
Index authorized material; preserve document identity; separate reported evidence from interpretation; identify gaps; generate original retrieval exercises; record results; revise priorities. Do not copy protected question banks.

| Topic | Reference ID | Evidence location | Learning gap | Next review |
|---|---|---|---|---|
| | | | | |

Acceptance checks: refresh does not create duplicates; missing references are flagged; a small practice sample does not prove mastery.

## 5. Cerebellum — opportunity and competency preparation
```text
Target role or competency: [ ]
Authorized profile / experience evidence: [ ]
Role criteria: [ ]
Competency rubric: [ ]
Practice drill and time limit: [ ]
Feedback format: [ ]
Human approval gate: [ ]
```
Map requirements to verified evidence; identify unsupported claims and gaps; design practice drills; record rubric-based feedback; retain applicant approval of all external communication.

| Criterion | Evidence | Gap | Practice task | Feedback |
|---|---|---|---|---|
| | | | | |

Acceptance checks: no invented credentials; no unauthorized submission; distinguish a practice score from professional competence.

## 6. Agent skill authoring — generic contract
```text
Skill name: [ ]
Description / activation conditions: [ ]
Out-of-scope conditions: [ ]
Authoritative sources and versions: [ ]
Allowed inputs and tools: [ ]
Prohibited actions: [ ]
Workflow steps: [ ]
Output schema: [ ]
Evidence requirements: [ ]
Failure / escalation states: [ ]
Human approval authority: [ ]
Synthetic test cases: [ ]
Version and change history: [ ]
```
Use the same contract for project management, software documentation, independent audit, interview preparation and study preparation. For reporting-guideline review, specify the eligible study design, controlling guideline/version, evidence-location rules and permitted completeness labels. Do not conflate reporting completeness with study quality or create a composite score without a justified instrument. Do not redistribute guideline text without reviewing rights.

## 7. PickleDocs — review and export workflow
```text
Operational objective: [ ]
Authorized participant identifier scheme: [ ]
Required record fields: [ ]
Duplicate / consistency rules: [ ]
Disputed-record process: [ ]
Approver role: [ ]
Export schema: [ ]
External submission permissions: [ ]
Receipt and retry policy: [ ]
```
Validate completeness and consistency; hold disputed records; request human approval; export only approved records; submit externally only where authorized and supported; distinguish export, submission and external verification.

| Batch ID | Validation | Approval | Export | Submission receipt | Verification |
|---|---|---|---|---|---|
| | | | | | |

Acceptance checks: inconsistent records cannot advance; no duplicate submission after retry; external verification requires a receipt or authoritative status. This is a design template only; no external integration is claimed.
