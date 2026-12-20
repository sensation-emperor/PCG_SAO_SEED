# Security (`security.md`)

> Threat review for `PCG_SAO_SEED`: no code exists — the value here is the forward contract.

## 1. Current state

- Zero code → zero surface.

## 2. Forward security contract (when code lands)

| # | Area | Requirement |
| --- | --- | --- |
| S1 | Network | No listeners; no outbound calls |
| S2 | Supply chain | Pinned deps; review pinned versions periodically |
| S3 | Rule-pack input | **Strict schema validation** (rule packs are code-like: no arbitrary code execution paths, no path traversal in pack-declared file/asset references) |
| S4 | CLI input | Seed/size/step bounds validation |
| S5 | Reporting | `SECURITY.md` (GitHub private advisories) at first code commit |

## 3. Posture

Placeholder: none. Code: local + validated packs + pinned deps = low; determinism tests double as safety nets.

## Related
- [privacy-policy.md](privacy-policy.md) · [spec-engine.md](spec-engine.md)