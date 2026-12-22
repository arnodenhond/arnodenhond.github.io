---
title: About me
layout: default
description: Profile, experience, skills, certifications, and achievements of Arno den Hond, an Android developer focused on Kotlin and Jetpack Compose.
---

# About me

## Profile

{% for paragraph in site.data.cv.profile.summary %}
<p>{{ paragraph | escape }}</p>
{% endfor %}

## Contact and profiles

<div class="profile-badges">
  {% for link in site.data.links %}
    {% if link.badge and link.certification != true and link.title != "Google Play" %}
  <a href="{{ link.url | escape }}"{% if link.rel %} rel="{{ link.rel | escape }}"{% endif %}>
    <img src="{{ link.badge | escape }}" alt="{{ link.title | escape }}" loading="lazy">
  </a>
    {% endif %}
  {% endfor %}
</div>

<ul>
  {% for contact in site.data.cv.contact.links %}
  <li><a href="{{ contact.url | relative_url }}">{{ contact.title | escape }}</a></li>
  {% endfor %}
</ul>
<img class="cv-contact-qr" src="{{ site.data.cv.contact.qr_image | relative_url }}" alt="QR code for Arno den Hond's vCard">

## Skills

{% for group in site.data.cv.skills %}
### {{ group.category | escape }}

<ul class="cv-skill-list">
  {% for skill in group.skills %}
  <li>{{ skill | escape }}</li>
  {% endfor %}
</ul>
{% endfor %}

{% if site.data.cv.experience.size > 0 %}
<section class="cv-section">
  <h2>Experience</h2>
  {% for entry in site.data.cv.experience %}
  <article class="cv-entry">
    <h3>{{ entry.role | escape }}{% if entry.organization %} · {{ entry.organization | escape }}{% endif %}</h3>
    {% if entry.period or entry.location %}
    <p class="cv-entry-meta">
      {% if entry.period %}{{ entry.period | escape }}{% endif %}
      {% if entry.period and entry.location %} · {% endif %}
      {% if entry.location %}{{ entry.location | escape }}{% endif %}
    </p>
    {% endif %}
    {% if entry.summary %}<p>{{ entry.summary | escape }}</p>{% endif %}
    {% if entry.highlights %}
    <ul>
      {% for highlight in entry.highlights %}
      <li>{{ highlight | escape }}</li>
      {% endfor %}
    </ul>
    {% endif %}
  </article>
  {% endfor %}
</section>
{% endif %}

{% if site.data.cv.education.size > 0 %}
<section class="cv-section">
  <h2>Education</h2>
  {% for entry in site.data.cv.education %}
  <article class="cv-entry">
    <h3>{{ entry.qualification | escape }}{% if entry.institution %} · {{ entry.institution | escape }}{% endif %}</h3>
    {% if entry.period or entry.location %}
    <p class="cv-entry-meta">
      {% if entry.period %}{{ entry.period | escape }}{% endif %}
      {% if entry.period and entry.location %} · {% endif %}
      {% if entry.location %}{{ entry.location | escape }}{% endif %}
    </p>
    {% endif %}
    {% if entry.details %}<p>{{ entry.details | escape }}</p>{% endif %}
  </article>
  {% endfor %}
</section>
{% endif %}

{% if site.data.cv.certifications.size > 0 %}
<section class="cv-section">
  <h2>Certifications</h2>
  <div class="profile-badges certification-badges">
    {% for link in site.data.links %}
      {% if link.certification %}
    <a href="{{ link.url | escape }}"{% if link.rel %} rel="{{ link.rel | escape }}"{% endif %}>
      <img src="{{ link.badge | escape }}" alt="{{ link.title | escape }}" loading="lazy">
    </a>
      {% endif %}
    {% endfor %}
  </div>
  <ul>
    {% for certification in site.data.cv.certifications %}
    <li>
      {{ certification.name | escape }}
      {% if certification.issuer %} · {{ certification.issuer | escape }}{% endif %}
      {% if certification.year %} ({{ certification.year | escape }}){% endif %}
    </li>
    {% endfor %}
  </ul>
</section>
{% endif %}

## Achievements

### Early Android adopter

* Started developing Android on an emulator before the first physical device existed.
* Got an [Android Developer Phone 1](https://en.wikipedia.org/wiki/Android_Dev_Phone) in January 2009.
* Started developing for wrist-worn devices on [I'm Watch](https://en.wikipedia.org/wiki/I%27m_Watch).

### Coding since childhood

* Started coding Basic in 1990, Pascal in 1994, and Java in 1998.

### Media coverage

* Quick Settings Bar on [AndroidGuys](https://androidguys.com/reviews/app-reviews/app-review-qsb-add-ons/).
* Teletext on [AndroidWorld](https://androidworld.nl/nieuws/app-review-teletekst-voortaan-in-je-broekzak-developer-interview) and [Bright.nl](https://www.bright.nl/nieuws/1111593/de-20-beste-android-apps.html).
* Quick Settings Calculator on [GadgetHacks](https://android.gadgethacks.com/how-to/calculate-quick-math-problems-right-from-android-nougats-quick-settings-0173685/).

### Teaching and community

* Gave Android tutorials at Rotterdam University and The Hague Hacker Space.
* Provided app reviews and improvement advice.
* Led the Atos Origin J2ME club.
* Co-founded the Dutch Android User Group.

### Competitions

* Android Developer Challenge 2: top 50%.
* I'm Watch Developer Contest: 3rd prize.
* Planet Android App Challenge: winner.

### Open source contributions

* Developed and open sourced a Graphing View subclass used by dozens of apps.
* Developed and open sourced various minor apps.
* Published coding tutorials with code snippets.

### International experience

Worked on projects in Amsterdam, London, Los Angeles, Gibraltar, Seoul, Christchurch (remote), San Francisco, Berlin (remote), and Dubai.
