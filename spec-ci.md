# Spec — CI (`spec-ci.md`)

> Intended CI (ADR-005): **none exists yet**; define once code lands.

| Job | Purpose | Notes |
| --- | --- | --- |
| unit | Language-standard test runner (pytest for Python path) | Fast |
| golden | Seed → hash fixtures across seeds 1..20 | Determinism regression net |
| schema | Validate all `packs/*.json` against the schema | Pack hygiene |
| lint | Ruff (Python) or equivalent | Cheap |

No GPU needs — hosted runners suffice (unlike the sibling GPU-Civilization repo).

## Success criteria

PRs green ≤ 10 min; golden hash changes require explicit fixture updates with documented reasons.

## Related
- [decisions.md](decisions.md) ADR-005 · [roadmap.md](roadmap.md) #8