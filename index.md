---
layout: default
---

# Hi, I'm {{ site.author.name }}.

<p class="lede">{{ site.tagline }}{% if site.author.location %} · {{ site.author.location }}{% endif %}</p>

Two or three sentences about you: what you work on, what you're good at, and what kind of
role or collaboration you're looking for. Recruiters read this first, so make it specific.

[Resume]({{ '/resume/' | relative_url }}) · [Email](mailto:{{ site.author.email }}) ·
[GitHub](https://github.com/{{ site.author.github }})

## Selected projects

{% assign featured = site.data.projects | where: "featured", true %}
{% for p in featured %}{% include project.html p=p %}{% endfor %}

[All projects →]({{ '/projects/' | relative_url }})

## Recent articles

<ul class="post-list">
{% for post in site.posts limit: 3 %}
  <li><time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%b %Y" }}</time>
  {% assign href = post.external_url | default: post.url | relative_url %}
  <a href="{{ href }}">{{ post.title }}</a>{% if post.external_url %} <span class="meta">↗ {{ post.external_site }}</span>{% endif %}</li>
{% endfor %}
</ul>

[All articles →]({{ '/articles/' | relative_url }})
