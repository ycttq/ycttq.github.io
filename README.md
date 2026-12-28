# Kai Yang — Academic Homepage

Personal academic homepage for **Kai Yang**, a Ph.D. student in Computer Science at Hunan University.

- Live site: <https://ycttq.github.io/>
- Google Scholar: <https://scholar.google.com/citations?user=KaR5GtMAAAAJ>

## Stack

A single static HTML page with hand-written CSS. No executable JavaScript, build step, framework, or external font/CDN dependency is required.

- `index.html` — page content and metadata
- `stylesheet.css` — layout, typography, light/dark themes, responsive and print styles
- `image/kai.jpg` — optimized portrait (900 × 1200)
- `image/favicon.svg` — site icon
- `image/publications/` — publication thumbnails (one official graphical abstract and two original schematics)

## Updating publications

Publications are listed newest first in the `Publications` section of `index.html`.
Each entry contains: year, publication type, title linked to its DOI, full author list (with Kai Yang in bold), venue and volume/pages, and a DOI link.

When updating the list:

1. Check the paper against the Google Scholar profile and the publisher page.
2. Keep the title, author order, venue, volume/issue, pages, year, and DOI exact.
3. Update the “last checked” line below the list and the footer date.

Current publication list (checked against Google Scholar, Crossref/OpenAlex, and publisher DOI records):

1. *Defense penetration strategy for inferior USV based on reach-avoid game under complex target region* — Nonlinear Dynamics 113(12), 15155–15169 (2025). DOI: `10.1007/s11071-025-10932-8`
2. *Stock price prediction based on morphological similarity clustering and hierarchical temporal memory* — IEEE Access 9, 67241–67248 (2021). DOI: `10.1109/ACCESS.2021.3077004`
3. *The implementation of a practical agricultural big data system* — IEEE 5th International Conference on Computer and Communications (ICCC), 1955–1959 (2019). DOI: `10.1109/ICCC47050.2019.9064475`

## Publication thumbnails

Each entry in the publication list begins with a 16:10 thumbnail:

- `image/publications/stock-htm-graphical-abstract.jpg` is the official graphical abstract from the IEEE Access article (the article is CC BY), retrieved from [IEEE Xplore](https://ieeexplore.ieee.org/document/9420698).
- `image/publications/usv-reach-avoid.svg` is an original schematic drawn for this page from the abstract of the Nonlinear Dynamics paper, illustrating the defender security region, target region, penetration point, and the two-stage NPC → PAC strategy.
- `image/publications/agricultural-big-data.svg` is an original schematic drawn for this page from the abstract of the IEEE ICCC paper, showing the collect → store → analyze → visualize pipeline.

The credit line below the publications states this explicitly. The two SVGs are text-editable and can be replaced with figures from the publisher PDFs if the authors prefer to use the original paper artwork.

## Local preview

```bash
python3 -m http.server 8000
# open http://localhost:8000/
```

The page is designed to work when opened directly as well as through GitHub Pages.

## Design notes

The page is a from-scratch static implementation that replaces the earlier Jon Barron–derived template. It draws on layout and typography ideas from these openly available academic homepages/templates, without copying their code:

- [Yaoyao Liu — personal-website](https://github.com/yaoyao-liu/personal-website): text-first academic hierarchy and publication-centric organisation.
- [Wenlong Huang — huangwl18.github.io](https://github.com/huangwl18/huangwl18.github.io): warm off-white ground, serif display type, and a quiet VLA/robotics presentation.
- [Yuheng Yang — wzsyyh.github.io](https://github.com/wzsyyh/wzsyyh.github.io): no-thumbnail publication list with a year column, fine rules, and light/dark themes.
- [Plain-Academic](https://github.com/mavroudisv/plain-academic): the case for a single, dependency-light academic page.

Kept intentionally small: no executable JavaScript, no external fonts or CDN assets, one CSS file, one optimized portrait, and one small SVG favicon.
