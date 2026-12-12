# 13 — Complete Connection & Wiring Audit (Phase 3)

Every major user flow and architectural boundary is traced below (`[VERIFIED]` via source inspection).

---

## 1. Connection & Wiring Matrix

| Feature | Source | Destination | Expected Connection | Actual Connection | Result |
|---|---|---|---|---|---|
| **Gallery Image Loading** | `src/app/page.tsx`, blocks | `public/content/manifest.json` | Fetch valid orientation/dimension metadata per section | Fetches via `useManifest()`, **but 53/232 images have `1x1` (`square`) dimensions** (`generate-manifest.mjs:64`) | **PARTIAL / CORRUPTED** |
| **People She Loves Card 3** | `PeopleCards.tsx:46` | `manifest.json` | Reads `manifest.thePeopleSheLoves.portraits` | Both `generate-manifest.mjs:143`, `useManifest.ts:42`, `PeopleCards.tsx:46` use typo `thePeopleSheRoves` | **MISNAMED (COUPLED TYPO)** |
| **Cover Image Replacement** | `MediaLibrary.tsx:276` | `IssueCoverScene.tsx:36-38` | Assigning image updates `draft.cover` & re-renders Cover | `MediaLibrary` writes `cover.{primary,secondary,tertiary}.src`; `IssueCoverScene` reads `cover.{heroImage,bgImage,ghostImage}` | **BROKEN** |
| **Cover Ghost Scale Slider** | `CoverEditor.tsx:118`, `EffectsEditor.tsx:76` | `IssueCoverScene.tsx:92-102` | `draft.cover.ghostSettings.scale` scales ghost image | `IssueCoverScene` reads `opacity`, `blur`, `x`, `y` and **ignores `scale`** | **BROKEN** |
| **Cover Mode Default & Persistence** | `CoverEditor.tsx:38` | `useAtmosphereStore.ts:48` | Video Cover default; choice persists across reload | Store defaults `'editorial'` (contradicting `IssueCoverScene:62` comment) and never persists to `draft.json` | **BROKEN** |
| **Loading Ready Sync** | `VideoCover.tsx:50,59` | `LoadingExperience.tsx:35` | `isIntroVideoReady` ends loader early when video buffers | In default `'editorial'` mode, `VideoCover` isn't mounted → always waits max 2500ms | **DISCONNECTED** |
| **Media Library Listing** | `MediaLibrary.tsx:29` | `/api/media` → `media-manifest.json` | Lists all valid project images/videos | Serves 353 URLs: **105 missing on disk**, **107 case-mismatched**; Netlify Lambda lacks `public/` | **BROKEN** |
| **Media Library "Used" Indicator** | `MediaLibrary.tsx:44-56` | `draft` only | Marks images actually displayed on site | Only scans `draft` (which has ~6 trait URLs + 3 cover URLs), ignoring all 232 `manifest.json` images | **BROKEN** |
| **Media File Upload** | `StoryStudio.tsx:84`, `MediaLibrary.tsx` | `POST /api/upload` | Media tab uploads files to server | `MediaLibrary` has **zero upload UI**; `/api/upload` has **0 callers** | **UNWIRED / MISSING** |
| **Frame Crop & Focal Point** | `EditableFrame.tsx` | `CropModal.tsx` → `draft` | Hovering any photo opens crop/focal modal and saves | `EditableFrame` is **never imported anywhere**; `croppedAreaPixels` is discarded on `onSave` (`EditableFrame:219`) | **DEAD / UNWIRED** |
| **Frame Drag-and-Drop** | `MediaLibrary.tsx:198` (`onDragStart`) | `EditableFrame.tsx:70` (`onDrop`) | Drag image from Media Library onto any story photo | `EditableFrame` is never mounted → drag has no drop target | **BROKEN** |
| **Replace-Slot Picker** | `EditableFrame.tsx:172` | `MediaLibrary.tsx:203` | Clicking "Replace" on frame sets `targetReplaceSlot` & picks from library | `EditableFrame` never mounted → `targetReplaceSlot` is never set | **UNWIRED** |
| **Trait → Memory Card Link** | `CharacterTraits.tsx:138-140` | `draft.json` `memories.memory-01` | `memory.relatedTraits` links to `trait.id` (`trait_001`) | `draft.json:148` has `["playful"]` while trait ID is `"trait_001"` → never renders `MemoryCardBlock` | **BROKEN** |
| **Blueprint Tree Overlay** | `BlueprintOverlay.tsx:51-70` | `draft` | Shows accurate Cover & Gallery slot completion | Checks `draft.cover.primary` and `draft.galleries` (hardcoded `{}` in `/api/content`) | **BROKEN** |
| **Command Palette Search** | `CommandPalette.tsx:28-52` | `draft` / `chapters` | Searches frames, quotes, chapters | Static 2-item navigation group only (`cmdk` input filters only 2 items) | **INCOMPLETE** |
| **Publish Pipeline** | `PublishTab.tsx:26-32` | `useContentStore.publishContent` → `POST /api/content` | Saves `draft.json`, detects errors, separates draft/live | Swallows HTTP 500 errors and displays false success; fails on Netlify RO FS | **BROKEN** |
| **Draft vs. Published Toggle** | `StoryStudio.tsx:48` | `CharacterTraits`, `MomentsTimeline`, `EditorialGallery` | Toggles preview between saved `content` and working `draft` | Server returns `draft.json` for both; `EditorialGallery:60` reads `draft` first anyway | **BROKEN** |
| **Snapshot Rollback List** | `PublishTab.tsx:12-24` | `GET /api/snapshots` | Displays snapshot timestamps with Restore/Delete | `PublishTab:16` reads `data.snapshots` (API sends `data.data`) and expects `string[]` | **BROKEN** |
| **Chapter / Quote / Letter Editing** | `draft.json` (`chapters`, `quotes`) | `page.tsx`, `ScrollProgressNav`, `LetterSection` | Site reads dynamic `chapters`, `quotes`, `letter` | Components import static `src/data/chapters.ts`, `quotes.ts`, and hardcoded `LetterSection` | **DISCONNECTED** |
| **Section → Atmosphere Sync** | `SectionObserver.tsx:14` | `useAtmosphereStore.activeSection` | Updates active section as user scrolls | `threshold: 0.3` fails to trigger on sections >3.3× viewport height | **BROKEN ON TALL SECTIONS** |
| **TOC Navigation Coverage** | `ScrollProgressNav.tsx:10-13` | `page.tsx` sections | Includes all story sections including Epilogue | `chapters.ts` omits `epilogue` and `credits` | **INCOMPLETE** |
| **Effects Sliders → Canvas** | `EffectsEditor.tsx:109,139` | `FireflySystem:96`, `DustSystem:65` | Canvas renders up to slider maximum safely | Sliders allow 100/200 while pools hold 40/150 → `TypeError` crash | **BROKEN** |

