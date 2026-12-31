---
layout: page
title: resources
permalink: /resources/
description: A collection of resources related to the lab.
nav: true
nav_order: 10
---

<div class="projects">
  {% assign sorted_resources = site.resources | sort: "importance" %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_resources %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
</div>
