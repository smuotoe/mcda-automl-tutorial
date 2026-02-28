---
layout: image-right
image: /images/05-flaml.png
backgroundSize: cover
backgroundPosition: center
class: flex flex-col justify-center
---

# FLAML

Fast, lightweight AutoML — cost-frugal optimization.

<div class="mt-6 text-sm opacity-70">
The framework behind Microsoft Fabric's AutoML, and my favorite AutoML framework.
</div>

<!--
Presenter notes: Now let's deep-dive into FLAML — Fast and Lightweight AutoML. This is the framework I use in production at RBC. It's designed for efficiency and budget-awareness.
-->

---

# FLAML Philosophy

<div class="text-center text-red-400 font-bold text-xl mb-6">
"Start cheap. Escalate only when justified."
</div>

<div class="grid grid-cols-2 gap-6">
  <div>
    <div class="bg-red-500/10 border-l-4 border-red-500 p-5 rounded-r">
      <div class="font-bold text-red-400 text-lg">Cost-Frugal Optimization</div>
      <div class="text-sm mt-3">
        FLAML prioritizes <b>low-cost</b> configurations first. It starts with simple, fast models and only escalates complexity when the budget allows.
      </div>
      <div class="text-sm mt-3">
        <b>Key insight:</b> Most of the search budget is wasted on expensive configs that don't improve much over cheap ones.
      </div>
    </div>
    <div class="bg-red-500/10 border-l-4 border-red-500 p-5 rounded-r mt-4">
      <div class="font-bold text-red-400">How it searches</div>
      <div class="text-sm mt-2">
        <b>1.</b> Try logistic regression (~1s)<br/>
        <b>2.</b> Try LightGBM with small config (~5s)<br/>
        <b>3.</b> Tune LightGBM if budget remains (~30s)<br/>
        <b>4.</b> Try XGBoost only if justified (~60s+)
      </div>
    </div>
  </div>
  <div>
    <div class="bg-gray-800 p-5 rounded">
      <div class="text-red-400 font-bold text-lg mb-3">Design Principles</div>
      <div class="space-y-3">
        <div class="flex items-start gap-2">
          <span class="text-red-400 font-bold">1.</span>
          <span><b>Budget-aware</b> — respects your <code>time_budget</code> strictly, never exceeds it</span>
        </div>
        <div class="flex items-start gap-2">
          <span class="text-red-400 font-bold">2.</span>
          <span><b>Cost-guided</b> — tries cheap learners first (LR, then LGBM, then XGB)</span>
        </div>
        <div class="flex items-start gap-2">
          <span class="text-red-400 font-bold">3.</span>
          <span><b>Economical</b> — small, focused search space rather than exhaustive grid</span>
        </div>
        <div class="flex items-start gap-2">
          <span class="text-red-400 font-bold">4.</span>
          <span><b>Lightweight</b> — minimal dependencies, ~50 MB install vs ~2 GB for AutoGluon</span>
        </div>
      </div>
    </div>
    <div class="bg-gray-800 p-4 rounded mt-4 text-sm">
      <div class="text-red-400 font-bold mb-1">Created by</div>
      <a href="https://microsoft.github.io/FLAML/" class="text-gray-400">Microsoft Research</a> — Chi Wang, Qingyun Wu et al. (2021)
    </div>
  </div>
</div>

<!-- Presenter notes: FLAML's core insight is cost-frugality. Why spend 10 minutes training XGBoost when LightGBM gives you 99% of the performance in 30 seconds? It starts cheap and only escalates when justified by the remaining budget. -->

---

# CFO & BlendSearch

<div class="text-sm text-gray-400 mb-2 text-center">FLAML's two search algorithms work together</div>

<div class="flex justify-center">

```mermaid {theme: 'dark', scale: 0.65}
graph LR
    subgraph CFO["CFO (Cost-Frugal Optimization)"]
        C1["Low-cost start"] --> C2["Local search"]
        C2 --> C3["Cost-justified<br/>neighbor move"]
        C3 --> C2
    end
    subgraph BS["BlendSearch = Global + Local"]
        B1["Bayesian Opt<br/>(explore)"] --> B3["Blend<br/>strategy"]
        B2["CFO instances<br/>(exploit)"] --> B3
        B3 --> B4["Best config"]
    end
    CFO -.->|"feeds into"| BS
    style CFO fill:#7f1d1d,stroke:#ef4444,color:#fff
    style BS fill:#991b1b,stroke:#f87171,color:#fff
    style B4 fill:#dc2626,stroke:#fff,color:#fff
```

