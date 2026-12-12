# 03 — Complete Component Audit (Phase 2)

Every component in `src/components/` is audited below with exact file paths, props, state, dependencies, rendering conditions, and classification.  
*Note: Visual runtime rendering is `[BLOCKED]` due to unavailable Chrome DevTools; code/static behavior is `[VERIFIED]` / `[OBSERVED]`.*

---

## 1. Core Layout & Navigation Components

### `LoadingExperience` — `src/components/LoadingExperience.tsx`
- **Classification:** **PARTIALLY WORKING** `[OBSERVED]`
- **Responsibility:** Fullscreen preloader with wipe-left `clipPath` exit animation.
- **Parent / Children:** `Home` (`page.tsx`) → `framer-motion` divs.
- **Props:** `{ onComplete: () => void; onStartFadeOut?: () => void }`.
- **State & Store:** Local `phase` (`"visible" | "wiping" | "done"`); reads `useAtmosphereStore.getState().isIntroVideoReady`.
- **Logic & Conditions:** Sets `document.body.style.overflow = "hidden"`; polls every 50ms until `elapsed >= 2500` OR `(videoReady && elapsed >= 1800)`.
- **Issues:**
  1. In default `coverMode === "editorial"`, `VideoCover` is not mounted so `isIntroVideoReady` stays `false`, forcing full 2500ms wait.
  2. Displays `"AVI"` and `"A STORY IN TWELVE CHAPTERS"` (`lines 87, 103`), whereas `chapters.ts` has 11 chapters and `implementation_plan.md` Phase 6 requested `"AVISHIKTA"`.
  3. `startWipe()` closes over initial `phase` (`useEffect` has `[]` deps with `eslint-disable`), relying on `clearInterval` to avoid duplicate calls.
  4. `onStartFadeOut` triggers simultaneously with wipe start rather than 200ms before wipe end (`implementation_plan.md` Phase 2B).

### `IssueCoverScene` — `src/components/IssueCoverScene.tsx`
- **Classification:** **BROKEN / PARTIALLY WORKING** `[OBSERVED]`
- **Responsibility:** Chapter 00 Cover (`video` mode or 9-layer `editorial` composition).
- **Parent / Children:** `Home` → `VideoCover`, `EditableText`, `next/image`.
- **Stores:** `useAtmosphereStore` (`coverMode`, `setActiveSection`), `useContentStore` (`draft`), `useMediaStore` (`assets`, `fetchAssets`, `getCoverLayers`).
- **Issues:**
  1. **Broken draft bindings (`lines 36-38`):** Reads `draft?.cover?.heroImage`, `bgImage`, `ghostImage`, none of which exist in `cover.json` or `draft.json` (which use `primary`, `secondary`, `tertiary`).
  2. **Ignored setting (`CoverEditor` vs `IssueCoverScene`):** `ghostSettings.scale` is edited in `CoverEditor` & `EffectsEditor`, but `IssueCoverScene` never applies `ghostSettings.scale` to the ghost image (`lines 92-102`).
  3. **Default mode mismatch:** Comment on line 62 calls Video Cover `(default)`, but `useAtmosphereStore` initializes `coverMode: 'editorial'`.
  4. **Typography (`lines 118-144`):** `AVISHIKTA` uses centered full-width gradient (`zIndex: 4` behind portrait `zIndex: 6`), not the `implementation_plan.md` Phase 1 target (`opacity: 0.17`, `w-[78vw]`, `top: 52%`).
  5. **CTA (`line 206`):** Uses `animate-pulse` on `w-px` divider (flagged in `implementation_plan.md` for sub-pixel edge flicker).

### `VideoCover` — `src/components/cover/VideoCover.tsx`
- **Classification:** **WORKING** `[OBSERVED]` (visual playback `[UNVERIFIED]`)
- **Responsibility:** Plays `/videos/Main intro.mp4` once per session (`hasSeenIntro` via `sessionStorage`), crossfades (`800ms`) to `/videos/Loop.mp4`, reveals "Enter Story" CTA.
- **Issues:** Both `<video>` tags set `preload="auto"` (`lines 114, 139`), queueing 25.86 MB of video on initial load when switched to video mode; uses `animate-pulse` on CTA line (`line 172`).

