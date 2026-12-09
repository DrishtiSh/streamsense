# StreamSense — Project Plan

> Drop a pin on any river, lake or stream in the world and get an honest water-health report:
> how healthy it probably is, what upstream could be polluting it, whether risk is higher right
> now (e.g. after heavy rain), and how sure we are. If data is too thin, say so.

Software only. No hardware. Works anywhere.

Grew out of the OneAquaHealth IEEE Global Hackathon 2026 entry (repo `DrishtiSh/OneAquaHealth`).
That repo stays untouched as the hackathon record; this is the real product.

---

## 0. Setup (do this first)

- [ ] Create a new GitHub repo `DrishtiSh/streamsense` (public, MIT licence).
- [ ] Create `~/projects/streamsense`, `git init`, add this file as `PLAN.md`.
- [ ] Copy over ONLY the reusable code from `~/Desktop/OneAquaHealth` (no `.venv`, `node_modules`, `.next`, `data/`):
  - `pipeline/common/` (config, dates, io_utils, schema, rainfall_lookup, canal_geometry → rename `waterway_geometry`)
  - `pipeline/weather/`, `pipeline/graph/`, `pipeline/exposure/` (+ their tests)
  - `pipeline/ingestion/simulator.py` (kept for testing only)
  - `dashboard/` source (src, package.json, configs) — not `node_modules` / `.next` / `.data`
  - `api/` source
- [ ] Do NOT copy `pipeline/common/sites.py` (Brooklyn-only) — it gets replaced in Phase 1.
- [ ] Write a `CLAUDE.md` (see section 9) so Claude Code knows the rules of the project.
- [ ] First commit: "Start StreamSense from OneAquaHealth hackathon code".

Stack (unchanged from hackathon): Python pipeline · Node/Express API · Next.js dashboard · DuckDB · PyMC.

---

## 1. Any-location sites  (Week 1)

Goal: the pipeline works for any waterway, not 10 hard-coded Brooklyn points.

- [ ] `pipeline/sites/from_osm.py`: given a lat/lon (or a bbox), find the nearest waterway in
      OpenStreetMap (`waterway=river|stream|canal`, `natural=water`), merge its segments, and
      sample N evenly spaced sites along it (reuse the head→mouth sampling logic from the old `sites.py`).
- [ ] Each site gets: `site_id`, `lat`, `lon`, `waterway_name`, `distance_from_mouth_m`, `waterway_type`.
- [ ] Cache results per area (DuckDB table `sites`), so the same pin doesn't re-query OSM.
- [ ] Update weather / graph / exposure stages to take a list of sites instead of the global constant.
- [ ] Tests on 4 very different places: a Bhopal lake, the Thames in London, a small Pune stream, a river in Brazil.

Done when: `python -m pipeline.main --lat 51.5 --lon -0.12` produces sites + weather + graph + exposure for the Thames.

---

## 2. Real data layers  (Weeks 2–3)

Each source is its own module under `pipeline/sources/`, returns the same canonical schema, and fails
gracefully (missing source = "no data", never a crash).

| Module | Source | What it gives | Notes |
|---|---|---|---|
| `rain.py` | Open-Meteo (already working) | Hourly/daily rainfall, any location | Done in hackathon code |
| `gemstat.py` | UNEP GEMStat open archive (Zenodo, DOI 10.5281/zenodo.13881899) | Lab measurements (BOD, DO, coliforms, pH, …) at ~23k stations, 42 countries | Download once, load into DuckDB, query nearest station within X km |
| `satellite.py` | Sentinel-2 L2A via Microsoft Planetary Computer STAC (or Copernicus Data Space) | Turbidity + chlorophyll-a index time series for lakes / wide rivers | Only where water pixels exist; mark "too narrow" otherwise |
| `overflows_england.py` | Environment Agency EDM storm overflow data (data.gov.uk) + water-company near-real-time APIs (e.g. Thames Water) | Real sewage spill start/stop times, overflow locations | Ground truth for Phase 3 |
| `osm_sources.py` | OpenStreetMap | Upstream treatment plants, outfalls, industrial land | "What's upstream" list |
| `citizen.py` | Our own reports table (Phase 5) | Photo, smell, colour, trash, notes | Replaces the simulator in production |

- [ ] One module at a time, each with a small test using a saved fixture (no live network in tests).
- [ ] Keep `simulator.py` only for benchmark/testing.

Done when: a pin in England returns rain + nearest GEMStat station + satellite trend + nearby overflows + upstream list.

---

## 3. Rain → sewage-overflow detector  (Weeks 4–5)  ← the research core

