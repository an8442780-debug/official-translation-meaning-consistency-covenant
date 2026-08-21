# Official Translation Meaning Consistency Covenant — E2E Evidence

Date: 2026-08-21
Network: Studionet
RPC: https://studio.genlayer.com/api
Contract: `0x3932ACf92ef396edb63aDA1E347082187931fAaA`
Explorer base checked reachable: https://explorer-studio.genlayer.com
Explorer transaction route pattern checked: `/tx/<transaction-hash>`

## Security constraints

- Did not read or use `E:\Intelligent Contracts\Rule\.ic-deployer-password.txt`.
- Evidence note: external/on-chain Studionet write transactions were executed by Codex with the active unlocked GenLayer account during continuous execution after PRE-DEPLOY approval. No separate transaction-by-transaction user approval was requested before those writes.

## Final artifact hashes

- `SPECIFICATION.md`: `574DC5E989AE1E55E01DD1E0D888B752F16CA3156D56814B1660E57959EFBACF`
- `contracts/official_translation_meaning_consistency_covenant.py`: `F411C1C225B40F517967F9F7DE2969BCE2AD0E9B023B805A305BD597A3B68454`
- `tests/test_official_translation_meaning_consistency_covenant.py`: `31EAB299910530E54E117AB3A3823EE40FF6834E77BBE2CCACB3369F2536C51A`

## Local/direct/validator tests

- GenVM lint: PASS before deploy.
- Direct Mode tests under Python 3.12 via `uv run --python 3.12 --with pytest --with genlayer-test pytest tests/test_official_translation_meaning_consistency_covenant.py -v`: PASS before deploy.
- Direct tests covered registration, duplicate validation, URL restrictions, language validation, permissionless assessment, owner-only reassessment, every status/bit combination, identity ambiguity, style-only preservation, malformed model fail-closed behavior, digest drift, prompt injection boundary, HTTP failure, replay idempotency, reassessment history, and validator dissent.

## PRE-DEPLOY dual review

Anonymous co-review result:

- `DOCUMENT BASELINE ACKNOWLEDGED: OTMCC-DOCBASE-20260821-PREDEPLOY`
- `INDEPENDENT VERIFICATION: PASS`
- `DEBATE: AGREED`
- `PRE-DEPLOY VERDICT: ANONYMOUS REVIEW APPROVED - PRE-DEPLOY`
- `FINDINGS: None`

## Deployment evidence

- Deploy transaction: `0x9eb01e99f66d328efaaf757ee58e85fb46a95f56d39ad3f53f56052a98911b5f`
- Final receipt: `status_name: FINALIZED`
- Consensus/result: `result_name: MAJORITY_AGREE`, `result: 6`
- Contract address: `0x3932ACf92ef396edb63aDA1E347082187931fAaA`
- Deployed schema readback: PASS; exposed exact write methods `register_translation_pair`, `assess_translation`, `reassess_translation` and view methods `read_translation_status`, `read_notice_identity`, `read_assessment`.
- Deployed code readback: PASS; readback code matched the local deployed source hash target `F411C1C225B40F517967F9F7DE2969BCE2AD0E9B023B805A305BD597A3B68454`.

## E2E fixtures

### Happy-path official pair

- ID: `e2e-preserved-20260821`
- Notice ID: `EU-FLAG-20260821`
- Source URL: `https://european-union.europa.eu/principles-countries-history/symbols/european-flag_en`
- Source visible-text SHA-256: `c26df3c1e095c50e946fcdcffb9ee3e6d1c9a7e26c426374920b8dddad68832b`
- Translation URL: `https://european-union.europa.eu/principles-countries-history/symbols/european-flag_fr`
- Translation visible-text SHA-256: `215805487ed86f958d2a2725c7b1a09b70ab06f6d512021e6043b7f1d841a074`
- Identity hash: `022a6b10187ab8c0b27c99e2d1550bf9f2d45b97bacb1921eaf10f6c35cecf10`

### Mismatch/counterexample pair

- ID: `e2e-mismatch-20260821`
- Notice ID: `EU-MISMATCH-20260821`
- Source URL: `https://european-union.europa.eu/institutions-law-budget/euro/design_en`
- Source visible-text SHA-256: `f3eabb2d2b4f98fafbdb2b497297185175757ea026c7ac852ca46d91b91153ba`
- Translation URL: `https://european-union.europa.eu/principles-countries-history/symbols/european-flag_fr`
- Translation visible-text SHA-256: `215805487ed86f958d2a2725c7b1a09b70ab06f6d512021e6043b7f1d841a074`
- Identity hash: `297822ae761294d76c7235c7fd450587de38a14b9f2ce82f714bf7634039a129`

