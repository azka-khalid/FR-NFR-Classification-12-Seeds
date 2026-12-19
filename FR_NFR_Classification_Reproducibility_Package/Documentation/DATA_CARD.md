# Data card

## Source and licence
FR_NFR_dataset, Version 1, by Sonali and Thamada (2024), Mendeley Data: https://doi.org/10.17632/4ysx9fyzv4.1. The repository identifies the dataset under CC BY 4.0. Download the original workbook from the repository; it is not included in this package.

## Inspected workbook and audit
The inspected workbook contains 6,117 rows. Thirty-one records with missing labels were excluded. After text normalization, 115 repeated-text groups covering 240 records were identified. Twenty-five groups (50 records) had conflicting labels and were excluded. Ninety consistent repeated groups (190 records) were retained. The final analysis set contains 6,036 records: 3,939 FR and 2,097 NFR, with 5,936 unique normalized texts.

## Normalization and grouping
Requirement text is normalized using Unicode NFKC, case-folding, whitespace collapse, and trimming. Punctuation and wording are preserved. Records with missing labels and all records in conflicting normalized-text groups are excluded. Remaining identical normalized texts share a group identifier. Semantic duplicates and paraphrases are not detected.

## Intended use and limitations
The dataset supports binary functional-requirement (FR) and non-functional-requirement (NFR) text-classification experiments. It is a single compiled workbook with no reliable project identifier. Results do not establish project-wise generalization or effects of semantic-duplicate leakage.
