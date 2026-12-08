# Project audit and research assessment

**Date:** 2026-12-08 (Asia/Shanghai). **Scope:** tracked team branch at
`59d2ba9`, later unversioned Chen-feedback workcopy through 2026-11-30,
November planning/proposal records, and a targeted check of closest papers.
This is a research audit, not a new inference experiment or systematic review.
Numerical source snapshots and limitations are in [the manifest](EVIDENCE_MANIFEST.md).

## 1. Executive judgment

The actual research question has narrowed from a broad “self-evolving AI agent”
to **whether a correction from an earlier task can be stored, retrieved, and
used beneficially on a new, objectively scored task**. The project already has
a real software loop, paired comparisons, candidate-level retrieval logging,
frozen local experiments, and useful negative findings. Its evidence does **not**
yet show a reliable overall benefit from memory, a general harm effect, a novel
memory gate, or clinical utility. The strongest publishable *lead* is a
testable failure mode: a semantically wrong abstract rule passed a small
utility check; repairing it helped on questions that distinguish the rules,
yet even the repaired memory substantially underperformed no memory on an
independent constructed distribution. A second lead is the gap between
retrieval relevance, query applicability, and answer benefit.

**Decision:** treat the current material as a strong diagnostic case study and
build a new, source-level confirmatory experiment. Do not frame the old runs
as a positive method paper. The existing official-BBH test has been inspected
under several variants; reuse it for debugging or replication, not as an
unseen confirmation sample. Do not merge the November code tree wholesale
into this Git branch.

## 2. What exists and how it evolved

| Period | Work done | Evidence grade / interpretation |
|---|---|---|
| September | Proposal and small demonstration: raw correction R versus abstract lesson L, retrieval and repeated-error measurement. | Aim and prototype, not a completed evaluation. |
| October | Team Git implementation: `src/experience_agent/`, benchmark generator, response cache, Chroma-backed memory, status-aware runner, offline tests. October 27 expanded v3 used 20 eligible B1 follow-up questions; N 12/19 errors, R 7/19, L 7/20; paired p=.070 and .180 versus N. | Small, single-family, generated-task pilot. Different valid denominators prevent reading the raw rates as a clean three-way effect. |
| November 9 | Tracked branch logged ranked pre-threshold candidates separately from selected, injected memories. v4–v6 workcopy explored transfer, answer contamination and near misses. | Valuable debugging; changing protocols and cache/retry issues prohibit pooling. |
| November 19 | Formal proposal for supervisor updated scope and related work; several questions about labels, setting and fair baselines remained open. | Planning snapshot predating later experiments. Simulated postdoc dialogue in `nov/SHADOW_LOG.md` is not actual external feedback. |
| November 26 | Official BBH adaptation, team-method local replication, and independent Boolean mechanism test. Logs, freeze records, partial source snapshots and audits exist in the unversioned workcopy. | Strongest completed local evidence, but one local model, limited independent memory sources, and previously inspected BBH test for later replications. |
| November 30 | MedMCQA exam-QA study frozen and started. 627/1,000 selected held-out items have complete paired outputs. The run was paused; 373 remain. | Interim fixed-order prefix. No final 1,000-item outcome or clinical validation. |

The original repository has only 48 tracked files (about 0.4 MB). Its ignored
`results/` and `.venv/` explain why the local checkout appears far larger.
The later workcopy has about 50,000 files / 10 GB, including generated runs and
model artifacts, and no Git history. `dec` is an isolated clone on branch
`dec/research-audit-20261208` so the earlier team branches remain intact.

## 3. System and experimental design

The core software asks a question with no memory, observes a scored correction
on a feedback item, stores either correction text R or an extracted lesson L,
embeds memories, retrieves top-k candidates, applies a similarity cutoff, then
answers new questions. The tracked branch's candidate trace makes it possible
to distinguish **retrieval miss**, **threshold rejection**, **actual injection**,
and **answer change**. Its same-family “hit” is explicitly a proxy; it is not
an independently reviewed item-memory applicability label. The system uses
external text memory, not model weight updates. “Self-evolving” is therefore
too broad as an empirical description.

