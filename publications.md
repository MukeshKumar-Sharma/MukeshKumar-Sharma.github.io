---
layout: default
title: Publications
permalink: /publications/
---
{% assign s = site.data.scholar %}
{% include link_items.html %}
<p class="pill-links">
{% for l in link_labels %}{% if l == "Google Scholar" or l == "ORCID" or l == "Scopus" %}  <a href="{{ link_urls[forloop.index0] }}">{{ l }}{% if l == "ORCID" %} {{ link_texts[forloop.index0] | remove: "orcid.org/" }}{% else %} profile{% endif %}</a>
{% endif %}{% endfor %}</p>

<div class="card">
  <div class="metrics">
    <div class="metric"><span class="num">{{ s.metrics.citations }}</span><span class="lbl">Citations</span></div>
    <div class="metric"><span class="num">{{ s.metrics.h_index }}</span><span class="lbl">h-index</span></div>
    <div class="metric"><span class="num">{{ s.metrics.i10_index }}</span><span class="lbl">i10-index</span></div>
    <div class="metric"><span class="num">{{ s.publications | size }}</span><span class="lbl">Publications</span></div>
  </div>
  {% assign maxc = 1 %}
  {% for c in s.citations_per_year %}{% if c.count > maxc %}{% assign maxc = c.count %}{% endif %}{% endfor %}
  <figure class="chart" aria-label="Citations per year">
    <div class="chart-bars">
      {% for c in s.citations_per_year %}
        {% assign h = c.count | times: 100 | divided_by: maxc %}
        <div class="chart-col"><div class="chart-bar" style="height: {{ h }}%" title="{{ c.year }}: {{ c.count }} citations"><span>{{ c.count }}</span></div></div>
      {% endfor %}
    </div>
    <div class="chart-years">{% for c in s.citations_per_year %}<span>{{ c.year }}</span>{% endfor %}</div>
  </figure>
  <p class="muted small" style="margin:.4rem 0 0">Citations per year. Updated automatically every week from {{ s.source }} (last update: {{ s.updated }}).</p>
</div>

<ol class="pub-list">
{% for p in s.publications %}
  <li>
    <div class="pub-title">{% if p.url and p.url != "" %}<a href="{{ p.url }}">{{ p.title }}</a>{% else %}{{ p.title }}{% endif %}</div>
    <div class="pub-meta">{{ p.authors | replace: "M Sharma", "<strong>M Sharma</strong>" | replace: "MK Sharma", "<strong>MK Sharma</strong>" }}</div>
    <div class="pub-meta"><em>{{ p.venue }}</em>{% if p.year %} ({{ p.year }}){% endif %}{% if p.note %}<span class="badge">{{ p.note }}</span>{% endif %}</div>
    <div class="pub-links">
      {% if p.citations > 0 %}<span class="muted small">Cited by {{ p.citations }}</span> · {% endif %}
      {% if p.url and p.url != "" %}<a href="{{ p.url }}">{% if p.url contains "arxiv" %}arXiv{% else %}DOI{% endif %}</a>{% endif %}
      {% if p.pdf %}<a href="{{ p.pdf }}">PDF</a>{% endif %}
    </div>
  </li>
{% endfor %}
</ol>
