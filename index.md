---
layout: default
title: About me
---
<section class="hero">
  <img src="{{ site.author.photo | relative_url }}" alt="Photo of {{ site.author.name }}" width="200" height="200">
  <div>
    <h1>{{ site.author.name }}</h1>
    <p class="role">{{ site.tagline }} · {{ site.author.location }}</p>
    <div class="pill-links">
      <a href="https://orcid.org/{{ site.author.orcid }}">ORCID</a>
      <a href="https://scholar.google.com/citations?user={{ site.author.scholar }}">Google Scholar</a>
      <a href="https://github.com/{{ site.author.github }}">GitHub</a>
      <a href="https://linkedin.com/in/{{ site.author.linkedin }}">LinkedIn</a>
      <a href="mailto:{{ site.author.emails[0] }}">Email</a>
    </div>
  </div>
</section>

<!-- Everything below is plain Markdown: edit the text freely. -->

I study how the microscopic electronic structure of materials decides their magnetic, multiferroic, optical and thermoelectric properties. I combine **Density Functional Theory**, **Time-Dependent Density Functional Theory**, **Monte Carlo simulations**, **Green's-function methods** and **machine learning**. I develop open-source scientific software for high-performance computers.

During my **PhD at IIT Roorkee**, I used first-principles calculations to explain spin reorientation in complex oxides, and I developed [ETHER](https://github.com/mukkelian/Ether), an open-source Monte Carlo package that connects first-principles results to finite-temperature behaviour.

As a **postdoctoral researcher at the Max-Born-Institut in Berlin**, I moved to light–matter interaction. I developed NLIME, an FFT-based solver for the nonlinear Maxwell equations that uses response functions from time-dependent DFT, applied neural networks to predict optical properties, and built and managed a 16-node computing cluster.

I enjoy turning physical questions into fast, tested and well-documented code, and I aim to teach physics through computation.

## Research interests

<ul class="tags">
  <li>Magnetism &amp; multiferroics</li>
  <li>Strongly correlated oxides</li>
  <li>Heterostructures &amp; 2D materials</li>
  <li>DFT + Monte Carlo</li>
  <li>TDDFT &amp; light–matter interaction</li>
  <li>Computational electrodynamics</li>
  <li>Machine learning for materials</li>
  <li>Scientific software &amp; HPC</li>
</ul>

## Skills

<dl class="skills">
  <dt>Programming</dt><dd>Python (NumPy, SciPy, pandas, matplotlib), Fortran, C/C++, Bash, SQL</dd>
  <dt>Parallel computing &amp; HPC</dt><dd>MPI, OpenMP; Linux cluster set-up and administration, BeeGFS, InfiniBand, IPMI</dd>
  <dt>Electronic structure</dt><dd>VASP, Quantum ESPRESSO, WIEN2k, SIESTA, ELK, Gaussian; TDDFT, GGA+U+SOC, non-collinear magnetism</dd>
  <dt>Statistical methods</dt><dd>Monte Carlo (Metropolis, parallel tempering, overrelaxation), double-time Green's functions</dd>
  <dt>Machine learning</dt><dd>PyTorch, scikit-learn; neural networks (DNN, CNN, GNN), random forest, XGBoost</dd>
  <dt>Software practice</dt><dd>Git/GitHub, CI/CD, Docker, documentation</dd>
</dl>

## Education

- **PhD**, Computational Condensed Matter Physics, IIT Roorkee, India (2017–2023)
- **MSc**, Physics, IIT Bhubaneswar, India (2014–2016)
- **BSc**, Mathematics, University of Allahabad, India (2011–2013)

## Awards

- GATE 2017: All India Rank 175
- JAM 2014: All India Rank 666

## Languages

Hindi and Bhojpuri (native), English (fluent), German (B1, certified)
