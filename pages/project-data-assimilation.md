---
layout: default
title: "Project: Data assimilation"
description: "Estimating chemical concentrations, wind fields, and tropical variability from incomplete observations and imperfect models."
---

# Data assimilation for partially observed systems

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
    A measurement of ozone at one station can change the estimated concentration downwind. How far that correction should extend depends on the wind, the uncertainty in the forecast, and the accuracy of the instrument. We study how to use such information to estimate atmospheric fields and their uncertainty, and how to compute those estimates when the state has many more components than there are observations.
  </p>
  <div class="project-overview__meta">
    <span class="pill">State and parameter estimation</span>
    <span class="pill">Ensemble filters, variational methods, Gaussian processes</span>
    <span class="pill">Applications: Atmospheric chemistry, wind and climate variability</span>
  </div>
</div>

<nav class="project-nav" aria-label="Data assimilation sections">
  <a href="#motivation">Motivation</a>
  <a href="#topic-chemistry-da">Chemistry DA</a>
  <a href="#topic-variational-da">Variational DA</a>
  <a href="#topic-gp-inference">Physics-informed GPs</a>
  <a href="#topic-mjo">MJO forecasting</a>
  <a href="#software">Software</a>
  <a href="#funding">Funding</a>
</nav>

<div class="cards project-key-grid">
  <article class="card project-key-card">
    <h3 class="card__title">Background</h3>
    <p class="card__desc">The estimate available before the new observations arrive. In a forecast cycle it is usually a model run initialized from the previous analysis.</p>
  </article>
  <article class="card project-key-card">
    <h3 class="card__title">Innovation</h3>
    <p class="card__desc">The difference between a measurement and what the model predicts the instrument should measure at that place and time.</p>
  </article>
  <article class="card project-key-card">
    <h3 class="card__title">Analysis</h3>
    <p class="card__desc">The revised estimate. An observation can change the analysis at an unobserved location if the forecast errors at the two locations are correlated.</p>
  </article>
</div>

## Motivation {#motivation}

Data assimilation combines an imperfect model with observations of an evolving state. In the following equations the model advances the state $x_k$ in time, and the observation operator predicts what an instrument would measure.

<p class="mathjax-display">\[
x_{k+1} = \mathcal{M}_k(x_k) + \eta_k,
\qquad
y_k = \mathcal{H}_k(x_k) + \epsilon_k,
\]</p>

Here $\mathcal{M}_k$ advances the state and $\mathcal{H}_k$ maps it to the measured quantities. The terms $\eta_k$ and $\epsilon_k$ represent model and observation error. Their assumed distributions affect how much weight the estimate gives to each measurement.

## Ensemble and variational estimation

An ensemble filter updates a sample of possible states as measurements arrive. A variational method fits a trajectory to measurements collected over a time interval.

### Variational DA (4D-Var)

Four-dimensional variational assimilation (4D-Var) estimates an initial condition, and sometimes model parameters, by minimizing a cost over an observation window. In the strong-constraint formulation shown here, the trajectory follows the model exactly within that window.

<p class="mathjax-display">\[
J(x_0) =
\tfrac{1}{2}\lVert x_0 - x_b \rVert_{\mathbf{B}^{-1}}^2
\;+\;
\tfrac{1}{2}\sum_{k=0}^{N}
\lVert y_k - \mathcal{H}_k(\mathcal{M}_{0\to k}(x_0)) \rVert_{\mathbf{R}_k^{-1}}^2,
\]</p>

The first term measures departure from the background estimate $x_b$. The second measures discrepancies with observations along the trajectory. The covariances $\mathbf{B}$ and $\mathbf{R}_k$ weight the two types of error. Tangent-linear and adjoint models provide derivatives for the optimization.

### Ensemble Kalman methods (EnKF/EnKS)

The ensemble Kalman filter estimates the covariance between a forecast field and the predicted observations from a sample of model runs. The update adjusts the forecast $x_k^f$ by the difference between the observed and predicted measurements.

