# Graph-Based Emergency Routing System with Risk-Aware Path Optimization

Advanced real-time crisis optimization system made by **Viren Singh**.

This version is built around a single map-centered decision UI that makes the algorithmic pipeline visible:

```text
Input: hazard data + graph nodes + route stress
Process: weighted graph routing + capacity flow
Output: safest feasible path + risk score
```

It can run with the Node.js backend for live data, and it can also be hosted as static files on GitHub Pages using the browser fallback engine.

## Region: North Bay wildfire corridor, California

This build is scoped to one real, named multi-county region instead of six global demo
cities: 11 cities across Sonoma, Napa, Marin, Solano, Mendocino, and Lake counties -
Santa Rosa, Petaluma, Sonoma, Healdsburg, Napa, Greenbrae, Novato, Fairfield, Vallejo,
Ukiah, and Lakeport. That's a real, repeatedly-burned wildfire corridor (2017 Tubbs
Fire, 2018 Mendocino Complex Fire - the largest wildfire in California history at the
time, 2019 Kincade Fire, 2020 Glass Fire, 2020 LNU Lightning Complex Fire, 2015 Valley
Fire) with real hospitals and real open facility data to build on - see "What's real vs.
modeled" below.

## What's real vs. modeled (read this before pitching it to anyone)

**Real:**
- USGS earthquake feed (M4.5+, past day).
- Open-Meteo weather forecast (temperature, precipitation, wind).
- Hospital names, locations, and licensed bed counts for all 12 hospitals across the 11
  cities: Santa Rosa Memorial (338 beds, Level II Trauma Center), Kaiser Permanente
  Santa Rosa (173 beds), Petaluma Valley Hospital (80 beds), Sonoma Valley Hospital (51
  beds), Healdsburg Hospital (38 beds), Providence Queen of the Valley Medical Center,
  Napa (198 beds, Level III Trauma Center), MarinHealth Medical Center, Greenbrae (327
  beds, Level III Trauma Center), Novato Community Hospital (47 beds), NorthBay Medical
  Center, Fairfield (154 beds), Sutter Solano Medical Center, Vallejo (106 beds),
  Adventist Health Ukiah Valley (50 beds), Sutter Lakeside Hospital, Lakeport (27 beds,
  Critical Access Hospital). Sourced from California HCAI facility records (hcai.ca.gov).
  See `cities.js` for the exact HCAI facility IDs and per-hospital source notes.
- Road routing distance/time (`routing.js`): real OSRM driving routes when reachable,
  clearly flagged when not, including the actual road-following route geometry (not
  just distance/duration) so the map draws real roads instead of straight lines.
- Dijkstra shortest-path and Edmonds-Karp max-flow implementations.

**Modeled, not measured (and disclosed as such at runtime):**
- Response team, ambulance, and medical-kit counts per hospital. No public live
  registry of EMS fleet counts per facility exists for any of these counties, so these
  are derived from each hospital's real bed count via a fixed ratio (see
  `deriveOperationalCapacity` in `cities.js`). Swap in real county EMS agency fleet data
  (Sonoma County EMS Agency / Coastal Valleys EMS Agency, Napa County EMS Agency, Marin
  County EMS Agency, Solano County EMS Agency, Mendocino Coast / Coastal Valleys EMS,
  Lake County EMS Agency) before relying on this for anything beyond a demo.
- Incident severity and affected-population estimates: derived from real earthquake
  magnitude / weather signals via a documented formula, not a casualty model.
- Road routing falls back to a curved distance estimate (visually flagged as dashed on
  the map) when OSRM is unreachable
  (rate-limited, timed out, or offline) - every route is tagged `routingSource:
  "osrm-road-network"` or `"great-circle-estimate"`, and the app's status panel reports
  how many of each were used on every run.

**Not yet built:**
- A backtest against a real historical event in this region (natural next step: the
  2017 Tubbs Fire or 2019 Kincade Fire).
- A live wildfire data feed (e.g. NASA FIRMS active-fire data or CAL FIRE incidents) -
  right now wildfire risk is a static per-city score, not a live signal like the
  earthquake/weather feeds are.
- An exportable one-page report/output.

## Upgrades included

- Real USGS earthquake feed ingestion.
- Real weather ingestion with Open-Meteo.
- Real road routing via OSRM, with disclosed fallback to straight-line distance.
- Node.js backend API.
- Proper Dijkstra shortest-path implementation.
- Proper Edmonds-Karp max-flow implementation.
- Map-centered rescue routing UI.
- Visible Input -> Process -> Output decision pipeline.
- Interactive Cytoscape.js graph visualization with draggable nodes and clickable nodes/edges.
- Dijkstra and A* route comparison toggle.
- Animated path traversal for the selected route.
- Disaster simulation sliders for flood level, earthquake severity, and traffic congestion.
- Scenario presets for earthquake, flood, and normal traffic modes.
- Route explanation panel with node risk, edge weight, avoided risky nodes, and cost breakdown.
- Performance metrics dashboard with nodes visited, path cost, and JS execution time.
- Route stress control that directly changes graph edge cost and capacity.
- Risk-weighted route ranking using severity, demand, stress, and travel time.
- Evaluation table comparing baseline planning vs ResQNet.
- Research-style explanation of graph model, risk weighting, capacity flow, and decision output.
- Static GitHub Pages fallback with in-browser Dijkstra and max-flow logic.

## Run locally

Requires Node.js 18 or newer.

```bash
npm start
```

Open:

```text
http://localhost:3000
```

## Useful API routes

```text
/api/cities
/api/live?city=all
/api/optimize?city=all&people=1000&objective=balanced
/api/optimize?city=all&people=1000&objective=balanced&stress=blocked
/api/evaluate?city=all&people=1000&objective=balanced
/api/stress?cities=40&incidents=220
```

## Check code

```bash
npm run check
npm run stress
```

## GitHub hosting

This project is GitHub-hostable in two ways:

1. GitHub Pages can host the static frontend directly from the repo root (`index.html`, `app.js`, `styles.css` all live at the top level). In this mode the app uses the browser fallback engine, including client-side OSRM routing.
2. A Node host such as Render, Railway, Fly.io, or GitHub Codespaces can run `server.js` for live USGS, Open-Meteo, and OSRM data.

For GitHub Pages, commit the project and set Pages to deploy from the repository root. No backend secrets are required.

## Routing

Real road distance/time comes from OSRM's free public demo server
(`router.project-osrm.org`) - no API key needed, but it's rate-limited and has no SLA.
Fine for a demo or pitch; swap `OSRM_BASE_URL` (env var) to a self-hosted OSRM instance
or a commercial provider before depending on this for anything real. Every route is
tagged with `routingSource` so the app always discloses whether a given number is a
real road route or a straight-line fallback.

## Data sources

- USGS Earthquake GeoJSON feeds: https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php
- Open-Meteo forecast API: https://open-meteo.com/en/docs
- OSRM routing (public demo server): https://project-osrm.org/
- California hospital facility/bed data: https://hcai.ca.gov/

## Disclaimer

This is an educational research prototype. It is not an official emergency
management system and must not be used for real rescue operations without
professional validation and verified operational data.
