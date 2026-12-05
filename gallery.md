---
layout: default
title: Gallery
permalink: /gallery/
---
{% assign exts = ".jpg,.jpeg,.png,.webp,.gif,.JPG,.JPEG,.PNG" | split: "," %}
{% assign photos = site.static_files | where_exp: "f", "f.path contains '/assets/gallery/'" %}
{% assign listed = site.data.gallery | sort: "date", "first" | reverse %}
{% assign shown = "" %}{% assign n = 0 %}
<div class="gallery">
{% for g in listed %}
  {% for f in photos %}{% if f.name == g.file %}
  <figure>
    <a href="{{ f.path | relative_url }}"><img src="{{ f.path | relative_url }}" alt="{{ g.caption | escape }}" loading="lazy"></a>
    <figcaption>{{ g.caption }}{% if g.date %}<span class="date">{{ g.date | date: "%B %Y" }}</span>{% endif %}</figcaption>
  </figure>
  {% assign shown = shown | append: "|" | append: f.name %}{% assign n = n | plus: 1 %}
  {% endif %}{% endfor %}
{% endfor %}
{% for f in photos %}
  {% assign key = "|" | append: f.name %}
  {% if exts contains f.extname %}{% unless shown contains key %}{% assign n = n | plus: 1 %}
  <figure>
    <a href="{{ f.path | relative_url }}"><img src="{{ f.path | relative_url }}" alt="{{ f.basename }}" loading="lazy"></a>
  </figure>
  {% endunless %}{% endif %}
{% endfor %}
</div>
{% if n == 0 %}<p class="muted">Photos coming soon.</p>{% endif %}
