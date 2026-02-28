---
layout: image-right
image: /images/02-what-is-automl.png
backgroundSize: cover
backgroundPosition: center
class: flex flex-col justify-center
---

# What is AutoML?

Automating the machine learning pipeline.

<div class="mt-6 text-sm opacity-70">
Definition, scope, and the key techniques that make it work.
</div>

<!-- Presenter notes: Let's define exactly what AutoML means, what it automates, and importantly — what it doesn't replace. -->

---

# AutoML: Definition & Scope

<div class="grid grid-cols-2 gap-6 pt-2">
  <div>
    <div class="text-green-400 font-bold text-lg mb-3">What AutoML Automates</div>
    <div class="space-y-2 text-sm">
      <div class="flex items-start gap-2"><span class="text-green-400">✓</span> Data preprocessing & cleaning</div>
      <div class="flex items-start gap-2"><span class="text-green-400">✓</span> Feature engineering & selection</div>
      <div class="flex items-start gap-2"><span class="text-green-400">✓</span> Model/algorithm selection</div>
      <div class="flex items-start gap-2"><span class="text-green-400">✓</span> Hyperparameter optimization</div>
      <div class="flex items-start gap-2"><span class="text-green-400">✓</span> Ensemble construction</div>
      <div class="flex items-start gap-2"><span class="text-green-400">✓</span> Model evaluation & selection</div>
    </div>
  </div>
  <div>
    <div class="text-red-400 font-bold text-lg mb-3">What You Still Own</div>
    <div class="space-y-2 text-sm">
      <div class="flex items-start gap-2"><span class="text-red-400">✗</span> Problem formulation & framing</div>
      <div class="flex items-start gap-2"><span class="text-red-400">✗</span> Data collection & labeling</div>
      <div class="flex items-start gap-2"><span class="text-red-400">✗</span> Defining success metrics</div>
      <div class="flex items-start gap-2"><span class="text-red-400">✗</span> Interpreting results for stakeholders</div>
      <div class="flex items-start gap-2"><span class="text-red-400">✗</span> Deployment & monitoring</div>
      <div class="flex items-start gap-2"><span class="text-red-400">✗</span> Ethical & fairness considerations</div>
    </div>
  </div>
</div>

<div class="mt-4 text-xs opacity-70">
AutoML aims to "make ML accessible for non-ML experts" and automate repetitive tasks — but applying it still requires human judgment for problem framing, data quality, and interpretation.
<br/>— Hutter, Kotthoff & Vanschoren, <i>Automated Machine Learning</i> (Springer, 2019)
</div>

<!-- Presenter notes: AutoML automates the technical pipeline steps but you still need domain expertise. You decide WHAT to predict, WHERE the data comes from, and WHETHER the results make sense. -->

---

# The Full AutoML Pipeline

```mermaid {theme: 'dark', scale: 0.85}
graph LR
    A["Raw Data"] --> B["Cleaning"]
    B --> C["Feature<br/>Engineering"]
    C --> D["Model<br/>Selection"]
    D --> E["HPO"]
    E --> F["Evaluation"]
    F --> G["Ensemble"]
    G --> H["Final<br/>Model"]
    style A fill:#374151,stroke:#6b7280,color:#fff
    style B fill:#065f46,stroke:#34d399,color:#fff
    style C fill:#065f46,stroke:#34d399,color:#fff
    style D fill:#7c3aed,stroke:#a78bfa,color:#fff
    style E fill:#7c3aed,stroke:#a78bfa,color:#fff
    style F fill:#065f46,stroke:#34d399,color:#fff
    style G fill:#b45309,stroke:#fbbf24,color:#fff
    style H fill:#059669,stroke:#34d399,color:#fff
```

<div class="grid grid-cols-7 gap-1 mt-2 text-xs text-center opacity-60">
  <div>Input</div>
  <div class="text-green-400">Data-level</div>
  <div class="text-green-400">Data-level</div>
  <div class="text-purple-400">Model-level</div>
  <div class="text-purple-400">Model-level</div>
  <div class="text-green-400">Data-level</div>
  <div class="text-yellow-400">Post-proc</div>
