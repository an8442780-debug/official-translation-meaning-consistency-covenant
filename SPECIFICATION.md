# Official Translation Meaning Consistency Covenant — Specification

## Status and naming

`IMPLEMENTED — LOCAL AND STUDIONET E2E GATES PASS`

- Project Display Name: `Official Translation Meaning Consistency Covenant`
- Class: `OfficialTranslationMeaningConsistencyCovenant`
- Source: `contracts/official_translation_meaning_consistency_covenant.py`
- Test: `tests/test_official_translation_meaning_consistency_covenant.py`
- Repository slug: `official-translation-meaning-consistency-covenant`

## Objective and fit

Compare an official source-language notice with its designated official translated version and determine whether consequential fields preserve meaning: action, subject, effective date, obligation/prohibition and exception. Output is a publication-review oracle, not a replacement translation, legal interpretation or language-quality score.

This is inherently natural-language and validators can independently access both public versions. Consensus is useful before a multilingual DAO, registry, archive, public-service workflow or downstream contract treats the translation as equivalent.

## Duplicate audit

Closest are `claim-citation-entailment-ledger`, `versioned-license-covenant-oracle`, `Warranty Summary Policy Consistency Covenant` and `Public Consultation Summary Fidelity Covenant`. Those handle citation support, license versions, summary/policy consistency or corpus-summary fidelity. This candidate binds two explicitly paired language versions and checks a fixed cross-language consequential-field vector; it neither grades style nor applies domain-specific policy.

## Scope/model/lifecycle

MVP supports one registered official source URL and one designated official translation URL per record. Both pages must preserve the same notice ID/version or the registered canonical identity hash.

- `TranslationRecord`: owner, notice ID, identity hash, language pair, source/translation URLs and hashes, lifecycle, assessment and revision.
- Status: `MEANING_PRESERVED`, `MATERIAL_OMISSION`, `MATERIAL_CONTRADICTION`, `BOTH`, `UNRESOLVED`.
- Bits: `ACTION`, `SUBJECT`, `EFFECTIVE_DATE`, `OBLIGATION`, `EXCEPTION`.

Lifecycle: `REGISTERED -> ASSESSED -> REASSESSED`. Omission/contradiction masks use known bits; positive result requires both zero; exact effective day is stored only if independently preserved; stylistic differences never affect state; history is append-only by revision and replay is idempotent.

## API/storage/auth

One typed `TreeMap[str, TranslationRecord]` stores current and history keys. Writes: `register_translation_pair`, `assess_translation`, `reassess_translation`. Views: `read_translation_status`, `read_notice_identity`, `read_assessment`. Owner registers/reassesses; assessment is permissionless. The contract validates language enum, notice/version identity input, canonical HTTPS URLs, restricted IP hosts, hashes and length bounds before nondeterminism.

## Consensus and failure taxonomy

Before creating nondeterministic closures, the contract copies storage dataclass fields into primitive strings: notice ID, identity hash, language codes, source URL/hash and translation URL/hash. The closures do not capture storage dataclasses.

Leader and validator independently fetch paired texts, canonicalize visible text, verify SHA-256 digests, ask the model for only deterministic decision fields and validate the output schema/cross-field invariants. The validator exact-binds identity result, status, omission mask, contradiction mask, effective day and failure taxonomy.

Nondeterministic failure codes are classified before consensus instead of collapsing every exception into an indistinguishable state:

- `OK`
- `WEB_UNAVAILABLE`
- `DOCUMENT_INVALID`
- `DIGEST_MISMATCH`
- `MODEL_INVALID`
- `VM_ERROR`

The public stored assessment remains the approved business state (`UNRESOLVED`, zero masks and zero date on failure), but consensus also requires leader and validator to agree on the internal failure code. HTTP failure, digest mismatch, malformed model output and VM/runtime error therefore cannot silently pass as equivalent if validators observe different failure classes.

## Consensus Binding Matrix

| field | source | stored? | downstream effect | validator check | binding mode | differential test |
| --- | --- | --- | --- | --- | --- | --- |
| `identity_ok` | Model JSON after official page fetch/hash check | No direct storage | Determines whether any nonzero assessment can be stored | Exact boolean recomputation from validator run; false requires zero masks/date and `UNRESOLVED` | Exact | `test_wrong_language_version_identity_ambiguity_returns_unresolved` |
| `status` | Deterministically derived from identity/masks | Yes | Primary oracle state for integrators | Re-derived from masks and compared across leader/validator | Derived exact | `test_each_bit_and_status_derivation` |
| `omission_mask` | Model integer mask | Yes | Identifies missing consequential source meanings | Exact mask equality; known-bit bound 0..31 | Exact | `test_validator_rejects_different_consequential_fields` |
| `contradiction_mask` | Model integer mask | Yes | Identifies translation conflicts | Exact mask equality; known-bit bound 0..31 | Exact | `test_validator_rejects_different_consequential_fields` |
| `effective_day` | Model integer `YYYYMMDD` | Yes | Enables date-sensitive downstream workflows | Exact equality; calendar validation; forced zero when effective date is omitted/contradicted | Exact | `test_validator_rejects_different_consequential_fields` |
| `reason_code` | Model enum | Yes, in history | Audit/readback explanation code | Must equal deterministic status | Derived exact | malformed/cross-field payload tests |
| `failure_code` | Internal exception classifier | Not public storage | Prevents heterogeneous nondet failures from passing as equivalent | Exact equality between leader and validator tuple element | Exact internal consensus | failure-class validator tests |
| `revision` | Contract state transition | Yes | History key and replay/reassessment boundary | Deterministic increment only on owner reassessment with exact prior revision | Deterministic | `test_reassessment_increments_revision_and_keeps_history` |

## Tests and E2E

Direct Mode tests cover registration/auth/bounds, canonical URL and restricted host validation, each bit, preserved/omission/contradiction/both, wrong language/version, date binding, style-only differences, malformed/error/injection, digest drift, replay/reassessment, history retention and validator dissent.

Studionet E2E must run on the exact deployed revision after PRE-DEPLOY approval. Required scenarios:

1. Register and assess a stable official paired notice.
2. Register and assess a clearly version-mismatched official pair as counterexample.
3. Unauthorized reassessment failure with pre/post state readback.
4. Stale revision failure with pre/post state readback.
5. Invalid reassessment-before-assessment transition failure.
6. Duplicate registration failure.
7. Valid reassessment with revision increment and history readbacks.
8. Deployed code/schema readback.

Evidence must include contract address, deploy transaction, transaction hashes and explorer URLs for each scenario, final receipt status/result, consensus/result, actual readbacks and source/test/spec hashes.

## Minimum architecture and acceptance

One contract source and one contract-specific test file form the core. Judge packaging must also include README, requirements, samples, license, `.gitignore` and committed E2E evidence. No translation generation, language detection service, legal engine or frontend is in scope. Pass requires exact notice identity, each consequential bit validator-bound, deterministic result derivation, style excluded from state, complete local/direct/validator tests and complete Studionet E2E evidence.
