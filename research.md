---
layout: default
title: Research Activity
permalink: /research/
---
<p class="muted">From my MSc to my postdoctoral research, newest first. The text lives in <code>_data/research.yml</code>.</p>

<ul class="timeline">
{% for r in site.data.research %}
  <li>
    <div class="when">{{ r.when }}</div>
    <h3>{{ r.title }}</h3>
    <p class="where">{{ r.where }}{% if r.group %}<br>{{ r.group }}{% endif %}{% if r.thesis %}<br>Thesis: <em>{{ r.thesis }}</em>{% endif %}</p>
    <ul>{% for pt in r.points %}<li>{{ pt | markdownify | remove: "<p>" | remove: "</p>" }}</li>{% endfor %}</ul>
  </li>
{% endfor %}
</ul>
