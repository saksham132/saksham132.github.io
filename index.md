---
layout: default
title: About me
home: true
---
<div class="intro">
  <img src="{{ '/assets/img/saksham.jpg' | relative_url }}" alt="Saksham Gupta">
  <div>
    <h1>Saksham Gupta</h1>
    <p class="tagline">PhD student at UW <a href="https://www.gs.washington.edu/">Genome Sciences</a></p>
    <p class="email"><a href="mailto:{{ site.email }}">{{ site.email }}</a></p>
    {% include links.html %}
  </div>
</div>

I’m a PhD student at the <a href="https://www.washington.edu/">University of Washington</a>, advised by <a href="https://www.gs.washington.edu/about/directory/faculty/jay-shendure/">Dr. Jay Shendure</a>. My work broadly focuses on developing CRISPR perturbation methods to investigate regulatory genome biology. I joined the <a href="https://www.gs.washington.edu/">Genome Sciences</a> program in September 2025 and rotated in the labs of <a href="https://research.fredhutch.org/setty/en.html">Manu Setty</a> and <a href="https://www.pinglay-lab.com/science">Sudarshan Pinglay</a>.

Before this, I was a post-baccalaureate scholar in <a href="https://research.fredhutch.org/berger/en.html">Alice Berger’s lab</a> at the Fred Hutch Cancer Center, where I studied RIT1-driven lung cancer with single-cell and epigenomic methods. I did my undergraduate degree in mechanical engineering at <a href="https://www.iitk.ac.in/">IIT Kanpur</a>, where an interest in gene editing and genomics pulled me toward the biosciences. There, I worked with <a href="https://www.iitk.ac.in/bsbe/index.php/hamim-zafar">Hamim Zafar</a> on single-cell data analysis and benchmarking.

Away from the lab, I’m learning guitar (slowly, one chord at a time), trying out a new sport, and doing science outreach. More on all of that in [Off the Bench]({{ '/off-the-bench/' | relative_url }}).

## Recent

{% assign feed = site.papers | concat: site.songs | concat: site.photos | sort: "date" | reverse %}
{% if feed.size > 0 %}
<ul class="recent">
{% for item in feed limit: 6 %}
  <li><span class="d">{{ item.date | date: "%b %-d, %Y" }}</span>
  <span>
  {% if item.collection == "papers" %}<span class="tag">Paper</span><a href="{{ item.url | relative_url }}">{{ item.title }}</a>
  {% elsif item.collection == "songs" %}<span class="tag">Guitar</span><a href="{{ item.youtube }}">{{ item.title }}</a>
  {% else %}<span class="tag">Photo</span><a href="{{ '/off-the-bench/#photography' | relative_url }}">{{ item.title }}</a>{% endif %}
  </span></li>
{% endfor %}
</ul>
{% else %}
<p class="empty">Weekly paper summaries, photos and songs will show up here.</p>
{% endif %}