The November 26 official-BBH adaptation used six task families and 1,498
deduplicated original questions: 150 development, 150 feedback, 150 validation,
and 1,048 test. It separated source corrections from test items and froze a
Qwen3 4B Instruct local model, answer schema and memory before test. N means
no memory, G generic reminder, R an earlier raw corrected example, L an
abstract lesson. The main R/L experiment *routed by task family* to isolate
memory text; it did **not** measure the full similarity retriever. The later
team-method replication used the retriever and original team admission and
threshold settings, but reused previously observed test questions and changed
the original remote model to local Qwen3. Those are two separate protocols.

The controlled Boolean supplement used 1,000 program-generated items with
independent answer checking and 500 prespecified rule-discriminating items,
balanced within strata. C only repaired `not > or > and` to the correct
`not > and > or` in L. The generated benchmark is an **independent mechanism
distribution**, not additional official BBH test items. The number of questions
is not the number of independent memories: the central mechanism result uses
one Boolean source lesson. Its statistics mainly quantify item-level behavior
conditional on that source/model/distribution.

The medical follow-up uses a pinned MedMCQA dataset version and a **local
1,000-item holdout from its labeled development split**, not the hidden-label
official test. A frozen bank of 51 feedback corrections is queried with
MiniLM/Chroma top-1. The four answer arms are N, G, R, and R_E; R_E injects the
same retrieved correction only when the same local Qwen3 model judges the
current question `APPLICABLE`. This is a query-level gate, not a memory-storage
quality test. Exam-question exact-match accuracy says nothing directly about
care quality or safety.

## 4. Results, with the right denominators

### Completed official-BBH main test

| Arm | Correct / 1,048 | Accuracy | Rescue / harm versus N |
|---|---:|---:|---:|
| N | 697 | 66.51% | — |
| G | 677 | 64.60% | 30 / 50 |
| R | 678 | 64.69% | 98 / 117 |
| L | 687 | 65.55% | 88 / 98 |
| V, validation-selected L or N | 709 | 67.65% | 28 / 16 |

The four prespecified main paired comparisons, with Holm correction, were not
significant (N→G p=.132; N→R p=.659; N→L p=1; R→L p=1). V was secondary;
its unadjusted N→V p=.096. All 4,192 main outputs were format-valid. R and L
used about 63% and 45% more input tokens than N, respectively. Neither
“abstract memory wins” nor “no effect exists” follows from these estimates.

### Completed mechanism and full-retriever diagnostics

| Comparison | Observation | Boundary |
|---|---|---|
| Boolean supplement | N 695/1000; L 520/1000; repaired C 540/1000. C rescued 29 L errors and harmed 9 L successes: +2.0 pp, prespecified Holm p=.00166. On the 500 discriminating items: +3.6 pp, p=.0000801. | The text repair helps in this one-source mechanism set, while C remains 15.5 pp below N. It does not prove a generally useful gate. |
| Source-answer direction | R scored 481/500 where the new key was True and 115/500 where it was False; R answered True on 86.6% of the supplement. | Strong output-direction association, not proof of internal answer copying; item shapes and source content may confound it. |
| Team-method BBH retriever | In 698 admitted test items, R was injected 0 times at fixed `.45` threshold; L injected 661 times at `.35`, with 51 rescues / 69 harms; 643/661 selected memories matched the same task family. | High family match did not imply net benefit; this is exploratory because those test items had already been inspected. The R arm provides no injected-memory contrast. |
| Labels/answer field | Masking or permuting an old source answer yielded mixed, statistically unsettled effects; repeat outputs sometimes changed even under identical payloads. | Keep these as diagnostic hypotheses; do not claim a stable causal copying mechanism. |

### MedMCQA interim observation only

