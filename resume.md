---
layout: default
title: Resume
permalink: /resume/
description: Resume of Your Name.
---

<div class="resume" markdown="1">

# {{ site.author.name }}

<p class="meta">{{ site.author.location }} · <a href="mailto:{{ site.author.email }}">{{ site.author.email }}</a> · <a href="https://github.com/{{ site.author.github }}">github.com/{{ site.author.github }}</a>{% if site.author.linkedin %} · <a href="https://www.linkedin.com/in/{{ site.author.linkedin }}">linkedin.com/in/{{ site.author.linkedin }}</a>{% endif %}</p>

{% if site.resume_pdf %}<p class="no-print"><a href="{{ '/assets/resume.pdf' | relative_url }}">Download PDF</a></p>{% else %}<p class="no-print meta">To save a PDF, print this page (Ctrl/Cmd + P); navigation is hidden in print.</p>{% endif %}

## Summary

Two or three lines: your level, your area, and the strongest evidence you're good at it.

## Experience

### Job title, Company
<p class="meta">Month YYYY – Present · City or Remote</p>

- Achievement with a result: what you did, how, and the measurable effect.
- Another achievement. Start with a verb; keep each to one or two lines.

### Job title, Company
<p class="meta">Month YYYY – Month YYYY</p>

- Achievement with a result.

## Projects

- **Cairnward**: local privacy gateway for AI clients and agents (Python, Rust).
  [Code](https://github.com/c23075/cairnward)

## Skills

- **Languages:** Python, Rust, …
- **Tools:** …

## Education

### Degree, Institution
<p class="meta">YYYY – YYYY</p>

</div>
