# 06 — API & Backend Audit

All 5 Next.js Route Handlers live under `src/app/api/`. All findings below are **`[VERIFIED]`** by source inspection.

---

## 1. Endpoint Inventory & Detailed Review

### 1.1 `GET / POST /api/content` (`src/app/api/content/route.ts`)
- **`GET` (`lines 71-82`):** Calls `ensureDir()` (`mkdir public/content`), then `assembleDraft()`:
  - Checks `public/content/draft.json`; if non-empty JSON, returns `{ success: true, data: parsed }`.
  - Otherwise reads 8 individual JSONs (`cover`, `traits`, `memories`, `moments`, `quotes`, `layout`, `effects`, `chapters`) and hardcodes `galleries: {}`.
- **`POST` (`lines 85-98`):** Parses JSON body (`body.draft ?? body`), writes directly to `public/content/draft.json` with `fs.writeFile`.
- **Defects:**
  1. **No authentication / authorization:** Any visitor can overwrite `draft.json`.
  2. **No input schema validation:** Arbitrary JSON payloads accepted and persisted directly to `public/content/draft.json`.
  3. **Publicly exposed `draft.json`:** Stored under `public/content/draft.json`, directly downloadable at `/content/draft.json`.
  4. **Netlify production failure:** `postbuild` strips `.next/standalone/public`, and Netlify Lambda filesystem is read-only (`EROFS` on `mkdir`/`writeFile`).

### 1.2 `GET /api/media` (`src/app/api/media/route.ts`)
- **`GET` (`lines 124-174`):**
  - Reads `public/content/media-manifest.json` (`library`, `covers`, `videos`).
  - Scans `public/uploads` recursively (`scanDir`).
  - If `media-manifest.json` fails/is empty, falls back to scanning `public/images`.
  - Supports `?type=`, `?section=`, `?role=` query params.
- **Defects:**
  1. **Stale & broken manifest (`media-manifest.json`):** Returns 353 URLs where **105 do not exist on disk** and **107 have wrong casing** on Linux.
  2. **Netlify standalone incompatibility:** Reads `process.cwd()/public/content/media-manifest.json` on the server, which is stripped by `strip-standalone-public.mjs` (same exact root cause that broke `/api/manifest` in commit `26ab377`!). Falls back to scanning missing `public/images` → returns `[]` on Netlify!
  3. **ESLint error (`line 132`):** `let manifestAssets = await loadManifest();` violates `prefer-const`.
  4. **Duplicate logic / ID inconsistency:** Uses `base64url` for scanned IDs, whereas `/api/upload` uses standard `base64` (`api/upload/route.ts:39`).

### 1.3 `GET / POST /api/snapshots` (`src/app/api/snapshots/route.ts`)
- **`GET` (`lines 13-38`):** Lists `*.json` files in `public/content/snapshots/`, returning `{ success: true, data: [{ id, filename, createdAt, size }] }`.
- **`POST` (`lines 41-67`):** Reads `draft.json` (or `"{}"`) and writes `${Date.now()}-${sanitizedLabel}.json` to `public/content/snapshots/`.
- **Defects:**
  1. **Frontend contract mismatch:** `PublishTab.tsx:16` reads `data.snapshots`, ignoring `data.data`.
  2. **`POST` never called:** No UI triggers snapshot creation.
  3. **Legacy snapshot directory ignored:** `snapshots/2026-06-04T07-21-32-131Z/` is a directory, filtered out by `f.endsWith(".json")`.
  4. **Netlify incompatibility:** Local FS write fails on serverless.

### 1.4 `POST / DELETE /api/snapshots/[id]` (`src/app/api/snapshots/[id]/route.ts`)
- **`POST` (`lines 9-33`):** Reads `snapshots/${id}.json` and overwrites `public/content/draft.json`.
- **`DELETE` (`lines 36-58`):** Unlinks `snapshots/${id}.json`.
- **Defects:**
  1. **Path traversal vulnerability (`lines 15, 42`):** `id` from dynamic route param is interpolated directly into `path.join(SNAPSHOTS_DIR, `${id}.json`)` with **zero sanitization** (URL-encoded `%2e%2e%2f` allows reading/overwriting/deleting arbitrary `.json` files relative to `public/content/snapshots/`!).
  2. **Unauthenticated destructive actions** + **Netlify FS incompatibility**.

### 1.5 `POST /api/upload` (`src/app/api/upload/route.ts`)
- **`POST` (`lines 11-48`):** Parses `formData.get("file")`, checks extension against `ALLOWED_IMAGE` / `ALLOWED_VIDEO`, writes to `public/uploads/${Date.now()}-${sanitizedName}`.
- **Defects:**
  1. **Completely orphaned:** Zero callers anywhere in `src/`.
  2. **No file size limit:** Unbounded `await file.arrayBuffer()` loads entire upload into memory (DoS / OOM risk).
  3. **Extension-only validation:** Never verifies MIME magic bytes (a `.jpg`-renamed HTML/script or corrupt binary passes).
  4. **Netlify incompatibility:** `public/uploads/` writes do not persist across serverless invocations and fail on read-only FS.

---

## 2. Deleted API Route Artifact

- **`/api/manifest`** was deleted in commit `26ab377`, yet `.next/types/validator.ts:71` still references `../../src/app/api/manifest/route.js`, causing `npx tsc --noEmit` to fail (`TS2307`).
