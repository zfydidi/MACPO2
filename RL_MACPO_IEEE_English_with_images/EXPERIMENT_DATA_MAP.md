# Experiment Data Map

Index from manuscript tables and figures to files already in this repository. Paths are relative to the MACPO2 repository root. This file does not add results; it only points at existing logs and JSON summaries.

| Paper anchor | Local path |
|---|---|
| F1–F6 MACPO LLSO logs | `MACPO_original_output/LLSO_25runs/` |
| F1–F6 Proposed LLSO logs | `ablation_experiments/Exp4_Variable_Selection/MACPO2_WithSelection_0.9_0.7_0.5/output/` |
| F7–F18 Proposed LLSO logs | `MACPO2_deployment/output/LLSO/` |
| Communication-rate aggregate | `ablation_experiments/results/comm_rate_f1_f18/` and `RL_MACPO_IEEE_English_with_images/media/comm_rate_f1_f18.json` |
| F1–F6 recomputed table | `RL_MACPO_IEEE_English_with_images/media/table_f1_f6_recomputed.json` |
| F7–F18 recomputed table | `RL_MACPO_IEEE_English_with_images/media/table_f7_f18_recomputed.json` |
| Gate and penalty-controller summaries | `RL_MACPO_IEEE_English_with_images/media/penalty_controller_f3_f5.json`, `lambda_sensitivity_f3_f5.json` |
| MASOIE gated runs | `RL_MACPO_IEEE_English_with_images/media/masoie_gated_ablation.json`, `masoie_gated_ksweep.json` |
| Drift appendix | `RL_MACPO_IEEE_English_with_images/media/appendix_drift_f1_f6.json` |
| IEEE-30 sample summary used in the zip | `power_dispatch_sim/output/power_IEEE30_20260630_114805/summary.json` |
| Other dispatch outputs | `power_dispatch_sim/output/` |
| Figure PDFs | `RL_MACPO_IEEE_English_with_images/media/` |

Full 25-run logs are not copied into `Supplementary.zip`. The zip keeps this index, gate defaults, the paired-seed note, JSON summaries, the listed scripts, shared `utils/`, three sample F1–F3 logs, and the IEEE-30 summary above.
