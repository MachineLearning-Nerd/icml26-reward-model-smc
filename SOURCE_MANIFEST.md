# Paper and source manifest

This file identifies the paper source and the code paths that produce the
claim evidence. The exact release hashes are retained in
`evidence/release-2026-07-24/source_snapshot.json` and
`evidence/release-2026-07-24/sha256_manifest.json`.

## Paper identity

- Title: *On the Power of (Approximate) Reward Models for Inference-Time Scaling: Sequential Monte Carlo and Beyond*
- Authors: Youheng Zhu and Yiping Lu
- arXiv: [2602.01381v1](https://arxiv.org/abs/2602.01381v1)
- Source used for anchors: [ar5iv HTML](https://ar5iv.labs.arxiv.org/html/2602.01381)
- OpenReview identifier: `MrIDZjIsNF`
- DOI: `10.48550/arXiv.2602.01381`

## Anchors used by the audit

| Paper object | Source anchor |
| --- | --- |
| Assumption 3.1 | `S3.Thmtheorem1` |
| Assumption 3.2 | `S3.Thmtheorem2` |
| Theorem 4.1 | `S4.Thmtheorem1` |
| Corollary 4.2 | `S4.Thmtheorem2` |
| Theorem 4.3 | `S4.Thmtheorem3` |
| Theorem 5.1 | `S5.Thmtheorem1` |
| Corollary 5.2 | `S5.Thmtheorem2` |
| Algorithm 2 | `alg2` |
| Theorem 6.1 | `S6.Thmtheorem1` |
| Appendix C | `A3` |

## Implementation entrypoints

| Question | Code path |
| --- | --- |
| Where are all release claims run? | `repro/src/verify_smc.py::main` |
| Where is claim 1 checked? | `verify_claim_1` and `repro/src/judge_visible_v2.py::verify_claim_1_v2` |
| Where are claims 2–3 checked? | `verify_claim_2`, `verify_claim_3`, and their v2 counterparts |
| Where is the claim-4 counterexample checked? | `verify_claim_4` and `verify_claim_4_v2` |
| Where is the literal Theorem 5.1 threshold checked? | `verify_claim_5` and `verify_claim_5_v2` |
| Where is Algorithm 2 checked? | `verify_claim_6` and `verify_claim_6_v2` |
| Where are exact finite-state objects defined? | `repro/src/paper_models.py` |
| Where are lower-level SMC mechanics defined? | `repro/src/smc.py` |

## Evidence pin

The authoritative release is
`evidence/release-2026-07-24/`, generated from evidence commit
`79db365e8825b4b8b8a2c322009d952b92c6ce0f` using:

```bash
uv sync --frozen && .venv/bin/python repro/src/verify_smc.py
```

Its runtime metadata records Python 3.12.11, NumPy 2.5.1, macOS arm64,
eight logical CPUs, local Apple CPU execution, and seeds
`260201381`, `260201382`, `260201383`, and `260201384`.

The source snapshot, retrieval time, source hash, verdict-dataset revision,
and judged-Space revision are recorded verbatim in
`evidence/release-2026-07-24/source_snapshot.json`. Do not replace those
historical pins when regenerating a new release; record a new release
directory and new manifest instead.