</div>

<div class="grid grid-cols-2 gap-4 mt-3">
  <div class="bg-red-500/10 border-l-4 border-red-500 p-3 rounded-r">
    <div class="font-bold text-red-400 mb-1">CFO (Cost-Frugal Optimization)</div>
    <div class="text-xs">Starts at a <b>low-cost configuration</b> and performs local search with randomized restarts. Only moves to a neighbor if the performance gain justifies the added cost.</div>
  </div>
  <div class="bg-red-500/10 border-l-4 border-red-500 p-3 rounded-r">
    <div class="font-bold text-red-400 mb-1">BlendSearch</div>
    <div class="text-xs">Combines <b>Bayesian global search</b> (exploration) with <b>multiple CFO local searches</b> (exploitation). Dynamically allocates trial budget between global and local based on progress.</div>
  </div>
</div>

<!-- Presenter notes: CFO starts at a cheap config and does local search — moving to neighbors only if the cost is justified. BlendSearch combines this with global Bayesian optimization, dynamically allocating trials between exploration and exploitation. -->

---

# FLAML: Basic Classification

```python
from flaml import AutoML
from sklearn.datasets import load_breast_cancer
from sklearn.model_selection import train_test_split

X, y = load_breast_cancer(return_X_y=True, as_frame=True)
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

automl = AutoML()
automl.fit(
    X_train, y_train,
    task="classification",
    time_budget=60,                                        # 60 seconds total
    metric="accuracy",
    estimator_list=["lgbm", "xgboost", "rf", "extra_tree"],
    seed=42
)

print(f"Best model: {automl.best_estimator}")              # e.g., 'lgbm'
print(f"Best accuracy: {1 - automl.best_loss:.4f}")        # e.g., 0.9825
print(f"Training time: {automl.best_config_train_time:.1f}s")
print(f"Test accuracy: {automl.score(X_test, y_test):.4f}")
```

<div class="text-xs text-gray-400 mt-2">FLAML typically finds a strong model in under 30s on this dataset, spending remaining budget trying to improve.</div>

<!-- Presenter notes: Here's a complete classification example. Load data, create AutoML object, fit with a 60-second budget. FLAML will try multiple algorithms and configurations within that budget, starting with the cheapest. -->

---

# Regression + Custom Metrics

<div class="grid grid-cols-2 gap-4">
<div>

### Regression

```python
from flaml import AutoML
from sklearn.datasets import fetch_california_housing
from sklearn.model_selection import train_test_split

X, y = fetch_california_housing(
    return_X_y=True, as_frame=True)
X_train, X_test, y_train, y_test = (
    train_test_split(X, y, test_size=0.2))

automl = AutoML()
automl.fit(X_train, y_train,
    task="regression",
    time_budget=120, metric="r2")

print(f"Best: {automl.best_estimator}")
print(f"R²: {automl.score(X_test, y_test):.4f}")
```

</div>
<div>

### Custom Metric

```python
import numpy as np
from flaml import AutoML

def custom_rmse(y_true, y_pred, **kwargs):
    """Penalized RMSE: 2x weight for
    errors > 2 std devs."""
    errors = y_true - y_pred
    threshold = 2 * np.std(errors)
    penalty = np.where(
        np.abs(errors) > threshold, 2.0, 1.0)
    return np.sqrt(
        np.mean(penalty * errors**2))

automl = AutoML()
automl.fit(X_train, y_train,
    task="regression",
    time_budget=120,
    metric=custom_rmse)  # lower = better
```

</div>
</div>

<!-- Presenter notes: Regression works the same way — just change the task and metric. On the right, a custom metric example — FLAML accepts any callable that takes y_true and y_pred. Here we penalize large errors more heavily. -->

---

# Budget vs Accuracy Trade-offs

