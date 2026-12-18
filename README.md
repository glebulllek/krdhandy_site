# KRD HANDY — legacy landing repository (migration in progress)

**Repository status:** legacy copy; scheduled for retirement after the replacement Pages deployment is verified.  
**Canonical source of the landing site:** [`glebulllek/krdhandy_bot/landing/`](https://github.com/glebulllek/krdhandy_bot/tree/master/landing).

The landing assets were copied into `krdhandy_bot/landing/` and their Git blob SHAs were compared with this repository. The files matched at the time of the migration audit.

A GitHub Actions workflow has been added to `krdhandy_bot` to publish that directory through GitHub Pages. The new Pages source setting and a successful deployment still require verification. Until that is complete, do not assume that this legacy Pages site has been safely decommissioned.

## Maintenance rule

- Do not make new feature or content changes in this repository.
- Make all future landing, legal-page, SEO and image changes in `krdhandy_bot/landing/`.
- Do not delete this repository until the replacement URL, legal pages, assets and redirects/SEO behavior have been checked.
- This repository is retained temporarily as a migration reference only.

## Historical contents

This repository contains the former static KRD HANDY landing page and supporting assets: main page, legal pages, stylesheet, Open Graph image, `robots.txt` and `sitemap.xml`.

The Telegram bot, Mini App, backend, database and transaction workflows are maintained in `glebulllek/krdhandy_bot`.
