---
layout: default
title: "Hybrid ML-PDE models for AI and SciML"
description: "Learning corrections from fine-grid flow simulations and testing their accuracy and conservation on coarse meshes."
---

# Learning corrections for coarse-grid flow simulations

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
    A coarse mesh can resolve the large vortices in a flow while missing smaller motions that affect their evolution. We train corrections on fine-grid solutions and apply them inside a coarse-grid solver. We measure the error over many time steps and check whether the corrected solver still conserves mass.
  </p>
  <div class="project-overview__meta">
    <span class="pill">Scientific machine learning</span>
    <span class="pill">Finite element and spectral element methods</span>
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
    <h3 class="card__title">Source correction</h3>
    <p class="card__desc">Add a learned rate of change to the equations for density, momentum, or energy. Its integral determines whether it adds or removes a conserved quantity.</p>
  </article>
  <article class="card project-key-card">
    <h3 class="card__title">Weak-form correction</h3>
    <p class="card__desc">Let the model adjust terms such as advection and viscosity inside the finite element equations. The discretization limits the changes it can make.</p>
  </article>
  <article class="card project-key-card">
    <h3 class="card__title">Trajectory error</h3>
    <p class="card__desc">Advance the corrected solver for several steps and compare its path with the fine-grid simulation. An early error also changes the inputs at later steps.</p>
  </article>
</div>

## Motivation {#motivation}

A fine-grid simulation gives a reference against which we can test the coarse model. We project the reference onto the coarse mesh so that both solutions describe the same resolved scales. A correction that fits the next step well may still introduce a small bias on every subsequent step. This is why we train and test the corrected solver over sequences of steps.

## Two ways to correct the discrete equations {#strategies}

We have studied a learned source term for compressible flow and learned coefficients in the finite element equations for incompressible flow. Where the correction enters determines which parts of the numerical method it can change.

### A source term for compressible flow

For the compressible Navier–Stokes equations, we use a discontinuous Galerkin (DG) discretization. After discretization in space, the equation for the flow variables contains two contributions.

<p class="mathjax-display">\[ \frac{d\mathbf{u}}{dt} = \mathcal{R}(\mathbf{u}) + \mathcal{S}_{\theta}(\mathbf{u}) \]</p>

Here $\mathbf{u}$ contains density, momentum, and total energy. The DG operator $\mathcal{R}$ gives their rates of change. We train the neural source $\mathcal{S}_{\theta}$ on filtered or projected fine-grid trajectories to account for effects missing from the coarse operator.

A source term can represent several unresolved effects, but it can also create or remove mass. A positive integral of the learned density source adds mass to an element independently of the mass flux through its faces. We tested a construction that sets the constant coefficient of the density source to zero in a modal basis, so the correction contributes no net mass to the element.

### Correcting the weak form for incompressible flow

In a finite element method, the weak form expresses momentum balance and incompressibility through integrals against test functions. We can learn coefficients in those integrals. For comparison, the uncorrected equations have the form

<p class="mathjax-display">\[ \left(\partial_t \mathbf{u}_h, \mathbf{v}_h\right) + \nu \left(\nabla \mathbf{u}_h, \nabla \mathbf{v}_h\right) + c_{\mathrm{skew}}\left(\mathbf{u}_{\mathrm{adv}};\mathbf{u}_h,\mathbf{v}_h\right) - \left(p_h,\nabla\cdot \mathbf{v}_h\right) + \left(q_h,\nabla\cdot \mathbf{u}_h\right) = 0 \]</p>

and, with the optional pressure regularization set to zero, the corrected equations take the form

<p class="mathjax-display">\[ \left(\partial_t \mathbf{u}_h, \mathbf{v}_h\right) + \left((\nu + \nu_t)\nabla \mathbf{u}_h, \nabla \mathbf{v}_h\right) + \left(1 + c_{\mathrm{adv}}\right)c_{\mathrm{skew}}\left(\mathbf{u}_{\mathrm{adv}};\mathbf{u}_h,\mathbf{v}_h\right) + \left(\gamma\,\nabla\cdot \mathbf{u}_h, \nabla\cdot \mathbf{v}_h\right) - \left(p_h,\nabla\cdot \mathbf{v}_h\right) + \left(q_h,\nabla\cdot \mathbf{u}_h\right) = 0 \]</p>

