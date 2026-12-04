---
layout: default
title: "Project: Power Grid and Uncertainty Quantification"
description: "How uncertainty in weather, generation, and model parameters affects power-system schedules, transient response, and operating limits."
---

# Power Grid and Uncertainty Quantification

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
    System operators commit generators before they know how much wind power will be available. They also need to know how the grid will respond to a disturbance once those generators are online. We study how to carry uncertainty from weather forecasts into operating decisions, infer dynamic parameters from measurements, and estimate the margin to an operating limit.
  </p>
  <div class="project-overview__meta">
    <span class="pill">Power-system operations</span>
    <span class="pill">Dynamic simulation</span>
    <span class="pill">Uncertainty quantification</span>
  </div>
</div>

<nav class="project-nav" aria-label="Power grid sections">
  <a href="#motivation">Motivation</a>
  <a href="#topic-operations">Weather-aware operations</a>
  <a href="#topic-stochastic">Stochastic models</a>
  <a href="#topic-dynamics">Dynamics and calibration</a>
  <a href="#topic-security">Security margins</a>
  <a href="#lessons">Lessons learned</a>
  <a href="#funding">Funding</a>
  <a href="#references">References</a>
</nav>

<div class="cards project-key-grid">
  <article class="card project-key-card">
    <h3 class="card__title">Unit commitment</h3>
    <p class="card__desc">Which generators should be available tomorrow, given the time it takes to start a unit and the uncertainty in wind production?</p>
  </article>
  <article class="card project-key-card">
    <h3 class="card__title">Dynamic security</h3>
    <p class="card__desc">How far can frequency depart from its nominal value in the seconds following a fault?</p>
  </article>
  <article class="card project-key-card">
    <h3 class="card__title">Load margin</h3>
    <p class="card__desc">How much additional demand can the system serve before reaching an operating limit?</p>
  </article>
</div>

## Motivation {#motivation}

A schedule that meets demand at the forecast wind output may need additional reserves if the wind subsides. Other uncertainties affect the physical limits themselves. Weather influences the cooling water available to a plant and the current a transmission line can safely carry. In both cases the operator must choose an action before the uncertain conditions are fully known.

A simplified scheduling problem illustrates where the uncertainty enters.

<p class="mathjax-display">\[
\min_{u} \ \mathbb{E}\bigl[C(u,\xi)\bigr]
\qquad \text{subject to} \qquad
g(u,\xi) \le 0,
\]</p>

Here $u$ is a decision such as a dispatch setting, and $\xi$ represents uncertain loads, weather, hazard exposure, injections from inverter-based resources, or model parameters. The objective is expected operating cost. The constraints specify which operating conditions are feasible. Enforcing them for each forecast scenario can give a different schedule from enforcing them only at the mean forecast.

## Weather-aware operations and inverter-based integration {#topic-operations}

