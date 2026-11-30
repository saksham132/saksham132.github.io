---
# Save as: my-page.md in the repo root. It shows up in the top menu on its own.
layout: page
title: My Page                 # menu label and page heading
permalink: /my-page/           # the address; keep the slashes
nav_order: 4                   # position in the menu (1 = first). Delete this line to hide it from the menu.
---
Write the page in Markdown here.

## A section

Text. A dated list from a data file goes like this:

{% include dated-list.html items=site.data.my_list %}
