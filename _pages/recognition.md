---
title: "Goodwill Lab - Group Recognition"
layout: gridlay
excerpt: "Goodwill Lab: Group Recognition"
sitemap: false
permalink: /recognition/
---

{% assign base = site.url | append: site.baseurl %}
{% assign rec = site.data.recognition %}
{% capture icon_trophy %}<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M8 21h8M12 17v4M7 4h10v5a5 5 0 0 1-10 0V4z"/><path d="M17 5h3v2a3 3 0 0 1-3 3M7 5H4v2a3 3 0 0 0 3 3"/></svg>{% endcapture %}
{% capture icon_star %}<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 3l2.7 5.6 6.1.9-4.4 4.3 1 6.1L12 17l-5.4 2.9 1-6.1L3.2 9.5l6.1-.9z"/></svg>{% endcapture %}
{% capture icon_medal %}<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="12" cy="15" r="6"/><path d="M8.5 10.2L6 3h4l2 4 2-4h4l-2.5 7.2"/></svg>{% endcapture %}

<div class="rec-page" markdown="0">

<header class="rec-header">
  <h1>Group Recognition</h1>
  <p>Paper awards, fellowships, and honors received by the Goodwill Lab director and students.</p>
</header>

<!-- Best paper recognition: timeline grouped by year -->
<section class="rec-section">
  <h2 class="rec-heading">{{ icon_trophy }}Best Paper Recognition</h2>

  {% include recognition-timeline.html items=rec.papers %}
</section>

<!-- Director: awards and honors of Prof. Devesh Tiwari -->
<section class="rec-section">
  <h2 class="rec-heading">{{ icon_star }}Director Awards and Honors</h2>
  <p class="rec-section-intro">Recognition received by the lab director, Prof. Devesh Tiwari.</p>
  {% include recognition-timeline.html items=rec.director %}
</section>

<!-- Students: cards -->
<section class="rec-section">
  <h2 class="rec-heading">{{ icon_medal }}Student Awards and Honors</h2>
  <p class="rec-section-intro">Recognition received by students while active members of the Goodwill Computing Lab.</p>

  <div class="rec-honors">
    {% for item in rec.honors %}
    {% assign parts = item.recipient | split: ' ' %}
    <article class="rec-honor">
      <div class="rec-honor-top">
        <span class="rec-badge rec-badge-{{ item.level }}">{% case item.level %}{% when "award" %}Award{% when "honor" %}Honor{% else %}Nominee{% endcase %}</span>
        <span class="rec-honor-year">{{ item.year }}</span>
      </div>
      <h3 class="rec-honor-title">{{ item.award }}</h3>
      {% if item.org %}<div class="rec-honor-org">{{ item.org }}</div>{% endif %}
      {% if item.note %}<p class="rec-honor-note">{{ item.note }}</p>{% endif %}
      {% if item.recipient %}
      <div class="rec-recipient">
        {% if item.photo %}
        <img src="{{ base }}/images/teampic/web/{{ item.photo }}" alt="" loading="lazy">
        {% else %}
        <span class="rec-recipient-initials" aria-hidden="true">{{ parts.first | slice: 0 }}{{ parts.last | slice: 0 }}</span>
        {% endif %}
        <span>{{ item.recipient }}</span>
      </div>
      {% endif %}
    </article>
    {% endfor %}
  </div>
</section>

</div>
