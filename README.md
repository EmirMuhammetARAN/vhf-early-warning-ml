# VHF Early Warning System 🦠

Machine learning triage tool that predicts Viral Hemorrhagic Fever risk 
from routine CBC + metabolic panel — no specialized assay required.

Motivated by the May 2026 MV Hondius Andes hantavirus outbreak, where 
PCR confirmation took 2–3 days. This model bridges that window.

## Results
| Model | CV AUC | Test AUC |
|---|---|---|
| LightGBM | 0.929 ± 0.011 | 0.914 |
| XGBoost  | 0.929 ± 0.009 | 0.912 |
| Random Forest | 0.927 ± 0.017 | 0.904 |

## Key Features (SHAP)
Platelet count · Neutrophil-Lymphocyte Ratio · PLT/WBC ratio · AST/ALT

## Stack
Python · scikit-learn · XGBoost · LightGBM · SHAP

⚠️ Synthetic dataset based on published clinical reference ranges.
Not validated for clinical use.