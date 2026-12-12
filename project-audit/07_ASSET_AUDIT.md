# 07 — Complete Asset Audit (Phase 4)

All counts, sizes, hashes, and dimensions below are **`[VERIFIED]`** via Node.js inspection scripts against `public/`.

---

## 1. Asset Ecosystem Overview

- **Total files in `public/`:** `368` files (`467,108,098` bytes ≈ **445.47 MB**).
  - `public/images/`: `340` files (`439,576,475` bytes ≈ **419.21 MB**).
  - `public/videos/`: `2` files (`27,120,657` bytes ≈ **25.86 MB**).
  - `public/content/`: `21` files (`407,652` bytes ≈ **398 KB**).
  - Root `public/*.svg`: `5` boilerplate Next.js SVGs (`file.svg`, `globe.svg`, `next.svg`, `vercel.svg`, `window.svg`).
  - `public/uploads/misc/`: Empty directory (`0` files).

---

## 2. Image Directory Inventory & Usage Status

| Directory | File Count | Total Size | Origin Script | Used by `manifest.json`? | Used by Site / CMS? |
|---|---|---|---|---|---|
| `01-cover`..`12-epilogue` (12 dirs) | **85** | ~10.46 MB | `generate-placeholders.mjs` | **No** (0) | Legacy refs in `cover.json`, `draft.json` variants, `chapters.ts` (`folder` field unused) |
| `her/` | **125** | 185.59 MB | `migrate-assets.mjs` | **Yes** (`whoIsAvishikta`, showing `8`) | `Prologue` (first 3 portraits), `Who Is Avishikta` |
| `her-aesthetic/` | **9** | 1.14 MB | `migrate-assets.mjs` | **No** | **UNUSED** on site (only in stale `media-manifest.json` as `who-is-avishikta`) |
| `beautiful-chaos/` | **8** | 6.87 MB | `migrate-assets.mjs` | **Yes** (`8`) | `CharacterTraits` (6 images in `draft.json` + manifest) |
| `her-world/` | **28** | 50.04 MB | `migrate-assets.mjs` | **Yes** (showing `10`) | `Her World` |
| `family/` | **7** | 32.67 MB | `migrate-assets.mjs` | **Yes** (`7`) | `PeopleCards`, `FamilyGrid` |
| `friends/` | **12** | 6.14 MB | `migrate-assets.mjs` | **Yes** (`12`) | `PeopleCards`, `FriendsWall` |
| `moments/` | **38** | 91.58 MB | `migrate-assets.mjs` | **Yes** (showing `25`) | `MomentsTimeline` |
| `people-she-loves/` | **10** | 2.51 MB | `migrate-assets.mjs` | **Yes** (`10`, under `thePeopleSheRoves`) | `PeopleCards` ("Her Mirrors") |
| `seventeen/` | **4** | 0.58 MB | `migrate-assets.mjs` | **Yes** (`4`) | `Dreams` (reuses `[0]`) & `Seventeen` |
| `cover/` | **14** | 31.60 MB | `migrate-assets.mjs` | **No** | `IssueCoverScene` (`avi-transparent.png`, `avi-bg.png`, `draft.json` primary/secondary) |
| `letter/` | **0** | 0 MB | `migrate-assets.mjs` | **No** | Empty directory |

---

## 3. Critical Asset Integrity Findings

### 3.1 `manifest.json` Dimension & Orientation Corruption (`53 / 232` Images) `[VERIFIED]`
`scripts/generate-manifest.mjs:64` reads only the first `8192` bytes (`8 KB`) of each image before calling `imageSize(headerBuf)`.
- High-resolution camera/edited JPEGs have EXIF/ICC/XMP headers exceeding 8 KB.
- `imageSize()` fails on **53 out of 232 images (22.8%)** and silently falls back to `{ width: 1, height: 1 }` → `orientation: "square"`.
- Full-file verification proves all 53 are valid, readable images (e.g., `4000x2252` landscape, `3072x5504` portrait, `6528x4896` landscape, `4896x6528` portrait).
- **Direct visual impact on rendered sections (`showing` slices):**
  - `family`: **4 of 7** images have wrong orientation (`square` instead of portrait/landscape) → cropped to `aspect-square` with `center center`.
  - `whoIsAvishikta`: **2 of 8** showing images misclassified (`square`).
  - `herWorld`: **2 of 10** showing images misclassified (`square`).
  - `moments`: **2 of 25** showing images misclassified (`square`).

