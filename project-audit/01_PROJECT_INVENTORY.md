# 01 — Project Inventory (Phase 0)

All entries below are **`[VERIFIED]`** via direct filesystem traversal and file inspection.

---

## 1. Platform, Framework & Tooling

| Property | Value | Evidence |
|---|---|---|
| **Framework** | Next.js `16.2.7` (App Router, Turbopack in dev, `output: "standalone"`) | `package.json:24`, `next.config.ts:7` |
| **UI Runtime** | React `19.2.4`, React DOM `19.2.4` | `package.json:25-26` |
| **Language** | TypeScript `^5` (`strict: true`, `target: ES2017`) | `tsconfig.json:2-8` |
| **Styling** | Tailwind CSS v4 (`@tailwindcss/postcss`) + CSS custom properties | `package.json:34,40`, `src/app/globals.css:1-66` |
| **State Management** | Zustand `^5.0.14` | `package.json:30` |
| **Animation / Scroll** | Framer Motion `^12.40.0`, Lenis `^1.3.23`, `react-intersection-observer` `^10.0.3` | `package.json:20,22,28` |
| **Package Manager** | npm (`package-lock.json` present) | `package-lock.json` |
| **Deployment Target** | Netlify (`@netlify/plugin-nextjs` `^5.15.11`, `publish = ".next"`) | `netlify.toml:1-6` |
| **Linting / Quality** | ESLint `^9` (`eslint-config-next` `16.2.7`) + Trunk CLI (`1.25.0`) | `eslint.config.mjs`, `.trunk/trunk.yaml` |
| **Environment Variables** | None configured or referenced in source (`.env*` absent) | Root listing, `src/` search |

---

## 2. Root & Script File Inventory