<div class="text-xs text-gray-400 mb-1 text-center">Diminishing returns: most gains happen in the first few seconds</div>

```python
from flaml import AutoML
from sklearn.datasets import load_breast_cancer
from sklearn.model_selection import train_test_split

X, y = load_breast_cancer(return_X_y=True, as_frame=True)
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

for budget in [10, 30, 60, 120, 300]:
    automl = AutoML()
    automl.fit(X_train, y_train, task="classification", time_budget=budget, metric="accuracy", seed=0)
    print(f"Budget: {budget:>3}s | Accuracy: {automl.score(X_test, y_test):.4f} | {automl.best_estimator}")
```

```
Budget:  10s | Accuracy: 0.9737 | lgbm       # strong result in 10s!
Budget:  30s | Accuracy: 0.9737 | lgbm       # +0.0%
Budget:  60s | Accuracy: 0.9737 | lgbm       # +0.0%
Budget: 120s | Accuracy: 0.9737 | lgbm       # +0.0%
Budget: 300s | Accuracy: 0.9737 | lgbm       # +0.0%
```

<div class="bg-red-500/10 border-l-4 border-red-500 p-3 rounded-r mt-2 text-sm">
<b>Key takeaway:</b> FLAML finds the best model in just 10 seconds — spending 30x more time (300s) yields zero improvement. This is cost-frugal optimization in action: cheap configs are often all you need.
</div>

<!-- Presenter notes: This is the most important slide for understanding FLAML's philosophy. FLAML converges fast. On this dataset, 10 seconds is enough — LightGBM hits 97.4% immediately and more budget adds nothing. In production, this means you can iterate quickly without wasting compute. -->

---

# Custom Search Spaces

```python
from flaml import AutoML, tune

custom_hp = {
    "lgbm": {
        "n_estimators":     {"domain": tune.randint(lower=50, upper=1000)},
        "num_leaves":       {"domain": tune.randint(lower=10, upper=256)},
        "learning_rate":    {"domain": tune.loguniform(lower=1e-4, upper=1.0)},
        "min_child_samples":{"domain": tune.randint(lower=5, upper=100)},
        "subsample":        {"domain": tune.uniform(lower=0.5, upper=1.0)},
    },
    "xgboost": {
        "n_estimators":     {"domain": tune.randint(lower=50, upper=1000)},
        "max_depth":        {"domain": tune.randint(lower=3, upper=15)},
        "learning_rate":    {"domain": tune.loguniform(lower=1e-4, upper=1.0)},
        "reg_alpha":        {"domain": tune.loguniform(lower=1e-8, upper=10.0)},
        "reg_lambda":       {"domain": tune.loguniform(lower=1e-8, upper=10.0)},
    },
}

automl = AutoML()
automl.fit(X_train, y_train, task="classification", time_budget=120,
    custom_hp=custom_hp, estimator_list=["lgbm", "xgboost"])
```

<div class="text-xs text-gray-400 mt-1">Override FLAML's defaults when you have domain knowledge about good HP ranges.</div>

<!-- Presenter notes: When you have domain knowledge, you can override FLAML's default search spaces. This is useful when you know certain hyperparameter ranges work well for your data. Use tune.randint for integers, tune.loguniform for learning rates, and tune.uniform for ratios. -->

---

# FLAML in Enterprise: Microsoft Fabric

<div class="grid grid-cols-2 gap-4">
<div>

### FLAML + MLflow

```python
import mlflow
from flaml import AutoML

mlflow.autolog()

with mlflow.start_run(run_name="flaml_prod"):
    automl = AutoML()
    automl.fit(X_train, y_train,
        task="classification",
        time_budget=300, metric="roc_auc")

    mlflow.log_params(automl.best_config)
    mlflow.log_metric("test_auc",
        automl.score(X_test, y_test))
    mlflow.sklearn.log_model(
        automl, "flaml_model")
```
</div>
<div>

### Microsoft Fabric Integration
<div class="bg-red-500/10 border-l-4 border-red-500 p-3 rounded-r text-sm">
  <div class="font-bold text-red-400 mb-2">FLAML Powers Fabric AutoML</div>
  <div class="space-y-1">
    <div>Microsoft Fabric uses FLAML as its <b>default AutoML engine</b> under the hood</div>
    <div class="ml-2 text-xs">
      • Automatic featurization<br/>
      • Intelligent model selection<br/>
      • MLflow experiment tracking<br/>
      • One-click deployment to endpoints<br/>
      • ONNX export for edge deployment
    </div>
  </div>
