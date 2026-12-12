# 19 — Recommended Remediation Roadmap

Prioritized, dependency-ordered plan to bring **Avi Gallery — The Seventeen Edition** to production-grade reliability.

---

## Phase 1: Critical Fixes & Build/Static Stabilization (Immediate — P0)

**Goal:** Eliminate runtime crashes, broken images, corrupted orientations, and failing lint/type gates.

1. **Fix `scripts/generate-manifest.mjs` Dimension Parsing (`BUG-001`, `BUG-028`):**
   - Replace `Buffer.alloc(8192)` header read with `imageSizeFromFile` (from `image-size/fromFile`) or full-buffer read (`generate-manifest.mjs` runs at build time only, never in Lambda).
   - Fix typo `thePeopleSheRoves` → `thePeopleSheLoves` across `scripts/generate-manifest.mjs`, `src/hooks/useManifest.ts`, and `src/components/blocks/PeopleCards.tsx`.
   - Re-run `npm run manifest` and assert `0` images with `width <= 1`.
2. **Fix Canvas Particle Out-of-Bounds Crashes & `family` Clear (`BUG-006`, `BUG-007`, `BUG-020`):**
   - In `FireflySystem.tsx` and `DustSystem.tsx`, clamp `intCount` to `particles.length` (or dynamically expand/shrink the pool via `useRef` without resetting particles on section change).
   - Call `ctx.clearRect(0, 0, canvas.width, canvas.height)` before returning early on `activeSection === 'family'`.
3. **Fix `SectionObserver` Threshold on Tall Sections (`BUG-013`):**
   - Change `SectionObserver.tsx:14` from `{ threshold: 0.3 }` to `{ rootMargin: "-40% 0px -40% 0px", threshold: 0 }` so tall sections (`#beautiful-chaos`, `#friends`, `#moments`) trigger `activeSection` reliably.
4. **Fix TypeScript & ESLint Gates (`BUG-010`, `BUG-011`):**
   - Clean stale `.next/types` (`npx next typegen && npx tsc --noEmit`).
   - Fix the 5 ESLint errors (`api/media/route.ts:132`, `EditableText.tsx:34,67`, `PublishTab.tsx:23`, `useContentStore.ts:35`), clean unused imports, and add `.trunk/**` to `eslint.config.mjs` `globalIgnores`.
5. **Fix `SmoothScrollProvider` RAF Cleanup (`BUG-021`) & `MomentsTimeline` Timezone Date Bug (`BUG-023`):**
   - Store and cancel `requestAnimationFrame` ID in `SmoothScrollProvider` cleanup; remove redundant CSS `scroll-behavior: smooth`.
   - Format `MomentsTimeline` dates using UTC or explicit `YYYY-MM-DD` parsing to prevent off-by-one-day timezone shifts.

---

## Phase 2: Asset Integrity, Deduplication & Performance (High — P1)

**Goal:** Eliminate 212 broken/case-mismatched Media Library URLs and reduce the 445 MB `public/` footprint.

1. **Fix `media-manifest.json` & `/api/media` (`BUG-003`):**
   - Delete stale `media-manifest.json` entries (105 missing files) and normalize filenames/URLs to exact disk case (fixing 107 case mismatches).
   - Move Media Library manifest generation into `scripts/generate-manifest.mjs` (prebuild static JSON `/content/media-manifest.json`) and have `useMediaStore` fetch `/content/media-manifest.json` directly (eliminating Netlify Lambda `fs` reads in `/api/media`).
2. **Prune Unused & Duplicate Assets (`DEBT-002`):**
   - Remove the 85 unused placeholder WebPs (`public/images/01-cover`..`12-epilogue`) and 5 default Next.js SVGs (`public/*.svg`) after updating `cover.json`, `draft.json`, and `chapters.ts` to reference real assets.
   - Deduplicate the 56 identical image groups across `her/`, `cover/`, `moments/`, `beautiful-chaos/`.
   - Fix misnamed `.png` JPEG (`cover/a_powerful_...png`) and resize/compress 8–9 MB camera originals (target `<= 2048px` WebP/JPEG at ~200–500 KB each) and optimize `Main intro.mp4` / `Loop.mp4` (`preload="metadata"` for loop until needed).