### Transition/reassessment pair

- ID: `e2e-transition-20260821`
- Notice ID: `EU-TRANSITION-20260821`
- Source and translation URLs/hashes: same EU flag English/French official pair as happy path.
- Initial identity hash: `67a0c69a30609ca80d2c906f14918e9163124f1077009c9bec15bf1c8b813dd0`
- Reassessment identity hash: `c1fe3ef244a2c6c9d137991e8de7ad6f1afdfd28a79a7312350c30ff84f0b32a`

## E2E transaction receipts and readbacks

### Happy-path workflow

1. Register happy pair
   - Tx: `0x2dbdf0616e4281f45f72c42bd022bfe2255903f0e2cea7354c08d2a2f9bf59a5`
   - Finality/result: `FINALIZED`, `MAJORITY_AGREE`
2. Assess happy pair
   - Tx: `0x7dcfa371d13601aef0b5499af8e1e23863ce2813e3ce73616071cca27c6db71c`
   - Finality/result: `FINALIZED`, `MAJORITY_AGREE`
   - Note: GenVM emitted non-fatal storage pickling warning during nondet storage read.
3. Readback
   - `read_translation_status e2e-preserved-20260821` → `[ 'MEANING_PRESERVED', 0, 0, 0, 1 ]`
   - `read_notice_identity e2e-preserved-20260821` → `[ 'EU-FLAG-20260821', 'en', 'fr', '022a6b10187ab8c0b27c99e2d1550bf9f2d45b97bacb1921eaf10f6c35cecf10', 1 ]`
   - `read_assessment e2e-preserved-20260821 1` → `[ 'MEANING_PRESERVED', 0, 0, 0, 'MEANING_PRESERVED' ]`

### Negative/counterexample workflow

1. Register mismatch pair
   - Tx: `0xc8339530ab9e0a74d2d8bfc361cc35a08d740c60c5b7985fafaf6e6fce741ca5`
   - Finality/result: `FINALIZED`, `MAJORITY_AGREE`
2. Assess mismatch pair
   - Tx: `0x7e8d0e90b1ce9706519e0495f949a7d9b936c166f0ddc0d8cb20002910677625`
   - Finality/result: `FINALIZED`, `MAJORITY_AGREE`
3. Readback
   - `read_translation_status e2e-mismatch-20260821` → `[ 'UNRESOLVED', 0, 0, 0, 1 ]`
   - `read_assessment e2e-mismatch-20260821 1` → `[ 'UNRESOLVED', 0, 0, 0, 'UNRESOLVED' ]`

### Authorization failure

1. Unauthorized account attempted reassessment of happy-path record
   - Account: `cpc-unauthorized-20260813`
   - Address: `0x458766D23AE2a78a89d09E19D9a06690a5586607`
   - Tx: `0x68795687746315d8a410ae3d6c0d6d4127b1e2810946bc688b6892ad7a7e89ec`
   - Finality/result: `FINALIZED`, `MAJORITY_AGREE`
   - Rollback payload: `only the record owner may modify this record`
2. Post-failure state readback unchanged
   - `read_translation_status e2e-preserved-20260821` → `[ 'MEANING_PRESERVED', 0, 0, 0, 1 ]`
   - `read_assessment e2e-preserved-20260821 1` → `[ 'MEANING_PRESERVED', 0, 0, 0, 'MEANING_PRESERVED' ]`
   - `read_notice_identity e2e-preserved-20260821` → `[ 'EU-FLAG-20260821', 'en', 'fr', '022a6b10187ab8c0b27c99e2d1550bf9f2d45b97bacb1921eaf10f6c35cecf10', 1 ]`

### Stale revision failure

1. Owner attempted reassessment of happy-path record with stale prior revision `0`
   - Tx: `0xb7eb3405cc8558affd3527627988c4816e63805072233795e2ef235bff461f18`
   - Finality/result: `FINALIZED`, `MAJORITY_AGREE`
   - Rollback payload: `reassessment requires the exact assessed prior revision`
