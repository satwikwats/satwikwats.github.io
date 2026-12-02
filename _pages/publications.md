---
layout: notebook
title: "Publications"
permalink: /publications/
---

<!-- The list comes from _data/publications.yml. Add a paper there, not here. -->

<p class="typed">Also on <a href="{{ site.author.googlescholar }}">Google Scholar</a> and <a href="{{ site.author.orcid }}">ORCID</a>.</p>

<ol class="refs">
{% for p in site.data.publications %}
  <li>
    {{ p.authors | replace: "S. Wats", "<b>S. Wats</b>" }},
    {% if p.link != "" %}<a class="title" href="{{ p.link }}">{{ p.title }}</a>{% else %}<span class="title">{{ p.title }}</span>{% endif %}{% if p.journal != "" %}, {{ p.journal }}{% endif %} ({{ p.year }}).
    {% if p.status != "" %}<span class="status">[{{ p.status }}]</span>{% endif %}
  </li>
{% endfor %}
</ol>
