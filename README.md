# admin-dashboard-

**What it is.** A React 19 + Vite 8 single-page business dashboard (package name `dashboard-shell`) for the Gulf Coast Radar (GCR) stack. The trailing dash in the repo name is just a naming duplicate; a later copy exists as `Admin-dashboard-main`.

**What it does.** It has no fixed list of features. For a business (identified by a slug) it reads the live database schema, finds every table that has an `entity_slug` column and rows for that slug, and turns each one into a dashboard section. An "Add" tab offers every other slug table the schema supports, with a form built from the table's columns. There are also a sign-in screen, a "claim your business" flow, an admin business picker, and an artist module (prices for song requests, shoutouts, tips, crowdfunds).

**Status: unproven prototype.** Built in one day (2026-08-02) by Claude. By its own README it "builds clean" and `npm run check` passes, but it has never been opened in a browser against live data, never authenticated against Supabase, and never saved an edit. Its two SQL files (`sql/ownership_and_write_access.sql`, `sql/entity_sections.sql`) and `sql/artist_module.sql` are proposals that "have not been run". I did not run the build or checks.

## Where it fits

It is a CyberCheck / GCR owner surface (the business-facing dashboard, with an admin deep link from CyberCheck admin). It reads and writes through `gcr-api-clean` and the GCR Supabase project. The fan-facing artist pages are in `gcr-unified`, not here. It does not touch the Ghost box, Paperclip, approvals or SMS. The default branch's description matches that: sections come from the business's own data tables.

## How it works

1. `src/lib/schemaDiscovery.js` reads the PostgREST OpenAPI spec on every load, to find all tables with an `entity_slug` column and their columns.
2. `src/lib/entityTables.js` sweeps those tables for one slug. It first tries an `entity_sections` RPC (one call), and if that function is not installed it falls back to streaming requests 12 at a time.
3. `src/lib/gcrApi.js` calls `GET /api/gcr/entity/:slug` on gcr-api-clean (about 60 domains, pre-joined). `src/lib/discoverSections.js` merges that with the swept tables (API wins on duplicates), labels and icons them. `src/lib/tableMap.js` maps the API's renamed keys (for example `hours` to `entity_hours`) back to real table names, so edits hit real tables and no section shows twice.
4. `src/lib/shapes.js` decides how to display a table from the shape of its rows: a progress bar when there is a raised/target numeric pair, a grouped price layout when rows have kind + label + amount, contact masking by field name, and "held back from Add" for tables that carry other people's identity.
5. `src/lib/sectionCatalog.js` builds the Add catalog (everything possible minus what is in use, minus internal tables such as AI indexes, bookings, customer records, access control and backups). `src/components/RowEditor.jsx` builds a form from the columns.
6. Every write goes through `src/lib/writeEntityData.js`, which forces the business's own slug onto inserts and filters updates and deletes by slug and row id.
7. `src/lib/AuthContext.jsx` signs in with Supabase Auth. The business types its slug, which maps to `<slug>@<login domain>`. Ownership comes from `entity_owners`, admin status from `platform_admins`.
8. `src/pages/`: `Login`, `Claim` (searches `GET /api/gcr/entities`, posts `POST /api/gcr/claim`, which only writes a `business_claims` row; an admin approves it in cybercheck-login), `Dashboard`, `BusinessPicker` (admin; `?business=<slug>` deep link shows an "Admin view" banner).

## What's inside

