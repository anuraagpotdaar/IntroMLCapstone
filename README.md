# IntroMLCapstone - Housing Price Prediction

## Project Overview

This capstone project implements machine learning algorithms for housing price prediction using the Housing dataset. The project demonstrates both classical ML algorithms learned in class and approaches from peer-reviewed research papers published after 2020.

## Repository Structure

```
IntroMLCapstone/
│
├── data/
│   └── train.csv                    # Housing dataset
│
├── figures/                          # Generated visualization plots
│
├── model1_linear_regression.ipynb    # Classical: Linear & Regularized Regression
├── model2_neural_network.ipynb       # Classical: Multi-layer Neural Network
├── model3_bayesian_regression.ipynb  # Classical: Bayesian/Naive Bayes approaches
├── model4_xgboost_literature.ipynb   # Literature: XGBoost (Sharma et al., 2024)
├── model5_stacking_literature.ipynb  # Literature: Stacking Ensemble (Srirutchataboon et al., 2021)
│
├── README.md                         # This file
└── requirements.txt                  # Python dependencies
```

## Model Descriptions

### Classical ML Models (Course-based)

#### Model 1: Linear Regression with Regularization (`model1_linear_regression.ipynb`)
- **Algorithms**: Linear Regression, Ridge, Lasso, Elastic Net
- **Course Topic**: Linear Modeling, Polynomial Regression & Regularization
- **Key Features**:
  - Hyperparameter tuning via GridSearchCV
  - L1 and L2 regularization comparison
  - Feature scaling with StandardScaler

#### Model 2: Neural Network (`model2_neural_network.ipynb`)
- **Algorithm**: Multi-layer Perceptron (MLP) Regressor
- **Course Topic**: Neural Networks, Multi-layer Neural Networks
- **Key Features**:
  - Multiple architecture comparisons
  - Learning curve visualization
  - Early stopping for regularization

#### Model 3: Bayesian Regression (`model3_bayesian_regression.ipynb`)
- **Algorithms**: Bayesian Ridge, ARD Regression, Gaussian Process
- **Course Topic**: Naive Bayes (Bayesian inference concepts)
- **Key Features**:
  - Uncertainty quantification
  - Automatic feature relevance determination
  - Gaussian Process with different kernels

### Literature-based Models

#### Model 4: XGBoost (`model4_xgboost_literature.ipynb`)
**Reference Paper**: Sharma, H., Kumar, H., & Mangla, S. K. (2024). "An Optimal House Price Prediction Algorithm: XGBoost." *Analytics*, 3(1), 30-45.

- **Methodology**:
  - Feature engineering (derived features, log transformations)
  - XGBoost with hyperparameter optimization
  - Feature importance analysis
- **Key Findings**:
  - XGBoost achieves superior performance
  - OverallQual and GrLivArea are most influential features

#### Model 5: Stacking Ensemble (`model5_stacking_literature.ipynb`)
**Reference Paper**: Srirutchataboon, P., Witayangkurn, A., & Shinozaki, T. (2021). "Stacking Ensemble Learning for Housing Price Prediction." *IEEE International Conference on Big Data*.

- **Methodology**:
  - Multi-level stacking architecture
  - Base learners: RF, XGBoost, LightGBM, AdaBoost
  - Meta-learner: Ridge/Linear Regression
- **Key Findings**:
  - Stacking outperforms individual models
  - MAPE as effective evaluation metric

## Installation & Requirements

```bash
# Install required packages
pip install pandas numpy scikit-learn matplotlib seaborn xgboost lightgbm catboost

# Or using requirements.txt
pip install -r requirements.txt
```

### Required Libraries
- numpy >= 1.21.0
- pandas >= 1.3.0
- scikit-learn >= 1.0.0
- matplotlib >= 3.4.0
- seaborn >= 0.11.0
- xgboost >= 1.5.0
- lightgbm >= 3.3.0

## Usage

Open each Jupyter notebook in your environment:

```bash
jupyter notebook model1_linear_regression.ipynb
jupyter notebook model2_neural_network.ipynb
jupyter notebook model3_bayesian_regression.ipynb
jupyter notebook model4_xgboost_literature.ipynb
jupyter notebook model5_stacking_literature.ipynb
```

Each script will:
1. Load and preprocess the dataset
2. Train the respective model(s)
3. Perform hyperparameter tuning
4. Generate evaluation metrics (MSE, RMSE, MAE, R²)
5. Save visualization plots to `figures/`

## Evaluation Metrics

| Metric | Description |
|--------|-------------|
| MSE | Mean Squared Error |
| RMSE | Root Mean Squared Error |
| MAE | Mean Absolute Error |
| R² | Coefficient of Determination |
| MAPE | Mean Absolute Percentage Error |

## Dataset

The project uses the **Housing Dataset** from the Kaggle competition "House Prices: Advanced Regression Techniques".

- **Samples**: 1,460 houses
- **Features**: 79 explanatory variables
- **Target**: SalePrice

Key features include:
- Overall Quality (OverallQual)
- Ground Living Area (GrLivArea)
- Garage Area and Cars
- Year Built
- Basement Square Footage
- Number of Bathrooms

## References

### Course Materials
1. Linear Modeling and Polynomial Regression
2. Regularization (Ridge, Lasso, Elastic Net)
3. Naive Bayes and Bayesian Inference
4. Neural Networks and Multi-layer Perceptrons
5. Logistic Regression concepts

### Research Papers
1. **Sharma, H., Kumar, H., & Mangla, S. K. (2024)**. "An Optimal House Price Prediction Algorithm: XGBoost." *Analytics*, 3(1), 30-45. https://www.mdpi.com/2813-2203/3/1/3

2. **Srirutchataboon, P., Witayangkurn, A., & Shinozaki, T. (2021)**. "Stacking Ensemble Learning for Housing Price Prediction: A Case Study in Thailand." *IEEE International Conference on Big Data*, 2021. https://ieeexplore.ieee.org/document/9415771

### Libraries
- scikit-learn: https://scikit-learn.org/
- XGBoost: https://xgboost.readthedocs.io/
- LightGBM: https://lightgbm.readthedocs.io/