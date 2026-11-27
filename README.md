# Ernesto Cisnero: portfolio

Static portfolio site built with [Astro](https://astro.build).

## Run it

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # outputs to dist/
npm run preview  # serve the production build locally
```

Requires Node 22 or newer.

## Structure

```
src/
  layouts/BaseLayout.astro   <head>, meta/OG tags, header + footer around every page
  components/
    Header.astro
    Footer.astro
    ProjectCard.astro        reusable card; add more projects by reusing it
  pages/
    index.astro              home: hero, work, about, contact
    work/rootizen.astro      case study (route: /work/rootizen)
  styles/global.css          design tokens (colors, spacing) + shared styles
public/favicon.svg
```

Each file in `src/pages/` becomes a URL. Component styles in `<style>` blocks are scoped to that component.

## Fill in before publishing

- Replace every `[bracketed]` placeholder in `index.astro` and `work/rootizen.astro`.
- `index.astro`: set `email`, `github`, `linkedin`, `appStoreUrl`.
- `astro.config.mjs`: set `site` to your real domain.
- `ProjectCard.astro`: swap the "R" circle for your real app icon (put it in `public/`) and the placeholder phones for real screenshots.
- Replace the black App Store button with Apple's official badge.
- `rootizen.astro`: set `appStoreId` to enable the Smart App Banner.
- Add an Open Graph image (1200x630) in `public/` and reference it in `BaseLayout.astro`.

## Deploy

Push to GitHub, then connect the repo to Cloudflare Pages, Netlify, or GitHub Pages.
Build command: `npm run build`. Output directory: `dist`.
