# Spec — Start & Build (`spec-start.md`)

> Status: **nothing to run yet** — no buildable code. This spec defines the expected path (post ADR-001) and verification criteria.

## 1. Current state

- Clone yields `LICENSE`, `README.md`, and this documentation set only.

## 2. Expected quickstart (Python path, per ADR-001 recommendation)

```bash
git clone https://github.com/sensation-emperor/PCG_SAO_SEED.git && cd PCG_SAO_SEED
pip install -r requirements.txt
python -m saoseed generate --seed 42 --rules packs/dungeon-basic.json --out out/
```

## 3. Verification criteria (when code exists)

1. Same seed → byte-identical output (determinism contract).
2. Golden fixtures pass in CI.
3. CLI exit-code contract (spec-errors) holds.

## 4. Troubleshooting (anticipated)

| Symptom | Cause |
| --- | --- |
| Different outputs for same seed | Rule evaluation order changed — fix contract or version bump |
| Invalid pack errors | Schema validation (ADR-004) |

## 5. First reads

[README.md](README.md) → [decisions.md](decisions.md) → [roadmap.md](roadmap.md)