</div>

<div class="bg-gray-800 p-3 rounded text-xs mt-2">
  <b>Production tip:</b> FLAML's lightweight design makes it ideal for recurring retraining pipelines — fast iteration without GPU requirements.
</div>
</div>
</div>

<!-- Presenter notes: FLAML integrates beautifully with MLflow for experiment tracking. In fact, Microsoft chose FLAML as the AutoML engine powering Microsoft Fabric's ML capabilities. This is the tool I use at RBC for production pipelines — lightweight, fast, and integrates with MLflow for tracking. -->

---

# FLAML vs AutoGluon vs PyCaret

<div class="text-xs">

| Aspect | FLAML | AutoGluon | PyCaret |
|--------|-------|-----------|---------|
| **Speed** | Fastest | Slow (stacking) | Fast |
| **Accuracy** | Very good | Best | Good |
| **Memory / Install** | Low (~50 MB) | High (~2 GB) | Medium (~500 MB) |
| **Budget control** | Strict | Approximate | Time-based |
| **Ensembling** | Optional | Multi-layer stacking | Blending / stacking |
| **Custom metrics** | Easy | Supported | Supported |
| **Search algo** | CFO + BlendSearch | Default configs + tuning | Grid / Random / Bayesian |
| **Best for** | Production, CI/CD | Competitions, max accuracy | Rapid prototyping |
| **Maintained** | Active (Microsoft) | Active (AWS) | Active (community) |

</div>

<div class="mt-2 text-xs opacity-70">
Based on practical experience and <a href="https://www.nature.com/articles/s41598-025-02149-x" class="text-gray-400">Aragao et al. (2025)</a> benchmarks. Your mileage may vary by dataset.
</div>

<!-- Presenter notes: Here's the head-to-head comparison. FLAML wins on speed, memory, and strictness of budget control. AutoGluon wins on accuracy. PyCaret is excellent for rapid prototyping — compare dozens of models in a single line of code. All three were evaluated in the Aragao 2025 benchmark. -->

---

# FLAML: Do's and Don'ts

<div class="grid grid-cols-2 gap-6 pt-2">
  <div>
    <div class="text-green-400 font-bold text-lg mb-3">Do's</div>
    <div class="space-y-2 text-sm">
      <div class="bg-green-500/10 p-2 rounded">Set realistic <code>time_budget</code> — start with 60s, increase if needed</div>
      <div class="bg-green-500/10 p-2 rounded">Use <code>estimator_list</code> to focus on relevant models for your data</div>
      <div class="bg-green-500/10 p-2 rounded">Log experiments with MLflow for reproducibility</div>
      <div class="bg-green-500/10 p-2 rounded">Use <code>custom_hp</code> when you have domain knowledge</div>
      <div class="bg-green-500/10 p-2 rounded">Split data before FLAML — use holdout test set for final eval</div>
    </div>
  </div>
  <div>
    <div class="text-red-400 font-bold text-lg mb-3">Don'ts</div>
    <div class="space-y-2 text-sm">
      <div class="bg-red-500/10 p-2 rounded">Don't pass test data to <code>.fit()</code> — causes data leakage</div>
      <div class="bg-red-500/10 p-2 rounded">Don't set <code>time_budget</code> too low (&lt;10s) — insufficient exploration</div>
      <div class="bg-red-500/10 p-2 rounded">Don't ignore the <code>best_config</code> — understand what was selected</div>
      <div class="bg-red-500/10 p-2 rounded">Don't assume more budget = better — check for diminishing returns</div>
      <div class="bg-red-500/10 p-2 rounded">Don't skip feature engineering — AutoML augments, doesn't replace</div>
    </div>
  </div>
</div>

<!-- Presenter notes: Practical tips from production experience. The most common mistake I see: passing test data to fit, causing leakage. Always split first. And don't assume more budget helps — remember the diminishing returns slide. -->
