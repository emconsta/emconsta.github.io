---
layout: default
title: AI and scientific machine learning
description: Artificial intelligence (AI) and scientific machine learning (SciML) for modeling, simulation, and inference.
---

# AI and scientific machine learning {#scientific-machine-learning}

My research in artificial intelligence (AI) and scientific machine learning (SciML) connects learning theory with the design of numerical solvers. I use differentiable simulation to train surrogate and reduced-order models that incorporate physical structure, and I study how those models can support inference and uncertainty quantification.

## Featured projects

<div class="project-callout">
  <h3>Hybrid ML-PDE for accelerated simulation</h3>
  <p>A project on differentiable weak-form and source-term corrections for PDE solvers, integrating finite element/DG structure with trainable operators.</p>
  <p><a href="{{ '/pages/project-hybrid-ml-pde' | relative_url }}">View project details</a></p>
</div>

<div class="project-callout">
  <h3>Disentangled latent spaces for scientific modeling</h3>
  <p>A project on auxiliary-guided latent representations for interpretable generative modeling, dark-matter structure analysis, and deep priors for Bayesian inverse problems.</p>
  <p><a href="{{ '/pages/project-disentangling' | relative_url }}">View project details</a></p>
</div>

## Selected journal publications

{% include publications.html type="journal" tags="sciml,ai" %}

## Proceedings / presentations

The AAAI-27 paper identifies compositional functions for which the sample requirements of neural tangent kernel regression grow exponentially with depth while those of the corresponding neural network class grow polynomially. The AIAA SciTech 2027 paper uses a language model to propose solver settings and flow diagnostics to evaluate them, reducing phase drift in simulations of periodic wakes.

{% include publications.html type="proceedings" tags="sciml,ai" %}

## Technical reports

{% include publications.html type="report" tags="sciml,ai" %}
