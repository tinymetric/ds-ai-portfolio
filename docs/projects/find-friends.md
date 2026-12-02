---
hide:
  - navigation
  - toc
---

[← Selected work](../index.md#selected-work)

<div class="eyebrow">02 / UNSUPERVISED MACHINE LEARNING</div>

# Find Friends

**User profiling through clustering and interactive data visualisation.**

![Find Friends](../images/find-friends.png){ .case-cover }

[Live application ↗](https://tinymetric-find-friends.streamlit.app)

## Overview

A web application that assigns users to groups based on demographic characteristics and personal preferences, using a pre-trained clustering model.

## Application

Users provide five input variables:

- Age group
- Education level
- Preferred animals
- Preferred places
- Sex

The application returns a cluster assignment, a group description, the number of group members and visualisations of their characteristics.

![Find Friends application interface](../images/find-friends-app.png)

## System architecture

<div class="architecture">
  <div class="architecture-node">User input · Streamlit</div>
  <div class="architecture-arrow">↓</div>
  <div class="architecture-node">Pre-trained PyCaret clustering pipeline</div>
  <div class="architecture-arrow">↓</div>
  <div class="architecture-node">Cluster assignment & group profile</div>
  <div class="architecture-arrow">↓</div>
  <div class="architecture-node">Interactive Plotly visualisations</div>
</div>

## Technology stack

<div class="tech-stack">
  <span>Python</span>
  <span>Pandas</span>
  <span>PyCaret</span>
  <span>Plotly</span>
  <span>Streamlit</span>
  <span>GitHub</span>
  <span>Streamlit Community Cloud</span>
</div>

## Limitations

Cluster membership indicates similarity within the survey dataset rather than interpersonal compatibility.

Chart updates following changes to user input require further testing.

## Project context

Based on an existing course application and a pre-trained clustering pipeline. My contribution focused on environment configuration, dependency management, cloud deployment and functional testing.

[Live application ↗](https://tinymetric-find-friends.streamlit.app) · [Source code ↗](https://github.com/tinymetric/find-friends-app)