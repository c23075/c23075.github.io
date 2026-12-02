---
layout: default
title: Lian Ann (Bryan) Chin
---

# {{ site.author.name }}{% if site.author.nickname %} <span class="nickname">({{ site.author.nickname }})</span>{% endif %}

<p class="lede">{{ site.tagline }}</p>

My recent work includes Cairnward, a local privacy gateway for AI agents, and a review of
AI's role in mathematical discovery.

<p class="actions">
  {% if site.author.linkedin %}<a class="button button-linkedin" href="https://www.linkedin.com/in/{{ site.author.linkedin }}">
    <svg viewBox="0 0 24 24" width="18" height="18" aria-hidden="true" focusable="false"><path fill="currentColor" d="M20.45 20.45h-3.55v-5.57c0-1.33-.03-3.04-1.85-3.04-1.85 0-2.14 1.45-2.14 2.94v5.67H9.35V9h3.41v1.56h.05c.48-.9 1.64-1.85 3.37-1.85 3.6 0 4.27 2.37 4.27 5.46v6.28zM5.34 7.43a2.06 2.06 0 1 1 0-4.13 2.06 2.06 0 0 1 0 4.13zM7.12 20.45H3.56V9h3.56v11.45zM22.22 0H1.77C.79 0 0 .77 0 1.73v20.54C0 23.23.79 24 1.77 24h20.45c.98 0 1.78-.77 1.78-1.73V1.73C24 .77 23.2 0 22.22 0z"/></svg>
    LinkedIn</a>{% endif %}
  {% if site.show_resume %}<a class="button" href="{{ '/resume/' | relative_url }}">Resume</a>{% endif %}
  <a class="button" href="mailto:{{ site.author.email }}">Email</a>
  <a class="button" href="https://github.com/{{ site.author.github }}">GitHub</a>
</p>

## Selected projects

{% assign featured = site.data.projects | where: "featured", true %}
{% for p in featured %}{% include project.html p=p %}{% endfor %}

[All projects →]({{ '/projects/' | relative_url }})

## Recent articles

<ul class="post-list">
{% for post in site.posts limit: 3 %}
  {% assign href = post.external_url | default: post.url | relative_url %}
  <li><time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%b %Y" }}</time>
  <div><a href="{{ href }}">{{ post.title }}</a>{% if post.external_url %} <span class="meta">↗ {{ post.external_site }}</span>{% endif %}</div></li>
{% endfor %}
</ul>

[All articles →]({{ '/articles/' | relative_url }})
