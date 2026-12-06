# Biomedical Classification Using KNIME

An independent machine learning project comparing Decision Tree and Random Forest classifiers on the Wisconsin Diagnostic Breast Cancer (WDBC) dataset. The goal is to evaluate predictive performance, understand classification errors, and explore the features used by the Random Forest model.

**Author:** Carl Chu | Electrical Engineering, UC San Diego | December 2026

[Read the research report](Research_Report.pdf) · [Dataset source](https://doi.org/10.24432/C5DW2B)

## Results

| Metric | Decision Tree | Random Forest |
|---|---:|---:|
| Held-out test accuracy | 96.49% | 98.25% |
| Test ROC-AUC | 0.977 | 0.980 |
| Test malignant recall | 95.24% | 97.62% |
| Five-fold CV accuracy | 91.65% | 96.26% |
| CV sample SD (percentage points) | 1.47 | 1.84 |
| CV malignant precision | 88.82% | 96.93% |
| CV malignant recall | 88.82% | 92.94% |
| CV malignant F1 | 88.82% | 94.89% |
| CV false negatives | 19 | 12 |
| CV total errors | 38 | 17 |

Random Forest reduced cross-validation errors by 55.26% relative to Decision Tree. It performed better in all five reported folds, but its fold accuracy varied slightly more. The results do not establish statistical significance or clinical diagnostic performance.

## Dataset and methodology

The WDBC dataset contains 569 samples (357 benign, 212 malignant) and 30 numerical features derived from digitized images of cell nuclei. The original sample ID is excluded and `Diagnosis` is the target (`M` = malignant, `B` = benign).

- Import the headerless CSV and rename the columns to their measurement names.
- Retain the 30 measurements and diagnosis label; remove the ID from model inputs.
- Use a stratified 80/20 train/test split with seed 42 (455 training, 114 test).
- Train Decision Tree and Random Forest on the training subset. Random Forest uses 100 trees, information gain ratio, seed 42 and hard voting. The Decision Tree settings are stored in the workflow.
- Evaluate held-out test predictions with confusion matrices and ROC curves, with M as the positive class.
- Run separate stratified five-fold cross-validation branches on the 455 training samples only, using seed 42. Each fold contains 364 training and 91 validation samples.
- Extract Random Forest attribute statistics and sum split counts across tree levels 0–2 to rank the features.

## Workflow

![KNIME workflow](figures/01_KNIME_Workflow.png)

## Feature split frequency

![Random Forest feature split frequency](figures/08_RF_Feature_Split_Frequency.png)

The most frequently selected features across the first three tree levels were `worst_perimeter` (54), `worst_concave_points` (50), `worst_area` (39), `worst_radius` (38), and `worst_texture` (29). Split frequency describes model behavior, not causal effects or formal permutation importance. The `worst_` variables summarize the largest measurements, rather than clinical disease severity.

## Repository structure

```text
biomedical-classification-knime/
├── data/
│   └── breast_cancer.csv
├── workflow/
│   └── Biomedical_Classification_KNIME.knwf
├── figures/
│   ├── KNIME_Workflow.png
│   ├── DT_Confusion_Matrix.png
│   ├── RF_Confusion_Matrix.png
│   ├── DT_ROC_Curve.png
│   ├── RF_ROC_Curve.png
│   ├── DT_Cross_Validation.png
│   ├── RF_Cross_Validation.png
│   └── RF_Feature_Split_Frequency.png
├── results/
│   ├── DT_Fold_Results.csv
│   ├── RF_Fold_Results.csv
│   └── RF_Feature_Statistics.csv
├── Research_Report.pdf
└── README.md
```

## Reproduce the experiment

1. Install [KNIME Analytics Platform](https://www.knime.com/downloads). Install any missing node extensions if KNIME prompts you.
2. Download or clone this repository, then import `workflow/Biomedical_Classification_KNIME.knwf` into your local KNIME space (drag the archive into KNIME or use its import option).
3. Open the CSV Reader, select File mode, and point it to `data/breast_cancer.csv` on your computer. Use comma delimiters and do not treat the first row as headers. Verify 569 rows and 32 columns before preprocessing.
4. Check that Column Filter produces 31 columns (30 numerical features plus Diagnosis), with the ID removed. Verify the 80/20 partition, seeds, learner settings and five-fold CV settings against the methodology above.
5. If CSV Writer nodes are present, change their destinations to your own `results/` folder before executing them. Alternatively, execute only the analysis nodes and leave the writers unexecuted.
6. Execute the Scorer, ROC Curve, X-Aggregator and Bar Chart branches. Inspect the resulting confusion matrices, ROC-AUC values, fold error tables and feature split chart.
7. Compare your output with the recorded results above. KNIME versions, node settings and data ordering can affect exact reproduction. The exported archive should be tested after import; portability and row-level fold matching have not yet been independently confirmed.

## Limitations

This is an educational benchmark study, not a clinical diagnostic tool. It uses one historical dataset and one held-out split that was inspected during comparison. No external validation, probability calibration or formal significance testing was performed. Feature correlations can affect split rankings. Future work could evaluate independent datasets and training-only threshold selection with particular attention to malignant recall.

## References and data attribution

- Wolberg, W., Mangasarian, O., Street, N., & Street, W. (1993). *Breast Cancer Wisconsin (Diagnostic)* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5DW2B. The dataset is distributed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The local CSV is a representation of the UCI dataset; the workflow renames columns and removes the ID for training.
- Breiman, L. (2001). Random forests. *Machine Learning, 45*, 5–32. https://doi.org/10.1023/A:1010933404324.
- KNIME. [Analytics Platform User Guide](https://docs.knime.com/ap/latest/analytics_platform_user_guide/).
