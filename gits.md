---
layout: default
title: My Gits
permalink: /gits/
---
{% assign R = site.data.repos %}
{% assign gh = site.data.links.github | append: "" | strip %}
{% assign ghd = gh | downcase %}
<!-- Write your own introduction for this page below (plain Markdown). -->



<!-- End of your introduction. Everything below is filled in automatically from GitHub. -->
{% if gh != "" and ghd != "none" %}
<p>Open-source projects on
<a href="{{ gh }}">{{ gh | remove_first: "https://" | remove_first: "http://" }}</a>.</p>
{% endif %}

{% if R.featured and R.featured.size > 0 %}
<h2>Featured</h2>
<div class="grid featured">
{% for r in R.featured %}
  <div class="card repo">
    <h3><a href="{{ r.url }}">{{ r.name }}</a></h3>
    <p>{{ r.description | default: "No description yet." }}</p>
    {% if r.topics and r.topics.size > 0 %}<ul class="tags">{% for t in r.topics %}<li>{{ t }}</li>{% endfor %}</ul>{% endif %}
    <div class="repo-meta">
      {% if r.language != "" %}<span>{{ r.language }}</span>{% endif %}
      <span>★ {{ r.stars }}</span>
      {% if r.homepage != "" %}<a href="{{ r.homepage }}">Website</a>{% endif %}
    </div>
  </div>
{% endfor %}
</div>
{% endif %}

{% if R.repos and R.repos.size > 0 %}
<h2>All repositories</h2>
<div class="grid">
{% for r in R.repos %}
  <div class="card repo">
    <h3><a href="{{ r.url }}">{{ r.name }}</a></h3>
    <p>{{ r.description | default: "No description yet." }}</p>
    {% if r.topics and r.topics.size > 0 %}<ul class="tags">{% for t in r.topics %}<li>{{ t }}</li>{% endfor %}</ul>{% endif %}
    <div class="repo-meta">
      {% if r.language != "" %}<span>{{ r.language }}</span>{% endif %}
      <span>★ {{ r.stars }}</span>
      {% if r.homepage != "" %}<a href="{{ r.homepage }}">Website</a>{% endif %}
      {% if r.updated != "" %}<span>Updated {{ r.updated }}</span>{% endif %}
    </div>
  </div>
{% endfor %}
</div>
<p class="muted small">Last updated from GitHub: {{ R.updated }}.</p>
{% else %}
<p class="muted">Repositories will appear here after the first automatic update from GitHub.</p>
{% endif %}
