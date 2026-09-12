# Machine Learning-Based Phishing URL Detection

## Project Overview

This project presents a machine learning-based system for detecting phishing URLs using URL and webpage-related features. The project focuses on building and evaluating multiple machine learning models and selecting the best-performing model based on standard evaluation metrics.

## Objective

The main objective of this project is to develop a reliable machine learning pipeline that can classify URLs as:

- Phishing
- Legitimate

The project also investigates whether the model performance remains strong when URLs from the same domain are prevented from appearing in both training and testing sets.

## Dataset

The dataset used in this project is the **PhiUSIIL Phishing URL (Website) Dataset** from the UCI Machine Learning Repository.

- Total instances: 235,795
- Original features: 54
- Legitimate URLs: 134,850
- Phishing URLs: 100,945
- Missing values: None
- Label 0: Phishing
- Label 1: Legitimate
- Dataset license: CC BY 4.0

Dataset source:

https://archive.ics.uci.edu/dataset/967/phiusil-phishing-url-dataset

## Methodology

The overall workflow of the project is:

1. Dataset loading
2. Data inspection and preprocessing
3. Feature selection
4. Feature analysis
5. Domain-aware train-test splitting
6. Model training
7. Model evaluation
8. Suspicious feature analysis
9. Feature ablation testing
10. Error analysis
11. Selection of the final model

## Machine Learning Models

Three machine learning algorithms were evaluated:

- Logistic Regression
- Decision Tree
- Random Forest

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix
- Classification Report

## Domain-Aware Evaluation

Instead of relying only on a random row-wise train-test split, a domain-aware split was used.

The domain was used as the grouping variable so that URLs from the same domain were kept within the same split.

This provides a more realistic evaluation of how the models perform on previously unseen domains.

## Model Performance

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 99.9893% | 99.9814% | 100.0000% | 99.9907% | 99.9997% |
| Decision Tree | 99.9957% | 99.9926% | 100.0000% | 99.9963% | 99.9949% |
| Random Forest | 99.9957% | 99.9926% | 100.0000% | 99.9963% | 100.0000% |

## Best Performing Model

Random Forest was selected as the current best-performing model because it achieved:

- Accuracy: 99.9957%
- Precision: 99.9926%
- F1-score: 99.9963%
- ROC-AUC: 100.0000%

The Random Forest model produced only 2 misclassified samples out of 46,721 domain-aware test samples.

## Confusion Matrix

For the Random Forest model:

| | Predicted Phishing | Predicted Legitimate |
|---|---:|---:|
| Actual Phishing | 19,796 | 2 |
| Actual Legitimate | 0 | 26,923 |

The two misclassified samples belonged to the same domain. Further domain-level analysis showed that all three samples associated with that domain were labelled as phishing, while two URL variants were predicted as legitimate.

## Feature Analysis

Feature-target relationships were investigated using correlation analysis and single-feature ROC-AUC analysis.

Some features showed very strong predictive behaviour, including:

- URLSimilarityIndex
- LineOfCode
- NoOfExternalRef
- NoOfImage
- NoOfSelfRef
- NoOfJS
- NoOfCSS

Strong predictive performance does not automatically prove data leakage. Therefore, suspicious feature behaviour was investigated further through feature removal and ablation experiments.

## Feature Ablation and Robustness Analysis

Several experiments were performed to understand whether the high model performance depended mainly on a small number of highly predictive features.

Experiments included:

- Removing URLSimilarityIndex
- Using only URL-based features
- Removing URLSimilarityIndex, URLCharProb and TLDLegitimateProb
- Removing six highly predictive webpage/content features

The results showed that model performance remained high even after removing several suspicious or highly predictive features.

## Main Contribution

The main contribution of this project is not only achieving high classification performance.

The project provides a systematic phishing URL detection pipeline with:

- Domain-aware evaluation
- Multiple machine learning model comparison
- Suspicious feature analysis
- Feature ablation testing
- Error analysis
- Reproducible experimental workflow

## Project Structure

```text
phishing-url-detection/
│
├── Untitled13.ipynb
└── README.md
