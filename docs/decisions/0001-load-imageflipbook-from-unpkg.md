---
type: decision
project: sacred-texts
status: accepted
date: 2026-11-28
tags: [dependencies, architecture]
---
# 0001 Load ImageFlipbook from unpkg instead of a pasted copy

## Context
In March 2026 the published ImageFlipbook 1.x minified file was a syntax error (its build script cut off everything after `//` in strings). The site couldn't load it, so a ~940-line copy of the library was pasted into `index.html`, alongside debug pages and a local copy of the broken build. The library was fixed in 1.2.1 and rebuilt as 2.0.0 (page curl, book layout, fullscreen fixes), but the pasted copy never received any of it.

## Decision
- `index.html` loads `https://unpkg.com/image-flipbook@2.0.0/dist/image-flipbook.min.js`, a **pinned** version, and keeps only the site's own configuration.
- The flipbook's built-in title is hidden with CSS, because the page has its own header.
- The broken local `image-flipbook.min.js` and the debug pages (`debug.html`, `inline-test.html`, `local-test.html`, `test.html`) are removed.

## Alternatives considered
- **Copy `dist/image-flipbook.min.js` into this repo:** no third-party host at runtime, but every update means copying a file; the pasted-copy history shows how a local copy drifts.
- **`@latest`:** no edits to upgrade, but a future major version could change or break the site without anyone noticing.

## Consequences
- The site depends on unpkg being up to serve the script. The images stay local.
- Upgrading is a one-line version change, then a local test (see README).
- If unpkg is ever a problem, switch to a local copy of the same pinned file.
