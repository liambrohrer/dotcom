# Liam Black Rohrer — Portfolio

This repository contains the static portfolio at [liamblackrohrer.com](https://liamblackrohrer.com). The root route redirects to `projects.html`, which is the project index.

## Repository layout

- `projects.html` — portfolio landing page and project links.
- `assets/css/projects.css` — landing-page styles, kept separate from its markup.
- `assets/css/accessibility.css` — shared keyboard focus, hover contrast, and reduced-motion rules.
- Root-level `.html`, `.pdf`, `.ipynb`, image, and video files — published project pages and their supporting material.
- `_redirects` — host redirects for the root route and legacy URLs.

Project pages and materials stay at the root because their filenames are already public URLs and are linked directly from the site. Add new project links in the matching section of `projects.html`. For notebooks, keep the `.ipynb` source and link to a browser-readable HTML rendering when one is available.

## Accessibility practices

- Keep the document language, page title, and descriptive link text accurate.
- Use one page-level `h1` and ordered section headings.
- Give meaningful images useful `alt` text; use empty `alt` for decorative images.
- Preserve visible keyboard focus, sufficient link contrast, and reduced-motion preferences through `assets/css/accessibility.css`.
- Keep a skip link on pages with a main content landmark.
