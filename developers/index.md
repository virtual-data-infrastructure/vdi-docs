---
layout: default
title: Developers
---

# For Developers

Documentation for developers working on or integrating with the Virtual Data Infrastructure.

## Source code

<ul class="repo-list">
  {% for repo in site.data.repos %}
  <li>
    <a href="{{ repo.url }}">{{ repo.name }}</a>
    <p>{{ repo.description }}</p>
  </li>
  {% endfor %}
</ul>
