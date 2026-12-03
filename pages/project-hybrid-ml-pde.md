---
layout: default
title: "Hybrid ML-PDE models for AI and SciML"
description: "Hybrid ML-PDE project overview"
---

# Hybrid ML-PDE models (AI and SciML)

<script>
  window.MathJax = {
    tex: {
      inlineMath: [['$', '$'], ['\\(', '\\)']],
      displayMath: [['$$', '$$'], ['\\[', '\\]']]
    },
    options: {
      skipHtmlTags: ['script', 'noscript', 'style', 'textarea', 'pre', 'code']
    }
  };
</script>
<script defer src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-chtml.js"></script>

<div class="project-overview">
  <p class="project-overview__lead">
    This project develops hybrid machine learning and PDE methods that augment coarse-grid finite element, DG, and spectral-element solvers with learnable correction operators.
    The objective is to preserve the numerical structure of scientific simulations while improving long-horizon accuracy and computational efficiency.
  </p>
  <div class="project-overview__meta">
    <span class="pill">Thrust: AI &amp; SciML</span>
    <span class="pill">Scope: Hybrid ML + PDE solvers</span>
    <span class="pill">Participants: Junoh Jung, Shinhoo Kang, Emil M Constantinescu</span>
  </div>
</div>

<nav class="project-nav" aria-label="Hybrid ML-PDE sections">
  <a href="#motivation">Motivation</a>
  <a href="#strategies">Correction strategies</a>
  <a href="#training">Training</a>
  <a href="#results">Representative results</a>
  <a href="#funding">Funding</a>
  <a href="#references">References</a>
</nav>

<div class="cards project-key-grid">
  <article class="card project-key-card">
    <p class="card__tag">Scientific question</p>
    <h3 class="card__title">How can coarse PDE solvers learn missing physics?</h3>
    <p class="card__desc">The project asks how to correct low-order DG and finite element models without discarding the discretization structure that makes them scalable and interpretable.</p>
  </article>
  <article class="card project-key-card">
    <p class="card__tag">Core idea</p>
    <h3 class="card__title">Use structured learned corrections</h3>
    <p class="card__desc">We study two correction mechanisms: expressive source-term augmentation for compressible DG models and discretization-consistent weak-form corrections for incompressible finite elements.</p>
  </article>
  <article class="card project-key-card">
    <p class="card__tag">Why it matters</p>
    <h3 class="card__title">Improve fidelity without abandoning scientific solvers</h3>
    <p class="card__desc">The goal is not just better short-horizon fit, but more stable long-time rollouts that remain compatible with existing solvers, adjoints, and conservation constraints.</p>
  </article>
</div>

## Motivation {#motivation}

High-fidelity PDE simulations are accurate but expensive. Low-order models are efficient but often miss unresolved dynamics and accumulate rollout error.  
This project studies learned correction operators trained end-to-end through differentiable simulators, with the goal of improving long-horizon fidelity while preserving the parts of the numerical method that make scientific simulation trustworthy.

## Source term and weak-form correction strategies {#strategies}

The project explores two ways to inject learnable corrections into PDE solvers. They differ in *where the correction enters* and therefore in the tradeoff between expressivity and numerical consistency.

### Source-term correction: expressive forcing for compressible Navier-Stokes (DG)

In the discontinuous Galerkin (DG) setting for the **compressible Navier-Stokes equations**, we augment the semi-discrete evolution with a learnable source term:

<p class="mathjax-display">\[ \frac{d\mathbf{u}}{dt} = \mathcal{R}(\mathbf{u}) + \mathcal{S}_{\theta}(\mathbf{u}) \]</p>

Here $\mathbf{u}$ is a state vector of conservative variables (e.g., density, momentum, total energy), $\mathcal{R}(\mathbf{u})$ is the DG discretization of the PDE operator, and $\mathcal{S}_{\theta}(\mathbf{u})$ is a neural source term trained from data (typically from filtered/projected high-fidelity trajectories).

**Advantage (expressivity).** A source term can represent a wide class of unresolved effects because it is not restricted to a specific discretization component. This is useful when the missing physics acts like an effective closure/parameterization.

**Limitation (consistency).** A naive additive source can violate discrete invariants. In particular, if the density source has nonzero mean on elements, it can act as an artificial sink/source of mass, and long-horizon rollouts may destabilize.
To improve stability, we also study **mass-conserving source constructions** that enforce an elementwise zero-mean constraint (e.g., zeroing the constant modal coefficient of the density source so that the density source integrates to zero on each element).

### Weak-form correction: discretization-consistent operator modifications for incompressible Navier-Stokes (finite elements)

For the **incompressible Navier-Stokes equations** in a finite element framework, we use a different mechanism: rather than adding a pointwise forcing term, we modify the *variational form* (i.e., the discrete operator itself). A representative baseline weak form is:

