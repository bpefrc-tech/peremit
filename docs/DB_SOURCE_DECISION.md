# Confirmed Database Source

Date: 2026-12-24

## Decision
The user selected the Supabase project currently used by the existing website as the authoritative database for Work Permit v2.

- Supabase project ref: `sztagqafqplarggxhvny`
- Repository: `bpefrc-tech/peremit`
- Production branch remains: `main`
- Development branch: `rebuild/work-permit-v2`

The separate project named `pewrmit` is not the source for this rebuild.

## Existing data (verified)
- `public.wp_work_orders`: 100 rows
- `public.wp_permits`: 3 rows
- `public.wp_app_work_orders`: 0 rows
- `public.wp_work_orders_active`: view over `wp_work_orders`, excluding Status COMPLETE / FINISH
- `public.wp_app_work_orders_active`: view over `wp_app_work_orders`, excluding Status COMPLETE / FINISH

The JSONB records use the following field names:
- Work orders: `Work Order`, `Description`, `Work Type`, `Status`, `Location`, `Working Area`, `PIC No`, `Target Start`, `Target Finish`, `Concession`, `bl`
- Permits: `id`, `wo`, `desc`, `type`, `status`, `bl`, `start`, `end`, `timeStart`, `timeEnd`, `approval`, `req`, `equipment`, `special`, `pic`, `note`

Note: an exploratory JSON-key aggregation expands each record into multiple key rows; its reported aggregate count is not the base table row count. The verified base table counts above are authoritative.

## Safety / release gates
- No persistent rows or schema were changed. A temporary anonymous CRUD smoke test ran inside a transaction and was rolled back.
- Do not point the rebuilt app at the other Supabase project.
- Do not seed production tables from browser localStorage.
- Preserve the legacy JSONB data shape during the first integration; add typed columns only through reviewed, reversible migrations.
- Public link-based CRUD is explicitly approved by the user. Current policies grant `anon` and `authenticated` ALL operations with unconditional predicates on the legacy tables. This permits anyone with the URL to modify or delete shared records; this risk is accepted by the user. Do not silently add mandatory login or change these policies.
- Never put a Supabase service-role key in browser code.
- Keep all changes on `rebuild/work-permit-v2` until validation and explicit release approval.