Question: can we predict when a sewage overflow is spilling using only rainfall + OSM context?
If yes, we can estimate overflow risk in countries that don't monitor overflows (India, most of the world).

- [ ] Build a dataset from England's EDM data: for each overflow and each day → rainfall over the past 1/3/7 days, catchment features from OSM (paved area, upstream length, population proxy) → label = spilled or not.
- [ ] Baselines first: rain threshold rule, logistic regression. Then gradient boosting.
- [ ] Evaluate honestly: precision, recall, ROC-AUC, calibration; split by water company / region so the test set is a place the model never saw.
- [ ] Save the model + a model card (what it can and can't do).
- [ ] `pipeline/detectors/overflow_risk.py` uses it to output "after-rain risk" for any site.

Done when: there's a results table with real numbers (including where it fails) on held-out regions.

---

## 4. Health score + detectors + summaries  (Week 6)

Fill the files that were empty in the hackathon.

- [ ] `model/bayesian_model.py`: per site per week, latent water-quality score W with an uncertainty
      interval, combining whatever is available (GEMStat, satellite, citizen reports, overflow risk). Start simple; keep the uncertainty.
- [ ] `detectors/`: (a) real change vs noise, (b) upstream jump → likely entry point, (c) rain → overflow pattern (Phase 3).
- [ ] `nlg/summarize.py`: plain-language report built ONLY from computed facts (template first; optional LLM rewrite that cannot add new facts).
- [ ] "Insufficient evidence" state when data is too thin — never a confident colour with no data behind it.

---

## 5. App  (Weeks 7–8)

- [ ] API (`api/`): `GET /report?lat=&lon=`, `GET /sites/:id`, `POST /reports` (citizen), `GET /overflows/near`.
- [ ] Dashboard: map-first. Search or drop a pin → report page:
      health estimate + uncertainty · after-rain risk · what's upstream · nearest official station · satellite trend · citizen reports.
- [ ] Citizen report form (mobile-friendly): photo, GPS, smell, colour, trash, notes.
- [ ] Follow a place + email alert when risk changes (reuse hackathon auth + alert-preferences pages).
- [ ] Remove the mock-data banner and `mock-risk-summary.json`.

---

## 6. Deploy  (Week 8)

- [ ] Dashboard → Vercel. API + pipeline → a free/cheap host (Render / Railway / Fly.io).
- [ ] Pipeline runs on demand per area + a daily job for followed places; results cached in DuckDB/Postgres.
- [ ] Add preview image tags (og:image) so links look good on LinkedIn.

---

## 7. Benchmark + write-up  (Weeks 9–10)

- [ ] `benchmark/benchmark.py`: (a) overflow detector on held-out regions, (b) satellite vs GEMStat where both exist, (c) full pipeline vs simulator ground truth.
- [ ] README with real numbers, including failures.
- [ ] Paper draft: "Learning sewage-overflow risk where it is monitored to estimate it where it isn't" — target IEEE conference (e.g. IEEE Sensors / I²MTC / a GHTC-type humanitarian tech venue).
- [ ] Portfolio + LinkedIn project entry (quiet add, like the others).

---

## 8. Honest limitations (put these in the README)

- Satellites can't see narrow streams; those rely on rain, OSM and citizen data.
- Official station data is sparse and often months/years old.
- Overflow model is trained on England; transfer to other countries is an estimate, not a measurement.
- This is a risk-awareness tool, not a certified water-safety test.

---

## 9. CLAUDE.md (paste into the repo root)

```
# StreamSense
Global, software-only water-health reports for any waterway. See PLAN.md for phases.

Rules
- Work one PLAN.md checkbox at a time; tick it when done and its tests pass.
- Python: pipeline/ (pytest). Node/Express: api/. Next.js: dashboard/.
- Every data source lives in pipeline/sources/, returns the canonical schema in pipeline/common/schema.py,
  and must fail gracefully (no data ≠ crash).
- Tests never hit the live network; use saved fixtures in tests/fixtures/.
- Never show a confident score without data behind it; use the "insufficient evidence" state.
- Summaries may only state facts computed by the pipeline.
- Don't commit .venv, node_modules, .next, data caches, or .env files.
```

---

## 10. How to work with Claude Code

Start each session with: *"Read PLAN.md and CLAUDE.md. We're on Phase N, task: <checkbox>."*

Good first prompts:
1. "Set up the repo per section 0 — copy only the listed files from ~/Desktop/OneAquaHealth."
2. "Build pipeline/sites/from_osm.py per Phase 1 with tests for the four test places."
3. "Add pipeline/sources/gemstat.py: load the Zenodo archive into DuckDB and return the nearest station's latest values."

Commit after every finished checkbox.
