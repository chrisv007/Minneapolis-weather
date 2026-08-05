# Weather Dashboard — Project Notes

Working reference for the Minneapolis weather triangulation dashboard. Read this
before changing `index.html`. It captures the architecture, data sources,
endpoints, thresholds, design decisions, and known limitations so they don't get
relitigated by accident.

## Overview

- **Single file:** everything lives in `index.html` at the repo root — markup,
  CSS (in one `<style>` block), and JS (in one `<script>` block). No build step,
  no frameworks, no bundler, no external JS/CSS dependencies.
- **Runs entirely client-side.** All data is fetched live from public weather
  APIs in the browser at page load / on Refresh. There is no server.
- **Location is hard-coded:** `LAT=44.9778, LON=-93.265`, `TZ="America/Chicago"`
  (Minneapolis / MSP). All time formatting is pinned to that timezone via
  `Intl.DateTimeFormat`, so the display is correct regardless of the viewer's
  device timezone.
- **Purpose:** not just "what's the weather" but *triangulation* — show what each
  source says, quantify where they agree or disagree, and always label data as
  **observed** vs **official** vs **model**.

## Sources

Five primary sources drive the comparison (`ALL` = the render order;
`FC` = the four forecast sources used for spread/consensus math):

| id      | name         | kind        | notes |
|---------|--------------|-------------|-------|
| `obs`   | MSP Actual   | observation | live station reading, KMSP |
| `nws`   | NWS Official | official    | the human-adjusted government forecast |
| `gfs`   | GFS (NOAA)   | model       | via Open-Meteo |
| `ecmwf` | ECMWF        | model       | via Open-Meteo |
| `icon`  | ICON (DWD)   | model       | via Open-Meteo |

- `ALL = ["obs","nws","gfs","ecmwf","icon"]`
- `FC  = ["nws","gfs","ecmwf","icon"]` — consensus/spread is over these four.
  `obs` is the ground truth, never part of the "forecast spread."

Context / secondary feeds:

- **GFS ensemble** (`ensemble-api.open-meteo.com`) — many GFS runs, used to draw
  the 7-day uncertainty cone (10th/50th/90th percentile of daily highs).
- **Air quality** (`air-quality-api.open-meteo.com`) — US AQI + PM2.5 for the
  Today strip.
- **Sub-hourly nowcast** (`NOW_SRC`): HRRR (`gfs_seamless`, radar-fed, genuinely
  15-min native), plus ICON and ECMWF interpolated from hourly. Powers the
  "Next 2 hours" nowcast.
- **Pirate Weather** — the only keyed source. True 1-minute / 60-minute nowcast.
  Key is user-entered, stored only in `localStorage` (`pw_api_key`) with an
  in-memory fallback (`PW_MEM_KEY`). Never hard-code, commit, or print it.

### Endpoints

- Open-Meteo forecast: `https://api.open-meteo.com/v1/forecast`
  (`current`, `hourly`, `daily`; `forecast_days=7`; units °F / mph / inch).
- Open-Meteo minutely (nowcast): same host, `forecast_minutely_15=8`
  (eight 15-minute steps → 2 hours), fields `precipitation,rain,snowfall`.
- Ensemble: `https://ensemble-api.open-meteo.com/v1/ensemble`
  (`models=gfs_seamless`, `hourly=temperature_2m`).
- Air quality: `https://air-quality-api.open-meteo.com/v1/air-quality`
  (`current=us_aqi,pm2_5`).
- NWS points → forecast: `https://api.weather.gov/points/{lat},{lon}` then the
  returned `forecastHourly` and `forecast` URLs.
- NWS observations: `https://api.weather.gov/stations/KMSP/observations/latest`.
- Pirate Weather: `https://api.pirateweather.net/forecast/{key}/{lat},{lon}?units=us&exclude=hourly,daily,alerts`.

All Open-Meteo requests use `timeformat=unixtime`; timestamps are converted to ms.

## Data flow

`loadAll()` orchestrates everything and is called on load and on Refresh:

1. Fetch the five primary sources in parallel (`Promise.allSettled`) so one
   failure never blocks the others; each source's status is tracked
   independently in `state.sources[id]` (`loading` / `ok` / `error`).
2. Then fetch ensemble + air quality, then the sub-hourly nowcast sources.
3. Then Pirate Weather, only if a key is present.
4. `render()` runs after each phase; every panel degrades gracefully to
   "loading" / "n/a" / "unavailable" rather than throwing.

