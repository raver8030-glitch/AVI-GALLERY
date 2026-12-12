# Interaction Design & Spatial Controls

---

## 1. Core Interaction Philosophy

**Guided Discovery, Never Disorientation.**  
Free-flight 6-DOF FPS controls alienate non-technical readers—especially family and friends reading a birthday tribute on mobile phones. Instead, the experience combines **deterministic scroll choreography** (one thumb/wheel gesture always moves the story cleanly forward or backward) with **expressive local agency** (cursor parallax, optical inspection, and tactile memory objects).

---

## 2. Primary Visitor Interactions

### 2.1 Continuous Scroll Spine (`Wheel` / `Touch` / `Scrollbar`)
- Scroll progress `p ∈ [0, 1]` drives the master camera spline (`Lenis` smoothed value stored in a mutable ref, zero React re-renders per frame).
- **Snap-Assist Zones (Subtle, Non-Hijacking):** Entering major focal moments (Cover, Chapter Openers, Letter) applies gentle easing without locking the user out of fast scrolling.

### 2.2 Cursor / Device Tilt Parallax & Light Aiming
- **Desktop (`pointer: fine`):** Normalized pointer coordinates `(nx, ny) ∈ [-1, 1]` subtly:
  1. Offset camera look-target (`±0.25` world units) for effortless spatial depth.
  2. Aim the subtle warm optical spotlight / mouse aura across brass bezels and dark paper grain.
  3. Drive **stereoscopic displacement** on featured portrait slides.
- **Mobile (`pointer: coarse`):** Optional gentle parallax or clean touch-drag inspection without requiring gyroscope permissions.

### 2.3 Raycasting & Interactive Memory Artifacts
1. **Hover State (`onPointerOver` / `onPointerOut`):**
   - Cursor switches to bespoke thin gold ring / cross reticle.
   - Hovered glass slide tilts `≤ 4°` toward pointer, clears soft condensation/vignette shader (`uHover: 0 → 1`), and highlights its hairline plate number.
2. **Click / Tap State (`onClick` → Inspection Mode):**
   - Selecting any photograph or **Memory Object** (such as the brass-clasped envelope for `memory-01` *Late Night Calls*) pauses scroll advancement smoothly, glides the camera to an **orthogonal close-up distance**, dims surrounding slides to `20%` luminance, and displays full-resolution photography + metadata (`date`, `location`, `quote`, `description`).
   - Closing via `Esc`, close button, or backdrop click returns the camera smoothly to the exact scroll spline position.

### 2.4 Chapter Index & Direct Teleportation
- **Desktop Vertical Optical Index** (left edge) and **Mobile Bottom Pill** allow instant jumping to any chapter (`00 Cover` → `Epilogue`), smoothly tweening the virtual scroll position (`lenis.scrollTo`) rather than hard-cutting.

---

## 3. Story Studio (3D-Aware CMS Integration Plan)

Preserves the existing **Story Studio** drawer (`Cover`, `Media`, `Effects`, `Layout`, `Publish`) while upgrading its parameters to control the 3D spatial stage:

| Studio Tab | Existing Controls Preserved | 3D Spatial Extension |
|---|---|---|
| **Cover** | Mode (`video` / `editorial`), Hero/Ghost X/Y/Scale, Blur, Opacity, Focal Picker | Controls 3D cover plate depth separation, glass condensation density, and volumetric rim intensity |
| **Media** | Search, Section filter, Upload, Slot assignment | Assigns photos to 3D slide slots + `traits.*.images` + `memories.*.relatedImages` |
| **Effects** | Butterflies, Fireflies, Fog Opacity, Dust Particles | Drives 3D GPU instanced particles (`InstancedMesh` fireflies/dust) and scene `fogExp2` density |
| **Layout** | Gallery preset (`magazine`, `masonry`, `polaroid`, `filmstrip`) | Switches 3D spatial arrangement of gallery clusters (spiral arc, staggered grid, scattered polaroid cloud, linear lantern rail) |
| **Publish** | Save Draft, Publish, Undo/Redo, Snapshots | Unchanged contract (`DEC-001` persistence target) |

---

## 4. Accessibility & Graceful Degradation Matrix

| Condition | Behavior |
|---|---|
| **`prefers-reduced-motion: reduce`** | Disables continuous camera sway, parallax oscillation, particle drift, and Lenis inertia; scroll jumps cleanly between static centered compositions with crisp `opacity` crossfades. |
| **Keyboard Only (`Tab`, `Enter`, `Space`, `Esc`, `ArrowDown/Up`)** | Every interactive memory slide and chapter link is mirrored by an accessible semantic DOM `<button>` / `<nav>` layer (`@14islands/r3f-scroll-rig` pattern) with visible `:focus-visible` gold ring. |
| **Low-Power / WebGL Context Lost** | Detects `webglcontextlost` or `WebGLRenderingContext` unavailability and seamlessly falls back to the **remediated 2D Editorial Reader** (`Avi Gallery` baseline) so her story is never blank. |
| **Touch / Small Screens (`< 640px`)** | Camera FOV adjusts dynamically (`55°` vs `42°` desktop) and multi-column 3D clusters collapse into a centered single-lane depth path so portraits remain large and legible. |
