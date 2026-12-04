# e422x-colony-signal-2026-11-27

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** The colony's own signal: allocation under a captured auditor, published negative.

| | |
|---|---|
| OMEGA seal | OMEGA-000000603 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-27T17:31:20Z |
| Merkle root | `46249f61260aa4024f5ae71dc47baa5f6ddf0c29336195e1f5a1fd6113e65009` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NOT_SUPPORTED** |
| Files | 38 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e422x-colony-signal-2026-11-27/`.

## Contents

- `E422-X_AUDIT_BLOCKS.json`
- `E422-X_DEVIATIONS.json`
- `E422-X_EXTERNAL_REVIEW_STATUS.json`
- `E422-X_FINAL_REPORT.md`
- `E422-X_LIMITATIONS.md`
- `E422-X_MANIFEST.json`
- `E422-X_NEXT_PLAN.md`
- `E422-X_OMEGA_SEAL.json`
- `E422-X_PREREGISTRATION.json`
- `E422-X_PREREGISTRATION_FREEZE.json`
- `E422-X_PUBLIC_SUMMARY.md`
- `E422-X_RUN_REPORT.json`
- `E422-X_SALT_REVEALED.json`
- `E422-X_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `checkpoints/01-primary-none.json`
- `checkpoints/02-primary-claimed.json`
- `checkpoints/03-primary-reread8.json`
- `checkpoints/04-primary-disagree.json`
- `checkpoints/05-primary-disagree_captured.json`
- `checkpoints/06-replication-none.json`
- `checkpoints/07-replication-claimed.json`
- `checkpoints/08-replication-reread8.json`
- `checkpoints/09-replication-disagree.json`
- `checkpoints/10-replication-disagree_captured.json`
- `memory/primary-claimed.json`
- `memory/primary-disagree.json`
- `memory/primary-disagree_captured.json`
- `memory/primary-none.json`
- `memory/primary-reread8.json`
- `memory/replication-claimed.json`
- `memory/replication-disagree.json`
- `memory/replication-disagree_captured.json`
- `memory/replication-none.json`
- `memory/replication-reread8.json`
- `verify_e422x_offline.py`
