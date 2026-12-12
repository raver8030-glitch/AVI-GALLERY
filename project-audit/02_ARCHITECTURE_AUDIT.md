# 02 — Architecture Audit (Phase 1)

## 1. Intended vs. Actual Architecture

Inspection of `implementation_plan.md`, `migrate-data.ts`, `migrate-assets.mjs`, `scripts/generate-manifest.mjs`, and `src/` reveals that the application underwent **three overlapping architectural iterations** without retiring prior abstractions:

1. **Iteration 1 — JSON-Driven CMS (`migrate-data.ts` + split JSONs + `EditableFrame`/`CropModal`):** Content, galleries (`galleries.json`), cover slots (`cover.json`), layouts, and effects were designed to be stored in `public/content/*.json`, edited via `EditableFrame`/`EditableText`/`StoryStudio`, and published via `/api/content`.
2. **Iteration 2 — Media Manifest Migration (`migrate-assets.mjs` + `media-manifest.json` + `/api/media`):** Personal images were copied into `public/images/<chapter>/` and indexed into `public/content/media-manifest.json` for `useMediaStore` and `MediaLibrary`.
3. **Iteration 3 — Static Build-Time Manifest (`scripts/generate-manifest.mjs` + `useManifest.ts`):** Because Netlify serverless functions hit a 500 MB bundle limit (and failed reading `public/` after `strip-standalone-public.mjs`), image discovery was moved to a build-time script (`prebuild`) generating `public/content/manifest.json`, fetched statically by `useManifest.ts`.

**Resulting Reality:** The public site now renders images predominantly from **static `manifest.json`** (`useManifest`) and **hardcoded TS data** (`chapters.ts`, `quotes.ts`, `LetterSection.tsx`), while Story Studio still reads/writes **`draft.json`**, **`media-manifest.json`**, and **local filesystem APIs** — creating widespread structural disconnects.

```mermaid
flowchart TD
    subgraph BuildTime ["Build Time (prebuild / postbuild)"]
        GM["scripts/generate-manifest.mjs"] -->|scans 8 dirs, 8KB header read| MJ["public/content/manifest.json (232 imgs, 53 broken dims)"]
        NB["next build (standalone)"] --> SSP["scripts/strip-standalone-public.mjs"]
        SSP -->|deletes .next/standalone/public| CDN["Netlify Static CDN (public/*)"]
    end

    subgraph PublicSite ["Public Reader (Client)"]
        PAGE["src/app/page.tsx"] --> UM["useManifest() -> fetch /content/manifest.json"]
        PAGE --> STATIC["Hardcoded: chapters.ts, quotes.ts, LetterSection.tsx"]
        PAGE --> ATMOS["useAtmosphereStore + GlobalAtmosphere"]
        PAGE --> CMS_READ["useContentStore (draft) -> Cover, Traits, Moments, Effects, GalleryPreset"]
    end

    subgraph StoryStudio ["Story Studio CMS (Client -> Next.js API)"]
        EP["EditorProvider -> GET /api/content"] --> CS["useContentStore (draft.json)"]
        ML["MediaLibrary -> GET /api/media"] --> MM["media-manifest.json (212/353 broken/case-mismatch)"]
        PT["PublishTab -> POST /api/content"] -->|writes local FS| DJ["public/content/draft.json (FAILS on Netlify RO FS)"]
        PT -->|GET /api/snapshots (wrong key)| SN["public/content/snapshots/*.json"]
        EF["EditableFrame + CropModal"] -.->|ORPHANED / UNUSED| UP["POST /api/upload (ORPHANED)"]
    end
```

---

## 2. Architectural Findings

### 2.1 Multiple Sources of Truth (`[VERIFIED]`)
- **Images:** Three incompatible registries exist simultaneously:
  1. `public/content/manifest.json` (used by `useManifest()` for gallery sections).
  2. `public/content/media-manifest.json` (used by `/api/media` → `useMediaStore` → `MediaLibrary` and `IssueCoverScene` fallback).
  3. `public/content/draft.json` / `cover.json` / `traits.json` / `moments.json` (used by `useContentStore`).
  4. Unused `public/content/dimensions-cache.json` (444 entries, unreferenced) and `src/data/chapters.ts` (`folder` paths pointing to `/images/02-prologue`..`11-letter`).
