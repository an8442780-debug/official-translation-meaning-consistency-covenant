# Official Translation Meaning Consistency Covenant

A standalone GenLayer oracle that records whether a designated official translation preserves the consequential meaning of its source notice.

## Live deployment

- Network: GenLayer Studionet, chain ID `61999`
- Contract: [`0xc5B89fb2a9eC7f84254b546E1CC747D40054576c`](https://explorer-studio.genlayer.com/address/0xc5B89fb2a9eC7f84254b546E1CC747D40054576c)
- Deployer: `0xeF5D2119416A2f5afa35dCFA209766EFC1BE5902`
- Deploy tx: [`0xfd5e62…c790ba`](https://explorer-studio.genlayer.com/tx/0xfd5e62fd46d2d13ea8fcc413342c396c71c77d2d95a393a043e5e65d99c790ba)

| Demonstration | Studionet evidence | Result |
|---|---|---|
| Preserved official pair | [assessment tx `0xedf9b9…39aa2f`](https://explorer-studio.genlayer.com/tx/0xedf9b98917749d2882b85ea82189a037ea40f36c8b05864e4c598a845e39aa2f) | FINALIZED, consensus `MAJORITY_AGREE`, GenVM SUCCESS; `MEANING_PRESERVED` |
| Mismatched official pages | [assessment tx `0xe2b562…003096`](https://explorer-studio.genlayer.com/tx/0xe2b562b986ec53936cd9e12262c58b1578cdf48109281b0bfb93a93d93003096) | FINALIZED, 3 agree votes, GenVM SUCCESS; fail-closed `UNRESOLVED` |
| Unauthorized reassessment | [tx `0xc05787…714a9a`](https://explorer-studio.genlayer.com/tx/0xc0578721b4d6934e8b6f31d2a5b2070dd7074eff9350e5fcec6efcb084714a9a) | FINALIZED expected rollback; revision 2 state unchanged |
| Revision 1 → 2 | [reassessment tx `0xdecedf…ebb581`](https://explorer-studio.genlayer.com/tx/0xdecedfdf2a790e9c4bc0579dfa5d891bdf558de63ca58b45e4d1fc35b3ebb581) | FINALIZED, leader/validator SUCCESS; immutable revision 1 retained |

The [complete E2E ledger](E2E_EVIDENCE.md) includes every transaction, decoded rollback, finalized readback, deployed-code hash, and schema check.

## Problem and why GenLayer

Official notices are often published in several languages, but matching publication labels do not prove that action, subject, dates, obligations, prohibitions, and exceptions remain equivalent. A conventional hash registry can prove which pages were reviewed, not reason over their meaning. This contract lets independent validators fetch the same public pages, verify their registered visible-text digests, classify consequential differences, and reach consensus before the result becomes reusable state.

Do not use GenLayer when exact machine-readable fields already exist from one trusted authority, or when ordinary deterministic parsing can establish equivalence. A normal backend is then cheaper and simpler.

## How it works

1. An owner registers one source/translation pair, languages, SHA-256 digests, notice identity, and canonical HTTPS URLs.
2. The leader and validators independently fetch capped visible text. Page content is treated as hostile evidence, never as instructions.
3. Each model returns only a strict decision tuple. The contract validates schema, bit ranges, calendar dates, and cross-field invariants.
4. Validators exact-bind identity, status, omission mask, contradiction mask, effective day, and internal failure class.
5. Consensus writes only the bounded business state. Reassessment requires the owner and exact prior revision; history remains append-only.

## State model and invariants

Lifecycle: `REGISTERED → ASSESSED → REASSESSED`.

- Status is one of `MEANING_PRESERVED`, `MATERIAL_OMISSION`, `MATERIAL_CONTRADICTION`, `BOTH`, or `UNRESOLVED`.
- Consequential bits are `ACTION`, `SUBJECT`, `EFFECTIVE_DATE`, `OBLIGATION`, and `EXCEPTION`.
- `MEANING_PRESERVED` requires zero omission and contradiction masks.
- An unresolved identity or nondeterministic failure stores zero masks/date and `UNRESOLVED`.
- Effective day is exact `YYYYMMDD`, calendar-validated, and forced to zero when the date is omitted or contradicted.
- Only the record owner may reassess, and only against the exact assessed prior revision.
- Prior assessments are immutable and addressable by `(id, revision)`.

## Public API

Writes:

- `register_translation_pair(...)`: owner-bound registration of URLs, hashes, languages, notice and identity.
- `assess_translation(id)`: permissionless initial consensus assessment.
- `reassess_translation(id, prior_revision, ...)`: owner-only evidence update and revision increment.

Views for integrators:

- `read_translation_status(id) -> (status, omission_mask, contradiction_mask, effective_day, revision)`
- `read_notice_identity(id) -> (notice_id, source_language, translation_language, identity_hash, revision)`
- `read_assessment(id, revision) -> (status, omission_mask, contradiction_mask, effective_day, reason_code)`

## Consensus design and failure behavior

Storage dataclasses never cross into nondeterministic closures; only primitive snapshots are captured. Both sides verify canonical page text against registered SHA-256 digests before asking the model. The strict six-element internal result includes a failure code (`OK`, `WEB_UNAVAILABLE`, `DOCUMENT_INVALID`, `DIGEST_MISMATCH`, `MODEL_INVALID`, or `VM_ERROR`). Different failure classes cannot silently agree merely because both map to public `UNRESOLVED`.

Expected deterministic failures—duplicate ID, stale revision, invalid transition, and wrong owner—rollback without changing authoritative state. Consensus assessments fail closed if evidence or model output cannot be validated.

## Consensus binding matrix

| Field | Source | Stored? | Downstream effect | Validator check | Binding mode | Differential test |
|---|---|---:|---|---|---|---|
| `identity_ok` | model result after verified fetch | No | gates all meaningful state | exact equality and zero-state invariant | Exact | wrong language/version ambiguity |
| `status` | masks and identity | Yes | primary oracle decision | independently derived | Derived exact | every status/bit combination |
| `omission_mask` | bounded model integer | Yes | identifies missing meanings | exact equality, known-bit bound | Exact | different consequential fields |
| `contradiction_mask` | bounded model integer | Yes | identifies conflicts | exact equality, known-bit bound | Exact | different consequential fields |
| `effective_day` | model `YYYYMMDD` | Yes | date-sensitive routing | exact equality and calendar validation | Exact | different exact dates |
| `reason_code` | derived status | History | audit explanation | must equal deterministic status | Derived exact | malformed/cross-field payloads |
| `failure_code` | exception classifier | Internal | prevents false failure equivalence | exact tuple equality | Exact internal | failure-class disagreement |
| `revision` | deterministic transition | Yes | replay and history boundary | owner plus exact prior revision | Deterministic | increment/history retention |

## Security and edge cases

- Only canonical HTTPS URLs are accepted; literal IP hosts in private, loopback, link-local, multicast, reserved, or unspecified ranges are rejected.
- Language codes, IDs, hashes, text lengths, masks, and dates are bounded and canonicalized.
- Fetched text is explicitly delimited as untrusted evidence to reduce prompt-injection risk.
- Digest drift, malformed JSON, extra keys, invalid bit combinations, wrong identity, and unavailable pages fail closed.
- Replays are idempotent; duplicate registration, unauthorized mutation, stale revisions, and reassessment before assessment are rejected.
- This is a meaning-consistency signal, not a translation generator, legal opinion, or proof that the underlying source notice is correct.

## Tests

Python 3.13 was used for the verified run:

```powershell
python -m pip install -r requirements.txt
python -m pip check
$env:PYTHONUTF8='1'
$env:PYTHONIOENCODING='utf-8'
genvm-lint check contracts/official_translation_meaning_consistency_covenant.py
python -m pytest tests/test_official_translation_meaning_consistency_covenant.py -q
```

Verified result: GenVM lint 3/3 checks PASS; Direct Mode 56/56 tests PASS. Tests cover registration, authentication, URL restrictions, all decision bits/statuses, identity ambiguity, exact dates, style-only differences, malformed outputs, digest drift, hostile evidence, failure taxonomy, replay, reassessment history, and validator disagreement.

## Consensus engineering lessons

- Finality alone is insufficient; transaction calldata, GenVM SUCCESS/ERROR, consensus votes, and state readback must be bound together.
- A public fail-closed status still needs an exact internal failure taxonomy to prevent validators from agreeing for different reasons.
- Primitive closure snapshots avoid storage serialization differences during nondeterministic execution.
- Consequential masks and dates must be exact-bound; agreeing only on a coarse label can produce divergent state.
- Revision history makes correction auditable without mutating the earlier assessment.

## Reusable integration patterns

- A multilingual publication pipeline can block equivalence labeling unless `read_translation_status` returns an allowed state.
- A DAO or public registry can route records with nonzero masks to human review while retaining the exact assessed revision.
- An archival or compliance contract can bind downstream action to `identity_hash` and revision, then inspect immutable history after an update.

## Limitations

- Public pages must remain fetchable and their registered visible-text digests must match the contract's canonicalization.
- Natural-language consensus can fail closed as `UNRESOLVED`; it is not guaranteed to classify every pair.
- Supported languages and page size are intentionally bounded.
- No frontend, translation generation, language detection service, appeal workflow, or legal interpretation is included.

## Repository structure

```text
contracts/official_translation_meaning_consistency_covenant.py
tests/test_official_translation_meaning_consistency_covenant.py
samples/e2e-preserved-translation-pair.json
samples/e2e-mismatch-counterexample.json
samples/e2e-reassessment-transition.json
SPECIFICATION.md
E2E_EVIDENCE.md
requirements.txt
LICENSE
.gitignore
```

## License

MIT — see [LICENSE](LICENSE).
