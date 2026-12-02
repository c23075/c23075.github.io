---
layout: default
title: Articles
permalink: /articles/
---

# Articles

<ul class="post-list">
{% for post in site.posts %}
  {% assign href = post.external_url | default: post.url | relative_url %}
  <li><time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%-d %b %Y" }}</time>
  <div><a href="{{ href }}">{{ post.title }}</a>{% if post.external_url %} <span class="meta">↗ {{ post.external_site }}</span>{% endif %}
  {% if post.description %}<br><span class="meta">{{ post.description }}</span>{% endif %}</div></li>
{% endfor %}
</ul>
