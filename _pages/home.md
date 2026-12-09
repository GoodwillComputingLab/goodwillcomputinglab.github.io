---
title: "Goodwill Computing Lab"
layout: homelay
excerpt: "Goodwill Lab at Northeastern University."
sitemap: false
permalink: /
---

{% assign base = site.url | append: site.baseurl %}

<section class="home-hero" markdown="0">
  <p class="home-eyebrow">Goodwill Computing Lab &middot; Northeastern University</p>

  <h1 class="home-title">Goodwill Lab</h1>

  <p class="home-subtitle">
    Building better high-performance and quantum computing systems for science and society.
  </p>

  <p class="home-text">
    The Goodwill Lab develops <span class="highlight">high-performance computing (HPC)</span>
    and <span class="highlight">quantum computing systems</span> that are more efficient,
    accessible, and useful for solving problems of societal importance. We also prepare
    the next generation of students and educators through research,
    <span class="highlight">open-source artifacts</span>, and outreach.
  </p>

  <div class="home-actions">
    <a class="home-btn home-btn-primary" href="{{ base }}/research">Explore our research</a>
    <a class="home-btn home-btn-ghost" href="{{ base }}/publications">Publications</a>
    <a class="home-btn home-btn-ghost" href="{{ base }}/join">Join us &rarr;</a>
  </div>
</section>

<section class="home-cards" markdown="0">
  <a class="home-card" href="{{ base }}/research">
    <span class="home-card-icon" aria-hidden="true">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="3" width="18" height="6" rx="1.5"/><rect x="3" y="15" width="18" height="6" rx="1.5"/><path d="M7 6h.01M7 18h.01M11 6h6M11 18h6"/></svg>
    </span>
    <h3>High-Performance Computing</h3>
    <p>Designing scalable systems, tools, and methods for modern scientific workloads.</p>
    <span class="home-card-link">Learn more &rarr;</span>
  </a>

  <a class="home-card" href="{{ base }}/research">
    <span class="home-card-icon" aria-hidden="true">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="1.8"/><ellipse cx="12" cy="12" rx="10" ry="4.2"/><ellipse cx="12" cy="12" rx="10" ry="4.2" transform="rotate(60 12 12)"/><ellipse cx="12" cy="12" rx="10" ry="4.2" transform="rotate(120 12 12)"/></svg>
    </span>
    <h3>Quantum Computing</h3>
    <p>Exploring emerging quantum systems and their role in future computing workflows.</p>
    <span class="home-card-link">Learn more &rarr;</span>
  </a>

  <a class="home-card" href="{{ base }}/outreach">
    <span class="home-card-icon" aria-hidden="true">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M2 9l10-5 10 5-10 5-10-5z"/><path d="M6 11v5c0 1.7 2.7 3 6 3s6-1.3 6-3v-5"/><path d="M22 9v6"/></svg>
    </span>
    <h3>Education &amp; Outreach</h3>
    <p>Creating open-source artifacts and training opportunities for students and educators.</p>
    <span class="home-card-link">Learn more &rarr;</span>
  </a>
</section>

<div id="homepageCarousel" class="carousel slide home-carousel" data-ride="carousel" data-interval="4000" markdown="0">
  <ol class="carousel-indicators">
    <li data-target="#homepageCarousel" data-slide-to="0" class="active"></li>
    <li data-target="#homepageCarousel" data-slide-to="1"></li>
    <li data-target="#homepageCarousel" data-slide-to="2"></li>
    <li data-target="#homepageCarousel" data-slide-to="3"></li>
    <li data-target="#homepageCarousel" data-slide-to="4"></li>
  </ol>

  <div class="carousel-inner">
    <div class="item active">
      <img src="{{ base }}/images/home/datacenter.jpg" alt="Data center">
    </div>
    <div class="item">
      <img src="{{ base }}/images/home/alumni.jpg" alt="Lab members and alumni" loading="lazy">
    </div>
    <div class="item">
      <img src="{{ base }}/images/home/quantum_computer.jpg" alt="Quantum computer" loading="lazy">
    </div>
    <div class="item">
      <img src="{{ base }}/images/home/cooling_tower.jpg" alt="Data center cooling towers" loading="lazy">
    </div>
    <div class="item">
      <img src="{{ base }}/images/home/neu_campus_cropped.jpg" alt="Northeastern University campus" loading="lazy">
    </div>
  </div>

  <a class="left carousel-control" href="#homepageCarousel" role="button" data-slide="prev">
    <span class="home-carousel-arrow" aria-hidden="true">&lsaquo;</span>
    <span class="sr-only">Previous</span>
  </a>
  <a class="right carousel-control" href="#homepageCarousel" role="button" data-slide="next">
    <span class="home-carousel-arrow" aria-hidden="true">&rsaquo;</span>
    <span class="sr-only">Next</span>
  </a>
