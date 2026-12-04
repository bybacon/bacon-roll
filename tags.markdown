---
layout: page
title: Topics
permalink: /tags/
---
{%- assign tag_names = "" | split: "" -%}
{%- for tag in site.tags -%}
  {%- assign tag_names = tag_names | push: tag[0] -%}
{%- endfor -%}
{%- assign tag_names = tag_names | sort -%}

<ul class="tag-index">
{%- for name in tag_names %}
  <li><a class="tag" href="#{{ name | slugify }}">{{ name }}</a> <span class="tag-count">{{ site.tags[name].size }}</span></li>
{%- endfor %}
</ul>

{% for name in tag_names %}
<h2 id="{{ name | slugify }}">{{ name }}</h2>
<ul class="tag-posts">
  {%- for post in site.tags[name] %}
  <li><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a> <span class="post-meta-inline">{{ post.date | date: "%b %-d, %Y" }}</span></li>
  {%- endfor %}
</ul>
{% endfor %}
