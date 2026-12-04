---
layout: archive
title: "Sitemap"
permalink: /sitemap/
author_profile: true
---

{% include base_path %}

[XML sitemap]({{ '/sitemap.xml' | relative_url }})

## Pages

{% for post in site.pages %}
  {% if post.title and post.url != '/404.html' %}
    {% include archive-single.html %}
  {% endif %}
{% endfor %}

## Publications

{% for post in site.publications reversed %}
  {% include archive-single.html %}
{% endfor %}
