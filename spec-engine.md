# Spec — Engine (`spec-engine.md`)

> Intended engine design (no code yet — design contract).

## 1. Proposed pipeline

```
rules pack (JSON) + seed → PRNG (SplitMix64)
  → Grammar/structure pass (rooms, connections)        [ADR-002]
  → Tile-automata detail pass (walls, features)
  → Content graph + tile grid → Export (JSON/PNG)
```

## 2. Determinism contract

- Seed + rules pack version + **evaluator version** = identical output (SHA-256 golden).
- Evaluation order explicitly part of the contract (documented in rule-pack schema).

## 3. Rule-pack schema (proposed)

```json
{
  "schema_version": 1,
  "name": "dungeon-basic",
  "structure_rules": [ ... grammar productions ... ],
  "detail_rules": [ ... cellular rules ... ],
  "tileset": { "floor": ".", "wall": "#", ... }
}
```

## 4. Test matrix (when code exists)

1. Same seed → byte-identical output (golden fixtures).
2. Different seeds → different outputs (sampling check).
3. Schema validation errors for malformed packs.
4. Export round-trip (JSON → importable content).
5. CLI exit codes ([spec-errors.md](spec-errors.md)).

## Related
- [decisions.md](decisions.md) ADR-002/004 · [spec-data.md](spec-data.md)