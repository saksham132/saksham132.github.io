---
layout: page
title: Off the Bench
permalink: /off-the-bench/
---
<p class="jump"><a href="#teaching">Teaching and Service</a> · <a href="#photography">Photography</a> · <a href="#guitar">Guitar</a> · <a href="#misc">Miscellaneous</a></p>

## Teaching and Service {#teaching}

I deeply care about widening who gets to do science, and engage with underserved communities to raise awareness about biomedical advances relevant to health and disease prevention.

<ul class="dated">
  <li><span class="d">July 2026</span><span><b>Genome Hackers</b> (<a href="https://sites.uw.edu/cogsuw/genome-hackers/about-genome-hackers/">link</a>). An annual camp that teaches genetics and coding topics to high school students, where I volunteered to give a lecture on phylogeny.</span></li>
  <li><span class="d">May 2026</span><span><b>Sunday Science, Seattle Public Library.</b> A public science outreach event where I engaged with local communities and children, demonstrating small genetics experiments and teaching various topics to get them excited about biosciences.</span></li>
  <li><span class="d">Aug 2019 – Mar 2020</span><span><b>Rural teaching, IIT Kanpur.</b> Through the <a href="https://www.iitk.ac.in/nss/index.html">National Service Scheme</a> at IIT Kanpur, I coordinated an effort to enroll students in weekly STEM classes in nearby villages. I helped design the curriculum and taught math and science to a class of about 60 students.</span></li>
</ul>

## Photography {#photography}

I’m trying to get into photography. A new photo each week.

{% assign photos = site.photos | sort: "date" | reverse %}
{% if photos.size > 0 %}
<div class="gallery">
{% for p in photos %}
  <figure>
    <img src="{{ p.image | relative_url }}" alt="{{ p.alt | default: p.title }}" loading="lazy">
    <figcaption><b>{{ p.title }}</b>{% if p.place %} · {{ p.place }}{% endif %}<br>{{ p.date | date: "%B %Y" }}</figcaption>
  </figure>
{% endfor %}
</div>
{% else %}
<p class="empty">The first photo is coming soon.</p>
{% endif %}

## Guitar {#guitar}

I’m learning guitar and posting a short video of a new song each week.

{% assign songs = site.songs | sort: "date" | reverse %}
{% if songs.size > 0 %}
{% for s in songs %}
<div class="song"><span class="d">{{ s.date | date: "%B %Y" }}</span><span><a href="{{ s.youtube }}">{{ s.title }}</a>{% if s.artist %} <span class="muted">· {{ s.artist }}</span>{% endif %}{% if s.note %}<br><span class="muted">{{ s.note }}</span>{% endif %}</span></div>
{% endfor %}
{% else %}
<p class="empty">The first song is coming soon.</p>
{% endif %}

## Miscellaneous {#misc}

I like solving puzzles on <a href="https://www.kurchanpuzzles.com/">Kurchan Puzzles</a>, which has interesting puzzles and a new set of about 10 every day.

During my undergrad, I wrote an article about my journey from mechanical engineering to genomics, titled <span class="t">From Gears to Genes – My Unconventional Journey</span>, for the “As We Leave” series in <a href="https://voxiitk.com/as-we-leave-2023-12/">Vox Populi</a>, IIT Kanpur’s student journal. <span class="links"><a href="{{ '/assets/docs/Gupta_From_Gears_to_Genes_Vox_Populi.pdf' | relative_url }}">PDF</a></span>
