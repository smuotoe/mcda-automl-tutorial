---
layout: image-right
image: /images/03-framework-survey.png
backgroundSize: cover
backgroundPosition: center
class: flex flex-col justify-center
---

# Framework Survey

The AutoML landscape in 2026.

<div class="mt-6 text-sm opacity-70">
Comparing the major open-source and cloud AutoML frameworks.
</div>

<!-- Presenter notes: Let's survey the AutoML landscape. There are many frameworks — we'll compare the major ones, then deep-dive into AutoGluon and FLAML. -->

---

# Major AutoML Frameworks

<div class="text-sm">

| Framework | Approach | Tasks | License | Status | Key Strength |
|-----------|----------|-------|---------|--------|-------------|
| **AutoGluon** | Multi-layer stacking | Tab, Text, Image, TS | Apache 2.0 | Active | Best accuracy, Kaggle SOTA |
| **FLAML** | Cost-frugal search | Tab, NLP, TS | MIT | Active | Fast, budget-aware |
| **PyCaret** | Wrapper library | Tab, NLP, TS | MIT | Active | Ease of use |
| **H2O AutoML** | Stacking + grid search | Tab | Apache 2.0 | Active | Enterprise, Java backend |
| **TPOT** | Genetic programming | Tab only | LGPL | Slow dev | Interpretable pipelines |
| **Auto-sklearn** | Bayesian + meta-learning | Tab only | BSD | Maintenance | Strong theory |

</div>

<div class="mt-4 text-xs opacity-70">
Tab = Tabular, TS = Time Series. Status as of early 2026.
</div>

<!-- Presenter notes: Here's the landscape. AutoGluon leads in accuracy, FLAML in efficiency. Auto-sklearn was pioneering but is now in maintenance mode. H2O is strong in enterprise. TPOT uses genetic programming which is unique. PyCaret is great for quick prototyping. -->

---

# More Options

<div class="grid grid-cols-2 gap-6 pt-2">
  <div>
    <div class="text-orange-400 font-bold mb-3">Open Source</div>
    <div class="space-y-2 text-sm">
      <div class="bg-orange-500/10 p-2 rounded"><a href="https://github.com/mljar/mljar-supervised" class="text-orange-300 font-bold no-underline">MLJAR</a> — Explains models as it goes, Markdown reports</div>
      <div class="bg-orange-500/10 p-2 rounded"><a href="https://ludwig.ai" class="text-orange-300 font-bold no-underline">Ludwig</a> — Uber's declarative ML, YAML config</div>
      <div class="bg-orange-500/10 p-2 rounded"><a href="https://autokeras.com" class="text-orange-300 font-bold no-underline">AutoKeras</a> — Neural architecture search for Keras</div>
      <div class="bg-orange-500/10 p-2 rounded"><a href="https://github.com/sberbank-ai-lab/LightAutoML" class="text-orange-300 font-bold no-underline">LightAutoML</a> — Sber's framework, strong on tabular</div>
    </div>
  </div>
  <div>
    <div class="text-orange-400 font-bold mb-3">Cloud / Managed</div>
    <div class="space-y-2 text-sm">
      <div class="bg-orange-500/10 p-2 rounded"><a href="https://cloud.google.com/vertex-ai/docs/tabular-data/tabular-workflows/overview" class="text-orange-300 font-bold no-underline">Google Vertex AI</a> — AutoML Tables, Vision, NLP</div>
      <div class="bg-orange-500/10 p-2 rounded"><a href="https://learn.microsoft.com/en-us/azure/machine-learning/concept-automated-ml" class="text-orange-300 font-bold no-underline">Azure AutoML</a> — Integrated with ML Studio</div>
      <div class="bg-orange-500/10 p-2 rounded"><a href="https://docs.aws.amazon.com/sagemaker/latest/dg/autopilot-automate-model-development.html" class="text-orange-300 font-bold no-underline">AWS SageMaker Autopilot</a> — Full pipeline generation</div>
      <div class="bg-orange-500/10 p-2 rounded"><a href="https://www.datarobot.com" class="text-orange-300 font-bold no-underline">DataRobot</a> — Enterprise-focused, compliance features</div>
    </div>
  </div>
</div>

<div class="mt-6 bg-orange-500/10 border-l-4 border-orange-500 p-4 rounded-r text-center">
  <b>Today's deep-dives:</b> <span class="text-purple-400">AutoGluon</span> (best accuracy) and <span class="text-red-400">FLAML</span> (best efficiency)
</div>

<!-- Presenter notes: There are many more options. The cloud providers all have AutoML products. We're focusing on open-source tools you can run locally — specifically AutoGluon for when you want maximum accuracy, and FLAML for when you need efficiency. -->