2. Post-failure state readback unchanged
   - `read_translation_status e2e-preserved-20260821` → `[ 'MEANING_PRESERVED', 0, 0, 0, 1 ]`
   - `read_assessment e2e-preserved-20260821 1` → `[ 'MEANING_PRESERVED', 0, 0, 0, 'MEANING_PRESERVED' ]`
   - `read_notice_identity e2e-preserved-20260821` → `[ 'EU-FLAG-20260821', 'en', 'fr', '022a6b10187ab8c0b27c99e2d1550bf9f2d45b97bacb1921eaf10f6c35cecf10', 1 ]`

### Invalid transition failure

1. Register transition record
   - Tx: `0x3f8c6115c4d24c4d0aaba8402da0c2e9cc65be3ca6206b8eb096851bd12d3b04`
   - Finality/result: `FINALIZED`, `MAJORITY_AGREE`
2. Pre-assessment readback
   - `read_translation_status e2e-transition-20260821` → `[ '', 0, 0, 0, 1 ]`
   - `read_notice_identity e2e-transition-20260821` → `[ 'EU-TRANSITION-20260821', 'en', 'fr', '67a0c69a30609ca80d2c906f14918e9163124f1077009c9bec15bf1c8b813dd0', 1 ]`
3. Attempt reassessment before any assessment exists
   - Tx: `0x4fcaf87b938847e79b34055a1e99a74cc4448c5b649cfc358eb5509347950332`
   - Finality/result: `FINALIZED`, `MAJORITY_AGREE`
   - Rollback payload: `reassessment requires the exact assessed prior revision`
4. Post-failure readback unchanged
   - `read_translation_status e2e-transition-20260821` → `[ '', 0, 0, 0, 1 ]`
   - `read_notice_identity e2e-transition-20260821` → `[ 'EU-TRANSITION-20260821', 'en', 'fr', '67a0c69a30609ca80d2c906f14918e9163124f1077009c9bec15bf1c8b813dd0', 1 ]`

### Duplicate registration edge case

1. Attempt duplicate registration of happy-path ID
   - Tx: `0x61e37d83936beddc86cbaaca1f3a3bd9cce08e61a47900931029eac20ec5892e`
   - Finality/result: `FINALIZED`, `MAJORITY_AGREE`
   - Rollback payload: `translation record already exists`

### Reassessment success and history retention

1. Assess transition record
   - Tx: `0x6751dc131eb46b0f7100f8e52e9d497565ea74347f853e43738757bbe0bebac9`
   - Finality/result: `FINALIZED`, `MAJORITY_AGREE`
   - Readback after assessment:
     - `read_translation_status e2e-transition-20260821` → `[ 'MEANING_PRESERVED', 0, 0, 0, 1 ]`
     - `read_assessment e2e-transition-20260821 1` → `[ 'MEANING_PRESERVED', 0, 0, 0, 'MEANING_PRESERVED' ]`
     - `read_notice_identity e2e-transition-20260821` → `[ 'EU-TRANSITION-20260821', 'en', 'fr', '67a0c69a30609ca80d2c906f14918e9163124f1077009c9bec15bf1c8b813dd0', 1 ]`
2. Valid reassessment of transition record
   - Tx: `0xfb6196a5e16b351c66f5a41afc440735ad1ab4dbbe98b91dfafe7ddb5b0b7433`
   - Finality/result: `FINALIZED`, `MAJORITY_AGREE`
   - Readback after reassessment:
     - `read_translation_status e2e-transition-20260821` → `[ 'MEANING_PRESERVED', 0, 0, 0, 2 ]`
     - `read_notice_identity e2e-transition-20260821` → `[ 'EU-TRANSITION-20260821', 'en', 'fr', 'c1fe3ef244a2c6c9d137991e8de7ad6f1afdfd28a79a7312350c30ff84f0b32a', 2 ]`
     - `read_assessment e2e-transition-20260821 1` → `[ 'MEANING_PRESERVED', 0, 0, 0, 'MEANING_PRESERVED' ]`
     - `read_assessment e2e-transition-20260821 2` → `[ 'MEANING_PRESERVED', 0, 0, 0, 'MEANING_PRESERVED' ]`

## E2E completion gate

E2E COMPLETION GATE: PASS

Reason: all required Studionet workflows ran on exact deployed revision `0x3932ACf92ef396edb63aDA1E347082187931fAaA`; every write transaction listed above reached `status_name: FINALIZED` with `result_name: MAJORITY_AGREE`; success and rollback results were inspected; authoritative state readbacks were performed after success and failure cases; pre/post failure state was checked unchanged; deployed schema/code readback was checked.