[README.md](https://github.com/user-attachments/files/36595340/README.md)
# FR/NFR Classification Reproducibility Package

**Study:** *Evaluating Duplicate-Aware Data Splitting in Binary Software Requirements Classification: TF-IDF versus Pretrained Sentence Embeddings*

This package contains the experiment notebook, saved results, figures, dataset and environment documentation, and the final researcher-reviewed error-analysis files.

## Study design

The experiment compares ordinary stratified five-fold cross-validation with duplicate-group-aware stratified five-fold cross-validation for binary software requirements classification (Functional Requirements versus Non-Functional Requirements).

Four approaches are evaluated:

1. Majority-class baseline.
2. Five numerical text features with Logistic Regression.
3. TF-IDF unigram-and-bigram features with Logistic Regression.
4. Frozen `all-MiniLM-L6-v2` sentence embeddings with Logistic Regression.

The experiment uses 12 fixed random seeds and five folds per split strategy. This produces 120 train/test folds and 480 model-fold evaluations.

## Main results

Mean ± standard deviation of Macro-F1 across 60 fold-level scores per split strategy:

| Model | Ordinary | Duplicate-aware |
|---|---:|---:|
| Majority baseline | 0.394887 ± 0.000128 | 0.394880 ± 0.002437 |
| Simple features + Logistic Regression | 0.567652 ± 0.012230 | 0.567456 ± 0.015814 |
| TF-IDF + Logistic Regression | 0.852105 ± 0.012174 | 0.852576 ± 0.009330 |
| MiniLM + Logistic Regression | 0.835761 ± 0.011380 | 0.837012 ± 0.009690 |

These results are specific to the dataset, preprocessing, model configuration, seeds, and evaluation design. The paired seed-level tests are exploratory; non-significance should not be interpreted as evidence of equivalence.

## Package structure

- `Notebook/` — primary experiment notebook.
- `Outputs/` — model results, predictions, fold assignments, statistical comparisons, and diagnostics.
- `Figures/` — study workflow and results figures.
- `Documentation/` — README, data card, environment record, experiment log, dependencies, and SHA-256 manifest.
- `Error_Analysis/` — final researcher-reviewed 80-record analysis and category summary.

## Reproduction

1. Download the original `FR_NFR_Dataset.xlsx` workbook from [Mendeley Data](https://doi.org/10.17632/4ysx9fyzv4.1). The source workbook is not redistributed in this package.
2. Open `Notebook/FR_NFR_Classification_Experiments.ipynb` in Google Colab.
3. Run the notebook from the first cell, in order.
4. When prompted, upload the downloaded `.xlsx` workbook.
5. Allow package installation and retrieval of the pinned MiniLM model revision. Internet access is required.
6. Inspect the final validation output and generated files.

The supplied notebook execution records **26 validation checks passed and 0 failed**. This records the saved execution; an independent clean-runtime rerun is not claimed.

## Dataset and preprocessing

The source is *FR_NFR_dataset*, Version 1, by Sonali and S. Thamada (2024), available from [Mendeley Data](https://doi.org/10.17632/4ysx9fyzv4.1), identified by the repository as CC BY 4.0.

The inspected workbook contained 6,117 rows. After excluding records with missing labels and all records belonging to conflicting normalized-text groups, the cleaned dataset contained 6,036 records (3,939 FR and 2,097 NFR) and 5,936 unique normalized texts.

Duplicate groups are based on exact equality after Unicode NFKC normalization, case-folding, whitespace collapsing, and trimming. Paraphrases and semantic near-duplicates are not detected.

## Limitations

The experiment uses one dataset and does not evaluate project-level generalization because the supplied workbook does not provide reliable project identifiers. The 80 reviewed error records are a sample, not an exhaustive error taxonomy. Results may vary slightly across software and hardware environments.

## Citation and attribution

Please cite the study manuscript when available. Attribute the source dataset to:

Sonali and S. Thamada (2024). *FR_NFR_dataset* (Version 1). Mendeley Data. https://doi.org/10.17632/4ysx9fyzv4.1

See `Documentation/DATA_CARD.docx` and `Documentation/ENVIRONMENT.docx` for additional dataset and execution details.
