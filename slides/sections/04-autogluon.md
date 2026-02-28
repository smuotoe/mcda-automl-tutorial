---
layout: image-right
image: /images/04-autogluon.png
backgroundSize: cover
backgroundPosition: center
class: flex flex-col justify-center
---

# AutoGluon

Multi-layer stacking for maximum accuracy.

<div class="mt-6 text-sm opacity-70">
Architecture, API, Kaggle dominance, and benchmark results.
</div>

<!-- Presenter notes: AutoGluon from AWS. It's dominated Kaggle tabular competitions and consistently wins benchmarks. Let's see how. -->

---

# AutoGluon Architecture

<div class="text-center text-sm text-gray-400 mb-2">Multi-layer stack ensembling with repeated k-fold bagging</div>

```mermaid {theme: 'dark', scale: 0.72}
graph TB
    subgraph L1["Layer 1 — Base Models (k-fold bagged)"]
        A1["LightGBM"]
        A2["CatBoost"]
        A3["XGBoost"]
        A4["Random Forest"]
        A5["Extra Trees"]
        A6["Neural Net<br/>(TabularNN)"]
        A7["KNN"]
    end
    subgraph L2["Layer 2 — Stacker Models"]
        B1["LightGBM<br/>Stacker"]
        B2["CatBoost<br/>Stacker"]
        B3["Neural Net<br/>Stacker"]
    end
    subgraph L3["Layer 3 — Final"]
        C1["Weighted<br/>Ensemble"]
    end
    A1 & A2 & A3 & A4 & A5 & A6 & A7 --> B1 & B2 & B3
    B1 & B2 & B3 --> C1
    style L1 fill:#1e1b4b,stroke:#7c3aed,color:#fff
    style L2 fill:#2e1065,stroke:#a78bfa,color:#fff
    style L3 fill:#4c1d95,stroke:#c4b5fd,color:#fff
    style C1 fill:#7c3aed,stroke:#fff,color:#fff
```

<div class="grid grid-cols-3 gap-3 mt-2 text-xs">
  <div class="bg-purple-500/10 p-2 rounded text-center">Each base model is <b>k-fold bagged</b> to prevent overfitting</div>
  <div class="bg-purple-500/10 p-2 rounded text-center">Stacker inputs = original features + L1 out-of-fold predictions</div>
  <div class="bg-purple-500/10 p-2 rounded text-center">Weighted ensemble learns optimal combination via <b>Ensemble Selection</b></div>
</div>

<!-- Presenter notes: This is the key insight. AutoGluon doesn't just train models — it stacks them in layers. Each base model is bagged with k-fold, then stacker models use both the original features AND the base model predictions. The final weighted ensemble picks the optimal combination. -->

---

# AutoGluon in 3 Lines

<div class="grid grid-cols-2 gap-6">
<div>

### Minimal API

```python
from autogluon.tabular import TabularPredictor

predictor = TabularPredictor(label='target').fit(
    train_data,
    time_limit=600  # 10 minutes
)

predictions = predictor.predict(test_data)
leaderboard = predictor.leaderboard(test_data)
```

<div class="text-xs text-gray-400 mt-2">That's it. AutoGluon handles preprocessing, model selection, stacking, and ensembling.</div>
</div>
<div>

### With Configuration

```python
predictor = TabularPredictor(
    label='target',
    eval_metric='roc_auc',
    problem_type='binary'
).fit(
    train_data,
    time_limit=3600,
    presets='best_quality',  # max stacking
    num_bag_folds=8,
    num_stack_levels=2,
    excluded_model_types=['KNN'],
    verbosity=2
)

# Feature importance
importance = predictor.feature_importance(
    test_data
)
```
</div>
</div>

<!-- Presenter notes: The API is incredibly simple. Three lines for the basics. On the right — the full config when you want maximum quality. The presets parameter controls the speed-accuracy trade-off. -->

---

# Kaggle Dominance

