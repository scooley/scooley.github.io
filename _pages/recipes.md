---
layout: archive
title: "Recipes"
permalink: /recipes/
---

Things I've been cooking, with recipe notes and the changes I made along the way.

{% for post in site.tags.recipes %}
  {% include archive-single.html type="list" %}
{% endfor %}
