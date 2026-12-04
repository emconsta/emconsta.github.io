---
layout: default
title: Coherent Control of Materials with Optimal Transport
description: Designing time-dependent fields to steer a vibrational oscillator and a simulated bismuth phonon toward specified motion in phase space.
---

{% assign control = site.data.publications | where: "id", "george-2026-coherent-control-in-phase-space" | first %}

# Coherent Control of Materials with Optimal Transport

<div class="project-overview">
<p class="project-overview__lead">A vibrating atom passes through the same position moving in opposite directions. To specify the motion we want to produce, we therefore describe it in phase space, where each point records both position and momentum. We design a time-dependent field that brings a simulated system close to a target distribution of these points. This allows us to prescribe an orbit even when the timing along it is unimportant.</p>
</div>

<nav class="project-nav" aria-label="Materials control sections">
  <a href="#orbits">Choosing an orbit</a>
  <a href="#bismuth">Driving bismuth</a>
  <a href="#lessons">Lessons learned</a>
  <a href="#code">Code and data</a>
  <a href="#funding">Funding</a>
  <a href="#references">Reference</a>
</nav>

## Choosing an orbit in phase space {#orbits}

We first consider a Morse oscillator, a model of a vibrating molecular bond. Sampling the motion once per period of a background drive gives a Poincaré map. A regular orbit traces a closed curve on this map. We choose one such curve and seek an additional field that moves the oscillator from its initial orbit to the chosen one. [George et al. (2026)](https://arxiv.org/abs/{{ control.arxiv }})

To measure the discrepancy, we project the simulated and target points onto a line, sort their positions, and compare corresponding pairs. Repeating the calculation along many directions estimates the sliced Wasserstein distance between the two distributions. We differentiate this objective through the equations of motion to adjust the amplitudes, frequencies, and phases of the control field.

{% include project-figure.html
   src="/assets/images/projects/coherent-control-materials/morse-orbits.webp"
   alt="Two position–momentum plots compare oscillator orbits after control with targets shown in green and blue. Insets show the applied fields."
caption="The orange points sample 1,000 periods of the background drive after the control field is switched off. On the left the oscillator follows the green target closely. On the right it must cross a chaotic region to reach the blue target, and the final orbit agrees only approximately." %}

## Field strength and the number of frequencies in bismuth {#bismuth}

In the bismuth model, a collective lattice vibration, or phonon, loses energy through damping. The target is a trajectory that moves between the two potential wells. We first fit a 50-mode drive to reproduce its distribution in phase space. We ask whether other fields can reproduce the same distribution of positions and velocities over the observation interval.

We penalized the time integral of the squared drive strength, a measure of fluence. The optimized field reproduced the inter-well oscillations with about 24% less fluence than this 50-mode baseline. A separate calculation penalized the amplitudes of the Fourier modes. It gave fields with just two or three oscillating modes, compared with 50 in the reference. Both sparse fields required more fluence than the reference field.

{% include project-figure.html
   src="/assets/images/projects/coherent-control-materials/bismuth-protocols.webp"
   portrait=true
   alt="Four rows pair simulated bismuth position–velocity trajectories on the left with the fields producing them on the right."
caption="Gray points show the target motion. Each row pairs a simulated trajectory (left) with its drive (right). From top to bottom the drives are the reference (blue), the lower-fluence solution (green), and the two- and three-mode solutions (magenta and orange)." %}

## Lessons learned {#lessons}

Two trajectories can visit the same region of phase space at different times and still fit the same distribution. An experiment that requires the vibration to pass through a particular point at a prescribed time would need to include that condition in the objective. The bismuth calculations show that reducing the number of frequencies can increase the energy required. Which field is feasible will depend on the experimental apparatus.

## Code and data {#code}

The companion repository contains the driving protocols, reference distributions, and code for reproducing the figures. [OptimProtocols on GitHub](https://github.com/Dirivian/OptimProtocols)

## Funding {#funding}

- {{ site.data.funding.pioneer }}.
- U.S. Department of Energy, Advanced Scientific Computing Research, Microelectronics Science Research Center project BIA.
- U.S. Department of Energy, Office of Science, SciDAC [FASTMath Institute](https://sites.google.com/lbl.gov/scidacfastmathinstitute/home).
- U.S. Department of Energy, Office of Basic Energy Sciences, Center for Nanoscale Materials, contract DE-AC02-06CH11357.

## Reference {#references}

<ul class="pub-list">
  {% include publication.html pub=control %}
</ul>