<p class="mathjax-display">\[ \left(\partial_t \mathbf{u}_h, \mathbf{v}_h\right) + \nu \left(\nabla \mathbf{u}_h, \nabla \mathbf{v}_h\right) + c_{\mathrm{skew}}\left(\mathbf{u}_{\mathrm{adv}};\mathbf{u}_h,\mathbf{v}_h\right) - \left(p_h,\nabla\cdot \mathbf{v}_h\right) + \left(q_h,\nabla\cdot \mathbf{u}_h\right) = 0 \]</p>

and a weak-form-corrected variant augments existing terms through learned coefficient fields, e.g.:

<p class="mathjax-display">\[ \left(\partial_t \mathbf{u}_h, \mathbf{v}_h\right) + \left((\nu + \nu_t)\nabla \mathbf{u}_h, \nabla \mathbf{v}_h\right) + \left(1 + c_{\mathrm{adv}}\right)c_{\mathrm{skew}}\left(\mathbf{u}_{\mathrm{adv}};\mathbf{u}_h,\mathbf{v}_h\right) + \left(\gamma\,\nabla\cdot \mathbf{u}_h, \nabla\cdot \mathbf{v}_h\right) - \left(p_h,\nabla\cdot \mathbf{v}_h\right) + \left(q_h,\nabla\cdot \mathbf{u}_h\right) = 0 \]</p>

The fields $c_{\mathrm{adv}}(u_h)$, $\nu_t(u_h)$, and $\gamma(u_h)$ are predicted from the coarse solution (often elementwise with neighborhood context) and are bounded to maintain stability/interpretability (e.g., $\nu_t \ge 0$, $\gamma \ge 0$, and moderate advection scaling).

**Advantage (consistency).** Because the correction is applied through the same assembled bilinear forms, this approach preserves sparsity/locality, tends to remain compatible with existing linear/nonlinear solvers and preconditioners, and supports adjoint-consistent differentiation.

**Limitation (expressivity).** Weak-form corrections are intentionally structured: you choose which terms to correct and how. This can reduce the hypothesis space, but can also improve conditioning and long-horizon robustness by preventing the correction from "fighting" the discretization.

In benchmark studies, this structure can translate into better optimization behavior (lower training loss) and improved long-horizon accuracy compared with unconstrained strong-form corrections.

<div class="project-media-standalone">
  <figure class="project-media">
    <img src="{{ '/assets/images/projects/sciml-hybrid/weakform-schematic.png' | relative_url }}" alt="Element-based neighborhood model schematic for weak-form corrections" />
    <figcaption>Weak-form corrections can be parameterized elementwise with neighborhood context (schematic from project materials).</figcaption>
  </figure>
</div>

## Training and differentiation {#training}

Across both correction mechanisms, training typically minimizes rollout mismatch to projected/filter-aligned high-fidelity trajectories:

<p class="mathjax-display">\[ J(\theta) = \sum_{j=0}^{m-1} \left\lVert \tilde{\mathbf{u}}^{j+1}(\theta) - \mathcal{P}\mathbf{u}_H^{j+1} \right\rVert_2^2 \]</p>

with gradients computed by differentiating through the time integrator (e.g., neural ODE / adjoint methods for DG+source models, and discrete adjoints plus backpropagation for weak-form finite element models).

