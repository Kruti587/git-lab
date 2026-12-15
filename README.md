# TerraSync

TerraSync is a mangrove monitoring app for Greener for Tomorrow AI. It reads satellite imagery for the Indian mangrove regions, one hexagon at a time, and shows how vegetation changes over time, how tall the canopy is, and how much NO2 is in the air above each region.

## What it does

- **Now:** current vegetation condition for each hexagon, with flags for areas that need a closer look.
- **Change:** how each hexagon has changed compared with its own history.
- **Timelapse:** a map-based playback of monthly composites.
- **Report:** a summary of a region's condition and flags.
- **Carbon:** canopy-height reference statistics from a Meta/WRI-published canopy height product (provenance unverified, see `docs/CANOPY_HEIGHT_PROVENANCE.md`). No biomass or carbon is shown yet.
- **NO2:** Sentinel-5P tropospheric NO2 for the region.
- **Ask Kichad:** the mudskipper guide that answers questions about the page you are on.

You can also draw your own area on the global mangrove map and scan it.

## Run it locally

Requirements: Python 3.10+ and Node.js 18+.

```sh
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
cp .env.example .env          # optional, see "Configuration"
.venv/bin/uvicorn backend.server:app --port 8765
```

Open http://127.0.0.1:8765/ in your browser. The server serves both the API and the built UI.

Run `./start.sh` to start both servers (backend on 8765, frontend dev server on 5173).

To change the UI:

```sh
cd frontend
npm install
npm run build                 # output goes to frontend/dist
```

## Preparing the data

Run these once, in order. Each step can be resumed if it stops partway.

```sh
python backend/precompute.py                   # current imagery for all regions (about 13 minutes)
python backend/precompute_history.py 2015 2026 # monthly history (several hours)
python backend/precompute_carbon.py            # canopy-height data
python backend/precompute_no2.py               # NO2 data (large downloads, about 620 MB)
python backend/green_bench.py                  # compute and carbon benchmark for Green AI
```

Two datasets are needed as local files:

- **Global Mangrove Watch tiles:** download from Zenodo record 12756047 and unpack into `.fused/cache/gmw/tiles`.
- **Coastline:** Natural Earth 10 m coastline (public domain), saved as `.fused/cache/coast/coast.geojson`. It is also in release `v0.1-data`.

## Set up from a fresh clone (end to end)

Nothing under `data/`, `.fused/`, `models/`, `third_party/` or `.env` is in git. A fresh clone therefore has **no data**, and every region shows 0 hectares until you do the steps below.

### 1. Install
```sh
git clone https://github.com/Kruti587/TerraSync.git && cd TerraSync
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
cd frontend && npm install && cd ..
cp .env.example .env           # then fill in the keys in step 2
```

### 2. Logins and keys (you do these yourself; never paste them into chat or commit them)
| Service | Needed for | How |
|---|---|---|
| Hugging Face | DINOv3 model (gated, Phase 4) | Request access to `facebook/dinov3-vitl16-pretrain-sat493m`, then run `hf auth login` in your terminal. Check with `hf auth whoami`. |
| NASA Earthdata | GEDI L4A and L4B downloads (carbon) | Create an account at urs.earthdata.nasa.gov. In Earthdata Login → Applications → Authorized Apps approve **ORNL DAAC** and **LP DAAC**. Put the login in `~/.netrc`: `machine urs.earthdata.nasa.gov login <user> password <pass>`, mode `600`. |
| Nugen | Kichad chat (optional) | Set `NUGEN_API_KEY`, `NUGEN_BASE_URL` and `NUGEN_MODEL` in `.env`. Without them the app uses fixed template text. |
| Planetary Computer | Sentinel and HLS scenes | No login needed for public items. Optional `PC_SDK_SUBSCRIPTION_KEY` in `.env` raises rate limits. |

### 3. Data
Pick one route.

**A. Use the prepared data bundle (fast).** The processed data (region hexes database, GMW tiles, NO2, DINOv3 and carbon outputs) is in the GitHub release. Download from the release https://github.com/Kruti587/TerraSync/releases/tag/v0.1-data . Unpack the three `.tar.gz` files at the repo root so that `.fused/data/terrasync.duckdb` and `.fused/cache/gmw/tiles/` exist; place the GEDI files as described in the release notes. Raw HLS and the DINOv3 weights are not in the release (see its notes).

