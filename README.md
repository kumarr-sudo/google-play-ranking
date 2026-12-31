# Google Play + App Store Ranking → Webhook

Fetches **top charts** (Top Free / Top Grossing / Top Paid) from **Google Play**
and the **Apple App Store** for a category + country every day and posts them to
a webhook (Slack, Discord, SeaTalk, or any custom endpoint). Can also report the
**daily rank of specific games** you care about.

- **Free.** No API key, no paid service.
- **Serverless.** Runs on **GitHub Actions**, started every day at 10:00 IST by
  [cron-job.org](https://cron-job.org); your PC doesn't need to be on.
- **No dependencies.** `main.py` uses only the Python standard library.

> Data sources:
> - **Google Play:** Google's own (unofficial) web endpoint — the same one the
>   `google-play-scraper` project uses.
> - **App Store:** Apple's public iTunes RSS top-chart feed (up to 100 per chart),
>   plus the iTunes Lookup API for star ratings.
>
> See [If it stops working](#if-it-stops-working).

---

## The five planning questions

| Question | Answer here |
|---|---|
| Where's the data? | Google Play top-chart endpoint + Apple iTunes RSS feed |
| What counts as "the ranking"? | Position in a chart (Top Free / Grossing / Paid) for a category + country |
| What do we send? | Top N of the chart, and/or the rank of specific package IDs |
| Where does it go? | A webhook URL (Slack / Discord / generic JSON) |
| What runs it, and is it guaranteed on? | GitHub Actions, triggered on time by cron-job.org — serverless, always available |

---

## Quick start

### 1. Try it locally first (diagnostic mode)
With **no** `WEBHOOK_URL` set, it just prints the chart — nothing is sent.

```bash
python main.py
```

Change what you fetch with environment variables:

```bash
TOP_N=5 COLLECTION=GROSSING COUNTRY=id TRACK_APPS="com.dts.freefireth,com.mobile.legends" python main.py
```

### 2. Get a webhook URL
- **Slack:** create an *Incoming Webhook* → `https://hooks.slack.com/services/...`
- **Discord:** channel → Edit → Integrations → Webhooks → New → Copy URL
- **Custom:** any endpoint that accepts a `POST` with a JSON body

### 3. Put it on GitHub (free daily run)
1. Create a repo and push these files.
2. Repo **Settings → Secrets and variables → Actions → New repository secret**
   - Name: `WEBHOOK_URL`  ·  Value: your webhook URL
3. Edit the config block in [`.github/workflows/daily.yml`](.github/workflows/daily.yml)
   (chart type, country, tracked apps).
4. **Actions** tab → run **“Daily game ranking (Google Play + App Store)”** once via *Run workflow*
   to confirm it posts.
5. Schedule it (see [Daily trigger](#daily-trigger-cron-joborg)).

### Daily trigger (cron-job.org)

GitHub's own `schedule:` cron is best-effort and often fires **hours late**, so
the workflow has no `schedule:`. Instead a free [cron-job.org](https://cron-job.org)
job starts it through GitHub's API at exactly 10:00 IST:

| Setting | Value |
|---|---|
| URL | `https://api.github.com/repos/kumarr-sudo/google-play-ranking/actions/workflows/daily.yml/dispatches` |
| Schedule | Every day, 10:00, timezone `Asia/Kolkata` |
| Method | `POST` |
| Headers | `Authorization: Bearer <token>` · `Accept: application/vnd.github+json` |
| Body | `{"ref":"main"}` |

The token is a GitHub **fine-grained** personal access token: resource owner =
your account, repository access = only this repo, permission **Actions: Read and
write**. A successful call returns HTTP **204**. A `403 Resource not accessible
by personal access token` means the token lacks that repo or that permission.
When the token expires, generate a new one and paste it into the cron-job.org
header. To change the time, edit the cron-job.org schedule; nothing in the repo
needs to change.

---

## Configuration (environment variables)

| Variable | Default | Meaning |
|---|---|---|
| `WEBHOOK_URL` | *(none)* | Where to POST. Unset = print only (diagnostic). |
| `WEBHOOK_TYPE` | `auto` | `slack` \| `discord` \| `generic` \| `seatalk` \| `auto` (detects from URL). |
| `CHARTS` | `TOP_FREE:GAME,GROSSING:GAME` | **Google Play** charts: comma-separated `COLLECTION:CATEGORY` pairs; each posts as its own section. COLLECTION = `TOP_FREE`\|`TOP_PAID`\|`GROSSING`; CATEGORY = `GAME` (all) or e.g. `GAME_ACTION`. `""` skips Google Play. |
| `APPSTORE_CHARTS` | `TOP_FREE:GAME,GROSSING:GAME` | **App Store** charts, same format. CATEGORY = `GAME` or `GAME_ACTION`, `GAME_PUZZLE`, `GAME_STRATEGY`, … (or a numeric Apple genre ID). `""` skips the App Store. |
| `COUNTRY` | `us` | Store country code: `us`, `id`, `in`, `br`, … |
| `LANG_` | `en` | Language code. (Named `LANG_` so it doesn't clash with the shell's `LANG`.) |
| `TOP_N` | `10` | How many chart entries to post per section. |
| `RANK_DEPTH` | `200` | How deep to fetch when locating tracked apps (App Store is capped at 100). |
| `TRACK_APPS` | *(none)* | Comma-separated Google Play package IDs to report the rank of. |
| `APPSTORE_TRACK_APPS` | *(none)* | Comma-separated App Store IDs (`6449933265`) or bundle IDs (`com.garena.game.ffi`). |
| `APPSTORE_HIGHLIGHT` | *(none)* | Adds an app's rank as the **last line** of one App Store chart, even outside the top N: comma-separated `COLLECTION:APP_ID` pairs, e.g. `GROSSING:com.garena.game.ffi`. The workflow sets this to Free Fire India in Top Grossing. |
| `HIGHLIGHT` | *(none)* | Same as `APPSTORE_HIGHLIGHT`, for Google Play (e.g. `GROSSING:com.dts.freefiremax`). |
| `HISTORY_FILE` | `history.csv` | Google Play CSV log file; `""` disables history. |
| `APPSTORE_HISTORY_FILE` | `history_appstore.csv` | App Store CSV log file; `""` disables it. |
| `HISTORY_DEPTH` | `25` | Top N per chart written to the CSV each run. |
| `TZ_OFFSET` | `+05:30` | Fixed UTC offset for timestamps (India = IST, no DST). |
| `TZ_LABEL` | `IST` | Label shown next to the timestamp. |

**Finding a package ID:** open the game on Google Play; the URL is
`play.google.com/store/apps/details?id=<THIS>` — e.g. `com.dts.freefireth`.

**Finding an App Store ID:** open the game on apps.apple.com; the URL ends in
`/id<THIS>` — e.g. `apps.apple.com/in/app/free-fire-india/id6449933265` → `6449933265`.
The bundle ID (e.g. `com.garena.game.ffi`) also works, and is logged in the
`bundle_id` column of `history_appstore.csv`.

### Payload shapes
- **Slack:** `{"text": "..."}`
- **Discord:** `{"content": "..."}`
- **Generic:** `{"title": "...", "lines": [...], "text": "..."}`

---

## Output example

Each store is sent as its **own message** — first Google Play, then App Store:

```
📊 Google Play Rankings — IN
🕒 2026-07-24 17:00 IST   (vs previous run:  ▲ up · ▼ down · 🆕 new)

*Top Free Games — IN*
   1. Arrow Puzzle: Tap Puzzle Games ⭐4.57   =
   2. Ludo King® ⭐3.98   ▲1
   3. Free Fire MAX ⭐4.34   ▼1
   4. Carrom Pool: Disc Game ⭐4.58   🆕
   ...

*Top Grossing Games — IN*
   1. Free Fire MAX ⭐4.34   =
   2. BGMI: FPS Battle Royale ⭐4.36   ▲2
   ...
```

```
📊 App Store Rankings — IN
🕒 2026-07-24 17:00 IST   (vs previous run:  ▲ up · ▼ down · 🆕 new)

*Top Free Games — IN*
   1. Free Fire India ⭐4.14   =
   ...

*Top Grossing Games — IN*
   1. Pokémon GO ⭐3.77   =
   ...
  10. Roblox ⭐4.45   ▼1

  *Free Fire India — #14 in Top Grossing ⭐4.14   ▲2*
```

The last (bold) line comes from `APPSTORE_HIGHLIGHT`. A highlighted app is also written
to the history CSV even when it ranks below `HISTORY_DEPTH`, so its movement
(▲/▼) works from the second run on.

If one chart fails to fetch (or one message fails to send), the others are still
posted (with a ⚠️ line for a broken chart) and the run is marked failed so you
notice it in the Actions tab.
With Discord, a long post is split into several messages.

**Movement** (`▲` up / `▼` down / `🆕` new / `=` unchanged) is computed by
comparing each app to its rank in the **previous run**, read from `history.csv`.
The first ever run has no baseline, so it shows no movement tags.
(Tracked-app lines appear only if you set `TRACK_APPS`.)

---

## History log (Excel-friendly record)

Every run appends the **top 25 of each chart** to `history.csv` (Google Play)
and `history_appstore.csv` (App Store), and the GitHub Action commits both back
to the repo. The App Store file has the same columns, with `app_id` = the
numeric App Store ID plus an extra `bundle_id` column. Over time you get a full daily
record you can open directly in Excel / Google Sheets.

Columns:

| Column | Example | Notes |
|---|---|---|
| `run_at` | `2026-07-24 17:00:03 IST` | |
| `date` / `time` | `2026-07-24` / `17:00` | |
| `country` | `IN` | |
| `collection` | `TOP_FREE` / `GROSSING` | |
| `category` | `GAME` | |
| `rank` | `3` | position this run |
| `prev_rank` | `5` | position last run (blank if new) |
| `change` | `+2` / `-1` / `0` / `NEW` | movement vs last run |
| `app_id` | `com.dts.freefiremax` | |
| `title` | `Free Fire MAX` | |
| `score` | `4.34` | |
| `developer` | `GARENA INTERNATIONAL I` | |

**Track one game over time:** open `history.csv`, filter `app_id` = your game,
and you have its daily rank history (with `change` showing day-over-day movement).
A pivot on `date` × `rank` gives you a trend line. Disable logging by setting
`HISTORY_FILE` to `""`.

> **Note:** the CSV now includes `prev_rank` and `change` columns. If you have an
> old `history.csv` from a previous version (without these columns), delete it so
> the tool writes a fresh file with the new header.

> The workflow needs `permissions: contents: write` (already set) so it can push
> the updated CSV. Nothing else to configure.

## If it stops working

The chart comes from an **unofficial** Google endpoint. If Google changes its
format, the fetch may return empty and the run will fail (you'll see it in the
Actions log). The request template lives in `chart_payload.txt`, mirrored from
the [`google-play-scraper`](https://github.com/facundoolano/google-play-scraper)
project. To refresh it:

```bash
npm install google-play-scraper
# copy the body template out of node_modules/google-play-scraper/lib/list.js
# (the big `f.req=...` string) into chart_payload.txt
```

The parse paths in `main.py` (`get_chart`) mirror that library's `list.js`; if
they drift, update them to match.

**App Store:** the chart comes from Apple's iTunes RSS feed
(`https://itunes.apple.com/<country>/rss/topfreeapplications/limit=100/genre=6014/json`).
It's public and long-lived, but Apple has deprecated it in favour of
`rss.marketingtools.apple.com`, which does **not** support a Games-only filter.
If the old feed ever goes away, `get_appstore_chart` in `main.py` is the one
function to change.

---

## Files
- `main.py` — fetch (Google Play + App Store), format, send. Stdlib only.
- `history.csv` / `history_appstore.csv` — the daily ranking logs.
- `chart_payload.txt` — the (large) request body template for the chart endpoint.
- `.github/workflows/daily.yml` — the workflow + config (started daily by cron-job.org).
