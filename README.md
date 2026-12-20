# Goclever Devtools

A static, carefully curated catalog of browser-based developer tools, published at **https://devtools.goclever.in**.

## Features

- 15 reviewed developer resources across code, data, debugging, networking and security.
- Instant search, category filters and browser-local favorites.
- Permanently dark interface; there is deliberately no theme switcher.
- Direct external links with `noopener`/`noreferrer`, visible privacy cautions and no third-party embeds.
- Responsive, accessible static pages with no accounts, analytics or external font requests.
- Custom 404 page and mobile layouts.

## Development

Requires Bun 1.4.5 or newer.

```sh
bun install --frozen-lockfile
bun run dev
```

Validate a production build:

```sh
bun run lint
bun run build
bun run test:e2e:install
bun run test:e2e
```

Playwright serves `dist/` through `astro preview`, so run `bun run build` before the end-to-end tests.

## Editing the catalog

Edit `src/data/tools.ts`. Each entry contains its destination, description, category, search keywords, labels, caution text and last verification date. No individual tool pages or client-side framework are required.

Only apply labels such as **Runs locally**, **No signup**, **Free** and **Free tier** after reviewing the external service. External tools belong to their respective owners; Goclever curates these links and does not operate the linked services.

Site identity and theme behavior live in `src/config.ts`. Shared page structure is in `src/layouts/BaseLayout.astro`, catalog markup is in `src/pages/index.astro`, and interactions are in `src/scripts/catalog.ts`.

## Deployment

- `.github/workflows/ci.yml` validates linting, the production build and Chromium end-to-end tests on pull requests and non-main branches. The manual checkout step supports this repository's SHA-256 object format.
- `.github/workflows/deploy.yml` builds and deploys `main` through **GitHub Pages**, following the same Astro action pattern as the reference site.
- `.gitlab-ci.yml` runs lint/build checks and can deploy the generated static site through **GitLab Pages** on the default branch when the repository is connected to GitLab.
- `public/CNAME` contains `devtools.goclever.in` and is copied into every production build. GitLab Pages ignores this file; GitHub Pages uses it for the custom domain.
- DNS and hosting custom-domain settings are managed outside this repository.

Both GitHub Pages and GitLab Pages deployment paths are included. As checked on 2026-12-20, public DNS for this subdomain points to `goclever.github.io`; using GitLab Pages as the live host requires the corresponding GitLab repository setup and a DNS change.
