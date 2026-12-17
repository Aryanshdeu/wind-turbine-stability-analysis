# Wind Turbine Stability Analysis Using Machine Learning

A machine learning-based study of wind turbine stability assessment, prediction, and classification.

## Project Overview

Wind turbine stability is an important aspect of reliable wind energy system operation. Understanding the relationship between operating conditions and stability indicators can support data-driven assessment and provide insights into turbine behavior.

This project investigates the application of machine learning techniques to wind turbine stability analysis. It includes exploratory data analysis, data preprocessing, regression, classification, and model evaluation.

The main objective is to examine how machine learning models can learn patterns in stability-related variables and assess their ability to predict stability scores and classify operating conditions.

**Important:** This is a preliminary data-driven research project. The models have not been validated for real-time turbine control, protection, or safety-critical applications.

## Dataset Description

The dataset used in this project is named:

`grid_forming_wind_turbine_stability_dataset.csv`

The original dataset contains approximately 100,000 observations and 49 features.

The dataset includes variables related to wind turbine operating conditions and stability assessment.

### Dataset Download

A reduced-size version of the dataset is provided in this repository as a compressed RAR archive.

**[Download the Wind Turbine Stability Dataset (RAR)](grid_forming_wind_turbine_stability_dataset.rar)**

To use the dataset:

1. Download the RAR archive.
2. Extract the CSV file.
3. Place the extracted CSV file in the appropriate project directory.
4. Update the dataset path in the notebook if necessary.

**Dataset transparency note:** The original dataset source and redistribution permissions have not yet been independently verified. The uploaded archive is a reduced-size version and should not be assumed to be the complete original dataset.

## Research Objectives

The project focuses on the following objectives:

- Investigating the statistical characteristics of wind turbine stability-related variables.
- Exploring relationships between input features and stability indicators.
- Developing machine learning models for stability score prediction.
- Classifying turbine operating conditions into stability categories.
- Evaluating model performance using appropriate regression and classification metrics.
- Examining the impact of class imbalance on classification performance.
- Identifying potential methodological issues, including target-related feature dependencies.

## Methodology

The current workflow consists of the following stages.

### 1. Data Inspection and Preprocessing

- Dataset structure and dimensionality inspection.
- Missing-value and duplicate-record analysis.
- Feature examination and selection.
- Identification of redundant or target-related variables.
- Preparation of data for machine learning.

### 2. Exploratory Data Analysis

Exploratory analysis is used to investigate:

- Feature distributions.
- Stability class distribution.
- Relationships between input variables and stability indicators.
- Potential correlations and dependencies.
- Class imbalance.

### 3. Regression Modeling

Regression modeling is used to estimate the continuous stability score.

The evaluated performance metrics include:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Coefficient of Determination (R²)

### 4. Classification Modeling

Classification is used to predict the stability category.

The target classes are:

- Stable
- Marginally Stable
- Unstable

The classification evaluation includes:

- Accuracy
- Precision
- Recall
- F1-score
- F2-score
- Confusion matrix

Class weighting is considered to address the imbalance between stability categories.

### 5. Model Development

The project notebook includes a neural network-based modeling workflow using TensorFlow/Keras.

An independent Scikit-learn MLP implementation was also used for preliminary performance evaluation. Its reported metrics must be distinguished from results directly obtained by executing the original TensorFlow/Keras notebook.

## Preliminary Results

The following results were obtained from an independent Scikit-learn MLP implementation and should be considered preliminary.

### Regression Performance

| Metric | Result |
|---|---:|
| MAE | 4.061 |
| RMSE | 5.104 |
| R² | 0.881 |

### Classification Performance

| Metric | Result |
|---|---:|
| Accuracy | 82.11% |
| Macro F1-score | 0.784 |
| Macro F2-score | 0.816 |

### Stable Class Performance

| Metric | Result |
|---|---:|
| Precision | 0.533 |
| Recall | 0.896 |

The relatively high recall for the Stable class indicates that the model identifies a large proportion of observations belonging to this class. However, the lower precision indicates that some observations predicted as Stable belong to other classes.

