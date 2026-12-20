# Research Log (`research-log.md`)

> Evidence for `PCG_SAO_SEED`. Part A = audit. Part B = research context. Part C/D = conclusions and limits.

## Part A — Primary-source audit (2026-12-20)

- Repo: `sensation-emperor/PCG_SAO_SEED`, `main`, created 2026-06-28, PUBLIC, MIT LICENSE + README (680 B). No code. 2 commits.

## Part B — Web research context

- **Procedural generation foundations** — seeded PRNG (SplitMix64: https://docs.rs/splitmix64/ and general PCG papers https://www.pcg-random.org/) as the determinism core.
- **L-systems / grammars** — https://en.wikipedia.org/wiki/L-system — grammar-based structure generation; candidate for ADR-002.
- **Cellular automata dungeons** — the classic tile-automata cave-generation pattern (e.g., RogueBasin https://www.roguebasin.com/) — candidate detail pass.
- **Portfolio precedent** — `PCG_InfiniteRunner` (this account) already demonstrates seeded LCG+Perlin generation in-browser; SAO_SEED generalizes the idea to rule packs.

## Part C — Conclusions applied

1. Dungeon-first v1 (ADR-003) gives the smallest golden-testable surface.
2. Grammar + automata hybrid matches established PCG practice (ADR-002).
3. Determinism contract must include **evaluation order**, not just the RNG (ADR-004).

## Part D — Limits

- No code to verify; pre-decision framing only.

## Related
- [decisions.md](decisions.md) · [roadmap.md](roadmap.md)