</div>

<div class="grid grid-cols-3 gap-4 mt-6">
  <div class="bg-green-500/10 border-l-4 border-green-500 p-4 rounded-r">
    <div class="font-bold text-green-400 mb-2">Data-level</div>
    <div class="text-sm space-y-1">
      <div><b>Cleaning</b> — impute missing values, handle outliers, encode categoricals</div>
      <div><b>Features</b> — generate interactions, polynomial terms, binning, text vectorization</div>
      <div><b>Evaluation</b> — cross-validation strategy, stratification, holdout design</div>
    </div>
  </div>
  <div class="bg-purple-500/10 border-l-4 border-purple-500 p-4 rounded-r">
    <div class="font-bold text-purple-400 mb-2">Model-level (CASH)</div>
    <div class="text-sm space-y-1">
      <div><b>Selection</b> — which algorithm family? Linear, tree-based, neural, SVM?</div>
      <div><b>HPO</b> — Bayesian optimization, multi-fidelity (Hyperband), early stopping</div>
      <div><b>Joint search</b> — algorithm + hyperparameters optimized together</div>
    </div>
  </div>
  <div class="bg-yellow-500/10 border-l-4 border-yellow-500 p-4 rounded-r">
    <div class="font-bold text-yellow-400 mb-2">Post-processing</div>
    <div class="text-sm space-y-1">
      <div><b>Ensemble</b> — stacking, blending, weighted averaging of diverse models</div>
      <div><b>Calibration</b> — adjust predicted probabilities to match true frequencies</div>
      <div><b>Selection</b> — pick final model balancing accuracy, latency, and size</div>
    </div>
  </div>
</div>

<!-- Presenter notes: The full pipeline. Most AutoML frameworks handle some or all of these stages. The key insight: each stage has its own search space, and they interact — so jointly optimizing is crucial. -->

---

# Key AutoML Concepts

<div class="grid grid-cols-2 gap-4 pt-2">
  <div class="bg-green-500/10 border-l-4 border-green-500 p-4 rounded-r">
    <div class="font-bold text-green-400">Meta-Learning</div>
    <div class="text-sm mt-1">Learn from previous tasks to <b>warm-start</b> the search. "Datasets similar to yours worked best with XGBoost + these hyperparameters."</div>
    <div class="text-xs text-gray-500 mt-2">Used by: Auto-sklearn (meta-features), AutoGluon (learned defaults)</div>
  </div>
  <div class="bg-green-500/10 border-l-4 border-green-500 p-4 rounded-r">
    <div class="font-bold text-green-400">Multi-Fidelity Optimization</div>
    <div class="text-sm mt-1">Evaluate cheap approximations first (fewer epochs, data subsets), then allocate more budget to promising configs. Avoids wasting compute on poor candidates.</div>
    <div class="text-xs text-gray-500 mt-2">Used by: FLAML (cost-frugal search), H2O AutoML (early stopping)</div>
  </div>
  <div class="bg-green-500/10 border-l-4 border-green-500 p-4 rounded-r">
    <div class="font-bold text-green-400">Ensemble Methods</div>
    <div class="text-sm mt-1">Combine diverse models to improve robustness. Stacking, blending, weighted averaging — often the key to winning competitions.</div>
    <div class="text-xs text-gray-500 mt-2">Used by: AutoGluon (multi-layer stacking), H2O AutoML (stacked ensembles), Auto-sklearn (ensemble selection)</div>
  </div>
  <div class="bg-green-500/10 border-l-4 border-green-500 p-4 rounded-r">
    <div class="font-bold text-green-400">Neural Architecture Search</div>
    <div class="text-sm mt-1">Automate the design of neural network architectures. Searches over layer types, connections, and sizes to find optimal structures.</div>
    <div class="text-xs text-gray-500 mt-2">Used by: AutoGluon (TabularNN), AutoKeras (Keras-based NAS), TPOT (pipeline structure search)</div>
  </div>
</div>

<!-- Presenter notes: Four key techniques. Meta-learning uses past experience. Multi-fidelity avoids wasting compute on bad configs. Ensembles combine models. NAS automates architecture design. -->
