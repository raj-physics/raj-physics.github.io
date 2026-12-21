# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A personal academic website (physics: gravitational waves, scattering amplitudes, post-Newtonian theory) served by GitHub Pages straight from `master`. It is a static site with no build step, package manager, tests or linter. Pushing to `master` deploys it.

To preview locally, open `index.html` in a browser, or run `python3 -m http.server` from the repo root and visit http://localhost:8000.

## Architecture

- Built on the HTML5 UP "Prologue" template: a fixed left sidebar (`#header`, with `#nav` links) and a single long page of `<section>`s in `#main`. `assets/js/main.js` (jQuery + scrollex/scrolly) highlights the nav link for the section in view. Each `#nav` link's `href` must match a section `id`.
- Nearly all content lives in `index.html`. Sections, in order: `#top` (About Me), `#researchgeneral`, `#research`, `#looptheloop`, `#pastime`, `#outreach`. `subpages/interesting_links.html` is a separate, unstyled page.
- **Popups** (`assets/js/projects.js`): each `<article class="project-card">` in `#research` has a `<button class="project-card__button">` (card face: `.project-card__title` + `.project-card__summary`) and a sibling `<template>` holding the full text. Clicking clones the template into the shared `<dialog id="project-modal">` at the bottom of `index.html`. To add a project, copy an existing `<article class="project-card">` block; no JS change is needed. The sidebar's `[Talks]` button (`.sidebar-modal__button`) uses the same mechanism and takes its heading from `data-project-title`.
  - Deliberate choices documented in `projects.js`: the page behind an open dialog stays scrollable (do not add a body scroll lock), and the dialog body is emptied on close to stop GIFs.
- Layout uses `#floatedL` / `#floatedR` divs for image floats beside text. These ids repeat throughout the page; that is how the existing markup works.

## Styling

`assets/css/main.css` is the live stylesheet and is edited directly. `assets/sass/main.scss` is the template's original source and is **out of date**: it lacks the custom styles (`.project-card`, `.project-modal`, `.news-flash`, …). Do not regenerate `main.css` from the SCSS, or those styles will be lost.

## Assets

Images go in `images/` (institution logos in `images/logos/`), PDFs (thesis, posters) in `pdfs/`, and both are referenced with relative paths such as `./images/...`.
