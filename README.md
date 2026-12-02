# Olivia Hall · Engineering portfolio

A portfolio of work in soft robotics, aerospace, materials, and environmental sensing. [View the website](https://livjellyfish.github.io/).

## Editing the portfolio

The homepage and about section are in `assets/portfolio/index.html`. The case studies are in `assets/portfolio/projects/index.html`. Photographs, local fonts and styles live in `assets/portfolio/assets/`. Keep project anchor IDs stable when updating a case study.

Preview the production source with `python3 -m http.server 8000 --directory assets/portfolio` and open `http://localhost:8000/`.

The deployment workflow checks the entry points on pull requests. On pushes to `main` that change the site, it publishes the contents of `assets/portfolio/` directly to `gh-pages`. The original al-folio examples remain outside the published site.
