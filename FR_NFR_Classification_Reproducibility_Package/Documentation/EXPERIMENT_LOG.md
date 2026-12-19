# Experiment log

## Design
- Seeds: 42, 123, 2026, 7, 21, 77, 100, 2024, 314, 999, 555, 888.
- Splitters: StratifiedKFold and StratifiedGroupKFold.
- Folds: five per seed and strategy; 120 split folds total (60 per strategy).
- Models: Majority baseline; Simple Features + Logistic Regression; TF-IDF + Logistic Regression; MiniLM + Logistic Regression.
- Model-fold evaluations: 480.
- Row-level fold assignments: 144,864.
- Prediction records in the export: 289,728 (TF-IDF and MiniLM).
- Duplicate-aware group overlap: zero across all 60 grouped folds.
- Validation: 26 checks passed, 0 failed, as recorded in the executed notebook.

## Main Macro-F1 results
Mean ± standard deviation across 60 fold-level scores per split strategy (12 seeds × five folds).

| Model | Duplicate-aware | Ordinary |
|---|---:|---:|
| Majority baseline | 0.394880 ± 0.002437 | 0.394887 ± 0.000128 |
| Simple Features + LR | 0.567456 ± 0.015814 | 0.567652 ± 0.012230 |
| TF-IDF + LR | 0.852576 ± 0.009330 | 0.852105 ± 0.012174 |
| MiniLM + LR | 0.837012 ± 0.009690 | 0.835761 ± 0.011380 |

## Interpretation
The results are specific to this dataset, preprocessing, model configuration, and evaluation design. Paired seed-level tests are exploratory because the runs reuse the same dataset and cross-validation training sets overlap. Statistical significance is not interpreted as practical importance, and non-significance is not evidence of equivalence.

## Qualitative error review
The final researcher-reviewed files contain 80 sampled prediction records. The final categories are: functional capability/system behaviour (29); security/privacy/access control (16); interface/usability/information presentation (16); mixed functional and quality/constraint (7); ambiguous/domain/platform/process-related (7); and quality attribute/availability/maintainability (5). These are descriptive categories for the reviewed sample, not an exhaustive taxonomy of all classification errors.
