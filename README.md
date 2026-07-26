# 🌍 Carbon Footprint Visualizer

An interactive web app that visualizes greenhouse-gas emissions per kilogram of
food products and recommends lower-impact alternatives.

Part of a sustainability-audit project: identify carbon hotspots and suggest
eco-friendly swaps.

## Features

- **Eco-Alternative Recommender** — pick a product and set an acceptable emissions
  limit; if it's over, the app suggests the lowest-impact alternative in the same
  category.
- **Category share of total emissions** (pie chart).
- **Carbon hotspots** — average emissions by category (bar chart).
- **All products ranked** — every food by footprint, colored red when above your
  chosen limit.

## Run it

It's a single self-contained file — no build, no server needed. Just open
`index.html` in any browser.

To publish with **GitHub Pages**: push this repo, then in the repo go to
*Settings → Pages → Build from branch → main / root*. Your app will be live at
`https://<username>.github.io/<repo>/`.

## Data

Greenhouse gas emissions per kilogram of food product — Poore & Nemecek (2018),
processed by Our World in Data. 38 products across 10 categories.

## Choosing the threshold

Food emissions are heavily right-skewed (most foods are low-impact plants, a few
are extreme outliers). The default limit of 10 is close to the dataset **mean**,
which flags only the genuine high-impact foods rather than half the catalog.
