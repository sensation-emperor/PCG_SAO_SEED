# Decisions (`decisions.md`)

> ADRs for `PCG_SAO_SEED` — all open, decisions required before code. Status: ⏳ Pending · 🔬 Proposed · ✅ Accepted.

## ADR-001 — Implementation language (PENDING)
- **Options:** Python (fast iteration, matches portfolio ML/PCG repos, richest PCG libs), Rust (performance), TypeScript (web-exports).
- **Recommendation:** Python for v1 (rule DSL + fixtures are expressiveness-bound, not perf-bound); Rust later if generation speed becomes the product.

## ADR-002 — Rule-formalism (PENDING)
- **Options:** (a) tile/automata (cellular) — great for dungeons; (b) grammar/L-system — great for structure; (c) graph rewriting — expressive, more work.
- **Recommendation:** hybrid: grammar for structure, tile automata for detail (dungeon packs already prove this pattern).

## ADR-003 — v1 content scope (PENDING)
- **Recommendation:** dungeon generation first — smallest well-defined, testable surface (golden fixtures trivially checkable).

## ADR-004 — Determinism contract (PENDING)
- Seeded integer RNG (SplitMix64) + **documented evaluation order** (rule application order = part of the seed contract). Golden tests: seed → SHA-256 of output.

## ADR-005 — CI posture (PROPOSED)
- Hosted-runner CI: unit + golden tests. No GPU needs.

## ADR-006 — Placeholder honesty (ACCEPTED)
- README and docs state placeholder status plainly; no implied implementation.

## Decision index

| ADR | Topic | Status |
| --- | --- | --- |
| 001 | Language | ⏳ |
| 002 | Rule formalism | ⏳ |
| 003 | v1 scope | ⏳ |
| 004 | Determinism | ⏳ |
| 005 | CI | 🔬 |
| 006 | Placeholder honesty | ✅ |

## Related
- [roadmap.md](roadmap.md) Phase 0 · [research-log.md](research-log.md)