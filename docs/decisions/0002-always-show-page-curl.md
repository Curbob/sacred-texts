---
type: decision
project: sacred-texts
status: accepted
date: 2026-11-28
tags: [ux, accessibility]
---
# 0002 Always show the page-curl animation

## Context
ImageFlipbook 2.0 defaults to `pageTurn: 'auto'`: it shows the page curl unless the reader's device asks for reduced motion (iOS Reduce Motion, Android Remove animations), and then turns pages instantly. Phones with that setting on saw no animation at all, and the page curl is the point of this site.

## Decision
Set `pageTurn: 'curl'` in `index.html`, so every reader sees the page curl.

## Alternatives considered
- **Keep `'auto'`:** respects the accessibility setting, but readers who turned it on for speed or battery never see the turns.
- **Offer an on/off control on the page:** most flexible, but the library has no built-in control yet.

## Consequences
- Readers who are sensitive to motion get the animation anyway. Each turn is short (800 ms) and only happens when the reader turns a page.
- Revisit if the library adds a reader-facing animation toggle.
