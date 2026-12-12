# Technical Feasibility & Stack Evaluation

---

## 1. Current Baseline Assessment (`AVI-GALLERY-VICTORIAN-3D`)

- **Core Stack:** Next.js `16.2.7` (`App Router`, `React 19.2.4`, `TypeScript ^5`), Tailwind CSS v4, Framer Motion `^12.40.0`, Lenis `^1.3.23`, Zustand `^5.0.14`, Netlify (`@netlify/plugin-nextjs`, `output: "standalone"` + `strip-standalone-public.mjs`).
- **Remediated Foundations Ready to Reuse:**
  - Accurate `232`-image `manifest.json` (`0` bad dimensions, exact portrait/landscape/square orientations).
  - Case-exact `257`-asset `media-manifest.json` (`241` library, `14` covers, `2` videos).
  - `useManifest`, `useContentStore`, `useMediaStore`, `useEditorStore`, `useAtmosphereStore`.
  - Secured `/api/*` routes + `14`-test `node:test` suite.

---

## 2. Technology Evaluation & Selection

| Technology | Verdict | Justification |
|---|---|---|
| **Three.js (`three`)** | **ADOPT (Core Engine)** | Industry standard, compact tree-shakeable WebGL2 engine; ideal for custom glass/cyanotype shaders, `InstancedMesh` particles, and spline cameras. |
| **React Three Fiber (`@react-three/fiber` v9 for React 19) + `@react-three/drei`** | **ADOPT (Declarative Scene)** | Fits Next.js + React `19.2.4` + Zustand natively. *Important check:* React 19 requires **`@react-three/fiber@^9`** (v8 has peer/reconciler incompatibilities with React 19!). |
| **GLSL Custom Shaders** | **ADOPT (Selective)** | Required for optical slide framing, scroll-velocity curvature, condensation clear, volumetric lantern cones, and stereo parallax. Zero extra package overhead. |
| **GSAP (`gsap` + `ScrollTrigger`) vs. Lenis + `useFrame`** | **LEAN LENIS + `useFrame` (GSAP Optional)** | Lenis `1.3.23` is **already installed** and sufficient for smooth scroll progress driving `useFrame` interpolation (`THREE.MathUtils.damp`). Adding GSAP is optional unless complex timeline choreography outside `useFrame` demands it—avoid duplicate scroll systems. |
| **Blender (`GLTF/GLB` Models)** | **SELECTIVE / MINIMAL** | Do **not** model a massive Victorian mansion! Only tiny hero props if needed (e.g., an optional <100 KB Draco-compressed brass stereoscope bezel or wax seal), or build clean procedural Three.js lathed brass rings + extruded frames with **zero external `.glb` download latency**. |
| **WebGL2 vs. WebGPU** | **WEBGL2 PRIMARY (WebGPU Future-Ready)** | Safari/iOS WebGPU support and R3F v9 `WebGPURenderer` post-processing ecosystem still carry mobile compatibility edge cases compared to universal WebGL2. Target WebGL2 with clean fallback to the 2D reader. |
| **Post-processing (`@react-three/postprocessing` / `postprocessing`)** | **ADOPT LIGHTWEIGHT OR CUSTOM PASS** | Use only selective bloom + vignette if React 19 compatibility is verified cleanly; otherwise a single custom `EffectComposer`/screen quad shader keeps bundle size minimal and avoids React 19 peer conflicts. |

---

## 3. Performance & Asset Budget Risks (Critical!)

Audited asset realities in `AVI-GALLERY-VICTORIAN-3D`:
1. **Unoptimized `8–9 MB` / `32 MP` JPEGs (`06_ASSET_MAPPING.md`):**
   - Uploading an unresized `6528×4896` JPEG directly into a WebGL `THREE.Texture` consumes **`6528 × 4896 × 4 ≈ 128 MB` of uncompressed GPU VRAM per single photo** (with mipmaps: `~170 MB`!). Loading 6 of those simultaneously will **crash iOS Safari WebGL (`Aw, Snap!` / `webglcontextlost`)**.
   - **Mandatory Engineering Rule:** Before WebGL texture loading, **generate pre-optimized WebGL/display variants (`<= 1600px` max edge WebP/JPEG, ~150–350 KB each)**—which reduces per-texture VRAM from `170 MB` down to `~6 MB`, AND **dispose off-screen textures (`texture.dispose()`)** outside an active sliding window (`currentChapter ± 1`, max `12–16` textures resident in GPU memory!).
2. **Video Textures (`Main intro.mp4` 15.75 MB, `Loop.mp4` 10.11 MB):**
   - Lazy-load `Loop.mp4` or keep Cover video rendered via optimized `<video>` behind a transparent WebGL canvas layer (much lighter on mobile video decoders than copying 4K/1080p video frames to GPU textures every frame unless shader distortion is specifically needed on the Cover!).
3. **Netlify Bundle Limit (`50 MB` Lambda limit):**
   - Keeping Three.js/R3F strictly inside `"use client"` dynamic imports (`next/dynamic(..., { ssr: false })`) ensures **0 KB** of Three.js enters server Lambda bundles and keeps SSR fast.

---

## 4. Device Tiering & Risk Register

| Risk | Mitigation |
|---|---|
| **iOS / Android VRAM OOM from 32 MP photos** | Build-time WebGL texture pipeline (`<=1600px` or `<=1024px` mobile) + chapter-windowed texture disposal. |
| **React 19.2.4 peer dependency conflicts** | Verify `@react-three/fiber@^9` & `@react-three/drei@^10` compatibility before installing in Phase 5; avoid incompatible v8 packages. |
| **WebGL context loss on tab switch / low RAM** | Listen to `webglcontextlost`, show graceful recovery or automatic fallback to the 2D Editorial Reader. |
| **Readability of 10-paragraph Letter on 3D Canvas** | Render Letter inside crisp HTML overlay synced at stillness (`LetterPaper` framing) rather than WebGL canvas bitmap text. |
