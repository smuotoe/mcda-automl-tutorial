---
layout: image-right
image: /images/07-future.png
backgroundSize: cover
backgroundPosition: center
class: flex flex-col justify-center
---

# Future Directions

Where AutoML is headed.

<div class="mt-6 text-sm opacity-70">
Foundation models for tabular data, LLM-driven pipelines, and Green AutoML.
</div>

<!-- Presenter notes: AutoML is evolving rapidly. Let's look at four key trends shaping the future. -->

---

# The Future of AutoML

<div class="grid grid-cols-2 gap-4 pt-2">
  <div class="bg-cyan-500/10 border-l-4 border-cyan-500 p-4 rounded-r">
    <div class="font-bold text-cyan-400">TabPFN: Foundation Models for Tabular</div>
    <div class="text-sm mt-2">
      Prior-data fitted networks that perform Bayesian inference <b>in a single forward pass</b>. No training needed — just feed data and get predictions.
    </div>
    <div class="text-xs text-gray-500 mt-2">Hollmann et al. (2023) — Competitive with tuned GBDTs on small datasets</div>
  </div>
  <div class="bg-cyan-500/10 border-l-4 border-cyan-500 p-4 rounded-r">
    <div class="font-bold text-cyan-400">LLM-Driven AutoML</div>
    <div class="text-sm mt-2">
      Using LLMs to <b>generate ML pipelines</b> from natural language descriptions. "Build a churn predictor using this CSV" → full pipeline.
    </div>
    <div class="text-xs text-gray-500 mt-2">MLZero (Kaggle), CAAFE (LLM feature engineering), DS-Agent</div>
  </div>
  <div class="bg-cyan-500/10 border-l-4 border-cyan-500 p-4 rounded-r">
    <div class="font-bold text-cyan-400">Green AutoML</div>
    <div class="text-sm mt-2">
      Optimizing for <b>carbon footprint</b> alongside accuracy. Multi-objective search balancing performance, latency, energy, and CO₂.
    </div>
    <div class="text-xs text-gray-500 mt-2">Growing concern: one AutoML run can emit as much CO₂ as a transatlantic flight</div>
  </div>
  <div class="bg-cyan-500/10 border-l-4 border-cyan-500 p-4 rounded-r">
    <div class="font-bold text-cyan-400">AutoML + MLOps</div>
    <div class="text-sm mt-2">
      Closing the loop: AutoML for <b>continuous retraining</b>, drift detection, and automated model updates in production.
    </div>
    <div class="text-xs text-gray-500 mt-2">Integration with feature stores, model registries, and monitoring tools</div>
  </div>
</div>

<!-- Presenter notes: Four exciting trends. TabPFN is wild — zero training, just inference. LLMs are starting to generate pipelines. Green AutoML adds sustainability as an objective. And the AutoML-MLOps convergence is about fully automated production pipelines. -->
