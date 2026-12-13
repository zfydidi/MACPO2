# Reviewer Audit

**Scientific status: 审计完成，仍有开放风险.**

The six-criterion table is a review checklist. A complete table is not a finding that every objection is closed by evidence. Process gates can pass while the items marked Open below remain unresolved. Status labels mean:

- **Acknowledged** — the manuscript states the limit. The underlying issue is not closed.
- **Open** — the check or the derivation is still missing.
- **Closed** — a stated comparison, with hypothesis, variables, and result, answers the objection. No row below is Closed.

Grounded in the manuscript propositions, evidence bank E1–E12, and the wording pass that limits linear-model claims to a state-independent Bernoulli gate.

## Reviewer Value Map

| Reviewer criterion | What reviewers/editors want | Our manuscript evidence | Current weakness | Revision action |
|---|---|---|---|---|
| Novelty | A delta versus always-on penalty negotiation and versus gradient or event-triggered scheduling. | Introduction contribution list; related-work paragraphs that say those triggers need gradients or consensus error. | A reviewer can still call the gate a heuristic on top of MACPO. | Keep the protocol-agnostic sandbox and the MASOIE plug-in as the answer, and do not describe the gate as a new local optimizer. |
| Significance | A communication saving that matters under a matched evaluation budget, with the quality loss named. | E3 trigger reduction near 90% on several functions and about 8% average rate on F1–F18; E2 fitness comparison; E9 dispatch communication drops of 41–88%. | Trigger rate is not measured bandwidth in bytes. | State trigger rate as negotiation openings, which the communication-efficiency section already does, and do not convert it into a bandwidth percentage. |
| Technical soundness | Each bound names its hypothesis, the variable it controls, and the result that would refute it. | Fail-safe is conditional on per-step gap drift. Skip algebra matches an average CI. Linear consensus is a state-independent Bernoulli model. | The skip identity assumes negotiation does not change \(f_i\); that match to the solver is unchecked. The cumulative bound uses an EMA increment that is not derived from the gap assumption. Figs. skip_bound and gated_convergence are consistency checks of those models, not proofs about MACPO. | Keep the narrowed wording. Before submission, audit the negotiation update against the \(f_i\)-unchanged step, and either derive the gap-to-EMA step or leave the cumulative bound explicitly hypothetical. |
| Evidence sufficiency | Ablations, a same-codebase baseline, a cross-protocol check, and a visible failure mode. | E1 gate variants; E2 MACPO tables; E5 sandbox; E8 MASOIE with F2/F4 failure and recovery. | MASOIE uses 10 runs and 20 agents, not the full MACPO configuration. MAES-CCSA has no matched run because the code is unavailable. | Keep the sample size in the caption and the code absence in the limitations. Do not fill the gap with a simulated MAES number. |
| Clarity | One spine a reviewer can scan: when to negotiate, then how, then what was tested. | Itemized contributions, experiments roadmap, conclusion in the same order. | The related-work application paragraph used to retell the introduction. The manuscript is long. | The application paragraph now points to Section intro for the stories and Section method for the gate. Length is recorded under venue fit rather than hidden by deleting evidence. |
| Venue fit | An IEEE journal article on evolutionary or distributed black-box optimization, with theory paired to a figure. | Config target is an IEEE journal, not a fixed 8-page conference slot. Six body sections plus three appendices. | 26 PDF pages will miss a short conference cap and may still be long for some IEEE journals. | If a page cap is chosen later, move appendices to a supplement. Do not drop the F2/F4 recovery or the \(h_i\) versus \(F\) sentence to save space. |

## Reviewer Objection Register

