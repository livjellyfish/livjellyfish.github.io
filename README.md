# Olivia Hall · Engineering portfolio

A portfolio of work in soft robotics, aerospace, materials, and environmental sensing. [View the website](https://livjellyfish.github.io/).

## Editing the portfolio

The homepage and about section are in `assets/portfolio/index.html`. The case studies are in `assets/portfolio/projects/index.html`. Photographs, local fonts and styles live in `assets/portfolio/assets/`. Keep project anchor IDs stable when updating a case study.

Preview the production source with `python3 -m http.server 8000 --directory assets/portfolio` and open `http://localhost:8000/`.

The existing deployment workflow builds on pushes to `main` and publishes to `gh-pages`. Jekyll uses `assets/portfolio/` as its source directory. The original al-folio examples remain outside the published site.
