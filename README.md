# CHC Data Downloader

`download-chc-data` safely mirrors a selected directory or artifact from the
public CHC data service. It discovers directory-index links, filters the plan
before downloading, and publishes completed files atomically.

The downloader is generic: the selected URL determines the product and file
layout. It does not interpret dataset contents.

The CHC data server is shared by many users and automatically blocks clients
that send too many requests. Please read
[Downloading Politely](#downloading-politely) before running large downloads.

## Quick Start: CHIRPS v3 Daily TIFFs

This walkthrough requires Python 3.10 or newer.

### Step 0: Open the Repository

Open a terminal. On Windows, use PowerShell. If the repository is not already
cloned, run:

```bash
git clone https://github.com/chc-ucsb/chc-data-download.git
cd chc-data-download
```

If it is already cloned, open the terminal in that directory instead.

### Step 1: Install uv

Check whether `uv` is installed:

```bash
uv --version
```

If it is not installed, use the official installer. On macOS or Linux:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

In Windows PowerShell:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

See the [official uv installation guide](https://docs.astral.sh/uv/getting-started/installation/)
for other installation methods.

### Step 2: Install the Project

From the repository directory, run:

```bash
uv sync
uv run download-chc-data --help
```

`uv sync` creates the project environment and installs the locked dependencies.

### Step 3: Preview a Download

This example selects daily CHIRPS v3 TIFF files from January 1 through January
10, 2026 and prints the plan without downloading artifacts.

On macOS or Linux:

```bash
uv run download-chc-data \
  --url https://data.chc.ucsb.edu/products/CHIRPS/v3.0/daily/final/sat/2026/ \
  --suffix .tif \
  --start-date 2026-01-01 \
  --end-date 2026-01-10 \
  --dest ./data/chirps-v3 \
  --dry-run
```

In Windows PowerShell, use a backtick instead of a backslash for line
continuation:

```powershell
uv run download-chc-data `
  --url https://data.chc.ucsb.edu/products/CHIRPS/v3.0/daily/final/sat/2026/ `
  --suffix .tif `
  --start-date 2026-01-01 `
  --end-date 2026-01-10 `
  --dest .\data\chirps-v3 `
  --dry-run
```

Review the listed URLs and planned file count before downloading. Change the
dates for another interval, or use `--start-year` and `--end-year` for whole
years.

### Step 4: Download the Files

After reviewing the plan, run the same command without `--dry-run`.

```bash
uv run download-chc-data \
  --url https://data.chc.ucsb.edu/products/CHIRPS/v3.0/daily/final/sat/2026/ \
  --suffix .tif \
  --start-date 2026-01-01 \
  --end-date 2026-01-10 \
  --dest ./data/chirps-v3
```

The PowerShell command is the same, using backticks for continuation and
`--dest .\data\chirps-v3`. Downloaded artifacts under `data/` are ignored by
Git in this repository.

## Using an AI Assistant

[`skills/chc-data-download/SKILL.md`](skills/chc-data-download/SKILL.md) is an
agent skill for Claude Code and OpenCode. It helps you choose how to get CHC
data (rsync, curl or FTP, reading with GDAL, Python or R, or this downloader),
gives working examples, and explains the 404, 429 and 403 errors. Link the
folder from your clone of this repository, then start a new session:

```bash
mkdir -p ~/.claude/skills ~/.config/opencode/skills
ln -s "$PWD/skills/chc-data-download" ~/.claude/skills/chc-data-download
ln -s "$PWD/skills/chc-data-download" ~/.config/opencode/skills/chc-data-download
```

Use only the line for the tool you have. To get later updates to the skill, run
`git pull` in your clone and start a new session; the link points into the
clone, so there is nothing to reinstall. If you copy the folder instead of
linking it, your copy does not change: copy it again after each update. CHC
members who use the shared CHC skills installer get updates automatically.

Tools that do not read skill folders, such as the ChatGPT website or app, cannot
load the skill by themselves. Paste the contents of
[`SKILL.md`](skills/chc-data-download/SKILL.md) at the start of the
conversation, or into a Project's or custom GPT's instructions, and paste it
again after the skill changes. Such a chat can explain the commands but cannot
run them on your computer.

## Downloading Politely

Please make one request at a time, at about one request per second including
folder listings. If you need to run several downloads at once, use two or three
at most. Clients that send requests much faster than this are blocked
automatically for several hours, and too many open connections get
`HTTP 429 Too Many Requests` errors.

The limits count every script and machine behind your public IP address,
including anyone else sharing your network's address. One copy of this
downloader with its default settings uses a single connection and stays at
about one request per second. To avoid being blocked:

- **Run one copy at a time.** The downloader sends one request at a time.
  Running several copies in parallel, in separate terminals, a shell loop, or
  parallel cluster jobs, multiplies the request rate and is the most common
  cause of a block. For several products, run them one after another.
- **Keep the default delay.** Each request waits 0.5 seconds plus up to 0.5
  seconds of random jitter. Do not lower `--delay` or `--jitter`, and never
  set them to 0.
- **Ask for only what you need.** Start from the narrowest URL that contains
  your data, and use `--suffix`, `--pattern`, date filters, and `--exclude` so
  the downloader does not list or fetch directories you do not need. Check the
  plan with `--dry-run` first.
- **Use rsync for large copies.** To download a large number of files or keep
  a local mirror current, rsync is the better tool; this downloader is meant
  for a small set of files chosen by date or file type. See the
  [CHC data repository](https://data.chc.ucsb.edu/) for rsync examples.
- **Rerun instead of starting over.** Files you already have are checked with
  a single lightweight request and skipped, and interrupted transfers are
  retried. If a run stops, run the same command again; do not delete the
  destination and start over.
- **Schedule updates sensibly.** For ongoing updates, run the command once per
  product update (for example, once a day with a date filter, as in
  [Daily Forecast Update](#daily-forecast-update)), not in a tight loop.
- **Use this tool instead of generic recursive download tools.** Tools such as
  `wget -r` or download managers with many connections request pages much
  faster than the server allows.

### What the errors mean

- **404 Not Found.** There is no file at that address. Usual causes: a date
  that is not published yet (final CHIRPS v3 files for a month appear around
  the 12th to 18th of the next month), a different product version or folder
  name, or an old link to a folder that was renamed; old addresses are not
  redirected. Open the parent folder in your browser to find the current path
  and check the product README. Do not retry a missing file in a loop:
  repeated 404s can get your address blocked.
- **429 Too Many Requests.** Too many requests or open connections from your
  address. Slow down, run one download at a time, wait, then retry. The
  downloader retries a brief 429 a few times, but it stops the run if the 429
  continues, so it does not add to the traffic.
- **403 Forbidden, or a "blocked due to suspicious activity" page.** Automated
  abuse protection has temporarily blocked your address, usually after a burst
  of requests, many errors, or a recursive download. The downloader stops the
  run when the server reports a block. Stop every download on your network and
  wait a few hours; the block lifts by itself. If it continues, write to
  chc-help@geog.ucsb.edu with your public IP address and the time it happened.
  Blocks can also appear as repeated timeouts.

## Destination

`--dest` is required. Relative paths are resolved from the directory where the
command runs; absolute paths work from anywhere. Directory downloads mirror the
selected URL subtree below the destination, while direct artifacts are written
directly under it.

## URL Selection

- URLs must use `https://data.chc.ucsb.edu/` and remain below `/products/` or
  `/experimental/`.
- A directory URL is traversed through links advertised by its directory index.
  A direct artifact URL is also supported.
- Links outside the selected subtree or allowed CHC roots are skipped.
- Structural directories without dates are traversed. Date-bearing directories
  can be pruned by date filters.
- Choose the narrowest useful URL when a service exposes multiple file
  representations of the same data.

## Filtering

### File Filters

`--suffix` is repeatable and case-insensitive. It accepts endings such as
`.nc`, `.tif`, `.bil`, `.nc.gz`, and `.zip`.

Use repeatable `--pattern` options for case-insensitive filename glob matching.
Patterns match filenames, not parent directories. Quote wildcard patterns in
the shell:

```bash
uv run download-chc-data \
  --url URL \
  --dest ./data \
  --pattern 'chirps*2026*.tif' \
  --dry-run
```

Repeated patterns are alternatives. If both `--suffix` and `--pattern` are
provided, a file must satisfy both filters. Without either option, all
advertised files are eligible.

### Date Filters

Date filters are inferred from URL paths and filenames. The downloader
recognizes daily, pentad, dekad, monthly, multi-month, and annual/year layouts,
including common forms such as `YYYY-MM-DD`, `YYYY.MM.DD`, `YYYYMMDD`,
`YYYY/MM/DD`, `YYYY.MM`, `YYYY/MM`, and `YYYY`.

Use inclusive year filters:

```bash
uv run download-chc-data \
  --url URL \
  --dest ./data \
  --start-year 2022 \
  --end-year 2024
```

Use `--start-date` and `--end-date` for exact `YYYY-MM-DD` intervals. Do not
combine a start year with a start date, or an end year with an end date. Date
selection uses interval overlap for period-based products, and year ranges such
as `1981-2010` or `1991_to_2020` cover the whole span. Files without a
recognizable date are excluded when a date filter is active; use
`--include-undated` to retain them.

For products with nested initialization-date directories, an active date filter
uses the directory date as the initialization date. Dates in filenames do not
select a different initialization run.

## Exclude

`--exclude` removes a relative path sequence below the selected URL. It is
case-insensitive and repeatable:

```bash
uv run download-chc-data \
  --url URL \
  --dest ./data \
  --exclude unwanted-branch \
  --exclude another-branch
```

## Daily Forecast Update

To preview the current CHIRPS-GEFS v3 daily run, use the current date for both
date filters:

In Windows PowerShell:

```powershell
$today = Get-Date -Format "yyyy-MM-dd"
uv run download-chc-data `
  --url https://data.chc.ucsb.edu/products/CHIRPS-GEFS/v3/daily/global/ `
  --pattern "c3g_*" `
  --exclude created `
  --start-date $today `
  --end-date $today `
  --dest .\data\chirps-gefs-v3 `
  --dry-run
```

On macOS or Linux:

```bash
today=$(date +%F)
uv run download-chc-data \
  --url https://data.chc.ucsb.edu/products/CHIRPS-GEFS/v3/daily/global/ \
  --pattern 'c3g_*' \
  --exclude created \
  --start-date "$today" \
  --end-date "$today" \
  --dest ./data/chirps-gefs-v3 \
  --dry-run
```

Review the plan, then remove `--dry-run` to download the run. The `--exclude`
option omits the named branch when it exists in the selected product.

## Example: Daily Update Script

[`examples/update_chirps.sh`](examples/update_chirps.sh) keeps a local copy
of several CHIRPS v3 and CHIRPS3-GEFS products current:

- the newest preliminary pentads
- the daily NetCDFs
- the current-year monthly and pentad NetCDFs
- the daily CHIRPS3-GEFS forecast

It fetches the products one after another and stops at the first error. Set
the User-Agent and data folder at the top, then run it once a day from the
repository folder:

```bash
bash examples/update_chirps.sh
```

[`examples/update_chirps_daily.sh`](examples/update_chirps_daily.sh) keeps
the CHIRPS v3 daily preliminary and final GeoTIFFs current. Run it once a day;
it only contacts the server on the days new files are usually published
(prelim a few days after each pentad ends, final on the 12th-18th of the
following month), so it does not repeatedly request files that do not exist
yet.

## Safety And Operations

- `--dry-run` builds and prints the plan without downloading artifacts. It still
  requests directory indexes needed for discovery.
- The default delay is 0.5 seconds plus up to 0.5 seconds of jitter. Requests
  are made sequentially, and transient request failures are retried.
- Files stream to temporary files and are atomically renamed only after
  completion. Published files get the server's `Last-Modified` time.
- An existing file is checked with a `HEAD` request and skipped when its size
  matches the server's `Content-Length` and it is not older than the server
  copy, similar to `wget -N`. Files with a different size, an older time, or an
  unknown server size are downloaded again. `--overwrite` always downloads.
- A transfer that drops mid-file is retried up to `--max-retries` times,
  resuming with a conditional `Range` request when the server supports it. If
  the file changed on the server, the whole file is downloaded again.
- Download validation is size-based when `Content-Length` is available; no
  checksum verification is performed.
- Plans larger than 1,000 files, larger than 10 GB of known data, or containing
  unknown sizes require confirmation. Use `--yes` for noninteractive runs.
- Use `--max-files`, `--max-bytes`, and `--max-depth` to limit a plan. The
  default maximum depth is 100.
- Per-file failures do not stop the remaining downloads. A successful run with
  no files, including an unpublished date selection, exits normally. The
  process exits with status 1 for per-file failures, 2 for a top-level error
  (including reaching `--max-bytes` or a server block, which stop the run), and
  130 when interrupted.

Run `uv run download-chc-data --help` for all options, including timeout,
retry, delay, jitter, and user-agent settings.

## Contact

For questions or issues, contact `wturner@ucsb.edu`.

## Development

Run the checks from the repository root:

```bash
uv run ruff check .
uv run python -m unittest discover -s tests -v
```