`state` shape: `{ sources:{id:{status,data,error}}, ensemble, air, now, pw, updatedAt }`.
Helpers: `cur(id)` = current conditions, `okd(id)` = full data when status ok.

## Panels (top → bottom)

1. **Today strip** — sunrise, sunset, max UV, dew point (with comfort band), US
   AQI (with category label). The dew point is the **measured** station value
   and is labelled `Dew point (actual)`; if the station is down it falls back to
   the four-forecast median and the label changes to `Dew point (consensus)`
   rather than swapping provenance silently.
2. **Next 2 hours — precipitation nowcast** — per-source 15-min bars over a
   shared 2h timeline; only HRRR is native sub-hourly, the rest are interpolated
   and labeled as such. Anchored by an "Observed now at MSP" line when the
   station reports active precip. A source modeling no measurable precip
   renders as a compact one-line row (label + dotted baseline) instead of a
   tall empty chart; the timeline axis and type legend only appear when at
   least one source shows bars.
3. **How much do the sources disagree?** — a plain-language headline + the "now"
   temperature/big-number summary, then spread strips and categorical rows.
4. **Current conditions by source** — the full grid; units live in the row
   label so value cells stay narrow on a phone; bold ▲ (red) = highest / bold
   ▼ = lowest among forecasts; `Cons.` column = median of the four. The table
   scrolls sideways on narrow screens with CSS scroll-shadow cues.
5. **Next 24 hours** — temperature, dew point, and precip-probability line
   charts with a min–max ribbon and a bold consensus (median) line. The dew
   point chart sits between the other two, because it is read against the
   temperature line: a flat dew point under a rising temperature is an
   afternoon that gets hotter without getting muggier. Its caption names the
   **peak consensus** value and the band it lands in, since a bare °F axis
   means nothing to a non-specialist. If only one source publishes, the caption
   says so instead of calling it a consensus; if none do, the chart is replaced
   by a one-line explanation rather than an empty grid.
6. **7-day outlook** — see below.
7. **Pirate Weather — minute by minute** — 1-minute intensity + chance track for
   the next 60 minutes (only when a key is entered).
8. **Source status** — per-feed connection state.

> Panel order note: the Pirate Weather panel sits near the end, directly above
> Source status, so the minute-nowcast (which needs a user key and is optional)
> lives with the other end-of-page context rather than interrupting the main
> comparison flow.

## Spread / agreement logic

`level(range, lo, hi)` buckets a numeric spread into `low` / `med` / `high`,
mapped to labels ("High agreement" / "Some spread" / "High disagreement") and the
green / amber / red palette. Thresholds are per-metric and intentionally tuned:

