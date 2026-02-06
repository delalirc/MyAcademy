# 🐍 Project 4: ML Pipeline

## Overview
Build a machine learning pipeline framework for data preprocessing, feature engineering, model training, and evaluation with MLflow integration.

## Learning Objectives
- Design composable pipeline stages
- Implement feature transformers
- Integrate MLflow for experiment tracking
- Build cross-validation workflows
- Handle model serialization

## Requirements

### Functional
1. Pipeline with chainable stages (preprocess → transform → train → evaluate)
2. Custom transformers (scaling, encoding, feature selection)
3. Cross-validation with multiple metrics
4. Hyperparameter tuning (grid/random search)
5. MLflow experiment tracking
6. Model registry and versioning

### Technical
- sklearn-compatible transformers (fit/transform interface)
- YAML/JSON pipeline definitions
- Parallel execution where possible
- Caching of intermediate results

## Project Structure
```
ml_pipeline/
├── pipeline.py        # Pipeline orchestration
├── transformers.py    # Custom transformers
├── estimators.py      # Model wrappers
├── evaluation.py      # Metrics and validation
├── tracking.py        # MLflow integration
└── examples/
```

## Implementation Guide

### Step 1: Base Transformer Interface
```python
from abc import ABC, abstractmethod
import numpy as np

class BaseTransformer(ABC):
    def __init__(self):
        self._fitted = False
    
    @abstractmethod
    def fit(self, X, y=None):
        pass
    
    @abstractmethod
    def transform(self, X):
        pass
    
    def fit_transform(self, X, y=None):
        self.fit(X, y)
        return self.transform(X)

class StandardScaler(BaseTransformer):
    def fit(self, X, y=None):
        self.mean_ = np.mean(X, axis=0)
        self.std_ = np.std(X, axis=0)
        self._fitted = True
        return self
    
    def transform(self, X):
        return (X - self.mean_) / (self.std_ + 1e-8)
```

### Step 2: Pipeline Class
```python
class Pipeline:
    def __init__(self, steps):
        self.steps = steps  # List of (name, transformer) tuples
    
    def fit(self, X, y=None):
        for name, step in self.steps[:-1]:
            X = step.fit_transform(X, y)
        self.steps[-1][1].fit(X, y)
        return self
    
    def predict(self, X):
        for name, step in self.steps[:-1]:
            X = step.transform(X)
        return self.steps[-1][1].predict(X)
    
    def fit_predict(self, X, y=None):
        self.fit(X, y)
        return self.predict(X)
```

### Step 3: MLflow Tracking
```python
import mlflow

class ExperimentTracker:
    def __init__(self, experiment_name):
        mlflow.set_experiment(experiment_name)
    
    def log_run(self, params, metrics, model):
        with mlflow.start_run():
            mlflow.log_params(params)
            mlflow.log_metrics(metrics)
            mlflow.sklearn.log_model(model, "model")
```

### Step 4: Cross-Validation
```python
from sklearn.model_selection import KFold

def cross_validate(pipeline, X, y, cv=5, metrics=None):
    kfold = KFold(n_splits=cv, shuffle=True)
    results = {m: [] for m in metrics}
    
    for train_idx, val_idx in kfold.split(X):
        X_train, X_val = X[train_idx], X[val_idx]
        y_train, y_val = y[train_idx], y[val_idx]
        
        pipeline.fit(X_train, y_train)
        y_pred = pipeline.predict(X_val)
        
        for name, metric_fn in metrics.items():
            results[name].append(metric_fn(y_val, y_pred))
    
    return {k: np.mean(v) for k, v in results.items()}
```

## Example Usage
```python
pipeline = Pipeline([
    ('scaler', StandardScaler()),
    ('pca', PCATransformer(n_components=10)),
    ('model', RandomForest(n_estimators=100)),
])

tracker = ExperimentTracker("classification")
results = cross_validate(pipeline, X, y, cv=5, metrics={'accuracy': accuracy_score})
tracker.log_run({'n_estimators': 100}, results, pipeline)
```

## Extensions
1. Feature importance analysis
2. SHAP value integration
3. Auto-ML hyperparameter optimization
4. Pipeline visualization
5. Data drift detection
