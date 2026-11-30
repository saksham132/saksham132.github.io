---
layout: page
title: Off the Bench
permalink: /off-the-bench/
nav_order: 3
---
<p class="jump"><a href="#teaching">Teaching and Service</a> · <a href="#photography">Photography</a> · <a href="#guitar">Guitar</a> · <a href="#misc">Miscellaneous</a></p>

## Teaching and Service {#teaching}

I deeply care about widening who gets to do science, and engage with underserved communities to raise awareness about biomedical advances relevant to health and disease prevention.

{% include dated-list.html items=site.data.service %}

## Photography {#photography}

I’m trying to get into photography. A new photo each week.

{% assign photos = site.photos | sort: "date" | reverse %}
{%- if photos.size > 0 %}
<div class="gallery">
{%- for p in photos %}
  <figure>
    <img src="{{ p.image | relative_url }}" alt="{{ p.alt | default: p.title }}" loading="lazy">
    <figcaption><b>{{ p.title }}</b>{% if p.place %} · {{ p.place }}{% endif %}<br>{{ p.date | date: site.date_format }}</figcaption>
  </figure>
{%- endfor %}
</div>
{%- else %}
<p class="empty">The first photo is coming soon.</p>
{%- endif %}

## Guitar {#guitar}

I’m learning guitar and posting a short video of a new song each week.

{% assign songs = site.songs | sort: "date" | reverse %}
{%- if songs.size > 0 %}
<ul class="dated">
{%- for s in songs %}
  <li><span class="d">{{ s.date | date: site.date_format }}</span><span><a href="{{ s.youtube }}">{{ s.title }}</a>{% if s.artist %} <span class="muted">· {{ s.artist }}</span>{% endif %}{% if s.note %}<br><span class="muted">{{ s.note }}</span>{% endif %}</span></li>
{%- endfor %}
</ul>
{%- else %}
<p class="empty">The first song is coming soon.</p>
{%- endif %}

## Miscellaneous {#misc}

I like solving puzzles on <a href="https://www.kurchanpuzzles.com/">Kurchan Puzzles</a>, which has interesting puzzles and a new set of about 10 every day.

June 2023 – During my undergrad, I wrote an article about my switch from mechanical engineering to bioscience, titled <span class="t">From Gears to Genes – My Unconventional Journey</span>, for the “As We Leave” series in <a href="https://voxiitk.com/as-we-leave-2023-12/">Vox Populi</a>, IIT Kanpur’s student journal. <span class="links"><a href="{{ '/assets/docs/Gupta_From_Gears_to_Genes_Vox_Populi.pdf' | relative_url }}">PDF</a></span>