</div>

{% assign latest = site.data.publications | first %}
<section class="home-pubs" markdown="0">
  <div class="home-section-head">
    <h2>Recent publications</h2>
    <a class="home-section-link" href="{{ base }}/publications">All publications &rarr;</a>
  </div>
  <ol class="home-pub-list">
    {% for pub in latest.elements limit: 5 %}
    {% assign pub_url = pub.paper-link | default: pub.link %}
    <li class="home-pub">
      <span class="home-pub-venue">{{ pub.conference }}</span>
      <div class="home-pub-body">
        {% if pub_url and pub_url != "" %}
        <a class="home-pub-title" href="{{ pub_url }}" target="_blank" rel="noopener">{{ pub.paper }}</a>
        {% else %}
        <span class="home-pub-title">{{ pub.paper }}</span>
        {% endif %}
        <span class="home-pub-authors">{{ pub.authors }}</span>
      </div>
    </li>
    {% endfor %}
  </ol>
</section>

<section class="home-bottom" markdown="0">
  <div class="home-panel home-visitors">
    <div class="home-panel-head">
      <h4>Visitors from around the world</h4>
      <span class="home-live-dot" title="Updated live">Live</span>
    </div>
    <div class="home-visitor-map" id="home-visitor-map">
      <script type="text/javascript" id="mapmyvisitors"
        src="https://mapmyvisitors.com/map.js?d=sUwa-HQCs7Vl_YDP_KE1PAo8LnIvOnjCO_mjSBER0fM&cl=ffffff&w=a"></script>
      <noscript>
        <a href="https://mapmyvisitors.com/web/1c9zo" title="Visit tracker">
          <img src="https://mapmyvisitors.com/map.png?d=sUwa-HQCs7Vl_YDP_KE1PAo8LnIvOnjCO_mjSBER0fM&cl=ffffff" alt="Visitor map">
        </a>
      </noscript>
    </div>
    <script>
      /* If the interactive MapMyVisitors widget has not rendered after 4s,
         fall back to its static map image. */
      setTimeout(function () {
        var box = document.getElementById('home-visitor-map');
        if (!box || box.querySelector('img, canvas, iframe, svg')) return;
        /* If the static image cannot load either (service down or blocked),
           hide the visitor card so the page never shows an empty box. */
        var hide = function () {
          var panel = box.closest('.home-panel');
          if (panel) panel.style.display = 'none';
          var band = box.closest('.home-bottom');
          if (band) band.className += ' home-bottom--solo';
        };
        var link = document.createElement('a');
        link.href = 'https://mapmyvisitors.com/web/1c9zo';
        link.title = 'Visit tracker';
        var img = new Image();
        img.alt = 'Visitor map';
        img.onerror = hide;
        img.src = 'https://mapmyvisitors.com/map.png?d=sUwa-HQCs7Vl_YDP_KE1PAo8LnIvOnjCO_mjSBER0fM&cl=ffffff';
        link.appendChild(img);
        box.appendChild(link);
        /* treat a very slow image as a failure too */
        setTimeout(function () { if (!img.complete || !img.naturalWidth) hide(); }, 6000);
      }, 4000);
    </script>
    <a class="home-panel-foot" href="https://mapmyvisitors.com/web/1c9zo" target="_blank" rel="noopener">View full visitor statistics &rarr;</a>
  </div>

  <div class="home-panel home-affiliation">
    <img src="{{ base }}/images/sponsorpic/Logo_NEU.jpg" alt="Northeastern University logo">
    <p>The Goodwill Computing Lab is part of Northeastern University.</p>
  </div>
</section>
