# LaTeX Report

- Workflow: rewrite_existing
- Status: PASS
- Engine: pdfTeX via latexmk (TeX Live 2025)
- Manuscript: `final_paper/main.tex`
- PDF: `final_paper/main.pdf` and `final_paper/paper.pdf` (same file hash, 26 pages); both also match `conference_new_ready.pdf`
- Word: `final_paper/paper.docx` (regenerated from the synchronized `main.tex` via `latexpand` + pandoc; `word_guard.py` Status: PASS, Times New Roman)
- Section budget: 9 top-level sections (6 body + 3 appendices). `section_economy_check.py --max-sections 9` Status: PASS

## What changed in this assembly

- Related-work application paragraph no longer retells the introduction. It cites the same application papers as budget constraints and points to the method section for the gate.
- The experiments roadmap cited `tab:macpo_rl_mean_f1_f6`, which has no label. It now cites `tab:macpo_style_all`, the F1–F6 table. After that change, latexmk reported no undefined references.
- The skip proposition now bounds a gate-level proxy defined from smoothed gaps. It explicitly does not bound the implemented instantaneous-gap penalty or the re-evaluated local objective. The sandbox plot is described as a numerical pattern, not theorem validation.
- The MASOIE F2/F4 explanation is presented as an empirical interpretation, not a prediction from the proxy or linear-consensus propositions.
- After these edits, `main.tex` was compiled successfully (26 pages), and the three PDF files were synchronized. The compile log contains no undefined-reference or undefined-citation warnings.
- `media/` is a symlink to the manuscript image directory. Supplementary inputs `conference_new_ready_supplement_scenarios.tex` and `conference_new_ready_deferred_floats.tex` sit beside `main.tex`.

## Guard notes

`latex_guard.py` exited 0. It does not expand `\input`, so labels defined in the two input files are reported as missing when the guard reads `main.tex` alone. pdfLaTeX resolves those labels. The guard also warns that 43 `\bibitem` entries are not cited. They were already in the draft bibliography and were not deleted in this pass.

Overfull boxes remain in the compiled log. They do not stop compilation.

## Word

Pandoc does not execute TikZ. Equations and tables are converted as pandoc LaTeX allows. The docx opens with the paper title. Fonts were set to Times New Roman by `word_guard.py --fix-fonts`.
