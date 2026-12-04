---
layout: default
title: "Project: Time integration"
description: "Time-stepping methods for stiff and multiscale systems, with estimates of accumulated numerical error."
---

# Time integration for stiff and multiscale PDEs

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
    A fine spatial mesh can force a simulation to take very small time steps, even when the quantity of interest changes slowly. We develop methods that treat stiff terms implicitly, use smaller steps where the dynamics require them, and estimate how much error has accumulated by the end of a run.
  </p>
  <div class="project-overview__meta">
    <span class="pill">Numerical time integration</span>
    <span class="pill">PETSc TS and DESolve</span>
  </div>
</div>

<nav class="project-nav" aria-label="Time integration sections">
  <a href="#motivation">Motivation</a>
  <a href="#topic-ssp-glm">SSP and GLMs</a>
  <a href="#topic-imex">IMEX</a>
  <a href="#topic-multirate">Multirate</a>
  <a href="#topic-global-error">Global error</a>
  <a href="#software">Software</a>
  <a href="#funding">Funding</a>
  <a href="#references">References</a>
</nav>

<div class="cards project-key-grid">
  <article class="card project-key-card">
    <h3 class="card__title">Stability</h3>
    <p class="card__desc">A method can amplify a decaying mode if the time step is too large. The fastest mode can set the step size for the whole calculation.</p>
  </article>
  <article class="card project-key-card">
    <h3 class="card__title">Accuracy</h3>
    <p class="card__desc">A stable step can still be too long to resolve the timing of a wave. Errors from successive steps can also accumulate.</p>
  </article>
  <article class="card project-key-card">
    <h3 class="card__title">Computational cost</h3>
    <p class="card__desc">Taking fewer steps saves time only if the extra work per step is small enough. For an implicit method, that work includes solving equations at each step.</p>
  </article>
</div>

## Motivation {#motivation}

Discretizing a partial differential equation (PDE) in space gives a system of ordinary differential equations or, when algebraic constraints are present, differential-algebraic equations. In the ordinary differential case, the spatial discretization gives the right-hand side $F_h$ for the time integrator.

<p class="mathjax-display">\[ \frac{d u_h(t)}{dt} = F_h(u_h(t), t), \qquad u_h(0) = u_{h,0}. \]</p>

Two properties influence the choice of integrator. In a **stiff** problem, an explicit method may need a much smaller step for stability than the solution needs for accuracy. In a **multiscale** problem, only some variables or regions may need that small step. Treating the stiff terms implicitly addresses the first difficulty. Updating different components at different rates addresses the second.

## Stability and order of accuracy {#topic-ssp-glm}

Near a sharp front in a conservation law, a numerical oscillation can introduce a new maximum or minimum. A spatial discretization may prevent this under forward Euler stepping. We ask which higher-order methods retain that property.

### Strong stability preserving (SSP) time stepping

For an explicit strong stability preserving (SSP) Runge–Kutta method, a suitable step-size restriction allows us to write the stages from convex combinations of forward Euler updates. A convex stability bound that holds for each update then carries over to the combination. One example is a bound on total variation, a measure of oscillation in the numerical solution.

### General linear methods (GLMs)

General linear methods include both Runge–Kutta and linear multistep methods. They advance intermediate stages and a set of values carried from one step to the next.

<p class="mathjax-display">\[
Y = h A F(Y) + U\,y^{[n-1]}, \qquad
y^{[n]} = h B F(Y) + V\,y^{[n-1]},
\]</p>

Here $Y$ collects the stage values, $y^{[n]}$ stores the history, and the four coefficient matrices define the method. We can choose these coefficients to increase the accuracy of the internal stages. High stage order helps mitigate the loss of accuracy that some stiff problems exhibit even when the formal order of the method is high. Related general linear formulations use linearly implicit Rosenbrock-type stages or carry an embedded error estimate.

<div class="project-callout">
  <h3>The cost of a stability bound</h3>
  <p>A higher-order SSP method may require more stages per step. Comparing methods at a given error therefore requires counting the work per stage as well as the number of steps. For implicit stages, the ability to reuse a Jacobian or a preconditioner can change that comparison.</p>
</div>

