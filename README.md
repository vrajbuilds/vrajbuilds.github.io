# Browse Builds

The studio website for Browse Builds: one page that lists every app the studio makes.

## Change things

Everything you'd normally change lives in one place, the `SITE` block near the bottom of `index.html`:

- **Studio name**: change `name`. It updates the logo, headings, footer and tab title.
- **Add an app**: copy one object in `apps` and fill it in. `status` is `live`, `building` or `soon`. Add the App Store link in `link` once it's live.
- **Social links**: paste a URL into `social` to show that button. Empty ones stay hidden.

## Preview

Open `index.html` in a browser. No build step.

## Going live

This repository is private and nothing is hosted yet. To publish later, turn on GitHub Pages (Settings > Pages, deploy from `main`) or connect it to a host like Netlify or Vercel.
