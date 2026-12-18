# KRD HANDY — public website deployment

This repository is the **public static deployment target** for the KRD HANDY landing site. GitHub Pages serves the contents of the `main` branch from the repository root:

https://glebulllek.github.io/krdhandy_site/

## Source of truth

The canonical application and editable landing source live in the private repository:

- [`glebulllek/krdhandy_bot`](https://github.com/glebulllek/krdhandy_bot)
- [`landing/`](https://github.com/glebulllek/krdhandy_bot/tree/master/landing)

A workflow in the private repository copies the static contents of `landing/` into this repository. Do not make feature, legal, SEO or design edits here; make them in the private source repository and let the workflow publish them.

## Contents

This repository contains only public static website assets: HTML pages, CSS, SEO files, JSON snapshots and images. It must never contain bot source code, database files, user data, credentials, API tokens or private configuration.

The root `README.md` is deployment documentation and is intentionally excluded from automated synchronization.

## Deployment

- Source workflow: `glebulllek/krdhandy_bot/.github/workflows/pages.yml`
- Destination branch: `main`
- Destination path: repository root
- Authentication: fine-grained token stored as `KRDHANDY_SITE_TOKEN` in the private source repository's Actions secrets
- Required token permission: Contents — Read and write, restricted to this repository

GitHub Pages must remain enabled for this public repository and configured to publish from `main` / root. Verify the Pages deployment after the source workflow completes.

## Safety

Treat every file in this repository as public and inspect changes for accidental secrets or personal data before publication. Never add backend code or runtime configuration.