**B. Rebuild from source (hours).** Run these in order, from the repo root:
```sh
.venv/bin/python backend/precompute.py                  # HLS current imagery, all regions (~13 min)
.venv/bin/python backend/precompute_history.py 2015 2026 # monthly history (several hours)
.venv/bin/python backend/precompute_carbon.py           # canopy-height reference
.venv/bin/python backend/precompute_no2.py              # NO2 orbits (about 620 MB)
# Manual downloads (no script yet): GMW 2020 tiles from Zenodo 12756047 into .fused/cache/gmw/tiles/;
# GEDI L4B files MU, SE, QF, NS (ORNL DAAC, CMR C2792577683-ORNL_CLOUD) into data/gedi/l4b/ with your Earthdata login.
.venv/bin/python pipeline/l4b_carbon.py                 # carbon range from the L4B files above
.venv/bin/python pipeline/dino.py                       # structural-change layer; needs the Hugging Face login
```
Each step can be resumed if it stops. The Earthdata and Hugging Face steps need their logins from step 2 before they run.

### 4. Start
```sh
./start.sh          # backend http://localhost:8765 and frontend http://localhost:5173
```
Open http://localhost:5173. If a region still shows 0 ha, check that the backend in this folder is the one running (`lsof -iTCP:8765 -sTCP:LISTEN`) and that step 3 produced `.fused/data/terrasync.duckdb`.

### 5. Check
```sh
curl -s localhost:8765/api/health                     # {"ok":true}
curl -s localhost:8765/api/regions | head -c 300       # kachchh should show 311 hexes
.venv/bin/python -m pytest tests                       # expect all tests to pass
```

## Deploy on Render and Vercel

The API runs on Render (Python 3.12, persistent disk). The website runs on Vercel (static build of `frontend/`). Order matters: Render first, then Vercel, then set `CORS_ORIGINS` on Render to the Vercel address.

### 1. Render (API)
1. Sign in at render.com and choose **New → Blueprint**. Select this GitHub repository. Render reads `render.yaml` and creates the service `terrasync-api` with a 10 GB disk. The plan is `starter` because persistent disks need a paid instance.
2. Before the first deploy, Render asks for the secret values marked `sync: false`. Enter them in the dashboard (**Environment** tab), never in the repository:
   - `CORS_ORIGINS`: leave empty for now; set it in step 3.
   - `JUDGE_CODE`: a long random string you choose. Give it to judges.
   - `ADMIN_TOKEN`: a long random string. Only you need it (it guards deletion).
   - `LIMIT_SALT`: created automatically by Render (`generateValue`). Do not change it after launch, or the visitor counters reset.
   - `NUGEN_API_KEY`, `NUGEN_BASE_URL`, `NUGEN_MODEL`: your Nugen settings for Kichad. Leave empty to use the built-in fixed text.
   - `PC_SDK_SUBSCRIPTION_KEY`: optional.
3. Wait for the first deploy to finish. It runs `pip install -r requirements.txt`, which is verified on Python 3.12.
4. Open the **Shell** tab and run `scripts/fetch_release.sh /var/data`. This copies the processed database, GMW tiles and coastline from the public release `v0.1-data`. It needs no login. It takes a few minutes.
5. Open `https://<your-render-service>.onrender.com/health`. Every item under `present` should be `true` and `missing` should be empty. Anything in `missing` will show as an empty state on the site.

### 2. Vercel (website)
1. Sign in at vercel.com, choose **Add New → Project**, and import this repository.
2. `vercel.json` already sets the build (`frontend/`) and the output folder (`frontend/dist`). Leave the framework preset as "Other".
3. Under **Environment Variables**, add `VITE_API_BASE` with the Render address, for example `https://terrasync-api.onrender.com` (no trailing slash). Then deploy.
4. Copy the Vercel address (for example `https://terrasync.vercel.app`).

### 3. Back to Render
1. Set `CORS_ORIGINS` to the Vercel address (no trailing slash). Save, which restarts the service.

### Checklist after deploying
- [ ] `/health` on Render: all five `present` items are `true`.
- [ ] The Vercel site opens, and the regions list shows hectares for the stored regions.
- [ ] Open Kachchh, then the Report tab. **Download PDF** and **Download JSON** both give files.
- [ ] Scan a new small mangrove area (draw over the green layer). It should queue or run, then appear under **My history** in the same browser.
- [ ] Ask Kichad a question by text. With Nugen set it answers in the model's wording; without it, it gives the fixed text.
- [ ] Send a fourth Kichad question from one browser within an hour. It should show a plain message with a wait time, not an error panel.
- [ ] Enter the judge code in the footer and confirm the per-visitor limit no longer applies to your browser.
- [ ] Open a page that does not exist (for example `/#/nothing`). The 404 page should appear.
- [ ] The privacy note in the footer matches what is stored.

Not verified by this repository: a live Render or Vercel deployment. Run the checklist after your first deploy.

## Tests

```sh
.venv/bin/python -m pytest tests
cd frontend && npm test
```

## Regions