Our early studies in 2009–2010 examined the economic value of weather forecasts for integrated energy systems. For wind generation, we used an ensemble of numerical weather forecasts to construct possible power trajectories. A stochastic unit-commitment model then chose which generators to have available across those scenarios, allowing dispatch to respond to the wind that materialized. [Constantinescu et al. (2011)](https://doi.org/10.1109/TPWRS.2010.2048133)

Forecasts with the same expected output can imply different reserve requirements. We used time-adaptive conditional kernel density estimation to describe how the distribution of wind power changes with forecast conditions. The width of a prediction interval matters for bidding, as does its calibration. A nominal 90% interval should cover roughly nine out of ten comparable outcomes. [Bessa et al. (2012)](https://doi.org/10.1109/TSTE.2012.2200302)

Weather can also restrict conventional generation. At a cooling-constrained plant, uncertain intake conditions can limit output even when fuel is available. We incorporated those constraints into a stochastic water-management problem. In related work on solar generation, we used satellite observations to model spatial variation in irradiation. [Salazar et al. (2013)](https://doi.org/10.1016/j.apenergy.2013.05.077) · [Bilionis et al. (2014)](https://doi.org/10.1016/j.solener.2014.09.009)

<div class="project-callout">
  <h3>Limits of a schedule</h3>
  <p>Scenario-based scheduling can reserve capacity for a plausible shortfall. Whether frequency stays within bounds after a disturbance is a separate question that requires a dynamic model.</p>
</div>

## Propagating uncertainty through grid dynamics {#topic-stochastic}

When wind or load fluctuates over time, the system's present state depends on the history of the input. We represent the input by a stochastic process $z(t)$ and use it to drive the physical state $x(t)$.

<p class="mathjax-display">\[
d x(t) = f(x(t), z(t))\,dt,
\qquad
d z(t) = a(z(t))\,dt + B(z(t))\,dW_t,
\]</p>

The increments $dW_t$ introduce random variation in the input. Even if its distribution is known, the distribution of a generator's response must be computed. One approach is to simulate many trajectories. Another is to evolve an equation for the probability density. The latter can reduce the sampling cost, particularly when a small fraction of trajectories reach the region of interest. [Wang et al. (2015)](https://doi.org/10.1137/130940050)

A related scheduling study used batteries to accommodate uncertain generation. The schedule specifies a range of battery actions that can be taken as the forecast changes, subject to operating limits. [Li et al. (2016)](https://doi.org/10.1109/TSTE.2015.2497470)

<div class="project-callout">
  <h3>Reducing the stochastic model</h3>
  <p>Evolving a joint density over all grid variables is expensive. An equation for a few quantities is smaller, but terms involving the omitted variables must be approximated. A closure that reproduces the mean can still give an inaccurate probability in the tail.</p>
</div>

## Dynamics, sensitivities, and calibration {#topic-dynamics}

After a fault, generator frequencies depend on the initial dispatch, machine parameters, and the timing of switching events. A discrete adjoint computes how a scalar measure, such as the accumulated frequency violation, changes with many parameters in one backward calculation. Its jump conditions must account for switching in the discretized forward model. [Zhang et al. (2017)](https://doi.org/10.1109/TCSI.2017.2651683)

In PETSc we store selected points along the forward trajectory and use them in the backward solve. Parallel Krylov–Schwarz methods address a related cost by distributing the linear solves needed during a large dynamic simulation. [Abhyankar et al. (2017)](https://doi.org/10.1109/TSG.2016.2610863)

Generator inertia affects the rate of frequency change after a disturbance. A steady operating point alone carries little information about it. We used transient measurements to estimate inertia and quantify its posterior uncertainty. Centralized variational data assimilation extends calibration to a network model by fitting measurements across the system. [Petra et al. (2017)](https://doi.org/10.1109/TPWRS.2016.2625277) · [Attia et al. (2023)](https://arxiv.org/abs/2311.07676)

When the forward model has stochastic terms, two runs at the same parameters can give different trajectories. A proper scoring rule compares the predicted distribution with observations. This gives a fitting criterion even when matching a single simulated trajectory would depend on the particular random draw. [Constantinescu et al. (2020)](https://doi.org/10.1137/18M122073X)

<div class="project-media-card">
  <h3>Dynamic sensitivities and score-based calibration</h3>
  <div class="project-media-grid project-media-grid--tight">
    <figure class="project-media project-media--span-2">
      <a class="project-lightbox-link" href="{{ '/assets/images/projects/power-grid/petsc-adjoint-impl.png' | relative_url }}" data-lightbox-caption="PETSc saves points along the forward trajectory. The backward solve uses these states and the switching events to compute sensitivities." target="_blank" rel="noopener">
        <img src="{{ '/assets/images/projects/power-grid/petsc-adjoint-impl.png' | relative_url }}" alt="PETSc workflow for adjoint sensitivity analysis in power-system dynamics" />
      </a>
      <figcaption>PETSc saves points along the forward trajectory. The backward solve uses these states and the switching events to compute sensitivities.</figcaption>
    </figure>
    <figure class="project-media">
      <a class="project-lightbox-link" href="{{ '/assets/images/projects/power-grid/freq-9bus.png' | relative_url }}" data-lightbox-caption="The top panel shows generator frequencies after a fault in the 9-bus system. The middle panel accumulates violations of the frequency limits. The bottom panel shows how that measure changes with the initial generator dispatch." target="_blank" rel="noopener">
        <img src="{{ '/assets/images/projects/power-grid/freq-9bus.png' | relative_url }}" alt="Frequency violations and sensitivities on a 9-bus power-system example" />
      </a>
      <figcaption>The top panel shows generator frequencies after a fault in the 9-bus system. The middle panel accumulates violations of the frequency limits. The bottom panel shows how that measure changes with the initial generator dispatch.</figcaption>
    </figure>
    <figure class="project-media">
      <a class="project-lightbox-link" href="{{ '/assets/images/projects/power-grid/inverse-variogram-score.png' | relative_url }}" data-lightbox-caption="The variogram score compares differences between pairs of predicted values with the corresponding differences in the observations. Its minimum identifies the parameter value that fits best under this criterion." target="_blank" rel="noopener">
        <img src="{{ '/assets/images/projects/power-grid/inverse-variogram-score.png' | relative_url }}" alt="Variogram-score objective curve for a power-system inverse problem" />
      </a>
      <figcaption>The variogram score compares differences between pairs of predicted values with the corresponding differences in the observations. Its minimum identifies the parameter value that fits best under this criterion.</figcaption>
    </figure>
  </div>
</div>

<div class="project-callout">
  <h3>What the measurements can constrain</h3>
  <p>A fast gradient makes it practical to fit many parameters, but an accurate derivative may still be close to zero. If the measured transient barely responds to a parameter, estimating it more precisely requires different observations or another disturbance.</p>
</div>

## Security margins, extreme trajectories, and surrogate models {#topic-security}

A grid can return to equilibrium after a small perturbation and still experience a large frequency deviation on the way. Eigenvalues describe eventual growth or decay of the linearized modes. To quantify the worst amplification at a specified time, we compute

<p class="mathjax-display">\[
G(t) = \max_{\lVert \delta x_0 \rVert = 1} \lVert \delta x(t) \rVert,
\]</p>

where $\delta x(t)$ is the linearized response to an initial perturbation of unit norm. Even when all modes decay, their contributions can combine to give a large $G(t)$ over a finite interval. [Maldonado et al. (2023)](https://arxiv.org/abs/2302.10388)

For the nonlinear equations, we used trajectory sensitivities to search for extreme responses over an admissible parameter range. A trust-region method tests a local approximation against the dynamic simulation and restricts the search step when they disagree. At each time, the search estimates the largest or smallest response over the allowed parameters. Different parameter choices can give the extremes at different times. Estimating how likely it is also requires a probability model for the inputs. [Maldonado et al. (2022)](https://doi.org/10.1109/TPWRS.2022.3141372)

To estimate transmission-line failure probabilities, we evolved a reduced equation for the distribution of line energy in a system with correlated stochastic inputs. The probability of exceeding a specified threshold depends on the tail of that distribution. [Zhao et al. (2024)](https://arxiv.org/abs/2401.02555)

For a system with offshore wind, we combined line-rating estimates of differing accuracy and used conformal prediction to calibrate prediction intervals. A model trained on continuation power-flow calculations estimates the load margin, the additional demand the system can serve along a specified loading path before reaching its voltage-stability limit. This lets the operating calculation account for uncertainty in line capacity without repeating a full continuation-power-flow analysis for every trial decision. [Su et al. (2026)](https://doi.org/10.1109/TPWRS.2026.3685097)

<div class="project-media-card">
  <h3>Transient growth and extreme trajectories</h3>
  <div class="project-media-grid project-media-grid--tight">
    <figure class="project-media">
      <a class="project-lightbox-link" href="{{ '/assets/images/projects/power-grid/caseNE-growth.png' | relative_url }}" data-lightbox-caption="Maximum amplification of an initial perturbation in the New England 39-bus system. At higher loading, the perturbation can grow substantially before it decays." target="_blank" rel="noopener">
        <img src="{{ '/assets/images/projects/power-grid/caseNE-growth.png' | relative_url }}" alt="Optimal transient growth for the New England 39-bus power system" />
      </a>
      <figcaption>Maximum amplification of an initial perturbation in the New England 39-bus system. At higher loading, the perturbation can grow substantially before it decays.</figcaption>
    </figure>
    <figure class="project-media">
      <a class="project-lightbox-link" href="{{ '/assets/images/projects/power-grid/neweng-gen30f.png' | relative_url }}" data-lightbox-caption="Estimated minimum frequency deviation at bus 30 of the New England system, in per unit, at each time after a fault. The black curve is the trust-region estimate. The dashed curves show the minima found by sampling increasing numbers of trajectories." target="_blank" rel="noopener">
        <img src="{{ '/assets/images/projects/power-grid/neweng-gen30f.png' | relative_url }}" alt="Trust-region extreme trajectory comparison with Monte Carlo on the New England test system" />
      </a>
      <figcaption>Estimated minimum frequency deviation at bus 30 of the New England system, in per unit, at each time after a fault. The black curve is the trust-region estimate. The dashed curves show the minima found by sampling increasing numbers of trajectories.</figcaption>
    </figure>
  </div>
</div>

<div class="project-media-card">
  <h3>Dynamic line ratings and load margin</h3>
  <div class="project-media-grid project-media-grid--tight">
    <figure class="project-media project-media--span-2">
      <a class="project-lightbox-link" href="{{ '/assets/images/projects/power-grid/dlr-framework.png' | relative_url }}" data-lightbox-caption="The offline calculation combines line-rating estimates and trains a model of load margin. During operation, measurements update the line ratings, and the optimization limits the probability of a margin shortfall." target="_blank" rel="noopener">
        <img src="{{ '/assets/images/projects/power-grid/dlr-framework.png' | relative_url }}" alt="Workflow for multi-fidelity dynamic line rating and load-margin enhancement" />
      </a>
      <figcaption>The offline calculation combines line-rating estimates and trains a model of load margin. During operation, measurements update the line ratings, and the optimization limits the probability of a margin shortfall.</figcaption>
    </figure>
    <figure class="project-media">
      <a class="project-lightbox-link" href="{{ '/assets/images/projects/power-grid/dlr-load-margin.png' | relative_url }}" data-lightbox-caption="Predicted load margins and their calibrated uncertainty intervals. The lower end of an interval matters when an operator must maintain a specified margin." target="_blank" rel="noopener">
        <img src="{{ '/assets/images/projects/power-grid/dlr-load-margin.png' | relative_url }}" alt="Predicted load margins with calibrated uncertainty intervals" />
      </a>
      <figcaption>Predicted load margins and their calibrated uncertainty intervals. The lower end of an interval matters when an operator must maintain a specified margin.</figcaption>
    </figure>
    <figure class="project-media">
      <p class="mathjax-display">\[
\mathbb{P}\!\left(\lambda \ge \lambda_{\min}\right) \ge 1-\alpha
\]</p>
      <figcaption>The required margin is λ<sub>min</sub>. The probability that the available load margin λ falls below it must be at most α.</figcaption>
    </figure>
  </div>
</div>
## Lessons learned {#lessons}

- For commitment and reserves, the forecast must describe sustained shortfalls as well as average production. A schedule can only account for the events represented in its scenarios.
- For dynamic security, specify both the deviation of concern and the time interval. Eventual decay does not bound the size of an earlier excursion.
- For calibration, transient data must contain information about the parameters being fitted. Adjoint and parallel solvers reduce the cost of the fit.
- For a surrogate estimate of load margin, check interval coverage under the operating conditions in which the estimate will be used. An accurate mean prediction can still underestimate the risk of a low margin.

## Funding {#funding}

- U.S. Department of Energy, Office of Science, Office of Advanced Scientific Computing Research (ASCR) and the Scientific Discovery through Advanced Computing (SciDAC) FASTMath Institute program (FASTMath), and the SciDAC ASCR-OE (Office of Electricity) partnership.
- {{ site.data.funding.pioneer }}.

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

## Related pages

- [Projects index]({{ '/pages/projects' | relative_url }})
- [Publications]({{ '/pages/publications' | relative_url }})
- [Data assimilation project]({{ '/pages/project-data-assimilation' | relative_url }})
- [Time integration project]({{ '/pages/project-time-integration' | relative_url }})

## References {#references}

### Weather-aware operations and inverter-based integration

<ul class="pub-list">
  {%- assign p = site.data.publications | where: "id", "constantinescu-2011-a-computational-framework-for-uncertainty-quantification" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
  {%- assign p = site.data.publications | where: "id", "bessa-2012-time-adaptive-conditional-kernel-density-estimation" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
  {%- assign p = site.data.publications | where: "id", "salazar-2013-stochastic-optimization-approach-to-water-management" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
</ul>

### Stochastic uncertainty models

<ul class="pub-list">
  {%- assign p = site.data.publications | where: "id", "wang-2015-probabilistic-density-function-method-for-stochastic" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
</ul>

### Dynamics, sensitivities, and calibration

<ul class="pub-list">
  {%- assign p = site.data.publications | where: "id", "zhang-2017-discrete-adjoint-sensitivity-analysis-of-power" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
  {%- assign p = site.data.publications | where: "id", "petra-2017-a-bayesian-approach-for-parameter-estimation" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
  {%- assign p = site.data.publications | where: "id", "constantinescu-2020-statistical-treatment-of-inverse-problems-constrained" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
  {%- assign p = site.data.publications | where: "id", "attia-2023-centralized-calibration-of-power-system-dynamic" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
</ul>

### Security margins, reliability, and surrogate models

<ul class="pub-list">
  {%- assign p = site.data.publications | where: "id", "maldonado-2022-trust-region-approximation-of-extreme-trajectories-in" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
  {%- assign p = site.data.publications | where: "id", "maldonado-2023-computationally-efficient-power-system-maximum-transient" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
  {%- assign p = site.data.publications | where: "id", "zhao-2024-data-driven-estimation-of-failure-probabilities-in" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
  {%- assign p = site.data.publications | where: "id", "su-2026-multi-fidelity-dynamic-line-rating-fusion-for" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
</ul>
