# CHC Data Downloader

`download-chc-data` safely mirrors a selected directory or file from the public
CHC data service (https://data.chc.ucsb.edu/). It lists the folder, filters the
plan by date and file type before downloading, and publishes completed files
atomically. It is generic: the URL you choose determines the product and file
layout, and it does not interpret dataset contents.

It is meant for a small set of files chosen by date or file type. To copy a
large number of files or keep a mirror current, use rsync instead; the
[CHC data repository](https://data.chc.ucsb.edu/) has examples. The server is
shared by many users and automatically blocks clients that send too many
requests, so please read [Downloading Politely](#downloading-politely) before
running large downloads.

**Contents:**
[Using an AI Assistant](#using-an-ai-assistant) ·
[Quick Start](#quick-start-chirps-v3-daily-tiffs) ·
[Downloading Politely](#downloading-politely) ·
[Selecting Files](#selecting-files) ·
[Keeping Data Current](#keeping-data-current) ·
[Safety and Operations](#safety-and-operations) ·
[Contact](#contact) ·
[Development](#development)

## Using an AI Assistant

[`skills/chc-data-download/SKILL.md`](skills/chc-data-download/SKILL.md) is an
agent skill for Claude Code and OpenCode. It helps you choose how to get CHC
data (rsync, curl or FTP, reading with GDAL, Python or R, or this downloader),
gives working examples, and explains the 404, 429 and 403 errors.

**Install.** Link the folder from your clone of this repository (see
[Quick Start](#quick-start-chirps-v3-daily-tiffs) for cloning), then start a
new session:

```bash
mkdir -p ~/.claude/skills ~/.config/opencode/skills
ln -s "$PWD/skills/chc-data-download" ~/.claude/skills/chc-data-download
ln -s "$PWD/skills/chc-data-download" ~/.config/opencode/skills/chc-data-download
```

Use only the line for the tool you have.

**Update.** Run `git pull` in your clone and start a new session; the link
points into the clone, so there is nothing to reinstall. If you copied the
folder instead of linking it, your copy does not change: copy it again after
each update. CHC members who use the shared CHC skills installer get updates
automatically.

**Other tools.** Tools that do not read skill folders, such as the ChatGPT
website or app, cannot load the skill by themselves. Paste the contents of
[`SKILL.md`](skills/chc-data-download/SKILL.md) at the start of the
conversation, or into a Project's or custom GPT's instructions, and paste it
again after the skill changes. Such a chat can explain the commands but cannot
run them on your computer.

## Quick Start: CHIRPS v3 Daily TIFFs

This walkthrough requires Python 3.10 or newer. On Windows, use PowerShell.

### 1. Get the code and uv

```bash
git clone https://github.com/chc-ucsb/chc-data-download.git
cd chc-data-download
uv --version
```

If `uv --version` fails, install [uv](https://docs.astral.sh/uv/getting-started/installation/).
On macOS or Linux:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

In Windows PowerShell:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### 2. Install the project

```bash
uv sync
uv run download-chc-data --help
```

`uv sync` creates the project environment and installs the locked dependencies.

### 3. Preview a download

This selects daily CHIRPS v3 TIFF files from January 1 through January 10, 2026
and prints the plan without downloading anything.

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
continuation and `.\data\chirps-v3` for the destination:

```powershell
uv run download-chc-data `
  --url https://data.chc.ucsb.edu/products/CHIRPS/v3.0/daily/final/sat/2026/ `
  --suffix .tif `
  --start-date 2026-01-01 `
  --end-date 2026-01-10 `
  --dest .\data\chirps-v3 `
  --dry-run
```

Review the listed URLs and the planned file count. Change the dates for another
interval, or use `--start-year` and `--end-year` for whole years.

### 4. Download the files

Run the same command without `--dry-run`. Files go under `./data/chirps-v3`,
which Git ignores in this repository.

## Downloading Politely

Please make one request at a time, at about one request per second including
folder listings. If you need to run several downloads at once, use two or three
at most. Clients that send requests much faster than this are blocked
automatically for several hours. When the server is overloaded by the total
number of requests from everyone, any client can get `HTTP 429 Too Many
Requests` errors, and many open connections from you make that worse.

The limits count every script and machine behind your public IP address,
including anyone else sharing your network's address. One copy of this
downloader with its default settings uses a single connection and stays at
about one request per second. To avoid being blocked:

- **Run one copy at a time.** Running several copies in parallel, in separate
  terminals, a shell loop, or parallel cluster jobs, multiplies the request
  rate and is the most common cause of a block. For several products, run them
  one after another.
- **Keep the default delay.** Each request waits 0.5 seconds plus up to 0.5
  seconds of random jitter. Do not lower `--delay` or `--jitter`, and never
  set them to 0.
- **Ask for only what you need.** Start from the narrowest URL that contains
  your data, and use `--suffix`, `--pattern`, date filters and `--exclude` so
  the downloader does not list or fetch directories you do not need. Check the
  plan with `--dry-run` first.
- **Use rsync for large copies.** To download a large number of files or keep a
  local mirror current, rsync is the better tool.
- **Rerun instead of starting over.** Files you already have are checked with a
  single lightweight request and skipped, and interrupted transfers are
  retried. If a run stops, run the same command again; do not delete the
  destination and start over.
- **Schedule updates sensibly.** Run ongoing updates once per product update,
  not in a tight loop (see [Keeping Data Current](#keeping-data-current)).
- **Do not use generic recursive download tools.** Tools such as `wget -r` or
  download managers with many connections request pages much faster than the
  server allows.

### What the errors mean

- **404 Not Found.** There is no file at that address. Usual causes: a date
  that is not published yet (final CHIRPS v3 files for a month appear around
  the 12th to 18th of the next month), a different product version or folder
  name, or an old link to a folder that was renamed; old addresses are not
  redirected. Open the parent folder in your browser to find the current path
  and check the product README. Do not retry a missing file in a loop:
  repeated 404s can get your address blocked.
- **429 Too Many Requests.** The server is receiving more requests than it can
  handle across all users, so it is turning some away; this is usually not about
  your downloads alone. Wait a few minutes, then retry, and run one download at a
  time so you do not add to the load. The
  downloader retries a brief 429 a few times, but it stops the run if the 429
  continues, so it does not add to the traffic.
- **403 Forbidden, or a "blocked due to suspicious activity" page.** Automated
  abuse protection has temporarily blocked your address, usually after a burst
  of requests, many errors, or a recursive download. The downloader stops the
  run when the server reports a block. Stop every download on your network and
  wait a few hours; the block lifts by itself. If it continues, write to
  chc-help@geog.ucsb.edu with your public IP address and the time it happened.
  Blocks can also appear as repeated timeouts.

## Selecting Files

In the examples below, `URL` is the folder or file to download from, and
`./data` is the destination.

### Destination

`--dest` is required. Relative paths are resolved from the directory where the
command runs; absolute paths work from anywhere. Directory downloads mirror the
selected URL subtree below the destination, while direct file URLs are written
directly under it.

### URL

- URLs must use `https://data.chc.ucsb.edu/` and remain below `/products/` or
  `/experimental/`.
- A directory URL is traversed through the links its directory index
  advertises. A direct file URL is also supported.
- Links outside the selected subtree or the allowed CHC roots are skipped.
- Structural directories without dates are traversed. Date-bearing directories
  can be pruned by date filters.
- Choose the narrowest useful URL when a product exposes several file
  representations of the same data.

### File filters

`--suffix` is repeatable and case-insensitive. It accepts endings such as
`.nc`, `.tif`, `.bil`, `.nc.gz` and `.zip`.

`--pattern` is a repeatable, case-insensitive glob on file names (not parent
directories). Quote wildcard patterns in the shell:

```bash
uv run download-chc-data \
  --url URL \
  --dest ./data \
  --pattern 'chirps*2026*.tif' \
  --dry-run
```

Repeated patterns are alternatives. If both `--suffix` and `--pattern` are
given, a file must satisfy both. Without either, all advertised files are
eligible.

### Date filters

Dates are inferred from URL paths and file names. The downloader recognizes
daily, pentad, dekad, monthly, multi-month and annual layouts, including common
forms such as `YYYY-MM-DD`, `YYYY.MM.DD`, `YYYYMMDD`, `YYYY/MM/DD`, `YYYY.MM`,
`YYYY/MM` and `YYYY`.

Use `--start-year` and `--end-year` for inclusive year ranges:

```bash
uv run download-chc-data \
  --url URL \
  --dest ./data \
  --start-year 2022 \
  --end-year 2024
```

Use `--start-date` and `--end-date` for exact `YYYY-MM-DD` intervals. Do not
combine a start year with a start date, or an end year with an end date.

- Period-based products are selected by interval overlap. Year ranges such as
  `1981-2010` or `1991_to_2020` cover the whole span.
- Files without a recognizable date are excluded when a date filter is active;
  use `--include-undated` to keep them.
- For products with nested initialization-date directories, the directory date
  is the initialization date. Dates in file names do not select a different
  initialization run.

### Excluding folders

`--exclude` removes a relative path sequence below the selected URL. It is
case-insensitive and repeatable:

```bash
uv run download-chc-data \
  --url URL \
  --dest ./data \
  --exclude unwanted-branch \
  --exclude another-branch
```

## Keeping Data Current

### Daily forecast update

To preview the current CHIRPS-GEFS v3 daily run, use the current date for both
date filters. `--exclude created` omits that branch when the product has it.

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

Review the plan, then remove `--dry-run` to download the run.

### Update scripts

Two example scripts keep a local copy current. Set the User-Agent and data
folder at the top of each, then run it once a day from the repository folder.
Both fetch products one after another and stop at the first error.

- [`examples/update_chirps.sh`](examples/update_chirps.sh) covers several CHIRPS
  v3 and CHIRPS3-GEFS products: the newest preliminary pentads, the daily
  NetCDFs, the current-year monthly and pentad NetCDFs, and the daily
  CHIRPS3-GEFS forecast.
- [`examples/update_chirps_daily.sh`](examples/update_chirps_daily.sh) covers
  the CHIRPS v3 daily preliminary and final GeoTIFFs. It only contacts the
  server on the days new files are usually published (preliminary a few days
  after each pentad ends, final on the 12th to 18th of the following month), so
  it does not repeatedly request files that do not exist yet.

```bash
bash examples/update_chirps.sh
```

## Safety and Operations

- `--dry-run` builds and prints the plan without downloading files. It still
  requests the directory indexes needed for discovery.
- Requests are sequential with a default delay of 0.5 seconds plus up to 0.5
  seconds of jitter, and transient request failures are retried.
- Files stream to temporary files and are renamed only after they complete.
  Published files get the server's `Last-Modified` time.
- An existing file is checked with a `HEAD` request and skipped when its size
  matches the server's `Content-Length` and it is not older than the server
  copy, similar to `wget -N`. Files with a different size, an older time or an
  unknown server size are downloaded again. `--overwrite` always downloads.
- A transfer that drops mid-file is retried up to `--max-retries` times,
  resuming with a conditional `Range` request when the server supports it. If
  the file changed on the server, the whole file is downloaded again.
- Validation is size-based when `Content-Length` is available; there is no
  checksum verification.
- Plans larger than 1,000 files, larger than 10 GB of known data, or containing
  unknown sizes ask for confirmation. Use `--yes` for non-interactive runs.
- Use `--max-files`, `--max-bytes` and `--max-depth` to limit a plan. The
  default maximum depth is 100.
- Per-file failures do not stop the remaining downloads. A successful run with
  no files, including an unpublished date selection, exits normally. Exit status
  is 1 for per-file failures, 2 for a top-level error (including reaching
  `--max-bytes` or a server block, which stop the run), and 130 when
  interrupted.

Run `uv run download-chc-data --help` for all options, including timeout,
retry, delay, jitter and user-agent settings.

## Contact

For questions or issues, contact `wturner@ucsb.edu`.

## Development

Run the checks from the repository root:

```bash
uv run ruff check .
uv run python -m unittest discover -s tests -v
```
