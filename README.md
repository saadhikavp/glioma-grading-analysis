# Glioma Grade Classification (LGG vs GBM)
 
Predicting glioma grade — lower-grade glioma (LGG) vs glioblastoma multiforme (GBM) — from clinical and mutation features, with SHAP used to explain the final model.
 
**Dataset:** [Glioma Grading Clinical and Mutation Features](https://archive.ics.uci.edu/dataset/759/glioma+grading+clinical+and+mutation+features+dataset) (UCI Machine Learning Repository). 839 patients; features are age at diagnosis, gender, race and binary mutation status for 20 frequently mutated genes. Please cite the dataset as instructed on its UCI page.
 
## Notebook
 
[`glioma_grading_analysis.ipynb`](notebooks/glioma_grading_analysis.ipynb) contains the full workflow:
 
1. Data loading and exploration (class balance, age, demographics, mutation frequencies)
2. Preprocessing (standardise age, one-hot encode race, pass binary features through)
3. Model comparison with 10-fold stratified cross-validation (F1): Logistic Regression, linear SVC, RBF SVC, Random Forest, HistGradientBoosting
4. Hyperparameter tuning with grid search for the top three models
5. Test-set evaluation (classification report, confusion matrix, ROC-AUC)
6. Model explanation with Kernel SHAP
 
## Key results
 
Evaluated on a 20% stratified hold-out set (168 patients).
 
| Model (after tuning) | CV F1 (mean ± SD) |
|---|---|
| SVC (RBF), C=100, gamma=0.01 | 0.859 ± 0.056 |
| SVC (linear), C=1 | 0.858 ± 0.056 |
| Logistic Regression, L1, C=1 | 0.854 ± 0.048 |
 
The final model (RBF SVC) reached a test macro F1 of 0.87 and ROC-AUC of 0.93, with GBM recall of 0.93 and LGG precision of 0.94. The three tuned models perform very similarly given the fold-to-fold variability, so the choice of RBF SVC is nominal.
 
SHAP analysis showed IDH1 mutation status as the strongest driver of predictions (IDH1 mutated pushes towards LGG), followed by IDH2, race indicators and age at diagnosis (older age pushes towards GBM).
 
## Limitations
 
- Small test set (168 samples) and no external validation cohort.
- The cohort is heavily skewed towards patients recorded as White, so conclusions may not generalise to other groups. Race indicators in the SHAP results reflect patterns learned from an unevenly represented sample, not causal effects.
- Kernel SHAP gives approximate explanations for the SVC.
- Educational project, not a clinical tool.
 
## Running it
 
The notebook was written in Google Colab. To run it yourself, open it in Colab (or Jupyter) and run all cells. The first cell installs the dependencies and the data is downloaded automatically from UCI.
 
Main libraries: `scikit-learn`, `pandas`, `matplotlib`, `seaborn`, `shap`, `ucimlrepo`.
 