<p class="mathjax-display">\[
x_k^{a} = x_k^{f} + \mathbf{K}_k \bigl(y_k - \mathbf{H}_k x_k^{f}\bigr),
\qquad
\mathbf{K}_k = \mathbf{P}_k^{f}\mathbf{H}_k^{T}\bigl(\mathbf{H}_k\mathbf{P}_k^{f}\mathbf{H}_k^{T} + \mathbf{R}_k \bigr)^{-1},
\]</p>

Here $\mathbf{P}_k^f$ is the ensemble estimate of forecast covariance. A smoother also uses observations later in the window to revise estimates of earlier states.

<div class="project-callout">
  <h3>Computational differences</h3>
  <p>Ensemble members can run in parallel. With few members, distant locations may appear correlated by chance. Localization limits the influence of these correlations. Inflation increases the ensemble spread when the forecasts are too similar.</p>
  <p>Variational methods can use an adjoint to compute the gradient without forming a full state covariance. They require an accurate derivative of the model. Strong nonlinearity and poor conditioning can make the minimization difficult even when that derivative is available.</p>
</div>

## Atmospheric chemistry and flow-dependent forecast errors {#topic-chemistry-da}

In atmospheric chemistry, winds transport pollutants and chemical reactions couple the concentrations of different species. An observation at one site can therefore inform an estimate elsewhere. The background covariance determines the size and direction of the update.

We developed an autoregressive (AR) model for background errors that accounts for both distance and transport. The following construction gives a covariance and a way to draw perturbations from it.

<p class="mathjax-display">\[
\mathbf{B} = \mathbf{A}^{-1}\mathbf{S}^2\mathbf{A}^{-T},
\qquad
\delta c^{\mathrm{B}}(e) = \mathbf{A}^{-1}\mathbf{S}\,\xi(e),
\qquad
\xi(e)\sim \mathcal{N}(0,\mathbf{I}),
\]</p>

The diagonal matrix $\mathbf{S}$ scales independent random inputs. Solving with $\mathbf{A}$ propagates them between locations. The resulting background-error variances are the diagonal entries of $\mathbf{B}$.

We also tested how the estimates change with ensemble size, localization, inflation, and uncertainty in emissions and boundary conditions. A separate construction uses singular vectors of the model to sample perturbation directions that grow over a forecast interval.

<div class="project-media-card">
  <h3>Ozone assimilation over East Asia</h3>
  <div class="project-media-grid project-media-grid--tight">
    <figure class="project-media">
      <img src="{{ '/assets/images/projects/data-assimilation/chem-domain-se-asia.png' | relative_url }}" alt="Chemistry assimilation domain example (SE Asia)" />
      <figcaption>The terrain in the East Asian model domain.</figcaption>
    </figure>
    <figure class="project-media">
      <img src="{{ '/assets/images/projects/data-assimilation/chem-observations-network.png' | relative_url }}" alt="Observation network schematic for chemistry data assimilation" />
      <figcaption>The outline encloses the model domain. Dark gray marks ground observations, the circle marks the column observation, and light gray marks the area used to verify the estimates.</figcaption>
    </figure>
    <figure class="project-media">
      <img src="{{ '/assets/images/projects/data-assimilation/chem-assimilation-impact-o3.png' | relative_url }}" alt="O3 forecast difference with assimilation compared to non-assimilated baseline" />
      <figcaption>Ozone concentration relative to the reference over 48 hours. The solid curve shows the effect of successive assimilation updates. The dashed curve is the forecast without those updates.</figcaption>
    </figure>
    <figure class="project-media">
      <img src="{{ '/assets/images/projects/data-assimilation/chem-o3-field-example.png' | relative_url }}" alt="Map of the ground-level ozone error across East Asia at 24 hours" />
      <figcaption>Error in ground-level ozone at 24 hours after updating both concentrations and emissions. Shading gives the error in parts per billion by volume.</figcaption>
    </figure>
  </div>
</div>