| Key | Area | Bounding box (W, S, E, N) | Mangrove area (GMW 2020, summed from the H3 res-8 hexes in the app database) |
|---|---|---|---|
| `kachchh` | Gulf of Kachchh, Gujarat | 69.85, 22.35, 70.25, 22.75 | 9,508 ha |
| `sundarbans` | Indian Sundarbans, West Bengal | 88.65, 21.70, 88.95, 22.00 | 63,495 ha |
| `bhitarkanika` | Bhitarkanika, Odisha | 86.85, 20.60, 87.10, 20.85 | 12,113 ha |

## Data sources

| Data | Source | Licence |
|---|---|---|
| Satellite imagery | HLS v2 Landsat (`hls2-l30`) and Sentinel-2 (`hls2-s30`), via Microsoft Planetary Computer | NASA open data |
| Mangrove extent | Global Mangrove Watch v4.0.19, 2020 (Bunting et al. 2022) | CC BY 4.0 |
| Canopy height | `dinov3_global_chm_v2_ml3` on AWS Open Data (bucket `dataforgood-fb-data`). Product name, model and licence are UNVERIFIED for v2; see `docs/CANOPY_HEIGHT_PROVENANCE.md` | CC BY 4.0 for v1, v2 UNVERIFIED |
| NO2 | Sentinel-5P TROPOMI L2 (`sentinel-5p-l2-netcdf`) | Copernicus open data |
| Coastline | Natural Earth 10 m | Public domain |
| Basemap | OpenFreeMap / OpenStreetMap; optional Esri World Imagery | ODbL / Esri terms |
| Weather and greeting | Open-Meteo | CC BY 4.0 |

Code is MIT licensed (see `LICENSE`).

## Configuration

Secrets go in `.env`, which is never committed. Every key is optional; the app runs without them.

| Variable | Purpose |
|---|---|
| `NUGEN_API_KEY`, `NUGEN_BASE_URL`, `NUGEN_MODEL` | Language model used by Kichad |
| `HF_TOKEN` | Hugging Face access |
| `PC_SDK_SUBSCRIPTION_KEY` | Planetary Computer access |

## Carbon

Carbon is aboveground only and is always a range. The app shows canopy-height reference statistics only. Biomass and carbon are not shown: the Simard et al. 2019 coefficients (Supplementary Table 8) are in `backend/params.py`, but they are for basal-area-weighted height, and our canopy-height raster is canopy-top height. A GEDI-based calibration is required first. The carbon endpoint stays off (`CARBON_APPROVED = False`). See `docs/CARBON_DINOV3.md`.

## Method notes

- Vegetation indices are computed from HLS 30 m data, sampled per hexagon.
- Change is measured against each hexagon's own monthly history.
- Flags (`tidal_edge`, `water_dominated`, `sparse_or_salt_pan`, `possible_prosopis`, `few_clear_scenes`) are rule-based. Tides, scrub and salt pans can trigger them, so each flag is a prompt to look closer, not a finding.
- Cloudy scenes are skipped. Some months, especially during the monsoon, have only a few clear scenes per region.

## Status

TerraSync is a prototype. Its outputs are computed from real satellite data, but the accuracy of the flags and the carbon estimates has not yet been checked against field reference points. The validation plan is in `docs/accuracy_report.md`, and the project progress log is in `PROGRESS.md`.

## Acknowledgements

Imagery and data come from NASA, Microsoft Planetary Computer, Global Mangrove Watch, Meta/WRI, the European Space Agency and Copernicus, Natural Earth, OpenStreetMap, and Open-Meteo. Their licences are listed above.

## Development notes

- **Git workflow:** commit in small steps, scoped to this folder. Run `python tools/check_no_mock.py` before each commit. These paths are gitignored and must never be committed: `.env`, `data/`, `models/`, `third_party/`, `.fused/`, `*.pt`, `*.safetensors`.
- **GEDI calibration:** not started. One GEDI L4A granule (`GEDI04_A_2019128021818_O02271_03_T02018_02_002_02_V002.h5`, Bhitarkanika) is downloaded to `data/gedi/` and is not committed. Calibration of canopy height against GEDI L4A AGBD is the route to an Hba-compatible height. The carbon endpoint stays off until then.
- **Green AI:** an overview of the compute cost and carbon footprint of each analysis run.

## Open science notes

- Carbon biomass endpoint is off. GEDI calibration required before it can be enabled. See docs/CARBON_DINOV3.md.
- Canopy height source is unverified. Product, model and licence for dinov3_global_chm_v2_ml3 have not been confirmed. Do not cite as Tolan et al. 2023 until verified.
- Carbon fraction 0.451 cites Simard 2019 p.8 (IPCC ref.67). The IPCC primary source has not been checked directly.
