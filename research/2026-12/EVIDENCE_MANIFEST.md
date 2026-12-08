# Evidence manifest — 2026-12-08

This folder is a small, reviewable snapshot of analysis outputs. It does not
contain raw model responses, benchmark questions, model weights, medical exam
items, or the November workcopy's later source code. The source workcopy is the
sibling directory `FYP-chen-feedback-workcopy-2026-11-09/` in the original
workspace. The tracked Git branch began at `59d2ba9`; the workcopy had no
`.git` and must not be mistaken for an ancestor commit.

| Snapshot here | Original path below workcopy | SHA-256 of snapshot |
|---|---|---|
| `evidence/bbh_main_analysis.json` | `results/local_bbh_20261126/qwen3_instruct_test/analysis.json` | `EB1E8310C3538A187D64D8F0056B87594F775A571EFF20B1DF9D5878E824FAD1` |
| `evidence/boolean_mechanism_analysis.json` | `results/local_bbh_20261126/controlled_boolean_test/mechanism_analysis.json` | `919BED2CD5D8C0538EC82FD5E596A9A863C7ACCED5DE1984BF90B1F7BEAFEF67` |
| `evidence/bbh_provenance_audit.json` | `results/local_bbh_20261126/final_provenance_audit.json` | `DEB66E713B83EDE994EAD3540F0747793EFB4DBDB9C3A4AFA3733D3198B4ACD2` |
| `evidence/medmcqa_interim_analysis.json` | `results/medmcqa_memory_20261130/test/partial_analysis_20261130.json` | `8631ADCA95910F6C88AF8DFB8219C3E71E1E465EE3E335B0AAFEB3BE7C84C9B8` |

The BBH provenance audit was rerun on December 8, 2026 before copying; it
rewrote its JSON output, hence its snapshot hash differs from a pre-run hash.
It checked the source raw logs, not merely these copied summaries: main test
4,192 outputs / 1,048 questions, label diagnostic 700 / 350, Boolean repair
175 / 175, controlled mechanism 5,000 / 1,000, and label repeat 700 / 350;
all recorded outputs had `VALID` status. The per-run raw response hashes are
inside `bbh_provenance_audit.json`. This is a local audit; the raw logs are not
published here, so an outside reviewer can inspect the summary arithmetic but
cannot independently rescore every model answer from this branch alone.

Primary narrative records still in the workcopy:

- `docs/FINAL_BEGINNER_REPORT_2026-11-26.md`, `docs/TEAM_METHOD_LARGE_BBH_RESULTS_2026-11-26.md`, and `docs/REPRODUCE_2026-11-26.md`.
- `docs/MEDMCQA_EXPERIMENT_PROTOCOL_2026-11-30.md` and `docs/MEDMCQA_PARTIAL_RESULTS_2026-11-30.md`.
- `docs/RELATED_WORK_UPDATE_2026-11-26.md` and `docs/GITHUB_CHANGE_PRIORITIES_2026-11-26.md`.
- `nov/README.md` and `nov/WORK_NODE_ALIGNMENT.md` are separate planning records in the parent workspace; the November 19 proposal predates the November 26/30 results.

Verification performed on 2026-12-08:

1. `python scripts/audit_final_study.py` in the workcopy returned successfully
   and reproduced the counts above, without inference calls.
2. The tracked Git branch's 26 tests passed using the workcopy's installed
   virtual environment and `PYTHONPATH` set to this clone's `src`.
3. A plain `python -m pytest -q` from the default Conda Python failed during
   collection because `chromadb` was absent. That is an environment failure,
   not a failed experiment or a project test assertion.

No medical test was resumed. Its 373 remaining selected questions are unrun.
