# 🌿 My Garden · my_garden

**Have you ever wanted a garden of your own — one you can truly take care of, with professional, trustworthy plant knowledge always at hand?**

This project grew out of a real 200㎡ garden. Notes, group chats and scraps of paper could no longer hold it all, so it became an app instead. Everything runs in your browser: no sign-up, no install package, no subscription, no ads — and your records stay on your own phone.

**Open [notfish0324.github.io/my_garden](https://notfish0324.github.io/my_garden/) → tap "Add to Home Screen" → you have a garden app.** It keeps working offline, and the encyclopedia of 221 plants is always one tap away.

If it helps you too, a ⭐ or a share with another plant lover is the best thank-you I could ask for.

[中文文档](README_CN.md)

---

## Why this exists

A 200㎡ garden really only asks for four things — and it should still work with no signal:

- **What to do today** — watering / fertilizing / pest treatment, with overdue, due-today and upcoming at a glance (Todo center)
- **What the plant is** — structured encyclopedia entries: light, water, soil, toxicity, common diseases (My garden)
- **Where it lives and how that zone is cared for** — hydroponics, indoor pots, north balcony and outdoor yard each keep their own rhythm, editable at any time (Zone board)
- **What went wrong** — pest outbreaks and "why won't it bloom" experiments, tracked over time (Emergency & research)

Technically it stays just as light: no build step, no framework, no server. The whole app is just `index.html`, `sw.js`, `manifest.json` plus `data/` and `images/` — built through **vibe coding with Trae**: I describe a real need from the garden, the AI writes the code, I try it on my phone and we iterate. That is why you will not find a single Python script or build config in this repo — the app does not need them.

## Highlights

| | |
|---|---|
| **Zero build** | One `index.html` (HTML + CSS + JS) plus a JSON dictionary. Edit and refresh. |
| **Offline-first PWA** | Service worker precaches the app shell; installable to the home screen; works on a plane. |
| **221 plants** | `data/plants.json` ships a curated encyclopedia with a strict, uniform schema. |
| **Scheduling engine** | Per-plant, per-task due dates; alternating fertilizer cycles; overdue / today / soon levels; back-dated check-ins; undo. |
| **Zone board** | Physical zones (hydroponics, indoor pots, north balcony, outdoor yard, whole-garden) each own their own rules. |
| **Page find** | A browser-style `Ctrl+F` for phones: highlights the current tab, counts matches on other tabs without hijacking them. |
| **Vibe coded** | Built conversationally with Trae; the repo ships only the static files the app needs — no Python, no build config. |

## The four modules

| Tab | What it does |
|---|---|
| ⚡ **Todo center** | Aggregates every due item — plant care, whole-garden slow-release fertilizer, active pest emergencies, custom one-off/recurring todos. Check in with one tap, back-date a missed task, view history and undo. |
| 📖 **My garden** | Planted / wishlist / retired ("dead") lists plus a taxonomy tree. Cards open a detail sheet with encyclopedia data, live care status, zone assignment and personal notes. |
| 🏡 **Zone board** | One card per physical zone listing its care rules and the plants living there. Intervals, notes and fertilizer alternation are editable per zone; empty zones still get their own schedule. |
| 🔬 **Emergency & research** | Pest/disease incidents with a treatment interval, and research topics with an observation log. Both archive when resolved and can be reopened. |

## Getting started

### 1. Use it right away (recommended)

Open this URL in any phone or desktop browser:

**👉 https://notfish0324.github.io/my_garden/**

Then turn it into an app on your home screen:

- **Android / Chrome**: menu → *Add to Home screen*
- **iOS / Safari**: share sheet → *Add to Home Screen*

After the first online launch the app shell is cached and the garden works offline. Plant photos are cached on demand, so scroll through the garden once while online.

### 2. Run it locally (development / self-hosting)

The app **must be served over HTTP** (or `localhost`) — opening `index.html` via `file://` blocks the `fetch()` of the plant dictionary.

```bash
git clone https://github.com/NotFish0324/my_garden.git
cd my_garden

# any static server works
python -m http.server 8000
# then open http://localhost:8000
```

## Project layout

```text
my_garden/                        # only the static files the app needs
├── index.html                    # the whole app (UI + logic + styles)
├── sw.js                         # service worker (app shell / images / dictionary)
├── manifest.json                 # PWA manifest
├── data/
│   └── plants.json               # static encyclopedia, 221 entries (read-only at runtime)
└── images/
    ├── *_main.jpg                # cover photos (full size, used in the detail sheet)
    ├── icon-*.png                # PWA icons
    └── thumbs/                   # 420px thumbnails used by the card grid
```

The Python scripts used to prepare the data, plus `docs_merged/` and `docs_incremental/`, stay on my machine and are not published (see *Local toolchain* below).

## Data model

### Static dictionary — `data/plants.json`

An array of entries with a fixed schema. Every plant carries an English `plant_id`, taxonomy, environment requirements, maintenance advice and troubleshooting pairs:

```json
{
  "plant_id": "dahlia_01",
  "basic_info": {
    "name": "大丽花",
    "aliases": ["大理花", "天竺牡丹"],
    "scientific_name": "Dahlia pinnata Cav.",
    "family": "菊科",
    "genus": "大丽花属",
    "plant_type": "多年生草本，具肉质纺锤状块根…",
    "garden_fit_tag": "地栽极旺",
    "difficulty_level": "中等（块根越冬与排水是关键）",
    "toxicity": "块根含菊糖微毒…"
  },
  "media": { "cover_image": { "url": "./images/dahlia_main.jpg" }, "gallery": [] },
  "environment_requirements": {
    "light": { "description": "…", "ideal_location": "…" },
    "watering": { "strategy": "…", "actionable_steps": "…", "humidity_warning": "…" },
    "temperature": { "optimal_range": "15–25℃", "min_limit": "…" }
  },
  "care_and_maintenance": { "fertilization": "…", "repotting_and_soil": "…", "pruning": "…" },
  "troubleshooting": [
    { "symptom": "叶片白粉", "cause": "白粉病，高温高湿", "solution": "…" }
  ]
}
```

The page **never writes back** to this file. If the dictionary cannot be loaded (weak signal), the last successfully cached copy in `localStorage` is used instead.

### Personal state — `localStorage`

| Key | Contents |
|---|---|
| `garden.members.v1` | The plants you own: `planted`, `wishlist`, `dead` |
| `garden.zones.v1` | Zones and their editable care rules |
| `garden.care.v1` | Check-in state per plant per task: `{ last, next, altIdx }` |
| `garden.zcare.v1` | Same, for zones that currently have no plants |
| `garden.gcare.v1` | Whole-garden events (slow-release fertilizer) |
| `garden.emergency.v1` | Pest / disease incidents |
| `garden.research.v1` | Research topics and their logs |
| `garden.custom.v1` | Custom one-off or recurring todos |
| `garden.history.v1` | Check-in history with snapshots for undo |
| `garden.rulesRev.v1` | Rule version marker, used to migrate old data |
| `garden.kbcache.v1` | Last successfully fetched plant dictionary |

## How scheduling works

- Each zone defines tasks (`water`, `fert`, and so on) with an **interval in days**.
- Every planted member inherits the tasks of its zone; a zone with no plants keeps its own zone-level schedule so nothing silently disappears.
- `next = last + interval`. A task is **overdue**, **today**, **soon** (within a few days) or **later**;
  the todo center defaults to showing everything and can be filtered to *due only*.
- Tasks may define `alt` — an alternating list such as `补铁 ⇄ 花多多`. The card tells you what to use *this* time and flips the index after each check-in.
- **Back-dating** lets you log a task for a past date; dates advance from that day.
- Every check-in stores a snapshot, so the history panel can **undo** it.
- Changing an interval recalculates `next` from the last check-in instead of resetting it to today.

## PWA & caching strategy

Defined in [sw.js](sw.js):

| Resource | Strategy |
|---|---|
| App shell (`index.html`, manifest, icons, dictionary) | Precache on install |
| Page navigation | Network-first, fall back to the cached shell offline |
| `data/plants.json` | Stale-while-revalidate — instant load, silent refresh |
| `images/` | Cache-first, on demand, trimmed to a fixed maximum count |
| Third-party weather API | Network-first with timeout (reserved) |

Two deliberate rules keep mobile users from re-downloading dozens of megabytes:

1. The **image cache name never changes** with the app version.
2. **No bulk image preloading** — photos are fetched only when they scroll into view.

After editing `index.html`, bump `VERSION` in `sw.js` so installed clients pick up the new shell.

## Local toolchain (not published)

The repo ships the app only. These Python scripts live on my machine to prepare the data; they are **not in the GitHub repo** and the running app never touches them:

| Script | Purpose |
|---|---|
| `python add_plant.py 植物名` | Add one plant from the offline knowledge base, append atomically to `plants.json`, generate a Markdown note in `docs_incremental/`. Flags: `--slug`, `--online`, `--force`. |
| `python plant_scraper.py` | Bootstrap / refresh data from Wikipedia and Wikimedia Commons (text + photos). |
| `python _build_kb.py` | Regenerate `plant_kb.py` (the offline source used by `add_plant.py`). |
| `python convert_json_to_merged_md.py` | Export `plants.json` into themed Markdown bundles under `docs_merged/`. |
| `_check.py`, `_check_kb.py`, `_verify.py`, `_dedup_json.py`, `_fetch_missing_images.py` | Maintenance helpers: schema/size validation, duplicate pruning, missing-image fetching. |

### Adding a plant (local workflow)

1. `python add_plant.py 新品名` (add `--online` if it is not in the offline base).
2. Check `data/plants.json` and the generated `images/<slug>_main.jpg`.
3. Create the matching `images/thumbs/<slug>_main.jpg` thumbnail.
4. Upload only `plants.json` + the two images. Unlike most projects, **the app does not need redeploying** for data-only changes.

## Deployment

Static hosting only — GitHub Pages, Netlify, Cloudflare Pages or any web server. All asset paths are relative (`./…`), so the app can live in a repository sub-path such as `/my_garden/` without configuration.

```text
Publish directory: / (repo root)
```

## Known constraints

- Search and data are Chinese-first; there is no pinyin / fuzzy matching.
- Personal data lives in `localStorage` — clearing site data erases the garden. There is no cloud sync.
- Photos are third-party (Wikimedia Commons and manual curation); check licensing before redistribution.