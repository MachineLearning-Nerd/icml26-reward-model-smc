# Legacy output directory

The former `outputs/verify_run.log` and `outputs/verdict.json` files were
removed during the repository audit. They described a small proxy verifier
and reported misleading all-pass or partial-pass summaries; they were not
produced by the current claim-faithful release runner.

Use these authoritative paths instead:

- [`repro/src/verify_smc.py`](../repro/src/verify_smc.py) — fixed runner;
- [`evidence/release-2026-07-24/verdicts.json`](../evidence/release-2026-07-24/verdicts.json) — release verdicts;
- [`publication_gate.json`](../publication_gate.json) — conservative gate;
- [`STATUS.md`](../STATUS.md) — human-readable current status.

Do not recreate root-level proxy verdict files with the same names. New runs
should use a new evidence-release directory and a new manifest.
