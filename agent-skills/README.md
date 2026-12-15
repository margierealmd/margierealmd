# Agent and skill design library

These are newly authored, public-facing workflow specifications inspired by the owner's existing agent and dashboard designs. They are **not** exports of the original private agents or installed skill files, and are not claims of autonomous execution or tested integrations.

| Specification | Purpose |
|---|---|
| [Cerebrum](cerebrum.md) | Evidence-grounded study and knowledge workflow |
| [Cerebellum](cerebellum.md) | Recruitment and opportunity triage |
| [Engineering review](engineering-review.md) | Project management, documentation, verification and release control |

## Common contract
Each workflow defines purpose, inputs, permissions, outputs, verification and escalation. Use only authorized sources; distinguish observed facts, inferences and unknowns; record failed checks; ask for human decisions at consequential boundaries. Do not include private memories, credentials, proprietary source material or personal datasets.

These specifications require an implementing agent and environment to be executable. They are documentation templates, not installed plugins.

## Customize and review
- [Blank customization templates](templates.md)
- [Evidence-bounded skill audit](audit.md)
