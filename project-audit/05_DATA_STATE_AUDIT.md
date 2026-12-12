# 05 — Data & State Management Audit

## 1. State Stores Inventory (`src/store/`)

### 1.1 `useContentStore` (`src/store/useContentStore.ts`) `[VERIFIED]`
- **Purpose:** Holds `content` (server state), `draft` (mutable working state), 100-snapshot `history` stack (`historyIndex`), `isDirty`, `isSaving`, `isLoading`.
- **Actions:** `fetchContent()`, `publishContent()`, `updateDraft(module, data)`, `updateDraftDeep(path, value)`, `undo()`, `redo()`.
- **Findings:**
  1. **No error propagation in `publishContent()` (`lines 76-99`):** Catches fetch/500 errors and only logs `console.error(error)` + sets `isSaving: false`. Callers (`PublishTab.tsx:28`) cannot detect failure and always display `"Changes Published Successfully"`.
  2. **No distinction between Draft and Published on server (`lines 56, 82`):** `fetchContent()` calls `GET /api/content`, which reads `draft.json`, and initializes **both** `content` and `draft` to the exact same object. `publishContent()` writes `draft.json`. Thus `Viewing: draft / published` only compares pre-save session memory.
  3. **Deep-clone performance (`lines 64, 115, 134, 145`):** Uses `JSON.parse(JSON.stringify(...))` on every single slider `onChange` tick (`CoverEditor`, `EffectsEditor`), cloning the entire `ContentState` up to 100 times in memory.
  4. **TypeScript `any` (`line 35`):** `updateDraftDeep: (path: string, value: any) => void` triggers `@typescript-eslint/no-explicit-any`.

### 1.2 `useEditorStore` (`src/store/useEditorStore.ts`) `[VERIFIED]`
- **Purpose:** UI state for Story Studio (`isEditorMode`, `activeTab`, `blueprintOverlay`, `blueprintMetadata`, `commandPaletteOpen`, `previewMode`, `targetReplaceSlot`).
- **Persistence:** `zustand/middleware` `persist` (`story-studio-editor-storage`), partializing ONLY `activeTab` (`lines 51-53`).
- **Findings:** `blueprintMetadata` and `targetReplaceSlot` are set/read, but `blueprintMetadata` is only consumed by dead `EditableFrame.tsx`, and `targetReplaceSlot` can only be set by dead `EditableFrame.tsx` (so `MediaLibrary`'s replace-slot mode can never be triggered!).

### 1.3 `useAtmosphereStore` (`src/store/useAtmosphereStore.ts`) `[VERIFIED]`
- **Purpose:** `activeSection`, `isIntroVideoReady`, `coverMode` (default `'editorial'`), `hasSeenIntro` (`sessionStorage` key `avi-has-seen-intro`).
- **Findings:**
  1. `coverMode` defaults to `'editorial'`, contradicting `IssueCoverScene.tsx:62` (`MODE B: VIDEO COVER (default)`).
  2. `coverMode` is NOT persisted in `draft.json` or `localStorage`, so toggling Video vs Editorial in `CoverEditor` reverts on page reload.
  3. `readSessionIntro()` runs at module evaluation time (`line 52`), safely guarded by `typeof window === 'undefined'`, but during SSR `hasSeenIntro` is `false`, while on client hydration in a repeat tab it initializes to `true` — potential hydration mismatch if `VideoCover` were mounted as default!

### 1.4 `useMediaStore` (`src/store/useMediaStore.ts`) `[VERIFIED]`
- **Purpose:** Fetches `/api/media`, caches `assets[]`, provides `getCoverLayers()`, `getByRole()`, `getBySection()`.
- **Findings:**
  1. `filter` and `selectedIds` (`lines 34-35, 77-85`) are **never consumed by any component** (`MediaLibrary` keeps its own local `sectionFilter` & `searchQuery` state).
  2. `getCoverLayers()` (`lines 91-103`) searches `a.role === 'ghost'`, which never exists in `media-manifest.json` (`COVER_ROLES` in `migrate-assets.mjs` only has `'hero-portrait'` and `'cover-background'`), and checks `role === 'heroPortrait'` / `'coverBackground'` (camelCase) while `/api/media/route.ts:121` documents kebab-case `?role=hero-portrait`.
  3. Line 81 ternary expression without assignment triggers ESLint `@typescript-eslint/no-unused-expressions`.

---

## 2. Client Hook: `useManifest` (`src/hooks/useManifest.ts`) `[VERIFIED]`
- Fetches `/content/manifest.json` with a 30s module-level cache (`CACHE_TTL_MS = 30_000`).
- Backfills `portraits`, `landscapes`, `squares` if absent.
- **Defect:** Interface & fallback define `thePeopleSheRoves` (`lines 42, 70`), matching the typo in `scripts/generate-manifest.mjs:143`.

---

## 3. Data & Persistence Schema Mismatches (`public/content/` & `src/data/`)

| Data Domain | Source A (Static / Build) | Source B (`public/content/`) | Consumer Reality |
|---|---|---|---|
| **Cover Images** | `IssueCoverScene` fallbacks (`/images/cover/avi-transparent.png`, `avi-bg.png`) | `cover.json` & `draft.json` have `primary`, `secondary`, `tertiary` | `IssueCoverScene` reads `draft.cover.{heroImage, bgImage, ghostImage}` (`undefined`!) → **SCHEMA MISMATCH** `[VERIFIED]` |
| **Galleries** | `public/content/manifest.json` (232 images) | `draft.galleries: {}` (`api/content` hardcodes empty `{}`) | `BlueprintOverlay` & `MediaLibrary` look at `draft` → **DISCONNECTED** `[VERIFIED]` |
| **Traits & Memories** | `CharacterTraits.tsx` `buildStaticTraits()` (`trait_001`..`trait_007`) | `draft.json` has `traits` (`trait_001`..`trait_007`) & `memories.memory-01.relatedTraits: ["playful"]` | `CharacterTraits` matches `mem.relatedTraits.includes(trait.id)`. `"playful" !== "trait_001"` → **BROKEN RELATION** `[VERIFIED]` |
| **Moments** | `MomentsTimeline.tsx` `buildStaticMoments()` (5 entries) | `draft.json` has 5 moments with `images: []` | `MomentsTimeline` auto-fills empty `images: []` from `manifest.moments.images`, shifting `moment_005` away from `seventeen` images `[VERIFIED]` |
| **Chapters & Quotes** | `src/data/chapters.ts`, `src/data/quotes.ts` | `draft.json` has `chapters` & `quotes` | App ignores `draft.chapters` and `draft.quotes` completely `[VERIFIED]` |
| **Letter** | `LetterSection.tsx` hardcoded arrays; `src/data/letter.ts` unused | None in `draft.json` | Not CMS-managed at all `[VERIFIED]` |
| **Layout Presets** | Default `"magazine"` | `draft.json` has `layout.presets` (`prologue`, `family`, `friends`, `dreams`) + `layout.galleryPreset: "filmstrip"` | `EditorialGallery` uses `galleryPreset` only; `layout.presets` is dead data `[VERIFIED]` |
| **Snapshots** | — | `public/content/snapshots/2026-06-04T07-21-32-131Z/` (legacy folder of split JSONs) | `/api/snapshots` expects `snapshots/*.json` files; ignores legacy directory `[VERIFIED]` |
