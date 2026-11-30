---
layout: default
title: About me
nav_order: 1
home: true
---
<div class="intro">
  <img src="{{ site.headshot | relative_url }}" alt="{{ site.name }}">
  <div>
    <h1>{{ site.name }}</h1>
    <p class="tagline">{{ site.role }} <a href="{{ site.affiliation_url }}">{{ site.affiliation }}</a></p>
    <p class="email"><a href="mailto:{{ site.email }}">{{ site.email }}</a></p>
    {% include links.html %}
  </div>
</div>

I’m a PhD student at the <a href="https://www.washington.edu/">University of Washington</a>, advised by <a href="https://www.gs.washington.edu/about/directory/faculty/jay-shendure/">Dr. Jay Shendure</a>. My work broadly focuses on developing CRISPR perturbation methods to investigate regulatory genome biology. I joined the <a href="https://www.gs.washington.edu/">Genome Sciences</a> program in September 2025 and rotated in the labs of <a href="https://research.fredhutch.org/setty/en.html">Manu Setty</a> and <a href="https://www.pinglay-lab.com/science">Sudarshan Pinglay</a>.

Before this, I was a post-baccalaureate scholar in <a href="https://research.fredhutch.org/berger/en.html">Alice Berger’s lab</a> at the Fred Hutch Cancer Center, where I studied RIT1-driven lung cancer with single-cell and epigenomic methods. I did my undergraduate degree in mechanical engineering at <a href="https://www.iitk.ac.in/">IIT Kanpur</a>, where an interest in gene editing and genomics pulled me toward the biosciences. There, I worked with <a href="https://www.iitk.ac.in/bsbe/index.php/hamim-zafar">Hamim Zafar</a> on single-cell data analysis and benchmarking.

Away from the lab, I’m learning guitar, trying out a new sport, and doing science outreach. More on all of that in [Off the Bench]({{ '/off-the-bench/' | relative_url }}).

## Recent

{% include recent.html %}
