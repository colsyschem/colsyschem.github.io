---
title: People
layout: page

---
# Group Members

<img class="image" src="/assets/images/ColSysChem_2024.jpg" alt="ColSysChem group picture, 2024">
<figcaption class="caption">Group picture (2024). From left: Alba Jumbo Nogales, Ana Sánchez-Iglesias, Ane Escobar Fernandez, Marek Grzelczak, Anish Rao, Luis Montaño-Priede</figcaption>

---
{% comment %}
  Generated from colsyschem-data (people + appointments) via _data/generated/people.json.
  Headings and their order: _data/people_categories.yml. Do not type names here.
{% endcomment %}
{% assign current = site.data.generated.people | where: "status", "current" | sort: "since" %}
{% for cat in site.data.people_categories %}
{% capture items %}{% for p in current %}{% if cat.stages contains p.stage %}
- {% if p.orcid %}[{{ p.name }}](https://orcid.org/{{ p.orcid }}){% else %}{{ p.name }}{% endif %}{% if p.title %} ({{ p.title }}){% endif %}{% endif %}{% endfor %}{% endcapture %}
{% assign trimmed = items | strip %}
{% if trimmed != "" %}
### {{ cat.heading }}
{{ items }}
{% endif %}
{% endfor %}

---

## Past group members
{% assign past = site.data.generated.people | where: "status", "past" %}
{% comment %}Most recent first when an end date is recorded, then the rest alphabetically.{% endcomment %}
{% assign dated = past | sort: "until" | reverse %}
{% for p in dated %}{% if p.until %}
- {{ p.name }}{% if p.alumni_note %} ({{ p.alumni_note }}){% endif %}{% endif %}{% endfor %}
{% assign byname = past | sort: "name" %}
{% for p in byname %}{% unless p.until %}
- {{ p.name }}{% if p.alumni_note %} ({{ p.alumni_note }}){% endif %}{% endunless %}{% endfor %}
