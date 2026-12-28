# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is Henrik I Christensen's academic CV website, built with [Hugo](https://gohugo.io/) and the [HugoBlox Academic CV template](https://hugoblox.com/). The live site at hichristensen.com is served by an Apache web server and updated by manual upload (see Deployment below). It is not deployed by GitHub Actions; GitHub Pages is not enabled and there is no deploy workflow. A leftover `netlify.toml` is from an earlier Netlify setup and is unused (the Netlify plugin module and its `_headers`/`_redirects` outputs have been removed).

Hugo version is pinned in `hugoblox.yaml` (`build.hugo_version`) and used by CI. The theme is the Bootstrap-based `blox-bootstrap/v5` module (imported in `config/_default/module.yaml`), whose styles are SCSS. Upstream HugoBlox no longer develops this theme (it moved to Tailwind in the HugoBlox "kit"), so it will not receive fixes for newer Hugo releases.

### Local theme overrides (`layouts/`)

Files under `layouts/` are copies of theme templates (from `blox-bootstrap/v5`, `blox-seo`, `blox-plugin-reveal`) patched to replace APIs deprecated in newer Hugo: `site.Data` → `hugo.Data`, `site.LanguageCode` → `site.Language.Locale`, `.Params.summary` → `.RawSummary`, `.IsNode` → `not .IsPage`, and `.Params.Lastmod`/`.Params.Date` → `.Lastmod`/`.Date`. They take precedence over the module versions. If Hugo reports a new deprecation in a theme template, copy that template into the same path under `layouts/` and patch it there.

### Build requirements

- Hugo (Homebrew's `hugo` works; it may be newer than the version pinned in `hugoblox.yaml`)
- **Dart Sass 1.x** on `PATH` (tested with 1.109.0) — required to compile the theme's SCSS; without it the build fails with `TOCSS-DART ... You need to install Dart Sass`. Do not use `brew install dart-sass`: it installs 2.x, which removed functions the theme's vendored Bootstrap uses (the build fails with `Undefined operation ...` or `<nil> can not be transformed`). Instead, download the 1.109.0 archive for your platform from the [Dart Sass releases](https://github.com/sass/dart-sass/releases/tag/1.109.0), unpack it, and symlink its `sass` script into a directory on `PATH`. CI pins the same version in `.github/workflows/build.yml`.

Expect many Dart Sass deprecation warnings from the theme's vendored Bootstrap SCSS and one `skipping template file ... sitemap.xml` warning from `blox-seo`; they come from the theme modules and do not fail the build. The build should otherwise have no Hugo deprecation warnings (check with `hugo --logLevel info`).

## Commands

```bash
# Local development server with live reload
hugo server

# Build for production
hugo --gc --minify

# Build including future-dated content (for preview)
hugo server --buildFuture

# Update Hugo modules (Go modules)
hugo mod tidy
```

## Content Structure

All site content lives under `content/`:

- `content/home/` — Homepage widgets (each `.md` file is a section widget; toggle with `active: true/false`)
- `content/authors/admin/` — Site owner profile (`_index.md` with bio, social links, avatar)
- `content/publication/` — Academic publications (one directory per paper)
- `content/project/` — Research projects
- `content/event/` — Talks and conferences
- `content/post/` — Blog posts

## Adding a Publication

Each publication is a directory under `content/publication/<slug>/` containing `index.md`. The front matter fields that matter most:

```yaml
title: "..."
authors: [...]
date: YYYY-MM-DDTHH:MM:SS-TZ
publication_types: ["1"]  # 0=Uncategorized, 1=Conference, 2=Journal, 3=Preprint, 4=Report, 5=Book, 6=Book section, 7=Thesis, 8=Patent
publication: "Full venue name"
publication_short: "SHORT-YEAR"
abstract: "..."
tags: [tag1, tag2]
projects: [project-slug]   # links to content/project/<slug>/
url_pdf: https://hichristensen.com/publication/<slug>/paper.pdf
```

Place the PDF as `content/publication/<slug>/paper.pdf` — it is served from the site's own domain.

## Configuration

- `config/_default/hugo.yaml` — Base URL, language, permalink structure, taxonomy definitions
- `config/_default/params.yaml` — Theme parameters, appearance, contact info
- `config/_default/menus.yaml` — Navigation menu items
- `hugoblox.yaml` — Hugo version pin (its `github-pages` deploy target is a template default and is not used)

## Deployment

Deployment is manual: build locally with `hugo --gc --minify` and upload the generated `public/` directory to the Apache server hosting hichristensen.com. Pushing to `main` does **not** update the live site.

GitHub Actions workflows in `.github/workflows/`:

- `build.yml` — Builds the site (installs Go, Dart Sass, and the pinned Hugo) to validate pull requests; also runnable manually. It does not deploy.
- `upgrade.yml` — Weekly scheduled job (Mondays) that runs the HugoBlox upgrade CLI. It fails every run (`Cannot migrate .../blox-bootstrap/v5 to github.com/HugoBlox/kit/...`) because the CLI cannot migrate the Bootstrap theme; it can be removed.
