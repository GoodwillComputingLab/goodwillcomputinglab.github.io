---
title: "Goodwill Lab - Group members"
layout: gridlay
excerpt: "Goodwill Lab: Group members"
sitemap: false
permalink: /members/
---

{% assign base = site.url | append: site.baseurl %}
{% assign team = site.data.team_members %}
{% capture icon_mail %}<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="3" y="5" width="18" height="14" rx="2"/><path d="M3 7l9 6 9-6"/></svg>{% endcapture %}
{% capture icon_home %}<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 11l9-7 9 7"/><path d="M5 10v10h14V10"/></svg>{% endcapture %}
{% capture icon_linkedin %}<svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M4.98 3.5a2.5 2.5 0 1 1 0 5 2.5 2.5 0 0 1 0-5zM3 9.5h4V21H3zM9.5 9.5h3.8v1.6h.06c.53-1 1.83-2.06 3.77-2.06 4.03 0 4.77 2.65 4.77 6.1V21h-4v-5.1c0-1.22-.02-2.78-1.7-2.78-1.7 0-1.96 1.33-1.96 2.7V21h-4z"/></svg>{% endcapture %}

<div class="members-page" markdown="0">

<header class="members-header">
  <h1>Group Members</h1>
  <p>The people behind the Goodwill Computing Lab at Northeastern University.</p>
</header>

<!-- Director -->
<section class="members-section">
  <h2 class="members-heading">Director</h2>
  <div class="director-card">
    <img src="{{ base }}/images/teampic/web/{{ team.pi.photo }}" class="member-photo member-photo-lg" alt="{{ team.pi.name }}">
    <div class="member-info">
      <span class="member-role">Lab Director</span>
      <div class="member-name">{{ team.pi.name }}</div>
      <div class="member-actions">
        <a class="member-chip" href="mailto:{{ team.pi.email }}">{{ icon_mail }}{{ team.pi.email }}</a>
      </div>
    </div>
  </div>
</section>

<!-- Students and alumni -->
{% for group in team.student_categories %}
<section class="members-section">
  <h2 class="members-heading">{{ group.text | strip }} <span class="members-count">{{ group.individuals | size }}</span></h2>
  <div class="member-grid">
    {% for member in group.individuals %}
    <div class="member-card">
      {% if member.photo %}
      <img src="{{ base }}/images/teampic/web/{{ member.photo }}" class="member-photo" alt="{{ member.name | strip }}" loading="lazy">
      {% else %}
      <img src="{{ base }}/images/teampic/web/bio-photo.jpg" class="member-photo" alt="{{ member.name | strip }}" loading="lazy">
      {% endif %}
      <div class="member-info">
        {% if member.webpage %}
        <a class="member-name" href="{{ member.webpage }}" target="_blank" rel="noopener">{{ member.name | strip }}</a>
        {% else %}
        <div class="member-name">{{ member.name | strip }}</div>
        {% endif %}
        {% if member.position %}<div class="member-position">{{ member.position | strip }}</div>{% endif %}
        <div class="member-actions">
          {% if member.webpage %}
            {% if member.webpage contains 'linkedin.com' %}
            <a class="member-chip" href="{{ member.webpage }}" target="_blank" rel="noopener">{{ icon_linkedin }}LinkedIn</a>
            {% else %}
            <a class="member-chip" href="{{ member.webpage }}" target="_blank" rel="noopener">{{ icon_home }}Home Page</a>
            {% endif %}
          {% endif %}
          {% if member.email %}
          <a class="member-chip" href="mailto:{{ member.email | strip }}" title="{{ member.email | strip }}">{{ icon_mail }}Email</a>
          {% endif %}
        </div>
      </div>
    </div>
    {% endfor %}
  </div>
</section>
{% endfor %}

<!-- Lab friends -->
<section class="members-section">
  <h2 class="members-heading">Goodwill Lab Friends <span class="members-count">{{ team.friends | size }}</span></h2>
  <div class="friends-grid">
    {% for friend in team.friends %}
    {% assign parts = friend.name | strip | split: ' ' %}
    <div class="friend-card">
      <span class="friend-avatar" aria-hidden="true">{{ parts.first | slice: 0 }}{% if parts.size > 1 %}{{ parts.last | slice: 0 }}{% endif %}</span>
      <div class="member-info">
        {% if friend.webpage %}
        <a class="member-name friend-name" href="{{ friend.webpage }}" target="_blank" rel="noopener">{{ friend.name | strip }}</a>
        {% else %}
        <div class="member-name friend-name">{{ friend.name | strip }}</div>
        {% endif %}
        {% if friend.info %}<div class="member-position">{{ friend.info }}</div>{% endif %}
        {% if friend.webpage %}
        <div class="member-actions">
          {% if friend.webpage contains 'linkedin.com' %}
          <a class="member-chip" href="{{ friend.webpage }}" target="_blank" rel="noopener">{{ icon_linkedin }}LinkedIn</a>
          {% else %}
          <a class="member-chip" href="{{ friend.webpage }}" target="_blank" rel="noopener">{{ icon_home }}Home Page</a>
          {% endif %}
        </div>
        {% endif %}
      </div>
    </div>
    {% endfor %}
  </div>
</section>

</div>
