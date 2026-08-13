# Reproduction status

Updated during repository cleanup on 2026-08-14.

| Item | Status |
| --- | --- |
| Paper association | Confirmed: arXiv `2602.01381v1`, OpenReview `MrIDZjIsNF` |
| Authors | Youheng Zhu; Yiping Lu |
| Reproduction scope | Exact binary finite-state constructions, oracle interactions, SMC laws, and Algorithm 2 MH transitions |
| Claim results | C1–C3, C5, C6 verified within scope; C4 upper bound supported but imported threshold consequence falsified |
| Evidence release | Passed internal contracts, independent checks, negative controls, visibility checks, and manifest checks |
| Live judge | Published Space revision `e646b236...`; current recorded score `0/12`; awaiting judge |
| Strict publication gate | Not ready because the claim-4 qualification and new live evaluation remain unresolved |
| Hardware | Local Apple CPU; no GPU or Hugging Face CPU upgrade |

The evidence release is immutable historical evidence. Documentation and
repository naming cleanup after its pinned commit do not change the reported
measurements. See [publication_gate.json](publication_gate.json) for the
machine-readable gate and [SOURCE_MANIFEST.md](SOURCE_MANIFEST.md) for source
provenance.

## Known limitations

- Finite-state experiments cannot establish every universal quantifier in the
  paper's theorems by themselves.
- The implementation is not an LLM benchmark and does not measure downstream
  language-model quality.
- A reproduction verdict is not a live judge score.
- The claim-4 falsification targets only an imported threshold consequence,
  not Theorem 4.3's valid upper bound.
