# PCG_SAO_SEED

**R&D placeholder repository** under UnnatSystems Labs for a planned **seeded, rule-based procedural game builder**.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> **Status: placeholder — no source code committed.** Verified (2026-12-20, `main`): the repository contains exactly **two files** — `LICENSE` (MIT, © 2026 sensation-emperor) and this README. No rule engine, no builder, no manifests, no CI. This 22-file documentation system records the placeholder state, the **scope decision**, and a research-informed build plan.

## Current repository state (verified)

| Item | State |
| --- | --- |
| `LICENSE` | ✅ MIT |
| `README.md` | ✅ Placeholder-described |
| Rule engine / builder source | ❌ Planned, not committed |
| Tests / CI | ❌ Planned |
| Branches | `main` (2 commits: init + README showcase) |

## What the builder is intended to be (scope proposal)

A **seeded, rule-based procedural game builder**: a rule engine (condition → action / rewriting systems or tile automata) driven by a seed, producing game content (rooms, levels, terrain, rulesets) deterministically — a lightweight alternative to ML-based generation, in the spirit of the portfolio's PCG work (cf. PCG_InfiniteRunner).

**Proposed boundaries (in scope):** deterministic seeded generation; rule DSL definition (JSON/YAML or embedded DSL); multiple generators (dungeon, platformer level, ruleset packs); CLI + optional export (JSON/PNG).

**Out of scope unless decided:** ML-based generation, shipped games, editor UX beyond export, networking.

## Key decisions waiting (see [decisions.md](decisions.md))

1. **Implementation language** — Python (fast iteration, portfolio-consistent) vs Rust (performance) vs TypeScript/Node.
2. **Rule-engine formalism** — cellular/tile automata, graph rewriting, or grammar-based (L-systems).
3. **v1 content scope** — dungeons (classic seed-testable) vs platformer levels vs generic ruleset packs.
4. **Determinism contract** — seeded integer RNG + fixed evaluation order.

## Documentation index (this 22-file system)

README · [plan](plan.md) · [roadmap](roadmap.md) · [changelog](changelog.md) · [play-listing](play-listing.md) · [spec-start](spec-start.md) · [spec-data](spec-data.md) · [spec-ux](spec-ux.md) · [spec-delivery](spec-delivery.md) · [spec-visual](spec-visual.md) · [spec-errors](spec-errors.md) · [spec-i18n](spec-i18n.md) · [spec-backend](spec-backend.md) · [spec-ci](spec-ci.md) · [spec-engine](spec-engine.md) · [security](security.md) · [privacy-policy](privacy-policy.md) · [terms-of-service](terms-of-service.md) · [research-log](research-log.md) · [glossary](glossary.md) · [decisions](decisions.md) · [commits](commits.md)

## License

MIT — see [LICENSE](LICENSE).