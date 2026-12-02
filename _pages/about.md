---
layout: notebook
permalink: /
title: "About"
show_title: false
excerpt: "Satwik Wats — MSc physics, University of Cologne. STM/STS of superconductor–topological insulator heterostructures."
redirect_from:
  - /about/
  - /about.html
---

<!--
  Home page. Written in plain HTML (not Markdown) because it sits inside layout boxes.
  The photo: put a file in images/ and set "avatar" in _config.yml to its name.
  Until then a "SW" box is shown.
-->

<div class="intro">
<div class="photo">
{% if site.author.avatar and site.author.avatar != "" %}
<img src="{{ site.author.avatar | prepend: '/images/' | relative_url }}" alt="Photo of Satwik Wats">
{% else %}
<div class="monogram">SW</div>
{% endif %}
<div class="caption typed">Cologne, Germany</div>
</div>

<div>
<p>I am an MSc physics student at the <b>University of Cologne</b> (Bonn–Cologne Graduate School scholarship) and a research intern in the <a href="https://www.ph2.uni-koeln.de/">Ando Lab</a>, II. Physikalisches Institut.</p>

<p>I am currently working on <b>superconducting proximity effects in topological insulators</b>. I make nanowires on Bi₂Te₃/Nb samples in the cleanroom and measure them with low-temperature scanning tunnelling microscopy and spectroscopy (STM/STS). Alongside the measurements I use various models to best describe my data.</p>

<p>Before Cologne I studied at <b>Ashoka University</b>, India (B.Sc. and post-graduate diploma). There I worked on magnetic skyrmions and spin waves with micromagnetic simulations, on the birefringence of liquid crystals near a phase transition (experimentally), and on quantum transport in noisy potentials.</p>
</div>
</div>

<div class="note">
<span class="typed">currently working on</span>
<p>Proximity-induced superconductivity in thin Bi₂Te₃ films with Nb wires, and whether narrow wires can host Majorana modes through the <i>segmented Fermi surface</i> mechanism of Papaj and Fu. <a class="nowrap" href="{{ '/research/' | relative_url }}">More on the research page &rarr;</a></p>
</div>

<h2>Selected publications</h2>

<ol class="refs">
{% for p in site.data.publications limit: 3 %}
<li>
{{ p.authors | replace: "S. Wats", "<b>S. Wats</b>" }},
{% if p.link != "" %}<a class="title" href="{{ p.link }}">{{ p.title }}</a>{% else %}<span class="title">{{ p.title }}</span>{% endif %}{% if p.journal != "" %}, {{ p.journal }}{% endif %} ({{ p.year }}).
{% if p.status != "" %}<span class="status">[{{ p.status }}]</span>{% endif %}
</li>
{% endfor %}
</ol>

<h2>Contact</h2>

<p class="typed">{{ site.author.email | replace: "@", " [at] " }}<br>
<a href="{{ site.author.googlescholar }}">Google Scholar</a> &middot; <a href="{{ site.author.orcid }}">ORCID {{ site.author.orcid | remove: "https://orcid.org/" }}</a> &middot; <a href="https://github.com/{{ site.author.github }}">GitHub</a></p>