<div class="project-callout">
  <h3>Limits of the covariance model</h3>
  <p>The autoregressive model represents transport correlations with relatively few parameters. Those correlations are approximations. Errors in emissions, boundary conditions, or the wind field can still produce an ensemble with the wrong spread or spatial pattern.</p>
</div>

<h3>Selected references</h3>
<ul class="pub-list">
  {%- assign p = site.data.publications | where: "id", "constantinescu-2007-assessment-of-ensemble-based-chemical-data-assimilation" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
  {%- assign p = site.data.publications | where: "id", "constantinescu-2007-autoregressive-models-of-background-errors-for" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
  {%- assign p = site.data.publications | where: "id", "sandu-2011-ensemble-methods-for-dynamic-data-assimilation" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
</ul>

## Variational estimation over a long observation window {#topic-variational-da}

Allowing for model error in 4D-Var introduces unknowns at successive times. Storing all of them can become prohibitive. We studied a low-memory formulation for hidden Markov models that expresses the best-state estimation problem in terms of the initial state. Evaluating that formulation still requires calculations across the observation window.

A second approach partitions the problem in space and time. Local optimizations can proceed in parallel, but solutions on overlapping subdomains must agree. The cost depends on how efficiently the local solves and the exchange of boundary information converge.

<div class="project-media-card">
  <h3>Local optimization and space–time decomposition</h3>
  <div class="project-media-grid project-media-grid--tight">
    <figure class="project-media">
      <img src="{{ '/assets/images/projects/data-assimilation/4dvar-local-solver.jpg' | relative_url }}" alt="Nested local solver view for scalable variational data assimilation" />
      <figcaption>Two ways of solving a local least-squares problem. The diagram distinguishes a Newton update from a Gauss–Newton iteration with an inner Lanczos step.</figcaption>
    </figure>
    <figure class="project-media">
      <img src="{{ '/assets/images/projects/data-assimilation/4dvar-domain-decomposition.jpg' | relative_url }}" alt="Space-time domain decomposition for 4D-Var" />
      <figcaption>The example divides two spatial regions across four time intervals. Neighboring subproblems share data in their overlaps.</figcaption>
    </figure>
  </div>
</div>

<h3>Selected references</h3>
<ul class="pub-list">
  {%- assign p = site.data.publications | where: "id", "d-amore-2022-a-scalable-space-time-domain-decomposition-approach" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
  {%- assign p = site.data.publications | where: "id", "anitescu-2014-a-low-memory-approach-for-best-state-estimation" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
  {%- assign p = site.data.publications | where: "id", "zhang-2008-an-adjoint-sensitivity-analysis-and-4d-var" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
</ul>

## Inferring related fields with Gaussian processes {#topic-gp-inference}

Pressure and wind measurements carry some information about each other. In a Gaussian process (GP) model, a cross-covariance specifies how an observation of one field updates the estimate of the other. When a physical law relates the fields, we can derive that covariance by applying linear operators to a common latent process $f$.
If $y_i(x) = \mathcal{L}_i f(x)$ and $f \sim \mathcal{GP}(0,k)$, then the induced cross-covariance is

<p class="mathjax-display">\[
\mathrm{Cov}\bigl(y_i(x),y_j(x')\bigr)
= (\mathcal{L}_i)_x\,(\mathcal{L}_j)_{x'}\,k(x,x').
\]</p>

Applying the operators to both arguments of the kernel gives a valid joint covariance. For example, under geostrophic balance, horizontal pressure gradients determine wind components. The uncertainty of a pressure estimate can then affect the uncertainty of a wind estimate.

In a separate wind study, we combined numerical weather predictions with station records to generate scenarios. For a scenario spanning several stations, the wind at each site must have plausible correlations with the wind at other sites and at other times.

<div class="project-media-card">
  <h3>Covariances within and between fields</h3>
  <div class="project-media-grid project-media-grid--tight">
    <figure class="project-media">
      <img src="{{ '/assets/images/projects/data-assimilation/gp-k12-model.png' | relative_url }}" alt="Physics-informed cross-covariance surface used in a multi-output GP" />
      <figcaption>The off-diagonal block $K_{12}$ gives the covariance between the first output at one location and the second output at another. Its sign determines the direction of the statistical association.</figcaption>
    </figure>
    <figure class="project-media">
      <img src="{{ '/assets/images/projects/data-assimilation/gp-physics-multioutput.png' | relative_url }}" alt="Multi-output GP regression example with uncertainty bands" />
      <figcaption>The two panels show coupled outputs. Circles mark noisy observations and the dashed curve is the known truth. The dark curve and gray band show separate fits to each output. The blue curve and colored band show the estimate and uncertainty when the fit uses the physical relation.</figcaption>
    </figure>
    <figure class="project-media project-media--span-2">
      <img src="{{ '/assets/images/projects/data-assimilation/wind-covariance-comparison.png' | relative_url }}" alt="Three block matrices compare modeled and observed wind speed correlations between stations and times" />
      <figcaption>Wind speed correlations in January. From left to right the panels show the full space–time model, a temporal model, and a bias correction. The two halves of each panel compare the model fit with the same empirical correlations. Diagonal blocks show how wind at one station varies over time. Off-diagonal blocks compare different stations.</figcaption>
    </figure>
  </div>
</div>

<div class="project-callout">
  <h3>Assumptions behind the fit</h3>
  <p>A linear physical relation determines the cross-covariance once the latent kernel is specified. A nonlinear relation may require an approximation. Even with a suitable kernel, fitting a dense covariance matrix becomes costly as the number of observations grows.</p>
</div>

<h3>Selected references</h3>
<ul class="pub-list">
  {%- assign p = site.data.publications | where: "id", "anitescu-2013-physics-based-covariance-models-for-gaussian-processes" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
  {%- assign p = site.data.publications | where: "id", "bessac-2018-stochastic-simulation-of-predictive-space-time-scenarios" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
</ul>

## Forecasting the Madden–Julian Oscillation {#topic-mjo}

The Madden–Julian Oscillation (MJO) is a pattern of tropical convection and winds that evolves over several weeks. We fit a GP to the history of two indices, RMM1 and RMM2, that describe its phase and amplitude. The forecast gives both an expected trajectory and a range of plausible trajectories.

The archived analysis draws its training windows from observations in 1979–2006. In the study, the GP forecasts outperformed the neural networks tested over the first five lead days. We used validation data to correct the forecast covariance at each lead time. Improving interval coverage addresses a different question from predicting the next phase accurately. [Archived analysis code](https://zenodo.org/records/13654353)

<div class="project-media-card">
  <h3>Forecast calibration and evaluation</h3>
  <div class="project-media-grid project-media-grid--tight">
    <figure class="project-media project-media--span-2">
      <img src="{{ '/assets/images/projects/data-assimilation/mjo-gp-algorithm.png' | relative_url }}" alt="Gaussian process workflow schematic for MJO prediction" />
      <figcaption>Training data determine the empirical means and covariances. Validation data determine the correction to posterior uncertainty at each lead time. Test data evaluate the resulting forecasts.</figcaption>
    </figure>
    <figure class="project-media">
      <a class="project-lightbox-link" href="{{ '/assets/images/projects/data-assimilation/mjo-rmm-timeseries.png' | relative_url }}" data-lightbox-caption="RMM1 and RMM2 describe the oscillation. The shading illustrates the training, validation, and test periods. The validation data are used to correct forecast uncertainty." target="_blank" rel="noopener">
        <img src="{{ '/assets/images/projects/data-assimilation/mjo-rmm-timeseries.png' | relative_url }}" alt="RMM1 and RMM2 time series dataset splits used for MJO forecasting" />
      </a>
      <figcaption>RMM1 and RMM2 describe the oscillation. The shading illustrates the training, validation, and test periods. The validation data are used to correct forecast uncertainty.</figcaption>
    </figure>
    <figure class="project-media">
      <a class="project-lightbox-link" href="{{ '/assets/images/projects/data-assimilation/mjo-forecast-errors.png' | relative_url }}" data-lightbox-caption="Forecasts using 40 or 60 days of past observations. On the left, correlation falls and root-mean-square error rises as lead time increases. On the right, negative amplitude errors show that the forecast oscillation becomes too weak. Phase errors describe its timing." target="_blank" rel="noopener">
        <img src="{{ '/assets/images/projects/data-assimilation/mjo-forecast-errors.png' | relative_url }}" alt="Forecast skill metrics for MJO Gaussian process model" />
      </a>
      <figcaption>Forecasts using 40 or 60 days of past observations. On the left, correlation falls and root-mean-square error rises as lead time increases. On the right, negative amplitude errors show that the forecast oscillation becomes too weak. Phase errors describe its timing.</figcaption>
    </figure>
  </div>
</div>

<dialog id="project-lightbox" class="project-lightbox">
  <button type="button" class="project-lightbox__close" aria-label="Close enlarged image">Close</button>
  <img class="project-lightbox__image" alt="" />
  <p class="project-lightbox__caption"></p>
</dialog>

<script>
  document.addEventListener('DOMContentLoaded', function () {
    var dialog = document.getElementById('project-lightbox');
    if (!dialog || typeof dialog.showModal !== 'function') return;

    var image = dialog.querySelector('.project-lightbox__image');
    var caption = dialog.querySelector('.project-lightbox__caption');
    var closeButton = dialog.querySelector('.project-lightbox__close');
    var links = document.querySelectorAll('.project-lightbox-link');

    links.forEach(function (link) {
      link.addEventListener('click', function (event) {
        event.preventDefault();
        image.src = link.href;
        image.alt = link.querySelector('img') ? link.querySelector('img').alt : '';
        caption.textContent = link.getAttribute('data-lightbox-caption') || '';
        dialog.showModal();
      });
    });

    closeButton.addEventListener('click', function () {
      dialog.close();
    });

    dialog.addEventListener('click', function (event) {
      if (event.target === dialog) {
        dialog.close();
      }
    });
  });
</script>

<div class="project-callout">
  <h3>Interpreting forecast uncertainty</h3>
  <p>Coverage measures how often later observations fall in the predicted region. Wide regions can have good coverage even after the forecast has lost track of the oscillation's phase. The covariance correction also assumes that past forecast errors are informative about future ones.</p>
</div>

<h3>Selected references</h3>
<ul class="pub-list">
  {%- assign p = site.data.publications | where: "id", "chen-2025-improving-the-predictability-of-the-madden-julian" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
  {%- assign p = site.data.publications | where: "id", "chen-2023-uncertainty-quantification-of-the-madden-julian" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
</ul>

## Software {#software}


<div class="cards cards--software">
  <article class="card software-card">
    <h3 class="card__title">DAPack</h3>
    <p class="software-card__role">Data assimilation toolkit</p>
    <p class="card__desc">Research code for data assimilation, inverse problems, and uncertainty quantification.</p>
    <p class="software-card__links"><a class="pub-chip" href="https://bitbucket.org/emconsta/dapack">Repository</a></p>
  </article>
  <article class="card software-card">
    <h3 class="card__title">PETSc TAO / TSAdjoint</h3>
    <p class="software-card__role">Scalable optimization + adjoints</p>
    <p class="card__desc">Nonlinear optimization and adjoint sensitivity analysis used in variational DA and PDE-constrained inversion.</p>
    <p class="software-card__links"><a class="pub-chip" href="https://petsc.org/release/">Project page</a></p>
  </article>
</div>

## Related pages

- [Projects index]({{ '/pages/projects' | relative_url }})
- [UQ &amp; data assimilation research area]({{ '/pages/data-assimilation' | relative_url }})

## Funding {#funding}

- U.S. Department of Energy, Office of Science, Office of Advanced Scientific Computing Research (ASCR) (including SciDAC programs on recent work).
- Argonne National Laboratory Directed Research and Development (LDRD) (on recent work).
- U.S. National Science Foundation, NOAA, and the Houston Advanced Research Center (on earlier chemistry DA work).
