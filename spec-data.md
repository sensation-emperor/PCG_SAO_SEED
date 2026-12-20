# Spec — Data (`spec-data.md`)

> Intended data structures (no code yet — forward contract).

## 1. Rule packs (input)

JSON schema (proposed in [spec-engine.md](spec-engine.md) §3): `schema_version`, `name`, structure rules (grammar productions), detail rules (cellular), tileset. Pack files ship in `packs/`.

## 2. Generated content (output)

- Tile grid (2D array of tileset codes) + content graph (rooms, connections, entities).
- JSON export (canonical) + optional PNG preview.

## 3. Determinism storage

- Golden fixtures: seed → SHA-256 of canonical JSON output, stored in `tests/golden/`.

## 4. Privacy classification

None: purely synthetic content; no personal data, no telemetry ([privacy-policy.md](privacy-policy.md)).

## Related
- [spec-engine.md](spec-engine.md) §2–3 · [decisions.md](decisions.md) ADR-004