---
layout: default
title: Research
description: Research
---

# Research

My research brings artificial intelligence (AI) and scientific machine learning (SciML) to modeling and inference in complex dynamical systems. I study which structures neural networks can learn efficiently, how to incorporate learned corrections into physical simulations, and how an AI agent can use feedback from a solver to improve its predictions.

Two questions guide my work in scientific computing. How accurately can we simulate a system whose dynamics span many scales? What can we infer about that system from incomplete observations? I develop time integrators, adaptive discretizations, and statistical methods to address these questions. Applications include assessing power-grid reliability and inferring quark distributions from scattering data.

See the [Group page]({{ '/pages/group' | relative_url }}) for my current and former group members.

## Research areas

<div class="cards cards--research">
  <a class="card" href="{{ '/pages/sciml' | relative_url }}">
    <h3 class="card__title">AI and scientific machine learning</h3>
    <p class="card__desc">Study how neural networks learn compositional structure and use learned corrections and AI agents to improve simulations.</p>
    <p class="card__meta">Selected papers and background →</p>
  </a>
  <a class="card" href="{{ '/pages/data-assimilation' | relative_url }}">
    <h3 class="card__title">Uncertainty quantification &amp; data assimilation</h3>
    <p class="card__desc">Infer states and parameters from observations, quantify forecast uncertainty, and identify the most informative measurements.</p>
    <p class="card__meta">Selected papers and background →</p>
  </a>
  <a class="card" href="{{ '/pages/time-stepping' | relative_url }}">
    <h3 class="card__title">Time integration</h3>
    <p class="card__desc">Integrate fast and slow dynamics efficiently and estimate how much numerical error accumulates over a simulation.</p>
    <p class="card__meta">Selected papers and background →</p>
  </a>
  <a class="card" href="{{ '/pages/amr' | relative_url }}">
    <h3 class="card__title">Numerical PDEs and adaptive mesh refinement</h3>
    <p class="card__desc">Resolve local flow features with adaptive meshes and improve coarse-grid accuracy with learned corrections.</p>
    <p class="card__meta">Selected papers and background →</p>
  </a>
</div>

## Featured projects {#project-pages}

<div class="cards cards--projects">
  <a class="card project-card" href="{{ '/pages/project-power-grid' | relative_url }}">
    <h3 class="card__title">Power Grid and Uncertainty Quantification</h3>
    <p class="card__desc">How much additional load can a grid carry under uncertain weather and operating conditions? This work combines probabilistic forecasts, dynamic simulation, and data-driven estimates of operating margins.</p>
  </a>
  <a class="card project-card" href="{{ '/pages/project-hybrid-ml-pde' | relative_url }}">
    <h3 class="card__title">Hybrid ML-PDE for accelerated simulation</h3>
    <p class="card__desc">Can a coarse mesh capture the evolution of a turbulent flow? This work trains corrections inside the numerical solver and tests their accuracy and stability over time.</p>
  </a>
</div>

[View all projects]({{ '/pages/projects' | relative_url }})

## Software

- DESolve (time integration package): <https://emconsta.github.io/desolve> | GitHub: <https://github.com/emconsta/desolve>
- PETSc time stepping: <https://petsc.org/release/>
- DAPack (data assimilation package): <https://bitbucket.org/emconsta/dapack>
- DeepGenPrior (disentangled deep priors for Bayesian inverse problems; lead developer): <https://github.com/emconsta/DeepGenPrior>
- UQGrid (power grid dynamics; contributor): <https://github.com/dmaldona/uqgrid>

## Publications

See the [Publications page]({{ '/pages/publications' | relative_url }}) for a full list.
