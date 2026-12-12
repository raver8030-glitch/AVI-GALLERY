# 04 — Architectural & Product Decision Register

Decisions requiring explicit architectural selection or user sign-off are documented here with trade-offs before implementation.

---

## DEC-001: Story Studio Persistence Strategy on Serverless Deployment (Netlify)

- **Status:** **PENDING USER DECISION** (blocks Phase 4 serverless persistence migration; independent local-API & UI repairs can proceed safely).
- **Context:** `netlify.toml` deploys `.next` (`output: "standalone"`) using `@netlify/plugin-nextjs`, and `scripts/strip-standalone-public.mjs` strips `public/` from the server function. Serverless functions have a read-only filesystem. Currently, `/api/content`, `/api/upload`, `/api/snapshots`, and `/api/snapshots/[id]` read/write `public/` on local disk.

### Option A — Local-Only Story Studio + Static Production Deployment *(Recommended for personal collector's edition)*
- **How it works:** Keep Story Studio editing local (`npm run dev` on author's machine), writing JSON/assets directly to the Git working tree, then commit & deploy static builds to Netlify. In production (`NODE_ENV === "production"` / Netlify), disable mutating CMS API routes (return `403`/`501` or require local/dev guard) and hide `EditorFAB` unless explicitly enabled, serving all content & manifests as static CDN JSON.
- **Complexity:** Low — requires zero external services or credentials.
- **Cost:** \$0/month (Netlify free/static CDN only).
- **Security:** Highest — zero public write attack surface in production; no auth/DB credentials to leak.
- **Data Persistence:** 100% durable in Git history; zero runtime data loss.
- **Deployment Compatibility:** Native fit with `strip-standalone-public.mjs` and Netlify CDN.
- **Maintenance / Scalability:** Zero database ops; limited to single-author local editing (cannot edit live from a mobile browser without redeploying).

### Option B — Production CMS with External Database & Object Storage
- **How it works:** Migrate `draft`/`published`/`snapshots` to an external database (e.g., Supabase Postgres, Turso, or Neon) and media uploads to object storage (e.g., Cloudinary, S3, or Netlify Blobs), plus add real authentication (e.g., password/JWT/NextAuth) on `/api/*`.
- **Complexity:** High — requires provisioning external services, configuring env vars (`DATABASE_URL`, storage keys, auth secret), writing DB schema/migrations, and refactoring 5 API routes + `useManifest`/`useContentStore` SSR/ISR caching.
- **Cost:** Free tier initially, potential recurring billing/maintenance if hosted long-term.
- **Security:** Requires strict server-side auth, session cookies, signed upload URLs, and rate limiting.
- **Data Persistence:** Live edits persist in production from any device.
- **Deployment Compatibility:** Works on Netlify Lambdas once `fs` writes are removed.
- **Maintenance / Scalability:** Higher operational overhead (key rotation, DB uptime, storage quotas).

---

## DEC-002: `EditableFrame` & `CropModal` Integration vs. Removal
- **Status:** **PROPOSED FOR EVALUATION IN PHASE 4**
- **Context:** `EditableFrame.tsx` (227 lines) and `CropModal.tsx` (147 lines, using `react-easy-crop`) are completely unused. Meanwhile `manifest.json` drives gallery sections dynamically (`useManifest`), whereas `EditableFrame` assumes static slot IDs in `draft.json`.
- **Options:**
  1. Integrate focal-point/crop metadata overrides keyed by asset URL/slot ID into `draft.json` and wire `EditableFrame` to Cover & Hero/Gallery slots.
  2. Wire focal-point editing directly inside CoverEditor/MediaLibrary if `manifest`-driven galleries remain auto-laid-out, and remove dead `EditableFrame`/`@dnd-kit` if not needed.
- **Note:** Deferred to Phase 4 after Phase 1–3 stabilization.
