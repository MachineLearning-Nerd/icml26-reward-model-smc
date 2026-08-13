# Branch audit and cleanup map

The repository was created from an OpenResearch experiment tree. Before
cleanup, the default branch was `master` and research branches used the
`orx/` namespace. The names below preserve every branch's role while making
the public namespace readable. No divergent research line is discarded.

The tip hashes are the pre-cleanup remote hashes, recorded before the commit
identity normalization and branch rename. Identity normalization will change
commit IDs while preserving commit messages and file history.

| Previous branch | Clean branch | Pre-cleanup tip | Relationship / role |
| --- | --- | --- | --- |
| `master` | `main` | `b32550c7908c5fbfb83b83b74c94cb18cad733df` | Current publication surface and documentation. |
| `orx/frozen-judged-baseline` | `research/frozen-judged-baseline` | `0059ab99fbf968a473e2258fc063aeeef5c4765f` | Ancestor; freezes the judged baseline and `uv` environment. |
| `orx/exact-finite-state-theorem-harness` | `research/exact-finite-state-theorem-harness` | `97b4676cd06f8ba1efca327436a54dabf186e680` | Ancestor; builds exact laws, oracle constructions, and controls. |
| `orx/statistical-scaling-stress-test` | `research/statistical-scaling-stress-test` | `bb802f8a4d4f8145f18527bd6416afe0644d4d7c` | Divergent sibling; independent statistical checks. |
| `orx/cumulative-evidence-and-resampling-pool-mh` | `research/cumulative-evidence-resampling-pool-mh` | `3957387389fabfbecd0f948aeffa4e11935c77df` | Ancestor; implements Algorithm 2 and the augmented-state checker. |
| `orx/release-candidate-cumulative-evidence` | `release/reward-model-smc-candidate` | `dcce92c8d65d0d21cad7f3c349c76a462ad1c878` | Ancestor; assembles the release candidate. |
| `orx/independent-complexity-and-judge-visible-v2` | `research/independent-complexity-judge-visible-v2` | `05d263db148bb743f066720f36e31e38e377c2c3` | Divergent sibling; independent complexity and evaluator-visible checks. |
| `orx/evaluator-blind-criticism-audit` | `audit/evaluator-blind-criticism` | `79db365e8825b4b8b8a2c322009d952b92c6ce0f` | Divergent sibling; blind audit of published evidence. |
| `publication/reward-model-smc-rc` | `release/reward-model-smc-publication` | `6893d486fddee3958e2ddf39fcfaeb2b2365095f` | Ancestor; exact publication mirror and approval record. |

## Interpretation

- `main` is the maintained reader-facing surface after cleanup.
- `research/*` branches retain exploratory or independently corroborating
  work; their presence does not make every historical conclusion authoritative.
- `audit/*` contains adversarial or evaluator-facing review work.
- `release/*` contains release candidates and publication records.
- Historical commands in `reports/reward-model-smc-reproduction/commands.md`
  may mention the old names because they are provenance records. Current links
  use the clean names above.

## Rename policy

The GitHub repository target is
[MachineLearning-Nerd/icml26-reward-model-smc](https://github.com/MachineLearning-Nerd/icml26-reward-model-smc).
The old repository name and branch names are being replaced only after the
mapping and local documentation are committed. Remote verification must show
`main` as the default branch and all nine mapped branches present under their
clean names.
