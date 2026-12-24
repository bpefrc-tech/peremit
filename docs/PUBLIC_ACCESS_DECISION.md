# Public Access Decision

Date: 2026-12-24

The user explicitly approved public, link-based access (Option A):
- No login required.
- Anyone who can access the website URL may read, insert, update, and delete shared Work Permit data.

The current database already has unconditional ALL-operation RLS policies for `anon` and `authenticated` on:
- `public.wp_work_orders`
- `public.wp_permits`
- `public.wp_app_work_orders`

Do not add duplicate policies. Verify table grants and actual end-to-end browser behavior before claiming the public workflow works. Preserve the user's choice; do not silently add mandatory login.

Security consequence: the URL is not an access-control boundary. Anyone who reaches the site may change or delete shared records. Do not expose service-role credentials. Keep production data backups and test create/update/delete on development or a controlled test record before release.
