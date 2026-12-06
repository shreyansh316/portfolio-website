# Phase 4 Implementation Plan

Date: 2026-12-06  
Repository: `D:\New folder\portfeie2\shreyansh-portfolio`  
Status: **Inspection complete; implementation gated at Phase 4A.**

## 1. Current architecture

The repository root is a static single-page portfolio. `index.html` loads compiled JavaScript and CSS from `assets/`; Three.js and its scene runtime are bundled in `assets/Scene-DuX0sTx-.js`. The public server in `serve.py` binds to loopback and falls back to `index.html` for extensionless paths. There is no public-site source tree or build command.

The separate `cms/` application is React, TypeScript, Vite, and an Express API. The web app and API use loopback ports 4280 and 4281 when configured as described in the CMS instructions. Vite proxies CMS `/api` requests. Existing CMS administration routes cover pages, builder drafts, projects, experience, skills, navigation, settings, media metadata/uploads, and page versions. No published-content API or public page renderer exists yet.

## 2. Supabase configuration

The configured project is `bwqbmfqtcbcbexisidoj`. All 15 CMS tables and Phase 1–3 schema objects exist; all 15 tables have RLS enabled. The verified migration history contains the foundation, visual-builder, and security-reconciliation migrations in UTC order. The local migration files are named with those matching versions.

The ignored `cms/.env` contains the canonical variable names. The user confirmed the previously exposed service-role secret was rotated and the replacement is configured locally. No environment values are included in this plan. The service-role key is read by server modules only; public Vite code does not reference it.

## 3. Authentication architecture

The browser posts login credentials to the CMS API. The server authenticates with Supabase Auth using the anon key, checks the user’s `admin_users` row, and issues a random opaque session cookie. The cookie is `HttpOnly`, `SameSite=Strict`, scoped to `/api`, limited to eight hours, and marked `Secure` in production. Authenticated CMS API routes require the server-side session. Session records store a hash of the opaque cookie ID and token material in `cms_sessions`, accessed through the server-only service key when configured. Mutating requests validate the expected origin.

The database has no Auth users or admin allowlist rows. Public-registration status could not be verified through the available network path. Phase 4A must not proceed to account provisioning until public signups are confirmed disabled and the intended Auth account exists. The existing one-active-admin unique index and RLS boundaries must remain intact.

## 4. CMS content model

The schema includes pages and version snapshots; sections and components; projects and media references; experience; skills; navigation menus; site settings; publish events; builder templates and reusable blocks. Records support draft/published/archived state where appropriate. Page builder documents are schema-validated; draft saves write a page and snapshot transactionally. Publication and public-delivery interfaces currently exist only as contracts.

The public site’s current data source is `portfolio.config.json`, which contains identity, About fields, and four project slots. `scripts/apply-config.mjs` writes values into compiled bundles and also rewrites the document title, favicon/logo, sitemap, and robots file. It is a broad build-time patcher and must not be used for a runtime CMS integration.

## 5. Public content delivery design

After Phase 4A is approved, add a read-only delivery boundary that returns only explicitly mapped published fields. The preferred database boundary is dedicated published-only read access (for example, narrowly scoped views or functions with explicit projections and tested grants), using anon-level credentials and RLS rather than exposing administrator operations. Never put the service-role key in public JavaScript or responses.

Proposed endpoint family: `/api/public/settings`, `/api/public/pages/:slug`, `/api/public/about`, `/api/public/projects`, `/api/public/experience`, `/api/public/skills`, `/api/public/navigation`, and `/api/public/media/:id`. Validate slugs and IDs, omit drafts and archived rows, return stable response schemas, and use short cache headers with explicit invalidation behavior. Exact endpoint names and response contracts should be finalized before Phase 4B implementation.

## 6. Draft preview design

Keep draft reads behind server-side administrator authorization. Preview should render the same mapped content shape as published delivery while bypassing publication state only after session validation. If preview links must be opened outside the CMS session, use a cryptographically random, short-lived, single-purpose token validated server-side and never expose general database access. Preview writes remain unavailable and autosave continues to create drafts only.

## 7. Public website compatibility strategy

The public site has no original React/Three.js source components; it has generated bundles. `/about`, `/work/:slug`, and the `/contact` redirect are registered in the compiled router. Four project routes/slots are encoded in the built index bundle. The About content object is embedded in `assets/About-CHn09sC2.js`; the Atrium implementation is in the large compiled scene bundle. No runtime CMS fetch boundary currently exists.

Compatibility work must be isolated behind a small data adapter and preserve the current bundled content as fallback. First map every live field to the exact current config/bundle shape. Build a reproducible copy of the static site, patch only the smallest identified data-loading boundary, and compare against the baseline. Do not run the broad `apply-config.mjs` script as part of runtime integration. If the generated code does not provide a stable injection point, stop and request the original frontend source or approval for a documented bundle strategy.

## 8. Atrium-specific integration constraints

The 3D scene controls the renderer, camera transitions, reveal timelines, particle morphing, lighting, and project-showcase animation. Keep all of these behaviors and assets unchanged. The four existing work slots (`btq`, `shield-tower`, `bynar`, `map`) are scene-backed identifiers; project content must map to those supported slots and retain their IDs/order semantics. Do not add arbitrary scene controls based on the visual-builder placeholders. `AtriumScene`, `CameraTransition`, `ParticleShowcase`, and related registry items are currently configuration placeholders, not wired scene controls.

For dynamic pages, use a separate validated renderer only if it can coexist with the existing route shell without replacing the Atrium renderer. Preserve `/contact` redirect behavior and all existing routes. Do not invent support for lighting, hotspots, model replacement, or camera editing absent source-level evidence.

## 9. Security boundaries

- Keep service-role credentials in the CMS API process only.
- Preserve admin-only RLS and the single-active-admin constraint.
- Public delivery gets only published, projected fields.
- Draft preview requires an administrator session or a narrowly scoped, short-lived token.
- Keep content validation at both API and public-rendering boundaries.
- Reject unsafe URLs, HTML/scripts, unsupported nesting, oversized documents, and unknown component types.
- No publishing on autosave; publish actions remain a later phase unless approved for narrowly scoped testing.
- Do not expose raw auth users, session tokens, or database records.

## 10. Testing strategy

Phase 4A: verify disabled public registration, the single intended Auth user and allowlist row, RLS writes, successful/failed login, durable session persistence, refresh, logout/revocation, and post-logout rejection. Do not claim completion without a real authenticated test.

Phase 4B: test published-only reads, draft/archived exclusion, preview authorization and expiry, invalid IDs/slugs, cache behavior, and Supabase/API outage behavior.

Phase 4C–4D: test content mapping and fallback using a copied public site, verify fixed Atrium slots and route preservation, and render dynamic pages only through validated components.

Phase 4E: run CMS typecheck/tests/build, public server route checks, live Supabase role/RLS checks, and desktop/tablet/mobile visual comparisons. Keep automated, live, and visual results distinct. No public bundle changes until compatibility is demonstrated with a restorable backup.

## Gate and current decision

The initial repository inspection is complete. Phase 4A remains blocked because the Auth user list and allowlist are empty and the public-registration setting has not been verified. The user has confirmed secret rotation and local replacement configuration. No Phase 4B–4E implementation has started. Resume Phase 4A only after the intended account exists and public signups are confirmed disabled; then report and seek approval before entering Phase 4B.
