# launching-gcr-json-load

**What it is:** the continuation of [`launching-GCR`](https://github.com/CultureReset/launching-GCR) after its last commit (`cd7ef57`, 2026-05-22). It has the same static Gulf Coast Radar site, with three later stages added:
- **2026-05-25/26:** the listing, search, events and profile pages were rewired to query Supabase directly from the browser.
- **2026-06-01:** `js/gcr-api.js` was refactored into a REST client, and `DATA_STRUCTURE_GUIDE.md` was added.
- **2026-07-11/12:** a set of SQL migration records (`staging/migrations/002`–`008`) logs data repairs and schema fixes that were applied to the live GCR database.

**What it does:** the visitor directory and guide for Orange Beach and Gulf Shores, as in `launching-GCR`. The repo is also the written record of the July 2026 database cleanup.
**Status:** snapshot, superseded by [`gcr-unified`](https://github.com/CultureReset/gcr-unified) and [`gcr-api-clean`](https://github.com/CultureReset/gcr-api-clean). Nothing runs from it. Despite the name, the pages load from Supabase and APIs, not from local JSON.

## Where it fits

Gulf Coast Radar (GCR) is the A NEXT GENT public visitor guide. This repo matters mainly for two things:

- **Data history.** `staging/migrations/` documents what was changed in the GCR Supabase project in July 2026: menu repairs, structural fixes, availability aggregation, group trips, staff and audit log, swipe-preference learning and booking payment tracking. That history explains the current data.
- **Path not taken.** It shows a front end reading Supabase directly instead of going through the API. `gcr-unified` replaced that approach.

## How it works

The base is the same as `launching-GCR`: static pages on Vercel (`vercel.json`: `cleanUrls`, `/` redirects to `/home`, `/trip-swipe/*` is proxied), `js/gcr-listings.js`, `js/gcr-master-card.js`, `js/app.js`, `js/gcr-saves.js` and the booking and claim modals. See the [`launching-GCR` README](https://github.com/CultureReset/launching-GCR) for those.

Differences:
1. **`js/supabase-init.js`** (new) exposes `window.GCRSupabase.getClient()`. It waits for the Supabase CDN library, then creates a client for a hard-coded Supabase project with an anon key. It is included by home, search, profile, restaurants, coffee-sweets, shopping, services, staying, things-to-do, events, happy-hours, public-spots and artists. `js/gcr-listings.js` queries `entity`, `entity_sections` and `entity_happy_hours` directly, with 10-at-a-time "load more" paging.
2. **`js/gcr-api.js`** was rewritten (2026-06-01) as `window.GCRApi`, a thin REST client for `https://gcr-api-gules.vercel.app/api/gcr`, replacing the cached `GCR.*` layer. `js/app.js` and the Square booking examples point at `gar-front-end-data.vercel.app` instead.
3. **`DATA_STRUCTURE_GUIDE.md`** describes the intended data flow: raw scraped data, then a transformer layer, then standardized entity JSON (`id`, `slug`, `entity_type`, `entity_subtype`, `hero_image_url`, …), then the API and the cards.
4. **`staging/migrations/`** are records of SQL already applied to the live project. Most were applied on 2026-07-11/12, per their headers:
   - `001_create_menu_items.sql`: emergency restore and setup of the menu tables (from `launching-GCR`).
   - `002_menu_field_shift_repair.sql`: repairs menu rows whose columns were shifted by an earlier scrape (`villaggio-grille`, `another-broken-egg-cafe`). See `MENU_REPAIR_STATUS.md`.
   - `003_structural_audit_fixes.sql` (about 890 lines): a running log of the platform-wide structural audit and gap-fills, with no row deletions. It covers reviews backfill, entity types, orphan relinks, happy-hour restructure, duplicate-row recovery (Agave, Doc's Seafood Shack, The Hangout), condo photo backfill and others. Most of the July "Log …" commits append to this file.
   - `004_layer2_availability.sql`: per-unit availability aggregation ("Layer 2").
   - `005_group_trips_fix.sql`: schema fixes behind the tourist groups rewrite.
   - `006_staff_editor_and_audit_log.sql`: phone-based staff identity and a universal edit audit log.
   - `007_fix_user_preference_scores.sql`: repairs the swipe-preference learning (a missing table and a broken function), found through `gcr-api-clean` runtime errors.
   - `008_bookings_payment_tracking.sql`: adds the columns that Stripe/Square webhooks were writing to without effect.

## What's inside

148 of its 159 files are shared with `launching-GCR`, and 111 of those are byte-identical. Only the differences are listed here:

| Path | What it is |
| --- | --- |
| `js/supabase-init.js` | Browser Supabase client (new). |
| `js/gcr-api.js` | Rewritten REST client (`GCRApi`). |
| `js/gcr-api.js.bak` | Backup of the earlier version. |
| `DATA_STRUCTURE_GUIDE.md` | Data flow and standard entity JSON. |
| `staging/migrations/002`–`008_*.sql`, `MENU_REPAIR_STATUS.md` | Applied-migration records and the menu repair status. |
| About 37 changed pages and scripts | Listing, search, profile and staging pages rewired to Supabase or the new API. |
| Everything else | As in `launching-GCR`: about 40 root pages, `js/`, `css/`, `templates/`, `profile types /`, `staging/<business>/`, `data/`, notes, `api-server.cjs`, audit and data scripts, `vercel.json`, `_headers`. |

## Run / deploy

Static site on Vercel with no build step. Locally, serve the folder with any static server.
- **Env var names used by the scripts:** `PORT`, `ANTHROPIC_API_KEY`, `SITE_URL`, `API_URL`, `ADMIN_EMAIL`, `ADMIN_PASS`.
- **Migrations:** the SQL files in `staging/migrations/` are records of what was applied. Do not re-run them blindly.

## Last month

- 2026-11-11: README added.
- 2026-11-17: "Redact leaked Google API keys from data dump URLs (#1)". Google API keys were removed from photo URLs in `clean-data.json` (116 lines changed).
- Other remote branches: `chore/redact-leaked-credentials`, `claude/data-structure-impl-sg0g6w` (data-structure implementation work) and `claude/repo-code-analysis-y4n1k7`.

## Gaps and risks

- **Secret in history.** The Google API key redacted on 2026-11-17 is still in git history, and is still present at HEAD in `launching-GCR/clean-data.json`. Rotate it.
- **Public keys.** Supabase anon JWTs are committed in `js/supabase-init.js` and `countdown.html`. Direct browser queries rely entirely on RLS.
- **Mixed data sources.** Pages use direct Supabase queries, `gcr-api-gules` and `gar-front-end-data` at the same time. Which page uses which is inconsistent.
- **Two project refs.** The migration records name the Supabase project they were applied to, which differs from the project in `supabase-init.js`. Check which project is authoritative.
- **Clutter.** `js/gcr-api.js.bak` and the many root notes are leftovers.
- **Overlap.** It overlaps heavily with `launching-GCR`, and both are superseded.
