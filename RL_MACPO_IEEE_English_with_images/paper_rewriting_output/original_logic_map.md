# Original Logic Map

Source draft: `conference_new_ready.tex` (IEEE conference class, title *Conflict-Gated Communication for Distributed Black-Box Optimization*), mapped before the related-work overlap pass. Earlier Chinese notes in `初稿_latex源码/初稿.tex` are a different argument (RL-MACPO as a stack of four mechanisms, method only, no experiments) and are not the controlling draft.

## Reader question the draft already answers

When should agents open neighbor negotiation in black-box network-based distributed optimization (NDO) under a communication budget, and what quality loss is incurred by skipping low-conflict rounds?

## Section sequence

| Order | Unit | Reader question | Move sequence | Evidence used | Defect label |
|---|---|---|---|---|---|
| 1 | Abstract | What is promised in one screen? | Physical budget, always-on waste, three-layer gate, RL after the gate, three guarantees, up to 90% fewer triggers, MASOIE plug-in with a gentler fail-safe | Abstract numbers already tied to later tables | Fixed relative to an earlier app-heavy abstract; theory and MASOIE boundary are present |
| 2 | Introduction | Why is always-on negotiation unsustainable, and what does this paper add? | UAV / VEC / grid examples, NDO definition, gradient and event-triggered contrast, two research questions, itemized contributions, roadmap | `ref_dopt_*`, `ref_macpo`, contribution bullets C1–C5 | `background-stack` risk is reduced by the itemized list; physical examples are repeated later in Related Work |
| 3 | Problem | What is formally optimized? | Local variable sets, global sum \(F\), consensus constraints, penalized local objective \(h_i\) vs reported \(F\) | Eqs. local variable set, global objective, distributed formulation | Clear; penalty-free reporting rule is stated |
| 4 | Method | How does the gate decide, and what happens after it opens? | Architecture figure, conflict index, three-layer gate, variable selection, negotiation, penalty interface, propositions | Props. fail-safe, skip, intermittent consensus; architecture figure | Design rationale is present, not a bare recipe |
| 5 | Related Work | Where does the gate sit relative to prior communication-efficient methods? | Event-triggered / federated triggers, penalty cooperative evolution, RL parameter control, physical applications | Same application citations as the introduction | Overlap: the physical-applications paragraph restates the introduction’s UAV/VEC/grid story instead of only positioning those papers |
| 6 | Experiments | Do the promises survive matched budgets? | Roadmap sentence mapping blocks to contributions, settings, ablations, MACPO comparison, communication efficiency with theory figures, MASOIE, dispatch pilots | Tables for F1–F18, comm-rate, MASOIE, IEEE cases; Figs. universality, skip bound, convergence, recovery | Results are claim-mapped, not a pure metric dump; F2/F4 default-gate failure is reported |
| 7 | Conclusion | What is claimed and what is refused? | Recap of the timing/negotiation split, five-claim validation order, limitations on \(h_i\) vs \(F\), MASOIE scope, future work | Points back to the same figures and propositions | Limits match the claim boundary |
| 8 | Appendices | What supports the drift assumption and the RL module? | Empirical cost model, measured per-loop drift, RL trajectory diagnostics | Drift table; RL figures in the deferred-float input | Supporting, not a second contribution |

## What the pre-rewrite Chinese draft failed to do

`初稿.tex` frames the paper as RL-MACPO: adaptive penalties, gating, variable screening, and simplified conflict detection as co-equal improvements. It stops at methods. It does not separate timing from negotiation, does not state skip or consensus guarantees, and does not report matched-budget fitness. That logic is not the logic of `conference_new_ready.tex`.

## Residual defect carried into the rewrite

Related Work paragraph “Communication-constrained physical applications” repeats the introduction’s three settings and then re-announces the architecture. The reader already met those settings. The paragraph’s job should be to say those application papers justify a budget but do not provide a gradient-free shared-variable gate.
