---
hide:
  - navigation
  - toc
---

[← Selected work](../index.md#selected-work)

<div class="eyebrow">03 / EXPLORATORY DATA ANALYSIS</div>

# Survey Analytics

**Interactive exploration of survey responses and demographic patterns.**

![Survey Analytics](../images/survey-analytics.png){ .case-cover }

## Overview

An interactive dashboard for exploring survey responses, demographic characteristics, personal interests and learning preferences.

<div class="case-metrics">
  <div><strong>140</strong><span>Respondents</span></div>
  <div><strong>28</strong><span>Variables</span></div>
</div>

## Application

The dashboard supports:

- Filtering by age group and education level.
- Dynamic visualisation of response distributions.
- Comparison of two user-selected variables.
- Presentation of results as counts or percentages.
- Export of filtered data to CSV.

![Survey Analytics dashboard](../images/survey-analytics-app.png)

## Analytical approach

Survey data is filtered and aggregated using Pandas. Interactive charts are generated with Plotly.

Percentage distributions are calculated within each category of the first selected variable, allowing comparisons between groups of different sizes.

## System architecture

<div class="architecture">
  <div class="architecture-node">Survey dataset · CSV</div>
  <div class="architecture-arrow">↓</div>
  <div class="architecture-node">Pandas · Filtering & aggregation</div>
  <div class="architecture-arrow">↓</div>
  <div class="architecture-node">Plotly · Interactive visualisations</div>
  <div class="architecture-arrow">↓</div>
  <div class="architecture-node">Streamlit dashboard</div>
</div>

## Technology stack

<div class="tech-stack">
  <span>Python</span>
  <span>Pandas</span>
  <span>Plotly</span>
  <span>Streamlit</span>
</div>

## Limitations

The analysis is descriptive and limited to the surveyed population. It does not establish causal relationships.

## Project context

Developed as part of a Data Science and AI training programme, with AI-assisted implementation.

The application currently runs locally.