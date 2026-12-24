# Work Permit System v2 — Rebuild Plan

## Repository and safety
- Canonical repository: `bpefrc-tech/peremit`.
- Production branch: `main` (do not replace during development).
- Pre-rebuild snapshot branch: `backup/pre-rebuild-20261224`.
- Development branch: `rebuild/work-permit-v2`.
- All rebuild work must be reviewed and tested on the development branch before a pull request or production deployment.
- Existing files, database rows, and hosting settings must not be deleted or overwritten as part of the initial rebuild.

## Confirmed product requirements
- One responsive web application and installable PWA, sharing one Supabase database.
- Work Order panel: filterable list, with Create Permit action, Work Order, and Description as the visible columns.
- Saved Permit panel: editable approval number, BL/Location restricted to BL1 or BL2, requested work time, work end date, SAP, and status.
- Status choices: อนุมัติ, Cancel, รออนุมัติ.
- Work categories: CM and MS.
- Work selections: HI, CE, HT, CF, DE.
- Equipment fields: ladder, aerial lift, PL, lift truck.
- Start date, end date, and work start time.
- Detect duplicate work requests and highlight them red.
- WP Approval must be exactly 13 characters; once saved, lock the field.
- Excel WP APP data will be imported later by the owner; design the import path without inventing source data.

## Initial repository findings (2026-12-24)
- Current main branch is a single-page PWA with `index.html`, `manifest.webmanifest`, `sw.js`, `assets/`, and `icons/`.
- Current page contains a Supabase bridge configured to project `sztagqafqplarggxhvny`.
- The existing Supabase project configured in the current page has legacy tables `wp_work_orders`, `wp_permits`, `wp_app_work_orders` and active views for work orders.
- Two Supabase projects exist in the connected account:
  - `sztagqafqplarggxhvny`: 100 `wp_work_orders` rows and 3 `wp_permits` rows.
  - `larnffwxtvuwxasnkbld`: 3,000 `wp_work_orders` rows and 1 `wp_permits` row.
- The current app points to the first project, but the second project contains a larger dataset. Confirm the authoritative source before changing schema, migrating data, or switching the app.
- The user explicitly chose public link-based access without login. Existing RLS policies allow unrestricted `anon` and `authenticated` CRUD on the legacy tables; this is intentional under that decision, not a hidden safeguard. Anyone with the URL can modify or delete shared data. Never expose a Supabase secret/service-role key in browser code.

## Architecture direction
- Keep the current static PWA as the production fallback until v2 passes acceptance tests.
- Build the new app as modular, responsive frontend assets with an installable manifest and service worker.
- Use the existing Supabase project and its legacy JSONB tables as the single shared data store.
- Use only the publishable key in the browser. Preserve the user's public/no-login access decision and clearly disclose its write/delete risk.
- Keep database migrations versioned in the repository.
- Keep import and normalization logic separate from the UI so Excel data can be loaded later without changing the core workflow.

## Release gates
1. Confirm the authoritative Supabase project and data source.
2. Map the legacy JSON fields and current table/view behavior.
3. Design normalized schema and least-privilege RLS policies.
4. Implement the new app on `rebuild/work-permit-v2`.
5. Test read/write, duplicate detection, approval lock, realtime sync, and PWA installation.
6. Review migration and data backup/restore path.
7. Deploy only after explicit release approval and successful end-to-end tests.