| Likely objection | Where triggered | Severity | What the reviewer may say | Preemptive fix | Status |
|---|---|---|---|---|---|
| This is only MACPO plus a heuristic | Main benchmarks use the MACPO shell | MAJOR | The gains might be an implementation tweak, not a scheduling layer. | Sandbox and MASOIE show the gate on other rules (E5, E8). They do not prove the same effect inside every MACPO subroutine. | Acknowledged |
| Skipping negotiation must hurt quality | Skip proposition and fitness tables | MAJOR | Sparse communication usually sacrifices the objective. | The manuscript separates \(F\) from \(h_i\) and refuses a bound on pure \(F\). Fig. skip_bound checks an aggregate sandbox penalty, not each agent's \(h_i\). | Acknowledged |
| The gate is not universal | Gossip panel and MASOIE F2/F4 | MAJOR | Default settings fail when consensus is critical. | F2/F4 failure at the default \(K\), and recovery when \(K\) is tightened, are reported (E8). Gossip is not a 100% win. | Acknowledged |
| Theory is disconnected from the search | Propositions versus benchmark tables | MAJOR | Linearized consensus is not MACPO convergence. | Wording now limits per-message efficiency to the state-independent linear model. The state-dependent gate used in the benchmarks is outside that theorem. | Open |
| Skip identity versus the solver | Proposition skip and Algorithm negotiation | MAJOR | If negotiation re-evaluates the population or changes \(f_i\), then \(h_i(x)-h_i(\mathcal{N}x)\) is not only the penalty difference. | Algorithm negotiation ends by re-evaluating the local population, so the \(f_i\)-unchanged step is not what that algorithm states. A line-by-line check of every solver branch is still open. | Open |
| Penalty argument versus the gate index | Eq. conflict term and calculate_conflict | MAJOR | Lipschitz continuity does not make the penalty drop nonnegative. | \(\phi\) is required to be nondecreasing on \([0,\infty)\). The skip bound is again written on the smoothed index \(\mathrm{CI}_i^t\). The solver penalty still sums the instantaneous normalized gap, so that correspondence remains open. | Open |
| Cumulative bound skips the EMA step | Corollary skip cumulative | MAJOR | The gap assumption controls \(e_d\). The corollary applies an increment to \(\hat\mu_{\mathrm{CI}}\). | The display is now conditional on two extra hypotheses. The map from gap to CI to EMA, including \(\gamma\), is not derived. | Open |
| Euclidean norm needs symmetry | Proposition intermittent | MAJOR | Eigenvalues of a non-normal operator do not give the Euclidean norm bound. | The proposition now requires a symmetric \(\mathbf{W}\), a connected undirected graph, and an i.i.d. gate independent of state and history. The figure uses that Bernoulli model. The state-dependent conflict gate remains outside the theorem. | Open |
| No global convergence | Conclusion | MINOR | Distributed nonconvex search is left without a global rate. | The conclusion refuses a global rate. Measured drift supports the assumption only as an observation (E11). | Acknowledged |
| MASOIE sample is small | MASOIE table | MAJOR | Ten runs on twenty agents is a pilot, not the main benchmark. | Caption and limitations keep n=10 and the reduced agent count. No extra runs were fabricated. | Open |
| Manuscript length | Full PDF | MAJOR | A reviewer or editor may desk-reject or demand a cut before review. | Compression waits on a chosen page cap. | Open |
| IEEE-118 fitness offset | Application table | MINOR | Mean cost moves even when the median change is small. | The table keeps Wilcoxon \(p=0.01\) and the conclusion names the offset (E10). Disclosure is not a demonstration that the offset is negligible. | Acknowledged |

## Editorial Fit Map

- **Venue fit:** The configured target is an IEEE journal on evolutionary or distributed optimization. The paper’s mix of a scheduling method, local guarantees, and benchmark-plus-pilot evidence matches that scope. It does not match a short conference page cap; `conference_new_ready.pdf` is 26 pages before this pass’s small related-work edit.
- **Editor-facing value:** The timing decision is separated from the negotiation rule, and F2/F4 failure is reported. That is a reason to read the paper. It is not a statement that the open theory-to-code items are resolved.
- **Desk-reject risks:** Length remains Open. Before a formal review, four checks are still open: whether negotiation changes \(f_i\); the derivation from gap to EMA-CI; the correspondence between the smoothed penalty in the skip bound and the implemented penalty; and keeping the per-message statement inside the symmetric, state-independent linear model. The symmetry and i.i.d. gate conditions are now in the proposition. They do not extend that statement to the state-dependent conflict gate.
- **Submission files:** `conference_new_ready.tex` is the source. `paper_rewriting_output/final_paper/main.tex` is a copy of that file. `conference_new_ready.pdf`, `final_paper/main.pdf`, and `final_paper/paper.pdf` are the same PDF bytes produced from that source.
