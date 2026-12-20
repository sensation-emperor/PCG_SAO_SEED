# Spec — Errors (`spec-errors.md`)

> Intended error contract (no code yet).

| Exit code | Meaning |
| --- | --- |
| 0 | Success |
| 1 | Usage error (bad flags/seed format) |
| 2 | Invalid rule pack (schema violation) |
| 3 | Generation failure (evaluator error) |
| 4 | Export/write failure |

Principles: never silent; stderr diagnostics; `--help` documents exit codes; determinism violations abort (exit 3) rather than degrade.

## Related
- [spec-ux.md](spec-ux.md) · [spec-engine.md](spec-engine.md) §4