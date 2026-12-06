# Portfolio CMS Architecture Audit

Date: 2026-12-06

## Existing repository audit

The repository root is the public 3D Atrium site. It is a static, already-built SPA: there is no root `package.json`, lockfile, TypeScript source tree, or frontend build command. `README.md` documents a zero-build workflow: edit `portfolio.config.json`, run `node scripts/apply-config.mjs`, and serve the root with `python serve.py` (default port 8779). The Python server binds only to `127.0.0.1`, serves static files, and falls back to `index.html` for SPA routes. The README names Vercel, Netlify, Cloudflare Pages, and GitHub Pages as possible static hosting targets; no deployment provider is configured in this checkout.

The application is delivered by `index.html`, compiled files under `assets/`, fonts under `fonts/`, media clips under `media/`, and 3D assets under `models/`. `portfolio.config.json` is the existing content source for identity, About content, and four featured work slots. `scripts/apply-config.mjs` rewrites generated bundles and also changes favicon, project logo, title, sitemap, and robots files; it is therefore not safe to run as a narrow About-only operation without reviewing its effects.

### Page ownership and routes

- `/` — portfolio landing page and 3D Atrium. Route selection and shell/navigation live in `assets/index-D3k1s_9w.js`; it lazy-loads the Atrium scene and project experience.
- `/about` — About page. The route shell is in `assets/index-D3k1s_9w.js`; the page component and its contact-copy/social behavior are in `assets/About-CHn09sC2.js`.
- `/work/:slug` — one of the four project views (`btq`, `shield-tower`, `bynar`, `map`). Routing/navigation and slot metadata are in `assets/index-D3k1s_9w.js`; shared project framing and content are in `assets/Project.shell-CvWw6I06.js` and `assets/Project-CvOlLtt1.js`.
- `/contact` — redirects to `/about` in the compiled router.

`assets/index-DgX0vfvg.css` contains the public site styling. The home shell also contains navigation, project index, clock/location HUD, pointer/keyboard interactions, and route transitions. `assets/about-Ch_2PEua.js` and `assets/open-cGAbFpT_.js` are shared lazy-loaded chunks.

### Original 3D experience and protected assets

`assets/Scene-DuX0sTx-.js` is the 3D scene runtime. It owns the WebGL/WebGPU renderer setup, scene objects, reveal/camera timelines, animation and render hooks. `models/atrium/` contains the Atrium GLB, vegetation GLBs, point data, textures, and baked lightmaps (36 files in the audited directory). `media/` contains four project-slot directories with their showcase media. `fonts/` contains the original display, body, and readout fonts. These scene, model, texture, media, and font assets are not CMS integration targets in Phase 1.

### Dependencies, backups, and Git

The public repo has no npm dependencies declared or installed, and no website test/build scripts. Node.js and npm are available on this machine; the public preview uses Python. The CMS has its own `package.json`, lockfile, dependencies, dev server, and test/build scripts under `cms/`.

Git history currently has the template's initial commit as `HEAD`; earlier About checkpoint tags and external timestamped backup folders were inspected. Before CMS implementation, the existing six modified public-site files were copied to the timestamped sibling backup and captured in a Git stash checkpoint/tag. The working tree edits were reapplied and preserved. Their content is not imported into or rewritten by the CMS.

## Separate CMS architecture

`cms/` is an independent React + TypeScript + Vite application. Its web dev server uses `127.0.0.1:4180`; its Express API uses `127.0.0.1:4181`; Vite proxies only the CMS app's `/api` requests to that API. The public site retains its `python serve.py` command and default port 8779. No root HTML, public scene code, assets, or public-site server configuration depends on the CMS.

The React app has a login route and an authentication-gated `/admin` shell. The sidebar prepares routes for Overview, Pages, Visual Builder, Projects, Experience, Skills, Media Library, Navigation, SEO, Global Settings, Versions, and Publishing. Unimplemented modules render explicit “Coming in a later phase” states; there are no pretend edit or publish actions.

