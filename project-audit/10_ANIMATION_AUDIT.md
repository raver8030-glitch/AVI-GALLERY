# 10 — Animation & Motion Audit (Phase 7)

All code-level animation findings below are **`[VERIFIED]`** / **`[OBSERVED]`** from source inspection; visual smoothness/FPS in browser is **`[BLOCKED]`** (no live Chrome DevTools session).

---

## 1. Animation Systems Inventory

| System | Technology | Files | Target Elements |
|---|---|---|---|
| **Preloader Wipe** | Framer Motion (`clipPath`) | `LoadingExperience.tsx` | Fullscreen overlay wipe (`1.2s`) |
| **Cover Composition & Video Crossfade** | Framer Motion + CSS `transition: opacity` | `IssueCoverScene.tsx`, `VideoCover.tsx` | Ghost drift (`20s ∞`), Hero pulse (`12s ∞`), Intro→Loop (`800ms`) |
| **Scroll Smoothness** | `lenis` (`1.3.23`) + CSS `scroll-behavior` | `SmoothScrollProvider.tsx`, `globals.css` | Global window scroll |
| **Section & Block Reveals** | Framer Motion (`whileInView`, `viewport={{ once: true }}`) | `ChapterOpener`, `HeroImage`, `EditorialGallery`, `PolaroidFrame`, `FamilyGrid`, `MomentsTimeline`, `PeopleCards`, `LetterSection`, `ClosingCredits` | Scroll-triggered fade/slide/scale |
| **Ambient Atmosphere** | Framer Motion (`FogLayer`, `ButterflySystem`) + HTML5 2D Canvas (`FireflySystem`, `DustSystem`) + DOM RAF (`CursorAura`) | `src/components/effects/*` | Fixed viewport overlays (`z-[2]` to `z-[90]`) |
| **Film Grain & Pulse** | CSS `@keyframes grain` + Tailwind `animate-pulse` | `globals.css`, `IssueCoverScene`, `VideoCover` | `body::after` (`0.4s steps(1) ∞`), CTA lines |
| **Nav Indicator** | CSS transitions (`transition-all duration-500`) | `ScrollProgressNav.tsx` | Active TOC bar & label |

---

## 2. Critical & High-Severity Animation Defects

1. **Out-of-Bounds Canvas Particle Crash (`FireflySystem.tsx:96-114`, `DustSystem.tsx:65-83`) `[VERIFIED]`:**
   - `FireflySystem` pre-allocates `maxPossible = 40` particles (`line 96`). `EffectsEditor` allows `fireflies` up to `100` (`EffectsEditor.tsx:109`), and `dreams` section doubles `targetCount = fireflyCount * 2` (`line 28`, up to `200`). When `currentActiveCount` exceeds `40`, `fireflies[i].update()` throws `TypeError: Cannot read properties of undefined`.
   - `DustSystem` pre-allocates `maxParticles = 150` (`line 65`), while `EffectsEditor` allows `dustParticles` up to `200` (`EffectsEditor.tsx:139`), causing the exact same crash above `150`.
2. **Stale Canvas Pixels on `family` Section (`FireflySystem.tsx:17`) `[VERIFIED]`:**
   - When `activeSection === 'family'`, `useEffect` returns immediately (`if (activeSection === 'family') return;`) **without calling `ctx.clearRect(0, 0, width, height)`**! Previous firefly glows remain frozen on the canvas while viewing the Family section.
3. **Un-cancelled `requestAnimationFrame` Leak (`SmoothScrollProvider.tsx:22-31`) `[VERIFIED]`:**
   - `requestAnimationFrame(raf)` runs recursively forever and is never cancelled via `cancelAnimationFrame` in the cleanup return.
4. **Canvas Effect Re-Creation on Section Change (`FireflySystem.tsx:133`, `DustSystem.tsx:102`) `[VERIFIED]`:**
   - Both canvas `useEffect`s include `activeSection` in their dependency arrays, meaning **every single section transition destroys and re-instantiates all 40/150 particle objects from random positions** (visual pop/reset) instead of smoothly lerping `targetCount` via a ref!
5. **High GPU Cost of `shadowBlur` + Dual `blur-[140px]` (`FireflySystem.tsx:86-92`, `FogLayer.tsx:27,42`) `[OBSERVED]`:**
   - `FireflySystem` executes `ctx.shadowBlur = 20` and `ctx.shadowBlur = 10` per particle twice per frame (up to 80 shadow passes per frame at 60fps), which is notoriously slow on mobile GPUs and software canvas renderers.
   - `FogLayer` continuously animates `transform` on `80vw × 80vh` (`blur-[120px]`) and `90vw × 70vh` (`blur-[140px]`) divs.
6. **Edge Flicker on `body::after` Grain & CTA `animate-pulse` (`globals.css:90-100`, `VideoCover.tsx:172`) `[OBSERVED]`:**
   - `steps(1)` grain translates up to `±4%` on an `inset: 0` element without overflow padding, exposing 1px border gaps (documented in `implementation_plan.md` Phase 2A).
7. **Incomplete `prefers-reduced-motion` Compliance `[VERIFIED]`:**
   - `globals.css:118-125` disables CSS animations/transitions under `prefers-reduced-motion: reduce`, **but** JavaScript-driven `requestAnimationFrame` loops (`FireflySystem`, `DustSystem`, `CursorAura`, `SmoothScrollProvider` Lenis) and Framer Motion JS spring/keyframe loops (`ButterflySystem`, `FogLayer`, `IssueCoverScene`) do **not** check `window.matchMedia('(prefers-reduced-motion: reduce)')` or `<MotionConfig reducedMotion="user">`.
8. **Duplicate `rotate` Specification (`PolaroidFrame.tsx:35-50`) `[OBSERVED]`:**
   - Sets both Framer Motion `whileInView={{ rotate: rotation }}` and inline CSS `style={{ rotate: `${rotation}deg` }}`, creating competing transform styles.
9. **ScrollProgressNav Active Line Mount Pop (`ScrollProgressNav.tsx:76-78`) `[OBSERVED]`:**
   - `{isActive && <div ... />}` mounts/unmounts immediately instead of transitioning opacity/scaleY, so `transition-all duration-500` has no effect on mount/unmount.