---

## Phase 3: CMS Architecture, Security & Persistence (High — P1/P2)

**Goal:** Decide whether Story Studio is **local-dev-only** or a **live production CMS**, and fix all broken CMS wiring.

1. **Security Hardening (`BUG-008`, `BUG-009`, `DEBT-013`):**
   - **Immediate:** Sanitize `[id]` in `src/app/api/snapshots/[id]/route.ts` (`/^[a-zA-Z0-9_-]+$/` + `path.resolve` prefix check).
   - Enforce authentication (e.g., signed session / admin token) and Zod payload validation on all `POST`/`DELETE` endpoints, plus file size (`<= 15 MB`) and magic-byte validation on `/api/upload`.
   - Move `draft.json` and `snapshots/` out of `public/` if CMS runs in production so drafts aren't publicly downloadable.
2. **Production Persistence Decision (`BUG-002`, `BUG-017`):**
   - *Option A (Production CMS):* Replace local `fs` reads/writes with a database (e.g., Supabase / Turso / Neon) + object storage (Cloudinary / S3 / Netlify Blobs), separating `draft` vs `published` states.
   - *Option B (Static Production + Local Studio):* Disable/hide `EditorFAB` and mutating APIs when `NODE_ENV === "production"` on Netlify, and commit `draft.json` / content JSONs directly via git after local Story Studio edits.
3. **Repair Broken Story Studio Wiring (`BUG-004`, `BUG-005`, `BUG-012`, `BUG-014`, `BUG-015`, `BUG-016`, `BUG-018`, `BUG-019`, `BUG-024`–`BUG-027`):**
   - Unify `cover` schema (`IssueCoverScene` ↔ `MediaLibrary` ↔ `draft.json`) and apply `ghostSettings.scale` + persist `coverMode`.
   - Fix `PublishTab` error handling (don't fake success on 500!) and snapshot envelope parsing (`data.data`), plus add a "Create Snapshot" button.
   - Either wire `EditableFrame` + `CropModal` (persisting `croppedAreaPixels` / `focalPoint`) + `MediaLibrary` upload UI (`POST /api/upload`), **or** cleanly remove dead `EditableFrame`/`CropModal`/`@dnd-kit/*` if inline-frame editing is out of scope.
   - Fix `draft.json` `memory-01.relatedTraits: ["trait_001"]` so `MemoryCardBlock` renders.
   - Make `StoryStudio` responsive on `<400px` mobile (`w-[calc(100vw-2rem)] sm:w-96`) and resolve `BlueprintOverlay` vs `ScrollProgressNav` z-index overlap.

---

## Phase 4: Editorial Polish, Accessibility & Testing (P2/P3)

1. **Execute Unfinished `implementation_plan.md` Items (`BUG-022`, `DEBT-006`, `DEBT-012`):**
   - Resolve `LetterSection` (`CHAPTER_PLACEHOLDER` removal, add dedicated portrait image & paper reading layout), `SeventeenFilmstrip` (or curate 17 entries), dedicated `Prologue` & `Dreams` photography, `LoadingExperience` wordmark/chapter count alignment, `globals.css` `256px` overflow grain fix + `animate-breathe`, and `ScrollProgressNav` indicator transition + `epilogue` link.
2. **Accessibility & Motion (`DEBT-006`):**
   - Convert `"Enter Story"` `<div>`s to `<button>`, replace raw filename `alt` attributes, add `<MotionConfig reducedMotion="user">` and `matchMedia` checks in Canvas systems.
3. **Automated Test Suite (`DEBT-003`):**
   - Add Vitest unit tests (`generate-manifest`, `orientation`, `useContentStore`, API route validation & path traversal) and Playwright E2E smoke tests covering section scroll, TOC navigation, Cover Video/Editorial toggle, and Story Studio save/reload.
4. **Live Browser Verification (Unblock `chrome_devtools`):**
   - Launch Chrome with remote debugging enabled and verify Desktop (`1440×900`) and Mobile (`390×844`) layouts, video autoplay/crossfade, zero console/network errors, and Lighthouse performance.
