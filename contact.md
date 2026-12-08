---
layout: default
title: Contact
permalink: /contact/
---
I am happy to hear about research collaborations, positions and questions about my software.

<ul class="contact-list">
  {% assign emails = site.data.links.email | join: "," | split: "," %}
  {% assign sep = "" %}{% capture email_links %}{% for e in emails %}{% assign es = e | strip %}{% assign ed = es | downcase %}{% if es != "" and ed != "none" %}{{ sep }}<a href="mailto:{{ es }}">{{ es }}</a>{% assign sep = "<br>" %}{% endif %}{% endfor %}{% endcapture %}
  {% assign email_links = email_links | strip %}
  {% if email_links != "" %}<li><span class="k">Email</span><span>{{ email_links }}</span></li>{% endif %}
  {% if site.author.location %}<li><span class="k">Location</span>{{ site.author.location }}</li>{% endif %}
  {% include link_items.html %}
  {% for l in link_labels %}{% unless l == "Email" %}
  <li><span class="k">{{ l }}</span><a href="{{ link_urls[forloop.index0] }}">{{ link_texts[forloop.index0] }}</a></li>
  {% endunless %}{% endfor %}
</ul>
