---
title: "Goodwill Lab - Research"
layout: textlay
excerpt: "Goodwill Lab: Research"
sitemap: false
permalink: /research/
---

{% assign base = site.url | append: site.baseurl %}
{% assign areas = site.data.research.areas %}

<div class="rs-page" markdown="0">

<!-- Banner -->
<section class="rs-hero">
  <div class="rs-hero-bg" style="background-image: url('{{ base }}/images/home/datacenter.jpg');" aria-hidden="true"></div>
  <div class="rs-hero-inner">
    <p class="rs-hero-kicker">Research</p>
    <h1 class="rs-hero-title">Better high-performance and quantum computing systems, for science and society.</h1>
    <nav class="rs-index" aria-label="Research areas">
      {% for area in areas %}
      <a href="#{{ area.id }}"><span>{{ forloop.index | prepend: '0' }}</span>{{ area.title }}</a>
      {% endfor %}
    </nav>
  </div>
</section>

<!-- Areas -->
{% for area in areas %}
{% assign flip = forloop.index | modulo: 2 %}
<section class="rs-area{% if flip == 0 %} rs-area-flip{% endif %} rv" id="{{ area.id }}">

  <div class="rs-text">
    <span class="rs-num" aria-hidden="true">{{ forloop.index | prepend: '0' }}</span>
    <h2>{{ area.title }}</h2>
    <p class="rs-summary">{{ area.summary }}</p>

    <h3 class="rs-papers-head">Selected papers</h3>
    <ul class="rs-papers">
      {% for p in area.papers %}
      <li>
        <a href="{{ base }}/publications/#year-{{ p.year }}" title="{{ p.title | escape }}">
          <span class="rs-paper-name">{{ p.name }}</span>
          <span class="rs-paper-venue">{{ p.venue }} {{ p.year }}</span>
        </a>
      </li>
      {% endfor %}
    </ul>
  </div>

  <div class="rs-media{% unless area.photo %} rs-media-figs{% endunless %}">
    {% if area.photo %}
    <div class="rs-photo">
      <img src="{{ base }}/{{ area.photo }}" alt="{{ area.photo_alt }}" loading="lazy">
    </div>
    {% endif %}
    <figure class="rs-fig">
      <img src="{{ base }}/{{ area.figure }}" alt="Figure from {{ area.figure_caption }}" loading="lazy">
      <figcaption>Figure &middot; {{ area.figure_caption }}</figcaption>
    </figure>
    {% if area.figure2 %}
    <figure class="rs-fig rs-fig-2">
      <img src="{{ base }}/{{ area.figure2 }}" alt="Figure from {{ area.figure2_caption }}" loading="lazy">
      <figcaption>Figure &middot; {{ area.figure2_caption }}</figcaption>
    </figure>
    {% endif %}
  </div>

</section>
{% endfor %}

<!-- Next steps -->
<section class="rs-cta rv">
  <div>
    <h2>Want to work on these problems?</h2>
    <p>Read the papers, try our open-source artifacts, or get in touch.</p>
  </div>
  <div class="rs-cta-links">
    <a class="rs-btn rs-btn-primary" href="{{ base }}/join">Join us</a>
    <a class="rs-btn" href="{{ base }}/publications">All publications</a>
    <a class="rs-btn" href="{{ base }}/open_source">Open-source artifacts</a>
  </div>
</section>

</div>

<script>
  /* Fade sections in as they scroll into view (skipped if the browser can't, or if the
     visitor prefers reduced motion; content is always visible without JavaScript). */
  (function () {
    if (!('IntersectionObserver' in window) ||
        window.matchMedia('(prefers-reduced-motion: reduce)').matches) return;
    var els = document.querySelectorAll('.rs-page .rv');
    document.documentElement.classList.add('rs-reveal');
    var io = new IntersectionObserver(function (entries) {
      entries.forEach(function (e) {
        if (e.isIntersecting) { e.target.classList.add('is-in'); io.unobserve(e.target); }
      });
    }, { rootMargin: '0px 0px -10% 0px', threshold: 0.08 });
    for (var i = 0; i < els.length; i++) io.observe(els[i]);
  })();
</script>