### `ScrollProgressNav` — `src/components/ScrollProgressNav.tsx`
- **Classification:** **PARTIALLY WORKING** `[OBSERVED]`
- **Responsibility:** Fixed bottom-center pill (`< xl`) and fixed left vertical TOC (`xl+`), tracking scroll position via `IntersectionObserver`.
- **Issues:**
  1. `allChapters` combines `"cover"` + `chapters` (12 items), **omitting `#epilogue` and `#credits`**.
  2. Active indicator bar (`line 76-78`) conditionally mounts/unmounts `{isActive && <div .../>}` instead of animating opacity/scaleY (`implementation_plan.md` Phase 6).
  3. `activeIndex` uses `findIndex(...) + 1`; if `activeId` isn't found, shows `00 / 12`.

### `SectionObserver` — `src/components/SectionObserver.tsx`
- **Classification:** **MISCONFIGURED / BROKEN ON TALL SECTIONS** `[VERIFIED]`
- **Responsibility:** Wraps each `<section>` and updates `useAtmosphereStore.activeSection` on `inView`.
- **Issues:** Uses `useInView({ threshold: 0.3 })` (`line 14`). Any section taller than `3.33x` the viewport height (e.g., `#beautiful-chaos`, `#friends`, `#moments`, `#her-world`) can **never** occupy 30% of its own height in the viewport, so `inView` never triggers `setActiveSection`, freezing atmospheric effect transitions.

### `SmoothScrollProvider` — `src/components/SmoothScrollProvider.tsx`
- **Classification:** **PARTIALLY WORKING (MEMORY/LOOP LEAK)** `[VERIFIED]`
- **Responsibility:** Instantiates Lenis smooth scrolling in `layout.tsx`.
- **Issues:** `requestAnimationFrame(raf)` (`lines 22-27`) never stores or cancels the RAF handle in cleanup (`return () => { lenis.destroy(); }`), leaking the RAF loop on unmount. Also duplicates CSS `html { scroll-behavior: smooth }` (`globals.css:75` and `layout.tsx:38`).

### `LetterSection` — `src/components/LetterSection.tsx`
- **Classification:** **PARTIALLY WORKING / HARDCODED** `[OBSERVED]`
- **Responsibility:** Chapter 11 ("A Letter") opener + 10-paragraph letter + signature.
- **Issues:** Contains hardcoded `CHAPTER_PLACEHOLDER` (`"This chapter remains unfinished..."`, `lines 25, 47-58`) and hardcoded `LETTER_PARAGRAPHS` (`lines 12-23`), ignoring `src/data/letter.ts` and CMS `useContentStore`. Lacks the portrait image and warm paper column planned in `implementation_plan.md` Phase 5.

### `ClosingCredits` — `src/components/ClosingCredits.tsx`
- **Classification:** **WORKING** `[OBSERVED]`
- **Responsibility:** Full-screen closing credits using `siteConfig`. No CMS connection.

---

## 2. Story Block Components (`src/components/blocks/`)

