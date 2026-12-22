---
layout: default
permalink: /portfolio
title: Portfolio
description: Explore Android apps and Raspberry Pi projects by Arno den Hond, including project details, platforms, and technologies.
---

# Portfolio

<div class="project-grid">
{% assign projects = site.projects | sort: "portfolio_order" %}
{% for project in projects %}
<article class="post-card project-card">

  {% if project.image %}
  <a class="project-card-image" href="{{ project.url | relative_url }}">
    <img{% if project.cover_fit == "contain" %} style="object-fit: contain;"{% endif %} src="{{ project.image | relative_url | escape }}" alt="{{ project.title | escape }}" loading="lazy">
  </a>
  {% endif %}

  <div class="post-info project-info">
    <h2>
      <a href="{{ project.url | relative_url }}">{{ project.title | escape }}</a>
    </h2>

    <p>{{ project.description | escape }}</p>

    {% include project-details.html project=project card=true %}
  </div>

</article>
{% endfor %}
</div>
