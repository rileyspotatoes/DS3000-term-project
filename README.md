# DS3000-term-project

## Overview

This project investigates the application of supervised multiclass machine learning models to predict the classification of injury severity based on individual- and crash-level information.

The primary objectives are to compare different model architectures and algorithms under consistent evaluation procedures, while addressing class imbalances and potential leakage. 

## Dataset

- Source: Fatality Analysis Reporting System (FARS), accessed through OpenML
- OpenML Dataset ID: 45066
- Dataset: https://www.openml.org/d/45066
- Original observations: 100,959
- Observations after duplicate removal: 92,995
- Target: Seven injury severity categories
- Encoded input features: 362

Dataset download and placement instructions are provided in `/README.md`.

## Methodology

### Stage 1 - Preparing Data & Preprocessing

- Exploratory data analysis 
- Remove duplicates
- Identify possible leaks
- Handle missing values and sentinel code conventions
- Preprocess both numerically and categorically
- Frozen & stratified train/validation/test split
- Models include: Dummy Classifier, Logistic Regression, and KNN

### Stage 2 - Higher Level Models

- Decision Tree
- Random Forest
- Random Forest HPO
- XGBoost
- MLP
- Validation-based model comparison & finalist selection

### Stage 3 - Final Evaluation & Additional Analysis

- Principal Component Analysis (PCA)
- K-means clustering
- XGBoost HPO and class-weight sensitivity analysis
- Grouped & conservative feature ablation
- MLP early stopping optimization
- MLP feature reduction & class-weight sensitivity
- Final test comparison
- Robustness & failure analysis

## Evaluation Methodology

All principal models use the same frozen and stratified dataset split w/ random seed 42. 

| Dataset | Observations | Proportion |
|---|---:|---:|
| Training | 55,797 | 60% |
| Validation | 18,599 | 20% |
| Testing | 18,599 | 20% |

Macro-F1 is the primary evaluation metric used due to significant class imbalances, additional metrics include accuracy, weighted F1, macro-recall, and one-vs-rest ROC-AUC

Stage 3 sensitivity experiments use training and validation data. Original Stage 2 finalist (XGBoost) remains locked for final test evaluations. 

## Key Results

| Model | Validation Macro-F1 | Test Macro-F1 |
|---|---:|---:|
| XGBoost (locked finalist) | 0.3886 | 0.4061 |
| PyTorch MLP | 0.3720 | 0.3736 |
| Tuned Random Forest | 0.3577 | 0.3719 |

Additional validation experiments achieved a Macro-F1 of 0.3941 using Macro-F1-based MLP checkpoint selection and demonstrated a 16.8% reduction in MLP parameter count through drug-feature ablation. An approximate measured runtime of 8 min, 30 seconds was observed; results may very based on connection speed and available hardware specifications. 

These experimental configurations were not included in the final test comparison.

## Environment & Setup

The project was developed with Python in Google Colab, with CPU-based model training. Required Python packages and the observed versions are documented in 'requirements.txt'

To reproduce the project:

1. Open the project notebook in Google Colab
2. Import requirements via <br>
  pip install -r requirements.txt
3. Mount the Google Drive using initial notebook code cell
4. Download and place the dataset as described in '/README.md'
5. Ensure the original frozen split and saved model artifacts are available
6. Configure the dataset path and BASE directory to match local project location
7. Verify that the runtime package versions match those described in requirements.txt
8. Execute the notebook in order

## Required Artifacts

The following artifacts must be preserved for reproducibility:

- split_idx_locked.npz
- stage2_finalist_locked.joblib
- Lab11_Stage3/final_test_cache.joblib

The saved finalist checkpoint contains the fitted XGBoost model, preprocessing pipeline, label encoder and configuration.

Large datasets and generated model artifacts may be stored separately from the GitHub repository. Contact the group for access to the original evaluation artifacts if required.


## Notebook Execution Order

1. Stage 1: Dataset loading, cleaning, preprocessing and baselines
2. Stage 2: Model training, hyperparameter optimization and checkpointing
3. Stage 3.1: PCA and clustering
4. Stage 3.2: Validation sensitivity and feature ablation experiments
5. Stage 3.3: Locked finalist restoration and cached final test comparison
6. Stage 3.4: Robustness, failure analysis and smoke testing

After the original final test evaluation, FINAL_TEST_MODE must remain set to 'review'. The original cached results must be preserved.

The full notebook runtime depends on the available computational resources. Full training is not required for the lightweight smoke test.

## Limitations and Future Improvements

- Severe class imbalance and limited minority-class observations
- Potential outcome-dependent recording practices causing data leakage
- Limited availability of various predictors at time of prediction
- Limited generalizability beyond individuals involved in fatal crashes
- Target-informed feature screening was performed pre-split
- Preprocessing could be directly incorporated into cross-validation folds
- Future improvements include repeating validation experiments, further feature reduction, improved minority-class representation and independent evaluation of potential alternatives

## Contributions

Individual contributions are documented in the notebook and GitHub commit history

## References 

- OpenML: https://www.openml.org/d/45066
- Scikit-learn: https://scikit-learn.org/
- PyTorch: https://pytorch.org/
- XGBoost: https://xgboost.readthedocs.io/
