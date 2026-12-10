# kawkawdev blog

notes, rants and random things i make and break.

## run locally

```sh
npm install
npx astro dev --background
```

open http://localhost:4321 — it reloads on save.

manage the dev server with `npx astro dev status`, `npx astro dev stop`, `npx astro dev logs`.

## build

```sh
npm run build
```

output goes to `dist/`.

## edit pages

- home: `src/pages/index.astro`
- about: `src/pages/about.astro`
- posts: add a `.md` file in `src/content/blog/` with frontmatter:

```md
---
title: 'my post'
description: 'what it is about'
pubDate: '2026-12-10'
---
```

## credits

built with [Astro](https://astro.build/) (MIT licensed), based on the Astro Blog
starter template / [Bear Blog](https://github.com/HermanMartinus/bearblog/) theme
(MIT licensed). see `LICENSE`.
