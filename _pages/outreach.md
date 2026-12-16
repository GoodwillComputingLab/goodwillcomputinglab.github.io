---
title: "Goodwill Lab - Outreach"
layout: gridlay
excerpt: "Goodwill Lab: Outreach"
sitemap: false
permalink: /outreach/
---

{% assign base = site.url | append: site.baseurl %}
{% assign t = site.data.teaching %}

<div class="ed-page" markdown="0">

<header class="ed-header">
  <p class="ed-kicker">Educational Outreach</p>
  <h1>Teaching</h1>
  <p class="ed-lead">Courses taught at Northeastern University on computer architecture and on scalable, sustainable system design.</p>
</header>

<!-- Teaching awards -->
<section class="ed-awards">
  {% for a in t.recognition %}
  <div class="ed-award">
    <span class="ed-award-icon" aria-hidden="true">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="9" r="6"/><path d="M8.5 14.2L7 22l5-3 5 3-1.5-7.8"/></svg>
    </span>
    <div>
      <div class="ed-award-top"><span class="ed-award-year">{{ a.year }}</span> Teaching award</div>
      <div class="ed-award-title">{{ a.award }}</div>
      <p>{{ a.note }}</p>
    </div>
  </div>
  {% endfor %}
</section>

<!-- Courses -->
<section class="ed-section">
  <h2 class="ed-heading">Recently Taught Courses</h2>
  <div class="ed-courses">
    {% for c in t.courses %}
    <article class="ed-course">
      <div class="ed-course-top">
        <span class="ed-code">{{ c.code }}</span>
        <span class="ed-level ed-level-{{ c.level | downcase }}">{{ c.level }}</span>
      </div>
      <h3>{{ c.title }}</h3>
      <ul class="ed-terms" aria-label="Semesters taught">
        {% for term in c.terms %}<li>{{ term }}</li>{% endfor %}
      </ul>
    </article>
    {% endfor %}
  </div>
</section>

<section class="ed-cta">
  <div>
    <h2>For students and educators</h2>
    <p>Explore the lab's open-source artifacts and datasets, or see how to get involved in research.</p>
  </div>
  <div class="ed-cta-links">
    <a class="ed-btn ed-btn-primary" href="{{ base }}/open_source">Open-source artifacts</a>
    <a class="ed-btn" href="{{ base }}/join">Join us</a>
  </div>
</section>

</div>
