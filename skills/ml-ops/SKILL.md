---
name: ml-ops
description: >
  Model deployment, MLflow, model monitoring, A/B testing, and drift detection.
  Activate when deploying ML models to production or setting up MLOps infrastructure.
origin: SchoolClaude
tools: Read, Write, Edit, Bash
---

# ML Ops

## When to Activate
- Deploying ML models to production
- Setting up model monitoring and drift detection
- Running A/B tests for model performance
- Building reproducible ML pipelines

## Core Patterns

- **Model registry**: MLflow Model Registry — version models, tag stages (Staging/Production), track lineage
- **Serving patterns**: FastAPI wrapper for batch; Triton Inference Server for high-throughput; serverless for sporadic load
- **Feature store**: Centralize feature computation — offline (training) and online (serving) consistency
- **Data drift**: Monitor input distributions against training baseline — KS test, PSI score, Wasserstein distance
- **Concept drift**: Monitor prediction distribution and calibration — alert if model confidence shifts
- **Shadow mode**: New model runs in parallel receiving same traffic; compare against prod without risk
- **Canary deployment**: Route 1-5% traffic to new model; promote on passing metrics; rollback on degradation
- **Ground truth pipeline**: Label returned predictions; compute delayed metrics; feed back for retraining
- **Retraining triggers**: Drift score > threshold OR scheduled interval OR business metric degradation
- **Model card**: Document: training data, metrics, limitations, ethical considerations — required for responsible ML

## Example Usage

```python
# MLflow experiment tracking + model registration
import mlflow
from mlflow.models import infer_signature

with mlflow.start_run(run_name="gradient-boost-v2"):
    # Training
    model.fit(X_train, y_train)
    preds = model.predict(X_test)

    # Log
    mlflow.log_params(model.get_params())
    mlflow.log_metrics({
        "accuracy": accuracy_score(y_test, preds),
        "f1": f1_score(y_test, preds, average='weighted'),
        "auc": roc_auc_score(y_test, model.predict_proba(X_test)[:,1])
    })

    # Register
    signature = infer_signature(X_train, preds)
    mlflow.sklearn.log_model(model, "model", signature=signature)
    mlflow.register_model(f"runs:/{mlflow.active_run().info.run_id}/model", "MyClassifier")

# Data drift monitoring
from scipy import stats
import numpy as np

def compute_psi(expected, actual, buckets=10):
    """Population Stability Index — PSI > 0.2 indicates significant drift"""
    expected_perc = np.histogram(expected, buckets)[0] / len(expected)
    actual_perc = np.histogram(actual, buckets, range=(min(expected), max(expected)))[0] / len(actual)
    expected_perc = np.clip(expected_perc, 1e-10, None)
    actual_perc = np.clip(actual_perc, 1e-10, None)
    return np.sum((actual_perc - expected_perc) * np.log(actual_perc / expected_perc))
```

## Key Principles
1. Reproducibility is a first-class requirement — fix seeds, version data, pin dependencies
2. Monitor models continuously — ML models degrade silently without alerting
3. Shadow mode before canary before full deployment — de-risk incrementally
4. Retrain pipelines must be automated — manual retraining doesn't scale
5. Feature store prevents training-serving skew — the most common production ML bug
