# Spec — Delivery (`spec-delivery.md`)

> Intended delivery (no artifacts yet).

| Aspect | Intended |
| --- | --- |
| Distribution | GitHub source + tagged releases with CLI and pack gallery |
| Dependencies | Pinned (`requirements.txt` / lockfile or Cargo.lock per ADR-001) |
| Releases | Semantic tags + changelog + gallery screenshots |
| Hosting | None — local tool |

Reproducibility contract: clean checkout + pinned deps reproduces deterministic outputs.

## Related
- [spec-start.md](spec-start.md) · [roadmap.md](roadmap.md) Phase 3