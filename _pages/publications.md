---
layout: archive
title: "Selected Publications"
permalink: /publications/
author_profile: true
---

You can also find my published articles on <a href="https://www.researchgate.net/profile/Chun-Hong-Tse">my ResearchGate profile</a>.

{% include base_path %}

{% for post in site.publications reversed %}
{% if post.title and post.venue %}

<div class="publication-entry">

  <h2>
    <a href="{{ post.url | relative_url }}">
      {{ post.title }}
    </a>
  </h2>

  {% assign authors = post.citation | split: " (" | first %}

  <p class="publication-authors">
    {{ authors | replace: "Tse, C. H.", "<strong>Tse, C. H.</strong>" }}
  </p>

  <p class="publication-venue">
    <i>{{ post.venue }}</i> ({{ post.date | date: "%Y" }})
  </p>

  {% if post.citation contains "https://doi.org/" %}
    {% assign doi = post.citation | split: "https://doi.org/" | last | strip %}
    <a href="https://doi.org/{{ doi }}">Read article</a>
  {% endif %}

</div>

{% endif %}
{% endfor %}
