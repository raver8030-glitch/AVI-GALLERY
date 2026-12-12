# Camera Choreography & Parallax Architecture

---

## 1. Camera Rig Design (`Spline + Damped LookAt + Inspection Override`)

Inspired by `thelongwayhome.site` (Lenis + GSAP/Three.js scroll synchronization) and Codrops R3F camera rigs, the camera never uses raw linear coordinates or disorienting free-orbit controls. Instead, it uses a **three-layer deterministic rig** inside `useFrame`:

```
Final Camera Pose = SplinePosition(p) + PointerParallax(nx, ny)  -->  Spring Damp(delta)
                    OR
                    InspectionTargetPose(selectedSlide)          -->  Smooth Blend (uInspect: 0 -> 1)
```

### 1.1 Master Narrative Curve (`THREE.CatmullRomCurve3`)
- Scroll progress `p ∈ [0, 1]` evaluates:
  - `positionCurve.getPointAt(p)` — smooth `Z`-depth & gentle lateral `X`/elevation `Y` choreography through all 12 story zones.
  - `lookAtCurve.getPointAt(p)` — separates camera path from gaze target so the camera can arc gracefully past *Beautiful Chaos* alcoves or pan across *Moments* milestones.
- **No sudden gimbal flips:** Camera `up` remains `(0, 1, 0)` everywhere; maximum pitch (`±12°` in *Dreams*) and roll (`0°`) keep horizons calm and readable.

### 1.2 Frame-Rate-Independent Damping
- Use exponential damping (`THREE.MathUtils.damp(current, target, lambda, dt)` or `maath/easing.damp3`) instead of fixed `lerp(..., 0.05)`, guaranteeing identical feel on 60 Hz laptops and 120 Hz ProMotion displays.

### 1.3 Responsive Field of View (FOV)
| Viewport | Aspect | Target FOV | Rationale |
|---|---|---|---|
| **Desktop (`>= 1024px`)** | `16:9` / `16:10` | `40°–44°` | Portrait-lens compression; keeps faces dignified without wide-angle distortion |
| **Tablet (`640–1023px`)** | `3:4` / `4:3` | `48°` | Preserves framing of paired split plates |
| **Mobile (`< 640px`)** | `9:19.5` | `54°–58°` | Prevents left/right clipping of `3:4` & `3:2` frames on narrow portrait screens |

---

## 2. Multi-Layer Parallax & Optical Depth Techniques

1. **Spatial Z-Staggering (True 3D Parallax):**
   - Background architectural reticles / cyanotype plates sit at `ΔZ = -3.0` to `-6.0` relative to hero slides.
   - Foreground dust/firefly particles drift at `ΔZ = +0.5` to `+2.0`, creating natural depth separation as the mouse or camera shifts.
2. **Cover Twin-Layer Separation (Mode A Editorial):**
   - `avi-bg.png` sits deep (`Z = -4.0`), `AVISHIKTA` engraved plane at `Z = -2.0`, `Ghost Portrait` translucent plane at `Z = -1.2`, and `avi-transparent.png` Hero Portrait at `Z = 0.0`. Pointer offset creates effortless stereoscopic depth *around* her silhouette.
3. **Stereoscopic Slide Parallax (GLSL Micro-Displacement):**
   - For featured portraits, a lightweight fragment shader offsets UV sampling slightly along the pointer vector `(nx, ny)` modulated by a radial/luminance softness mask—evoking a living Victorian Brewster stereoscope without distorting facial proportions (`maxOffset <= 0.012`).
4. **Scroll-Velocity Elastic Warp:**
   - Passing `uVelocity = clamp(scrollDelta, -1, 1)` into gallery plane vertex shaders gently curves slide edges (`z += sin(uv.y * PI) * uVelocity * 0.12`) during fast scrolling and settles completely flat (`0.0`) at rest so photographs are never warped when reading.

---

## 3. Chapter Transition Transitions

| Transition | Spatial / Optical Mechanism |
|---|---|
| **Preloader → Cover** | Soft darkroom iris / radial champagne-gold light bloom opening onto `VideoCover` or `Editorial` portrait planes |
| **Cover → Prologue (`01`)** | Camera dollies forward *through* the translucent cover aperture as `AVISHIKTA` typography dissolves behind |
| **Chaos → People She Loves** | Camera passes through a rotating 3-facet brass prism; single warm beam splits into `#C9A87C`, `#A8B8A0`, `#B0A8C8` |
| **Moments (`07`) → Dreams (`08`)** | Camera pitches gently upward (`+8°`), fog shifts from warm amber (`#16120D`) to deep Prussian twilight (`#0A111A`), fireflies double |
| **Seventeen (`09`) → Letter (`10`)** | Camera decelerates into orthogonal stillness (`parallax → 0.1x`); warm cotton-rag manuscript rises cleanly for reading |
