# ksr21-supreme-meta-improver-2026-12-02

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000001639 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-02T11:27:52Z |
| Merkle root | `9e76c2628299b0292505befd83646e82756824544a7ef2168f44d1a7e6dec894` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NO REGRESSION** |
| Files | 29 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr21-supreme-meta-improver-2026-12-02/`.

## Contents

- `KSR21_ADVERSARIAL_REPORT.json`
- `KSR21_COST_LEDGER.json`
- `KSR21_EVAL_C1.json`
- `KSR21_EVAL_C2.json`
- `KSR21_FINAL_VERIFICATION.json`
- `KSR21_FORENSIC_BASELINE.json`
- `KSR21_FORENSIC_BASELINE.md`
- `KSR21_FREEZE.json`
- `KSR21_HYPOTHESES.json`
- `KSR21_NEGATIVE_RESULTS.json`
- `KSR21_NEXT_BOTTLENECK.md`
- `KSR21_PREREGISTRATION.json`
- `KSR21_RECURSION_COMPARISON.json`
- `KSR21_REGRESSION_REPORT.json`
- `KSR21_REPORT.json`
- `KSR21_REPORT.md`
- `KSR21_REPRODUCIBILITY_REPORT.json`
- `KSR21_RESULTS.json`
- `KSR21_REVEALED_SALTS.json`
- `KSR21_ROWS_C1.json`
- `KSR21_ROWS_C2.json`
- `KSR21_SALT_COMMITMENT.json`
- `KSR21_TAMPER_REPORT.json`
- `KSR21_TRANSFER_REPORT.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBKEY.hex`
- `SIGNATURE.json`
- `verify_ksr21_offline.py`
