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

<style>
  .project-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1.5rem;
  }

  @media (max-width: 600px) {
    .project-grid {
      grid-template-columns: 1fr;
    }
  }
</style>

<div class="project-grid">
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
         style="display: block; width: 360px; max-width: 100%; height: auto;">
  </a>
  {% endif %}
</article>
{% endfor %}
</div>
