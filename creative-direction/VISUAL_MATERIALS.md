# Visual Materials, Shaders & Atmospheric Lighting

![Victorian Materiality and Graphic Language Board](./assets/materiality-and-typography-board.jpg)

---

## 1. Material Palette & Shader Strategy

Rather than heavy 4K PBR texture sets that balloon mobile downloads, the 3D scene achieves Victorian richness through **procedural GLSL shaders + lightweight shared normal/noise maps**:

| Material | Visual Reference | Technical Implementation |
|---|---|---|
| **Optical Glass Slide (`PhotoSlideMaterial`)** | Glass magic-lantern plates & Julia Margaret Cameron warmth | Custom `shaderMaterial`: preserves original photograph RGB fidelity inside central 85%, adds ultra-subtle edge bezel reflection (`fresnel`), optional peripheral soft-focus falloff, and `uHover` clarity reveal. **Zero face distortion.** |
| **Prussian Cyanotype Plate (`CyanotypeMaterial`)** | Anna Atkins *British Algae* (1843) | Procedural/masked texture tinting monochrome botanical silhouettes toward `#16324F` → `#D9E6F2` paper grain highlights; used for botanical specimens & dividers. |
| **Antique Burnished Brass (`BrassRimMaterial`)** | Stereoscope bezels, clasps, lantern hardware | `MeshStandardMaterial({ color: '#A88B5E', metalness: 0.85, roughness: 0.28 })` paired with a tiny shared procedural environment cubemap (`PMREMGenerator` synthetic warm studio env—zero HDRI download!). |
| **Cotton-Rag Parchment (`LetterPaperMaterial`)** | Handmade Kelmscott rag paper & Victorian correspondence | Matte procedural paper-fiber micro-grain shader (`#1A1510` warm dark-vellum or `#F4EFE6` soft ivory card depending on contrast mode) with subtle candlelight radial falloff. |
| **Volumetric Lantern Cone (`LanternBeamShader`)** | Victorian magic-lantern projection | Additive low-cost cone geometry (`depthWrite: false`, `transparent: true`) fading smoothly by view-normal dot product (`pow(dot(N, V), 2.5)`) + soft vertical noise streaks—looks volumetric at `< 0.2ms` GPU cost. |

---

## 2. Atmospheric Lighting Architecture

- **Global Scene Backdrop:** `#0A0A0A` clear color + matching `THREE.FogExp2` shifting subtly per chapter:
  - *Cover / Prologue / Who Is Avishikta:* Deep Obsidian `#0A0A0A`
  - *Family / Warm / Letter:* Warm Umber-Midnight `#120E0A`
  - *Her World / Dreams / Seventeen:* Prussian Nocturne `#080E16`
- **Three-Light Rig (Zero Expensive Shadow Maps):**
  1. Soft ambient fill (`0.35`, `#F7F4EF`) so dark brass edges remain legible.
  2. Warm key `PointLight` (`#D9C6A5` / `#C98A4B`) following the active chapter focal plane (plus subtle cursor aim offset).
  3. Cool rim `DirectionalLight` (`#4A6B8A`) catching glass edges and brass rims from behind.
- **Instanced Atmospheric Particles (Replacing 2D Canvas Overlays):**
  - **3D Fireflies (`InstancedMesh`, max 60 instances):** Additive soft-glow billboards pulsing via vertex shader (`sin(uTime * phase)`), avoiding the old 2D `ctx.shadowBlur` GPU bottleneck!
  - **3D Dust Motes (`Points`, max 150 vertices):** Tiny soft circular fragments drifting in slow curl-like sine waves inside lantern beams.
  - **3D Butterflies (Optional / *Dreams* & *Beautiful Chaos*):** Lightweight hinged 2-triangle/4-triangle gold-filigree wings flapping cleanly in vertex shader (`sin(uTime)` wing fold).

---

## 3. Post-Processing Budget (Selective & Capped)

- **Bloom (Subtle Only):** Selective mipmap bloom (`luminanceThreshold: 0.92`, `intensity: 0.28`) targeting firefly cores, lantern rims, and gold hairlines—never blowing out faces in photos.
- **Film Grain & Vignette:** Lightweight single-pass screen vignette + organic temporal grain (eliminating the CSS `body::after` edge-flicker bug completely inside WebGL).
- **Mobile Tiering:** Disable multisample MSAA/Bloom on low-DPR or `saveData` devices, relying on native shader glow.