At pause, the first 627/1,000 selected items were paired across all arms:
N 348/627 (55.50%), G 353 (56.30%), R 347 (55.34%), R_E 344 (54.86%).
Versus N, R rescued 56 and harmed 57 (exact paired p=1); R_E rescued 0 and
harmed 4 (p=.125). The evaluator accepted only 7/627 top-1 matches (1.1%);
564 were rejected and 56 uncertain. There were 49 unique retrieved source
memories in the complete prefix. Its source-cluster bootstrap interval for
R_E excludes zero while the exact paired test does not; with just four harms,
seven accepted injections and one fixed bank, that interval is a conditional
sensitivity calculation, **not** proof of a negative general effect. The
remaining 373 questions cannot be selected, re-ordered or retuned from these
interim outcomes if the frozen study is ever completed.

## 5. What the project accomplished and what remains difficult

**Concrete progress:** (1) status-aware scoring separated truncation and API
failure from reasoning errors; (2) candidate/selected traces identified why
R often never reaches the model; (3) frozen, disjoint splits and raw logs made
the larger BBH work auditable; (4) rescue/harm analysis exposed effects hidden
by net accuracy; (5) a rule-level intervention supplied a better mechanism
test than simply adding more nondiscriminating questions. The December 8
offline provenance audit reproduced output counts and log hashes; see manifest.

**Current bottlenecks:** few independent correction sources; abstract lessons
can introduce unsupported claims; same-family labels are weak applicability
labels; model outputs vary on exact-payload reruns; prompt length and old
answers can confound R/L contrasts; late experiments used a different local
model from the team configuration; some official-BBH items have been reused
after inspecting outcomes; the medical evaluator is the answering model;
copyright/provenance of exam questions limits redistribution; and no physician
has reviewed medical corrections. A single bank and model cannot support
population-level claims about agent memory or medicine.

## 6. Related work and contribution boundary

This is a **targeted narrative check**, not an exhaustive novelty search.
[ReasoningBank](https://arxiv.org/abs/2509.25140) and
[UMEM](https://arxiv.org/abs/2602.10652) already study distilled and reusable
experiences. [CounterMem](https://arxiv.org/abs/2609.31874) already addresses
harmful reuse and applicability. [Xiong et al., ACL 2026](https://aclanthology.org/2026.acl-long.27/)
show experience-following, error propagation and misaligned replay under
memory management. [Cho and Park, EMNLP 2026](https://aclanthology.org/2026.findings-emnlp.244/)
explicitly compare enabled/disabled retrieval on the same retrieved tasks;
rescue/harm alone is not a new metric. [Min et al., EMNLP 2022](https://aclanthology.org/2022.emnlp-main.759/)
and [Zhao et al., ICML 2021](https://proceedings.mlr.press/v139/zhao21c.html)
constrain interpretation of source-label effects. [MedMCQA](https://proceedings.mlr.press/v174/pal22a.html)
is an exam-QA dataset, not a clinical task. These primary records were checked
on December 8; the workcopy's broader November literature table remains a
lead list, not a verified systematic review or matched SOTA comparison.

A credible contribution would be a **source-balanced evaluation protocol for
semantic validity, question-level applicability, and actual answer utility**,
plus a demonstrated intervention that improves a prespecified benefit/harm
tradeoff on unseen sources. This is a hypothesis, not a novelty or performance
claim. A purely descriptive paper could still be useful if it releases a
rigorous failure taxonomy and reproducible, rights-cleared artifacts, but
the closest papers require explicit differentiation.

## 7. Immediate changes and next decision

This branch adds an evidence manifest, compact result snapshots, this audit,
and a [new-study protocol](NEXT_STUDY_PROTOCOL.md). This is a substantive
documentation and reproducibility improvement: it prevents the tracked October
README, November proposal, later completed BBH results, and paused medical run
from being conflated. The old code and dataset have not been silently replaced.

Before a new empirical claim: independently verify the workcopy's selected
code/data hashes, resolve data redistribution rights, obtain multiple sources
and blind applicability judgments, specify a same-budget comparator, and
reserve a genuinely unseen test set. For the paused MedMCQA study, first make
an explicit decision whether to complete the remaining frozen 373 items; if
completed, disclose that the prefix had already been inspected and make no
post-interim parameter changes. Its full 1,000 should be treated as one
study, not a new independent confirmation.
