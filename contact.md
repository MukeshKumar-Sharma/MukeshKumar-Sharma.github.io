---
layout: default
title: Contact
permalink: /contact/
---
I am happy to hear about research collaborations, positions and questions about my software.

<ul class="contact-list">
  {% for e in site.author.emails %}
  <li><span class="k">Email</span><a href="mailto:{{ e }}">{{ e }}</a></li>
  {% endfor %}
  <li><span class="k">Location</span>{{ site.author.location }}</li>
  <li><span class="k">ORCID</span><a href="https://orcid.org/{{ site.author.orcid }}">{{ site.author.orcid }}</a></li>
  <li><span class="k">Google Scholar</span><a href="https://scholar.google.com/citations?user={{ site.author.scholar }}">Profile</a></li>
  <li><span class="k">GitHub</span><a href="https://github.com/{{ site.author.github }}">github.com/{{ site.author.github }}</a></li>
  <li><span class="k">LinkedIn</span><a href="https://linkedin.com/in/{{ site.author.linkedin }}">linkedin.com/in/{{ site.author.linkedin }}</a></li>
</ul>
