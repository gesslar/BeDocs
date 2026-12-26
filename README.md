# bedoc.gesslar.io

The documentation site for [BeDoc](https://github.com/gesslar/BeDoc), built
with [Astro](https://astro.build/) and
[Starlight](https://starlight.astro.build/).

## Installation

```bash
npm install
```

## Local development

```bash
npm run dev
```

This starts a local development server. Most changes are reflected live
without restarting it.

## Build

```bash
npm run build
```

This generates the static site into `dist`. `npm run preview` serves that
build locally.

## Where things are

| Path | Holds |
| --- | --- |
| `src/content/docs/` | The pages, as Markdown and MDX |
| `astro.config.mjs` | Site settings and the sidebar |
| `src/styles/custom.css` | Styling on top of Starlight |
| `public/` | Files served as they are |

## Deployment

A push to `main` builds and deploys the site through the `Release Starlight`
workflow.
