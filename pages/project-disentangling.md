---
layout: default
title: "Project: Disentangled latent spaces"
description: "Generative models that separate variation associated with measured physical properties from residual variation in images and inferred fields."
---

# Disentangled latent spaces (AI and SciML)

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
    Two simulated dark-matter halos can have the same mass and concentration and still look different. We develop generative models in which a few internal coordinates track measured quantities such as mass. Other coordinates describe the variation that remains. We use this separation to study halo structure and to estimate unknown source fields from observations.
  </p>
  <div class="project-overview__meta">
    <span class="pill">Generative modeling</span>
    <span class="pill">Cosmology and Bayesian inverse problems</span>
  </div>
</div>

<nav class="project-nav" aria-label="Disentangled latent spaces sections">
  <a href="#motivation">Motivation</a>
  <a href="#idea">Basic idea</a>
  <a href="#auxvae">Aux-VAE</a>
  <a href="#dlcfm">DL-CFM</a>
  <a href="#deep-priors">Deep priors</a>
  <a href="#related-pages">Related pages</a>
  <a href="#references">References</a>
</nav>

<div class="cards project-key-grid">
  <article class="card project-key-card">
    <h3 class="card__title">Aux-VAE</h3>
    <p class="card__desc">Use known physical variables during training to give selected coordinates of a variational autoencoder a measurable interpretation.</p>
  </article>
  <article class="card project-key-card">
    <h3 class="card__title">DL-CFM</h3>
    <p class="card__desc">Hold the guided coordinates fixed and sample the remaining coordinates to study how much halo morphology varies at a given mass and concentration.</p>
  </article>
  <article class="card project-key-card">
    <h3 class="card__title">Deep priors</h3>
    <p class="card__desc">Use measurements of a system’s response to estimate which of the fields a generator can produce are compatible with the data.</p>
  </article>
</div>

## Motivation {#motivation}

A generative model represents each image by a smaller set of numbers, its *latent coordinates*. An ordinary autoencoder can reconstruct an image accurately even if changes to mass, concentration, and shape are mixed across many coordinates. That makes it difficult to vary one known physical property while holding the others fixed.

During training, our models use auxiliary measurements to guide a subset of coordinates. For example, we can generate several halo maps at fixed values of the guided coordinates and examine which differences in shape remain.

## Guided and residual coordinates {#idea}

A simple form of the generative model is

<p class="mathjax-display">\[
z = \bigl(z_{\mathrm{aux}}, z_{\mathrm{rec}}\bigr),
\qquad
z_{\mathrm{aux}} \mid u \sim \mathcal{N}(u, \tau^2 I),
\qquad
z_{\mathrm{rec}} \sim \mathcal{N}(0, I),
\qquad
x = G_{\theta}(z_{\mathrm{aux}}, z_{\mathrm{rec}}).
\]</p>

Here $u$ contains the measured auxiliary variables. The conditional prior encourages $z_{\mathrm{aux}}$ to track $u$, with $\tau$ setting the tolerance. The generator $G_\theta$ uses this block and the residual coordinates $z_{\mathrm{rec}}$ to produce a field or image $x$. A strong association between a coordinate and a measured quantity can be tested on held-out examples. By itself it does not establish that the quantity causes the image feature.

A related study examines when a neural network can efficiently represent a function built by repeated composition. The comparison with neural tangent kernel regression concerns sample requirements. We discuss that result on the [Agentic AI and Learning page]({{ '/pages/project-agentic-ai-learning' | relative_url }}).

## Aux-VAE and the interpretation of learned coordinates {#auxvae}

Aux-VAE introduces the split in a variational autoencoder. The encoder estimates latent coordinates from the input, and the decoder reconstructs the input from those coordinates. During training, a conditional prior and penalties for misalignment and unwanted correlations tie the first coordinates to specified variables. The remaining coordinates can carry information needed for reconstruction.

We evaluate reconstruction and alignment separately. In the scientific-image experiments, we vary one coordinate at a time to see what changes in the generated image, then compare that coordinate with the known input across examples.

<div class="project-media-card">
  <h3>Changing one coordinate at a time</h3>
  <div class="project-media-grid project-media-grid--tight">
    <figure class="project-media">
      <img src="{{ '/assets/images/projects/disentangling/auxvae-latent-traversal.png' | relative_url }}" alt="Latent traversal for Aux-VAE on the scientific image dataset" />
      <figcaption>Generated images as individual coordinates vary. Within each sequence, the other coordinates are held fixed.</figcaption>
    </figure>
    <figure class="project-media">
      <img src="{{ '/assets/images/projects/disentangling/auxvae-z-vs-u.png' | relative_url }}" alt="Scatter plots between auxiliary variables and learned Aux-VAE latent coordinates" />
      <figcaption>Scatter plots of auxiliary variables against learned coordinates. The spread shows how closely a coordinate tracks its intended variable across examples.</figcaption>
    </figure>
  </div>
