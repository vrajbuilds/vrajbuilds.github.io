# Vraj Builds

The studio website for Vraj Builds: one page that shows every app the studio makes.

## Change things

- **Studio name, app cards and social links**: edit the `SITE` block near the bottom of `index.html`. The name updates the logo, headings, footer and tab title. Paste a URL into `social` to show that button.
- **Each app's own section**: Uptick and Sill each have a section in `index.html` (search for `===== Uptick =====` or `===== Sill =====`). To add a new app, copy one of those sections, give it a new `id` and colours, and add a card for it in `SITE.apps`.
- **Pictures** live in `assets/`.

## Preview

Open `index.html` in a browser. No build step.

## Hosting

Served with GitHub Pages from the `main` branch at vrajbuilds.github.io.
