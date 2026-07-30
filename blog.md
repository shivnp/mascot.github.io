---
layout: page
title: Development Log
permalink: /blog/
---

<h2>Latest Development Updates</h2>

{% if site.posts.size == 0 %}

<p>No development updates available.</p>

{% endif %}


{% for post in site.posts %}

<article>

<h3>
<a href="{{ site.baseurl }}{{ post.url }}">
{{ post.title }}
</a>
</h3>

<p>
{{ post.date | date: "%d %B %Y" }}
</p>

<p>
{{ post.excerpt }}
</p>

<hr>

</article>

{% endfor %}