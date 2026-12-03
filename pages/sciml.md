---
layout: default
title: AI and scientific machine learning
description: Artificial intelligence (AI) and scientific machine learning (SciML) for modeling, simulation, and inference.
---

# AI and scientific machine learning {#scientific-machine-learning}

I study how the structure of a learning problem affects how much data a neural network needs. In scientific simulations, I use the governing equations to decide where a learned correction should enter a solver and train it by differentiating through the simulation. For inverse problems, I develop generative models with separate latent variables for known physical drivers and for the variability those drivers leave unexplained.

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

The AAAI-27 paper asks when network depth makes a compositional function easier to learn. For a family of functions built by repeatedly composing a simple map, the sample requirement grows exponentially with depth for neural tangent kernel regression and only polynomially for the network class studied.

The AIAA SciTech 2027 paper addresses a practical problem in flow simulation. A small error in vortex-shedding frequency causes a simulated wake to drift out of phase over many cycles. A language model proposes solver settings, and flow diagnostics from a short high-order run guide corrections to the low-order simulation.

{% include publications.html type="proceedings" tags="sciml,ai" %}

## Technical reports

{% include publications.html type="report" tags="sciml,ai" %}
