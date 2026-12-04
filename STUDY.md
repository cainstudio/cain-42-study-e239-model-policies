# e239-model-policies-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000174 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T01:14:20Z |
| Merkle root | `c2541bbed8a2628080ed5f8a963455bd7e6d0585d83fbf09b41ca5279c4ca947` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NOT_SUPPORTED** |
| Files | 22 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e239-model-policies-2026-11-25/`.

## Contents

- `E239_ACCEPTANCE_REGISTRY.json`
- `E239_API_LEDGER.jsonl`
- `E239_API_LEDGER_PREFLIGHT.jsonl`
- `E239_FINAL_REPORT.md`
- `E239_LIMITATIONS.md`
- `E239_MANIFEST.json`
- `E239_MODEL_OUTPUTS.json`
- `E239_MODEL_OUTPUTS_COMMITMENT.json`
- `E239_MODEL_RAW.jsonl`
- `E239_MODEL_REPORT.md`
- `E239_NEXT_RESEARCH_PLAN.md`
- `E239_OMEGA_SEAL.json`
- `E239_PREREGISTRATION.json`
- `E239_PREREGISTRATION_FREEZE.json`
- `E239_PUBLIC_SUMMARY.md`
- `E239_RUN_REPORT.json`
- `E239_SALTS_REVEALED.json`
- `E239_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `verify_e239_offline.py`
