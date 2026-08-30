# 86 Sauces

A single-page marketing site for 86, a small-batch fruit and dessert sauce maker. It presents the flavor lineup with pricing for both classic-sugar and stevia versions, so people can see what's on offer before ordering.

## Tech

Plain static HTML/CSS/JS — no framework or build step. All flavor data (names, prices, descriptions, colors) lives in a single JavaScript array near the bottom of `index.html` and the page renders itself from that data.

## Run locally

Open `index.html` directly in a browser, or serve the folder with any static server:

```bash
npx serve .
```

## Deploy

The site is a static folder deployed via Netlify (`netlify.toml` sets `publish = "."`). No build command is needed.
