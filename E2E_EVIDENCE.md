# Official Translation Meaning Consistency Covenant — E2E Evidence

Date: 2026-08-21

Network: Studionet (`https://studio.genlayer.com/api`, chain ID `61999`)

Contract: `0xc5B89fb2a9eC7f84254b546E1CC747D40054576c`

Deployer: `0xeF5D2119416A2f5afa35dCFA209766EFC1BE5902`
Explorer: `https://explorer-studio.genlayer.com/address/0xc5B89fb2a9eC7f84254b546E1CC747D40054576c`

## Exact deployed revision

- `SPECIFICATION.md`: `A8B4F8E867E7A8062A7278702C6D8CC4662885C3729D49C92379334C46C87AE3`
- Contract source: `B9E6B86978262AE64092D6BA7182398E6833634322F40A15AAD64B01E7D4E068`
- Direct tests: `8D3F3EB45298DC45FB995131D63D41DC257448737A39AAB144BE3A2DF3100A6D`
- `gen_getContractCode`: 20,690 decoded bytes, SHA-256 `B9E6B86978262AE64092D6BA7182398E6833634322F40A15AAD64B01E7D4E068`; exact local-source match.
- `gen_getContractSchema`: expected three write and three view methods with matching signatures.
- GenVM lint: PASS (3 checks). Direct Mode: PASS (56/56, Python 3.13, `genlayer-test==0.29.2`).
- PRE-DEPLOY baseline `OTMCC-PD-BASELINE-20260821-B`: Codex approved; anonymous reviewer independently approved, debate agreed, no findings.
- No private key or `.ic-deployer-password.txt` was read or exported.

## Deployment

- Tx: `0xfd5e62fd46d2d13ea8fcc413342c396c71c77d2d95a393a043e5e65d99c790ba`
- Explorer: `https://explorer-studio.genlayer.com/tx/0xfd5e62fd46d2d13ea8fcc413342c396c71c77d2d95a393a043e5e65d99c790ba`
- Evidence: `FINALIZED`, receipt status `0x1`, consensus reached and accepted.

## Complete deployed E2E matrix

| Scenario | Transaction | Execution evidence | Finalized readback |
|---|---|---|---|
| Register happy pair | `0xfba0a7ea2d74f7e9a28c6394a3b8b0248101ad9ae92e02b55bc015c91cd5e630` | FINALIZED, MAJORITY_AGREE, SUCCESS | revision 1 identity retained |
| Assess happy pair | `0xedf9b98917749d2882b85ea82189a037ea40f36c8b05864e4c598a845e39aa2f` | FINALIZED, MAJORITY_AGREE, SUCCESS | `["MEANING_PRESERVED",0,0,0,1]` |
| Register mismatch pair | `0x7fb188b9188237a6c06af14499d781317be6df0cab51b1dbdffa3b7d614823e4` | FINALIZED, MAJORITY_AGREE, SUCCESS | revision 1 identity retained |
| Assess mismatch pair | `0xe2b562b986ec53936cd9e12262c58b1578cdf48109281b0bfb93a93d93003096` | FINALIZED, MAJORITY_AGREE, leader SUCCESS, 3 agree votes | `["UNRESOLVED",0,0,0,1]` |
| Register transition pair | `0x25c659c669f4e2ea9c857ddfe63c9405e60f722b826a3b464b0c8b3e478535e9` | FINALIZED, MAJORITY_AGREE, SUCCESS | pre-assessment `["",0,0,0,1]` |
| Reassess before assessment | `0x6abba2683c7ce330c3109de74400a7e76c1e7c2ef912617a17732fa553ee03b8` | FINALIZED, leader ERROR; `reassessment requires the exact assessed prior revision` | unchanged revision 1 |
| Duplicate registration | `0xf1132487a37b2d915e0083e84f9af7ec009a077f3bfa3fbfcaf7a1a2cbe594f3` | FINALIZED, leader ERROR; `translation record already exists` | original record retained |
| Assess transition pair | `0x099d3591e2a2cd562b0e0ce25d4b97befff613b8423030ff51141a9361008f30` | FINALIZED, MAJORITY_AGREE, leader SUCCESS, 3 agree votes | `["MEANING_PRESERVED",0,0,0,1]` |
| Stale prior revision 0 | `0xee57852059998c3e702741c69d15bcd9eee69ec1f285fbe4ff195921b228dfae` | FINALIZED, leader ERROR; `reassessment requires the exact assessed prior revision` | unchanged revision 1 |
| Valid reassessment 1 → 2 | `0xdecedfdf2a790e9c4bc0579dfa5d891bdf558de63ca58b45e4d1fc35b3ebb581` | FINALIZED, MAJORITY_AGREE, leader/validator SUCCESS, 3 agree votes | `["UNRESOLVED",0,0,0,2]`; revision 1 retained |
| Unauthorized reassessment | `0xc0578721b4d6934e8b6f31d2a5b2070dd7074eff9350e5fcec6efcb084714a9a` | sender `0x34b92E6553eaCA11A00A9d86d75d8a7881779D78`; FINALIZED, leader ERROR; `only the record owner may modify this record` | unchanged revision 2 |

