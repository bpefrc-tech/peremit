# Work Permit v2 – Verification Notes

## Target
- Repository: `bpefrc-tech/peremit`
- Development branch: `rebuild/work-permit-v2`
- Database: existing production Supabase project selected by the user (no schema or row changes made during this update).

## Checks completed
- JavaScript syntax parsed successfully for all three inline scripts in `v2/index.html`.
- Confirmed the v2 page reads from `wp_work_orders_active` and `wp_permits`.
- Confirmed the active Work Order view currently returns 100 rows; `wp_work_orders` contains 100 rows and `wp_permits` contains 3 rows.
- Confirmed `wp_work_orders` and `wp_permits` are included in the Supabase Realtime publication.
- Confirmed existing RLS policies and grants permit public anonymous CRUD, matching the user's explicit Option A decision. This intentionally allows anyone with the URL to modify or delete shared records.
- Confirmed no database rows or schema were modified.
- Added a visible PWA install action when the browser emits `beforeinstallprompt`.
- Updated date/time validation so overnight work is allowed when the end date is later than the start date.
- Increased the SAP field limit to 40 characters to avoid truncating values.

## Not yet verified
- Live browser end-to-end create/edit/delete using the deployed v2 page.
- Two separate browser sessions receiving realtime updates.
- Actual PWA installation on Windows, Android, and iOS.
- Production deployment and final acceptance.

## Release gate
Keep this pull request in draft and do not merge to `main` until the live browser checks above pass and the user explicitly approves release.