From the coarse velocity and its neighbors, the model predicts a change in advection $c_{\mathrm{adv}}$, additional viscosity $\nu_t$, and a penalty $\gamma$ on velocity divergence. We bound the advection adjustment and require $\nu_t$ and $\gamma$ to be nonnegative. These choices restrict the kinds of error the model can correct, but preserve the local coupling and sparsity of the finite element equations.

In the incompressible-flow benchmarks, the weak-form corrections gave lower training loss and better long-time accuracy than the strong-form corrections tested. The discrete adjoint differentiates the same equations that the solver advances.

<div class="project-media-standalone">
  <figure class="project-media">
    <img src="{{ '/assets/images/projects/sciml-hybrid/weakform-schematic.png' | relative_url }}" alt="Element-based neighborhood model schematic for weak-form corrections" />
    <figcaption>Each element uses information from neighboring elements to estimate its correction coefficients.</figcaption>
  </figure>
</div>

## Training and differentiation {#training}

At each training step we compare the corrected velocity with the fine-grid reference projected onto the coarse mesh. Summing over $m$ steps gives the objective

<p class="mathjax-display">\[ J(\theta) = \sum_{j=0}^{m-1} \left\lVert \tilde{\mathbf{u}}^{j+1}(\theta) - \mathcal{P}\mathbf{u}_H^{j+1} \right\rVert_2^2 \]</p>

where $\mathcal{P}$ denotes the projection. For the DG model we differentiate the time evolution with respect to the source parameters. For the weak-form model we combine the discrete adjoint of the finite element solve with backpropagation through the network.

