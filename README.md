# ICML 2026 — Reward-Model SMC

[![Open in Molab](https://marimo.io/molab-shield.svg)](https://molab.marimo.io/github/MachineLearning-Nerd/icml26-reward-model-smc/blob/main/notebooks/reward_model_smc.py)

This repository is an independent, claim-faithful reproduction audit of
[*On the Power of (Approximate) Reward Models for Inference-Time Scaling:
Sequential Monte Carlo and Beyond*](https://arxiv.org/abs/2602.01381v1).
It implements the paper's finite-state constructions and checks six selected
theoretical claims with exact calculations, controlled simulations, source
audits, independent checkers, and negative controls.

## Current status

The current evidence release is internally reproducible and passed its
evidence-release gates. It is not a new live-judge result: the published Space
revision remains **awaiting judge**, and the latest recorded live score is
**0/12**.

| Claim | Status | What the evidence supports |
| --- | --- | --- |
| 1 | `VERIFIED_SCOPED` | Under the paper's assumptions, the `ε=O(1/T)` polynomial-SMC regime is reproduced with an independent minimum-particle search and an algebra certificate. |
| 2 | `VERIFIED_SCOPED` | The `Ω(L^(2T/3))` no-reward lower bound is reproduced for the paper's randomized oracle/no-guess class, with measured thresholds and a finite minimax/Yao certificate. |
| 3 | `VERIFIED_SCOPED` | The guided `Ω((1+ε)^(2T/3))` construction is reproduced for `ε∈{0.25, 0.5, 1, 2}`, including a binary prefix construction for noninteger `1+ε`. |
| 4 | `FALSIFIED_IMPORTED_THRESHOLD` | Theorem 4.3's upper bound `TV(π̃_t, π̂_t)≤2tε` is supported. The imported universal sentence “guidance fails once `ε≥1/(2T)`” is contradicted by exact assumption-satisfying counterexamples with `TV=0`. |
| 5 | `VERIFIED_SCOPED` | The literal Theorem 5.1 sufficient-particle threshold and its finite exact-law consequences are reproduced; the universal proof chain is source-audited, not machine-checked. |
| 6 | `VERIFIED_SCOPED` | Algorithm 2's resampling-pool Metropolis–Hastings mechanism, conditional accuracy, detailed balance, stationarity, and operation scaling are reproduced on the finite product model. |

`VERIFIED_SCOPED` means that the stated construction, hypotheses, and
evidence path were checked within the declared finite-state or algorithmic
scope. It does not claim an LLM benchmark result or a machine-checked proof of
every universal theorem quantifier.

Overall status: **verified within scope, with one falsified imported
consequence**. The strict paper-level publication gate is **not ready** until
the claim-4 qualification is resolved by the paper/evaluator and a new live
judge score is recorded. The evidence-release gate is **passed**.

## Paper

- **Title:** *On the Power of (Approximate) Reward Models for Inference-Time Scaling: Sequential Monte Carlo and Beyond*
- **Authors:** Youheng Zhu and Yiping Lu
- **Paper:** [arXiv:2602.01381v1](https://arxiv.org/abs/2602.01381v1)
- **OpenReview identifier:** `MrIDZjIsNF`
- **DOI:** [10.48550/arXiv.2602.01381](https://doi.org/10.48550/arXiv.2602.01381)
- **Source snapshot:** [ar5iv HTML](https://ar5iv.labs.arxiv.org/html/2602.01381), recorded in [SOURCE_MANIFEST.md](SOURCE_MANIFEST.md)

The paper studies when an approximate reward model can make inference-time
search polynomial rather than exponential in the reasoning horizon. The
reproduction uses an exact binary finite-state model so that the relevant
probability laws, oracle interactions, and Metropolis–Hastings transitions can
be enumerated or independently checked on a CPU.

## How each claim is produced

The authoritative runner is
[`repro/src/verify_smc.py`](repro/src/verify_smc.py). The evaluator-visible
second implementation is
[`repro/src/judge_visible_v2.py`](repro/src/judge_visible_v2.py), and the
finite-state model helpers are in
[`repro/src/paper_models.py`](repro/src/paper_models.py).

| Claim | Primary production path | Evidence and controls |
| --- | --- | --- |
| 1 | `verify_claim_1` searches the minimum particle count across 18 configurations through `T=256`; `verify_claim_1_v2` repeats the check independently. | `evidence/release-2026-07-24/claim_1/` contains the search, algebra, checker, negative-control, method, limitation, and source-audit files. |
| 2 | `verify_claim_2` runs 100,000 hidden-prefix searches per horizon and checks the exhaustive finite minimax/Yao certificate against the no-reward oracle class. | `evidence/release-2026-07-24/claim_2/` contains raw searches, certificate, checker, control, method, limitations, and source audit. |
| 3 | `verify_claim_3` evaluates the guided construction at four ε values and uses a binary prefix code when `1+ε` is noninteger. | `evidence/release-2026-07-24/claim_3/` contains the construction, measurements, checker, control, and source audit. |
| 4 | `verify_claim_4` checks the upper bound at every prefix, then searches exact product models satisfying Assumption 3.2 for counterexamples to the imported threshold consequence. | `evidence/release-2026-07-24/claim_4/` records the bound checks, four counterexamples, checker, negative control, and the exact scope of the falsification. |
| 5 | `verify_claim_5` evaluates the literal Theorem 5.1 threshold, follows the Appendix-E proof chain, enumerates terminal path laws, and checks a 4×4 adversarial grid. | `evidence/release-2026-07-24/claim_5/` contains raw grids, proof-chain checks, path enumeration, checker, `N=1` negative control, and source audit. |
| 6 | `verify_claim_6` implements the literal resampling-pool MH ratio, calibrates `M`, computes conditional 99.9% TV bounds, and enumerates the augmented state space for detailed balance and stationarity. | `evidence/release-2026-07-24/claim_6/` contains horizon results through `T=24`, exact good-event probabilities, checker, inverted-acceptance control, method, and source audit. |

The release-level verdicts, runtime metadata, source snapshot, evaluator
visibility check, and SHA-256 manifest are in
[`evidence/release-2026-07-24/`](evidence/release-2026-07-24/). That release is
pinned to evidence commit `79db365e8825b4b8b8a2c322009d952b92c6ce0f`; later
cleanup commits add documentation and metadata without changing those
historical evidence files.

## Repository map

| Path | Purpose |
| --- | --- |
| [`repro/src/verify_smc.py`](repro/src/verify_smc.py) | Main reproducibility runner and release generator. |
| [`repro/src/judge_visible_v2.py`](repro/src/judge_visible_v2.py) | Independent claim checks and evaluator-visible evidence. |
| [`repro/src/paper_models.py`](repro/src/paper_models.py) | Exact finite-state models used by the claim checks. |
| [`repro/src/smc.py`](repro/src/smc.py) | Lower-level SMC helpers and model implementation. |
| [`notebooks/reward_model_smc.py`](notebooks/reward_model_smc.py) | Tutorial-style, non-expensive summary notebook. |
| [`reports/reward-model-smc-reproduction/report.md`](reports/reward-model-smc-reproduction/report.md) | Claim-by-claim illustrated report. |
| [`reports/reward-model-smc-reproduction/release-result.md`](reports/reward-model-smc-reproduction/release-result.md) | Historical publication result and judge status. |
| [`pages/`](pages/) | Evaluator-visible current and historical publication pages. |
| [`publication_gate.json`](publication_gate.json) | Machine-readable distinction between evidence and strict publication gates. |
| [`STATUS.md`](STATUS.md) | Short current-state record and known limitations. |
| [`SOURCE_MANIFEST.md`](SOURCE_MANIFEST.md) | Paper/source anchors and implementation provenance. |
| [`BRANCH_AUDIT.md`](BRANCH_AUDIT.md) | Old-to-clean branch mapping, ancestry, and roles. |

The two former root files `outputs/verify_run.log` and
`outputs/verdict.json` were toy/proxy artifacts and are intentionally removed;
see [`outputs/README.md`](outputs/README.md). They must not be used as
evidence.

## Branches and experiment history

The normalized branch names below are the reader-facing names. The complete
old-name mapping and pre-cleanup tip hashes are in
[`BRANCH_AUDIT.md`](BRANCH_AUDIT.md).

| Clean branch | Role |
| --- | --- |
| [`main`](https://github.com/MachineLearning-Nerd/icml26-reward-model-smc/tree/main) | Current publication and documentation surface. Formerly `master`. |
| [`research/frozen-judged-baseline`](https://github.com/MachineLearning-Nerd/icml26-reward-model-smc/tree/research/frozen-judged-baseline) | Frozen judged baseline and reproducible `uv` environment. |
| [`research/exact-finite-state-theorem-harness`](https://github.com/MachineLearning-Nerd/icml26-reward-model-smc/tree/research/exact-finite-state-theorem-harness) | Exact laws, source audits, oracle construction, and controls. |
| [`research/statistical-scaling-stress-test`](https://github.com/MachineLearning-Nerd/icml26-reward-model-smc/tree/research/statistical-scaling-stress-test) | Independent Monte Carlo, intervals, and bootstrap checks. |
| [`research/cumulative-evidence-resampling-pool-mh`](https://github.com/MachineLearning-Nerd/icml26-reward-model-smc/tree/research/cumulative-evidence-resampling-pool-mh) | Algorithm 2 and augmented-state checker. |
| [`release/reward-model-smc-candidate`](https://github.com/MachineLearning-Nerd/icml26-reward-model-smc/tree/release/reward-model-smc-candidate) | Release-candidate evidence package. |
| [`research/independent-complexity-judge-visible-v2`](https://github.com/MachineLearning-Nerd/icml26-reward-model-smc/tree/research/independent-complexity-judge-visible-v2) | Independent complexity checks and evaluator-visible source. |
| [`audit/evaluator-blind-criticism`](https://github.com/MachineLearning-Nerd/icml26-reward-model-smc/tree/audit/evaluator-blind-criticism) | Audit using only published evaluator-visible files. |
| [`release/reward-model-smc-publication`](https://github.com/MachineLearning-Nerd/icml26-reward-model-smc/tree/release/reward-model-smc-publication) | Exact publication mirror and release verification. |

All divergent research and audit lines are retained. Renaming a branch does
not imply that its result was promoted to `main`.

## Reproduce locally

```bash
uv sync --frozen
.venv/bin/python repro/src/verify_smc.py
```

The runner exits nonzero if a claim contract, independent checker, negative
control, report render, notebook check, protected-Space subset check,
text-only allowlist, or secret scan fails. The notebook itself can be opened
with:

```bash
uv run marimo edit notebooks/reward_model_smc.py
```

The fixed evidence run used Python 3.12, NumPy 2.5.1, local Apple CPU, and
seeds `260201381` through `260201384`. No GPU or Hugging Face CPU upgrade was
used.

## Citation

```bibtex
@article{zhu2026rewardmodels,
  title={On the Power of (Approximate) Reward Models for Inference-Time Scaling: Sequential Monte Carlo and Beyond},
  author={Zhu, Youheng and Lu, Yiping},
  journal={arXiv preprint arXiv:2602.01381},
  year={2026},
  doi={10.48550/arXiv.2602.01381}
}
```

## Thank you

Thank you to **Youheng Zhu and Yiping Lu** for developing and sharing this
interesting analysis of approximate reward models, Sequential Monte Carlo,
and inference-time scaling. This repository is an independent reproduction
and audit intended to make the paper's constructions easier to inspect; it is
not an endorsement by, or an official artifact from, the authors.

## Maintainer attribution

Repository cleanup, documentation, branch normalization, and approved
publication changes are maintained under the GitHub identity
**MachineLearning-Nerd**.

## License and reuse

The repository contains an independent implementation and reproduces the
paper's ideas for research and educational inspection. Consult the paper and
any upstream terms before reusing its text, figures, or theoretical results.
