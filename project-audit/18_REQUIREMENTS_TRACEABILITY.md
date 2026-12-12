# 18 — Requirements Traceability Matrix (Phase 12)

Traced against `implementation_plan.md` (the only explicit specification document in the repo) and observed system architecture contracts.

---

## 1. Traceability vs. `implementation_plan.md`

| Plan Item | Requirement Summary | Actual Implementation Evidence | Status |
|---|---|---|---|
| **Phase 1: Cover Typography** | `AVISHIKTA` at `opacity: 0.17`, `w-[78vw]`, `top: 52%`, `tracking-[0.1em]`, behind portrait (`z-4` vs `z-6`) | `IssueCoverScene.tsx:108-145`: `zIndex: 4` is behind portrait (`zIndex: 6`), **but** typography is centered (`items-center`), `w-full`, full-opacity gold gradient (`letterSpacing: '-0.01em'`). | **NOT IMPLEMENTED** `[VERIFIED]` |
| **Phase 2A: Grain Border Flicker Fix** | Increase grain tile to `256px`, overflow `calc(100% + 16px)` (`margin: -8px`), translate `±1%` | `globals.css:90-100,153-164`: Still uses `inset: 0`, `background-size: 200px 200px`, and `translate` up to `±4%`. | **NOT IMPLEMENTED** `[VERIFIED]` |
| **Phase 2B: Loading → Content Sync** | `onStartFadeOut` 200ms before wipe ends; keep `2500ms` min | `LoadingExperience.tsx:21-25,36`: Fires `onStartFadeOut()` immediately when wipe starts (`elapsed >= 2500` or `videoReady && elapsed >= 1800`). | **PARTIAL** `[VERIFIED]` |
| **Phase 2B: CTA `animate-breathe`** | Replace `animate-pulse` on gold line with `scaleY` `animate-breathe` | `IssueCoverScene.tsx:206`, `VideoCover.tsx:172`, `globals.css`: Both still use `animate-pulse`; `.animate-breathe` does not exist in `globals.css`. | **NOT IMPLEMENTED** `[VERIFIED]` |
| **Phase 3: `featured / secondary / archive` Split** | Restructure `images.generated.ts` & `images.ts` with `featured`, `secondary`, `archive` pools | `images.generated.ts` and `images.ts` do not exist; replaced by `scripts/generate-manifest.mjs` (`preferred` slice + `hasMore`, no `featured/secondary/archive` curation). | **SUPERSEDED / PARTIAL** `[VERIFIED]` |
| **Phase 4a: CharacterTraits Layout** | Trait title → Hero (`80-100vw`) → 2-col supporting → description → quote (up to 3 images/trait) | `CharacterTraits.tsx:145-230`: Renders Trait title → Description (`StoryText`) → asymmetric `grid-cols-12` (up to 3 images) → Quote; traits 4–6 have 0 images. | **PARTIAL / DIVERGED** `[VERIFIED]` |
| **Phase 4b: Friends Polaroid Wall** | Rotation `±4°`, `maxVisible=15` with "See more memories" expand | `FriendsWall.tsx`: Uses `PolaroidFrame` with rotations up to `±6°`, `INITIAL_VISIBLE = 12` ("More Memories" button), while `EditorialGallery.tsx` polaroid mode still uses `±7°` and has no `maxVisible`. | **PARTIAL** `[VERIFIED]` |
| **Phase 4c: `SeventeenFilmstrip.tsx` (17 Cards)** | New `SeventeenFilmstrip.tsx` rendering 17 cards (image+quote, image-only, text-only) | `SeventeenFilmstrip.tsx` does **not exist**; `page.tsx:212-228` uses `FullBleed` + `EditorialGallery` with 4 photos. | **NOT IMPLEMENTED (0%)** `[VERIFIED]` |
| **Phase 4d: Her World Deduplication** | Remove duplicate `FullBleed` of `herWorld[0]`; `HeroImage(herWorld[0])` + `EditorialGallery(secondary)` + `QuoteBlock` | `page.tsx:152-171`: Uses `herWorld[0]` in `HeroImage`, `herWorld.slice(1,8)` in `EditorialGallery`, and `herWorld[8]` (distinct) in `FullBleed`. | **IMPLEMENTED (MODIFIED)** `[VERIFIED]` |
| **Phase 5: Letter Portrait & Paper Experience** | Full-bleed portrait at top + `max-w-[65ch]` warm `#1a1510` paper column | `LetterSection.tsx`: No portrait image (`public/images/letter/` is empty), uses `bg-midnight`, `max-w-2xl`, and still renders `CHAPTER_PLACEHOLDER` above the letter. | **NOT IMPLEMENTED** `[VERIFIED]` |
| **Phase 6: Loader Wordmark (`AVISHIKTA`)** | Change `"Avi"` (`tracking-[0.3em]`) to `"AVISHIKTA"` (`tracking-[0.08em]`) | `LoadingExperience.tsx:85-87`: Still renders `"Avi"` at `tracking-[0.3em]`. | **NOT IMPLEMENTED** `[VERIFIED]` |
| **Phase 6: ScrollProgressNav Indicator Fix** | Always mount indicator div, animate via `opacity` & `scaleY` | `ScrollProgressNav.tsx:76-78`: Still conditionally mounts `{isActive && <div .../>}`. | **NOT IMPLEMENTED** `[VERIFIED]` |

---

## 2. Implicit CMS & Deployment Contracts Traceability

| Contract | Evidence | Status |
|---|---|---|
| **Netlify Serverless Deployment (`netlify.toml`)** | `prebuild` (`generate-manifest.mjs`) + `postbuild` (`strip-standalone-public.mjs`) keep standalone bundle small, **but** `/api/media`, `/api/content`, `/api/upload`, `/api/snapshots` still rely on `public/` local FS. | **BROKEN IN PRODUCTION** `[VERIFIED]` |
| **Orientation-Aware Image Framing (`src/lib/orientation.ts`)** | `HeroImage`, `EditorialGallery`, `FamilyGrid` apply orientation rules, **but** `53/232` images in `manifest.json` are mislabeled `1x1` (`square`), breaking framing. | **PARTIAL / CORRUPTED** `[VERIFIED]` |
| **Story Studio Inline & Media Editing** | `CoverEditor`, `EffectsEditor`, `LayoutEditor`, `EditableText` (cover) work locally; `EditableFrame`, `CropModal`, Upload, Snapshots, Cover image assignment, and Content CRUD are dead/broken. | **INCOMPLETE (25.4%)** `[VERIFIED]` |
| **Zero-Error Quality Gate** | `npm run lint` fails (5 errors), `npx tsc --noEmit` fails (stale `.next/types`), 0 tests exist. | **FAILING** `[VERIFIED]` |