### Auth and session boundary

The `AuthProvider` interface and Supabase Auth adapter are server-side. The browser sends sign-in credentials to the CMS API; no Supabase service-role key or admin credential is part of the frontend bundle. The API checks `admin_users.is_active` using the signed-in user's Supabase access token before issuing a random opaque session ID in an `HttpOnly`, `SameSite=Strict` cookie scoped to `/api`; mutating auth endpoints validate the configured request origin. Public registration is absent. A single active administrator is enforced in the migration and must be provisioned manually.

The configured Supabase project is available to the server through the ignored local `cms/.env`. The service-role secret was rotated and the user confirmed the replacement is configured. The browser bundle does not contain Supabase credentials. The durable server-side `SessionStore` adapter is selected when the server URL and service-role key are configured; production additionally requires HTTPS so cookies use the `Secure` attribute. Credentials/session data are not persisted in the browser.

### Database, storage, publishing, and delivery

The Supabase/PostgreSQL migrations under `cms/supabase/migrations/` define admin users, pages, versions, sections, components, media assets, projects, experience, skills, navigation menus, settings, publish events, and builder data. The configured project has all 15 CMS tables and the Phase 1–3 objects; RLS is enabled on each. Migration history was reconciled to the verified live schema. The `is_active_admin()` predicate is owned by `postgres`, is `SECURITY DEFINER` with an empty search path, and is executable only by `authenticated` among API roles. No Auth users or allowlist entries currently exist, and the Auth public-registration setting has not yet been verified. Consequently administrator login/provisioning remains pending.

`cms/src/services/contracts.ts` separates content storage, media storage, publication, and public delivery behind interfaces. These interfaces have no concrete production adapters yet. The CMS does not publish to or modify the existing public site in Phase 1.

### Environment and hosting

Copy `cms/.env.example` to `cms/.env` and configure `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `CMS_ORIGIN`, and optionally `CMS_API_PORT`. `.env` files are git-ignored. The Supabase anon key remains server environment configuration; no service-role key is used. Hosting can be selected later, independently for the CMS UI and API. Production also needs HTTPS, a persistent session-store adapter, a dedicated Supabase project, and a separately selected media storage and publishing adapter.

## Phase 1 boundaries (historical foundation scope)

The initial foundation stage established an isolated application, private login flow, protected API route, schema migration, integration interfaces, and setup documentation. Phase 2 adds the management modules described below. Visual page building, publishing, live database configuration, and public portfolio integration remain out of scope.

## Phase 2 implementation status

Phase 2 adds authenticated content-list, create, update and delete endpoints for pages, projects, experience, skills, navigation menus, global settings and media metadata. All data requests use the signed-in admin's Supabase access token, leaving content RLS enforcement active. The database migration includes page description/SEO fields, project category/technology/URL fields, experience employment type, skill proficiency, and a transaction-safe `save_page_draft` RPC that creates a draft page and its version snapshot atomically. Pages autosave with a 700 ms debounce, serialized requests, an explicit save action, and version-history display. Page writes are forced to draft; no publish endpoint exists.

The private `cms-media` bucket and authenticated active-admin storage policy support JPEG, PNG, WebP and GIF uploads up to 5 MB. The API checks MIME type and file signatures, stores metadata, provides signed previews, and removes storage objects when an asset is deleted. The durable session adapter stores only a hash of the opaque cookie ID and session tokens in `cms_sessions`; it requires the server-only `SUPABASE_SERVICE_ROLE_KEY`, which is never imported into browser code. Production refuses startup without this key. Development remains available with an in-memory session store.

The schema and UI remain isolated under `cms/`. Live schema and function permissions have been inspected, but Auth provisioning, live sign-in, storage upload, publication, and public-content delivery have not been end-to-end verified. The website's root public files are not part of the CMS backend; existing portfolio edits are preserved unchanged.
