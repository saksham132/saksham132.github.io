# Saksham Gupta: personal website

Live at https://saksham132.github.io. Built with Jekyll and served by GitHub Pages from the `main` branch. No theme and no plugins beyond what GitHub Pages ships with.

Everything you would normally change lives in a content file. Nothing is hard-coded in the layouts.

## Where things live

| To change | Edit |
| --- | --- |
| Name, role, email, headshot, CV path, date format | `_config.yml` |
| Icons on About me and links in the footer | `_data/links.yml` |
| Publications and posters | `_data/publications.yml` |
| Teaching and Service entries | `_data/service.yml` |
| Paintings on the 404 page | `_data/paintings.yml` (images in `assets/img/weeks/`) |
| Page text (About me, Research, Off the Bench) | `index.md`, `research.md`, `off-the-bench.md` |
| Colors and fonts | `assets/css/style.css` (palette is at the top) |
| Headshot, CV, PDFs | `assets/` |

## Weekly posts

Copy a template from `_templates/` into the matching folder, edit it, commit and push. If the folder does not exist yet, create it.

| What | Folder | Template |
| --- | --- | --- |
| Paper summary | `_papers/` | `paper.md` |
| Guitar video (YouTube link) | `_songs/` | `song.md` |
| Photo of the week (image in `assets/photos/`) | `_photos/` | `photo.md` |

Give each post its exact date. The site shows only month and year (change `date_format` in `_config.yml` to change that), and uses the exact date to sort. The About me "Recent" list picks up new posts automatically.

Before posting a photo, strip its location data and shrink it, because phone and camera photos carry GPS coordinates.

## Add a page

Copy `_templates/page.md` to the repo root, rename it, and edit the front matter. A page with `nav_order` appears in the top menu on its own, sorted by that number. Remove `nav_order` to leave it out of the menu.

## Add a section or an entry

- **New entry in a list:** add one block to `_data/service.yml` or `_data/publications.yml`. Newest first.
- **New list on any page:** create `_data/my_list.yml` with `date`, `title`, `url` and `text` fields, then put `{% include dated-list.html items=site.data.my_list %}` where you want it.
- **New heading:** add `## My Section {#my-section}` to the page. If the page has a row of jump links at the top (Off the Bench does), add one there too.
- **New icon link:** add an entry to `_data/links.yml`. To use a new icon, add its SVG to `_includes/icon.html`.
- **New kind of weekly post:** add a collection to `_config.yml` under `collections:` and `defaults:`, add its name to `recent_from`, make a `_name/` folder, and render it on a page the way `off-the-bench.md` renders songs.

## The 404 page

`404.html` shows a random painting by Edwin Lord Weeks (public domain) with a credit line. To add one, save the image into `assets/img/weeks/` and add an entry to `_data/paintings.yml`. Add `year`, `collection`, `source_name` (where the image came from) and `source` (its page URL) to an entry to show them in its credit. A painting whose image file is missing is skipped.

## Update the CV

Replace `assets/GuptaSaksham_CV_GS.pdf` and keep the same filename, or point `cv:` in `_config.yml` to the new file.

## Preview locally

    bundle install
    bundle exec jekyll serve

Then open http://localhost:4000. Without it, push to `main` and the live site rebuilds in a minute or two.

## Deploy

In the repo, go to Settings, then Pages, and set the source to "Deploy from a branch" with `main` and `/ (root)`.
