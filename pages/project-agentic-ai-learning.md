---
layout: default
title: Agentic AI and Learning
description: How network depth changes sample requirements and how an AI agent uses solver feedback to correct the timing of a simulated wake.
---

{% assign theory = site.data.publications | where: "id", "ganguli-2027-function-space-dichotomy-for-compositional-learning" | first %}
{% assign wake = site.data.publications | where: "id", "jung-2027-agentic-orchestration-of-hybrid-physics-machine-learning-solvers" | first %}

# Agentic AI and Learning

<div class="project-overview">
<p class="project-overview__lead">Repeated application of a simple function can produce a pattern with many oscillations. We study how that structure affects the number of examples needed to learn the function. In a separate study of flow past a cylinder, we use a language model to propose numerical settings between simulations. A fixed score selects among the candidates. We judge the settings using solver diagnostics, including the frequency at which the cylinder sheds vortices.</p>
</div>

<nav class="project-nav" aria-label="Agentic AI and learning sections">
  <a href="#depth">Learning by composition</a>
  <a href="#wake">Correcting a periodic wake</a>
  <a href="#lessons">Lessons learned</a>
  <a href="#funding">Funding</a>
  <a href="#references">References</a>
</nav>

## Depth and the number of training examples {#depth}

Consider a triangular function with a single peak. Applying the function to its own output gives two peaks. Applying it again gives four. A network with two rectified linear units (ReLUs) per hidden layer can represent each successive curve by adding one layer. A neural tangent kernel (NTK) describes functions through a different property. It assigns less weight to the high frequencies that resolve the narrow peaks, so learning them from noisy samples becomes increasingly difficult. [Ganguli and Constantinescu, AAAI-27](https://arxiv.org/abs/{{ theory.arxiv }})

{% include project-figure.html
   src="/assets/images/projects/agentic-ai-learning/compositional-sawtooth.webp"
   alt="Three graphs on the same interval show a triangular function with one, two, and four peaks."
   caption="Each panel applies the same function one more time. Its description grows by one layer per panel while the number of peaks doubles." %}

For this family of curves, at fixed accuracy and kernel depth, the number of samples required by the NTK regression studied on the unit circle grows at least as fast as 4<sup>L</sup>, where <em>L</em> is the number of compositions. The best sample requirement achievable over the network class grows only polynomially in <em>L</em>. The bound concerns the information in the samples. Whether gradient descent can find the weights with a given computing budget is a separate question. On the smooth, band-limited examples in the paper, kernel regression was competitive.

## Correcting the shedding frequency in a cylinder wake {#wake}

A coarse flow solver with a learned correction can reproduce the shape of a wake while shedding vortices at a slightly different frequency from the reference solution. The phase difference accumulates over successive cycles. Eventually the two simulations place a vortex at quite different positions at the same instant. [Jung, Balin, and Constantinescu, AIAA SciTech](https://arxiv.org/abs/{{ wake.arxiv }})

We run a high-order method briefly on the same mesh to estimate the shedding frequency. The coarse solver then makes two adjustments. One changes the predicted rate of shedding for the rest of the run. The other temporarily compensates for the phase lag already present. Between runs, a language model reviews the solver diagnostics and proposes settings for the next trial. Each trial follows fixed rules, and a fixed score selects the settings. The reference trajectory for the case is held out of this selection.

{% include project-figure.html
   src="/assets/images/projects/agentic-ai-learning/wake-velocity-error.webp"
   alt="Relative velocity error grows on the gray accelerated-only curve while the blue tuned curve settles near 0.04 after a brief high-order interval."
   caption="One cylinder-wake run at Reynolds number 100. The shading marks the high-order interval from simulation time 9 to 14. Gray shows the accelerated solver alone. Blue shows the subsequent error with frequency and lag corrections." %}

## Lessons learned {#lessons}

In the cylinder tests at Reynolds numbers 100, 200, and 300, each selected run used the high-order solver for 6.25% of the simulated time. At Reynolds number 100, the mean relative velocity error over the final quarter of the simulation was 0.383 for the accelerated solver alone. With the correction, the median across four tuning runs was 0.042. The comparison includes both the frequency adjustment and the choice of settings. Applying this method to a flow without a persistent shedding frequency would require a different physical diagnostic.

## Funding {#funding}

- {{ site.data.funding.pioneer }}.
- U.S. Department of Energy, Office of Science, SciDAC [FASTMath Institute](https://sites.google.com/lbl.gov/scidacfastmathinstitute/home).
- U.S. Department of Energy, Office of Science, SciDAC Nuclear Physics partnership, *Femtoscale Imaging of Nuclei using Exascale Platforms*.
- Argonne Leadership Computing Facility (ALCF) Postdoctoral Fellowship.
- Argonne National Laboratory, Laboratory Directed Research and Development (LDRD) Seed program, project 2026-0374.

## References {#references}

<ul class="pub-list">
  {% include publication.html pub=theory %}
  {% include publication.html pub=wake %}
</ul>
