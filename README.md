# Gorn Fishing 🎣

The official app of **CoPCO — the Co-operative of Pleasure Craft Owners**: Merv, Ace and Bouncing, one third each. Co-owners under **The Half Cab Accord** (our tontine) of **MQ552**, a Jeaba 1750 fibreglass half cabin with a Yamaha 115 two-stroke on a Boeing tandem, bought December 2026 for $7,000.

**Live:** https://travis-coder712.github.io/gorn-fishing/ — open on your phone and *Add to Home Screen*.

## What's in it
| Tab | What |
|---|---|
| **Welcome** | First open: pick who you are + vote for the CoPCO logo |
| **Home** | Crew, progress stage, today's Gorn Index, kitty, next jobs |
| **The Boat** | Photos, identity & specs, builder history, value scenarios, good-for / not, pre-purchase inspection |
| **Boat Licence** | How to get a Victorian marine licence: steps, costs, practice tests, who's got theirs |
| **Tell Someone** | Trip plan message for a shore contact: who, where, back-by and raise-the-alarm times, running late, back safe. Stored on the phone only |
| **Licence Quiz** | Safe Transport Victoria's 3 practice tests + 114 handbook questions (`data/quiz.json`), multi-player, read aloud, offline |
| **Get Legal** | Marine & fishing licences, rego, insurance, safety gear (Victoria) — costs, easiest route, timings |
| **On the Water** | Towing (incl. Kia Carnival verdict), ramps near Seaford, launching tips, maiden-voyage checklist |
| **Get it Ready** | Log, mechanic checklist, mechanics, won't-start checklist |
| **Seasons** | Port Phillip Bay month by month, rigs, bag limits |
| **Conditions** | Live **Gorn Index** 0–100 for Carrum/Frankston/Mornington · **What's running now** (bait, rig, depth, habitat, where) · **Where to go** map — fishing, swim/anchor, seals & dolphins, lunch stops, no-fishing zones, hazards (`data/*.json`) |
| **Money** | Boat buy-in, kitty balance, expenses split three ways with settle-up |
| **To-do** | Now / Before maiden voyage / Shopping / Someday |
| **Upgrades** | Cover, cabin refit, fridge, fishing gear, budget tiers, voting wishlist |
| **Calendar** | Plan trips, RSVP, Gorn Index for each planned day — shared |
| **Upkeep** | Rego/insurance/service/safety-gear renewals with overdue flags — shared |
| **Trip Log** | Trips, catches (with min-size warnings), photos, leaderboard — shared |
| **Past Boats** | Archive of boats we looked at and didn't buy (`archive/`) + their old shared to-dos, with "Bring back" |
| **Votes & Merch** | **The Motto Range** (4 designs × 7 products, `assets/copco-merch-*`) + 3 logos × 8 products (cap, tee, polo, spray jacket, stubby holder, golf towel, golf ball, burgee) — live shared voting; boat-name poll; merch order (sizes, cost per head) |

## How it's built
- `index.html` — the whole app (no build step). Content lives in data arrays at the top of the script: `CREW`, `BOAT_PHOTOS`, `BOAT_FACTS`, `BOAT_TIMELINE`, `READY_LOG`, `STAGE_NOW`, `MONTHS`, `LOGOS`, `PRODUCTS`, `SEED_TODOS`.
- `sw.js` — network-first service worker. **Bump `CACHE` when assets change.**
- **Versioning:** `APP_VERSION` in index.html **and** `version.json` must be bumped together each release. The footer and More sheet show the version; the app checks `version.json` on open and shows a yellow "New version — tap to update" bar if the phone is behind.
- **Branding:** Retro '87 is the official look (cream/brown/orange/gold from the boat's livery) — `assets/copco-logo-retro-tight.svg` in the header, `icon.svg` → icon PNGs.
- `assets/` — CoPCO logos (SVG source, PNG, 3000px print PNGs, 2-colour screen-print version).
- `photos/` — curated boat photos (resized, EXIF/GPS stripped). Rego papers and the HIN are deliberately not published (names, addresses, licence numbers, dates of birth).
- `research/` — insurance, species and spots notes. Research on past boats lives in `archive/<boat>/research/`.
- **Changeover:** `changeover()` in index.html moves the previous boat's shared to-dos/upkeep to `Archive:`/`Arch:` rows once, guarded by the `mq552-marker` to-do. Never deletes.
- **Motto Range orders** are stored as a short code in each member's vote (`items.xorder`), in `RANGE` order: append to `RANGE`, never reorder.
- **After lodging the rego transfers:** set `REGO_DUE=''` and bump `STAGE_NOW`.
- `worker/` — **copco-votes** Cloudflare Worker (`https://copco-votes.travishughes-836.workers.dev`). Shared state + votes live in one **SQLite-backed Durable Object** (`CopcoState`) so concurrent saves can't clobber each other; trip photos and daily backups (`backup-YYYY-MM-DD`, 60 days) live in KV. `GET /votes`, `POST /vote {member, logo, items}` — one record per member; plus the shared kitty/to-dos (below). Deploy: `cd worker && npx wrangler deploy`. Reset votes: `npx wrangler kv key put --binding=VOTES --remote votes '{}'`.
- `inbox/` — **gitignored** drop zone for raw photos / chat exports.
- Money, to-dos, the upgrade wishlist, boat-name poll, merch sizes and the trip log are **shared live**; trip photos live in KV (`POST /photo`, `GET /photo/:id`) via the Worker (`GET /state`, `POST /op {coll, op}`); changes queue offline and flush in order; daily KV backups. Checklists and the Gorn Index cache stay per phone.
- Conditions: Open-Meteo forecast + marine APIs (keyless, CORS), cached 30 min. Tide timing is modelled — indicative only.

## Backlog
See [BACKLOG.md](BACKLOG.md) — every ask from the crew, its status, and what's next.

Built with Claude Code. Facts tagged *est.* / *verify* — check official sources before relying on them.
