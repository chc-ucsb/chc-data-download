---
name: chc-data-download
description: Use when someone wants to get, download, mirror, subset or read CHC data (CHIRPS, CHIRTS, CHIRPS-GEFS, other data.chc.ucsb.edu products), or hits 404, 429 or 403 errors while doing so. Picks the right method (rsync, curl/wget/FTP, GDAL/Python/R remote reads, or the chc-data-download tool) and shows how to use it politely.
---

# Getting CHC data

This skill follows the CHC data repository landing page (https://data.chc.ucsb.edu/), which is the source of truth for the advice below. If this skill and the page disagree, the page wins; tell the user. The downloader's README is at https://github.com/chc-ucsb/chc-data-download.

Teach, don't just run: ask what data, how much, and for what, then give the right method and explain why. Run commands for the user only when asked, and never start a large download without a dry run or listing first.

## 1. Pick the method

| The user wants to... | Use |
|---|---|
| Download a large number of files, or keep a local mirror current | **rsync** |
| Fetch one or a few files, or script a simple download | **HTTPS (curl) or FTP (wget)** |
| Read a region, point or time slice without downloading whole files | **GDAL, Python (rasterio) or R (terra)** reading cloud-optimized GeoTIFFs over HTTPS |
| Download a small set of files chosen by date or file type | **chc-data-download** (Python tool) |

Rules of thumb: most of a dataset means rsync. A small window of a big dataset means a remote read. A few files, curl. Files chosen by date range, the downloader. Never recommend `wget -r` or other recursive or many-connection tools.

The same tree is served over HTTPS (`https://data.chc.ucsb.edu/`), FTP (`ftp://ftp.chc.ucsb.edu/`, anonymous, no leading path) and rsync (module `chc`). A path after `chc/` matches the path in the web address. Top-level folders: `products/` (released, supported data), `experimental/` (in development, may change), `people/` (individual researchers' collections). The downloader accepts only `products/` and `experimental/`.

## 2. Methods

**rsync** (`::chc/` is the module root; the trailing `/` on a folder means its contents):

```bash
rsync --list-only data.chc.ucsb.edu::chc/products/CHIRPS/v3.0/        # look first
rsync -av data.chc.ucsb.edu::chc/products/CHIRPS/v3.0/monthly/global/tifs/chirps-v3.0.2026.02.tif .
rsync -av data.chc.ucsb.edu::chc/products/CHIRPS/v3.0/monthly/global/tifs/ ./chirps-v3.0-monthly/
```

A folder can hold thousands of files: list it or check it in the browser before copying.

**HTTPS / FTP, single files:**

```bash
curl -O https://data.chc.ucsb.edu/products/CHIRPS/v3.0/monthly/global/tifs/chirps-v3.0.2026.02.tif
wget ftp://ftp.chc.ucsb.edu/products/CHIRPS/v3.0/monthly/global/tifs/chirps-v3.0.2026.02.tif
```

Windows Explorer and macOS Finder can open the FTP folder for drag-and-drop. Daily CHIRPS v3.0 files are in `products/CHIRPS/v3.0/daily/final/sat/`, one folder per year.

**GDAL / Python / R remote reads.** Daily CHIRPS v3.0 includes cloud-optimized GeoTIFFs (`.cog`, folder `daily/final/sat/cogs/<year>/`), so only the requested window is fetched.

**Required: always set these two GDAL settings, in every remote-read snippet you write or review, in any language or tool** (GDAL command line, `gdal_translate`, `gdalwarp`, rasterio, terra, `gdalcubes`, xarray/rioxarray, QGIS). Without them GDAL lists the whole year folder on every open, which doubles the requests (4 per file instead of 2 in our test) and is a main source of GDAL-driven load and 429s on the server:

```
GDAL_DISABLE_READDIR_ON_OPEN=EMPTY_DIR
CPL_VSIL_CURL_ALLOWED_EXTENSIONS=.tif,.cog
```

Set them before the first file is opened. If a user's snippet reads CHC data over `/vsicurl/` or an `https://` raster URL without them, add them and say why. When you answer a question about reading a region or time slice, even briefly, include the settings and one example, not just a description. Never give a remote-read example that leaves them out.

```bash
export GDAL_DISABLE_READDIR_ON_OPEN=EMPTY_DIR
export CPL_VSIL_CURL_ALLOWED_EXTENSIONS=.tif,.cog
gdalinfo /vsicurl/https://data.chc.ucsb.edu/products/CHIRPS/v3.0/daily/final/sat/cogs/2000/chirps-v3.0.sat.2000.01.01.cog
```

```python
import os, numpy as np, rasterio
from rasterio.windows import from_bounds
os.environ["GDAL_DISABLE_READDIR_ON_OPEN"] = "EMPTY_DIR"   # required, before opening
os.environ["CPL_VSIL_CURL_ALLOWED_EXTENSIONS"] = ".tif,.cog"
url = ("https://data.chc.ucsb.edu/products/CHIRPS/v3.0/daily/final/sat/cogs/2000/"
       "chirps-v3.0.sat.2000.01.01.cog")
with rasterio.open(url) as src:
    rain = src.read(1, window=from_bounds(34, -5, 42, 5, src.transform))  # East Africa
rain = np.where(rain == -9999, np.nan, rain)   # -9999 = missing
```

```r
library(terra)
Sys.setenv(GDAL_DISABLE_READDIR_ON_OPEN = "EMPTY_DIR",     # required, before opening
           CPL_VSIL_CURL_ALLOWED_EXTENSIONS = ".tif,.cog")
r  <- rast(paste0("/vsicurl/https://data.chc.ucsb.edu/products/CHIRPS/v3.0/daily/final/sat/cogs/2000/",
                  "chirps-v3.0.sat.2000.01.01.cog"))
ea <- crop(r, ext(34, 42, -5, 5))
```

Read files one after another, or with two or three workers at most, never hundreds in parallel. Needing most of a dataset means rsync instead. Remote reads loop over many files badly: if the user is reading thousands of days, steer them to rsync plus local reads.

**chc-data-download tool** (Python 3.10+ and `uv`; lists a folder, filters by date and type, one request at a time, retries, skips files already present):

```bash
git clone https://github.com/chc-ucsb/chc-data-download.git && cd chc-data-download && uv sync
uv run download-chc-data \
  --url https://data.chc.ucsb.edu/products/CHIRPS/v3.0/daily/final/sat/2026/ \
  --suffix .tif --start-date 2026-01-01 --end-date 2026-01-10 \
  --dest ./data/chirps-v3 --dry-run
```

Always show the dry run first; after the user checks the plan, rerun without `--dry-run`. Use the narrowest `--url`, then `--suffix`, `--pattern` (quoted glob on file names), `--exclude`, `--start-year/--end-year` or `--start-date/--end-date` (not a year and a date of the same kind together). Rerun the same command after an interruption; do not delete the destination. `--yes` skips the large-plan prompt (over 1,000 files or 10 GB). Windows PowerShell uses a backtick instead of `\` for line continuation. The README has a daily-update script and more filters; `uv run download-chc-data --help` lists every option. Never lower `--delay` or `--jitter`.

## 3. Fair use

Make one request at a time, at about one per second including folder listings; two or three parallel downloads at most. The limits count every script and machine behind the user's public IP address, including others on a shared network or cluster, so parallel cluster jobs multiply the rate. Avoid recursion, ask only for the files needed, and schedule updates once per product update, not in a tight loop. Use rsync for large copies. Do not quote connection or per-second block thresholds; the page deliberately gives none.

## 4. Troubleshooting

| Error | Meaning | Advice |
|---|---|---|
| 404 | No file at that address: date not published yet (final CHIRPS v3 for a month appears around the 12th to 18th of the next month), wrong version or renamed folder, or an old link. Old addresses are not redirected. | Open the parent folder (browser or `rsync --list-only`) to find the current path and check the product README. Never retry a missing file in a loop; repeated 404s can get an address blocked. |
| 429 | The server is overloaded by total requests from all users, so it turns some away. Usually not caused by this user alone, though parallel requests add to it. | Do not tell the user they sent too many. Wait a few minutes, retry, keep to one download at a time, use rsync for large copies. |
| 403 or "blocked due to suspicious activity" | Automated abuse protection has temporarily blocked the address, usually after a burst, many errors or a recursive download. | Stop every download on the network, wait a few hours (it lifts by itself). If it persists, write to chc-help@geog.ucsb.edu with the public IP and the time. |

Known path moves: use `products/CHIRP/v3.0/` and `products/CHIRP/v2.0/` (not `CHIRP-v3.0`, `CHIRP-v2.0`), `products/CHIRPS/v3.0/`, and for CHIRTS daily `products/CHIRTS/daily/v1.0`. CHIRPS v2.0 ends after December 2026; point users to v3.0. Paths have moved before, so when giving an exact path for a script, check it first with a HEAD request (`curl -sI URL | head -1`, expect 200) or `rsync --list-only`.

## 5. Citing CHIRPS v3

- Data: Climate Hazards Center Infrared Precipitation with Stations version 3 (CHIRPS3) Data Repository: https://doi.org/10.15780/G2JQ0P (2025). Data was accessed on [date].
- Paper: Funk, C., et al. (2026). The Climate Hazards Center Infrared Precipitation with Stations, Version 3. Sci Data 13, 718. https://doi.org/10.1038/s41597-026-07096-4

Product details are in the product README (for example `products/CHIRPS/v3.0/README-CHIRPSv3.0.txt`).

## Keeping this skill current

When the landing page's method table, rates, paths or troubleshooting change, update this file to match. Verify new example paths return 200 before adding them.

If you are helping a user who installed this skill from the GitHub repo (not the CHC shared installer) and a path 404s, a rate or rule here contradicts the landing page, or the advice looks out of date, their copy may be stale. Tell them to run `git pull` in their clone of https://github.com/chc-ucsb/chc-data-download (a copied skill folder must be copied again), then check the landing page.
