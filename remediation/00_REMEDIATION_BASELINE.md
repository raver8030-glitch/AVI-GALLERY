# 00 — Remediation Baseline (Phase 0)

**Baseline Established:** 2026-12-12  
**Project:** Avi Gallery — *The Seventeen Edition*  
**Authoritative Audit Baseline:** [docs/project-audit/00_EXECUTIVE_SUMMARY.md](../project-audit/00_EXECUTIVE_SUMMARY.md)

---

## 1. Git & Working Tree State

| Item | Value |
|---|---|
| **Branch** | `master` (only branch; no tags, no stashes, no configured remotes) |
| **HEAD Commit** | `26ab3773ed3bc9fdd3abfc5cd03c53c4950b285a` (`fix(manifest): remove failing API route and fetch static JSON directly`, `2026-06-17 23:17:47 +0530`) |
| **Previous Commits** | `1a636b8` (standalone + strip `public/`), `9ecbadf` (`netlify.toml` + `serverExternalPackages`), `482c1e6` (`sharp` → `image-size`), `ef2ee25` (Initial commit) |
| **Modified Tracked Files** | None (`0` modified tracked files) |
| **Untracked Files** | 1. `docs/project-audit/*` (20 audit documents)<br>2. `public/content/draft.json` (286 lines — preserved in-place and backed up to `docs/remediation/baseline-draft.json`) |
| **Existing Backups** | `public/content/snapshots/2026-06-04T07-21-32-131Z/` (9 JSON files: `chapters.json`, `cover.json`, `effects.json`, `galleries.json`, `layout.json`, `memories.json`, `moments.json`, `quotes.json`, `traits.json`) |

---

## 2. Baseline Verification Snapshot

| Check | Status | Details |
|---|---|---|
| **TypeScript (`npx tsc --noEmit`)** | **FAIL (`exit 2`)** | `.next/types/validator.ts(71,39): error TS2307: Cannot find module '../../src/app/api/manifest/route.js'` (stale `.next` cache). Isolated `src/` check with `tsc --strict` passes (`exit 0`). |
| **ESLint (`npm run lint`)** | **FAIL (`exit 1`)** | 15 problems (**5 errors**, **10 warnings**): `api/media/route.ts:132`, `EditableText.tsx:34,67`, `PublishTab.tsx:23`, `useContentStore.ts:35`, plus `.trunk/` scan warnings. |
| **Production Build (`npm run build`)** | **UNVERIFIED** | Not run during audit to avoid mutating `public/content/manifest.json` before Phase 0 preservation. |
| **Automated Tests** | **NONE (0)** | No test runner (`vitest`/`jest`/`playwright`) installed; 0 test files. |
| **Live Browser QA (`chrome_devtools`)** | **BLOCKED** | Chrome remote debugging unavailable (`DevToolsActivePort` ENOENT). |

---

## 3. Repository & Asset Footprint Baseline

- **`public/` total:** `368` files (`467,108,098` bytes ≈ `445.47 MB`)
  - `public/images/`: `340` files (`419.21 MB`) across 22 subdirectories (12 placeholder dirs `01-cover`..`12-epilogue` + 10 migrated real dirs; `letter/` empty).
  - `public/videos/`: `2` files (`25.86 MB` — `Main intro.mp4`, `Loop.mp4`).
  - `public/content/`: `21` files (`manifest.json` 232 images with **53 corrupted `1x1` dimensions**; `media-manifest.json` 353 URLs with **105 missing** and **107 case-mismatched**).
- **`src/` total:** `63` TypeScript/TSX files + `globals.css` + `favicon.ico` + empty `src/sections/`, `src/hooks/.gitkeep`, `src/providers/.gitkeep`.

---

## 4. Known Deployment Limitations

- `netlify.toml` deploys `.next` via `@netlify/plugin-nextjs` with `output: "standalone"` and `postbuild` (`scripts/strip-standalone-public.mjs`) removing `.next/standalone/public`.
- Because `public/` is stripped from the Lambda bundle and serverless functions are read-only, `/api/media`, `/api/content`, `/api/upload`, `/api/snapshots`, and `/api/snapshots/[id]` fail or degrade in Netlify production (see `DEC-001` in [04_DECISION_REGISTER.md](./04_DECISION_REGISTER.md)).

---

## 5. Preserved Untracked Content (`public/content/draft.json`)

Key live draft state preserved before any modifications:
- `cover.primary.src`: `/images/cover/574f30bf-63fc-4172-a20f-2a8c69e67cca.png`
- `cover.secondary.src`: `/images/cover/1c985037-f051-4207-8ce9-7ecd3c2805ba.png`
- `cover.ghostSettings`: `{ opacity: 5, blur: 7, scale: 97, x: 30, y: 50 }`
- `layout.galleryPreset`: `"filmstrip"`
- `effects`: `{ butterflies: 4, fireflies: 20, fogOpacity: 15, dustParticles: 13 }`
- `traits`: 7 traits (`trait_001`..`trait_007`), with images on `001, 002, 003, 007`.
- `memories.memory-01`: `relatedTraits: ["playful"]` (mismatch with `"trait_001"`).
