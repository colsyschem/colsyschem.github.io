---
title: Projects
layout: page

---
# Projects

{% comment %}
  Generated from colsyschem-data (projects, grants, memberships) via _data/generated/.
  Funding statements come from each grant's `acknowledgement_text` in colsyschem-data.
{% endcomment %}
{% assign projects = site.data.generated.projects | sort: "start" | reverse %}
{% for p in projects %}
<section class="project" id="{{ p.id }}">
<h2>{% if p.acronym %}{{ p.acronym }}: {% endif %}{{ p.title }}</h2>

<p><strong>{{ p.start | date: "%B %Y" }} – {% if p.end %}{{ p.end | date: "%B %Y" }}{% else %}ongoing{% endif %}</strong>{% assign st = site.data.labels.project_status[p.status] %}{% if st %} · {{ st }}{% endif %}{% if p.url %} · <a href="{{ p.url }}">project website</a>{% endif %}</p>

{% if p.summary %}<p>{{ p.summary }}</p>{% endif %}

{% for gid in p.grants %}{% assign g = site.data.generated.grants | where: "id", gid | first %}{% if g %}
<p class="funding">Funding: {{ g.agency }}{% if g.programme %}, {{ g.programme }}{% endif %}, ref. {{ g.reference }}.{% if g.acknowledgement_text %}<br><em>{{ g.acknowledgement_text }}</em>{% endif %}</p>
{% endif %}{% endfor %}

{% if p.team.size > 0 %}
<p><strong>Team</strong></p>
<ul>
{% assign team = p.team | sort: "from" %}
{% for m in team %}{% assign who = site.data.generated.people | where: "id", m.person | first %}
  <li>{{ who.name | default: m.person }}{% assign r = site.data.labels.roles[m.role] %}{% if r %} – {{ r }}{% endif %}</li>
{% endfor %}
</ul>
{% endif %}

{% if p.publications.size > 0 %}
{% assign allpubs = site.data.generated.publications | sort: "year" | reverse %}
<p><strong>Publications from this project ({{ p.publications.size }})</strong></p>
<ul>
{% for x in allpubs %}{% if p.publications contains x.id %}
  <li>{% if x.doi %}<a href="https://doi.org/{{ x.doi }}">{{ x.title }}</a>{% else %}{{ x.title }}{% endif %}{% if x.venue %}, <em>{{ x.venue }}</em>{% endif %} {{ x.year }}</li>
{% endif %}{% endfor %}
</ul>
{% endif %}
</section>
{% unless forloop.last %}<hr>{% endunless %}
{% endfor %}
