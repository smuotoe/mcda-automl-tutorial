---
layout: image-right
image: /images/08-summary.png
backgroundSize: cover
backgroundPosition: center
class: flex flex-col justify-center
---

# Summary & Resources

Key takeaways and further reading.

<!--
Presenter notes: Let's wrap up with the key takeaways and resources for further learning.
-->

---

# What to Remember

<div class="grid grid-cols-2 gap-4 pt-2">
  <div class="bg-blue-500/10 border-l-4 border-blue-500 p-4 rounded-r">
    <div class="font-bold text-blue-400">AutoML ≠ Magic</div>
    <div class="text-sm mt-1">It automates model selection + HPO + ensembling. You still own problem framing, data quality, and deployment.</div>
  </div>
  <div class="bg-purple-500/10 border-l-4 border-purple-500 p-4 rounded-r">
    <div class="font-bold text-purple-400">AutoGluon = Max Accuracy</div>
    <div class="text-sm mt-1">Multi-layer stacking, Kaggle-dominant. Use when accuracy matters most and you have compute budget.</div>
  </div>
  <div class="bg-red-500/10 border-l-4 border-red-500 p-4 rounded-r">
    <div class="font-bold text-red-400">FLAML = Max Efficiency</div>
    <div class="text-sm mt-1">Cost-frugal, budget-aware, production-ready. Start cheap, escalate when justified. Great for CI/CD pipelines.</div>
  </div>
  <div class="bg-yellow-500/10 border-l-4 border-yellow-500 p-4 rounded-r">
    <div class="font-bold text-yellow-400">Split First, Always</div>
    <div class="text-sm mt-1">The #1 rule: hold out test data BEFORE AutoML. Internal CV on train, validate on holdout, report on test.</div>
  </div>
</div>

<div class="mt-4 bg-gray-800 p-4 rounded text-sm">
  <div class="font-bold text-gray-300 mb-2">Key Academic References</div>
  <div class="grid grid-cols-2 gap-x-4 gap-y-1 text-xs text-gray-400">
    <div>Feurer et al. (2015) — Auto-sklearn: Efficient AutoML</div>
    <div>Erickson et al. (2020) — AutoGluon-Tabular</div>
    <div>Wang et al. (2021) — FLAML: Cost-Frugal AutoML</div>
    <div>Aragao et al. (2025) — AutoML Benchmark (16 frameworks)</div>
    <div>Hollmann et al. (2023) — TabPFN: Prior-Fitted Networks</div>
    <div>Thornton et al. (2013) — Auto-WEKA (CASH)</div>
  </div>
</div>

<div class="mt-4 text-sm">
  <div class="font-bold text-gray-300 mb-2">Framework Links</div>
  <div class="grid grid-cols-3 gap-2 text-xs text-gray-400">
    <div><b class="text-purple-400">AutoGluon:</b> auto.gluon.ai</div>
    <div><b class="text-red-400">FLAML:</b> microsoft.github.io/FLAML</div>
    <div><b class="text-green-400">PyCaret:</b> pycaret.org</div>
  </div>
</div>

<!-- Presenter notes: Four things to remember. AutoML is a tool, not magic. AutoGluon for accuracy, FLAML for efficiency. And always split your data before running AutoML. The references are here for deeper reading. -->

---
layout: default
---

# Exercises Preview

<div class="text-sm opacity-70 mb-2">
Practice what you have learned with these hands-on exercises. Clone <a href="https://github.com/smuotoe/mcda-automl-tutorial" class="text-blue-400">smuotoe/mcda-automl-tutorial</a> and open <code>exercises/automl-exercises.ipynb</code> to get started.
</div>

<div class="grid grid-cols-2 gap-2 mt-1">

<div class="px-3 py-2 border border-red-500/30 bg-red-500/5 rounded">
<p class="font-bold text-red-400">Part 1: FLAML Basics</p>
<p class="text-sm opacity-70 mt-2">Train a baseline RandomForest, then use FLAML to beat it. Explore best estimator, config, and feature importances.</p>
<div class="mt-3 text-xs opacity-50">Dataset: Breast Cancer (sklearn)</div>
</div>

<div class="px-3 py-2 border border-purple-500/30 bg-purple-500/5 rounded">
<p class="font-bold text-purple-400">Part 2: AutoGluon Basics</p>
<p class="text-sm opacity-70 mt-2">Use AutoGluon's TabularPredictor, view the model leaderboard, and compare feature importances with FLAML.</p>
<div class="mt-3 text-xs opacity-50">Dataset: Breast Cancer (sklearn)</div>
</div>

<div class="px-3 py-2 border border-orange-500/30 bg-orange-500/5 rounded">
<p class="font-bold text-orange-400">Part 3: Budget & Configuration</p>
<p class="text-sm opacity-70 mt-2">Sweep FLAML time budgets, use custom search spaces, and compare AutoGluon presets (medium vs best quality).</p>
<div class="mt-3 text-xs opacity-50">Focus: Diminishing returns & configuration</div>
</div>

<div class="px-3 py-2 border border-blue-500/30 bg-blue-500/5 rounded">
<p class="font-bold text-blue-400">Part 4: Head-to-Head</p>
<p class="text-sm opacity-70 mt-2">Same dataset, same budget — FLAML vs AutoGluon. Compare accuracy, training time, and model complexity.</p>
<div class="mt-3 text-xs opacity-50">Goal: Framework comparison & analysis</div>
</div>

</div>

<!-- Presenter notes: These exercises give you hands-on practice with both FLAML and AutoGluon. Part 4 is the most important — it forces you to think critically about which framework fits which scenario. -->
