---
layout: page
title: Research
permalink: /research/
---
## Ongoing work in the Shendure Lab

I’m developing ways to make paired prime editing more efficient and to enrich for the cells that carry the edit. The goal is to make large-scale genome engineering, and CRISPR perturbation screens of regulatory sequence, more practical. More details once the work is ready to share.

## Publications and posters

<div class="pub">
Rominger MC, O’Brien S, Gupta S, Moorthi S, McSharry M, Kamlapurkar S, Lowe AR, Waldum A, Lo A, Duke F, Wu F, Headley MB, Cromwell E, Glabman R, Koehne A, Berger AH. Mutant RIT1 cooperates with YAP to drive an EMT-like lung cancer state. (2025) PMID: 41004338
<div class="links"><a href="https://pubmed.ncbi.nlm.nih.gov/41004338/">PubMed</a><a href="https://doi.org/10.1016/j.celrep.2025.116185">Cell Reports</a><a href="https://doi.org/10.1101/2024.11.11.623044">bioRxiv</a></div>
</div>

<div class="pub">
Gupta S, Rominger C, Moorthi S, Berger A. Single-cell profiling of RIT1-mutant tumor model reveals an EMT phenotype. (2024) Poster, Post-baccalaureate Scholar Symposium, Fred Hutch Cancer Center
<div class="links"><a href="https://drive.google.com/file/d/1kj95S84DmUCz1G7IWnuvKhc_eKNQHAik/view?usp=sharing">Poster (PDF)</a></div>
</div>

## Proposal

<div class="pub">
<b>Genomic reconstruction of immune diversity to guide cheetah conservation.</b> A research proposal on using comparative and ancient genomics to recover lost immune (MHC) diversity in cheetahs, and to guide breeding and reintroduction programs.
<div class="links"><a href="{{ '/assets/docs/Gupta_cheetah_immune_diversity_proposal.pdf' | relative_url }}">PDF</a></div>
</div>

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
