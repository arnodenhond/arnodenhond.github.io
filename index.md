---
layout: default
title: Blog
description: Articles on Android development, AI-assisted coding, hardware, and personal tech projects by Arno den Hond.
---

<h1>Blog <a class="rss-feed-link" href="{{ '/feed.xml' | relative_url }}" aria-label="Subscribe to the blog via RSS"><svg viewBox="0 0 24 24" aria-hidden="true" focusable="false"><circle cx="5" cy="19" r="2" fill="currentColor"></circle><path d="M4 11a9 9 0 0 1 9 9M4 5a15 15 0 0 1 15 15" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"></path></svg></a></h1>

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

    {% assign post_summary = post.subtitle | default: post.description | markdownify | strip_html | normalize_whitespace | truncatewords: 25 %}
    {% if post_summary != "" %}
    <p>{{ post_summary | escape }}</p>
    {% endif %}
  </div>

</div>
{% endfor %}

<section class="post-activity" aria-labelledby="post-activity-title">
  <h2 id="post-activity-title">Posts by month</h2>

  {% assign months = "Jan,Feb,Mar,Apr,May,Jun,Jul,Aug,Sep,Oct,Nov,Dec" | split: "," %}
  {% assign first_year = site.posts.last.date | date: "%Y" | plus: 0 %}
  {% assign last_year = site.time | date: "%Y" | plus: 0 %}
  {% assign groups = site.posts | group_by_exp: "post", "post.date | date: '%Y-%m'" %}

  <table class="post-heatmap">
    <caption class="visually-hidden">Monthly blog post counts by year, from {{ first_year }} to {{ last_year }}</caption>
    <thead>
      <tr>
        <th scope="col"></th>
        {% for month in months %}
        <th scope="col" class="month-label">{{ month }}</th>
        {% endfor %}
      </tr>
    </thead>
    <tbody>
      {% for year in (first_year..last_year) %}
      <tr>
        <th scope="row" class="year-label">{{ year }}</th>
        {% for month in (1..12) %}
          {% assign mm = month | prepend: "0" | slice: -2, 2 %}
          {% assign key = year | append: "-" | append: mm %}
          {% assign group = groups | where: "name", key | first %}
          {% assign count = group.size | default: 0 %}

          {% assign level = 0 %}
          {% if count >= 6 %}
            {% assign level = 4 %}
          {% elsif count >= 4 %}
            {% assign level = 3 %}
          {% elsif count >= 2 %}
            {% assign level = 2 %}
          {% elsif count == 1 %}
            {% assign level = 1 %}
          {% endif %}

          <td>
            <span class="heat-cell level-{{ level }}"
                  role="img"
                  title="{{ key }}: {{ count }} posts"
                  aria-label="{{ key }}: {{ count }} posts"></span>
          </td>
        {% endfor %}
      </tr>
      {% endfor %}
    </tbody>
  </table>
</section>