---

## 2. Top Broken Connection Diagnostics (Exact Locations)

1. **Cover Image Slot Mismatch:**
   - **Location:** `src/components/IssueCoverScene.tsx:36-38` vs `src/components/editor/tabs/MediaLibrary.tsx:64,276` & `public/content/draft.json:3-56`.
   - **Root Cause:** `IssueCoverScene` expects flat string keys (`draft.cover.heroImage`), while `draft.json` and `MediaLibrary` use nested `MediaAsset` objects (`draft.cover.primary.src`).
   - **Required Fix:** Standardize cover schema (either resolve `draft.cover.primary?.src` in `IssueCoverScene` or migrate `cover.json`/`draft.json` and `MediaLibrary` slot mapping).
2. **Snapshot API Envelope Mismatch:**
   - **Location:** `src/components/editor/tabs/PublishTab.tsx:14-16,117-125` vs `src/app/api/snapshots/route.ts:22-31`.
   - **Root Cause:** API sends `{ success: true, data: SnapshotMeta[] }`; UI checks `data.snapshots` and treats elements as `string` IDs.
   - **Required Fix:** Update `PublishTab` to read `data.data`, type as `{ id: string; filename: string; createdAt: string; size: number }[]`, and add a "Create Snapshot" button calling `POST /api/snapshots`.
3. **Manifest Dimension Truncation:**
   - **Location:** `scripts/generate-manifest.mjs:64-67`.
   - **Root Cause:** `Buffer.alloc(8192)` reads only 8 KB, failing on JPEGs with large EXIF/XMP blocks.
   - **Required Fix:** Pass file path or larger buffer (e.g., `imageSizeFromFile` from `image-size/fromFile` or full file buffer at build time — since `generate-manifest.mjs` runs only at build time!).
