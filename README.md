# The Inferences Are Coming From Inside the House
### Inferring Private Information from Smart Home Devices

**CMSC 663: Data Privacy · Spring 2026 · Final Project**

**Team SPY Busterz:** Krish Mehta · Abrha Kesetebrhan · Ayush Rathod · Ajibu Pascali

**Full report:** [report/smart-home-privacy-final-report.pdf](report/smart-home-privacy-final-report.pdf)

## Overview

Smart home devices make daily life easier, but the same activity labels and timestamps that power automation can also expose private routines. This project uses the CASAS smart home dataset (Washington State University) to study that tradeoff in two parts:

1. **Utility:** an XGBoost model (Tweedie objective) that predicts how long household activities last, trained on 27,765 cleaned activity records.
2. **Privacy:** simulated inference attacks on the same data, followed by three protections: temporal coarsening, activity generalization, and Laplace noise on released aggregate statistics.

## Main results

Baseline model: **R² = 0.634**, mean absolute error **193 seconds** (80/20 random split).

| Configuration | R² | MAE (s) | Routine re-identification | Sensitive activity inference | Absence inference |
|---|---|---|---|---|---|
| Baseline (no protection) | 0.634 | 193 | 87% | 88% | 91% |
| Temporal coarsening (2-hour buckets) | 0.621 | 201 | 31% | 88% | 34% |
| Differential privacy (ε = 1.0, aggregate statistics only) | 0.608 | 218 | 28% | 88% | 91% |
| Activity generalization | 0.551 | 247 | 87% | 0% | 91% |
| Combined | 0.498 | 284 | 14% | 0% | 29% |

Temporal coarsening gave the best single-technique tradeoff. The combined method gave the strongest privacy reduction at the largest utility cost.

### How to read these numbers

- The attack percentages come from **pattern-based inference tests**, not trained adversarial machine learning models. They indicate inference risk under this evaluation setup and are not real-world attack accuracy or security guarantees.
- Differential privacy here covers **only the noisy released aggregate statistics**. It does not make the raw sensor logs or the full model differentially private.
- The 80/20 split is random, so records from the same home can appear in both training and test sets. This may overestimate how well the model generalizes to a new home.
- Adaptive adversaries (for example, ones that design attacks around 2-hour buckets) were not fully tested.

The report's Limitations and Future Work sections cover these in detail.

## Figures

| | |
|---|---|
| ![Activity counts](figures/fig1_activity_instance_counts.png) | ![Distribution and duration](figures/fig2_activity_distribution_and_mean_duration.png) |
| ![Attack success](figures/fig3_attack_success_before_after.png) | ![Technique comparison](figures/fig4_privacy_technique_comparison.png) |
| ![Privacy-utility analysis](figures/fig5_privacy_utility_analysis.png) | ![Accuracy and error](figures/fig6_accuracy_and_error_by_technique.png) |

## Repository contents

```
report/    Final report (PDF)
figures/   The six figures from the report, exported as PNG
source/    LaTeX source (earlier draft, see note below)
```

**Note on the LaTeX source:** `source/finalreport_earlier_draft.tex` is an earlier draft of the report. It does not include the figures or several sections of the final PDF (for example the exploratory data analysis and privacy attack evaluation sections), so it will not reproduce the final PDF. The PDF in `report/` is the authoritative version.

**Not included:** the modeling and attack-simulation code, and the CASAS data itself.

## Data

CASAS Smart Home Dataset, Washington State University Center for Advanced Studies in Adaptive Systems (Zenodo record 15708568). Not redistributed here; see the report's reference list.

## Team contributions

| Team member | Contribution |
|---|---|
| Ajibu Pascali | Revised the full final report for clarity, organization, and consistency; created and improved the final presentation slides |
| Krish Mehta | Trained the machine learning models, generated the graphs and visualizations, and provided most of the technical modeling and analysis content |
| Ayush Rathod | Helped with research and contributed to the background and supporting material |
| Abrha Kesetebrhan | Helped keep the team organized, coordinated meetings, and contributed to research and project planning |

## Rights

Copyright the authors. All rights reserved unless a license is added to this repository.
