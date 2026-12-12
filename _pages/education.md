---
title: "Education"
permalink: /education/
---

<ul class="timeline timeline--wide">
{% for e in site.data.education %}
  <li>
    <span class="timeline__date">{{ e.period }}</span>
    <div>
      <div class="timeline__title">{{ e.degree | markdownify | remove: '<p>' | remove: '</p>' | strip }}</div>
      <div class="muted">{{ e.place }}</div>
      {% if e.note %}<div class="muted">{{ e.note | markdownify | remove: '<p>' | remove: '</p>' | strip }}</div>{% endif %}
      {% for w in e.work %}
      <div class="work">
        <div class="work__kind">{{ w.kind }}</div>
        {% if w.links %}
          {% assign first = w.links | first %}
          {% if first.url contains '://' %}{% assign href = first.url %}{% else %}{% assign href = first.url | relative_url %}{% endif %}
          <a class="entry__title" href="{{ href }}">{{ w.title }}</a>
        {% else %}
          <span class="entry__title">{{ w.title }}</span>
        {% endif %}
        {% if w.note %}<div class="entry__note">{{ w.note | markdownify | remove: '<p>' | remove: '</p>' | strip }}</div>{% endif %}
        {% include links.html links=w.links %}
      </div>
      {% endfor %}
    </div>
  </li>
{% endfor %}
</ul>