The spread-strip *track* is threshold-anchored (`spreadTicks`): its full width
always represents at least 1.5× the high-disagreement threshold, centered on
the values' midpoint, so agreeing sources visibly cluster and only real
disagreement spreads the beads out (previously min–max always stretched to
full width, which made 0.01" of spread look like a split). Beads that would
overlap drop to a lower "lane" on a short gray stem — same horizontal
position means same value; this keeps sources with identical values visible
instead of hiding behind one another.

When only **one** source reports a metric, the strip's chip reads "Only 1
source reporting" in gray instead of an agreement verdict. A zero spread across
a single value is not agreement, and the old behaviour showed "High agreement ·
0°F" off one number. This applies to every strip, but it matters most for dew
point, the field sources most often omit.

Dew point deliberately reuses the **same 3 / 6 °F thresholds as temperature**
so the two strips can be read against each other — "they agree on the
temperature but split on the dew point" is a meaningful and common signal, and
a different scale would bury it.

| metric                    | low < | med ≤ | unit |
|---------------------------|-------|-------|------|
| Temperature (now)         | 3     | 6     | °F   |
| Dew point (now)           | 3     | 6     | °F   |
| Wind gusts (now)          | 8     | 15    | mph  |
| Precip total, next 24h    | 0.05  | 0.2   | in   |
| Daily high temp           | 3     | 6     | °F   |
| Daily precip chance        | 20    | 40    | %    |
| Daily gusts               | 8     | 15    | mph  |

The plain-language headline in `renderNowSummary()` names a dew point split
(as "how humid it feels") on the same `high` threshold, alongside temperature,
precip occurrence, type, and onset.

Derived signals: `expects24` (any hour ≥50% chance or ≥0.01" in 24h),
`nextOnset` (first hour crossing that bar), `precipTotal24`, `ptype24`
(rain / snow / mixed classification from hourly snow vs liquid).

Precip **timing tiers** for the 7-day raster (`precipTier`, per hour, per
source): likely = ≥50% chance **or** ≥0.01"; possible = ≥30% **or** ≥0.004".

Precip **intensity tiers** for the bar charts:
- Nowcast (`nowcastTier`, inches/15-min step): >0 → 0.5, ≥0.005 → 1, ≥0.02 → 2, ≥0.06 → 3.
- Pirate (`pwTier`, in/hr): <0.002 → 0, <0.017 → 0.5, <0.1 → 1, <0.4 → 2, else 3.
- Type colors are shared: rain `#8BC34A`, snow `#4A90D9`, mix/sleet `#8E5FC4`.

## Dew point

Dew point is the project's humidity signal, chosen over relative humidity
because it doesn't move with the temperature: 70% RH means different things at
dawn and at 3pm, while 65°F dew point describes the same air whenever you read
it. In Minneapolis it is the number that answers "is today muggy" in summer and
"is the air painfully dry" in winter.

**Comfort bands** (`DP_BANDS` / `dewCat()`), the conventional scale extended at
the dry end for local winters:

| band        | °F      | band       | °F      |
|-------------|---------|------------|---------|
| very dry    | < 35    | humid      | 65–69   |
| dry         | 35–49   | very humid | 70–74   |
| comfortable | 50–59   | oppressive | ≥ 75    |
| sticky      | 60–64   |            |         |

The band colours are **categorical labels**, the same treatment `aqiCat()`
already gets. They are not the precipitation palette and encode no intensity,
so they don't touch the "colour encodes type, not intensity" rule, which is
about the precip bars.

**Where it appears:** the Today strip (measured), the "Dew point (now)" spread
strip, the 24-hour chart, the 7-day expanded detail column, and the existing
Current-conditions grid row.

**Provenance.** Open-Meteo hourly already requested `dew_point_2m`; it is now
carried on each hourly row as `dew`. NWS publishes an hourly `dewpoint` in
**°C** (converted), while `p.temperature` on the same period is already °F —
don't convert that one. When a source publishes no dew point, it is derived via
`dewFromTempRH()` (Magnus, ±0.1°C) from **that same source's own** temperature
and relative humidity. That is a unit conversion within one source, not a
cross-source blend, and it is what lets ECMWF appear at all. Where a source
publishes neither, the value stays `null` and renders `n/a` — never
back-filled, never borrowed from a neighbouring source.

## 7-day outlook (current design)

Rendered as a **per-day list of expandable rows** (`<details>`/`<summary>`, no
JS wiring needed). The goal is a headline that scans cleanly down the week while
the full per-model triangulation stays one tap away. This section used to show
only high temperature; it now carries temp, precipitation, and wind.

**Headline (always visible summary), a median of the four forecasts:**

- A **condition icon** (hand-built inline SVG, no external assets): sun, sun +
  cloud, cloud, fog, rain cloud, snow cloud, wintry mix, thunderstorm. The icon
  reflects the **median condition across the sources** — see icon logic below.
- **Median high / low** temperature.
- **Median precip chance** with a type-colored dot (green rain · blue snow ·
  purple mix) and, when modeled, the **median amount** (liquid inches, or snow
  inches on a snow day).
- **Median wind gust.**
- The **agreement squares** (T / P / W) for high temp, precip chance, and gusts
  (green agree · amber some spread · red split), same thresholds as before.
- A second summary line holds the **temperature-high uncertainty bar**: a
  horizontal bar spanning the **ensemble 10–90% range**, a tick at the
  **ensemble median**, a hollow marker for the **4-model consensus** high when
  it diverges by ≥1°, and the numeric 10–90 range on the right. One **shared
  temperature scale** across all seven rows (endpoints printed in a footer)
  keeps bars comparable; the cone visibly widens toward the far-out days.
  Fallback when the ensemble feed is down: the bar shows the four-model
  lowest–highest spread and the consensus median, with an "ensemble unavailable"
  note.

**Day headline icon:** built by `dayCatHourly()` from each source's **hourly**
codes over the **sunrise-to-sunset** window, then combined across sources with
`modalCat()` (ties break toward the more significant weather). Two gates keep
it honest:

- `hourSkyCat()` only counts an hour as precipitation if it clears
  `precipTier >= 1`; otherwise the sky is downgraded to cloudy. This is what
  stops NWS wording like "Chance Showers And Thunderstorms" at 10% from
  painting a whole day as stormy.
- `sourceDayCat()` requires precipitation to cover `max(3, 25%)` of the
  daylight hours before a precip icon wins. Thunder needs only 2 hours,
  since storms are brief but worth surfacing.

`dayCat()` (the old daily-`weather_code` path) survives only as a fallback for
days where no source published hourly data. Do not promote it back to primary:
Open-Meteo's daily code is the day's most severe hour, which produced rain
icons on days with a 5% median chance.

**Precipitation timing raster (visible when 2+ sources expect precipitation):**
the precipitation counterpart to the temperature cone. Each day
gets one lane per forecast source across the **24 local hours**, so vertical
alignment across lanes reads as agreement on *when* precipitation falls and
scatter reads as a timing split. Days with a weaker signal (one lone source,
or nothing above "possible") collapse to a one-line summary naming the source
and its window (`timing.strong` / `timing.wetIdx`), because a full raster of
near-empty lanes on every day buried the days that mattered.

- **Bar height = confidence**, colour = type (the usual rain/snow/mix). Two
  tiers only, per `precipTier()`: **likely** (full height) at ≥50% chance or
  ≥0.01" in that hour, **possible** (38% height) at ≥30% or ≥0.004".
- **Sources are read on the fields they actually publish.** Either field can
  trigger a tier, which matters because NWS has an hourly chance but no
  hourly amount, ECMWF has an amount but no chance, and GFS/ICON have both.
  Without the OR rule the two one-sided sources would show fake disagreement.
- **Hatched cells = that source publishes nothing for that hour**, which is
  deliberately distinct from "forecasts dry" (`nod[]` in `precipLane`). NWS
  hourly runs out around 156h, so the last day or two of its lane is hatched.
- On **today**, the elapsed part of the track is shaded so past hours aren't
  read as forecast.
- **The hour scale is printed under each day's own lanes** (`WP_SCALE`), not
  once at the top of the week. Every track uses the same midnight→midnight
  scale, so one shared axis was technically sufficient, but a wet day sits a
  screen or more below the top of the list on a phone, which left its bars with
  no readable time at all. The scale carries labelled ticks at
  12a / 6a / noon / 6p / 12a plus short unlabelled ticks on the 3-hour steps
  between; `WP_GRID` draws the matching gridlines inside each track, 6-hour
  lines solid and 3-hour lines lighter. Don't consolidate it back to a single
  week-level axis.
- Scale and tracks share one flex geometry (a 38px name gutter, a 4px gap, then
  `flex:1`), so labels line up with the hours they mark at any width without
  hard-coded offsets. Anything added to this block should reuse that same
  three-part row rather than re-deriving the indent.
- The header line carries a plain-language verdict from `precipDayTiming()`:
  "timing agrees" (<3h onset spread), "onset differs ~Nh", "N of M expect
  precip" when some sources are dry, or "chance only, none likely". The
  window shown next to it is the span where **at least half** the reporting
  sources call precip likely. Sources with no data are excluded from the
  denominator entirely.
- Days where every source models dry collapse to a single slim "no
  precipitation modeled by any source" line, so a wet day stands out.

**Expanded detail (tap a day):** a compact per-source table — one row each for
NWS / GFS / ECMWF / ICON with that model's own **Hi/Lo, dew point, precip
chance, precip amount, When, and gust**, plus a **Median** footer row. `Dew pt`
is that source's **median over the daylight window** (the same sunrise-to-sunset
hours the icon uses): median rather than max so one spiky hour can't label a day
muggy, and daylight rather than all 24 hours because that's the part of the day
a person is actually out in. Adding this seventh column pushed the table past a
phone's width, so `@media (max-width:400px)` trims its cell padding; at ≥360px
it now fits with no sideways scroll (at 320px it still pans inside `.scroll`,
as it did before). `When` is that
source's own first→last likely hour; the median row's `When` is the
half-the-sources consensus window. Below it, **daily amount bars** put each
source's liquid total on one shared week-wide scale (so days compare to each
other, not just sources within a day), with NWS shown as "no amount" rather
than zero. Provenance stays honest: NWS publishes no precip amount and ECMWF
no precip chance, both shown as `n/a` rather than a fabricated value.

