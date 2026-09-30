# admin-dashboard-

A Vite + React dashboard where a business owner (or platform admin) signs in and edits their own listing: menu, hours, photos, events, specials and more.

## What it is

A business is identified by its slug. The dashboard has no fixed feature list: it reads the database schema, finds every table that has an `entity_slug` column, pulls the rows for that business and turns each table with data into a section. A restaurant ends up with Menu, Hours, Happy Hour; a charter gets different sections from the same code. An "Add" tab lists further tables the business could start using.

## How it works

- `src/main.jsx` and `src/App.jsx` switch between Login, Claim, BusinessPicker (admins) and Dashboard.
- `src/lib/config.js` holds the API host (`VITE_GCR_API_BASE`, default `https://gcr-api-clean.vercel.app`), the Supabase URL and public key (`VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`), and the login domain (`VITE_LOGIN_DOMAIN`; a slug maps to `<slug>@<domain>`).
- Reads: `src/lib/gcrApi.js` calls `GET /api/gcr/entity/:slug`, `GET /api/gcr/entities?search=` and `POST /api/gcr/claim` on gcr-api-clean. `src/lib/schemaDiscovery.js` and `entityTables.js` read the Supabase schema and sweep tables (using the `entity_sections` RPC when installed). `tableMap.js` maps API-renamed tables back to real table names.
- Writes: `src/lib/writeEntityData.js` inserts, updates and deletes rows directly in Supabase with the signed-in user's session, scoping by slug. Ownership comes from tables `entity_owners` and `platform_admins` (`src/lib/AuthContext.jsx`).
- Sections live in `src/sections/` (Menu, Hours, Events, Specials, Faqs, Photos, Reviews, Offerings, PriceList, HappyHour, and a generic editor) with a registry in `registry.jsx`.
- `sql/` has three hand-run files: `ownership_and_write_access.sql`, `entity_sections.sql`, `artist_module.sql`.
- `scripts/` has admin tools (`provision-accounts.mjs`, `make-setup-links.mjs`, `reconcile-tables.mjs`, `check-discovery.mjs`, `build-reconciliation-page.mjs`). The first three read `SUPABASE_SERVICE_KEY` from the environment at run time; the app never does.
- `docs/` holds design mockups (artist tools such as tip jar and song requests) and `docs/everything.html`.

## Run it

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # static output in dist/
npm run check    # discovery and table-mapping checks
```

Optional variables (see `.env.example`): `VITE_GCR_API_BASE`, `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, `VITE_LOGIN_DOMAIN`. Defaults in `config.js` point at the live stack. Sign-in only works for accounts that were provisioned and have a row in `entity_owners`. Not run while writing this README.

## Status

In use: the current business dashboard on the live Supabase project, calling gcr-api-clean. Its only branch is `claude/taxi-gcr-api-dashboard-wzqc4y` (no `main`).

## Where it fits

```mermaid
flowchart LR
  OWNER[Business owner or admin] --> DASH[admin-dashboard-]
  DASH -->|read: /api/gcr/entity, /entities, /claim| API[gcr-api-clean.vercel.app]
  DASH -->|schema, sweep, writes, auth| SB[(Supabase: cyber check project)]
  API --> SB
```

## Related repos

- gcr-api-clean: the API it reads from (host set in `config.js`).
- cybercheck-api-database: its `routes/dashboard.js` and `routes/admin.js` owner screens are what this replaces.
- restaurant-menu-editor-MAIN-: edits menus only, through the API; this app edits every slug table directly.
- Api-layer-: uses the same artist tables (`artists`, `song_requests`) that `sql/artist_module.sql` and the mockups cover.
