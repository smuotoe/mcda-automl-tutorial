---
layout: image-right
image: /images/06-best-practices.png
backgroundSize: cover
backgroundPosition: center
class: flex flex-col justify-center
---

# Best Practices

Reliable AutoML in production.

<div class="mt-6 text-sm opacity-70">
Proper evaluation, common pitfalls, and choosing the right framework.
</div>

<!-- Presenter notes: AutoML is powerful but easy to misuse. Let's cover the most important best practices for reliable results. -->

---

# Proper Evaluation Strategy

<div class="text-sm text-gray-400 mb-2 text-center">Split FIRST, then AutoML. Never the other way around.</div>

```mermaid {theme: 'dark', scale: 0.8}
graph LR
    A["Full Dataset"] --> B["Split FIRST"]
    B --> C["Train Set<br/>(70%)"]
    B --> D["Validation Set<br/>(15%)"]
    B --> E["Test Set<br/>(15%)"]
    C --> F["AutoML .fit()<br/>(internal CV)"]
    F --> G["Select best<br/>on Validation"]
    G --> H["Final report<br/>on Test"]
    style A fill:#374151,stroke:#6b7280,color:#fff
    style B fill:#b45309,stroke:#fbbf24,color:#fff
    style C fill:#065f46,stroke:#34d399,color:#fff
    style D fill:#7c3aed,stroke:#a78bfa,color:#fff
    style E fill:#dc2626,stroke:#f87171,color:#fff
    style F fill:#065f46,stroke:#34d399,color:#fff
    style G fill:#7c3aed,stroke:#a78bfa,color:#fff
    style H fill:#dc2626,stroke:#f87171,color:#fff
```

<div class="grid grid-cols-3 gap-3 mt-4 text-sm">
  <div class="bg-green-500/10 border-l-4 border-green-500 p-3 rounded-r">
    <b class="text-green-400">Train</b><br/>AutoML sees this data. Internal cross-validation happens here.
  </div>
  <div class="bg-purple-500/10 border-l-4 border-purple-500 p-3 rounded-r">
    <b class="text-purple-400">Validation</b><br/>Select between AutoML runs/configs. Safe to use for decisions.
  </div>
  <div class="bg-red-500/10 border-l-4 border-red-500 p-3 rounded-r">
    <b class="text-red-400">Test</b><br/>Touch ONCE at the very end. Report this number to stakeholders.
  </div>
</div>

<!-- Presenter notes: This is the single most important slide. Split your data BEFORE any AutoML. The test set is sacred — touch it once at the end. AutoML does internal cross-validation on the training set. Use validation to compare runs. -->

---

# Common Pitfalls

<div class="grid grid-cols-2 gap-4 pt-2">
  <div class="bg-red-500/10 border-l-4 border-red-500 p-4 rounded-r">
    <div class="font-bold text-red-400">Data Leakage</div>
    <div class="text-sm mt-1">
      Preprocessing (scaling, imputation) fit on full data before splitting. Target encoding leaking future info. <b>Fix:</b> Pipeline everything, split first.
    </div>
  </div>
  <div class="bg-red-500/10 border-l-4 border-red-500 p-4 rounded-r">
    <div class="font-bold text-red-400">Overfitting to Validation</div>
    <div class="text-sm mt-1">
      Running AutoML 50 times and picking the best validation score. You're now overfitting to validation. <b>Fix:</b> Limit runs, use nested CV.
    </div>
  </div>
  <div class="bg-red-500/10 border-l-4 border-red-500 p-4 rounded-r">
    <div class="font-bold text-red-400">Ignoring Compute Costs</div>
    <div class="text-sm mt-1">
      AutoGluon best_quality on a 100GB dataset with 1-hour limit. <b>Fix:</b> Start with quick presets, estimate cost, then scale up.
    </div>
  </div>
  <div class="bg-red-500/10 border-l-4 border-red-500 p-4 rounded-r">
    <div class="font-bold text-red-400">Black Box Trust</div>
    <div class="text-sm mt-1">
      Deploying a 50-model stack ensemble you can't explain. <b>Fix:</b> Check feature importance, use SHAP, understand what was selected.
    </div>
  </div>
</div>

<div class="mt-4 bg-yellow-500/10 border-l-4 border-yellow-500 p-3 rounded-r text-sm">
<b>Rule of thumb:</b> Before deploying, know which model was selected, which features drive predictions (SHAP, feature importance), and whether the behavior aligns with domain expectations. This applies to all ML — AutoML just makes it easier to skip these checks.
</div>

<!-- Presenter notes: Four common pitfalls. Data leakage is the most dangerous — always pipeline your preprocessing. Overfitting to validation happens when you re-run AutoML too many times. The black box concern isn't unique to AutoML — any complex model needs post-hoc explainability. The difference is AutoML makes it tempting to skip that step because it "just works." -->

---

# Which Framework Should I Use?

```mermaid {theme: 'dark', scale: 0.9}
graph LR
    A["Primary goal?"] --> B["Max accuracy"]
    A --> C["Speed / efficiency"]
    A --> D["Quick prototyping"]
    B --> E{"Compute?"}
    E -->|High| H["<b>AutoGluon</b><br/>best_quality"]
    E -->|Limited| I["<b>AutoGluon</b><br/>good_quality"]
    C --> M["<b>FLAML</b><br/>budget-aware search"]
    D --> O["<b>PyCaret</b><br/>compare_models()"]
    D --> P["<b>FLAML</b><br/>short time_budget"]
    style H fill:#7c3aed,stroke:#a78bfa,color:#fff
    style I fill:#7c3aed,stroke:#a78bfa,color:#fff
    style M fill:#dc2626,stroke:#f87171,color:#fff
    style O fill:#22c55e,stroke:#16a34a,color:#fff
    style P fill:#dc2626,stroke:#f87171,color:#fff
```

<!--
Presenter notes: Decision flowchart for choosing a framework. Maximum accuracy? AutoGluon. Speed and efficiency? FLAML with a custom budget. Quick prototyping? Either PyCaret for comparing many models visually, or FLAML with a short time budget for a fast baseline.
-->
