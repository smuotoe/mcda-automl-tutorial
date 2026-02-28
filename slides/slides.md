---
theme: default
title: "AutoML: Automating Machine Learning Pipelines"
info: |
  ## MCDA 5511: AutoML
  Automating Machine Learning Pipelines
author: Somto Muotoe
keywords: automl,flaml,autogluon,machine-learning,hyperparameter-optimization
drawings:
  persist: false
transition: slide-left
mdc: true
layout: cover
background: /images/00-title.png
class: text-center
---

<style scoped>
h1 {
  text-shadow: 2px 2px 8px rgba(0, 0, 0, 0.8), 0 0 20px rgba(0, 0, 0, 0.6);
}
@media print {
  h1 {
    text-shadow: 2px 2px 6px rgba(0, 0, 0, 0.9) !important;
  }
}
</style>

<div class="absolute inset-0 bg-black/60"></div>

<div class="relative z-10">

<div class="text-xs uppercase tracking-[0.3em] opacity-70 mb-4">MCDA 5511 TUTORIAL</div>

<h1 class="!text-5xl font-bold tracking-tight !leading-tight text-white">AutoML</h1>

<p class="text-xl opacity-90 mt-4 text-white">Automating Machine Learning Pipelines</p>

<div class="mt-10 space-y-2">
  <div class="text-lg font-medium text-white">Somto Muotoe</div>
  <div class="text-base opacity-80 text-white">{{ new Date().toLocaleDateString('en-US', { month: 'long', year: 'numeric' }) }}</div>
</div>

</div>

<!-- Presenter notes: Welcome everyone. Today we're going beyond hyperparameter optimization into the full AutoML landscape — automating not just tuning, but the entire ML pipeline. -->

---

# Learning Objectives

<div class="grid grid-cols-2 gap-6 pt-4">
  <div class="bg-blue-500/10 border-l-4 border-blue-500 p-4 rounded-r">
    <div class="font-bold text-blue-400 mb-2">1. Understand</div>
    <div class="text-sm">What AutoML automates beyond Hyperparameter Optimization (HPO) and the Combined Algorithm Selection & Hyperparameter optimization (CASH) problem</div>
  </div>
  <div class="bg-green-500/10 border-l-4 border-green-500 p-4 rounded-r">
    <div class="font-bold text-green-400 mb-2">2. Compare</div>
    <div class="text-sm">Major AutoML frameworks — their architectures, strengths, and trade-offs</div>
  </div>
  <div class="bg-orange-500/10 border-l-4 border-orange-500 p-4 rounded-r">
    <div class="font-bold text-orange-400 mb-2">3. Apply</div>
    <div class="text-sm">AutoGluon and FLAML to real tabular ML tasks with practical code</div>
  </div>
  <div class="bg-purple-500/10 border-l-4 border-purple-500 p-4 rounded-r">
    <div class="font-bold text-purple-400 mb-2">4. Evaluate</div>
    <div class="text-sm">When to use AutoML in production, and best practices for reliable deployment</div>
  </div>
</div>

<!-- Presenter notes: Four clear outcomes. By the end of today you should be able to explain AutoML, compare frameworks, write working code with AutoGluon and FLAML, and know when/how to deploy these in practice. -->

---
src: ./sections/01-recap-hpo.md
---

---
src: ./sections/02-what-is-automl.md
---

---
src: ./sections/03-framework-survey.md
---

---
src: ./sections/04-autogluon.md
---

---
src: ./sections/05-flaml.md
---

---
src: ./sections/06-best-practices.md
---

---
src: ./sections/07-future.md
---

---
src: ./sections/08-summary.md
---

---
layout: image-right
image: /images/09-closing.png
backgroundSize: cover
class: flex flex-col justify-center
---

# What We Covered

<div class="space-y-4 mt-6">

<div class="flex items-start gap-3">
  <span class="text-green-400 font-bold text-lg shrink-0">1.</span>
  <div>
    <span class="font-semibold text-green-400">AutoML Fundamentals</span>
    <span class="text-sm opacity-70"> — what it automates, the CASH problem, and key techniques</span>
  </div>
</div>

<div class="flex items-start gap-3">
  <span class="text-purple-400 font-bold text-lg shrink-0">2.</span>
  <div>
    <span class="font-semibold text-purple-400">AutoGluon</span>
    <span class="text-sm opacity-70"> — multi-layer stacking for maximum accuracy on tabular data</span>
  </div>
</div>

<div class="flex items-start gap-3">
  <span class="text-red-400 font-bold text-lg shrink-0">3.</span>
  <div>
    <span class="font-semibold text-red-400">FLAML</span>
    <span class="text-sm opacity-70"> — cost-frugal optimization, budget-aware search, production-ready</span>
  </div>
</div>

<div class="flex items-start gap-3">
  <span class="text-yellow-400 font-bold text-lg shrink-0">4.</span>
  <div>
    <span class="font-semibold text-yellow-400">Best Practices</span>
    <span class="text-sm opacity-70"> — proper evaluation, common pitfalls, and framework selection</span>
  </div>
</div>

</div>

<div class="mt-8 p-3 border rounded border-yellow-500/30 bg-yellow-500/5">
  <p class="text-sm font-medium">Before class: Try the exercises in the notebook.</p>
</div>

<div class="mt-6 text-xs opacity-50">
somto.muotoe@smu.ca
</div>

<!--
Presenter notes: Thank you everyone. Next week we'll cover feature engineering and selection — the part AutoML handles automatically but that you still need to understand.
-->
