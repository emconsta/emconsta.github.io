---
layout: default
title: Quark–Gluon Imaging and the Limits of Inference
description: What individual scattering events reveal about quark and gluon distributions, and which features remain invisible to Compton scattering.
---

{% assign events = site.data.publications | where: "id", "barry-2026-event-level-qcd-inference-framework-for-quark" | first %}
{% assign shadows = site.data.publications | where: "id", "cloet-2026-quantifying-the-shadow-ambiguity-in-deeply-virtual-compton-scattering" | first %}

# Quark–Gluon Imaging and the Limits of Inference

<div class="project-overview">
<p class="project-overview__lead">Scattering experiments record particles emerging from a collision. We use those measurements to infer how quarks and gluons share momentum inside a proton or neutron. Individual events carry information that is lost when they are grouped into bins. Some features of the nucleon, however, leave the scattering amplitude unchanged. We study both sources of uncertainty and how to distinguish them.</p>
</div>

<nav class="project-nav" aria-label="Quark–gluon imaging sections">
  <a href="#events">Individual events</a>
  <a href="#shadows">Shadow distributions</a>
  <a href="#lessons">Lessons learned</a>
  <a href="#funding">Funding</a>
  <a href="#references">References</a>
</nav>

## Fitting individual scattering events {#events}

In deep inelastic scattering, an electron transfers energy and momentum to a proton or neutron. The scattering rate depends on the parton distributions, which describe how the nucleon's momentum is shared among its quarks and gluons. Two distributions can predict the same number of events in a bin even when one predicts more events near its lower edge and the other near its upper edge. The event-level fit evaluates the likelihood at the measured kinematics of each event, without binning. [Barry et al. (2026)](https://arxiv.org/abs/{{ events.arxiv }})

{% include project-figure.html
   src="/assets/images/projects/quark-gluon-imaging/scattering-events.webp"
   portrait=true
   alt="Dots mark individual simulated electron–proton and electron–neutron events. Colored rectangles group them into bins in x and Q squared."
caption="Each panel shows 10,000 simulated events. Bjorken x gives the momentum-fraction variable, and Q² is the squared momentum transfer. The color of each rectangle gives its event count. The dots retain the locations of the individual events." %}

We tested the two fits using simulated events and an ideal detector. Both fits varied the same six parameters describing the gluon and the valence up- and down-quark distributions. With 10,000 simulated proton events, the median relative distance between the fitted and true differential cross sections was 3.79% for a histogram fit and 2.47% for an event-level fit, evaluated at Q² = 10 GeV². For experimental data, the likelihood would also have to account for the detector's acceptance and resolution.

## Which changes are invisible to Compton scattering? {#shadows}

Deeply virtual Compton scattering probes generalized parton distributions (GPDs), which relate momentum sharing to the spatial structure of the nucleon. The measured scattering process depends on *Compton form factors*, weighted integrals of the GPDs. An increase in one part of a distribution can cancel a decrease elsewhere and leave the integrals unchanged. Such a change is called a *shadow*. [Cloët et al. (2026)](https://arxiv.org/abs/{{ shadows.arxiv }})

We express the real and imaginary parts of the form factors as a linear map of the input distribution. An exact shadow lies in the null space of this map. In a numerical calculation, a small change in a form factor is also hard to distinguish from numerical error. We examined which changes could be resolved at one or several momentum scales, both for direct GPD inputs and for GPDs constructed from double distributions.

{% include project-figure.html
   src="/assets/images/projects/quark-gluon-imaging/constrained-directions.webp"
   portrait=true
   alt="A grid of grayscale maps shows bright diagonal bands in two quark channels and mostly dark regions in the other channels."
caption="The columns show four parton channels. The rows vary the input representation or scale information. Brighter shading means the form factors constrain a larger fraction of the local variation at the numerical precision of the calculation. The diagonal bands follow x = ±ξ, where ξ measures the longitudinal momentum asymmetry. White also marks points with negligible input variation." %}

At the numerical precision of these tests, the strongest quark constraints lie near the diagonals. When we treat the computed map as exact, many more directions appear recoverable in the finite double-distribution basis. A claim about how much of a distribution the data determine therefore needs to specify both the basis and the precision.

## Lessons learned {#lessons}

Retaining the individual events reduced the error in the synthetic scattering study. An exact shadow presents a different experimental question. More precise measurements of the same integrals still leave that change in the distribution undetermined. To constrain it, we need an observable that responds to the change.

## Funding {#funding}

- U.S. Department of Energy, Office of Science, SciDAC [FASTMath Institute](https://sites.google.com/lbl.gov/scidacfastmathinstitute/home).
- U.S. Department of Energy, Office of Science, SciDAC partnership between Advanced Scientific Computing Research and Nuclear Physics (ASCR–NP).
- U.S. Department of Energy, Office of Nuclear Physics, Quark-Gluon Tomography Topical Collaboration, award DE-SC0023646.

## References {#references}

<ul class="pub-list">
  {% include publication.html pub=events %}
  {% include publication.html pub=shadows %}
</ul>
