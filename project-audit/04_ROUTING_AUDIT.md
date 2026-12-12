# 04 — Routing, Navigation & Section Audit (Phase 6 Input)

## 1. Next.js Routes (`src/app/`)

| Route | Type | Handler / Component | Status | Notes |
|---|---|---|---|---|
| `/` | Page (Client) | `src/app/page.tsx` | `[VERIFIED]` Active | Single-page application (`"use client"`). Supports `?edit=true` query param via `EditorProvider.tsx:33`. |
| `/api/content` | Route Handler | `src/app/api/content/route.ts` | `[VERIFIED]` Active (Local FS) | `GET`, `POST` |
| `/api/media` | Route Handler | `src/app/api/media/route.ts` | `[VERIFIED]` Active | `GET` (1 ESLint `prefer-const` error) |
| `/api/snapshots` | Route Handler | `src/app/api/snapshots/route.ts` | `[VERIFIED]` Broken wiring | `GET`, `POST` (response envelope mismatch with `PublishTab`; `POST` uncalled) |
| `/api/snapshots/[id]` | Route Handler | `src/app/api/snapshots/[id]/route.ts` | `[VERIFIED]` Unreachable | `POST`, `DELETE` (never reached because snapshot list is empty in UI) |
| `/api/upload` | Route Handler | `src/app/api/upload/route.ts` | `[VERIFIED]` Orphaned | `POST` (zero frontend callers) |
| `/api/manifest` | Deleted Route | Removed in `26ab377` | `[VERIFIED]` Stale ref | Still referenced in `.next/types/validator.ts:71`, breaking `npx tsc --noEmit`. |

---

## 2. In-Page Section & Navigation Matrix

The application uses hash links (`#id`) in `ScrollProgressNav.tsx` and smooth scroll in `IssueCoverScene.tsx` (`document.getElementById("prologue")?.scrollIntoView()`).

| Order | DOM `#id` | Component | In `chapters.ts`? | In `ScrollProgressNav`? | `SectionObserver` `activeSection` Works? | Data Source |
|---|---|---|---|---|---|---|
| 0 | `#cover` | `IssueCoverScene` | No (prepended manually) | Yes (`01 / 12`) | Yes (`useInView(0.3)` on `h-screen`) `[OBSERVED]` | `useMediaStore` + `useContentStore` (broken keys) + `VideoCover` |
| 1 | `#prologue` | `page.tsx` inline | Yes (`0`) | Yes (`02 / 12`) | Depends on viewport height (`threshold: 0.3`) | `manifest.whoIsAvishikta.portraits.slice(0,3)` + `quotes.prologue` |
| 2 | `#who-is-avishikta` | `page.tsx` inline | Yes (`1`) | Yes (`03 / 12`) | **Risky/Broken on mobile** (`threshold: 0.3` on tall section) | `manifest.whoIsAvishikta` + hardcoded prose |
| 3 | `#beautiful-chaos` | `CharacterTraits` | Yes (`2`) | Yes (`04 / 12`) | **BROKEN** (7 traits = ~6000px+ tall; >3.3x viewport → `<30%` visible) `[VERIFIED]` | `draft.traits` + `manifest.beautifulChaos` |
| 4 | `#her-world` | `page.tsx` inline | Yes (`3`) | Yes (`05 / 12`) | **BROKEN** on tall galleries (`threshold: 0.3`) | `manifest.herWorld` + `quotes.herWorld` |
| 5 | `#the-people-she-loves` | `PeopleCards` | Yes (`4`) | Yes (`06 / 12`) | Likely OK on desktop (`py-32`), risky on mobile (`3` stacked cards) | `manifest.family`, `manifest.friends`, `manifest.thePeopleSheRoves` |
| 6 | `#family` | `FamilyGrid` | Yes (`5`) | Yes (`07 / 12`) | **Risky** (hero + 6 cards) | `manifest.family.images` |
| 7 | `#friends` | `FriendsWall` | Yes (`6`) | Yes (`08 / 12`) | **BROKEN** (12 polaroids in 3 clusters > 3.3x viewport height) | `manifest.friends.images` + hardcoded quote |
| 8 | `#moments` | `MomentsTimeline` | Yes (`7`) | Yes (`09 / 12`) | **BROKEN** (5 timeline items with `mb-32` > 4000px tall) | `draft.moments` + `manifest.moments.images` |
| 9 | `#dreams` | `page.tsx` inline | Yes (`8`) | Yes (`10 / 12`) | Likely OK (`ChapterOpener` + `HeroImage` + `StoryText`) | Reuses `manifest.seventeen.images[0]` + hardcoded prose |
| 10 | `#seventeen` | `page.tsx` inline | Yes (`9`) | Yes (`11 / 12`) | Likely OK on desktop, risky on mobile | `manifest.seventeen.images` |
| 11 | `#letter` | `LetterSection` | Yes (`10`) | Yes (`12 / 12`) | Likely OK (`min-h-screen` + opener) | Hardcoded `CHAPTER_PLACEHOLDER` & `LETTER_PARAGRAPHS` |
| 12 | `#epilogue` | `page.tsx` inline | **No** | **MISSING** | Yes (`min-h-screen`) | `quotes.epilogue` |
| 13 | `#credits` | `ClosingCredits` | **No** | **MISSING** | **NO `SectionObserver`** (plain `<section id="credits">`) | `siteConfig` |

---

## 3. Navigation & Smooth-Scroll Conflicts

1. **Duplicate Smooth Scroll (`[VERIFIED]`):** `layout.tsx:38` applies `className="dark scroll-smooth"`, `globals.css:75` sets `html { scroll-behavior: smooth; }`, and `SmoothScrollProvider.tsx` runs `Lenis` (`duration: 1.2`). CSS `scroll-behavior: smooth` alongside Lenis can cause anchor jump stutter or double-easing when clicking `ScrollProgressNav` `<a href="#...">` links (`ScrollProgressNav.tsx:70`).
2. **Chapter Count Mismatch (`[VERIFIED]`):**
   - `LoadingExperience.tsx:103` states `"A Story in Twelve Chapters"`.
   - `chapters.ts` lists **11** entries (`Prologue` through `Letter`), with `ChapterOpener` numbering `01` to `11` — wait: **`Chapter 10` is skipped!**
     - `01` Prologue
     - `02` Who Is Avishikta
     - `03` Beautiful Chaos
     - `04` Her World
     - Bridge (no number): The People She Loves
     - `05` Family
     - `06` Friends
     - `07` Moments
     - `08` Dreams
     - `09` Seventeen (`page.tsx:213`)
     - **`11` A Letter (`LetterSection.tsx:41`!)** — Chapter 10 does not exist!
3. **Scroll Progress vs. Atmosphere Sync Split (`[VERIFIED]`):** `ScrollProgressNav` uses `{ rootMargin: "-40% 0px -40% 0px", threshold: 0 }` (which reliably detects tall sections), whereas `SectionObserver` uses `{ threshold: 0.3 }` (which fails on tall sections). Thus the TOC highlights `Beautiful Chaos` or `Moments` while `GlobalAtmosphere` remains stuck on the previous short section!
