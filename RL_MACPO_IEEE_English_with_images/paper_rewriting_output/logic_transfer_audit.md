# Logic Transfer Audit

## Executive Verdict

- Logic transfer verdict: Pass for the controlling argument. The manuscript no longer sells four co-equal RL-MACPO gadgets. It sells one timing decision, with negotiation and penalty adaptation downstream of the gate.
- Strongest transferred pattern: Results-as-validation. The experiments opening names which contribution each block tests, and the conclusion repeats that order before stating limits.
- Weakest section before this pass: Related Work, whose last paragraph restated the introduction’s UAV, vehicular, and grid stories.
- Sections requiring another rewrite: None for argument logic. Page compression for a short conference limit is a venue decision, not a missing logic step. Do not compress by deleting the F2/F4 recovery or the \(h_i\) versus \(F\) boundary.

## Whole-Paper Argument Lineage

| Anchor | Original Manuscript | Revised Manuscript | Improvement Type | Pass/Fail |
|---|---|---|---|---|
| Abstract motivation | Physical budgets versus always-on negotiation, then the three-layer gate | Same promise, with RL confined to post-gate penalty weights and MASOIE limited to a gentler fail-safe | Claim boundary kept visible | Pass |
| Introduction opening problem | UAV, VEC, and wide-area dispatch make continuous synchronization costly | Unchanged; those examples stay in the introduction, which is their right place | Territory kept, not duplicated as the related-work ending | Pass |
| Introduction gap sentence | Gradient and event-triggered methods schedule gradients or consensus states, not black-box shared-variable negotiation | Unchanged; this is the operational gap | Gap is testable: a gradient-free conflict proxy | Pass |
| Final Introduction promise | Five itemized contributions: gate, guarantees, matched-budget gains, protocol transfer, modular RL | Unchanged itemized list; related work no longer re-announces the architecture as if it were a new application essay | Contribution list remains the promise the experiments test | Pass |
| Methods rationale sentence | The gate reads local conflict history; RL does not decide \(g_i^t\) | Unchanged | Design need stays separated from the recipe | Pass |
| First Results headline | Roadmap maps ablations, theory figures, fitness tables, MASOIE, and pilots onto contributions | Unchanged | Metric blocks are tied to promises | Pass |
| Discussion first answer sentence | Conclusion answers when to negotiate: skip low-conflict rounds under a fail-safe bound | Unchanged | Answers the research question before listing extras | Pass |
| Discussion closing implication | Limits: no global convergence, bounds on \(h_i\) and the linear model, F2/F4 need a higher trigger rate, IEEE 118 has a detectable offset | Unchanged, and evidence bank E6–E11 forbid stronger readings | Claim boundary enforced | Pass |

## Section Logic Comparison

| Section | Original Logic | Learned Target Logic | Revised Logic | Evidence of Transfer | Verdict |
|---|---|---|---|---|---|
| Abstract | Problem, gate, guarantees, empirical scope | Exemplar abstracts state method, one formal claim, and one transfer result without a universal slogan | Same, with MASOIE recovery stated as a fail-safe change rather than universal success | Abstract text; E8 | Pass |
| Introduction | Field cost, prior lines, two questions, itemized contributions | Journal introductions end the setup with scannable contributions | Itemized list kept; application stories not reopened in related work | Contribution bullets | Pass |
| Methods | Gate then selection, negotiation, and penalty | Methods explain why a component exists | Gate is the timing layer; RL is auxiliary | Section method; E12 | Pass |
| Related Work | Four paragraphs; the last retold the introduction | Related work should delimit, not re-motivate | Application papers now only justify a budget; the gate is pointed to, not re-derived | Edited paragraph in Section related | Pass |
| Results | Claim-mapped blocks, including F2/F4 failure | Results test introduction promises and show the failure mode | Unchanged mapping; numbers only from the evidence bank | E1–E10 | Pass |
| Discussion | Conclusion plus limitations, no separate discussion section | A journal close should resolve the question and refuse over-claim | Conclusion kept as the discussion close; appendices stay evidence, not new claims | E6, E7, E11 | Pass |

## Paragraph Function Transfer

| Section | Paragraph Slot | Original Function | Target Function Template | Revised Function | Transfer Quality |
|---|---:|---|---|---|---|
| Introduction | 1–3 | Territory: physical communication cost | Field problem before the technical gap | Unchanged territory | High |
| Introduction | Contributions | Numbered promises | Scannable contribution list | Unchanged | High |
| Related Work | 4 | Restate UAV/VEC/grid and re-announce the method | Position application literature as constraint evidence, then stop | Cites those papers as budget constraints and sends the reader to Section method for the gate | High |
| Experiments | Opening | Map blocks to contributions | Results-as-validation roadmap | Unchanged | High |
| Conclusion | 3 | State what is not proved | Limitation move after the answer | Unchanged | High |

## Results Narrative Transfer

| Result Subsection | Introduction Promise Tested | Evidence Used | Interpretation Added | Transition/Implication | Verdict |
|---|---|---|---|---|---|
| Gate ablations | Conflict-gated scheduling | E1 | Relative threshold plus fail-safe, not an absolute cutoff | Leads to the always-on comparison | Pass |
| Main F1–F18 | Matched-budget fitness | E2, E4 | Preserve or improve \(F\) under the same cap; not a win on every row | Leads to trigger rates | Pass |
| Communication efficiency | Guarantees plus trigger reduction | E3, E5, E6, E7 | Skip and consensus checks are sandbox or penalized-objective checks | Does not claim full-search convergence | Pass |
| MASOIE | Protocol-agnostic transfer | E8 | Default gate fails on F2/F4; tighter \(K\) recovers | Blocks a universality slogan | Pass |
| Applications | Dispatch transfer of the timing rule | E9, E10 | Communication drops; IEEE-118 offset stays visible | No OPF deployment claim | Pass |

## Shallow Patch Check

| Warning Sign | Observed? | Evidence | Required Fix |
|---|---|---|---|
| Same paragraph order with sentence-level polish | No for the spine; yes for most method equations | Equations, labels, and tables were preserved on purpose | None; preservation was required |
| Mostly append-only revision | No | Related-work paragraph was replaced, not appended | None |
| New claims without evidence bank support | No | This pass adds no numeric claim | None |
| Results still metric-dump style | No | Roadmap sentence and per-block interpretation already present | None |
| Discussion repeats Results without resolving motivation | No | Conclusion answers the timing question, then lists limits | None |
| LaTeX formatting work displaced writing logic | No | The edit is argument positioning | None |
