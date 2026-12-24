---
title: Diego Millerand
---

<p>Mechatronics Engineer · Design, Integration &amp; Testing</p>

<p>
  <a href="{{ '/assets/docs/Diego_Millerand_CV_EN.pdf' | relative_url }}"
     target="_blank" rel="noopener">
    View my CV (PDF, opens in a new tab)
  </a>
</p>

<h2>Projects</h2>

{% for post in site.categories.projects %}
<article>
  <h3>
    <a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>
  </h3>
  {% if post.image %}
  <a href="{{ post.url | relative_url }}"
     aria-label="View project: {{ post.title | escape }}">
    <img src="{{ post.image | relative_url }}"
         alt="{{ post.image_alt | escape }}"
         loading="lazy"
         style="display: block; width: 100%; max-width: 520px; height: auto;">
  </a>
  {% endif %}
</article>
{% endfor %}
