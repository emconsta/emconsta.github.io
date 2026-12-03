---
layout: default
title: Time integration
description: Time integration for stiff and multiscale dynamics, multirate methods, and global error estimation.
---

# Time integration

I develop time integrators for systems in which fast and slow processes interact. Implicit–explicit (IMEX) schemes treat stiff terms implicitly while advancing other terms explicitly. Multirate methods allow different components of the same system to advance at different time steps.

For long simulations, I also develop global error estimators to track how much time-discretization error has accumulated by the time a prediction is needed. This work includes general linear methods and implementations in PETSc and DESolve.

<div class="project-overview">
  <p class="project-overview__lead">Software and project links for this research area.</p>
  <div class="project-overview__meta">
    <a class="pill pill--primary" href="https://emconsta.github.io/desolve">DESolve website</a>
    <a class="pill" href="https://github.com/emconsta/desolve">DESolve GitHub</a>
    <a class="pill" href="https://petsc.org/release/">PETSc</a>
    <a class="pill" href="{{ '/pages/project-time-integration' | relative_url }}">Time integration project</a>
  </div>
</div>

## Selected journal publications

{% include publications.html type="journal" tag="time-stepping" %}

## Proceedings / presentations

{% include publications.html type="proceedings" tag="time-stepping" %}

## Technical reports

{% include publications.html type="report" tag="time-stepping" %}
