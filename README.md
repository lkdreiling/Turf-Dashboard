# ⛳ Turf Dashboard v0.2.1

Turf Dashboard is a web app for anyone who looks after grass: home lawns, sports fields, golf fairways and putting greens. For each site it shows how fast the grass can grow right now (growth potential), how much water is left in the root zone, when to water and how much, and dated windows for the jobs that matter: crabgrass preemergence, fertilizer, seeding, aeration, growth regulators, and pest and disease watch.

Grasses: creeping bentgrass, Kentucky bluegrass, perennial ryegrass, tall fescue, bermudagrass, zoysiagrass and buffalograss.

## 🚀 Quick Start (Web App)

Open **https://lkdreiling.github.io/Turf-Dashboard/** in any browser.

1. **Add a site:** tap **New site**, then pick the grass, how it is used (lawn, sports field, fairway or putting green), soil, and a ZIP code or address. Add your sprinkler rate to get run minutes.
2. **Read the page:** growth potential and mowing, the soil-water tank, jobs due in the next 10 days, the growth curve for the year, job windows, a two-week weather and disease-risk table, the water balance and a monthly nitrogen plan.
3. **Slide through the year:** the date slider at the top drives every section. Past dates use recorded weather, the next 16 days the forecast, and later dates normal weather. Pick next year in the year menu to plan ahead.
4. **Log irrigation** as you apply it; the water balance updates right away.

Your sites are stored only in the browser on that device. Nothing is sent to a server except weather and location lookups.

### 📱 Install as an app

* **iPhone (Safari):** Share, then **Add to Home Screen**.
* **Android (Chrome):** ⋮ menu, then **Add to Home screen** (or **Install app**).
* **Windows taskbar (Edge):** … menu, then **Apps**, then **Install this site as an app**. Right-click the icon in the taskbar and choose **Pin to taskbar**. In Chrome: ⋮ menu, then **Cast, save, and share**, then **Install page as app**.

### 🧾 Application records and regional pests

* Tap **Records** at the top to log fungicide, herbicide, insecticide, growth regulator and fertilizer applications (date, site, product, EPA number, rate per 1,000 sq ft or per acre, area, REI, applicator, weather, notes). Totals are worked out for you, the site page shows when people can go back on the turf, and **Download CSV** or **Print** gives you a copy for your files.
* The red pest row is picked for your state's extension region, so mole crickets show in the Southeast and annual bluegrass weevil on Northeast golf turf. A link under the row shows the rest.

## 🛠️ How it Works

* **Weather:** daily high and low, rain, FAO-56 reference ET and hourly humidity from Open-Meteo (ERA5 history, 16-day forecast, 10-year normal). No API key.
* **Growth potential:** the PACE Turf bell curve on daily mean temperature (68 °F best for cool-season, 88 °F for warm-season grass).
* **Water:** FAO-56 root-zone bucket with monthly turf crop coefficients (Meyer et al., 1985).
* **Disease risk:** Smith-Kerns dollar spot model, Fidanza brown patch index, Nutter Pythium rule, simplified gray leaf spot.
* **Job windows:** Michigan State GDDTracker and Purdue models, and university extension guides. Every window cites its source in the app; see `SOURCES.md`, which also lists every number that is an estimate.

## 📂 Project Structure

* `index.html`: the whole app (layout, grass and soil tables, weather, calculations).
* `manifest.webmanifest`, `sw.js`, `icon-*.png`: what makes it installable and usable offline.
* `run_turf_dashboard.bat`: opens the app from a downloaded copy on Windows.
* `SOURCES.md`: references and methods. `TODO.md`: backlog. `CLAUDE.md`: working notes for Claude.

## 🌐 Hosting

GitHub Pages serves the `main` branch root (the repository must be public on the free plan). Pushing to `main` updates the live app within a minute or two.
