---
hide:
  - navigation
  - toc
---

[← Selected work](../index.md#selected-work)

<div class="eyebrow">01 / MACHINE LEARNING & APPLIED AI</div>

# Half Marathon Predictor

**Finish-time prediction using machine learning and natural language input.**

![Half Marathon Predictor](../images/half-marathon.png){ .case-cover }

[Live application ↗](https://whale-app-gy2xq.ondigitalocean.app)

## Overview

A web application that estimates half marathon finish time and average pace using a runner's age and 5 km performance. An optional OpenAI integration extracts input data from natural language.

## Data and methodology

The dataset consists of race results from the 2023 and 2024 Wrocław Half Marathon.

<div class="case-metrics">
  <div><strong>17,905</strong><span>Valid race records</span></div>
  <div><strong>5.71 min</strong><span>Test MAE</span></div>
  <div><strong>7.42 min</strong><span>Test RMSE</span></div>
</div>

The 2023 dataset was used for training and model selection. The 2024 dataset was reserved for testing.

Eight model and feature configurations were evaluated using five-fold cross-validation. The selected model, HistGradientBoostingRegressor, uses age and 5 km split time as predictors.

## Model performance

| Model | MAE (min) | RMSE (min) |
|---|---:|---:|
| Constant-pace baseline | 5.87 | 8.45 |
| Gradient boosting | 5.71 | 7.42 |

The selected model achieved a modest improvement in MAE and a larger reduction in RMSE compared with the constant-pace baseline.

## System architecture

<div class="architecture">
  <div class="architecture-node">DigitalOcean Spaces · Race data</div>
  <div class="architecture-arrow">↓</div>
  <div class="architecture-node">Data preprocessing & model training</div>
  <div class="architecture-arrow">↓</div>
  <div class="architecture-node">Versioned model artifact · Spaces</div>
  <div class="architecture-arrow">↓</div>
  <div class="architecture-node">Streamlit · DigitalOcean App Platform</div>
</div>

## Application

The interface supports manual data entry and optional AI-assisted input extraction. Manual predictions do not require an OpenAI API key.

![Application interface and example prediction](../images/half-marathon-app.png)

## Technology stack

<div class="tech-stack">
  <span>Python</span>
  <span>Pandas</span>
  <span>Scikit-learn</span>
  <span>Streamlit</span>
  <span>OpenAI API</span>
  <span>DigitalOcean</span>
  <span>Langfuse</span>
  <span>GitHub</span>
</div>

## Limitations

The model was trained on 5 km splits recorded during half marathons. Predictions based on standalone 5 km race results have not been validated.

Sex is collected by the interface but is not used by the selected model.

## Project context

Developed as part of a Data Science and AI training programme, with AI-assisted implementation.

[Live application ↗](https://whale-app-gy2xq.ondigitalocean.app)