<h3>Selected references</h3>
<ul class="pub-list">
  {%- assign p = site.data.publications | where: "id", "sandu-2010-optimal-strong-stability-preserving-general-linear-methods" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
  {%- assign p = site.data.publications | where: "id", "constantinescu-2009-on-the-order-of-general-linear" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
</ul>

## Implicit–explicit integration {#topic-imex}

An implicit–explicit (IMEX) method separates terms in the same evolution equation according to how they will be integrated.

<p class="mathjax-display">\[ F_h(u,t) = F_E(u,t) + F_I(u,t), \]</p>

The solver evaluates $F_E$ directly and solves an equation involving $F_I$ at an implicit stage. Placing the stiff terms in $F_I$ can relax the stability restriction while keeping the implicit system smaller or easier to solve than one involving the full right-hand side.

<div class="project-callout">
  <h3>Choosing the split</h3>
  <p>The explicit terms must remain stable at the intended step size, and the implicit solve must be affordable. Strong coupling between the two parts can reduce the observed order of accuracy. A larger stable step need not reduce the cost of reaching a given accuracy.</p>
</div>

<div class="project-media-card">
  <h3>Accuracy and cost of IMEX methods</h3>
  <div class="project-media-grid project-media-grid--tight">
    <figure class="project-media project-media--span-2">
      <img src="{{ '/assets/images/projects/time-stepping/imex-error-vs-cpu.jpg' | relative_url }}" alt="Error versus CPU time comparison across IMEX and related methods" />
      <figcaption>Each curve gives error against CPU time. At a specified error, the horizontal separation measures the difference in computational cost.</figcaption>
    </figure>
  </div>
</div>

<h3>Selected references</h3>
<ul class="pub-list">
  {%- assign p = site.data.publications | where: "id", "sandu-2010-extrapolated-implicit-explicit-time-stepping" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
  {%- assign p = site.data.publications | where: "id", "abdi-2019-acceleration-of-an-implicit-explicit-non-hydrostatic" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
</ul>

## Multirate methods {#topic-multirate}

A multirate integrator advances slow and fast components at different step sizes. In an additive formulation both components contribute to the same state.

<p class="mathjax-display">\[ \frac{d u}{dt} = f_{\mathrm{slow}}(u,t) + f_{\mathrm{fast}}(u,t). \]</p>

During one **macro step** for the slow dynamics, the solver takes several **micro steps** for the fast dynamics. On a locally refined mesh, for example, only the fine cells may need the shorter step.

We study three ways to exchange information at these different times. Multirate Runge–Kutta methods couple the intermediate stages of the fast and slow components. Multirate Adams methods use the recent history of each component. Multirate extrapolation combines solutions at several time resolutions to increase accuracy.

<div class="project-media-card">
  <h3>Numerical damping and multirate stability</h3>
  <p class="project-media-card__lead">
    Backward Euler illustrates how time stepping can damp oscillations. The other three panels show an advection–diffusion test. Advection sets a shorter time scale in part of the domain, while diffusion restricts the step an explicit method can take.
  </p>
  <div class="project-media-grid project-media-grid--tight">
    <figure class="project-media">
      <img src="{{ '/assets/images/projects/time-stepping/mr-fast-slow-wavespeed.png' | relative_url }}" alt="Oscillations in the backward Euler solution decrease in amplitude while those in the exact solution grow" />
      <figcaption>Backward Euler damps this oscillation even as the amplitude of the exact solution grows.</figcaption>
    </figure>
    <figure class="project-media">
      <img src="{{ '/assets/images/projects/time-stepping/mr-system-fast-slow-error.png' | relative_url }}" alt="Wave speed versus position for two ratios between the fastest and slowest wave speeds" />
      <figcaption>The blue and orange curves show the prescribed wave speed for fast-to-slow ratios of 2:1 and 4:1. Faster waves on the left require smaller explicit steps for advection.</figcaption>
    </figure>
    <figure class="project-media">
      <img src="{{ '/assets/images/projects/time-stepping/mr-unstable.png' | relative_url }}" alt="An unstable multirate integration example with blow-up behavior" />
      <figcaption>At a 2:1 step ratio, the fully explicit multirate method becomes unstable at the chosen step size because of diffusion.</figcaption>
    </figure>
    <figure class="project-media">
      <img src="{{ '/assets/images/projects/time-stepping/mr-stable.png' | relative_url }}" alt="A stable multirate integration example" />
      <figcaption>At the same step sizes, treating diffusion implicitly and retaining multirate explicit advection gives a stable solution.</figcaption>
    </figure>
  </div>
</div>

<div class="project-callout">
  <h3>When local stepping saves work</h3>
  <p>The saving depends on how much of the domain can use the larger step. If the fast region moves, the solver must update the partition and still exchange values consistently at its boundary.</p>
</div>

<h3>Selected references</h3>
<ul class="pub-list">
  {%- assign p = site.data.publications | where: "id", "sandu-2007-multirate-timestepping-methods-for-hyperbolic-conservation" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
  {%- assign p = site.data.publications | where: "id", "constantinescu-2009-multirate-explicit-adams-methods-for-time" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
  {%- assign p = site.data.publications | where: "id", "sandu-2010-on-multirate-numerical-integration-methods" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
</ul>

## Estimating accumulated error {#topic-global-error}

An adaptive integrator often compares two approximations over one step to estimate the **local error**. The error at the end of the integration, $e^{[n]} = y(t_n) - y^{[n]}$, also depends on how the equations amplify or damp errors from earlier steps. It can exceed the requested tolerance even when every step passes the local test.

Our general linear method advances a second quantity, $\varepsilon^{[n]}$, alongside the solution. It estimates this global error. Adding it to $y^{[n]}$ gives a corrected solution $\widehat{y}^{[n]}$.

<p class="mathjax-display">\[
\{y^{[n]},\varepsilon^{[n]}\} = \mathcal{G}_h(\{y^{[n-1]},\varepsilon^{[n-1]}\}), \qquad
\widehat{y}^{[n]} = y^{[n]} + \varepsilon^{[n]}, \qquad
\varepsilon_{\mathrm{loc}}^{[n]} = \varepsilon^{[n]} - \varepsilon^{[n-1]}.
\]</p>

The estimate gives a check on the accumulated error when the exact solution is unavailable. Its accuracy depends on the error propagation model and on the stability of the auxiliary calculation. A tolerance on the estimate alone is not a bound on the true error.

<div class="project-media-card">
  <h3>Local and global error over time</h3>
  <div class="project-media-grid project-media-grid--tight">
    <figure class="project-media">
      <img src="{{ '/assets/images/projects/time-stepping/local-error-short-time.png' | relative_url }}" alt="Global error over a short time interval under local error control" />
      <figcaption>Over the first ten time units, the global error stays near or below the requested local tolerance of 10⁻⁵, with brief excursions above it.</figcaption>
    </figure>
    <figure class="project-media">
      <img src="{{ '/assets/images/projects/time-stepping/local-error-long-time.png' | relative_url }}" alt="Global error growth over a long time interval under local error control" />
      <figcaption>Over the longer interval, the global error crosses the tolerance even though the local criterion is satisfied.</figcaption>
    </figure>
    <figure class="project-media">
      <img src="{{ '/assets/images/projects/time-stepping/global-error-estimate.png' | relative_url }}" alt="Estimated global error compared with exact global error" />
      <figcaption>Comparison of the estimated global error with the error computed from a reference solution.</figcaption>
    </figure>
    <figure class="project-media">
      <img src="{{ '/assets/images/projects/time-stepping/global-error-stability.png' | relative_url }}" alt="First solution component versus time at four step sizes, compared with the exact solution" />
      <figcaption>The black curve is the exact first solution component. At the largest step size the numerical solution becomes unstable.</figcaption>
    </figure>
  </div>
</div>

<h3>Selected references</h3>
<ul class="pub-list">
  {%- assign p = site.data.publications | where: "id", "constantinescu-2018-generalizing-global-error-estimation-for-ordinary" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
</ul>

## Software {#software}

<p class="home-section-intro">
  PETSc TS and DESolve provide implementations for testing these methods on systems of differential equations.
</p>

<div class="cards cards--software">
  <article class="card software-card">
    <h3 class="card__title">PETSc TS</h3>
    <p class="software-card__role">HPC time stepping</p>
    <p class="card__desc">Includes ARKIMEX, global error estimation methods (GLEE), and multirate time stepping for large-scale ODE/DAE systems.</p>
    <p class="software-card__links"><a class="pub-chip" href="https://petsc.org/release/">Project page</a></p>
  </article>
  <article class="card software-card">
    <h3 class="card__title">DESolve</h3>
    <p class="software-card__role">Time integration package</p>
    <p class="card__desc">Research implementation of MREXIM, along with prototyping of stiff and multirate integrators.</p>
    <p class="software-card__links"><a class="pub-chip" href="https://emconsta.github.io/desolve">Website</a> <a class="pub-chip" href="https://github.com/emconsta/desolve">GitHub</a></p>
  </article>
</div>

## Related pages

- [Projects index]({{ '/pages/projects' | relative_url }})
- [Time integration research area]({{ '/pages/time-stepping' | relative_url }})
- [Numerical PDEs and adaptive mesh refinement]({{ '/pages/amr' | relative_url }})

## Funding {#funding}

- U.S. Department of Energy, Office of Science, Office of Advanced Scientific Computing Research (ASCR), the Applied Mathematics Program.
- U.S. National Science Foundation (on earlier work, prior to 2008)

## References {#references}

<ul class="pub-list">
  {%- assign p = site.data.publications | where: "id", "sandu-2010-optimal-strong-stability-preserving-general-linear-methods" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
  {%- assign p = site.data.publications | where: "id", "sandu-2010-extrapolated-implicit-explicit-time-stepping" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
  {%- assign p = site.data.publications | where: "id", "constantinescu-2009-multirate-explicit-adams-methods-for-time" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
  {%- assign p = site.data.publications | where: "id", "constantinescu-2018-generalizing-global-error-estimation-for-ordinary" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
</ul>
