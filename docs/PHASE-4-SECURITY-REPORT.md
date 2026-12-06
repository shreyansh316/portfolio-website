# Phase 4 Security Report

Date: 2026-12-06  
Status: **Phase 4A blocked before administrator provisioning.**

## Verified

- The user confirmed the previously exposed service-role credential was rotated and the replacement is in ignored `cms/.env`.
- `cms/.env` is ignored by `cms/.gitignore`; root `.env` patterns are also ignored. No environment values were printed or copied to the Phase 4 backup.
- Server modules use `SUPABASE_URL`, `SUPABASE_ANON_KEY`, and `SUPABASE_SERVICE_ROLE_KEY`; the Vite/client source does not reference the service-role key.
- The live database contains 15 CMS tables, each with RLS enabled. Existing admin policies and single-active-admin constraint remain in place.
- `public.is_active_admin()` is owned by `postgres`, `SECURITY DEFINER`, and configured with an empty search path. EXECUTE is false for `anon` and `service_role`, true for `authenticated` as required by admin RLS policies.
- The only returned security linter warning is authenticated-role execution of that SECURITY DEFINER predicate; this is intentional for its RLS use. Anonymous execution is no longer granted.
- Existing CMS API has no public admin-registration or admin-provisioning route. Protected routes require a server-side admin session.

## Blockers

- The live Auth user list and `public.admin_users` allowlist are empty.
- Public registration state could not be verified because the Auth settings endpoint could not resolve from this environment; no setting was changed.
- Per the requested secure process, no Auth user or administrator row was created. Login, durable authenticated session persistence, logout/revocation with a real account, and access by a second Auth user remain untested.

## Phase boundary

Do not start Phase 4B. The administrator must first be created or confirmed through the intended secure Supabase process, and public registration must be confirmed disabled. Then verify exactly one active allowlist entry and run live login/session/access tests.
