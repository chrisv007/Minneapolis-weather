# minneapolis-weather

A personal weather triangulation dashboard for Minneapolis, MN, comparing forecasts from NWS, GFS, ECMWF, ICON, HRRR, and Pirate Weather.

This is a static, mostly-keyless, client-side-only app: it fetches public weather APIs (NWS, Open-Meteo) directly from the browser at runtime, with no server and no build step. The optional Pirate Weather data source requires an API key that you supply yourself in the page; it is stored only in your browser's `localStorage` and is never committed to or transmitted through this repo.

Live URL: https://minneapolis-weather.chris-vierig.workers.dev

## What's on the page

- **Today strip** — sunrise, sunset, max UV, the measured dew point with a comfort word, and air quality.
- **Next 2 hours** — a 15-minute precipitation nowcast per source, with HRRR labelled as the only genuinely sub-hourly feed.
- **How much do the sources disagree?** — agreement strips for temperature, dew point, gusts, precip totals, precip type, and onset timing.
- **Current conditions by source** — every variable, every source, side by side, with a consensus column.
- **Next 24 hours** — hourly temperature, dew point, and precip-probability charts with a source-spread ribbon.
- **7-day outlook** — a median headline per day, a temperature-uncertainty cone from the GFS ensemble, and a **precipitation timing track** that gives each source its own lane across the 24 hours of a day, so you can see when each model expects precipitation and whether they agree. Tap a day for every model's numbers, including its own daytime dew point.
- **Pirate Weather** — optional 1-minute nowcast, if you supply a key.

## Reading the 7-day precipitation tracks

Each day that two or more sources expect precipitation gets one lane per source across that day, midnight to midnight. Bars that line up vertically mean the sources agree on *when* it falls; scattered bars mean they don't. Bar height is confidence (tall = likely, short = possible) and colour is type (green rain, blue snow, purple mix).

Under each day's lanes is that day's own hour scale, labelled at 12a / 6a / noon / 6p / 12a with short ticks on the 3-hour steps between, so you can read a start time straight off the bars without scrolling back to a shared axis somewhere else on the page.

The sources don't all publish the same fields, and the page doesn't pretend otherwise: NWS gives an hourly chance but no hourly amount, ECMWF gives an amount but no chance, and GFS and ICON give both. Hatched cells mean a source publishes nothing for that hour, which is deliberately different from forecasting dry.

The day icon is judged over daylight hours only, and precipitation has to cover a real part of the day to earn a rain icon, so an overnight shower doesn't turn a fair day into a rainy one.

## Reading dew point

Dew point, not relative humidity, is how the page reports mugginess. Relative humidity moves whenever the temperature moves, so 70% means something different at dawn than at 3pm; dew point measures the moisture in the air itself, so the same number always describes the same air. The bands used throughout are: under 35° very dry, 35–49° dry, 50–59° comfortable, 60–64° sticky, 65–69° humid, 70–74° very humid, 75°+ oppressive.

It appears in four places: the measured value on the Today strip, an agreement strip in the disagreement panel, a 24-hour chart alongside temperature, and each source's own daytime figure in the 7-day expanded detail.

Where a source publishes no dew point of its own, it is derived from **that same source's** temperature and humidity and never blended across sources; where a source publishes nothing at all for a stretch, the cell reads `n/a` rather than a filled-in number.

## Developing

There is no build step and no test runner. To validate a change:

```sh
# syntax-check the inline script
node -e 'const fs=require("fs");fs.writeFileSync("/tmp/app.js",fs.readFileSync("index.html","utf8").match(/<script>([\s\S]*?)<\/script>/)[1])'
node --check /tmp/app.js
```

Pure logic functions (tier classification, percentile maths, window filtering, day-category selection) can be unit-tested by extracting the `<script>` block and evaluating it with mock inputs. Because the weather APIs are often unreachable from CI or a sandbox, rendering is best checked by stubbing `window.fetch` with synthetic payloads and loading the page in a headless browser at phone widths.

Deployment is automatic: pushing to `main` triggers a Cloudflare Workers build. Never run `wrangler deploy` by hand.