- **Text & Chapters:**
  - `src/app/page.tsx` and `ScrollProgressNav.tsx` import static `chapters` (`src/data/chapters.ts`) and `quotes` (`src/data/quotes.ts`), completely ignoring `draft.chapters` and `draft.quotes` fetched from `/api/content`.
  - `LetterSection.tsx` hardcodes `LETTER_PARAGRAPHS` and `CHAPTER_PLACEHOLDER`, ignoring `src/data/letter.ts` (dead code).
- **Layout Presets:**
  - `draft.json` stores `layout.presets` (`prologue`, `family`, `friends`, `dreams`) AND `layout.galleryPreset` (`"filmstrip"`). `LayoutEditor` only updates `galleryPreset`, `EditorialGallery` only reads `galleryPreset`, and `FamilyGrid`/`FriendsWall` ignore both.

### 2.2 Server vs. Client Boundary (`[VERIFIED]`)
- `src/app/layout.tsx` is a Server Component, but wraps the entire tree in two `"use client"` providers (`SmoothScrollProvider` and `EditorProvider`).
- `src/app/page.tsx` is entirely `"use client"`, meaning zero SSR HTML for story sections if JS is slow/disabled, and the entire bundle (including `framer-motion` and section logic) hydrates on the client.
- `EditorProvider` unconditionally calls `fetchContent()` (`GET /api/content`) on **every public visitor page load** (`src/components/editor/EditorProvider.tsx:24`), even when Editor Mode is inactive.

### 2.3 Serverless Deployment Contradiction (`[VERIFIED]`)
- `next.config.ts` uses `output: "standalone"` with `scripts/strip-standalone-public.mjs` deleting `.next/standalone/public` so Netlify's Lambda stays under 50 MB (commit `1a636b8`).
- Commit `26ab377` deleted `/api/manifest` because Netlify Lambdas cannot read `public/content/manifest.json` from the stripped bundle.
- **Architectural contradiction:** `/api/content`, `/api/media`, `/api/upload`, `/api/snapshots`, and `/api/snapshots/[id]` STILL read/write `path.join(process.cwd(), "public", ...)` on the server! On Netlify, `process.cwd()` inside the Lambda has NO `public/` directory (stripped) and a read-only filesystem. Thus **every CMS API route fails or degrades in production**.

### 2.4 Circular Dependencies & Coupling (`[OBSERVED]`)
- **No circular module imports detected** across `src/`.
- **Tight coupling:**
  - `Page` (`src/app/page.tsx`) directly depends on `useManifest`, static `chapters`/`quotes`, and `SectionObserver` IDs that must match `useAtmosphereStore`'s `SectionId` union and `chapters.ts` IDs.
  - `CharacterTraits` and `MomentsTimeline` merge data from two independent async hooks (`useManifest` + `useContentStore`) plus `useEditorStore` (`previewMode`).
  - `useAtmosphereStore` defaults `coverMode: "editorial"`, while `LoadingExperience` waits on `isIntroVideoReady` (only dispatched by `VideoCover` in `"video"` mode), coupling the preloader timeout to cover mode.

### 2.5 Unnecessary Complexity & Redundant Logic (`[VERIFIED]`)
- `getOrientation()` is duplicated identically in `src/lib/orientation.ts:16-20` and `scripts/generate-manifest.mjs:55-59`.
- Film grain noise SVG data URI is duplicated in `src/app/globals.css:97` (`body::after`) and `src/components/blocks/MemoryCardBlock.tsx:63`.
- `"Enter Story"` CTA markup + `animate-pulse` vertical bar is duplicated in `IssueCoverScene.tsx:202-207` and `VideoCover.tsx:165-173`.
- `@dnd-kit/core`, `@dnd-kit/sortable`, and `@dnd-kit/utilities` are installed in `package.json` with zero drag-and-drop architecture implemented.
