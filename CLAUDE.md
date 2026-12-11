# CLAUDE Working Notes

## Project Goal
A turfgrass version of Crop Dashboard (sister repo `field-book`): growth potential, soil water balance and irrigation, and dated job and disease windows for turf managers. Grounded in peer-reviewed research and university extension guides, plus books the owner supplies (core: Kirkham, *Principles of Soil and Plant Water Relations*, 3rd ed., 2023). The owner does not code; Claude owns the design and build.

## Current Workspace
- Whole app: `index.html` (one file: HTML, CSS and JavaScript, no build step, no libraries). CSS is shared in spirit with field-book.
- Install/offline: `manifest.webmanifest`, `sw.js`, `icon-180.png`, `icon-192.png`, `icon-512.png`.
- Windows launcher for a local copy: `run_turf_dashboard.bat`.

## Current State
- Hosted on **GitHub Pages** from `main` (root) at https://lkdreiling.github.io/Turf-Dashboard/ (repo renamed from `turf-dashboard` to `Turf-Dashboard`, Dec 2026).
- No server, no accounts. Sites and irrigation logs live in `localStorage` (`turf-v1`); weather cached per site (`turf-wx-<id>`), refreshed once a day.
- Three sample sites (bentgrass green in Madison, bluegrass lawn in Lincoln, bermudagrass fairway in Stillwater) use synthetic weather and are labelled as samples.

## Architecture
1. **Data:** Open-Meteo forecast (`past_days` up to 92, 16-day forecast, hourly `relative_humidity_2m`) + archive (this year from Jan 1 with hourly humidity, and a 10-year daily normal). Daily RH mean and hours ≥ 90% are computed from hourly values.
2. **Model (`run()`):** calendar-year rows (recorded, forecast, then normal) → GP, 7-day means, GDD accumulators → job windows (`JOBS`, helpers `X.up/dn/g/span/pgr`) and disease risk (`RISK`) → FAO-56 water balance → monthly N plan.
3. **Display:** hero (GP, mowing, freeze dates, jobs and red risk warnings), GP curve, gantt (one shared red pest/disease row with numbered bars, dark ticks on high-risk days, and red blurbs), risk table, water chart, irrigation log, N table.

## Method Notes
See `SOURCES.md` (methods, estimates list, references). Keep the "Estimates to check" list in sync when adding numbers that are not from a published model.

## Versioning
- `vMAJOR.MIDDLE.MINOR`. Version lives in `README.md` title and the footer in `index.html` ("Turf Dashboard vX.Y.Z"). Bump the `turfdash-vN` cache name in `sw.js` when `index.html` changes.
- Current: **v0.2.2** live on `main`; **v0.2.3** ("How to use this app" training video at the bottom of the page, `video/turf-training.mp4`, `sw.js` skips `.mp4`; `[hidden]` CSS fix for the own-soil box) in development on branch `claude/project-thread-y6hxtf`. When the app changes, re-record the affected video chapters. Soils must stay in step with Crop and Irrigation Dashboard; "My own numbers" (`soil:'own'`, `f.tex`) uses the shared `soilOf`/`texClass`/`srWater` block (word-for-word the same in all three apps).
- Regional pests: a `JOBS` item can carry `rg` (region keys from `RG` and/or state codes); `stateOf()` picks the state from the State menu, geocoder, place name or nearest state center. Application records live in `ST.apps` inside `turf-v1` on the `#records` page. This code is shared word-for-word with Crop Dashboard; change both together.

## Git / Push Workflow
- The owner pushes with GitHub Desktop. `main` is the deploy branch; work on version branches (`v0.1`, ...) and confirm with the owner before merging to `main`.
- Keep the owner's name out of public files.

## Runtime Notes
- Plain words, imperial units, every number explained. API values inserted as text (escaped).
- Product labels always win over app herbicide/fungicide/PGR windows; the app says so.
- Cloud sandbox cannot reach Open-Meteo; test with Playwright route mocks and the sample sites.
