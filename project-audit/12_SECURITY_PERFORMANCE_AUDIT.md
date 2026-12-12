# 12 — Security & Performance Audit (Phase 10)

---

## 1. Security Assessment (`[VERIFIED]` via code inspection)

### 1.1 Critical / High Security Findings

1. **Unauthenticated CMS Write/Delete Endpoints (`SEC-01`, Critical) `[VERIFIED]`:**
   - `POST /api/content`, `POST /api/upload`, `POST /api/snapshots`, `POST /api/snapshots/[id]`, and `DELETE /api/snapshots/[id]` have **zero authentication, session check, CSRF token, or secret guard**.
   - Any anonymous internet user (where writable) can overwrite site content (`draft.json`), upload arbitrary images/videos, or delete/restore snapshots.
   - Note: While `?edit=true` / FAB are client-side, security must be enforced server-side.
2. **Path Traversal in Snapshot Route (`SEC-02`, High) `[VERIFIED]`:**
   - `src/app/api/snapshots/[id]/route.ts:15,42`:
     ```ts
     const { id } = await params;
     const snapshotFile = path.join(SNAPSHOTS_DIR, `${id}.json`);
     ```
   - `id` is never validated against `/^[a-zA-Z0-9_-]+$/` or checked with `path.resolve(...)` prefix containment. URL-encoded `..%2F` sequences allow reading/overwriting `draft.json` with another `.json` file (e.g., `../manifest`) or deleting `../draft.json`, `../cover.json`, `../manifest.json`!
3. **Unrestricted File Upload Size & Extension-Only Validation (`SEC-03`, High) `[VERIFIED]`:**
   - `src/app/api/upload/route.ts:25-36` (currently orphaned, but exposed as a live Next.js route!):
     - No `file.size` limit — `await file.arrayBuffer()` buffers arbitrarily large payloads in RAM (denial-of-service / Lambda OOM).
     - Checks only `path.extname(file.name)` — does not verify magic bytes or Content-Type.
4. **No Schema Validation on `POST /api/content` (`SEC-04`, Medium) `[VERIFIED]`:**
   - Writes arbitrary JSON directly to `public/content/draft.json` without Zod/schema validation or payload size caps.
5. **Public Exposure of Draft & Snapshot Files (`SEC-05`, Medium) `[VERIFIED]`:**
   - Storing CMS files under `public/content/` (`draft.json`, `snapshots/*`) exposes internal draft history and metadata publicly at `/content/draft.json` via static CDN.
6. **Hardcoded Local Machine Paths in Migration Script (`SEC-06`, Low) `[VERIFIED]`:**
   - `migrate-assets.mjs:24-26` contains `D:\PERSONAL\For the web\...` local filesystem paths; `generate-placeholders.mjs:5` contains `C:/Users/prime/.gemini/...`.
7. **Dependency Vulnerability Audit (`[BLOCKED]`):**
   - `npm audit --json` hung without completing within timeout and was cancelled (`task-132`). Dependency CVE status is therefore **`[UNVERIFIED]` / `[BLOCKED]`**.

### 1.2 Positive Security Observations
- No `dangerouslySetInnerHTML`, `eval()`, or `new Function()` usage found in `src/`. `[VERIFIED]`
- No `.env` secrets or API keys committed in `src/`. `[VERIFIED]`
- `EditableText` uses React text rendering and `innerText` (mitigating HTML injection on render). `[VERIFIED]`

---

## 2. Performance Assessment

### 2.1 Verified Asset & Code Performance Bottlenecks (`[VERIFIED]`)

1. **Massive Unoptimized Asset Footprint (`445.47 MB` in `public/`):**
   - `public/images/` is **419.21 MB** across 340 files, including raw `6528×4896` (32 MP) JPEGs up to **8.99 MB** per image and a **7.44 MB** PNG in `public/images/cover/` (`3344×1882`).
   - Next.js Image Optimizer (`/_next/image`) must fetch, decode, and resize 8–9 MB JPEGs on-demand on serverless Lambdas — risking cold-start timeouts and memory pressure on Netlify.
   - `public/videos/` adds **25.86 MB** (`Main intro.mp4` 15.75 MB + `Loop.mp4` 10.11 MB), and `VideoCover.tsx` sets `preload="auto"` on **both** `<video>` tags simultaneously.
   - `public/` also retains **10.46 MB** of completely unused placeholder WebPs (`01-cover`..`12-epilogue`) and **56 duplicate image hash groups**.
2. **Whole-Page `"use client"` Entry (`src/app/page.tsx`) `[VERIFIED]`:**
   - Renders the entire 14-section application and Framer Motion tree as a single Client Component, delaying SSR HTML and increasing initial JS hydration work.
3. **Unconditional CMS Fetch for Public Viewers (`EditorProvider.tsx:24`) `[VERIFIED]`:**
   - Every public reader triggers `GET /api/content?t=<timestamp>` on page boot, even though Editor Mode is off.
4. **Heavy `JSON.parse(JSON.stringify(...))` on Slider Input (`useContentStore.ts:115,134,145`) `[VERIFIED]`:**
   - Every drag tick on a range `<input>` in `CoverEditor` / `EffectsEditor` deep-clones the full `draft` object twice and pushes to a 100-item history array.
5. **Canvas Particle Re-Instantiation & `shadowBlur` (`FireflySystem.tsx`, `DustSystem.tsx`) `[VERIFIED]`:**
   - Rebuilds particle pools on every `activeSection` change; `FireflySystem` uses two `ctx.shadowBlur` draws per particle per frame.
6. **Large Blur Layers (`FogLayer.tsx:27,42`) `[OBSERVED]`:**
   - Full-viewport animated `blur-[120px]` / `blur-[140px]` elements.
7. **Lenis RAF Loop Not Cancelled (`SmoothScrollProvider.tsx:22-31`) `[VERIFIED]`:**
   - Leaks RAF loop if provider ever unmounts.
8. **Bundle Size & Runtime FPS / LCP / CLS:** Actual Lighthouse/Core Web Vitals and initial JS bundle metrics are **`[UNVERIFIED]` / `[BLOCKED]`** without `next build` and live Chrome profiling.
