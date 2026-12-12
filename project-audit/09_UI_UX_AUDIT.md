# 09 — UI/UX & Responsiveness Audit (Phase 8)

> **Verification Constraint (`[BLOCKED]`):** Live browser inspection via Chrome DevTools could not execute (`DevToolsActivePort` missing). Visual rendering across Desktop (1440px), Laptop, Tablet, and Mobile (390px), real contrast, overflow, and touch behavior are therefore **`[BLOCKED]` / `[UNVERIFIED]`** at runtime. All findings below are **`[OBSERVED]`** directly from JSX, Tailwind classes, and CSS.

---

## 1. Design System Compliance (`src/app/globals.css`)

- **Palette:** Midnight `#0A0A0A`, Ivory `#F7F4EF`, Gold `#D9C6A5`, Muted `#7A7A7A` cleanly defined via Tailwind v4 `@theme`.
- **Typography:** `Inter` body, `Playfair Display` headings, `Cormorant Garamond` editorial/italic display.
- **Film Grain Overlay (`globals.css:90-100, 153-164`):**
  - `body::after` still uses `background-size: 200px 200px` with `translate` up to `±4%` inside `inset: 0`. As documented in `implementation_plan.md` Phase 2A, translating an `inset: 0` fixed pseudo-element by `±4%` exposes edge gaps/border flicker on screen edges (`[OBSERVED]`, runtime `[UNVERIFIED]`).

---

## 2. Layout, Typography & UX Defects Identified in Code

### 2.1 Cover Scene (`IssueCoverScene.tsx` & `VideoCover.tsx`)
- **Typography Dominance (`IssueCoverScene.tsx:118-144`):** `AVISHIKTA` renders at `clamp(56px, 18vw, 360px)` with full-opacity gold gradient (`zIndex: 4`) directly centered (`flex items-center`). `implementation_plan.md` Phase 1 noted this overpowers the portrait rather than sitting subtly behind (`opacity: 0.17`, `top: 52%`, `w-[78vw]`). On ultra-narrow viewports (`360px`), `18vw` = `64.8px` across 9 uppercase letters (`AVISHIKTA`) with `whitespace-nowrap` may overflow or clip horizontally (`[INFERRED]`, `[UNVERIFIED]`).
- **CTA Sub-pixel Flicker (`IssueCoverScene.tsx:206`, `VideoCover.tsx:172`):** Uses `animate-pulse` on `w-px h-12` gold vertical line.

### 2.2 Fixed Navigation & Overlay Collisions
- **Mobile Bottom Pill vs. Editor FAB (`ScrollProgressNav.tsx:47` vs `EditorFAB.tsx:23`):**
  - Mobile TOC pill: `fixed bottom-6 left-1/2 -translate-x-1/2 z-[60]`.
  - `EditorFAB`: `fixed bottom-6 right-6 z-[85]`.
  - On narrow screens (`320px–390px`), a centered pill with long chapter titles (`THE PEOPLE SHE LOVES`) can visually crowd or overlap the `right-6` `48x48px` FAB (`[INFERRED]`, `[UNVERIFIED]`).
- **Desktop TOC vs. Blueprint Overlay (`ScrollProgressNav.tsx:60` vs `BlueprintOverlay.tsx:94`):**
  - Desktop TOC sits at `fixed left-6 xl:left-8 top-1/2 z-[60]`.
  - `BlueprintOverlay` sits at `fixed top-4 left-4 bottom-4 w-72 z-50`.
  - `z-[60]` sits **on top of** `BlueprintOverlay` (`z-50`), overlapping its text when both are visible on `xl` viewports (`[OBSERVED]`).
- **Story Studio Drawer on Mobile (`StoryStudio.tsx:31`):**
  - `fixed top-4 right-4 bottom-4 w-96` (`384px` fixed width + `16px` right offset = `400px`) **overflows off the left edge** of `< 400px` mobile screens (e.g., `375px`/`390px` iPhones) (`[VERIFIED]` by CSS math).

### 2.3 Section-Specific UX & Image Framing Defects
- **Family Grid (`FamilyGrid.tsx` + `manifest.json`):** 4 of 7 photos are mislabeled `square` (`1x1`), forcing `aspect-square` + `object-center` instead of portrait (`aspect-[3/4]` + `center top`) or landscape (`aspect-[3/2]`), risking forehead/head cropping (`[VERIFIED]`).
- **EditorialGallery (`EditorialGallery.tsx`):**
  - `polaroid` mode (`line 109`): rotation reaches `±7°`, exceeding the `±4°` editorial standard; lacks `maxVisible` pagination.
  - `magazine` mode (`lines 184-189`): `if (idx % 3 === 0) ... else if (idx % 4 === 0)` — index `0` hits `idx % 3 === 0` (`col-span-6 md:mt-24`), pushing the very first gallery image down by `96px`; index `12` hits `% 3` instead of `% 4`.
- **CharacterTraits (`CharacterTraits.tsx`):**
  - `buildStaticTraits` (`lines 28-78`) puts `StoryText` *before* images (`line 158`), while `implementation_plan.md` Phase 4a specified Hero image → 2-col supporting images → description → quote. Also traits 4, 5, 6 have **zero images** (`images: []`), creating long text-only stretches.
- **MomentsTimeline (`MomentsTimeline.tsx`):**
  - Wraps each moment's 2 images in `<EditorialGallery />` which adds `py-20` (`80px` top/bottom padding) inside a `mb-32` (`128px`) container, creating excessive vertical gaps, and applies the global `galleryPreset` (`"filmstrip"` in `draft.json`!) inside the narrow half-width timeline column (`[OBSERVED]`).
  - `new Date(m.date).toLocaleDateString(...)` (`line 193`) parses `YYYY-MM-DD` as UTC midnight, which shifts backward by 1 day in negative UTC offsets (US timezones) (`[VERIFIED]`).
- **LetterSection (`LetterSection.tsx`):**
  - Renders an explicit unfinished placeholder (`"This chapter remains unfinished..."`) immediately above the actual 10-paragraph letter — confusing narrative flow (`[OBSERVED]`).
- **Accessibility Gaps (`[OBSERVED]`):**
  - `ScrollProgressNav` `<nav>` lacks `aria-label`.
  - Cover `"Enter Story"` CTAs (`IssueCoverScene:202`, `VideoCover:165`) are clickable `<div>` elements instead of `<button>` (not keyboard focusable/activatable via Enter/Space).
  - Image `alt` attributes frequently use raw filenames (`img.filename`, e.g., `"img_20260124_003346.jpg"`) instead of descriptive alt text (`FamilyGrid:57`, `FriendsWall:89`, `PeopleCards:59`).
  - `StoryStudio` close button (`StoryStudio:55`) and `MediaLibrary` action buttons (`lines 115, 258`) lack `aria-label` (some have `title` only).
  - `PublishTab` uses blocking native `window.confirm()`.