</div>

## DL-CFM and the structure of dark-matter halos {#dlcfm}

Variational autoencoders can smooth fine spatial structure. In disentangled latent conditional flow matching (DL-CFM), we retain the guided and residual coordinates and train a flow model to generate the images.

Our application uses simulated thermal Sunyaev–Zel'dovich maps, which trace electron pressure integrated along the line of sight. The halo mass and concentration come from the simulation and serve as training labels. We guide two coordinates with those values. Sampling unusual values of the residual coordinates then lets us examine morphologies that are uncommon even among halos of similar mass and concentration. Such a map is a candidate for inspection. Its appearance alone does not distinguish a disturbed system from an artifact.

<div class="project-media-card">
  <h3>Halo properties and residual variation</h3>
  <div class="project-media-grid project-media-grid--tight">
    <figure class="project-media">
      <img src="{{ '/assets/images/projects/disentangling/dlcfm-latent-u-scatter.png' | relative_url }}" alt="Guided DL-CFM latent coordinates aligned with halo mass and concentration" />
      <figcaption>The two guided coordinates are compared with the simulated halo mass and concentration.</figcaption>
    </figure>
    <figure class="project-media">
      <img src="{{ '/assets/images/projects/disentangling/dlcfm-outlier-tail.png' | relative_url }}" alt="Dark matter halo samples from residual-latent tails in DL-CFM" />
      <figcaption>Samples from the tail of the residual distribution with both guided coordinates held fixed. Differences among the maps show the range of shapes generated at those settings.</figcaption>
    </figure>
  </div>
</div>

## Deep priors for inverse problems {#deep-priors}

For an inverse problem we observe a system's response and want to infer the field that produced it. We use the trained generator as a prior over possible fields. The observations update both the named physical parameters and the residual coordinates. Coordinates that are independent under the prior may become correlated after conditioning on the same observations.

In the elliptic heat-equation example, we estimate an unknown heat source from temperature observations over part of the domain. We compute a maximum a posteriori estimate in latent space and use Markov chain Monte Carlo to sample other plausible sources. The posterior mean gives a reconstruction. Its pointwise standard deviation measures how much the estimated source can vary given the data and the assumed prior. If the generator cannot represent the true source, a narrow posterior can still give a poor reconstruction.

<div class="project-callout">
  <h3>Software</h3>
  <p>Emil Constantinescu is the lead developer of the software used for the inverse-problem experiments. <a href="https://github.com/emconsta/DeepGenPrior">DeepGenPrior</a></p>
</div>

<div class="project-media-card">
  <h3>Reconstructing an unknown source</h3>
  <div class="project-media-grid project-media-grid--tight">
    <figure class="project-media">
      <img src="{{ '/assets/images/projects/disentangling/deep-prior-source-true.png' | relative_url }}" alt="Ground-truth source field for the inverse-problem example" />
      <figcaption>Ground-truth source field used in the inverse-problem study.</figcaption>
    </figure>
    <figure class="project-media">
      <img src="{{ '/assets/images/projects/disentangling/deep-prior-source-post-mean.png' | relative_url }}" alt="Posterior mean field from the disentangled deep prior" />
      <figcaption>Posterior mean field recovered with the disentangled deep prior.</figcaption>
    </figure>
    <figure class="project-media">
      <img src="{{ '/assets/images/projects/disentangling/deep-prior-source-post-std.png' | relative_url }}" alt="Posterior standard deviation field from the disentangled deep prior" />
      <figcaption>Posterior standard deviation, showing where uncertainty remains concentrated after assimilation of the observations.</figcaption>
    </figure>
    <figure class="project-media">
      <img src="{{ '/assets/images/projects/disentangling/deep-prior-source-data-fit.png' | relative_url }}" alt="Observed-versus-predicted data fit for the disentangled deep prior" />
      <figcaption>Predictions from the inferred source compared with the observations used in the fit.</figcaption>
    </figure>
  </div>
</div>

## Related pages {#related-pages}

- [Projects index]({{ '/pages/projects' | relative_url }})
- [AI and scientific machine learning]({{ '/pages/sciml' | relative_url }})
- [Uncertainty quantification & data assimilation]({{ '/pages/data-assimilation' | relative_url }})

## References {#references}

<ul class="pub-list">
  {%- assign p = site.data.publications | where: "id", "ganguli-2025-enhancing-interpretability-in-generative-modeling-statistically" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
  {%- assign p = site.data.publications | where: "id", "ganguli-2026-uncovering-physical-drivers-of-dark-matter" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
  {%- assign p = site.data.publications | where: "id", "ganguli-2026-disentangled-deep-priors-for-bayesian-inverse" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
  {%- assign p = site.data.publications | where: "id", "ganguli-2027-function-space-dichotomy-for-compositional-learning" | first -%}
  {%- if p -%}{%- include publication.html pub=p -%}{%- endif -%}
</ul>
