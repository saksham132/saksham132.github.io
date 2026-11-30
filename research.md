---
layout: page
title: Research
permalink: /research/
nav_order: 2
---
## Ongoing work

I’m developing ways to improve prime editing efficiency and enrich edited cells. The goal is to characterize <i>cis</i>-regulatory elements at scale across many cell-types, and investigate mammalian development.

## Publications and posters

{% include publications.html items=site.data.publications %}

{% include dated-list.html items=site.data.proposals %}

## Summaries {#summaries}

A short summary of one paper I read each week.

{% assign papers = site.papers | sort: "date" | reverse %}
{%- if papers.size > 0 %}
<ul class="dated">
{%- for p in papers %}
  <li><span class="d">{{ p.date | date: site.date_format }}</span><span><a href="{{ p.url | relative_url }}">{{ p.title }}</a>{% if p.journal %} <span class="muted">· {{ p.journal }}</span>{% endif %}</span></li>
{%- endfor %}
</ul>
{%- else %}
<p class="empty">The first summary is coming soon.</p>
{%- endif %}
