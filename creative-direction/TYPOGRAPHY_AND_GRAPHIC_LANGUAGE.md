# Typography & Graphic Language

---

## 1. Typographic Hierarchy (Preserving & Elevating Existing Fonts)

We retain the proven editorial triad loaded in `src/app/layout.tsx` (`Playfair Display`, `Cormorant Garamond`, `Inter`) while tightening how each voice functions in 3D space:

| Role | Font Family | Usage in 3D & HUD | Styling Grammar |
|---|---|---|---|
| **Monumental Title & Chapter Names** | `Cormorant Garamond` (600/700) + `Playfair Display` | Cover `AVISHIKTA`, chapter numerals & titles | High-contrast serif, tight monumental display tracking (`-0.01em` to `0.08em`), champagne-gold gradient or crisp `#F7F4EF` |
| **Poetic Voice, Quotes & Letter** | `Cormorant Garamond` (Italic `400/500`) | `quotes.prologue`, trait quotes, *A Letter*, *Epilogue* | Generous leading (`1.75–1.9`), warm ivory (`rgba(247,244,239,0.9)`) or `#D9C6A5` |
| **Archival Plate Metadata & HUD** | `Inter` (`400/500`) | `Plate 03`, `2010-06-01 · Home`, TOC pills, Story Studio | Micro uppercase (`9px–11px`), wide editorial tracking (`0.25em–0.4em`), tabular numerals |

---

## 2. Engraving & Ornamental Grammar

- **Restrained Copperplate Hairlines:** Every engraved border uses `1px` / `0.5px` strokes in `rgba(217, 198, 165, 0.35)` (`#D9C6A5`)—never heavy thick gold clipart.
- **Corner Brackets & Specimen Marks:** Extend the existing `MemoryCardBlock` & `FamilyGrid` corner-bracket motif into **animated botanical corner flourishes** and Roman plate indices (`PLATE I` – `PLATE X`).
- **Animated SVG Line-Draw:** Chapter transitions trace a delicate botanical stem or circular optical reticle using `pathLength` in Framer Motion / GSAP as the camera enters each zone.

---

## 3. Spatial Typography Integration (DOM-WebGL Hybrid)

**Critical Rule:** Never render 10-paragraph prose (*A Letter*) or small captions as low-res 3D textures.
1. **3D-Positioned Title Plates (Canvas / `@react-three/drei` `Text` MSDF or Synced HTML):** Monumental chapter headings (`AVISHIKTA`, `Chapter 03 · Beautiful Chaos`) sit behind/beside floating glass slides in Z-depth via MSDF signed-distance-field WebGL text (razor sharp at any zoom) or CSS-3D synced DOM layers.
2. **Accessible HTML Reading Layer (`@14islands/r3f-scroll-rig` pattern):** All body copy (`StoryText`, `QuoteBlock`, `LetterSection`, `CharacterTraits` descriptions, `MomentsTimeline` dates) renders as crisp, selectable, screen-reader-accessible DOM typography floating cleanly over dimmed/calibrated negative space in the 3D viewport.

---

## 4. Minimalist Victorian Optical HUD

- **Left Optical Index (Desktop `xl+`):** Replaces plain horizontal bars with a fine vertical brass-tick ruler (`00 Cover` → `Epilogue`) plus tiny active focus indicator.
- **Mobile Bottom Pill (`< xl`):** `04 / 12 · HER WORLD` with clean glassmorphism (`#0A0A0A/80`) positioned safely above `EditorFAB` (avoiding overlap).
- **Inspection Caption Card:** When a visitor clicks any photograph slide, a slim editorial folio card fades in at the bottom margin showing title/caption, date/location (if present), and orientation plate mark without covering the photo.