In the spectral element study, we trained a correction inside NekRS on Aurora. Starting from a projected restart state, the solver advances several steps, using the corrected velocity as input to the next step. Training uses a surrogate gradient to approximate the derivative through the NekRS time steps. We demonstrated stable integrations for the three-dimensional Taylor–Green vortex and the backward-facing step. These runs establish that training and time integration can share a large-scale solver. The speedup at a prescribed accuracy remains to be measured. [NekRS](https://nekrsdoc.readthedocs.io/en/latest/) · [Aurora](https://www.alcf.anl.gov/aurora)

A related B-spline study addresses how to reconstruct a continuous flow field from sampled data. Compactly supported splines give local approximations with analytic derivatives. We use those derivatives to evaluate the residual of the governing equations and to analyze or visualize the reconstructed field.

In periodic flow past a cylinder, a small error in vortex-shedding frequency accumulates over many cycles. The SciTech study uses a brief high-order simulation to estimate that frequency and guide corrections to the low-order solver. Between runs, a language model uses flow diagnostics to propose settings. Fixed rules apply the corrections during each simulation.

## Representative results {#results}

<div class="project-media-card">
  <h3>Vortex structure and mass conservation</h3>
  <p class="project-media-card__lead">
    The Q-criterion identifies regions where rotation exceeds strain. The images compare the same flow at Reynolds number 400. The videos show the effect of constraining the density source.
  </p>
  <div class="project-media-grid project-media-grid--tight">
    <figure class="project-media">
      <img src="{{ '/assets/images/projects/sciml-hybrid/re400-qv-ul.png' | relative_url }}" alt="Q-criterion visualization: low-order DG at Re=400" />
      <figcaption>Vortex structures in the low-order DG solution of the three-dimensional Taylor–Green problem.</figcaption>
    </figure>
    <figure class="project-media">
      <img src="{{ '/assets/images/projects/sciml-hybrid/re400-qv-uh.png' | relative_url }}" alt="Q-criterion for the DG solution with a learned source at Reynolds number 400" />
      <figcaption>The DG solution with the learned source term, shown using the same Q-criterion.</figcaption>
    </figure>
    <figure class="project-media">
      <video controls muted preload="metadata">
        <source src="{{ '/assets/videos/projects/sciml-hybrid/blowup.mp4' | relative_url }}" type="video/mp4" />
      </video>
      <figcaption>The solution becomes unstable with an unconstrained density source in this test.</figcaption>
    </figure>
    <figure class="project-media">
      <video controls muted preload="metadata">
        <source src="{{ '/assets/videos/projects/sciml-hybrid/stable.mp4' | relative_url }}" type="video/mp4" />
      </video>
      <figcaption>The calculation remains stable over the interval shown when the source conserves mass within each element.</figcaption>
    </figure>
  </div>
</div>

## Related pages

- [Projects index]({{ '/pages/projects' | relative_url }})
- [AI and scientific machine learning]({{ '/pages/sciml' | relative_url }})
- [Numerical PDEs and adaptive mesh refinement]({{ '/pages/amr' | relative_url }})

## Funding {#funding}

- U.S. Department of Energy, Office of Science, Office of Advanced Scientific Computing Research (ASCR) and the Scientific Discovery through Advanced Computing (SciDAC) FASTMath Institute program ([FASTMath](https://sites.google.com/lbl.gov/scidacfastmathinstitute/home))
- {{ site.data.funding.pioneer }}.
- U.S. Department of Energy, Office of Science, Office of Advanced Scientific Computing Research (ASCR) and the Scientific Discovery through Advanced Computing (SciDAC) ASCR-BER partnership program
- Argonne Leadership Computing Facility (ALCF) Postdoctoral Fellowship

## References {#references}

1. Junoh Jung, Emil M Constantinescu, Riccardo Balin, and Bethany Lusch. *A hybrid physics-machine-learning framework for enhancing coarse-grid spectral element simulations for large-scale computing*. AIAA AVIATION 2026 Forum, San Diego, CA, June 8–12, 2026. [DOI](https://doi.org/10.2514/6.2026-4474) [PDF](https://arc.aiaa.org/doi/pdf/10.2514/6.2026-4474)
2. Junoh Jung, David Lenz, Emil M Constantinescu, and Tom Peterka. *A physics-informed B-spline framework for continuous approximation of flow data*. Computer Methods in Applied Mechanics and Engineering, Vol. 463(B), Pages 119436, 2027. [DOI](https://doi.org/10.1016/j.cma.2026.119436) [arXiv](https://arxiv.org/abs/2606.10335) [PDF](https://arxiv.org/pdf/2606.10335.pdf)
3. Junoh Jung and Emil M Constantinescu. *Learning differentiable weak-form corrections to accelerate finite element simulations*. Proceedings of the ASME Fluids Engineering Division Summer Meeting (FEDSM 2026), Bellevue, Washington, USA, July 26–29, 2026. Vol. 1, paper V001T01A001. [DOI](https://doi.org/10.1115/FEDSM2026-182436) [ASME programme](https://fedsm.secure-platform.com/a/solicitations/278/sessiongallery/23873/application/182436) [arXiv](https://arxiv.org/abs/2601.20019)
4. Shinhoo Kang and Emil M Constantinescu. *Differentiable DG with neural operator source term correction* (2025). [arXiv](https://arxiv.org/abs/2310.18897)
5. Shinhoo Kang and Emil M Constantinescu. *Learning subgrid-scale models with neural ordinary differential equations*. Computers and Fluids, 2023. [DOI](https://doi.org/10.1016/j.compfluid.2023.105919) [arXiv](https://arxiv.org/abs/2212.09967)
6. Junoh Jung, Riccardo Balin, and Emil M Constantinescu. *Agentic orchestration of hybrid physics-machine learning solvers for periodic wake flows*. AIAA SciTech Forum, Orlando, FL, January 11–15, 2027. [arXiv](https://arxiv.org/abs/2612.00642)
