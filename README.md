# AutoML Tutorial

**MCDA 5511: Current Practices in Computing and Data Science**

A tutorial on AutoML covering FLAML, AutoGluon, framework comparison, and best practices for automating ML pipelines.

## Setup

```bash
git clone https://github.com/smuotoe/mcda-automl-tutorial.git
cd mcda-automl-tutorial
uv sync
```

### Slides

View the presentation at [smuotoe.github.io/mcda-automl-tutorial](https://smuotoe.github.io/mcda-automl-tutorial/)

## Exercises

The `exercises/` folder contains hands-on practice materials:

| File | Description |
|------|-------------|
| `automl-exercises.ipynb` | Main exercise notebook covering FLAML and AutoGluon |
| `automl-bonus-exercises.ipynb` | Advanced exercises (custom metrics, regression, MLflow) |

### Exercise Topics

1. **FLAML Basics** - Baseline vs FLAML, explore best config and feature importances
2. **AutoGluon Basics** - TabularPredictor, leaderboard, feature importance
3. **Budget & Configuration** - Time budget sweeps, custom search spaces, AutoGluon presets
4. **Head-to-Head** - FLAML vs AutoGluon on the same dataset with the same budget

To run the exercises:

```bash
uv run jupyter lab exercises/
```

## Project Structure

```
├── slides/           # Slidev presentation
├── exercises/        # Hands-on Jupyter notebooks
├── pyproject.toml
└── README.md
```
