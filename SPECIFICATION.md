# Official Translation Meaning Consistency Covenant — Stage 2 Specification

## Status and naming

`STAGE 2 COMPLETE — SPECIFICATION READY; IMPLEMENTATION NOT STARTED`

- Class: `OfficialTranslationMeaningConsistencyCovenant`
- Source: `contracts/official_translation_meaning_consistency_covenant.py`
- Test: `tests/test_official_translation_meaning_consistency_covenant.py`
- Repository slug: `official-translation-meaning-consistency-covenant`

## Objective and fit

Compare an official source-language notice with its designated translated version and determine whether consequential fields preserve meaning: action, subject, effective date, obligation/prohibition and exception. Output is a publication-review oracle, not a replacement translation, legal interpretation or language-quality score.

This is inherently natural-language and validators can independently access both public versions. Consensus is useful before a multilingual DAO, registry or public-service workflow treats the translation as equivalent.

## Duplicate audit

Closest are `claim-citation-entailment-ledger`, `versioned-license-covenant-oracle`, `Warranty Summary Policy Consistency Covenant` and `Public Consultation Summary Fidelity Covenant`. Those handle citation support, license versions, summary/policy consistency or corpus-summary fidelity. This candidate binds two explicitly paired language versions and checks a fixed cross-language consequential-field vector; it neither grades style nor applies domain-specific policy.

## Scope/model/lifecycle

MVP supports one approved language pair and max two official URLs. Both pages must expose the same notice ID/version or registered canonical hash.

- `TranslationRecord`: owner, notice ID, language pair, source/translation URLs and hashes, status, revision.
- Status: `MEANING_PRESERVED`, `MATERIAL_OMISSION`, `MATERIAL_CONTRADICTION`, `BOTH`, `UNRESOLVED`.
- Bits: `ACTION`, `SUBJECT`, `EFFECTIVE_DATE`, `OBLIGATION`, `EXCEPTION`.

Lifecycle: `REGISTERED -> ASSESSED -> REASSESSED`. Omission/contradiction masks use known bits; positive result requires both zero; exact effective day is stored only if independently bound; stylistic differences never affect state; history append-only and replay idempotent.

## API/storage/auth

One typed map. Writes: `register_translation_pair`, `assess_translation`, `reassess_translation`. Views: `read_translation_status`, `read_notice_identity`, `read_assessment`. Owner registers/reassesses; assessment permissionless. Validate language enum, notice/version identity, URLs/hashes and lengths before nondet.

## Consensus and failure

Leader fetches paired texts and outputs omission/contradiction masks, status, effective day/zero and reason. Validator independently compares every consequential field, not general fluency. Rationale is not stored. Wrong language/version, identity ambiguity, embedded instructions, missing source, malformed response or LLM/VM error gives unresolved.

Differential tests require same overall status/different mask to disagree, two effective dates to disagree when stored, and purely stylistic variation to remain equivalent.

## Tests and E2E

Direct: registration/auth/bounds, each bit, preserved/omission/contradiction/both, wrong language/version, date binding, style-only differences, malformed/error/injection, replay/reassessment and validator dissent.

Studionet: deploy; assess one stable official paired notice; assess one clearly version-mismatched pair as counterexample; run unauthorized/stale revision failure; verify exact source, finality, success, consensus, readback and Explorer links.

## Minimum architecture and acceptance

One source/test, two samples, no translation generation, language detection service, legal engine or frontend. Pass requires exact notice identity, each consequential bit validator-bound, deterministic result, style excluded from state and complete E2E evidence.