Explorer transaction links, in the same order as the matrix:

- `https://explorer-studio.genlayer.com/tx/0xfba0a7ea2d74f7e9a28c6394a3b8b0248101ad9ae92e02b55bc015c91cd5e630`
- `https://explorer-studio.genlayer.com/tx/0xedf9b98917749d2882b85ea82189a037ea40f36c8b05864e4c598a845e39aa2f`
- `https://explorer-studio.genlayer.com/tx/0x7fb188b9188237a6c06af14499d781317be6df0cab51b1dbdffa3b7d614823e4`
- `https://explorer-studio.genlayer.com/tx/0xe2b562b986ec53936cd9e12262c58b1578cdf48109281b0bfb93a93d93003096`
- `https://explorer-studio.genlayer.com/tx/0x25c659c669f4e2ea9c857ddfe63c9405e60f722b826a3b464b0c8b3e478535e9`
- `https://explorer-studio.genlayer.com/tx/0x6abba2683c7ce330c3109de74400a7e76c1e7c2ef912617a17732fa553ee03b8`
- `https://explorer-studio.genlayer.com/tx/0xf1132487a37b2d915e0083e84f9af7ec009a077f3bfa3fbfcaf7a1a2cbe594f3`
- `https://explorer-studio.genlayer.com/tx/0x099d3591e2a2cd562b0e0ce25d4b97befff613b8423030ff51141a9361008f30`
- `https://explorer-studio.genlayer.com/tx/0xee57852059998c3e702741c69d15bcd9eee69ec1f285fbe4ff195921b228dfae`
- `https://explorer-studio.genlayer.com/tx/0xdecedfdf2a790e9c4bc0579dfa5d891bdf558de63ca58b45e4d1fc35b3ebb581`
- `https://explorer-studio.genlayer.com/tx/0xc0578721b4d6934e8b6f31d2a5b2070dd7074eff9350e5fcec6efcb084714a9a`

The initial tx `0xeefdc453a6a10e145d0ca0bd14ec4d7de1b3852cf263b6c2345562f10ef3302c` is excluded from mismatch evidence because RPC calldata proved it targeted the happy ID. The corrected mismatch tx is `0xe2b562…03096`.

## Authoritative history and identity readbacks

- Happy identity: `["EU-FLAG-20260821","en","fr","022a6b10187ab8c0b27c99e2d1550bf9f2d45b97bacb1921eaf10f6c35cecf10",1]`.
- Happy revision 1: `["MEANING_PRESERVED",0,0,0,"MEANING_PRESERVED"]`.
- Mismatch revision 1: `["UNRESOLVED",0,0,0,"UNRESOLVED"]`.
- Transition revision 1: `["MEANING_PRESERVED",0,0,0,"MEANING_PRESERVED"]`.
- Transition revision 2: `["UNRESOLVED",0,0,0,"UNRESOLVED"]`.
- Transition identity after revision 2: `["EU-TRANSITION-20260821","en","fr","c1fe3ef244a2c6c9d137991e8de7ad6f1afdfd28a79a7312350c30ff84f0b32a",2]`.

Fixtures: `e2e-preserved-r2-20260821`, `e2e-mismatch-r2-20260821`, and `e2e-transition-r2-20260821`. Official EU visible-text hashes and all submitted calldata were independently checked through RPC transaction objects.

## E2E completion gate

`E2E COMPLETION GATE: PASS`

Every required success, consensus, counterexample, authorization, stale-revision, invalid-transition, duplicate, revision-increment, immutable-history, schema/code-readback, and pre/post-failure state scenario ran against the exact deployed bytecode. Every listed transaction reached `FINALIZED`; successful writes were verified as GenVM `SUCCESS`, expected failures as GenVM `ERROR` with decoded rollback payload, and authoritative finalized state was read back after each material transition.
