---
layout: default
title: Portfolio
description: Explore Android apps and Raspberry Pi projects by Arno den Hond, including project details, platforms, and technologies.
---

# Portfolio

<div class="project-grid">
{% assign projects = site.projects | sort: "portfolio_order" %}
{% for project in projects %}
<article class="post-card project-card">

  {% if project.cover_image %}
  <a class="project-card-image" href="{{ project.url | relative_url }}">
    <img{% if project.cover_fit == "contain" %} style="object-fit: contain;"{% endif %} src="{{ project.cover_image | relative_url }}" alt="{{ project.title }}" loading="lazy">
  </a>
  {% endif %}

  <div class="post-info project-info">
    <h2>
      <a href="{{ project.url | relative_url }}">{{ project.title }}</a>
    </h2>

    <p>{{ project.description }}</p>

    <dl class="project-details">
      <div>
        <dt>Platforms</dt>
        <dd>{{ project.platforms }}</dd>
      </div>
      <div>
        <dt>Technologies</dt>
        <dd>{{ project.technologies }}</dd>
      </div>
      {% if project.packagename %}
      <div>
        <dt>Downloads</dt>
        <dd>
          <img
            src="https://playbadges.pavi2410.com/badge/downloads?id={{ project.packagename }}"
            alt="Google Play download count"
            loading="lazy">
        </dd>
      </div>
      {% endif %}
      {% if project.first_release %}
      <div>
        <dt>First release</dt>
        <dd><time datetime="{{ project.first_release }}">{{ project.first_release }}</time></dd>
      </div>
      {% endif %}
      {% if project.latest_release %}
      <div>
        <dt>Latest release</dt>
        <dd><time datetime="{{ project.latest_release }}">{{ project.latest_release }}</time></dd>
      </div>
      {% endif %}
      {% if project.source_url %}
      <div>
        <dt>Source code</dt>
        <dd><a href="{{ project.source_url }}">Codeberg</a></dd>
      </div>
      {% endif %}
    </dl>
  </div>

</article>
{% endfor %}
</div>