| Component | Responsibility | Data Source | Classification | Issues / Notes |
|---|---|---|---|---|
| `ChapterOpener.tsx` | Chapter number, `h2`, italic subtitle | Props | **WORKING** `[OBSERVED]` | None; good responsive scale. |
| `ChapterTransition.tsx` | Animated `120px` gold divider line | None | **WORKING** `[OBSERVED]` | None. |
| `StoryText.tsx` | Centered editorial prose block | `children` | **WORKING** `[OBSERVED]` | Uses `py-16 md:py-32`; may create excessive vertical whitespace inside `MemoryCardBlock`/`MomentsTimeline`. |
| `QuoteBlock.tsx` | Centered quote + optional author | Props | **WORKING** `[OBSERVED]` | Wraps `quote` in `&quot;{quote}&quot;`, which renders literal quotes even on multi-paragraph `epilogue` (`quotes.ts:5`). |
| `HeroImage.tsx` | Orientation-aware hero image or video | Props (`src`, `orientation`) | **WORKING** `[OBSERVED]` | Defaults `orientation = "portrait"`. `Dreams` section in `page.tsx:203` omits `orientation` prop, defaulting to portrait even if `seventeen[0]` changes. |
| `FullBleed.tsx` | `h-screen` full-bleed image/video | Props (`src`) | **WORKING** `[OBSERVED]` | Always uses `object-top` (`line 36`), regardless of orientation; lacks `priority` control. |
| `SplitImage.tsx` | 2-col split (`md:grid-cols-2`) | `leftImage`, `rightImage` | **WORKING** `[OBSERVED]` | Hardcodes `object-top`; no `orientation` awareness. |
| `PolaroidFrame.tsx` | `1:1` ivory polaroid with rotation & caption | Props | **WORKING** `[OBSERVED]` | Sets both Framer `rotate` and `style={{ rotate: ... }}` (`line 50`); hardcodes `object-center` (ignores portrait `center top`). |
| `EditorialGallery.tsx` | 4-mode gallery (`magazine`, `masonry`, `polaroid`, `filmstrip`) | `images` prop + `draft.layout.galleryPreset` | **PARTIALLY WORKING** `[OBSERVED]` | 1) Ignores per-section `layout.presets`; 2) `polaroid` rotation goes up to `±7°` (vs `±4°` plan) and has no `maxVisible` expand; 3) `images` with `1x1` bug render as `aspect-square` in magazine/filmstrip. |
| `CharacterTraits.tsx` | Chapter 03 Traits + images + quotes + memory card | `useContentStore` (fallback static) + `useManifest` | **PARTIALLY WORKING** `[VERIFIED]` | 1) `linkedMemories` matches `mem.relatedTraits.includes(trait.id)` (`"trait_001"`), while `draft.json` has `relatedTraits: ["playful"]` → never matches; 2) Traits 4–6 have `images: []`; 3) `previewMode` toggle works for traits. |
| `MemoryCardBlock.tsx` | Framed card with image, grain, metadata, quote | Props from `CharacterTraits` | **UNWIRED (AT RUNTIME)** `[VERIFIED]` | Component code is complete, but due to `trait_001` vs `"playful"` ID mismatch in `draft.json`, it never renders. |
| `FamilyGrid.tsx` | Chapter 05 hero + 2/3-col grid | `useManifest` (`manifest.family.images`) | **MISCONFIGURED (BY MANIFEST)** `[VERIFIED]` | Renders `4/7` family photos in `aspect-square` with `center center` because `manifest.json` misclassified them as `1x1` `square`. |
| `FriendsWall.tsx` | Chapter 06 clustered Polaroids + "More Memories" | `useManifest` (`manifest.friends.images`) | **PARTIALLY WORKING** `[OBSERVED]` | `INITIAL_VISIBLE = 12` and `friends` has 12 images, so "More Memories" button is unreachable with current assets. Uses `alt={img.filename}` (raw filenames). |
| `MomentsTimeline.tsx` | Chapter 07 vertical timeline + `EditorialGallery` | `useContentStore` + `useManifest` | **PARTIALLY WORKING** `[OBSERVED]` | Auto-fills empty `moment.images` from `manifest.moments.images` sequentially. On mobile, `left-8` timeline line + `pl-16` works, but `new Date(m.date)` can shift day by timezone. |
| `PeopleCards.tsx` | Bridge section (Family / Friends / Admires) | `useManifest` (`family`, `friends`, `thePeopleSheRoves`) | **PARTIALLY WORKING** `[OBSERVED]` | Depends on typo key `manifest.thePeopleSheRoves`. Completely static copy; not CMS-editable. |

---

## 3. Atmospheric Effect Components (`src/components/effects/`)