### Icon / median-condition logic

Each source is mapped to one of eight shared categories
(`clear, partlycloudy, cloudy, fog, rain, sleet, snow, thunder`):

- Model sources (GFS/ECMWF/ICON) map their **WMO `weather_code`** via
  `codeCat()`.
- NWS has no code, only a text `shortForecast`, so `textCat()` classifies that
  string (checking "mostly sunny"/"partly" before generic "sunny"/"cloud" so
  partly-cloudy wording doesn't fall through to clear or cloudy).

Both classifiers now run per **hour** (`hourSkyCat`) rather than on the daily
summary, and `modalCat()` takes the **modal** category across whatever sources
reported; ties break toward the more significant weather
(thunder > snow > … > clear) so a genuine split doesn't hide an active-weather
day behind a calm icon. That same tie-break applies *within* a source in
`sourceDayCat()`, so a day evenly split between clear and partly cloudy reads
partly cloudy. The dot color for the precip type follows the chosen category
(snow → blue, sleet → purple, everything else → green rain).

See the 7-day section above for the daylight window and coverage gates that sit
on top of this classification.

## Design conventions

- Design tokens live in CSS `:root`; each source has a fixed color reused
  everywhere (legend, ticks, chart lines, status dots) — keep them consistent.
- Numbers use a monospace font so columns align.
- **Mobile-first.** The user is almost always on an iPhone. Panels must stay
  scannable on a narrow screen; test at ~360px wide.
- Charts are hand-built inline SVG (`chartSVG`) with a viewBox and
  `preserveAspectRatio` so they scale fluidly — no chart library. The viewBox
  is 360 wide (≈ a phone's CSS width) so 10px axis text renders at true size
  on mobile instead of being scaled down; on wide screens the SVG is capped
  at 560px via CSS so text doesn't balloon.
- UI copy is honest about limits: label model vs observed, native vs
  interpolated, and don't overclaim precision.

## Known limitations (don't "fix" these blindly)

- **NWS forecast** publishes no pressure, visibility, or precip *amount* — those
  cells show `n/a` by design. It also has no sub-hourly feed.
- **ECMWF** (via Open-Meteo) carries no precip probability, so it's excluded from
  the precip-probability chart and some spread rows. In the 7-day timing raster
  it is read on **amount alone**, which makes it look dry on low-confidence days
  where the other models show "possible" bars off their chance figure. That's a
  real gap in what ECMWF publishes, not a bug to normalise away.
- **NWS hourly coverage stops around 156h**, short of the 7th day, so the tail of
  its timing lane is hatched "no hourly data". Never render that as dry. The
  same horizon is why NWS's `Dew pt` reads `n/a` on the last day or two.
- **Dew point is deliberately absent from the 7-day headline row and from the
  T/P/W agreement squares.** Both are already at their width limit on a phone
  (two media queries exist purely to stop the gust number colliding with the
  squares), and model dew point skill at day 5+ is weak enough that a
  headline-level number would imply more than it's worth. It lives one tap down
  in the detail table instead. Revisit only alongside a real rethink of that
  row's layout, not as a quick addition.
- **Models can read dry while it's actually raining.** A stale or coarse run may
  show ~0 amount during spotty/just-started precip. This is why nowcast panels
  surface an "Observed now at MSP" line to anchor on the real station.
- **ICON / ECMWF nowcast rows are interpolated** from hourly data, not native
  sub-hourly — they read smoother than HRRR and are labeled accordingly.
- **The ensemble cone is GFS-only**, so it reflects GFS run-to-run spread, not
  cross-model spread. The cone naturally widens with lead time; that's expected
  uncertainty growth, not "disagreement."
- **Pirate Weather is optional and keyed.** Without a key the panel just shows a
  key-entry prompt; the rest of the dashboard is fully functional without it.

## Working checklist

- Make targeted edits; preserve working functionality.
- Validate: extract the `<script>` block and run `node --check`; unit-test pure
  logic (tier classification, comfort-band classification, percentile math,
  window filtering, wording) with small mock inputs where practical. The async
  fetchers are testable too: they only touch `fetch`, so evaluating the script
  in a `vm` with a stubbed `fetch` catches unit and fallback bugs (this is how
  the °C-vs-°F dew point conversions are covered). Note that `const`/`let`
  bindings don't land on the vm's global object — re-export any you need.
- When sharing code in chat, give the **whole file or full copy-paste blocks** —
  never partial snippets (the user cannot merge fragments).
- Commit, push to `main`, confirm the push, and **stop** — Cloudflare Workers
  Builds deploys automatically on push. Never run a deploy command locally.
