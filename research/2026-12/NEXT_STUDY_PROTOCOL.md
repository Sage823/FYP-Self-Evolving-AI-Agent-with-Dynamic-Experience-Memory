# Proposed next study: correction quality, applicability and utility

**Status:** design proposal written 2026-12-08; no new model runs or data labels
were created for it. This protocol requires a new version and freeze record
before use. The official BBH items already inspected in November are not an
unseen confirmation test.

## Question and predictions

For new correction sources, when does a retrieved experience improve the
answer to a new question, and can a low-cost gate avoid harm while retaining
rescue? Separate three properties that current experiments often collapse:
**semantic validity** of the stored rule, **applicability** to this query, and
**actual utility** measured by paired answer change. A rule can be true but
unhelpful, applicable but misused, or false yet act as an accidental cue.

Predictions to test on held-out sources: (H1) random small utility validation
admits some semantically invalid memories; (H2) balanced, claim-discriminating
probes reduce that admission rate at equal checking cost; (H3) a gate that uses
semantic and applicability checks reduces harms per 100 injected items without
erasing all rescues. H3 fails if it merely rejects almost everything and
performs like no-memory. All are hypotheses, not current findings.

## Units, data and freeze

1. Define an independent **source episode** as one feedback question,
   response, verified correction, and candidate derived memory. Aim for at
   least 20 episodes across several task families and error shapes; sample
   and freeze source selection without looking at outcome questions. Twenty is
   a feasibility floor, not a power guarantee. Prefer rights-cleared public
   reasoning data or newly authored tasks with solver validation.
2. Keep train/development, source feedback, gate tuning, and final target
   questions disjoint by exact and semantic-near-duplicate checks. Preserve
   stable IDs, source version, hashes, annotation history and exclusions.
   Freeze model digest, prompts, extraction, bank, retriever, thresholds,
   outcomes and planned comparisons before opening final target answers.
3. Give each source a prespecified set of applicable, near-miss and unrelated
   targets, with source-answer-aligned and opposite-answer targets balanced.
   A second reviewer should label applicability and semantic rule validity
   blind to model outcomes; adjudicate disagreements and report agreement.
   When a rule is executable, verify it with a solver as well.
4. For a rule claim, create balanced **discriminating** probes where plausible
   correct and incorrect interpretations produce different keys. Match the
   number and inference budget to random validation probes. Keep all probes
   separate from final target outcomes. Log the fraction genuinely
   discriminating before measuring gate performance.

## Conditions and fair comparison

Use the same target questions, answer model, decoding, output schema and
request budget for N (no memory), G (generic context), R (raw correction), L
(abstract lesson), and at least one simple gate. Compare: random utility
validation, discriminating-probe gate, and an applicability-only gate if
annotation/computation allows. Record memory construction and checking cost;
do not call a more expensive gate superior without showing that cost. Use
length-matched or information-matched controls for old-answer removal and
prompt-format changes. Predefine whether a rejected memory reuses the exact N
answer or issues a fresh call; if fresh, report sampling variance separately.

This proposal does not claim to implement ReasoningBank, UMEM, CounterMem or
the ACL 2026 evaluator. A direct named-method comparison requires a faithful,
auditable same-model, same-task, same-budget implementation; otherwise label
the comparator as a simplified baseline and list omitted components.

## Outcomes and analysis

- Primary: source-averaged paired accuracy change against N on the unseen
  target set; harm rate among questions N answered correctly; rescue rate
  among questions N answered incorrectly. Report item count *and* independent
  source count, with source-cluster intervals and per-source effects.
- Gate quality: invalid-memory admission, valid-memory rejection, query-level
  applicability precision/recall against blind labels, acceptance and actual
  injection rates. A good gate must retain useful rescues and limit harm.
- Mechanism: answer-label distribution, source-answer agreement, matched
  label-permutation and answer-field masking effects. These measure observable
  output changes; they do not reveal internal reasoning.
- Quality and cost: format/technical failures by arm; prompt/input/output
  tokens; construction, annotation and gate calls; exact model and retriever
  versions. Invalid outputs remain in the assigned denominator and receive a
  separate valid-only sensitivity analysis.
- Preselect a small family of main comparisons and a multiplicity method.
  Show raw rescue/harm counts and uncertainty; do not make a claim from a
  within-source item-level p-value alone. State a minimum practically useful
  improvement before examining final results.

## Stop/go criteria and record keeping

Before final evaluation, require complete source provenance, a clean model
preflight, high answer-format validity, blind labels for the evaluation subset,
frozen splits and sufficient genuinely discriminating probes. If these fail,
repair the pipeline using development data and version the protocol; do not
filter final items after observing outcomes. Publish a manifest, analysis code,
aggregate/per-item results where rights permit, and an explicit accounting of
failed or excluded calls. Keep licensed medical questions and model weights
out of the Git repository unless rights are resolved.
