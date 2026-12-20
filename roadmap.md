# Roadmap — `PCG_SAO_SEED`

> From placeholder to first generator. **Phase 0 = decisions** (blocking).

## Phase 0 — Decisions (blocking)

| # | Item | Note |
| --- | --- | --- |
| 1 | Language (ADR-001): Python (fast; portfolio-consistent) / Rust (speed) / TS | Recommendation: Python for rule-DSL iteration; Rust only if perf becomes the point |
| 2 | Rule formalism (ADR-002): automata / L-system/grammar / graph rewriting | Dungeon-friendly choice: tile automata + grammar hybrid |
| 3 | v1 content (ADR-003): dungeons first | Smallest testable golden-fixture surface |
| 4 | Determinism contract (ADR-004) | Seeded integer RNG; documented evaluation order |

## Phase 1 — Foundation

| # | Item |
| --- | --- |
| 5 | Project scaffold + rule-pack schema (JSON) |
| 6 | Seeded PRNG (SplitMix64) + golden fixtures (seed → hash) |
| 7 | Rule evaluator (v1: dungeon automata) |
| 8 | CLI + JSON export; CI (build + pytest/goldens) |

## Phase 2 — Generators & previews

| # | Item |
| --- | --- |
| 9 | Platformer-level generator (ruleset pack) |
| 10 | PNG preview exporter (Pillow for Python path) |
| 11 | Rule-pack library (3+ curated packs with docs) |

## Phase 3 — Polish

| # | Item |
| --- | --- |
| 12 | `--diff seedA seedB` comparisons; seed-replay CLI |
| 13 | Docs refresh, release tag, gallery output |

## Deferred (needs decision)

- Editor GUI, ML generation, shipped games.

## Dependency view

```
Phase 0 (decisions) → Phase 1 (schema+engine+CI) → Phase 2 (generators) → Phase 3 (polish)
```

## Related
- [plan.md](plan.md) · [decisions.md](decisions.md) · [spec-ci.md](spec-ci.md)