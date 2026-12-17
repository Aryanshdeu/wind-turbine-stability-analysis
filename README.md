# Wind Turbine Stability Analysis Using Machine Learning

## Project Overview

This project investigates the application of machine learning techniques to wind turbine stability assessment using a structured dataset containing operational and stability-related variables.

The main objective is to explore relationships between input variables and stability indicators, develop predictive models, and evaluate their performance using appropriate regression and classification metrics.

The project also examines methodological challenges such as class imbalance, target construction, feature dependency, and potential information leakage.

## Dataset Description

The dataset used in this study contains:

- 100,000 observations
- 49 columns
- No missing values reported in the initial dataset inspection
- No duplicate records reported in the initial dataset inspection

The dataset's original source and acquisition provenance have not yet been independently verified. Therefore, its classification as measured SCADA data should not be assumed.

### Dataset Download

The processed dataset used in this project is available here:

[Download the Wind Turbine Stability Dataset](grid_forming_wind_turbine_stability_dataset.csv)

**Note:** This is a reduced-size version of the original dataset prepared for repository accessibility.

## Research Objectives

1. Investigate the statistical characteristics of the available variables.
2. Examine relationships between input features and stability indicators.
3. Develop machine learning models for stability-score prediction.
4. Evaluate stability-class prediction performance.
5. Investigate the influence of feature selection and engineered variables on predictive performance.
6. Identify methodological limitations and potential sources of bias.

## Methodology

The analytical workflow includes:

- Data inspection and preprocessing
- Exploratory Data Analysis (EDA)
- Feature analysis and selection
- Regression modeling
- Classification modeling
- Model evaluation
- Feature-dependency investigation

A TensorFlow/Keras-based Multilayer Perceptron (MLP) is included in the original Jupyter Notebook.

## Preliminary Results

The following results were obtained from an independent scikit-learn MLP reimplementation and should not be interpreted as verified execution outputs of the uploaded TensorFlow/Keras Notebook.

### Regression

| Metric | Result |
|---|---:|
| MAE | 4.061 |
| RMSE | 5.104 |
| R² | 0.881 |

### Classification

| Metric | Result |
|---|---:|
| Accuracy | 82.11% |
| Macro-F1 | 0.784 |
| Macro-F2 | 0.816 |

The Stable class achieved a precision of 0.533 and recall of 0.896 in the reported evaluation.

These results are preliminary and require further validation.

## Visual Results

### Stability Class Distribution

![Stability Class Distribution](figures/stability_class_distribution.png)

### Stable Class: Precision vs Recall

![Stable Class Precision and Recall](figures/stable_class_precision_recall.png)


## Important Methodological Considerations

### Target Construction

The stability classes are derived from threshold-based categorization of the Stability_Score variable.

The observed class distribution is:

- Marginally Stable: 52.231%
- Unstable: 39.714%
- Stable: 8.055%

Consequently, classification performance must be interpreted in the context of class imbalance and target construction.

### Potential Feature Dependency

An additional investigation found that removing three engineered stability indices substantially reduced regression performance, with R² decreasing to 0.072.

This indicates a strong dependency between those features and the prediction target. Further investigation of their mathematical definitions is necessary before drawing conclusions about information leakage.

### Redundant Variables

Risk_Level was identified as perfectly redundant with Stability_Class and was excluded from the modeling process.

## Repository Structure

```text
wind-turbine-stability-analysis/
│
├── wind_turbine_stability_reviewed.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow / Keras
- Jupyter Notebook

## Limitations

- Dataset provenance and acquisition details have not been independently verified.
- The dataset does not currently provide sufficient metadata to establish turbine identity, sampling intervals, or measurement origin.
- The original TensorFlow/Keras Notebook has not yet been independently validated through a complete execution.
- Reported model metrics originate from an independent scikit-learn implementation.
- Further investigation is required to rule out target-related feature dependency.
- The models are research prototypes and are not validated for real-time turbine protection, control, or safety-critical decisions.

## Reproducibility

The Jupyter Notebook and dependency list are provided in this repository.

The raw dataset is not distributed with the project. Reproduction therefore requires authorized access to the original dataset and appropriate configuration of the data-loading paths.

## Disclaimer

This project is intended for academic and research purposes. Its results should not be interpreted as evidence of causal relationships or as a validated industrial wind turbine monitoring or protection system.

## License

No license has been assigned to this repository at this stage.
