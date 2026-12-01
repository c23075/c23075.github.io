---
layout: default
title: Projects
permalink: /projects/
---

# Projects

{% for p in site.data.projects %}{% include project.html p=p %}{% endfor %}
