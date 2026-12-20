# Plan — `PCG_SAO_SEED`

> Scope, objectives, boundaries, status — for the intended seeded rule-based procedural game builder. Current state first: **empty placeholder**.

## 1. Current state (verified)

- 2 files on `main`: `LICENSE` (MIT) + `README.md`. No code/CI/tests.
- 2 commits (2026-06-28 init; 2026-12-18 README showcase).

## 2. Original vision

A deterministic, seed-driven rule-based game-content builder: define rules once, generate infinite consistent content variants, replay any seed — the "SAO SEED" concept (seeded worlds) applied to procedural game building.

## 3. Objectives (proposed)

1. Rule DSL + evaluator (per ADR-002 formalism).
2. Seeded deterministic generators (dungeon / level / generic packs per ADR-003).
3. CLI: `generate --seed N --rules pack.json --out dir`.
4. Export: JSON content + optional PNG preview.
5. Golden-fixture tests for seed determinism.

## 4. Boundaries (proposed)

**In scope:** local generators, CLI, tests, docs.
**Out of scope (decision required):** shipped games, ML gen, editor GUI, cloud.

## 5. Requirements & status (planned unless noted)

| # | Requirement | Status |
| --- | --- | --- |
| R1 | Rule DSL schema + parser | ❌ |
| R2 | Rule evaluator engine | ❌ |
| R3 | Seeded PRNG + determinism | ❌ |
| R4 | Generators (dungeon/level/pack) | ❌ |
| R5 | CLI | ❌ |
| R6 | Export (JSON/PNG) | ❌ |
| R7 | Tests + golden fixtures | ❌ |
| R8 | CI | ❌ |
| R9 | LICENSE | ✅ MIT |
| R10 | README | ✅ placeholder |

## 6. Success criteria for this documentation set

22/22 on `main`; placeholder state explicit; decisions actionable; nothing claims implementation.

## 7. Related

- [decisions.md](decisions.md) · [roadmap.md](roadmap.md) · [research-log.md](research-log.md)