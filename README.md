# wind-turbine-stability-analysis
# Machine Learning-Based Stability Analysis of Grid-Forming Wind Turbines

## Project Overview

This project investigates the application of machine learning techniques to the stability assessment of grid-forming wind turbines.

The main objective is to develop data-driven models capable of estimating stability scores and classifying turbine operating conditions based on electrical, mechanical, converter, and grid-related features.

The project includes data quality assessment, exploratory data analysis, preprocessing, neural network modeling, performance evaluation, and feature importance analysis.

## Research Objectives

- Analyze the characteristics and distribution of wind turbine stability data.
- Develop a neural network regression model to estimate the stability score.
- Develop a classification model to identify stability conditions.
- Evaluate model performance using appropriate statistical metrics.
- Investigate the contribution of input features using permutation importance.
- Examine potential dependencies between engineered stability indices and the target variable.

## Dataset

The dataset contains 100,000 samples and 49 columns, including numerical and categorical variables associated with wind turbine operation and grid stability.

The dataset includes features related to:

- Wind and mechanical operating conditions
- Electrical system parameters
- Grid and converter characteristics
- Fault-related indicators
- Stability indices and target labels

**Data availability and provenance:** The dataset is not included in this repository. Its original source and permission for redistribution have not yet been independently verified.

## Methodology

The analysis follows these main stages:

1. Data inspection and quality assessment
2. Exploratory data analysis
3. Feature and target selection
4. Numerical feature scaling
5. Categorical feature encoding
6. Neural network regression
7. Neural network classification
8. Model evaluation and interpretation

The reviewed Jupyter Notebook contains the main analysis workflow.

## Preliminary Model Results

An independent Scikit-learn MLP implementation was evaluated using a stratified development/test split.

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

The classification model achieved a recall of approximately 89.6% for the Stable class, with a precision of approximately 53.3%.

These results should be interpreted in the context of class imbalance and the limitations of the available dataset.

## Important Methodological Note

The reported benchmark metrics were obtained through an independent Scikit-learn MLP reimplementation. They should not be interpreted as direct execution results from the original TensorFlow/Keras notebook.

The strong dependence of the regression model on engineered stability indices also requires further investigation to determine whether these features introduce target-related information or proxy effects.

## Limitations

- The physical provenance of the dataset has not been independently verified.
- Timestamp and turbine-level identifiers are not available.
- Stability classes are associated with threshold-based stability scores.
- The relationship between engineered stability indices and the target score requires further validation.
- The models are research prototypes and are not intended for direct use in real-time turbine protection or control systems.

## Repository Structure

```text

## Repository Structure

wind-turbine-stability-analysis/
│
├── wind_turbine_stability_reviewed.ipynb
├── README.md
├── requirements.txt
└── .gitignore

```

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- TensorFlow / Keras
- Matplotlib
- Seaborn

## Research Scope

This repository is part of an ongoing research project on data-driven stability assessment of grid-forming wind turbines.

Further work will focus on model validation, feature dependency analysis, explainable AI (XAI), and the physical interpretation of stability-related variables.

## Disclaimer

This repository is intended for academic and research purposes. The reported performance metrics do not establish physical validity, generalization to unseen turbines, or suitability for safety-critical applications.

## License

No open-source license has been assigned yet. All rights and redistribution permissions remain subject to verification.