### 3.2 `media-manifest.json` Broken & Case-Mismatched URLs (`212 / 353` Entries) `[VERIFIED]`
Cross-checking all `353` unique URLs in `public/content/media-manifest.json` against disk:
- **141** exact case matches.
- **107** case-mismatches (e.g., `/images/her/img-20240727-wa0050.jpg` in manifest vs `/images/her/IMG-20240727-WA0050.jpg` on disk). These resolve on Windows NTFS locally, **but return HTTP 404 on Linux/Netlify CDN**.
- **105** files are **completely missing on disk** (all `/images/her/...` files removed/reorganized after `2026-06-10`).
- **201** files on disk are absent from `media-manifest.json` (85 placeholder webps, 114 `her/` uppercase files, 2 `cover/` files).

### 3.3 Duplicate Files (`56` Duplicate Groups) `[VERIFIED]`
MD5 hashing of all `340` files in `public/images/` found only **`271` unique hashes** (**56 duplicate groups**, ~69 redundant files):
- `cover/AVI BG.png` === `cover/avi-bg.png` === `cover/6b637fd6-...png` === `01-cover/cover-01.webp` (4 identical copies!).
- `cover/AVI TRANSPARENT.png` === `cover/avi-transparent.png`.
- Real photos duplicated across `her/`, `beautiful-chaos/`, `moments/`, `friends/`, e.g., `img_20260122_200905.jpg` (`8.29 MB` × 2 copies).
- Generated placeholder duplicates across `02-prologue`..`12-epilogue`.

### 3.4 Corrupt Extension & Oversized Assets `[VERIFIED]`
- `public/images/cover/a_powerful_highcontrast_blackandwhite_sideprofile_delpmaspu.png` is actually a **JPEG** (`imageSize` reports `type: "jpg"`, `2752x1536`) saved with a `.png` extension.
- **Unoptimized multi-megabyte originals:** Top single images reach **8.99 MB** (`IMG_20260123_153030.jpg`), **8.66 MB**, **8.29 MB**, **7.95 MB**, and `cover/6b637fd6-...-topaz-gigapixel-2x-scale.png` is **7.44 MB** (`3344x1882`).

### 3.5 Placeholder & Incorrect Image Assignments `[VERIFIED]`
- **85 placeholder WebPs** (`01-cover` through `12-epilogue`) remain in the repo (`10.46 MB`), still referenced in `cover.json`, `draft.json` (`variants`, `tertiary.src`), and `chapters.ts` (`folder`).
- **Prologue & Dreams reuse other chapters' photos:** `page.tsx:52-55` uses `whoIsAvishikta.portraits[0..2]` for Prologue (same pool as Chapter 02), and `page.tsx:203` uses `seventeen[0]` for Dreams (same image immediately repeated as `FullBleed` in Chapter 09 `Seventeen` at `page.tsx:215`).

---

## 4. Video, Font & Icon Assets

- **Videos (`public/videos/`):**
  - `Main intro.mp4` (`15.75 MB`) and `Loop.mp4` (`10.11 MB`) exist on disk `[VERIFIED]`.
  - Browser codec/mobile playback compatibility (`H.264/AAC`, `playsInline` autoplay): **`[BLOCKED]`** (no live browser).
  - Note: Both videos are excluded from `manifest.json` and only mounted when `coverMode === "video"` (not the current default `'editorial'`).
- **Fonts (`src/app/layout.tsx`):**
  - `Inter` (`400`, `500`), `Playfair_Display` (`600`, `700`), `Cormorant_Garamond` (`400`, `500`, `600`, `normal`/`italic`) loaded via `next/font/google`.
- **Icons & SVGs:**
  - UI icons via `lucide-react`.
  - Custom butterfly SVG inline in `ButterflySystem.tsx:8-16`.
  - Inline SVG fractalNoise data URIs in `globals.css:97` and `MemoryCardBlock.tsx:63`.
  - 5 unused Create-Next-App SVGs in `public/*.svg`.
