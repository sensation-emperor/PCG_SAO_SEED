# Spec — UX (`spec-ux.md`)

> Intended user experience (no code yet).

## 1. Primary surface: CLI (v1)

| Command | Purpose |
| --- | --- |
| `generate --seed N --rules pack.json [--out dir]` | Produce content |
| `list-rules` | Show installed rule packs |
| `verify-seed --seed N --rules pack.json` | Replay + report hash |

Scriptable, deterministic; progress to stderr; silence on success.

## 2. Secondary: previews

- ASCII grid preview in terminal; PNG render export for human inspection.

## 3. UX contract

| Principle | Detail |
| --- | --- |
| Predictable | Seed + pack version → identical content |
| Verifiable | `verify-seed` prints canonical hash |
| Clear errors | Exit-code contract ([spec-errors.md](spec-errors.md)) |
| No GUI friction | Headless by design |

## Related
- [spec-errors.md](spec-errors.md) · [roadmap.md](roadmap.md) Phase 1–2