<div class="grid grid-cols-2 gap-6 pt-2">
  <div>
    <div class="bg-purple-500/10 border-l-4 border-purple-500 p-4 rounded-r">
      <div class="font-bold text-purple-400 text-lg">2024 Tabular Competitions</div>
      <div class="mt-2 text-sm space-y-1">
        <div>Top-3 finish in <b>15 of 18</b> competitions</div>
        <div><b>7 first-place</b> wins</div>
        <div>Consistently beats hand-tuned solutions</div>
      </div>
      <div class="text-xs text-gray-500 mt-2"><a href="https://github.com/autogluon/autogluon/blob/master/AWESOME.md" class="text-gray-500">github.com/autogluon — AWESOME.md solutions list</a></div>
    </div>
    <div class="bg-purple-500/10 border-l-4 border-purple-500 p-4 rounded-r mt-4">
      <div class="font-bold text-purple-400 text-lg"><a href="https://www.kaggle.com/automl-grand-prix" class="text-purple-400 no-underline">AutoML Grand Prix (2024)</a></div>
      <div class="mt-2 text-sm space-y-1">
        <div><b>AutoGluon Assistant</b> (Team AGA) — zero-human-intervention agent</div>
        <div>Placed <b>10th</b> as the only fully automated entry</div>
        <div>Outperformed 74% of human ML practitioners</div>
      </div>
      <div class="text-xs text-gray-500 mt-2"><a href="https://www.amazon.science/blog/autogluon-assistant-zero-code-automl-through-multiagent-collaboration" class="text-gray-500">Amazon Science — AG-A blog post</a></div>
    </div>
  </div>
  <div>
    <div class="bg-gray-800 p-4 rounded text-sm">
      <div class="text-purple-400 font-bold mb-2">Why AutoGluon Wins</div>
      <div class="space-y-2">
        <div class="flex items-start gap-2">
          <span class="text-purple-400 font-bold">1.</span>
          <span><b>Multi-layer stacking</b> — captures complex interactions other frameworks miss</span>
        </div>
        <div class="flex items-start gap-2">
          <span class="text-purple-400 font-bold">2.</span>
          <span><b>Repeated bagging</b> — reduces variance significantly</span>
        </div>
        <div class="flex items-start gap-2">
          <span class="text-purple-400 font-bold">3.</span>
          <span><b>Diverse model pool</b> — 7+ algorithms with different inductive biases</span>
        </div>
        <div class="flex items-start gap-2">
          <span class="text-purple-400 font-bold">4.</span>
          <span><b>Smart defaults</b> — years of empirical tuning on competition datasets</span>
        </div>
        <div class="flex items-start gap-2">
          <span class="text-purple-400 font-bold">5.</span>
          <span><b>Automatic preprocessing</b> — handles messy real-world data gracefully</span>
        </div>
      </div>
    </div>
  </div>
</div>

<div class="mt-2 text-xs opacity-70">
Sources: <a href="https://auto.gluon.ai/1.4.0/whats_new/index.html" class="text-gray-400">AutoGluon v1.4 release notes</a> |
<a href="https://mlcontests.com/state-of-machine-learning-competitions-2024/" class="text-gray-400">ML Contests — State of ML Competitions 2024</a> |
Erickson et al. (2020), "AutoGluon-Tabular," <i>arXiv:2003.06505</i>
</div>

<!--
Presenter notes: The results speak for themselves. AutoGluon dominates Kaggle tabular competitions. AutoGluon Assistant at the AutoML Grand Prix was remarkable — placed 10th against human teams with zero manual intervention.
-->

---

# AutoGluon: Benchmarks & Trade-offs

<div class="grid grid-cols-2 gap-6 pt-2">
  <div>
    <div class="bg-purple-500/10 border-l-4 border-purple-500 p-5 rounded-r">
      <div class="font-bold text-purple-400 text-lg mb-3">Aragao et al. (2025) Benchmark</div>
      <div class="text-sm space-y-2">
        <div><b>16 frameworks</b> compared head-to-head</div>
        <div><b>21 datasets</b> from OpenML benchmark suite</div>
        <div class="text-green-400 font-bold text-base mt-3">AutoGluon ranked #1 overall</div>
        <div class="text-sm text-gray-400">Highest average rank across all datasets using the <code>best_quality</code> preset</div>
      </div>
    </div>
    <div class="bg-gray-800 p-4 rounded mt-4">
      <div class="font-bold text-purple-400 mb-2">When to use AutoGluon</div>
      <div class="text-sm space-y-1">
        <div>Maximum accuracy is the priority</div>
        <div>You have sufficient memory and compute time</div>
        <div>Kaggle competitions or benchmark evaluations</div>
        <div>Multimodal data (text + tabular together)</div>
      </div>
    </div>
  </div>
  <div>
    <div class="bg-green-500/10 border-l-4 border-green-500 p-5 rounded-r">
      <div class="font-bold text-green-400 mb-2">Strengths</div>
      <div class="text-sm space-y-1">
        <div>Best accuracy on tabular data across benchmarks</div>
        <div>Handles multimodal data (text + tabular)</div>
        <div>Zero-config works surprisingly well</div>
        <div>Active development backed by AWS</div>
        <div>Strong community and documentation</div>
      </div>
    </div>
    <div class="bg-red-500/10 border-l-4 border-red-500 p-5 rounded-r mt-4">
      <div class="font-bold text-red-400 mb-2">Limitations</div>
      <div class="text-sm space-y-1">
        <div>High memory usage from multi-layer stacking</div>
        <div>Slow training with <code>best_quality</code> preset</div>
        <div>Large model artifacts (GBs for complex datasets)</div>
        <div>Heavy dependency footprint (~2 GB install)</div>
      </div>
    </div>
  </div>
</div>

<div class="mt-3 text-xs opacity-70">
<a href="https://www.nature.com/articles/s41598-025-02149-x" class="text-gray-400">Aragao, M. V. C. et al. (2025). "A practical evaluation of AutoML tools for binary, multiclass, and multilabel classification." Scientific Reports, 15, 17682.</a>
</div>

<!-- Presenter notes: The Aragao 2025 benchmark — 16 frameworks on 21 datasets — confirms AutoGluon's dominance. But it comes at a cost: high memory, slow training, and large artifacts. If you need speed, that's where FLAML comes in. -->
