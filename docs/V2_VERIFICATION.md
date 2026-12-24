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
- Confirmed no persistent database rows or schema were modified. Anonymous-role read access returned 100 Work Orders and 3 Permits. A temporary anon insert/update/delete smoke test ran in a transaction and was rolled back; verification confirmed zero test rows remained.
- Added a visible PWA install action when the browser emits `beforeinstallprompt`.
- Updated date/time validation so overnight work is allowed when the end date is later than the start date.
- SAP has a separate JSON field with a 40-character limit; legacy `req` is preserved as Permit Req. No. with its 12-character legacy limit.

- Corrected a data-mapping defect discovered during review: v2 previously mapped SAP into legacy `req` (Permit Req. No.). The fields are now separate, and edits are staged in a copy so a failed database update does not mutate the displayed local record.\n\n## Not yet verified
- Live browser end-to-end create/edit/delete using the deployed v2 page.
- Two separate browser sessions receiving realtime updates.
- Actual PWA installation on Windows, Android, and iOS.
- Production deployment and final acceptance.

## Release gate
Keep this pull request in draft and do not merge to `main` until the live browser checks above pass and the user explicitly approves release.
