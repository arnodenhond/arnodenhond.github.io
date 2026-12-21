---
layout: default
title: Blog
description: Articles on Android development, AI-assisted coding, hardware, and personal tech projects by Arno den Hond.
---

# Arno den Hond

Welcome to my blog, where I write about Android development with Kotlin and Jetpack Compose, AI-assisted coding, hardware, and personal tech projects. Browse the [blog](/), explore my [portfolio](/portfolio.html), learn [about me](/about/), or visit the [museum](/museum/).

<hr class="blog-intro-separator">

{% for post in site.posts %}
<div class="post-card blog-card">

  {% if post.cover_image %}
  <a href="{{ post.url | relative_url }}">
    <img src="{{ post.cover_image | relative_url }}" alt="{{ post.title }}">
  </a>
  {% endif %}

  <div class="post-info">
    <h2>
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    </h2>

    <small>{{ post.date | date: "%B %d, %Y" }}</small>

    <p>{{ post.subtitle }}</p>
  </div>

</div>
{% endfor %}
