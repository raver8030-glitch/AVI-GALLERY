# 02 — Bug Tracker

Tracks all 29 defects from [15_BUG_REGISTER.md](../project-audit/15_BUG_REGISTER.md) plus any newly discovered defects during remediation.

| Bug ID | Severity | Priority | Phase | Summary | Status | Verification Evidence |
|---|---|---|---|---|---|---|
| **BUG-001** | Critical | P0 | Phase 1 | `generate-manifest.mjs` 8 KB read causes 53/232 `1x1` (`square`) orientations | **FIXED** | `npm run manifest`: 232/232 valid, 0 `<=1px` |
| **BUG-002** | Critical | P1/Decision | Phase 4 | CMS APIs write local `public/` FS (incompatible with Netlify serverless) | **OPEN (DECISION REQ)** | `DEC-001` |
| **BUG-003** | Critical | P1 | Phase 2 | `media-manifest.json` has 105 missing & 107 case-mismatched URLs; `/api/media` reads stripped `public/` | **FIXED** | `257/257` URLs case-exact on disk; `useMediaStore` falls back to static `/content/media-manifest.json` |
| **BUG-004** | Critical | P1 | Phase 4 | `IssueCoverScene` reads `heroImage/bgImage/ghostImage` vs `MediaLibrary` `primary/secondary/tertiary.src` | **FIXED (CODE)** | `IssueCoverScene` resolves both flat keys and `primary/secondary/tertiary.src` |
| **BUG-005** | Critical | P1 | Phase 4 | `PublishTab` reads `data.snapshots` instead of `data.data` (`Snapshot[]`) | **FIXED (CODE)** | Fixed `data.data` parsing, added Create Snapshot & Save Draft |
| **BUG-006** | Critical | P0 | Phase 1 | `FireflySystem` pool=40 crashes when `EffectsEditor` slider >40 (or >20 on `dreams`) | **FIXED (CODE)** | Dynamic pool + `Math.min` clamp (`tsc`/`lint` pass; browser pending) |
| **BUG-007** | Critical | P0 | Phase 1 | `DustSystem` pool=150 crashes when `EffectsEditor` slider >150 | **FIXED (CODE)** | Dynamic pool + `Math.min` clamp (`tsc`/`lint` pass; browser pending) |
| **BUG-008** | Critical | P1 | Phase 5 | CMS write/delete endpoints have zero authentication | **FIXED** | `authorizeCmsMutation` fail-closed in prod + 501 on serverless |
| **BUG-009** | High | P1 | Phase 5 | Path traversal via unsanitized `[id]` in `/api/snapshots/[id]` | **FIXED** | Strict regex + `path.resolve` containment check |
| **BUG-010** | High | P0 | Phase 1 | `npx tsc --noEmit` fails on stale `.next/types/validator.ts` | **FIXED** | `npx next typegen && npx tsc --noEmit` exit `0` |
| **BUG-011** | High | P0 | Phase 1 | `npm run lint` fails with 5 ESLint errors & 10 warnings (incl. `.trunk/`) | **FIXED** | `npm run lint` exit `0` (0 errors, 0 warnings) |
| **BUG-012** | High | P1 | Phase 4 | `PublishTab` shows "Published Successfully" even on API 500 failure | **FIXED (CODE)** | Checks boolean return & displays error banner |
| **BUG-013** | High | P0 | Phase 1 | `SectionObserver` `threshold: 0.3` fails on tall sections (`#beautiful-chaos`, `#friends`, `#moments`) | **FIXED (CODE)** | `rootMargin: "-40% 0px -40% 0px", threshold: 0` (browser pending) |
| **BUG-014** | High | P2 | Phase 4 | `EditableFrame` & `CropModal` are dead code; `croppedAreaPixels` discarded | **FIXED (CODE)** | `EditableFrame` wired to `CharacterTraits`; `CropModal` wired to `CoverEditor` + zoom slider |
| **BUG-015** | High | P2 | Phase 4 | `MediaLibrary` has no upload UI; `/api/upload` is orphaned | **FIXED (CODE)** | Upload bar wired to `/api/upload` in `MediaLibrary` |
| **BUG-016** | High | P1 | Phase 3/6 | `MemoryCardBlock` never renders (`"playful"` vs `"trait_001"` mismatch) | **FIXED (CODE)** | Fixed in `draft.json`/`memories.json` & case-insensitive title/ID match in `CharacterTraits.tsx` |
| **BUG-017** | High | P2 | Phase 3/4 | Draft vs. Published preview toggle shares `draft.json` & `EditorialGallery` prioritizes `draft` | **FIXED (CODE)** | Separated `published.json` vs `draft.json` in `/api/content` + `EditorialGallery` reads `activeContent` |
| **BUG-018** | Medium | P2 | Phase 4 | `ghostSettings.scale` slider ignored in `IssueCoverScene` | **FIXED (CODE)** | Applied `scale(${ghostScale / 100})` on ghost container |
| **BUG-019** | Medium | P2 | Phase 4 | `coverMode` defaults `'editorial'` (vs video comment) and doesn't persist | **FIXED (CODE)** | Persists `cover.mode` in `draft` & syncs on load |
| **BUG-020** | Medium | P0 | Phase 1 | `FireflySystem` skips `clearRect` on entering `family` section | **FIXED (CODE)** | `clearRect` runs unconditionally before `isFamilyRef` guard |
| **BUG-021** | Medium | P0 | Phase 1 | `SmoothScrollProvider` leaks `requestAnimationFrame` on unmount | **FIXED (CODE)** | `cancelAnimationFrame(rafId)` added to cleanup |
| **BUG-022** | Medium | P2 | Phase 6 | Chapter 10 skipped; loader says "Twelve Chapters"; Epilogue missing from TOC | **FIXED (CODE)** | `LetterSection` set to `Chapter 10`; `epilogue` added to TOC |
| **BUG-023** | Medium | P1 | Phase 6 | `MomentsTimeline` `YYYY-MM-DD` shifts day in negative-UTC timezones | **FIXED (CODE)** | Added `timeZone: "UTC"` to `toLocaleDateString` |
| **BUG-024** | Medium | P2 | Phase 8 | `StoryStudio` `w-96` overflows `<400px` mobile screens | **FIXED (CODE)** | Responsive `w-[calc(100vw-2rem)] sm:w-96` |
| **BUG-025** | Medium | P2 | Phase 8 | Desktop `ScrollProgressNav` (`z-[60]`) overlaps `BlueprintOverlay` (`z-50`) | **FIXED (CODE)** | `BlueprintOverlay` raised to `z-[70]`; TOC hidden while Blueprint active |
| **BUG-026** | Medium | P2 | Phase 4 | `BlueprintOverlay` reads dead `draft.galleries` (`{}`) and wrong cover key | **FIXED (CODE)** | Reads live `manifest` sections + real cover slots |
| **BUG-027** | Medium | P2 | Phase 4 | `MediaLibrary` `usedUrls` misses `manifest.json` images | **FIXED (CODE)** | Merges `manifest.all` + `draft` URLs |
| **BUG-028** | Low | P0 | Phase 1 | Typo `thePeopleSheRoves` across generator, hook, and `PeopleCards` | **FIXED** | Renamed to `thePeopleSheLoves` & verified in `manifest.json` |
| **BUG-029** | Low | P2 | Phase 3 | Encoding corruption (``) in unused `src/constants/index.ts` | **FIXED** | Rewritten as clean UTF-8 without BOM |