These results demonstrate a precision-recall trade-off that requires further investigation.

**Reproducibility qualification:** The reported metrics are not verified outputs of the original TensorFlow/Keras notebook. They belong to a separate Scikit-learn implementation and should not be interpreted as a direct reproduction of the notebook's results.

## Visual Results

### Stability Class Distribution

![Stability Class Distribution](figures/stability_class_distribution.png)

### Stable Class: Precision and Recall

![Stable Class Precision and Recall](figures/stable_class_precision_recall.png)

## Important Methodological Considerations

Several issues require attention before the results can be interpreted as evidence of generalizable turbine stability prediction.

### 1. Target-Related Feature Dependency

The target variable `Stability_Class` is derived from `Stability_Score` using threshold-based categorization.

Therefore, the classification task is not independent of the continuous stability score.

The variable `Risk_Level` was excluded because it was found to be perfectly redundant with `Stability_Class`.

### 2. Potential Feature Leakage

An additional feature-dependency investigation showed that removing three engineered stability indices substantially reduced regression performance, with the reported R² decreasing to approximately 0.072.

This observation raises concerns about possible target-related information in the engineered features.

However, this result alone does not establish confirmed data leakage. The mathematical definitions and derivation of the stability score and engineered indices must be examined to determine whether information from the target is embedded in the input features.

### 3. Class Imbalance

The observed class distribution is:

| Stability Class | Percentage |
|---|---:|
| Marginally Stable | 52.231% |
| Unstable | 39.714% |
| Stable | 8.055% |

The relatively small proportion of Stable observations can influence classification performance. Accuracy alone is therefore insufficient for evaluating the model.

### 4. Dataset Provenance

The dataset's original source, collection procedure, and redistribution license have not been independently verified.

Consequently, the dataset should not be treated as verified SCADA data or as a documented record of a specific operational wind turbine.

### 5. Operational Limitations

The current analysis does not establish causal relationships between turbine operating conditions and stability.

The models have not been validated under real-world operating conditions and are not intended for direct deployment in turbine protection or control systems.

## Repository Structure

```text
wind-turbine-stability-analysis/
│
├── wind_turbine_stability_reviewed.ipynb
├── grid_forming_wind_turbine_stability_dataset.rar
├── README.md
├── requirements.txt
├── .gitignore
│
└── figures/
    ├── stability_class_distribution.png
    └── stable_class_precision_recall.png
```

## Technologies

The project uses the following Python-based tools and libraries:

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- TensorFlow / Keras
- Jupyter Notebook

## Reproducibility

To reproduce the analysis:

1. Clone or download this repository.
2. Download and extract the dataset archive.
3. Install the required Python dependencies.
4. Open the Jupyter Notebook.
5. Update the dataset path if necessary.
6. Execute the notebook cells in the appropriate order.

Install the dependencies using:

```bash
pip install -r requirements.txt
```

**Note:** Exact package versions and the original execution environment have not yet been fully documented. Reproducing the preliminary Scikit-learn results also requires the corresponding independent implementation and experimental configuration.

## Limitations and Future Work

The current study is preliminary. Further research is required in the following areas:

- Verification of dataset provenance and licensing.
- Investigation of the mathematical definitions of stability-related variables.
- Evaluation of potential target leakage.
- More rigorous feature selection and engineering.
- Validation using independent datasets.
- Investigation of temporal and operating-condition dependencies.
- Evaluation of additional machine learning and deep learning architectures.
- Assessment of model generalization under different turbine operating conditions.
- Improved interpretability and explainability of model predictions.

## Disclaimer

This repository is intended for academic and research purposes.

The presented models and results are preliminary and should not be used as the basis for safety-critical decisions, real-time turbine protection, or operational control without further engineering validation.

## License

No open-source license has currently been assigned to this repository.

The dataset's redistribution permissions and the licensing status of the project materials require further verification. No permission to redistribute third-party materials should be inferred from their presence in this repository.
