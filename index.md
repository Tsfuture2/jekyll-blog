---
layout: default
title: "Home"
---

{% for post in site.posts %}
<div class="post-item">
  <p class="date">{{ post.date | date: "%Y-%m-%d" }}</p>
  <h2><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
  <p>{{ post.excerpt | strip_html | truncate: 90 }}</p>
</div>
{% endfor %}
