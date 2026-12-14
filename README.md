# Context-Aware Hematological Intelligence III: Biological Signal and Dataset Integrity Bound the Discrimination of Thalassaemia from Routine Blood Counts

Analysis code for Paper III of the *Context-Aware Hematological Intelligence* (CAHI) series.

**Notebook:** `thalanalysisfinal.ipynb`

## Overview
This notebook compares conventional red-cell discriminant indices with machine-learning models for detecting thalassaemia from complete blood count (CBC) parameters. It uses five independently curated public datasets and audits how dataset integrity limits the performance that can be achieved.

## Datasets
Download each dataset from its source and place the CSV files in the working directory (`/content/` by default).

| File | Dataset | n | Source |
|---|---|---|---|
| `alphanorm.csv` | α-thalassaemia carriers vs non-carriers, Colombo, Sri Lanka | 203 | [Kaggle](https://www.kaggle.com/datasets/letslive/alpha-thalassemia-dataset) (CC BY-NC 4.0) |
| `twoalphas.csv` | Silent carriers vs α-thalassaemia trait, Colombo, Sri Lanka | 147 | Same Kaggle record |
| `westbengal.csv` | HPLC-based population haemoglobinopathy screening, West Bengal, India | 13,031 | [Kaggle](https://www.kaggle.com/datasets/abhraghoshcmc/hplc-based-thalassemia-screening-data) (CC BY-SA 4.0) |
| `Thalassemia_Bangladesh_dataset.csv` | Thalassaemia severity (minor / intermedia / major), Bangladesh | 617 | [Mendeley Data](https://data.mendeley.com/datasets/5hjc4vsbmj/1), doi:10.17632/5hjc4vsbmj.1 (CC BY 4.0) |
| `IDA_BTT.csv` | Iron deficiency anaemia vs β-thalassaemia trait | 250 | [GitHub](https://github.com/mahnoor-dotcom/analyzing-thalassemia-with-ML/blob/main/IDA_BTT.csv) (original source and licence not stated) |

The datasets are not redistributed here. Please follow each source's licence.

## Workflow
1. **Loading and harmonisation:** load all five datasets, standardise column names and class labels, convert ages to years and split participants into paediatric and adult groups.
2. **Descriptive statistics:** compute means with 95% CIs and compare groups (by sex and phenotype) with Welch's t-tests and Benjamini–Hochberg correction.
3. **Correlation structure:** compute Pearson correlations of CBC and electrophoresis parameters within each phenotype.
4. **Classical discriminant indices:** evaluate nine indices (e.g., Mentzer, England & Fraser, Shine & Lal, Srivastava, Green & King, RDWI) at published cut-offs, reporting AUC, sensitivity, specificity and macro-F1.
5. **Machine learning:** train logistic regression, random forest and XGBoost with repeated stratified five-fold CV, reporting AUC, macro- and weighted F1, and balanced accuracy against a majority-class baseline. A SMOTE sensitivity analysis is included for the West Bengal data.
6. **Explainability:** run SHAP analysis on the random forest models.
7. **Integrity audit:** run checks on the Bangladesh dataset (non-biological feature distributions, implausible variance) with PCA and SHAP diagnostics.
8. **Figures:** assemble the composite figures used in the manuscript.

## Requirements
Python ≥ 3.9 with:
- `pandas`, `numpy`, `scipy`, `scikit-learn`, `xgboost`, `imbalanced-learn`, `shap`, `matplotlib`, `seaborn`, `openpyxl`

## Usage
1. The notebook was developed in Google Colab.
2. Place the five CSV files in `/content/`, or edit the paths in the first cell.
3. Run all cells in order.

## Citation
If you use this code, please cite:
Adhya A, Banerjee N, Chatterjee P. Context-Aware Hematological Intelligence: III. Biological Signal and Dataset Integrity Bound the Discrimination of Thalassaemia from Routine Blood Counts. *ACS Digital Medical Engineering* (submitted).

Please also cite the original datasets listed above.

## Contact
Prathit Chatterjee (corresponding author): prathit.chatterjee@ihub-data.iiit.ac.in
