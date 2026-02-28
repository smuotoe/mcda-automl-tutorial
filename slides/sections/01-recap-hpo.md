---
layout: image-right
image: /images/01-recap-hpo.png
backgroundSize: cover
backgroundPosition: center
class: flex flex-col justify-center
---

# HPO Recap

Where we left off — and where we're going.

<div class="mt-6 text-sm opacity-70">
A quick review of Grid Search, Random Search, and Bayesian Optimization before we go further.
</div>

<!-- Presenter notes: Quick recap of what we covered in the HPO tutorial. This sets the stage for why AutoML exists. -->

---

# HPO Strategies Recap

<div class="grid grid-cols-3 gap-4 pt-2">
<div class="bg-blue-500/10 border-l-4 border-blue-500 p-4 rounded-r">

### Grid Search
```python
param_grid = {
    'n_estimators': [100, 200, 500],
    'max_depth': [3, 5, 10],
    'learning_rate': [0.01, 0.1, 0.3]
}
GridSearchCV(model, param_grid, cv=5)
```
<div class="text-xs text-gray-400 mt-2">Exhaustive · Expensive · O(n^k)</div>
</div>

<div class="bg-blue-500/10 border-l-4 border-blue-500 p-4 rounded-r">

### Random Search
```python
param_dist = {
    'n_estimators': randint(50, 500),
    'max_depth': randint(2, 15),
    'learning_rate': uniform(0.001, 0.5)
}
RandomizedSearchCV(model, param_dist)
```
<div class="text-xs text-gray-400 mt-2">Stochastic · Better coverage</div>
</div>

<div class="bg-blue-500/10 border-l-4 border-blue-500 p-4 rounded-r">

### Bayesian (Optuna)
```python
def objective(trial):
    lr = trial.suggest_float(
        'lr', 1e-4, 1e-1, log=True
    )
    depth = trial.suggest_int(
        'max_depth', 2, 12
    )
    return cross_val_score(...)

optuna.create_study().optimize(
    objective, n_trials=100
)
```
<div class="text-xs text-gray-400 mt-2">Informed · Efficient · SOTA</div>
</div>
</div>

<!-- Presenter notes: We covered these three strategies. Grid search is exhaustive, random search is better for high dimensions, and Bayesian optimization with Optuna is the state-of-the-art for guided search. -->

---

# From HPO to AutoML

<div class="text-center text-gray-400 mb-4">HPO tunes one model — but what about choosing the model itself?</div>

<div class="flex justify-center items-center mt-2">

```mermaid {theme: 'dark', scale: 0.85}
graph LR
    A["<b>HPO</b><br/>Tune hyperparameters<br/>for a fixed model"] --> B["<b>CASH</b><br/>Combined Algorithm Selection<br/>& Hyperparameter Optimization"]
    B --> C["<b>AutoML</b><br/>Automate the full<br/>ML pipeline"]
    style A fill:#1e40af,stroke:#3b82f6,color:#fff
    style B fill:#7c3aed,stroke:#a78bfa,color:#fff
    style C fill:#059669,stroke:#34d399,color:#fff
```

</div>

<div class="grid grid-cols-2 gap-6 mt-4">
  <div class="bg-purple-500/10 border-l-4 border-purple-500 p-4 rounded-r">
    <div class="font-bold text-purple-400">The CASH Problem</div>
    <div class="text-sm mt-1">Given a dataset D, find the algorithm A* and hyperparameters λ* that minimize the loss:</div>
    <div class="text-sm mt-2 font-mono bg-black/30 p-2 rounded">A*, λ* = argmin L(A, λ, D_train, D_val)</div>
  </div>
  <div class="bg-green-500/10 border-l-4 border-green-500 p-4 rounded-r">
    <div class="font-bold text-green-400">Why This Is Hard</div>
    <div class="text-sm mt-1">
      • Huge joint search space<br/>
      • Algorithms have different HP types<br/>
      • Conditional dependencies<br/>
      • Evaluation is expensive
    </div>
  </div>
</div>

<!-- Presenter notes: The CASH problem — Combined Algorithm Selection and Hyperparameter optimization — was formalized by Thornton et al. in Auto-WEKA. HPO assumes you've already picked your model. CASH asks: what if we search over models AND their hyperparameters simultaneously? AutoML takes this even further. -->