A recent extension moves this idea into production-scale spectral-element simulation with [NekRS](https://nekrsdoc.readthedocs.io/en/latest/). In that setting, a local element stencil correction is embedded directly in the solver and trained in situ through short autoregressive rollouts initialized from projected restart states. The AIAA 2026 study demonstrates this solver-integrated workflow on [Aurora](https://www.alcf.anl.gov/aurora) for three-dimensional Taylor-Green vortex and backward-facing-step configurations, establishing a baseline for stable coarse-grid correction in large-scale incompressible flow simulations.

Complementary work on physics-informed B-splines provides continuous, differentiable approximations of flow data rather than another solver correction. The framework uses compactly supported spline bases with exact derivatives and physics-informed residuals, which makes it useful for reconstructing, analyzing, and visualizing flow fields in a form that remains compatible with downstream PDE-based diagnostics.

In periodic flow past a cylinder, a small error in vortex-shedding frequency accumulates over many cycles. The SciTech study uses a brief high-order simulation to estimate that frequency and guide corrections to the low-order solver. A language model proposes settings that are evaluated against flow diagnostics during the run.

## Representative results {#results}

<div class="project-media-card">
  <h3>Compressible Navier-Stokes (DG): Q-criterion and conservation</h3>
  <p class="project-media-card__lead">
    Q-criterion is a standard diagnostic for coherent vortical structures. The examples below illustrate how (i) hybrid corrections can improve coarse-resolution vortical structure and (ii) conservation awareness can matter for long-horizon stability.
  </p>
  <div class="project-media-grid project-media-grid--tight">
    <figure class="project-media">
      <img src="{{ '/assets/images/projects/sciml-hybrid/re400-qv-ul.png' | relative_url }}" alt="Q-criterion visualization: low-order DG at Re=400" />
      <figcaption>3D Taylor-Green vortex: Q-criterion, low-order DG (Re=400).</figcaption>
    </figure>
    <figure class="project-media">
      <img src="{{ '/assets/images/projects/sciml-hybrid/re400-qv-uh.png' | relative_url }}" alt="Q-criterion visualization: augmented or higher-fidelity field at Re=400" />
      <figcaption>3D Taylor-Green vortex: Q-criterion, augmented / higher-fidelity field (Re=400).</figcaption>
    </figure>
    <figure class="project-media">
      <video controls muted preload="metadata">
        <source src="{{ '/assets/videos/projects/sciml-hybrid/blowup.mp4' | relative_url }}" type="video/mp4" />
      </video>
      <figcaption>Naive (nonconservative) augmentation can destabilize rollouts.</figcaption>
    </figure>
    <figure class="project-media">
      <video controls muted preload="metadata">
        <source src="{{ '/assets/videos/projects/sciml-hybrid/stable.mp4' | relative_url }}" type="video/mp4" />
      </video>
      <figcaption>Conservation-aware (mass-conserving) augmentation improves stability.</figcaption>
    </figure>
  </div>
</div>

## Related pages

- [Projects index]({{ '/pages/projects' | relative_url }})
- [AI and scientific machine learning]({{ '/pages/sciml' | relative_url }})
- [Numerical PDEs and adaptive mesh refinement]({{ '/pages/amr' | relative_url }})

## Funding {#funding}

- U.S. Department of Energy, Office of Science, Office of Advanced Scientific Computing Research (ASCR) and the Scientific Discovery through Advanced Computing (SciDAC) FASTMath Institute program ([FASTMath](https://sites.google.com/lbl.gov/scidacfastmathinstitute/home))
- U.S. Department of Energy, Office of Science, Office of Advanced Scientific Computing Research (ASCR), the Applied Mathematics Program through the Competitive Portfolios Project on Energy Efficient Computing: A Holistic Methodology
- U.S. Department of Energy, Office of Science, Office of Advanced Scientific Computing Research (ASCR) and the Scientific Discovery through Advanced Computing (SciDAC) ASCR-BER partnership program
- Argonne Leadership Computing Facility (ALCF) Postdoctoral Fellowship

## References for deeper dive {#references}

1. Junoh Jung, Emil M Constantinescu, Riccardo Balin, and Bethany Lusch. *A hybrid physics-machine-learning framework for enhancing coarse-grid spectral element simulations for large-scale computing*. AIAA AVIATION 2026 Forum, San Diego, CA, June 8–12, 2026. [DOI](https://doi.org/10.2514/6.2026-4474) [PDF](https://arc.aiaa.org/doi/pdf/10.2514/6.2026-4474)
2. Junoh Jung, David Lenz, Emil M Constantinescu, and Tom Peterka. *A physics-informed B-spline framework for continuous approximation of flow data*. Computer Methods in Applied Mechanics and Engineering, Vol. 463(B), Pages 119436, 2027. [DOI](https://doi.org/10.1016/j.cma.2026.119436) [arXiv](https://arxiv.org/abs/2606.10335) [PDF](https://arxiv.org/pdf/2606.10335.pdf)
3. Junoh Jung and Emil M Constantinescu. *Learning differentiable weak-form corrections to accelerate finite element simulations*. Proceedings of the ASME Fluids Engineering Division Summer Meeting (FEDSM 2026), Bellevue, Washington, USA, July 26–29, 2026. Vol. 1, paper V001T01A001. [DOI](https://doi.org/10.1115/FEDSM2026-182436) [ASME programme](https://fedsm.secure-platform.com/a/solicitations/278/sessiongallery/23873/application/182436) [arXiv](https://arxiv.org/abs/2601.20019)
4. Shinhoo Kang and Emil M Constantinescu. *Differentiable DG with neural operator source term correction* (2025). [arXiv](https://arxiv.org/abs/2310.18897)
5. Shinhoo Kang and Emil M Constantinescu. *Learning subgrid-scale models with neural ordinary differential equations*. Computers and Fluids, 2023. [DOI](https://doi.org/10.1016/j.compfluid.2023.105919) [arXiv](https://arxiv.org/abs/2212.09967)
6. Junoh Jung, Riccardo Balin, and Emil M Constantinescu. *Agentic orchestration of hybrid physics-machine learning solvers for periodic wake flows*. AIAA SciTech Forum, Orlando, FL, January 11–15, 2027. [arXiv](https://arxiv.org/abs/2612.00642)