| Path | What it holds |
| --- | --- |
| `README.md`, `docs/PORT_REVIEW.md` | Overview. The review (293 lines) lists what was fixed while landing the port, what is still open (three kinds of id in `entity_owners.user_id`, owners cannot edit their own profile, nested rows are read-only, writes fail on most sections) and a suggested order. |
| `package.json`, `package-lock.json`, `vite.config.js`, `index.html` | Build setup. Scripts: `dev`, `build`, `check`, `lint` (oxlint), `preview`. Dependencies: `@supabase/supabase-js`, `react`, `react-dom`. |
| `.env.example`, `.gitignore` | Env template. Ignore rules cover `.env*`, `business-credentials.csv` and `setup-links.csv`. |
| `src/main.jsx`, `src/App.jsx`, `src/index.css` | Entry, routing between screens, styles. |
| `src/lib/` | 13 engine files listed above, plus `config.js` (hosts), `supabaseClient.js`, `format.js`, `artistModule.js` (labels and icons only). |
| `src/components/` | `TopBar`, `BottomNav` (a tab per section plus Add), `MainContent`, `AddSection`, `RowEditor`. |
| `src/sections/` | `GenericSection` (any table), `EditableSection`, `registry.jsx`, and purpose-built views: Menu, Hours, HappyHour, Offerings, PriceList, Progress, Events, Specials, Reviews, Photos, Policies, Faqs. |
| `src/pages/` | The four screens above. |
| `sql/` | `ownership_and_write_access.sql` (owner-scoped write policies for 8 starter tables, `platform_admins`, `is_platform_admin()`, `owns_entity(slug)`), `entity_sections.sql` (one read-only function returning all of a slug's data), `artist_module.sql` (price columns, `artist_price_tiers`, `tip_links` changes, RLS). |
| `scripts/` | `check-discovery.mjs` (offline tests), `provision-accounts.mjs` (creates a Supabase Auth user and `entity_owners` row per business, writes a credentials CSV), `make-setup-links.mjs` (one-time password setup links), `reconcile-tables.mjs` and `build-reconciliation-page.mjs` (compare the 244-table design with the 563-table live database). |
| `docs/everything.html` | A 350 KB offline record: architecture, product spec, module analysis, table reconciliation. |
| `docs/artist-mockups/` | 28 static HTML mockups. `artist-os-standalone/` holds 21 numbered pages (live availability, song request, tip jar, shoutout, crowdfund, merch, press kit, QR/NFC, payment verification, admin controls, GCR tourist discovery and more), an index and `artist-os-pages-schema.json`. Plus a "Get Sideways" linktree, profile and request-page mockups. |
| `public/favicon.svg` | Icon. |

## Run / deploy

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # dist/, deploy anywhere static
npm run check    # discovery and table-mapping checks, no network
```

Config env var names (all optional, defaults point at the live GCR stack): `VITE_GCR_API_BASE`, `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, `VITE_LOGIN_DOMAIN`. The scripts take `SUPABASE_SERVICE_KEY` at run time. External services: gcr-api-clean (on Vercel) and its Supabase project. There is no Dockerfile or CI.

## Last month

Nothing. No commits since 2026-11-07. All six commits are by Claude on 2026-08-02: add the modular dashboard; hook it to gcr-api-clean and fix writes; let a business add anything; make the artist money layer editable; detect sections by shape rather than table-name lists; hide platform machinery from the dashboard. Other branches: `claude/iphone-ui-linux-recreation-o6m3sk`, `claude/repo-code-analysis-y4n1k7`, `docs/product-readme`. I did not read them.

## Gaps and risks

- Never run against live data. SQL for ownership, write access and the artist module has not been executed, so most Add/Edit saves would fail with permission errors, and until the anon grants are revoked the shipped anon key can write.
- A Supabase anon (publishable) key and the GCR Supabase project URL are hard-coded as defaults in `src/lib/config.js`, and the anon key also appears in `docs/everything.html`. I decoded the token role only: it is `anon`, not service_role. `scripts/` also hard-code the project URL. No service key was found. This is low risk if row-level security is in place, which per the README it is not yet.
- `provision-accounts.mjs` writes plaintext passwords to `business-credentials.csv` (gitignored); keep it out of the repo.
- Superseded by `Admin-dashboard-main` and the store/admin work in `gcr-api-clean`. Fan pages still hard-code artist amounts in `gcr-unified`.
