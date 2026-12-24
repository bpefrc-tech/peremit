# Work Permit v2 Initial Build

The first standalone v2 interface is in `v2/` on `rebuild/work-permit-v2`.

## Implemented in this development build
- Reads Work Orders from `wp_work_orders_active` in the user's selected existing Supabase project.
- Reads, inserts, updates and deletes Permit JSONB rows in `wp_permits`.
- Public link-based access with no login, as explicitly approved by the user.
- Work Order search and CM/MS filter.
- Create Permit fields for BL1/BL2, dates, work times, separate SAP and legacy Permit Req. No. fields, PIC, HI/CE/HT/CF/DE and equipment.
- Saved Permit list with approval number, BL, times, end date, SAP, legacy Permit Req. No., status and delete action.
- WP Approval input limited to 13 characters and locked after reaching 13.
- Duplicate Work Order in the same month highlighted red.
- Realtime subscription attempts for shared changes.
- PWA manifest and service worker for installation.

- SAP is stored in its own `sap` JSON field; legacy `req` remains the Permit Req. No. field and is never reused as SAP.\n\n## Validation still required
This is not yet production-ready or deployed. Verify in a real browser:
1. Initial read shows the expected 100 Work Orders and 3 existing Permits (active-view filtering may hide completed orders).
2. Create one controlled test Permit and verify it appears in another browser session.
3. Edit status / BL / approval and verify persistence.
4. Delete only the controlled test Permit and verify sync.
5. Verify service worker install and offline shell.
6. Verify Realtime publication is enabled for the tables.
7. Test on mobile and desktop.

Do not merge to `main`, replace the existing production index, or announce the new URL as live until these checks pass and the user explicitly approves release. Do not bulk-import Excel data; the user will provide it later.
