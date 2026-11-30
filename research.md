---
layout: page
title: Research
permalink: /research/
---
## Ongoing work

I’m developing ways to improve prime editing efficiency and enrich edited cells. The goal is to characterize cis-regulatory elements at scale across many cell-types, and investigate mammalian development.

## Publications and posters

<ul>
  <li>Rominger MC, O’Brien S, Gupta S, Moorthi S, McSharry M, Kamlapurkar S, Lowe AR, Waldum A, Lo A, Duke F, Wu F, Headley MB, Cromwell E, Glabman R, Koehne A, Berger AH. Mutant RIT1 cooperates with YAP to drive an EMT-like lung cancer state. (2025) PMID: 41004338 <span class="links"><a href="https://pubmed.ncbi.nlm.nih.gov/41004338/">PubMed</a> <a href="https://doi.org/10.1016/j.celrep.2025.116185">Cell Reports</a></span></li>
  <li>Gupta S, Rominger C, Moorthi S, Berger A. Single-cell profiling of RIT1-mutant tumor model reveals an EMT phenotype. (2024) Poster, Post-baccalaureate Scholar Symposium, Fred Hutch Cancer Center <span class="links"><a href="https://drive.google.com/file/d/1kj95S84DmUCz1G7IWnuvKhc_eKNQHAik/view?usp=sharing">Poster (PDF)</a></span></li>
  <li>I wrote a proposal for cheetah conservation for one of my class projects, titled “Genomic reconstruction of immune diversity to guide cheetah conservation”. It proposes using comparative and ancient genomics to recover lost immune (MHC) diversity in cheetahs, and to guide breeding and reintroduction programs. <span class="links"><a href="{{ '/assets/docs/Gupta_cheetah_immune_diversity_proposal.pdf' | relative_url }}">Proposal (PDF)</a></span></li>
</ul>

## Summaries {#summaries}

A short summary of one paper I read each week.

{% assign papers = site.papers | sort: "date" | reverse %}
{% if papers.size > 0 %}
<ul class="recent">
{% for p in papers %}
  <li><span class="d">{{ p.date | date: "%b %-d, %Y" }}</span><span><a href="{{ p.url | relative_url }}">{{ p.title }}</a>{% if p.journal %} <span class="muted">· {{ p.journal }}</span>{% endif %}</span></li>
{% endfor %}
</ul>
{% else %}
<p class="empty">The first summary is coming soon.</p>
{% endif %}
