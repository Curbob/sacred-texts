---
type: project
project: sacred-texts
status: active
repo: https://github.com/Curbob/sacred-texts
tags: [project]
---
# The Sacred Texts of Code

A 68-page illuminated "programming manuscript" shown as an interactive book at https://curbob.github.io/sacred-texts (GitHub Pages, served from `main`).

**Stack:** one static `index.html` plus `pages/page-01.png` … `page-68.png`. The book is rendered by [ImageFlipbook](https://github.com/Curbob/image-flipbook), loaded from unpkg at a pinned version.

## Decisions
| # | Decision | Status |
|---|---|---|
| [0001](decisions/0001-load-imageflipbook-from-unpkg.md) | Load ImageFlipbook from unpkg instead of a pasted copy | accepted |
| [0002](decisions/0002-always-show-page-curl.md) | Always show the page-curl animation | accepted |

## API notes
- unpkg serves `image-flipbook@<version>/dist/image-flipbook.min.js`. No other external services.
