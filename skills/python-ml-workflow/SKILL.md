---
name: python-ml-workflow
description: >
  scikit-learn, pandas, Jupyter workflows, and model training pipelines.
  Activate when building machine learning models or data analysis workflows.
origin: SchoolClaude
tools: Read, Write, Edit, Bash
---

# Python ML Workflow

## When to Activate
- Training ML models with scikit-learn
- EDA and feature engineering with pandas
- Jupyter notebook workflow organization
- Building reproducible ML pipelines

## Core Patterns

- **Notebook discipline**: 1 notebook = 1 experiment; markdown cells for narrative; clear cell output before commit
- **Pipeline API**: `sklearn.pipeline.Pipeline` chains preprocessing + model — prevents data leakage
- **Train/val/test split**: 70/15/15 or 80/10/10; stratified for imbalanced classes; fix random_state
- **Feature engineering**: Scale numerics (`StandardScaler`); encode categoricals (`OneHotEncoder`); impute missing (`SimpleImputer`)
- **Cross-validation**: `cross_val_score` with k=5; StratifiedKFold for classification; time-series split for temporal data
- **Hyperparameter search**: `GridSearchCV` for small spaces; `RandomizedSearchCV` for large; `Optuna` for production
- **Metrics by task**: Classification: F1, precision, recall, AUC-ROC; Regression: RMSE, MAE, R²
- **Model persistence**: `joblib.dump(model, 'model.pkl')` — pickle is insecure; prefer joblib or ONNX
- **Experiment tracking**: MLflow `mlflow.log_params`, `mlflow.log_metrics`, `mlflow.sklearn.log_model`
- **Reproducibility**: Fix all random seeds; document library versions; version data with DVC

## Example Usage

```python
import pandas as pd
import numpy as np
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler, OneHotEncoder
from sklearn.compose import ColumnTransformer
from sklearn.ensemble import GradientBoostingClassifier
from sklearn.model_selection import StratifiedKFold, cross_val_score
from sklearn.metrics import classification_report
import mlflow

# Define feature types
numeric_features = ['age', 'income', 'score']
categorical_features = ['city', 'plan']

# Preprocessing pipeline
preprocessor = ColumnTransformer([
    ('num', StandardScaler(), numeric_features),
    ('cat', OneHotEncoder(handle_unknown='ignore'), categorical_features)
])

# Full pipeline
model = Pipeline([
    ('preprocessor', preprocessor),
    ('classifier', GradientBoostingClassifier(n_estimators=100, random_state=42))
])

# Cross-validation
cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
scores = cross_val_score(model, X_train, y_train, cv=cv, scoring='f1_weighted')
print(f"CV F1: {scores.mean():.3f} ± {scores.std():.3f}")

# MLflow tracking
with mlflow.start_run():
    model.fit(X_train, y_train)
    mlflow.log_params(model.named_steps['classifier'].get_params())
    mlflow.log_metric('test_f1', f1_score(y_test, model.predict(X_test), average='weighted'))
    mlflow.sklearn.log_model(model, 'model')
```

## Key Principles
1. Pipeline prevents data leakage — fit only on training set; transform test with fitted params
2. Fix random_state everywhere — reproducible results are required for production trust
3. Always check for data leakage before celebrating accuracy — temporal leakage is common
4. Feature importance analysis before hyperparameter tuning — remove useless features first
5. Save models with metadata: training date, data version, feature list, metric values
