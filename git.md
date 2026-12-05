---
layout: default
title: My Git
permalink: /git/
---
<p>Open-source scientific software I develop and maintain. All repositories are on
<a href="https://github.com/{{ site.author.github }}">github.com/{{ site.author.github }}</a>.
This list updates automatically every week.</p>

<h2>Featured: ETHER</h2>
<div class="card">
  <p style="margin-top:0"><strong><a href="https://github.com/mukkelian/Ether">ETHER</a></strong>: an efficient tool for Monte Carlo simulations of magnetic systems
  (<a href="https://arxiv.org/abs/2603.07569">arXiv:2603.07569</a>).</p>
  <ul>
    <li>Fortran with hybrid MPI + OpenMP parallelism for multi-node HPC runs</li>
    <li>Ising, Heisenberg and XYZ models with anisotropic exchange, Dzyaloshinskii–Moriya interaction, single-ion anisotropy and Zeeman field</li>
    <li>Metropolis, parallel tempering and overrelaxation algorithms</li>
    <li>Reads VASP structures and TB2J exchange parameters; outputs energy, magnetisation, specific heat, susceptibility and Binder cumulant with error bars</li>
  </ul>
</div>

<h2>All repositories</h2>
<div class="grid">
{% for r in site.data.repos.repos %}
  <div class="card repo">
    <h3><a href="{{ r.url }}">{{ r.name }}</a></h3>
    <p>{{ r.description | default: "No description yet." }}</p>
    <div class="repo-meta">
      {% if r.language != "" %}<span>{{ r.language }}</span>{% endif %}
      <span>★ {{ r.stars }}</span>
      {% if r.updated != "" %}<span>Updated {{ r.updated }}</span>{% endif %}
    </div>
  </div>
{% endfor %}
</div>
