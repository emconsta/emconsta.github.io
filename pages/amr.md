---
layout: default
title: Numerical PDEs and adaptive mesh refinement
description: Adaptive meshes and learned coarse-grid corrections for numerical solutions of partial differential equations.
---

# Numerical PDEs and adaptive mesh refinement {#pde--amr}

I develop numerical methods for partial differential equations (PDEs) that concentrate computational effort where it matters for the solution. In atmospheric transport, for example, adaptive mesh refinement (AMR) can put smaller cells along a pollutant plume as it moves, while retaining a coarser mesh elsewhere.

<div class="project-media-standalone">
  <figure class="project-media">
    <a class="project-lightbox-link" href="{{ '/assets/images/research/runaway-electron-adaptive-mesh.webp' | relative_url }}" aria-label="View the runaway-electron mesh at full resolution">
      <img src="{{ '/assets/images/research/runaway-electron-adaptive-mesh.webp' | relative_url }}" alt="Fine mesh cells trace a narrow green band near the bottom of the plot. Much larger cells cover the uniform blue region above." />
    </a>
    <figcaption>
      <strong>Adaptive refinement in a runaway-electron simulation.</strong> Color shows the electron distribution in momentum space on a logarithmic scale. Seven levels of refinement let the solver resolve both the low-energy bulk and the narrow high-energy tail.
      <a href="https://tds-scidac.github.io/fokkerplanck/">Watch the team's animation</a> · <a href="https://doi.org/10.1016/j.jcp.2024.112954">Rudi et al. (2024)</a>
    </figcaption>
  </figure>
</div>

In fluid simulations I also study what accuracy can be recovered on a fixed coarse mesh. I use high-resolution simulations to learn corrections for finite element, discontinuous Galerkin, and spectral element discretizations, then test whether the corrected flow remains accurate and stable over time.

## Related project

<div class="project-callout">
  <h3>Hybrid ML-PDE for accelerated simulation</h3>
  <p>Examples include learning a correction in the weak form of the momentum equation and testing how well a coarse-grid solver reproduces vortex shedding.</p>
  <p><a href="{{ '/pages/project-hybrid-ml-pde' | relative_url }}">View project details</a></p>
</div>

## Selected journal publications

{% include publications.html type="journal" tag="amr" %}

## Proceedings / presentations

{% include publications.html type="proceedings" tag="amr" %}

## Technical reports

{% include publications.html type="report" tag="amr" %}