| File | Responsibility | Dependencies | Used By | Status |
|---|---|---|---|---|
| `package.json` | Project scripts & dependency manifest | — | npm / Netlify | `[VERIFIED]` Active (unused deps present) |
| `package-lock.json` | Lockfile (262,811 bytes) | — | npm | `[VERIFIED]` Active |
| `next.config.ts` | Enables `output: "standalone"` and `serverExternalPackages: ["image-size"]` | `next` | Next.js build | `[VERIFIED]` Active |
| `tsconfig.json` | TS compiler config; excludes `node_modules`, `migrate-data.ts` | — | `tsc` | `[VERIFIED]` Active (stale `.next/types` breaks `tsc`) |
| `eslint.config.mjs` | ESLint flat config (`core-web-vitals` + `typescript`) | `eslint-config-next` | `npm run lint` | `[VERIFIED]` Active (fails to ignore `.trunk/**`) |
| `postcss.config.mjs` | Registers `@tailwindcss/postcss` | `@tailwindcss/postcss` | Next CSS pipeline | `[VERIFIED]` Active |
| `netlify.toml` | Build command `npm run build`, `@netlify/plugin-nextjs`, static cache header | `@netlify/plugin-nextjs` | Netlify CI | `[VERIFIED]` Active |
| `next-env.d.ts` | Next.js TS ambient declarations (references `.next/dev/types/routes.d.ts`) | Next.js | TypeScript | `[VERIFIED]` Generated |
| `README.md` | Default `create-next-app` boilerplate README | — | Docs | `[VERIFIED]` Unupdated boilerplate |
| `AGENTS.md` | Next.js 16 breaking-changes agent warning | — | AI agents | `[VERIFIED]` Guidance |
| `CLAUDE.md` | Points to `@AGENTS.md` | `AGENTS.md` | AI agents | `[VERIFIED]` Guidance |
| `implementation_plan.md` | Editorial & UX refactor plan ("Awaiting Approval", 6 phases) | — | Reference | `[VERIFIED]` Partially unimplemented |
| `generate-placeholders.mjs` | One-off script that generated 85 `.webp` files in `public/images/01-12` using `sharp` | `fs`, `path`, `sharp` (not in `package.json`) | Manual CLI | `[VERIFIED]` Legacy / unreferenced |
| `migrate-assets.mjs` | One-off script copying files from `D:\PERSONAL\For the web\` and writing `media-manifest.json` | `fs`, `path`, `url` | Manual CLI | `[VERIFIED]` Legacy / hardcoded local D:\ paths |
| `migrate-data.ts` | One-off script importing deleted `./src/data/memories` and `./src/data/images` | `fs`, `path`, missing modules | Excluded in `tsconfig.json` | `[VERIFIED]` Broken legacy script |
| `scripts/generate-manifest.mjs` | `prebuild` script scanning 8 `public/images/*` dirs via `image-size`, writing `public/content/manifest.json` | `fs`, `path`, `image-size` | `package.json` `prebuild` & `manifest` | `[VERIFIED]` Active (has 8 KB read bug + typo) |
| `scripts/strip-standalone-public.mjs` | `postbuild` script deleting `.next/standalone/public` to stay under Netlify ZIP limit | `fs`, `path` | `package.json` `postbuild` | `[VERIFIED]` Active |
| `.gitignore` | Standard Next.js gitignore | — | Git | `[VERIFIED]` Note: `public/content/draft.json` is untracked |
| `tsconfig.tsbuildinfo` | TypeScript incremental cache (120,547 bytes) | — | `tsc` | `[VERIFIED]` Build artifact committed/present |

---

## 3. Source Code Inventory (`src/`)

### App Router & Styles (`src/app/`)

| File | Responsibility | Dependencies | Used By | Status |
|---|---|---|---|---|
| `src/app/layout.tsx` | Root HTML, Google Fonts (`Inter`, `Playfair_Display`, `Cormorant_Garamond`), wraps app in `SmoothScrollProvider` & `EditorProvider` | `next/font/google`, `siteConfig`, providers | Next.js App Router | `[VERIFIED]` Active |
| `src/app/globals.css` | Tailwind v4 `@theme` tokens, CSS vars, film grain `body::after`, scrollbar, `prefers-reduced-motion`, orientation utility classes | `tailwindcss` | `layout.tsx` | `[VERIFIED]` Active |
| `src/app/page.tsx` | Main `"use client"` page assembling Loading, Nav, GlobalAtmosphere, Cover, 10 story chapters + Letter + Epilogue + ClosingCredits + Editor FAB/Indicator | `useManifest`, blocks, `chapters`, `quotes` | `/` route | `[VERIFIED]` Active |
| `src/app/favicon.ico` | Browser icon (25,931 bytes) | — | Next.js | `[VERIFIED]` Active |
| `src/app/api/content/route.ts` | `GET` (reads `draft.json` or assembles split JSONs) & `POST` (writes `draft.json`) | `next/server`, `fs`, `path` | `useContentStore` | `[VERIFIED]` Local-only FS |
| `src/app/api/media/route.ts` | `GET` reads `media-manifest.json` + scans `public/uploads` (falls back to `public/images` scan), filters by `type`/`section`/`role` | `next/server`, `fs`, `path` | `useMediaStore` | `[VERIFIED]` Active (1 lint error, broken manifest paths) |
| `src/app/api/snapshots/route.ts` | `GET` lists `.json` files in `public/content/snapshots/`; `POST` copies `draft.json` to timestamped snapshot | `next/server`, `fs`, `path` | `PublishTab` (broken response read) | `[VERIFIED]` Partially broken wiring |
| `src/app/api/snapshots/[id]/route.ts` | `POST` restores `[id].json` to `draft.json`; `DELETE` unlinks `[id].json` | `next/server`, `fs`, `path` | `PublishTab` | `[VERIFIED]` Unauthenticated + path traversal risk |
| `src/app/api/upload/route.ts` | `POST` accepts multipart `file`, validates ext, writes to `public/uploads/` | `next/server`, `fs`, `path` | **None** | `[VERIFIED]` Orphaned API (zero callers) |

### Core, Cover & Effects (`src/components/`)

| File | Responsibility | Dependencies | Used By | Status |
|---|---|---|---|---|
| `src/components/LoadingExperience.tsx` | Fullscreen wipe preloader polling `isIntroVideoReady` (1800ms–2500ms) | `framer-motion`, `useAtmosphereStore` | `page.tsx` | `[VERIFIED]` Active |
| `src/components/IssueCoverScene.tsx` | Dual-mode cover (`video` vs `editorial` 9-layer stack with `EditableText`) | `useAtmosphereStore`, `useContentStore`, `useMediaStore`, `VideoCover`, `EditableText` | `page.tsx` | `[VERIFIED]` Active (broken draft bindings) |
| `src/components/cover/VideoCover.tsx` | Intro-once (`sessionStorage`) → Loop crossfade video cover + CTA | `framer-motion`, `useAtmosphereStore` | `IssueCoverScene` | `[VERIFIED]` Active |
| `src/components/ScrollProgressNav.tsx` | Desktop vertical TOC + Mobile bottom pill via `IntersectionObserver` | `chapters`, `cn` | `page.tsx` | `[VERIFIED]` Active (omits Epilogue) |
| `src/components/SectionObserver.tsx` | Sets `activeSection` in `useAtmosphereStore` when section is 30% in view | `react-intersection-observer`, `useAtmosphereStore` | `page.tsx`, blocks, `LetterSection` | `[VERIFIED]` Buggy on tall sections |
| `src/components/SmoothScrollProvider.tsx` | Initializes Lenis smooth scroll | `lenis` | `layout.tsx` | `[VERIFIED]` Missing RAF cleanup |
| `src/components/LetterSection.tsx` | Chapter 11 opener (placeholder text) + 10-paragraph letter + signature | `framer-motion`, `SectionObserver` | `page.tsx` | `[VERIFIED]` Hardcoded content |
| `src/components/ClosingCredits.tsx` | Final credits screen (`siteConfig.title`, `subject`, `year`) | `framer-motion`, `siteConfig` | `page.tsx` | `[VERIFIED]` Active |
| `src/components/effects/GlobalAtmosphere.tsx` | Orchestrates atmospheric layers based on `coverMode` and `activeSection` | `useAtmosphereStore`, 5 effect components | `page.tsx` | `[VERIFIED]` Active |
| `src/components/effects/ButterflySystem.tsx` | Renders SVG butterflies (`cover` choreography + section drift) | `framer-motion`, `useAtmosphereStore`, `useContentStore` | `GlobalAtmosphere` | `[VERIFIED]` Active |
| `src/components/effects/FireflySystem.tsx` | HTML5 Canvas glowing firefly particles | `useAtmosphereStore`, `useContentStore` | `GlobalAtmosphere` | `[VERIFIED]` Array bounds crash risk |
| `src/components/effects/DustSystem.tsx` | HTML5 Canvas ambient dust particles | `useAtmosphereStore`, `useContentStore` | `GlobalAtmosphere` | `[VERIFIED]` Array bounds crash risk |
| `src/components/effects/FogLayer.tsx` | Dual blurred animated CSS/Framer fog blobs | `framer-motion`, `useAtmosphereStore`, `useContentStore` | `GlobalAtmosphere` | `[VERIFIED]` Active |
| `src/components/effects/CursorAura.tsx` | Desktop RAF-lerped golden cursor glow | — | `GlobalAtmosphere` | `[VERIFIED]` Active |

### Story Blocks (`src/components/blocks/`)

| File | Responsibility | Used By | Status |
|---|---|---|---|
| `ChapterOpener.tsx` | Renders chapter number, `h2` title, italic subtitle | `page.tsx`, `CharacterTraits`, `FamilyGrid`, `FriendsWall`, `MomentsTimeline` | `[VERIFIED]` Active |
| `ChapterTransition.tsx` | Vertical animated gold divider line | `page.tsx`, blocks, `PeopleCards` | `[VERIFIED]` Active |
| `CharacterTraits.tsx` | Chapter 03 (Beautiful Chaos): CMS/static traits + images + quotes + linked `MemoryCardBlock` | `page.tsx` | `[VERIFIED]` Active (broken memory link IDs) |
| `EditorialGallery.tsx` | Multi-layout gallery (`magazine`, `masonry`, `polaroid`, `filmstrip`) reading global `galleryPreset` | `page.tsx`, `MomentsTimeline` | `[VERIFIED]` Active |
| `FamilyGrid.tsx` | Chapter 05: Hero + 2/3-col orientation-adaptive grid | `page.tsx` | `[VERIFIED]` Impacted by 1x1 manifest bug |
| `FriendsWall.tsx` | Chapter 06: Clustered Polaroids + "More Memories" expand | `page.tsx` | `[VERIFIED]` Active |
| `FullBleed.tsx` | Full-viewport (`h-screen`) image/video block | `page.tsx` | `[VERIFIED]` Active |
| `HeroImage.tsx` | Orientation-aware hero image/video block | `page.tsx` | `[VERIFIED]` Active |
| `MemoryCardBlock.tsx` | Framed memory card with corner brackets, grain, quote | `CharacterTraits` | `[VERIFIED]` Effectively unreached (ID mismatch) |
| `MomentsTimeline.tsx` | Chapter 07: Chronological alternating timeline + manifest auto-fill | `page.tsx` | `[VERIFIED]` Active |
| `PeopleCards.tsx` | Bridge section: 3 portrait cards (`Family`, `Friends`, `The People She Admires`) | `page.tsx` | `[VERIFIED]` Uses `thePeopleSheRoves` typo |
| `PolaroidFrame.tsx` | Rotated ivory-bordered `1:1` photo frame with optional caption | `FriendsWall` | `[VERIFIED]` Active |
| `QuoteBlock.tsx` | Animated Cormorant italic blockquote + optional author | `page.tsx`, `CharacterTraits`, `FriendsWall`, `MemoryCardBlock` | `[VERIFIED]` Active |
| `SplitImage.tsx` | 2-column split portrait display | `page.tsx` | `[VERIFIED]` Active |
| `StoryText.tsx` | Centered prose container | `page.tsx`, `CharacterTraits`, `FamilyGrid`, `MemoryCardBlock`, `MomentsTimeline` | `[VERIFIED]` Active |

### Story Studio / CMS (`src/components/editor/`)

| File | Responsibility | Used By | Status |
|---|---|---|---|
| `EditorProvider.tsx` | Boots `fetchContent()`, handles `?edit=true` & keyboard shortcuts (`Ctrl+Shift+E`, `Ctrl+K`, `V`), renders Studio/Blueprint/Palette | `layout.tsx` | `[VERIFIED]` Active |
| `EditorFAB.tsx` | Bottom-right floating button to toggle Editor Mode | `page.tsx` | `[VERIFIED]` Active |
| `EditorModeIndicator.tsx` | Top-center pill showing Editor Mode & Dirty status | `page.tsx` | `[VERIFIED]` Active |
| `StoryStudio.tsx` | Right drawer with 5 tabs (`Cover`, `Media`, `Effects`, `Layout`, `Publish`) + Draft/Published toggle | `EditorProvider` | `[VERIFIED]` Active |
| `BlueprintOverlay.tsx` | Left structural tree panel (`V` shortcut) | `EditorProvider` | `[VERIFIED]` Shows broken `cover.primary` / empty `galleries` |
| `CommandPalette.tsx` | `Ctrl+K` modal with 2 static navigation commands | `EditorProvider` | `[VERIFIED]` Stub / incomplete |
| `EditableText.tsx` | Inline `contentEditable` wrapper updating `draft` via dot-path | `IssueCoverScene` | `[VERIFIED]` Active (cover only; ESLint `any` errors) |
| `EditableFrame.tsx` | Frame wrapper with upload, replace, crop, lock, duplicate, delete | **None** | `[VERIFIED]` **DEAD CODE** |
| `CropModal.tsx` | Modal using `react-easy-crop` + focal crosshair | `EditableFrame` only | `[VERIFIED]` **DEAD CODE** (transitively unused) |
| `tabs/CoverEditor.tsx` | Cover mode toggle + Hero/Ghost sliders | `StoryStudio` | `[VERIFIED]` `ghostSettings.scale` unwired |
| `tabs/MediaLibrary.tsx` | Filterable/paginated `/api/media` grid + copy URL + "Assign To…" | `StoryStudio` | `[VERIFIED]` No upload UI; 212 broken/case-mismatched URLs |
| `tabs/EffectsEditor.tsx` | Sliders for ghost + butterflies/fireflies/fog/dust | `StoryStudio` | `[VERIFIED]` Slider bounds exceed canvas arrays |
| `tabs/LayoutEditor.tsx` | Global `galleryPreset` selector | `StoryStudio` | `[VERIFIED]` Ignores per-chapter `presets` |
| `tabs/PublishTab.tsx` | Undo/Redo, Publish button, Snapshot list/restore/delete | `StoryStudio` | `[VERIFIED]` Snapshot listing broken (`data.snapshots`) |

### Config, Data, Hooks, Lib, Stores, Types

| File | Responsibility | Used By | Status |
|---|---|---|---|
| `src/config/site.ts` | Static `siteConfig` (`title`, `subject`, `editor`, `issue`, `year`, `description`) | `layout.tsx`, `IssueCoverScene`, `ClosingCredits` | `[VERIFIED]` Active |
| `src/constants/index.ts` | Site constants (`SITE_NAME` has `` encoding corruption; `EDITION` has `\'`) | **None** | `[VERIFIED]` **DEAD CODE** |
| `src/data/chapters.ts` | 11 chapter definitions (with legacy `/images/02-prologue`..`11-letter` folder paths) | `page.tsx`, `ScrollProgressNav` | `[VERIFIED]` Active (stale `folder` paths) |
| `src/data/letter.ts` | 7-line `letterContent` array | **None** | `[VERIFIED]` **DEAD CODE** |
| `src/data/quotes.ts` | 4 static quote strings | `page.tsx` | `[VERIFIED]` Active (ignores CMS `quotes.json`) |
| `src/hooks/useManifest.ts` | Fetches & caches `/content/manifest.json` (30s TTL) | `page.tsx`, `CharacterTraits`, `FamilyGrid`, `FriendsWall`, `MomentsTimeline`, `PeopleCards` | `[VERIFIED]` Active (has `thePeopleSheRoves` typo) |
| `src/lib/orientation.ts` | `Orientation` type, `getOrientation`, `SLOT_ORIENTATIONS`, `filterForSlot`, `OBJECT_POSITION`, `SLOT_ASPECT` | `useManifest`, `HeroImage`, `EditorialGallery`, `FamilyGrid`, `MomentsTimeline` (`OBJECT_POSITION`, `Orientation` only) | `[VERIFIED]` Partially unused (`filterForSlot`, `SLOT_ASPECT`, `getOrientation`, `SLOT_ORIENTATIONS` unused) |
| `src/lib/utils.ts` | `cn()` (`clsx` + `tailwind-merge`) | Multiple components | `[VERIFIED]` Active |
| `src/store/useAtmosphereStore.ts` | `activeSection`, `isIntroVideoReady`, `coverMode` (default `'editorial'`), `hasSeenIntro` (`sessionStorage`) | Cover, Effects, Observer, Loader | `[VERIFIED]` Active |
| `src/store/useContentStore.ts` | `content`, `draft`, 100-step undo/redo `history`, `fetchContent`, `publishContent`, `updateDraft`, `updateDraftDeep` | Editor, Cover, Traits, Moments, Effects, Gallery | `[VERIFIED]` Active (`any` lint error) |
| `src/store/useEditorStore.ts` | Editor mode, `activeTab` (persisted), `blueprintOverlay`, `blueprintMetadata`, `commandPaletteOpen`, `previewMode`, `targetReplaceSlot` | Editor components, Traits, Moments, Gallery | `[VERIFIED]` Active |
| `src/store/useMediaStore.ts` | Fetches `/api/media`, stores `assets`, `filter`, `selectedIds`, `getCoverLayers()` | `IssueCoverScene`, `MediaLibrary` | `[VERIFIED]` Active (1 lint warning) |
| `src/types/schema.ts` | TS interfaces (`FocalPoint`, `MediaAsset`, `CharacterTrait`, `MemoryCard`, `Moment`, `Quote`, `GraphDatabase`) | `useContentStore`, `MemoryCardBlock` | `[VERIFIED]` `GraphDatabase` unused |

---

## 4. Empty, Unexpected, or Legacy Directories

- **Empty directories (`[VERIFIED]`):**
  - `src/sections/` (0 files)
  - `src/hooks/.gitkeep` (placeholder)
  - `src/providers/.gitkeep` (placeholder)
  - `public/uploads/misc/` (0 files)
  - `public/images/letter/` (0 files)
- **Legacy / Conflicting Asset Directories (`[VERIFIED]`):**
  - `public/images/01-cover/` through `public/images/12-epilogue/` (85 `.webp` placeholder files created by `generate-placeholders.mjs`) coexist alongside the real migrated photo folders (`cover/`, `her/`, `her-aesthetic/`, `beautiful-chaos/`, `her-world/`, `family/`, `friends/`, `moments/`, `people-she-loves/`, `seventeen/`).
- **Default Create-Next-App SVGs (`[VERIFIED]`):**
  - `public/file.svg`, `public/globe.svg`, `public/next.svg`, `public/vercel.svg`, `public/window.svg` remain in `public/` completely unused.
- **Unignored Tooling Directory (`[VERIFIED]`):**
  - `.trunk/` contains temporary linter copies (`.trunk/tmp/trunk/*/generate-placeholders.mjs`) and `.trunk/configs/svgo.config.mjs` that are currently scanned by `npm run lint`.
- **Untracked Working State (`[VERIFIED]`):**
  - `public/content/draft.json` is untracked in `git status`.