| Component | Responsibility | Classification | Critical Issues |
|---|---|---|---|
| `GlobalAtmosphere.tsx` | Conditional mount of effects by `coverMode` & `activeSection` | **WORKING** `[OBSERVED]` | Video cover mounts `FireflySystem(maxCount=6)` + `CursorAura`. |
| `ButterflySystem.tsx` | SVG butterflies on Cover (`cover-sit`, `cover-cross`, `cover-land`) & scroll sections | **PARTIALLY WORKING** `[OBSERVED]` | Uses `eslint-disable` for `setMounted(true)` & `setButterflies` in `useEffect`; ignores `prefers-reduced-motion` in JS animation loops; Cover butterflies mount for `editorial` mode even if video isn't desired. |
| `FireflySystem.tsx` | Canvas particle system (pulses, drifts up) | **BROKEN UNDER CONFIG** `[VERIFIED]` | Pool fixed at `maxPossible = 40` (`line 96`). If `draft.effects.fireflies > 40` (slider max is `100`, and `dreams` multiplies by `2` → up to `200`!), `fireflies[i].update()` throws `TypeError` crash (`line 112`). Also `if (activeSection === 'family') return;` (`line 17`) leaves stale canvas pixels uncleared if returning early before `clearRect` (though `useEffect` cleanup/re-run doesn't clear canvas). |
| `DustSystem.tsx` | Canvas ambient dust motes | **BROKEN UNDER CONFIG** `[VERIFIED]` | Pool fixed at `maxParticles = 150` (`line 65`), while `EffectsEditor` slider allows `0–200` (`EffectsEditor.tsx:139`) → `particles[i].update()` crashes with `TypeError` when `dustParticles > 150`. |
| `FogLayer.tsx` | 2 large blurred animated blobs (`ivory` & `gold`) | **WORKING** `[OBSERVED]` | Large `blur-[120px]` / `blur-[140px]` layers over `80vw`/`90vw` can be GPU-expensive on mobile. |
| `CursorAura.tsx` | Desktop golden radial blur following cursor via RAF | **WORKING** `[OBSERVED]` | Correctly skips touch devices and cancels RAF on unmount. |

---

## 4. Story Studio / CMS Components (`src/components/editor/`)

| Component | Classification | Detailed Findings |
|---|---|---|
| `EditorProvider.tsx` | **WORKING** `[OBSERVED]` | Calls `fetchContent()` on every mount; handles `Ctrl+Shift+E`, `Ctrl+K`, `V`, `?edit=true`. |
| `EditorFAB.tsx` | **WORKING** `[OBSERVED]` | Fixed bottom-right toggle button (`z-[85]`, 2s entrance delay). |
| `EditorModeIndicator.tsx` | **WORKING** `[OBSERVED]` | Top-center status pill (`Editor Mode · Draft Active`). |
| `StoryStudio.tsx` | **PARTIALLY WORKING** `[OBSERVED]` | Drawer UI works, but upload banner (`line 84`) directs users to `Media` tab which has **no upload feature**. `Viewing: draft/published` toggle updates `previewMode`, which only affects `CharacterTraits`, `MomentsTimeline`, and `EditorialGallery` (partially). |
| `CoverEditor.tsx` | **PARTIALLY WORKING** `[OBSERVED]` | Switches `coverMode` (ephemeral, not persisted) and edits `heroSettings`/`ghostSettings` in `draft`. `ghostSettings.scale` slider (`lines 118-124`) has zero effect on `IssueCoverScene`. |
| `EffectsEditor.tsx` | **PARTIALLY WORKING** `[OBSERVED]` | Allows `fireflies` up to `100` (crashes >40, or >20 in Dreams) and `dustParticles` up to `200` (crashes >150). Duplicates Ghost Opacity/Blur/Scale controls from `CoverEditor`. |
| `LayoutEditor.tsx` | **PARTIALLY WORKING** `[OBSERVED]` | Only sets `draft.layout.galleryPreset`. Unused import `ImageIcon` (`line 2`). |
| `MediaLibrary.tsx` | **PARTIALLY WORKING / BUGGY** `[VERIFIED]` | No upload UI. Serves `/api/media` where 105 images 404 locally and 212 fail on Linux. "Assign To…" writes `${slot.id}.src`, which only maps to `cover.primary/secondary/tertiary.src` (ignored by `IssueCoverScene`). `usedUrls` misses `manifest.json` URLs, marking active site photos as "unused". |
| `PublishTab.tsx` | **BROKEN (SNAPSHOTS) / LOCAL-ONLY (PUBLISH)** `[VERIFIED]` | `fetchSnapshots()` checks `data.snapshots` instead of `data.data`, and expects `string[]` instead of `{id, filename, createdAt, size}[]`. Triggers `react-hooks/set-state-in-effect` ESLint error (`line 23`). `handlePublish()` ignores errors and shows "Changes Published Successfully" even if `publishContent()` caught a `500` error! |
| `EditableText.tsx` | **PARTIALLY WORKING** `[OBSERVED]` | Only wired to 4 cover fields. Uses `innerText` via `contentEditable`. Has 2 `@typescript-eslint/no-explicit-any` errors and unused `useEffect` import. |
| `EditableFrame.tsx` | **UNUSED (DEAD CODE)** `[VERIFIED]` | Never imported anywhere. Contains upload, replace, crop, lock, duplicate, delete, and `blueprintMetadata` logic. |
| `CropModal.tsx` | **UNUSED (DEAD CODE)** `[VERIFIED]` | Only imported by `EditableFrame.tsx`. Furthermore, `onSave(focalPoint, croppedAreaPixels)` in `EditableFrame:219` discards `croppedAreaPixels` completely! |
| `BlueprintOverlay.tsx` | **BROKEN / STALE** `[VERIFIED]` | Reads `draft.cover.primary` and `draft.galleries` (always `{}`), failing to reflect actual `manifest.json` galleries or `heroImage`. |
| `CommandPalette.tsx` | **PLACEHOLDER / INCOMPLETE** `[OBSERVED]` | Static 2-item command list ("Go to Images", "Go to Effects Tuner"); `<!-- Add dynamic search results later -->` comment on line 51. |
