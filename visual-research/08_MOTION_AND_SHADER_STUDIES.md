# Shader, Material & Motion Experiments (148 References, 14 Deeply Inspected)

> **Scope & Verification Basis:** This study analyzes the **148 verified references** categorized under **Shader / Material / Motion** (alongside select cross-category WebGPU/TSL and refractive glass case studies) drawn from the 1,780-reference deduplicated Avi Gallery corpus (`1,684` verified via HTTP 200 or official API; `96` listing-verified/target-blocked; `160` deeply inspected across all categories). Because Chrome DevTools remote debugging was disabled in the collection environment (`live_websites_interacted_via_chrome = 0`), technical findings derive from **HTTP 200 source/HTML inspection** (`841` live pages corpus-wide, including Three.js `.html` source graphs and Codrops markup/text) and **Vimeo Staff Picks RSS metadata**.

---

## 1. Executive Thesis: Shader Craft in Service of Victorian Memory

Across the **148 Shader / Material / Motion** references, creative-web engineering divides into two distinct currents: **Three.js post-processing and WebGPU/TSL compute primitives** (93 live experiments) and **Codrops painterly, optical, and tactile material studies** (45 articles/demos), supplemented by **10 Vimeo linear motion references**.

For **Avi Gallery**, a Victorian 3D memory sanctuary, raw shader spectacle is counterproductive. Heavy chromatic aberration (`AVI-REF-0463`), halftone dots (`AVI-REF-0475`), or aggressive afterimage smearing (`AVI-REF-0464`) quickly devolve into contemporary cyber-editorial noise that destroys the legibility of antique portraits, gilded brass plates, and handwritten letters. The highest-value shader and motion patterns in this corpus do the opposite: they **stabilize painterly brushstrokes during camera travel** (`AVI-REF-0604`), **unify heterogeneous 3D assets under emotional 3D LUT color grading** (`AVI-REF-0465`), **use talismanic objects to bridge dual realities** (`AVI-REF-0602`, `AVI-REF-0467`), **render aged ink, mineral patina, and folding vellum procedurally** (`AVI-REF-0641`, `AVI-REF-0659`, `AVI-REF-0635`), and **isolate bloom, depth-of-field, and glass refraction strictly to focal keepsakes** (`AVI-REF-0468`, `AVI-REF-0486`, `AVI-REF-0531`, `AVI-REF-0651`).

---

## 2. Corpus Taxonomy & Deep-Inspection Leaderboard (14 of 148)

### 2.1 Platform & Format Distribution (`Shader / Material / Motion`)

| Platform | Total Verified | Format Breakdown | Primary Research Value for Avi Gallery |
|---|---:|---|---|
| **Three.js Examples** | 93 | 93 `Live WebGL/WebGPU experiment` | Production `EffectComposer` pass chains, WebGL2/WebGPU `tsl` nodes, `LUTPass`, `UnrealBloomPass`, `RenderTransitionPass`, GPU particles |
| **Codrops** | 45 | 44 `Technical tutorial / case study`, 1 `Interactive prototype / demo` (`AVI-REF-0633`) | Painterly Kuwahara stabilization, dual-world shard navigation, procedural patina/ink/paper shaders, WebGPU cloth & glass |
| **Vimeo** | 10 | 10 `Motion study / film reference (Vimeo)` | Linear narrative pacing and sensory-object memory triggers (explicitly excluded as real-time shader blueprints) |
| **Total** | **148** | **14 Deeply Inspected** | **Full-stack shader, material, post-processing, and motion architecture** |

### 2.2 Complete Deep-Inspection Leaderboard (`Shader / Material / Motion`)

Scores reflect the 8-axis rubric (`Visual`, `Artistic`, `Spatial`, `Interaction`, `Story`, `Feasibility`, `Memory`, `Victorian`, each 1–10) from the verified `shader_material_motion.md` dossier.

| Ref ID | Title & Creator | Platform | Avg | Vis | Art | Spa | Int | Sto | Fea | Mem | Vic | Core Takeaway for Avi Gallery | Link |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| `AVI-REF-0604` | **What the Rain Saw: A City Frozen in a Single Second, Painted Live in the Browser** — *Canberk Polat* | Codrops | **8.38** | 9 | 9 | 8 | 7 | 9 | 7 | 9 | 9 | Camera-stabilized directional stroke + Kuwahara underpainting for painterly tableaux | [Source](https://tympanus.net/codrops/2026/12/02/what-the-rain-saw/) |
| `AVI-REF-0602` | **Sites for Waking, Worlds for Dreaming: Daiki Fujita Portfolio 2026** — *Daiki Fujita* | Codrops | **8.00** | 8 | 8 | 8 | 7 | 9 | 7 | 10 | 7 | "One Object, Two Worlds" talismanic memory shard bridging curated view & 3D dream | [Source](https://tympanus.net/codrops/2026/12/09/daiki-fujita-portfolio-2026/) |
| `AVI-REF-0465` | **three.js webgl - 3d luts** — *Three.js Contributors (mrdoob/three.js)* | Three.js Examples | **7.62** | 6 | 8 | 6 | 7 | 8 | 9 | 8 | 9 | `LUTPass` + `UltraHDRLoader` IBL + `OutputPass` for instant candlelit/sepia mood shifts | [Source](https://threejs.org/examples/#webgl_postprocessing_3dlut) |
| `AVI-REF-0467` | **three.js webgl - scenes transition** — *Three.js Contributors (mrdoob/three.js)* | Three.js Examples | **7.50** | 7 | 6 | 7 | 6 | 9 | 8 | 9 | 8 | `RenderTransitionPass` + `TWEEN` mask dissolves between rooms or temporal eras | [Source](https://threejs.org/examples/#webgl_postprocessing_transition) |
| `AVI-REF-0603` | **Directing a Free Fall: A Glass Avatar, a Helix of Work and a Hidden Pixel Game for 6G Studio** — *Evan Fasquelle* | Codrops | **7.12** | 8 | 7 | 8 | 7 | 7 | 8 | 6 | 6 | Vertical helical gallery around a refractive glass centerpiece (skip retro pixel game) | [Source](https://tympanus.net/codrops/2026/12/04/6g-studio-portfolio/) |
| `AVI-REF-0464` | **three.js webgl - postprocessing - afterimage** — *Three.js Contributors (mrdoob/three.js)* | Three.js Examples | **7.00** | 7 | 6 | 4 | 6 | 8 | 9 | 9 | 7 | `AfterimagePass` temporal persistence for spectral memory echoes during transitions | [Source](https://threejs.org/examples/#webgl_postprocessing_afterimage) |
| `AVI-REF-0605` | **Sliding Tiles, a Sticky Note in the Wind and a Clock Full of Shapes: Building Loopsii** — *Stas Bondar* | Codrops | **6.25** | 7 | 7 | 5 | 7 | 6 | 8 | 5 | 5 | Wind-flutter paper motion & WebGPU clockwork shapes (adaptable to letters/pocket watches) | [Source](https://tympanus.net/codrops/2026/11/28/loopsii/) |
| `AVI-REF-0466` | **three.js webgl - postprocessing backgrounds** — *Three.js Contributors (mrdoob/three.js)* | Three.js Examples | **5.88** | 4 | 5 | 5 | 7 | 5 | 9 | 6 | 6 | `ClearPass`, `TexturePass`, `CubeTexturePass` compositing behind PBR vitrine objects | [Source](https://threejs.org/examples/#webgl_postprocessing_backgrounds) |
| `AVI-REF-1772` | **SULAIMANI by Vinnie Ann Bose** — *Vimeo Staff Picks Filmmaker / Motion Artist* | Vimeo | **5.88** | 7 | 8 | 4 | 1 | 9 | 5 | 9 | 4 | Sensory ritual (shared meal/tableware) unlocking buried personal history | [Source](https://vimeo.com/channels/staffpicks/1250077978) |
| `AVI-REF-1775` | **The Boys and the Bees** — *Vimeo Staff Picks Filmmaker / Motion Artist* | Vimeo | **5.88** | 6 | 8 | 4 | 1 | 9 | 5 | 9 | 5 | Tactile homestead & apiary rituals as warm, intergenerational heirloom anchors | [Source](https://vimeo.com/channels/staffpicks/1252536313) |
| `AVI-REF-0463` | **three.js webgl - postprocessing** — *Three.js Contributors (mrdoob/three.js)* | Three.js Examples | **5.62** | 6 | 5 | 4 | 6 | 5 | 9 | 6 | 4 | Canonical `EffectComposer` -> `RenderPass` -> `ShaderPass` -> `OutputPass` chain (avoid glitch/halftone) | [Source](https://threejs.org/examples/#webgl_postprocessing) |
| `AVI-REF-1773` | **How's Archie?** — *Vimeo Staff Picks Filmmaker / Motion Artist* | Vimeo | **5.00** | 6 | 7 | 3 | 1 | 8 | 5 | 8 | 2 | Bittersweet shared keepsakes framing memory captions (non-interactive film only) | [Source](https://vimeo.com/channels/staffpicks/1253730611) |
| `AVI-REF-1774` | **Field of Vision - Free Lyric** — *Vimeo Staff Picks Filmmaker / Motion Artist* | Vimeo | **4.38** | 6 | 7 | 2 | 1 | 7 | 5 | 6 | 1 | Retrospective archival framing; incompatible contemporary documentary tone | [Source](https://vimeo.com/channels/staffpicks/1243207212) |
| `AVI-REF-0601` | **Less Noise, More Good Stuff: Introducing Codrops Discover** — *Manoela Ilic* | Codrops | **3.62** | 3 | 5 | 1 | 3 | 3 | 10 | 2 | 2 | Editorial WordPress announcement hub; useful discovery feed, not a 3D visual reference | [Source](https://tympanus.net/codrops/2026/12/10/introducing-discover/) |

---

## 3. Camera-Stabilized Painterly Shaders (`AVI-REF-0604`)

### 3.1 Why Painterly Shaders Normally Break in 3D

Screen-space oil-painting filters—most notably isotropic or anisotropic Kuwahara passes—typically suffer from severe **temporal swimming** ("shower-door effect") whenever the camera translates or orbits through a 3D scene: brushstroke orientations flicker as screen-space pixel neighborhoods shift across geometry silhouettes.

### 3.2 Synthesis of *What the Rain Saw* (`AVI-REF-0604`)

**What the Rain Saw: A City Frozen in a Single Second, Painted Live in the Browser** (`AVI-REF-0604`, Canberk Polat, Codrops, **8.38/10**; Visual `9`, Artistic `9`, Memory `9`, Victorian `9`) directly solves this failure mode in Three.js and GLSL. As documented in the inspected Codrops case study:

- **Core Architecture ("A Painting That Holds Still While You Move"):** A 3D urban scene suspended in a single rainy second is rendered live in WebGL/Three.js (`Three.js`, `GLSL`, `WebGL`, `WebGPU`, `GSAP`, `Lenis` tokens observed in HTML).
- **Two-Stage Painterly Pipeline:**
  1. **Directional Stroke Reading ("Reading the Direction of Every Stroke"):** Computes local structure/orientation vectors so brush ellipses align coherently with underlying surface contours rather than arbitrary screen axes.
  2. **Kuwahara Underpainting ("Kuwahara, the Underpainting"):** Applies a stabilized Kuwahara sector filter as an underpainting pass so the viewer can move through a tactile oil canvas without brushstrokes boiling or detaching from geometry.
- **Related Painterly & Narrative Studies in Corpus:** Canberk Polat's companion browser webfilm **Chasing the Moment** (`AVI-REF-0625`, Three.js + GLSL + GSAP + Lenis) and Ming Jyun Hung's **Still: From Akira to Ink Wash, Building a Generative Garden in WebGPU** (`AVI-REF-0638`) reinforce how directional brushwork and ink-wash tonality turn real-time 3D spaces into living paintings rather than sterile PBR renders.

### 3.3 Application & Strict Guardrail for Avi Gallery

- **Where to Apply:** Use stabilized anisotropic Kuwahara filtering selectively for **transitional dream tableaux**, **rain-streaked conservatory windows**, or **distant memory vistas** where stepping inside a living Victorian oil painting heightens emotional resonance.
- **Where to Forbid It (`AVI-REF-0604` Q10):** **Never** apply full-frame Kuwahara painterly filtering across close-up archival inspections—legible handwritten letters, family daguerreotypes, botanical copperplate engravings, or engraved brass museum plaques require crisp texel fidelity. Gate painterly strength by camera mode or spatial zone (`uPainterlyWeight` interpolating toward `0.0` during artifact inspection).

---

## 4. Dual-World Talismanic Transitions & Temporal Dissolves (`AVI-REF-0602` & `AVI-REF-0467`)

### 4.1 "One Object, Two Worlds" (`AVI-REF-0602`)

**Sites for Waking, Worlds for Dreaming: Daiki Fujita Portfolio 2026** (`AVI-REF-0602`, Daiki Fujita, Codrops, **8.00/10**; Memory `10`, Story `9`) establishes an ideal structural paradigm for Avi Gallery's memory architecture:

- **Dual-Mode Staging:** Splits the experience into **The Waking World** (a structured, guided traversal led by a single **"memory shard"**) and **The Dreaming World** (an open, navigable 3D space where visitors actively move to reclaim works).
- **Talismanic Continuity:** Rather than teleporting the visitor via jarring hard cuts or modal popups, **one recurring physical object** anchors both realities. In Avi Gallery, a Victorian keepsake—such as the hinged velvet-lined portrait and hair-ornament case in `AVI-REF-1048` (Cleveland Museum of Art, `8.00/10`) or an heirloom key fragment (`AVI-REF-0261`, *The Manor*, `8.88/10`)—serves as that shared talisman: calm and curated on a parlor table in the Waking gallery, then opening into an expansive 3D memory room when activated.
- **Anti-Pattern (`AVI-REF-0602` Q10):** Do not gate core biographical memories behind punishing game loops or strip the 3D dream down to cold modern portfolio minimalism.

### 4.2 Scene-Transition & Persistence Primitives (`AVI-REF-0467`, `AVI-REF-0464`)

To execute dual-world transitions cleanly on the GPU, the Three.js examples corpus provides two complementary post-processing primitives:

1. **`RenderTransitionPass` Cross-Scene Morphing (`AVI-REF-0467` — *three.js webgl - scenes transition*, `7.50/10`, Story `9`, Memory `9`):**
   - **Verified Stack:** `WebGLRenderer`, `EffectComposer`, `RenderTransitionPass`, `OutputPass`, `InstancedMesh`, and `TWEEN` (`tween.module.js`) per `webgl_postprocessing_transition.html`.
   - **Mechanism:** Renders two distinct 3D scenes concurrently and blends them through a grayscale transition mask texture using thresholded wipes. For Avi Gallery, replacing geometric demo wipes with **ink-blot, wet-collodion, or burnt-parchment threshold masks** turns room-to-room or daylight-to-candlelight shifts into organic memory dissolves.
   - **GPU Budget Rule (`AVI-REF-0467` Q10):** Rendering two heavy rooms simultaneously at full resolution spikes frame times; mount and render the destination scene **only** during the active `TWEEN` transition window (and drop resolution scale on mobile if needed), rather than keeping both scenes alive continuously. Also replace `lil-gui` debug triggers with spatial doorway portals (`AVI-REF-0180` *Wiro*) or talisman clicks.

2. **`AfterimagePass` Spectral Persistence (`AVI-REF-0464` — *three.js webgl - postprocessing - afterimage*, `7.00/10`, Memory `9`):**
   - **Verified Stack:** `WebGLRenderer`, `EffectComposer`, `RenderPass`, `AfterimagePass`, `OutputPass` per `webgl_postprocessing_afterimage.html`.
   - **Mechanism:** Retains a decaying feedback buffer across frames, producing ghostly temporal trails. At restrained persistence (`damp` kept modest and paired with smooth camera velocity), it evokes Victorian phantasmagoria and fading recollection during era transitions.
   - **Legibility Guardrail (`AVI-REF-0464` Q10):** Disable or clamp `AfterimagePass` whenever readable typography, brass labels, or OrbitControls inspection are active, and strip `lil-gui` overlays from production builds.

---

## 5. Real-Time 3D LUT Color Grading & Three.js Post-Processing Pipeline (`AVI-REF-0465` & Corpus)

### 5.1 3D LUT Emotional Color Grading (`AVI-REF-0465` & `AVI-REF-0544`)

**three.js webgl - 3d luts** (`AVI-REF-0465`, Three.js Contributors, **7.62/10**; Artistic `8`, Feasibility `9`, Memory `8`, Victorian `9`) demonstrates the single highest-ROI atmospheric unifier in the Three.js corpus:

- **Verified Stack:** `WebGLRenderer`, `EffectComposer`, `RenderPass`, `LUTPass`, `OutputPass`, `GLTFLoader`, `UltraHDRLoader`, and `OrbitControls` per `webgl_postprocessing_3dlut.html`.
- **Why It Matters for Avi Gallery:** A Victorian gallery mixes heterogeneous assets—scanned archival keepsakes (`AVI-REF-0830`), modeled parlor furniture (`AVI-REF-0860`), photographic plates (`AVI-REF-0972`), and procedural shaders. Lit via `UltraHDRLoader` image-based lighting and graded through `LUTPass` before `OutputPass` tone mapping, disparate materials snap into a cohesive photographic mood.
- **WebGPU Parity (`AVI-REF-0544` — *three.js webgpu - color grading*):** Demonstrates the same color-grading pipeline natively in `WebGPURenderer` + `MeshStandardMaterial` + `tsl`, ensuring forward compatibility if Avi Gallery targets WebGPU with WebGL2 fallback.
- **Calibration Rule (`AVI-REF-0465` Q10):** Never apply heavy, contrast-crushing LUT presets to dark mahogany or velvet Victorian interiors; blend LUT intensity conservatively (`< 1.0`) and calibrate shadow roll-off alongside `OutputPass` tone mapping so shadow detail in dark rooms remains readable.

### 5.2 Complete Three.js Post-Processing Pass Matrix for Avi Gallery

Across the 93 Three.js Examples in `Shader / Material / Motion` (plus `AVI-REF-0579` and `AVI-REF-1698`), the corpus documents exact pass capabilities and boundaries:

| Effect Domain | Verified Ref ID(s) | Inspected API / Modules | Avi Gallery Role | Guardrails & Anti-Patterns |
|---|---|---|---|---|
| **3D LUT Color Grading** | `AVI-REF-0465`, `AVI-REF-0544` | `LUTPass`, `UltraHDRLoader`, `OutputPass` (`WebGL`); `WebGPURenderer`, `tsl` (`WebGPU`) | Instant emotional grading across rooms: warm candlelit amber, faded sepia, cool moonlight | Avoid shadow-crushing LUTs in dark interiors (`AVI-REF-0465` Q10) |
| **Depth-of-Field / Bokeh** | `AVI-REF-0468` (`webgl_postprocessing_dof2`) | `WebGLRenderer`, `ShaderMaterial`, `Raycaster` (and Three.js `BokehPass` family) | Rack focus dynamically onto the raycast-selected keepsake while softly defocusing parlor depth | Never blur active caption text or UI overlays; animate focal distance smoothly |
| **Selective Bloom** | `AVI-REF-0484`, `AVI-REF-0486`, `AVI-REF-0579` | `EffectComposer`, `UnrealBloomPass`, `ShaderMaterial`, `MeshStandardMaterial` | Restrict `UnrealBloomPass` strictly to candle flames, gaslight sconces, and glowing memory wisps (`AVI-REF-0486`) | Avoid global unmasked bloom (`AVI-REF-0484`), which washes out oil paintings and parchment |
| **Ambient Occlusion (GTAO / SSAO / SAO)** | `AVI-REF-0472`, `AVI-REF-0479`, `AVI-REF-0481` | `EffectComposer`, `PMREMGenerator`, `RoomEnvironment` (in `AVI-REF-0472` GTAO) | Ground carved Victorian moldings, floorboards, and tabletop props in soft crevice shadows | Prefer `GTAO` (`AVI-REF-0472`) over noisy legacy `SSAO` (`AVI-REF-0481`); tune radius to room scale |
| **Volumetric Godrays** | `AVI-REF-0469` | `EffectComposer`, `MeshStandardMaterial`, `GLTFLoader` | Dust-filled shafts of moonlight or late-afternoon sun through tall conservatory panes | Keep radial scatter subtle so dust shafts frame focal artifacts rather than obscuring them |
| **Screen Space Reflections (SSR)** | `AVI-REF-0485`, `AVI-REF-1698` | `EffectComposer`, `MeshStandardMaterial` (`WebGL`); `WebGPURenderer` (`AVI-REF-1698`) | Subtle specular reflections across waxed parquet floors, lacquered pianos, and glass vitrine bases | Restrict SSR roughness threshold to polished surfaces; fall back to planar/env reflections on mobile |
| **Layered Backdrops** | `AVI-REF-0466` | `ClearPass`, `TexturePass`, `CubeTexturePass`, `MeshStandardMaterial` | Layer archival painted skyboxes (`CubeTexturePass`) behind foreground 3D vitrines | **Never** pair static 2D `TexturePass` plates with free `OrbitControls` rotation (`AVI-REF-0466` Q10) |
| **Edge / Graphic Filters (Reject)** | `AVI-REF-0463`, `AVI-REF-0470`, `AVI-REF-0475`, `AVI-REF-0478`, `AVI-REF-0482`, `AVI-REF-0640` | `DotScreenShader`, `RGBShiftShader`, glitch/halftone/pixelation/Sobel/ASCII | Diagnostic/editorial reference only (except subtle vignette/grain in `ShaderPass`) | **Reject** `RGBShiftShader` glitch, `DotScreenShader` halftone, and pixelation in Victorian rooms (`AVI-REF-0463` Q10) |

---

## 6. WebGPU / TSL Materials: Physical Glass, Refraction & GPU Particle Fields

### 6.1 Physical Glass, Clearcoat & Optical Refraction

Victorian memory rooms rely heavily on **glass materiality**—bell jars, daguerreotype cover-glasses, conservatory panes, apothecary bottles, and mahogany-framed vitrines. The corpus reveals a pragmatic split between **physically based transmission/backdrop sampling** and **lightweight shader-faked refraction**:

1. **Three.js Physical & WebGPU/TSL Optical Primitives:**
   - **Clearcoat & Physical Materials:** `AVI-REF-0531` (`webgl_tsl_clearcoat`, `WebGLRenderer` + `tsl`) models lacquered wood and varnished oil paintings, while `AVI-REF-0575` (`webxr_vr_sandbox`) demonstrates `MeshPhysicalMaterial` in real-time rendering.
   - **WebGPU Backdrop & Caustics:** `AVI-REF-0534` (`webgpu_backdrop`), `AVI-REF-0535` (`webgpu_backdrop_area`), `AVI-REF-0536` (`webgpu_backdrop_water`), and `AVI-REF-0541` (`webgpu_caustics`, using `WebGPURenderer`, `MeshStandardMaterial`, `GLTFLoader`, `tsl`, `Fn`) provide native TSL backdrop-buffer sampling for real-time refraction, frosted-glass blur, and projected water/glass caustics.
   - **Soft Shadows & Lightmaps (`AVI-REF-0516`, `AVI-REF-0518`, `AVI-REF-0528`):** Pairing `webgl_shadowmap_pcss` (`AVI-REF-0516`) or progressive lightmap accumulation (`AVI-REF-0518`) with TSL shadow maps (`AVI-REF-0528`) prevents harsh razor-edged shadows around glass and brass props.

2. **Codrops Refractive & Shader-Faked Glass Studies:**
   - **Infinite Liquid Glass & TSL Refraction (`AVI-REF-0651`):** Filip Kantedal's *Building an Infinite Liquid Glass Grid with Three.js, WebGPU, and TSL* (Codrops) documents real-time liquid glass and media refraction built directly in Three.js + WebGPU + TSL.
   - **Shader-Faked Frosted Glass (`AVI-REF-0673`):** Sujen Phea's *Building an Endless Interactive Glass Xylophone with Three.js* (Codrops) demonstrates how **faking frosted glass entirely in the shader** alongside instancing avoids costly multi-pass transmission render targets when dozens of glass surfaces share the viewport.
   - **Prism & Portal Glass (`AVI-REF-0668`, `AVI-REF-0603`, `AVI-REF-0690`, `AVI-REF-0721`):** Matias Gonzalez Fernandez (`AVI-REF-0668`, Vercel's Prism with `vgpu`) explores adaptive glass rendering; Evan Fasquelle (`AVI-REF-0603`, `7.12/10`) anchors a helical gallery around a refractive 3D glass avatar; Haoqi (`AVI-REF-0690`, `7.38/10`) syncs custom GLSL glass shaders with DOM captions via one unified pointer/scroll clock; Yuri Artiukh (`AVI-REF-0721`) pairs a 3D glass portal card with Gaussian Splatting in React Three Fiber.

**Engineering Recommendation for Avi Gallery:** Use full `MeshPhysicalMaterial` transmission or TSL `Backdrop` refraction (`AVI-REF-0534`, `AVI-REF-0651`) **only** for the single currently inspected hero keepsake (locket, bell jar, crystal lens), and use lightweight **shader-faked Fresnel + subtle environment reflection** (`AVI-REF-0673`) on background display cabinets to preserve 60 fps.

### 6.2 GPU Particle Fields, Volumetric Perlin Noise & Curl-Noise Advection

Rather than updating dust motes or weather particles on the CPU, the corpus provides both **WebGL2 custom-attribute/GPGPU** and **WebGPU TSL compute (`Fn`)** foundations:

- **WebGL Buffer & GPGPU Particle Systems:** `AVI-REF-0487` (`webgl_buffergeometry_custom_attributes_particles`), `AVI-REF-0494` (`webgl_buffergeometry_instancing_billboards`), `AVI-REF-0499`, `AVI-REF-0505`, `AVI-REF-0506`, `AVI-REF-0508`, `AVI-REF-0510` (`webgl_gpgpu_water`), and `AVI-REF-0512` (`webgl_gpgpu_protoplanet`) establish custom per-particle attributes, instanced billboards, and ping-pong GPGPU simulation textures.
- **3D Perlin Volume Noise (`AVI-REF-0522`, `AVI-REF-0524`, `AVI-REF-0529`):** `AVI-REF-0529` (`webgl_volume_perlin`) and `AVI-REF-0524` (`webgl_texture3d_partialupdate`) implement 3D Perlin noise fields and volumetric cloud/mist sampling in WebGL2 (`ShaderMaterial`, `RawShaderMaterial`, `glsl`).
- **WebGPU / TSL Compute Simulations (`AVI-REF-0547`–`0554`):**
  - `AVI-REF-0549` (`webgpu_compute_particles`) and `AVI-REF-0554` (`webgpu_compute_points`): GPU-resident storage buffers updated via `tsl` `Fn` compute shaders with `Raycaster` pointer interaction.
  - `AVI-REF-0550` (`webgpu_compute_particles_fluid`), `AVI-REF-0552` (`webgpu_compute_particles_snow`), and `AVI-REF-0553` (`webgpu_compute_particles_rain`, paired with `MeshStandardMaterial` ground response): physically advected atmospheric particle fields, echoed in Brice Deguigne's Three.js/WebGPU particle rain portfolio (`AVI-REF-0607`).
- **Curl-Noise Synthesis for Avi Gallery:** Combining the **3D Perlin noise volume math** (`AVI-REF-0529`) with **WebGPU `tsl` `Fn` compute kernels** (`AVI-REF-0549`, `AVI-REF-0550`)—computing the finite-difference curl ($\nabla \times \Psi$) of a 3D noise potential—produces divergence-free **curl-noise particle advection**. In Avi Gallery, this drives sunlit dust motes swirling around candlelit vitrines, drifting hearth embers, and responsive rain outside conservatory glass (`AVI-REF-0553`) without clumping or CPU bottlenecks.

---

## 7. Codrops GLSL Patina, Procedural Ink, Paper & Cloth Techniques

A signature strength of the Codrops subset (45 entries in `Shader / Material / Motion`, plus cross-category shader tutorials) is **tactile surface patina**—making digital geometry feel weathered, printed, inked, folded, or woven rather than plastic PBR.

### 7.1 Procedural Patina, Ink & Archival Grain Matrix

| Ref ID | Title & Creator | Tech Signatures | Procedural Technique | Avi Gallery Material Translation |
|---|---|---|---|---|
| `AVI-REF-0641` | **Building a Procedural & Organic Texture Shader with Three.js and TSL** — *Propagande* (`7.62/10`, Vic `9`) | `Three.js`, `WebGPU`, `TSL`, `GSAP`, `GLSL/Shaders` | Drifting Voronoi shapes, procedural cross-hatching, film grain, gradient maps, vertex-anchored noise | **Antique engravings, aged parchment, and ink-wash murals** (never distort recognizable human portraits per Q10) |
| `AVI-REF-0659` | **Old Specimens, New Pixels: Designing the Mineral Collection with Shaders** — *Stephanie Bruce* | `Three.js`, `WebGL`, `WebGPU`, `GLSL/Shaders` | Dithering, halftone, and layered mineral grain shaders on specimen posters | **Tarnished copper/verdigris patina, oxidized brass plaques, and natural-history specimen plates** |
| `AVI-REF-0657` | **From One Drop of Blue Ink to a Complete Brand** — *Darius Dan* | `Three.js`, `WebGL`, `WebGPU`, `GLSL/Shaders` | Ink-drop dispersion, pigment bleed, and organic procedural patterns | **Fountain-pen ink bleeds on Victorian stationery and diary marginalia** |
| `AVI-REF-0638` | **Still: From Akira to Ink Wash, Building a Generative Garden in WebGPU** — *Ming Jyun Hung* | `Three.js`, `WebGL`, `WebGPU`, `GSAP`, `GLSL/Shaders` | Procedural ink-wash shading and generative botanical growth in WebGPU | **Conservatory foliage, pressed-flower memory echoes, and calligraphic vignette borders** |
| `AVI-REF-0635` | **Building an Interactive Crumpled Paper Effect with Houdini VAT and Three.js** — *Toi Nagasawa* | `Three.js`, `WebGL`, `WebGPU`, `GSAP`, `GLSL/Shaders` | Baked Houdini Vellum cloth/paper simulation via **Vertex Animation Textures (VAT)** + `cannon-es` | **Unfolding crumpled letters, creased telegrams, and tactile desk ephemera** at low runtime cost |
| `AVI-REF-0645` | **Real Folds, Real Fire: Building a React Library for Sheets That Bend and Burn** — *Noor Mtir* | `Three.js`, `WebGL`, `WebGPU`, `GSAP`, `Lenis`, `GLSL/Shaders` | 3D geometry sheets that fold, roll, peel, and burn procedurally | **Page-turning diary folios and ember-edge memory dissolve transitions** |
| `AVI-REF-0658` | **An Infinite Carousel of Cloth Posters with WebGPU** — *Jesper Landberg* | `Three.js`, `WebGL`, `WebGPU`, `GSAP`, `GLSL/Shaders` | WebGPU cloth-drape simulation (`AVI-REF-0548` compute cloth parallel) synced to scroll | **Velvet parlor drapes, hanging tapestries, and billowing lace curtains** |
| `AVI-REF-0615` | **Juan Mora Romero ’26: An Endless Lab, a Channel Split and Posters That Move Like Cloth** — *Juan Mora Romero* | `Three.js`, `WebGL`, `WebGPU`, `GSAP`, `GLSL/Shaders` | React Three Fiber wind-blown cloth meshes + chromatic channel split | Use cloth vertex displacement for **hanging archival banners**; omit RGB channel split |
| `AVI-REF-0618` | **Designing in Paper as a Developer: Taking Paper Shaders off the Background** — *Jesper Landberg* | `Three.js`, `WebGL`, `WebGPU`, `GSAP`, `GLSL/Shaders` | Porting Paper shaders to WebGPU so shaders run directly on individual UI/DOM elements | **Subtle aged-paper edge grain and deckle borders on DOM archival captions** |
| `AVI-REF-0623` | **Typography That Leaves a Trace: Building Scroll-Driven Ghost Trails with GSAP** — *Robert Aperios* | `Three.js`, `WebGL`, `WebGPU`, `GSAP`, `GLSL/Shaders` | Scroll-driven typographic ghost trails | **Faint, ephemeral whispered-memory headers** during slow room transitions (keep body copy static & sharp) |

### 7.2 Evaluating the Vimeo Film Studies (`AVI-REF-1771`–`1780`) & Editorial Hubs (`AVI-REF-0601`)

The 4 deeply inspected Vimeo Staff Picks—*SULAIMANI* (`AVI-REF-1772`, `5.88/10`), *The Boys and the Bees* (`AVI-REF-1775`, `5.88/10`), *How's Archie?* (`AVI-REF-1773`, `5.00/10`), and *Field of Vision - Free Lyric* (`AVI-REF-1774`, `4.38/10`)—contain **no verified WebGL, Three.js, or shader runtime stack** (`observed_tech_tokens` is empty; verified via Vimeo RSS feed). Their sole transferable value lies in **emotional choreography**: anchoring memories to ordinary sensory rituals (a shared teacup in `AVI-REF-1772`, tending bees and restoring a homestead in `AVI-REF-1775`). They must **never** be cited as evidence of real-time shader feasibility or emulated via unskippable full-screen video cutscenes. Similarly, *Introducing Codrops Discover* (`AVI-REF-0601`, `3.62/10`) is an editorial discovery index, not a spatial or shader blueprint.

---

## 8. Recommended Shader, Material & Motion Stack for Avi Gallery

The table below synthesizes the verified corpus into an actionable rendering specification for Avi Gallery's Victorian 3D memory rooms:

| Layer | Recommended Implementation | Verified Corpus Blueprint(s) | Performance & Aesthetic Guardrail |
|---|---|---|---|
| **1. Core Renderer & Shader Authoring** | `WebGPURenderer` + **TSL (`tsl`, `Fn`)** with automatic WebGL2 `EffectComposer` fallback | `AVI-REF-0528`–`0554`, `AVI-REF-0641`, `AVI-REF-0651` | Avoid writing duplicate GLSL/WGSL branches; author custom procedural patina & particle kernels in TSL |
| **2. Room Lighting & Grounding** | `UltraHDRLoader` IBL + `PMREMGenerator` + `GTAO` + soft shadows (`PCSS` / progressive lightmaps) | `AVI-REF-0465`, `AVI-REF-0472`, `AVI-REF-0516`, `AVI-REF-0518` | Avoid noisy legacy SSAO; keep dark mahogany & velvet shadows legible (`> #0D0B0A` floor) |
| **3. Emotional Color Grading** | Room-state **3D `LUTPass`** (Parlor Candlelight, Sepia Archive, Conservatory Moonlight) -> `OutputPass` | `AVI-REF-0465`, `AVI-REF-0544` | Calibrate LUT strength `< 0.75` alongside ACES/AgX tone mapping so dark corners do not crush |
| **4. Focal Optics & Selective Glow** | `Raycaster`-steered **DoF (`BokehPass` / `dof2`)** + **Selective `UnrealBloomPass`** on flames & wisps | `AVI-REF-0468`, `AVI-REF-0486` | Never bloom parchment or serif typography; smoothly ramp DoF out during free-walk navigation |
| **5. Patina, Ink & Tactile Ephemera** | TSL Voronoi/hatching/grain (`AVI-REF-0641`) + mineral dithering (`AVI-REF-0659`) + Houdini VAT paper (`AVI-REF-0635`) | `AVI-REF-0641`, `AVI-REF-0659`, `AVI-REF-0657`, `AVI-REF-0635`, `AVI-REF-0645` | Freeze ink drift on human portraits & fine engravings; use VAT over live soft-body physics on mobile |
| **6. Glass Vitrines & Bell Jars** | Hero keepsake: `MeshPhysicalMaterial` / TSL `Backdrop` refraction (`AVI-REF-0534`, `0651`); Background cabinets: shader-faked Fresnel (`AVI-REF-0673`) | `AVI-REF-0531`, `AVI-REF-0534`, `AVI-REF-0541`, `AVI-REF-0575`, `AVI-REF-0651`, `AVI-REF-0673` | Never run full transmission render passes on dozens of background vitrine panes simultaneously |
| **7. Dust Motes & Weather** | WebGPU `tsl` `Fn` compute particles advected by 3D Perlin **curl noise** ($\nabla \times \Psi$) + `webgpu_compute_particles_rain` | `AVI-REF-0529`, `AVI-REF-0549`, `AVI-REF-0550`, `AVI-REF-0553`, `AVI-REF-0607` | Cap active dust particles dynamically (`2k–8k` desktop, `500–1.5k` mobile); keep motion slow (`0.05–0.15 m/s`) |
| **8. Dual-World Transitions** | Talismanic shard/locket trigger (`AVI-REF-0602`, `1048`) + `RenderTransitionPass` (`TWEEN` ink/vellum mask) + optional stabilized Kuwahara tableau (`AVI-REF-0604`) | `AVI-REF-0602`, `AVI-REF-0467`, `AVI-REF-0604`, `AVI-REF-0464` | Mount dual scenes **only** during active transition (`AVI-REF-0467` Q10); zero Kuwahara blur on archival text |
| **9. DOM / WebGL Sync** | Single unified Lenis + GSAP scroll/pointer clock driving both Three.js camera/shaders and HTML archival plaques | `AVI-REF-0604`, `AVI-REF-0616`, `AVI-REF-0690` | Never expose `lil-gui`, `Stats`, or cyberpunk `RGBShiftShader` / `DotScreenShader` artifacts (`AVI-REF-0463`) |


---

## Verified Deep-Inspection & Corpus Appendix


### Deeply Inspected References in Shader / Material / Motion (14 of 148 total verified)

#### `AVI-REF-0604` — What the Rain Saw: A City Frozen in a Single Second, Painted Live in the Browser *(Score: 8.38/10)*
- **Creator / Studio:** Canberk Polat | **Platform:** Codrops | **Date:** 2026-12-02 | **Format:** Technical tutorial / case study
- **URL:** [https://tympanus.net/codrops/2026/12/02/what-the-rain-saw/](https://tympanus.net/codrops/2026/12/02/what-the-rain-saw/) | **Preview:** [Image](https://tympanus.net/codrops/wp-content/uploads/2026/11/03-girl-umbrella.png)
- **Evidence:** Codrops article; keywords: three.js, glsl | Live HTML signatures: Three.js, WebGL, WebGPU, GSAP, Lenis, GLSL/Shaders
- **Scores:** Visual `9` · Artistic `9` · Spatial `8` · Interaction `7` · Story `9` · Feasibility `7` · Memory `9` · Victorian `9`
1. **Visual composition:** Documented as a real-time browser oil painting depicting a city frozen in a single rainy second, driven by directional stroke analysis and an underpainting pass. Exact color grading is not shown in the text snippet.
2. **Spatial architecture:** Presents a 3D urban scene suspended in one frozen moment so the viewer can move through a coherent painted world. The inspected URL is a Codrops technical case study detailing its shader architecture.
3. **Visitor interaction:** Documents an interactive 3D painterly scene designed to "hold steady in motion" as the user moves, backed by Three.js, GLSL, GSAP, and Lenis tokens in the record. The Codrops article itself presents this as an editorial breakdown.
4. **Camera behavior:** Engineered specifically so camera movement does not cause painterly brushstrokes to swim ("A Painting That Holds Still While You Move"). Specific camera constraints or orbit limits are not printed in the excerpt.
5. **Depth & perspective:** Bridges 3D spatial perspective with a flat-feeling tactile oil canvas via directional stroke reading and a Kuwahara underpainting pass. Exact fog or lighting rigs are unconfirmed from the snippet.
6. **Media, object & text integration:** Treats the entire 3D scene as a unified painted canvas, explained in the Codrops article through technical headings ("Reading the Direction of Every Stroke", "Kuwahara, the Underpainting").
7. **Memorability:** Deeply evocative concept: a rain-frozen second painted live in WebGL/Three.js that remains painterly while the camera moves.
8. **Technical techniques:** Codrops technical case study (keywords: three.js, glsl) explicitly citing Three.js, GLSL, directional stroke reading, and a Kuwahara underpainting pass; observed_tech_tokens also list WebGL, WebGPU, GSAP, and Lenis alongside Codrops WordPress/jQuery script srcs.
9. **Worth learning:** Stabilizing anisotropic/Kuwahara oil-painting shaders under camera motion is a high-value technique for stepping inside painterly Victorian memory tableaux.
10. **Avoid copying:** Do not apply heavy painterly Kuwahara filtering across legible archival documents, portraits, or fine Victorian engravings where crisp detail is essential.

#### `AVI-REF-0602` — Sites for Waking, Worlds for Dreaming: Daiki Fujita Portfolio 2026 *(Score: 8.0/10)*
- **Creator / Studio:** Daiki Fujita | **Platform:** Codrops | **Date:** 2026-12-09 | **Format:** Technical tutorial / case study
- **URL:** [https://tympanus.net/codrops/2026/12/09/daiki-fujita-portfolio-2026/](https://tympanus.net/codrops/2026/12/09/daiki-fujita-portfolio-2026/) | **Preview:** [Image](https://tympanus.net/codrops/wp-content/uploads/2026/12/01-daiki-fujita-portfolio-hero.jpg)
- **Evidence:** Codrops article; keywords: webgl | Live HTML signatures: Three.js, WebGL, WebGPU, GSAP, Lenis, GLSL/Shaders
- **Scores:** Visual `8` · Artistic `8` · Spatial `8` · Interaction `7` · Story `9` · Feasibility `7` · Memory `10` · Victorian `7`
1. **Visual composition:** Framed as a Codrops case study exploring a dual-state composition titled "One Object, Two Worlds" ("The Waking World" and "The Dreaming World"). Specific palettes and typography of the live portfolio are not exposed in the article snippet beyond this conceptual contrast.
2. **Spatial architecture:** Contrasts a guided Awake traversal led by a single "memory shard" with an open 3D Dream space where visitors navigate to recover projects. Exact room bounds and spatial layouts are summarized conceptually rather than shown directly in the snippet.
3. **Visitor interaction:** While the Codrops URL itself is an editorial case study, it documents a verified interactive dual-mode portfolio combining guided shard-led reading with active 3D exploration to "win the work back." Observed HTML signatures include GSAP and Lenis alongside 3D graphics tokens.
4. **Camera behavior:** The Awake-versus-Dream split implies shifting between a structured, shard-guided presentation and free or goal-directed 3D traversal. Exact camera easing or FOV parameters are not detailed in the provided snippet.
5. **Depth & perspective:** Depth is anchored by placing one focal artifact ("One Object") across two contrasting realities, including a navigable "3D dream." Specific lighting, fog, or shader depth cues are not exposed in the snippet.
6. **Media, object & text integration:** Uses a recurring symbolic artifact ("memory shard") as both a narrative guide and a retrieval vessel for the portfolio works. In this record, that integration is presented through Codrops case-study headings and text.
7. **Memorability:** Highly memorable premise for a memory gallery: one central shard bridging waking curation and a 3D dream where memories must be reclaimed.
8. **Technical techniques:** Codrops technical case study (keywords: webgl) with observed_tech_tokens listing Three.js, WebGL, WebGPU, GSAP, Lenis, and GLSL/Shaders, while the sampled script srcs are Codrops WordPress/jQuery assets (jquery.js, cos.js).
9. **Worth learning:** The "One Object, Two Worlds" structure—using a single talismanic memory shard to bridge curated storytelling and 3D spatial exploration—maps directly to Avi Gallery.
10. **Avoid copying:** Avoid forcing visitors to unlock core memory narratives through difficult game loops or stripping the world down to cold modern portfolio minimalism.

#### `AVI-REF-0465` — three.js webgl - 3d luts *(Score: 7.62/10)*
- **Creator / Studio:** Three.js Contributors (mrdoob/three.js) | **Platform:** Three.js Examples | **Date:** Continuous (Three.js dev) | **Format:** Live WebGL/WebGPU experiment
- **URL:** [https://threejs.org/examples/#webgl_postprocessing_3dlut](https://threejs.org/examples/#webgl_postprocessing_3dlut) | **Preview:** [Image](https://raw.githubusercontent.com/mrdoob/three.js/dev/examples/screenshots/webgl_postprocessing_3dlut.jpg)
- **Evidence:** Inspected source webgl_postprocessing_3dlut.html: WebGLRenderer, EffectComposer, OrbitControls, GLTFLoader
- **Scores:** Visual `6` · Artistic `8` · Spatial `6` · Interaction `7` · Story `8` · Feasibility `9` · Memory `8` · Victorian `9`
1. **Visual composition:** Cinematic color-grading showcase applying 3D LUTs (LUTPass) to a GLTFLoader model lit with UltraHDRLoader environment lighting. Delivers cohesive tonal richness and photographic mood across the entire frame.
2. **Spatial architecture:** Object-centered 3D inspection stage illuminated by UltraHDR lighting rather than a multi-room interior. Demonstrates how global color grading unifies model materials and environment reflections.
3. **Visitor interaction:** Full OrbitControls camera inspection paired with interactive LUT switching via EffectComposer. Feels tactile and responsive for examining finely lit 3D artifacts.
4. **Camera behavior:** Smooth OrbitControls orbiting around the hero glTF artifact lets visitors inspect specular highlights and tonal shifts from every angle. Directly mirrors Avi Gallery's artifact close-up inspection mode.
5. **Depth & perspective:** UltraHDRLoader lighting and LUTPass tonal roll-off enhance material depth, shadow contrast, and atmospheric separation. Gives 3D objects authentic photographic weight.
6. **Media, object & text integration:** Integrates GLTFLoader 3D assets and UltraHDRLoader HDR environment maps seamlessly into the EffectComposer grading pipeline. Demonstrates production-ready asset and lighting integration.
7. **Memorability:** Highly memorable for its instant cinematic atmosphere—swapping a 3D LUT shifts mood from clinical render to warm archival cinema. Directly elevates emotional storytelling.
8. **Technical techniques:** Uses Three.js, WebGLRenderer, OrbitControls, GLTFLoader, UltraHDRLoader, EffectComposer, RenderPass, LUTPass, and OutputPass per webgl_postprocessing_3dlut.html.
9. **Worth learning:** Extremely worth learning for Avi Gallery: LUTPass enables instant Victorian color grading (warm candlelit amber, faded sepia, cool moonlight) across glTF heirlooms lit by UltraHDRLoader IBL.
10. **Avoid copying:** Avoid heavy, over-saturated LUT presets that crush shadow detail in dark Victorian interiors. Keep LUT intensity calibrated alongside OutputPass tone mapping.

#### `AVI-REF-0467` — three.js webgl - scenes transition *(Score: 7.5/10)*
- **Creator / Studio:** Three.js Contributors (mrdoob/three.js) | **Platform:** Three.js Examples | **Date:** Continuous (Three.js dev) | **Format:** Live WebGL/WebGPU experiment
- **URL:** [https://threejs.org/examples/#webgl_postprocessing_transition](https://threejs.org/examples/#webgl_postprocessing_transition) | **Preview:** [Image](https://raw.githubusercontent.com/mrdoob/three.js/dev/examples/screenshots/webgl_postprocessing_transition.jpg)
- **Evidence:** Inspected source webgl_postprocessing_transition.html: WebGLRenderer, EffectComposer, InstancedMesh
- **Scores:** Visual `7` · Artistic `6` · Spatial `7` · Interaction `6` · Story `9` · Feasibility `8` · Memory `9` · Victorian `8`
1. **Visual composition:** Dramatic cross-scene transition demo blending two distinct InstancedMesh-populated 3D worlds via RenderTransitionPass in EffectComposer. Uses thresholded wipe and dissolve masks for painterly scene morphing.
2. **Spatial architecture:** Maintains two separate 3D scenes simultaneously and composites them seamlessly during transitions. Directly models moving between distinct memory rooms or temporal eras in a gallery.
3. **Visitor interaction:** Live WebGL experiment with lil-gui parameters and TWEEN-driven automated transitions between scenes. Interaction focuses on triggering and tuning transition styles rather than free-roam exploration.
4. **Camera behavior:** Coordinates dual scene renders smoothly during RenderTransitionPass wipes while TWEEN governs transition timing. Can be paired with synchronized camera motion to bridge two rooms seamlessly.
5. **Depth & perspective:** Preserves full 3D depth in both source and destination scenes (InstancedMesh arrays) while blending them through screen-space transition masks. Creates a compelling illusion of one memory dissolving into another.
6. **Media, object & text integration:** Combines InstancedMesh 3D scenes with TWEEN animation, RenderTransitionPass, OutputPass, GUI, and Stats. No external text or GLTFLoader models are present in the snippet.
7. **Memorability:** Highly memorable—dissolving one entire 3D world into another via custom mask textures feels genuinely magical and narrative-rich. Strongly resonates with the emotional act of shifting between memories.
8. **Technical techniques:** Uses Three.js, WebGLRenderer, EffectComposer, RenderTransitionPass, OutputPass, InstancedMesh, TWEEN (tween.module.js), GUI, and Stats per webgl_postprocessing_transition.html.
9. **Worth learning:** Directly applicable to Avi Gallery: RenderTransitionPass + TWEEN provides a clean mechanism to dissolve between Victorian rooms, memory eras, or daylight/candlelight states using ink-blot or paper-burn masks.
10. **Avoid copying:** Avoid keeping two heavy scenes rendering simultaneously at full resolution longer than necessary during a transition, which spikes GPU cost. Replace lil-gui triggers with spatial thresholds or artifact interactions.

#### `AVI-REF-0603` — Directing a Free Fall: A Glass Avatar, a Helix of Work and a Hidden Pixel Game for 6G Studio *(Score: 7.12/10)*
- **Creator / Studio:** Evan Fasquelle | **Platform:** Codrops | **Date:** 2026-12-04 | **Format:** Technical tutorial / case study
- **URL:** [https://tympanus.net/codrops/2026/12/04/6g-studio-portfolio/](https://tympanus.net/codrops/2026/12/04/6g-studio-portfolio/) | **Preview:** [Image](https://tympanus.net/codrops/wp-content/uploads/2026/11/awwwards-cover.png)
- **Evidence:** Codrops article; keywords: three.js | Live HTML signatures: Three.js, WebGL, WebGPU, GSAP, GLSL/Shaders
- **Scores:** Visual `8` · Artistic `7` · Spatial `8` · Interaction `7` · Story `7` · Feasibility `8` · Memory `6` · Victorian `6`
1. **Visual composition:** Documented as a studio portfolio centered on a refractive 3D "Glass Avatar" surrounded by a vertical "Helix of Work." Exact lighting colors and typographic layouts are not detailed in the text snippet.
2. **Spatial architecture:** Arranges portfolio items along a vertical helical path paired with a "Free Fall" sequence and a hidden pixel-game side experience. The inspected URL is a Codrops case study documenting that spatial structure.
3. **Visitor interaction:** Documents interactive navigation through a 3D free fall, a project helix, and a hidden mini-game built with Three.js, though the Codrops page itself is an editorial breakdown. Specific scroll or pointer bindings are not shown in the snippet.
4. **Camera behavior:** The "Free Fall" premise implies a vertical downward camera trajectory sweeping past the central glass avatar and helical array. Exact scroll-to-camera interpolation is not documented in the snippet.
5. **Depth & perspective:** Spatial depth is driven by helical layering of works around a translucent glass centerpiece. Concrete environment-map or depth-of-field settings are not specified in the excerpt.
6. **Media, object & text integration:** Blends an AI-assisted 3D avatar (made in Meshy), spatialized portfolio nodes, and an embedded retro pixel game under structured case-study sections ("Tech Stack and Tools", "How the Direction Worked").
7. **Memorability:** Strong visual hook combining a central glass sculpture, a helical gallery of work, and a secret playable Easter egg.
8. **Technical techniques:** Codrops case study (keywords: three.js) explicitly citing Three.js and a 3D avatar built in Meshy; observed_tech_tokens include Three.js, WebGL, WebGPU, GSAP, and GLSL/Shaders, with Codrops WordPress/jQuery script srcs in the sample.
9. **Worth learning:** Organizing chronological works in a vertical helix around a glass centerpiece adapts naturally to a tall Victorian spiral gallery or glass-cloche reliquary.
10. **Avoid copying:** Avoid the hidden retro pixel mini-game trope and raw AI-generated mesh artifacts that would clash with Victorian craftsmanship and period immersion.

#### `AVI-REF-0464` — three.js webgl - postprocessing - afterimage *(Score: 7.0/10)*
- **Creator / Studio:** Three.js Contributors (mrdoob/three.js) | **Platform:** Three.js Examples | **Date:** Continuous (Three.js dev) | **Format:** Live WebGL/WebGPU experiment
- **URL:** [https://threejs.org/examples/#webgl_postprocessing_afterimage](https://threejs.org/examples/#webgl_postprocessing_afterimage) | **Preview:** [Image](https://raw.githubusercontent.com/mrdoob/three.js/dev/examples/screenshots/webgl_postprocessing_afterimage.jpg)
- **Evidence:** Inspected source webgl_postprocessing_afterimage.html: WebGLRenderer, EffectComposer
- **Scores:** Visual `7` · Artistic `6` · Spatial `4` · Interaction `6` · Story `8` · Feasibility `9` · Memory `9` · Victorian `7`
1. **Visual composition:** Dreamlike motion-trail aesthetic achieved by feeding RenderPass into AfterimagePass within EffectComposer. Creates ghostly temporal echoes that linger gracefully across frames.
2. **Spatial architecture:** Minimalist spatial staging designed to showcase temporal persistence rather than architectural complexity. Motion trails soften boundaries between foreground objects and background space.
3. **Visitor interaction:** Live WebGL experiment featuring lil-gui controls to tune afterimage persistence in real time. Direct spatial navigation is secondary to adjusting the temporal shader effect.
4. **Camera behavior:** Steady scene framing lets object motion and persistence trails accumulate cleanly without OrbitControls jitter. Highlights why controlled camera velocity matters whenever temporal buffers are active.
5. **Depth & perspective:** Temporal trails add poetic motion depth and dreamy ambiguity, though excessive damping blurs crisp perspective edges. Works best at restrained opacity for spectral memory echoes.
6. **Media, object & text integration:** No external media loaders or 3D text imports appear; the experience centers on AfterimagePass postprocessing and lil-gui parameter tuning.
7. **Memorability:** Strongly evocative and ghostly—motion persistence immediately reads as fading recollection or Victorian phantasmagoria. Easily one of the most emotionally suggestive postprocessing primitives in this batch.
8. **Technical techniques:** Uses Three.js, WebGLRenderer, EffectComposer, RenderPass, AfterimagePass, OutputPass, and GUI (lil-gui.module.min.js) per webgl_postprocessing_afterimage.html.
9. **Worth learning:** Worth learning AfterimagePass and its render-target persistence pattern for Avi Gallery transitions, spectral memory apparitions, or dreamlike camera sweeps between eras.
10. **Avoid copying:** Avoid cranking afterimage persistence too high over readable text, brass plaques, or interactive UI, which causes smeared legibility. Also avoid exposing lil-gui controls in the finished gallery.

#### `AVI-REF-0605` — Sliding Tiles, a Sticky Note in the Wind and a Clock Full of Shapes: Building Loopsii *(Score: 6.25/10)*
- **Creator / Studio:** Stas Bondar | **Platform:** Codrops | **Date:** 2026-11-28 | **Format:** Technical tutorial / case study
- **URL:** [https://tympanus.net/codrops/2026/11/28/loopsii/](https://tympanus.net/codrops/2026/11/28/loopsii/) | **Preview:** [Image](https://tympanus.net/codrops/wp-content/uploads/2026/11/loopsii-codrops-featured.jpg)
- **Evidence:** Codrops article; keywords: webgpu | Live HTML signatures: Three.js, WebGL, WebGPU, GSAP, Lenis, OGL, GLSL/Shaders
- **Scores:** Visual `7` · Artistic `7` · Spatial `5` · Interaction `7` · Story `6` · Feasibility `8` · Memory `5` · Victorian `5`
1. **Visual composition:** Documented as a playful product landing page featuring sliding grid tiles, a wind-animated sticky note, and a geometric "Clock Full of Shapes." Exact colors and typography are not visible in the snippet.
2. **Spatial architecture:** Uses a narrative landing-page progression ("Putting the Story in Order") accented by discrete kinetic widgets rather than a continuous 3D environment. The Codrops URL is a design-and-engineering case study.
3. **Visitor interaction:** Documents tactile interactive components—sliding tiles, wind-driven paper motion on sticky-note pricing, and a WebGPU clock—paired with GSAP and Lenis tokens in the record. The inspected page itself is an editorial breakdown.
4. **Camera behavior:** Driven by scroll-based landing-page choreography rather than free 3D camera navigation, with localized motion inside embedded shader canvases. Exact camera parameters are not detailed in the snippet.
5. **Depth & perspective:** Relies on shallow tactile layering—sliding tiles, fluttering paper physics, and geometric clock shapes—rather than deep architectural perspective.
6. **Media, object & text integration:** Pairs playful physical metaphors directly with functional product copy (such as "sticky-note pricing") and structured storytelling sections.
7. **Memorability:** Playful tactile charm in its everyday physical metaphors (fluttering paper, sliding tiles, shape-filled clock), though distinctly modern commercial in tone.
8. **Technical techniques:** Codrops case study (keywords: webgpu) documenting a WebGPU clock and kinetic UI elements; observed_tech_tokens list Three.js, WebGL, WebGPU, GSAP, Lenis, OGL, and GLSL/Shaders, while sampled script srcs are Codrops WordPress/jQuery files.
9. **Worth learning:** Wind-flutter physics for paper elements and WebGPU-driven clockwork shapes offer neat inspirations for fluttering Victorian letters and pocket-watch mechanisms.
10. **Avoid copying:** Avoid SaaS landing-page conventions, sticky-note UI metaphors, and bright geometric product branding that undermine Victorian historical gravity.

#### `AVI-REF-0466` — three.js webgl - postprocessing backgrounds *(Score: 5.88/10)*
- **Creator / Studio:** Three.js Contributors (mrdoob/three.js) | **Platform:** Three.js Examples | **Date:** Continuous (Three.js dev) | **Format:** Live WebGL/WebGPU experiment
- **URL:** [https://threejs.org/examples/#webgl_postprocessing_backgrounds](https://threejs.org/examples/#webgl_postprocessing_backgrounds) | **Preview:** [Image](https://raw.githubusercontent.com/mrdoob/three.js/dev/examples/screenshots/webgl_postprocessing_backgrounds.jpg)
- **Evidence:** Inspected source webgl_postprocessing_backgrounds.html: WebGLRenderer, EffectComposer, MeshStandardMaterial, OrbitControls
- **Scores:** Visual `4` · Artistic `5` · Spatial `5` · Interaction `7` · Story `5` · Feasibility `9` · Memory `6` · Victorian `6`
1. **Visual composition:** Layered compositing study demonstrating how 2D textures (TexturePass), cubemaps (CubeTexturePass), and solid clears (ClearPass) combine behind MeshStandardMaterial 3D geometry. Cleanly separates foreground PBR objects from swappable backdrops.
2. **Spatial architecture:** Minimalist stage contrasting foreground PBR geometry against flat TexturePass plates or 360-degree CubeTexturePass environments. Useful blueprint for blending archival photographic backdrops with 3D foreground exhibits.
3. **Visitor interaction:** Interactive OrbitControls navigation paired with lil-gui switches to toggle background pass modes in real time. Demonstrates responsive scene-and-backdrop comparison.
4. **Camera behavior:** OrbitControls rotates around the MeshStandardMaterial foreground subject, visibly revealing the parallax difference between static TexturePass plates and spherical CubeTexturePass skyboxes.
5. **Depth & perspective:** Highlights the perceptual contrast between 2D backdrop plates and 3D environment cubes behind physically shaded objects. Crucial for avoiding uncanny perspective mismatches when combining archival plates with 3D scenes.
6. **Media, object & text integration:** Integrates 2D textures (TexturePass), cube textures (CubeTexturePass), and MeshStandardMaterial 3D objects inside EffectComposer alongside GUI and Stats. No 3D typography is used.
7. **Memorability:** Primarily a technical compositing reference rather than a finished artistic work. Memorable for clarifying how multi-pass background layering operates inside EffectComposer.
8. **Technical techniques:** Uses Three.js, WebGLRenderer, EffectComposer, RenderPass, TexturePass, CubeTexturePass, ClearPass, MeshStandardMaterial, OrbitControls, GUI, and Stats per webgl_postprocessing_backgrounds.html.
9. **Worth learning:** Worth learning how ClearPass, TexturePass, and CubeTexturePass compose layered backgrounds inside EffectComposer—useful for blending painterly Victorian skyboxes or archival plates behind 3D vitrines.
10. **Avoid copying:** Avoid pairing static TexturePass backdrops with free OrbitControls rotation, which breaks spatial parallax and feels pasted-on. Strip lil-gui and Stats overlays from visitor-facing builds.

#### `AVI-REF-1772` — SULAIMANI by Vinnie Ann Bose *(Score: 5.88/10)*
- **Creator / Studio:** Vimeo Staff Picks Filmmaker / Motion Artist | **Platform:** Vimeo | **Date:** Fri, 11 Dec 2026 | **Format:** Motion study / film reference (Vimeo)
- **URL:** [https://vimeo.com/channels/staffpicks/1250077978](https://vimeo.com/channels/staffpicks/1250077978) | **Preview:** [Image](https://i.vimeocdn.com/video/2232055909-a7bb8de4d75c9ba8960daa507bb89cb925b7a734588d277077a1c5d4ed8ac960-d?f=webp&region=us)
- **Evidence:** Vimeo Staff Picks RSS feed
- **Scores:** Visual `7` · Artistic `8` · Spatial `4` · Interaction `1` · Story `9` · Feasibility `5` · Memory `9` · Victorian `4`
1. **Visual composition:** A curated Vimeo Staff Picks film/motion study set in an Indian restaurant in Paris, centered on two women dining as buried emotions surface. Specific cinematography or animation techniques are not exposed in the RSS snippet.
2. **Spatial architecture:** Anchored in an intimate restaurant dining setting where physical closeness across a table frames emotional tension. Useful as a narrative study for staging memory triggers around a shared table.
3. **Visitor interaction:** Non-interactive linear video playback on Vimeo; viewers watch a fixed timeline with no spatial navigation or object agency.
4. **Camera behavior:** Pre-directed filmic camera language paced around dialogue and emotional beats rather than real-time viewer control. Useful only as pacing reference for scripted memory moments.
5. **Depth & perspective:** 2D cinema screen framing where depth comes from directed staging and lens perspective rather than navigable 3D space.
6. **Media, object & text integration:** Linear audiovisual narrative delivered as a Vimeo Staff Pick with a brief text synopsis; no spatial UI, interactive captions, or 3D object overlays exist.
7. **Memorability:** High emotional memorability driven by how an ordinary sensory ritual—a shared meal—unlocks buried feelings and personal history. Resonates strongly with object-triggered memory design.
8. **Technical techniques:** Verified solely via the Vimeo Staff Picks RSS feed as a linear motion/film reference (observed_tech_tokens is empty; no WebGL, Three.js, or shader runtime stack is confirmed). Value is directorial craft rather than web engineering.
9. **Worth learning:** Learn how everyday sensory objects—teacups, tableware, shared meals—can act as emotional catalysts that release buried memories inside an intimate room. Strong cue for pacing emotional reveals.
10. **Avoid copying:** Avoid trapping visitors inside passive, unskippable linear video cutscenes that halt 3D spatial exploration. Do not confuse curated film editing with real-time WebGL shader or material systems.

#### `AVI-REF-1775` — The Boys and the Bees *(Score: 5.88/10)*
- **Creator / Studio:** Vimeo Staff Picks Filmmaker / Motion Artist | **Platform:** Vimeo | **Date:** Thu, 10 Dec 2026 | **Format:** Motion study / film reference (Vimeo)
- **URL:** [https://vimeo.com/channels/staffpicks/1252536313](https://vimeo.com/channels/staffpicks/1252536313) | **Preview:** [Image](https://i.vimeocdn.com/video/2234091613-c909d35e200405535bd0c63c84664763d0d5342eb7e44dbde8394bb8ca400600-d?f=webp&region=us)
- **Evidence:** Vimeo Staff Picks RSS feed
- **Scores:** Visual `6` · Artistic `8` · Spatial `4` · Interaction `1` · Story `9` · Feasibility `5` · Memory `9` · Victorian `5`
1. **Visual composition:** A Vimeo Staff Picks short film set on an idyllic Georgia beekeeping farm, centered on pastoral warmth, nature, and homestead restoration. Specific lens choices and color grading are not confirmed in the RSS snippet.
2. **Spatial architecture:** Evokes a lived-in rural homestead and apiary landscape, suggesting indoor-outdoor continuity, though experienced solely as linear cinema rather than navigable 3D architecture.
3. **Visitor interaction:** Passive Vimeo video playback with no interactive elements, spatial exploration, or tactile object triggers.
4. **Camera behavior:** Pre-directed film cinematography tracking tender family and nature moments, providing zero real-time camera agency.
5. **Depth & perspective:** Standard 2D filmic depth and editorial pacing rather than interactive 3D parallax or spatial audio positioning.
6. **Media, object & text integration:** Standard Vimeo Staff Picks RSS listing pairing a descriptive synopsis with a linear video stream; no in-world UI or spatial text integration exists.
7. **Memorability:** High nostalgic memorability—intergenerational knowledge shared amid bees, nature, and homestead restoration strongly echoes heirloom memory preservation.
8. **Technical techniques:** Verified solely through the Vimeo Staff Picks RSS feed as a motion study and film reference (observed_tech_tokens is empty; no Three.js, WebGL, or shader stack is evidenced). Offers tonal guidance rather than web code.
9. **Worth learning:** Learn how tender, tactile rituals—beekeeping, restoring a worn homestead, handing down craft—create warm, grounded memory anchors. Translates cleanly to Victorian naturalist or garden-study memory themes.
10. **Avoid copying:** Avoid relying on linear documentary montage instead of interactive object discovery, and keep rural Americana aesthetics distinct from Victorian architectural language.

#### `AVI-REF-0463` — three.js webgl - postprocessing *(Score: 5.62/10)*
- **Creator / Studio:** Three.js Contributors (mrdoob/three.js) | **Platform:** Three.js Examples | **Date:** Continuous (Three.js dev) | **Format:** Live WebGL/WebGPU experiment
- **URL:** [https://threejs.org/examples/#webgl_postprocessing](https://threejs.org/examples/#webgl_postprocessing) | **Preview:** [Image](https://raw.githubusercontent.com/mrdoob/three.js/dev/examples/screenshots/webgl_postprocessing.jpg)
- **Evidence:** Inspected source webgl_postprocessing.html: WebGLRenderer, EffectComposer
- **Scores:** Visual `6` · Artistic `5` · Spatial `4` · Interaction `6` · Story `5` · Feasibility `9` · Memory `6` · Victorian `4`
1. **Visual composition:** Graphic postprocessing pipeline layering DotScreenShader and RGBShiftShader over a WebGLRenderer scene via EffectComposer. Produces a bold, print-like halftone and chromatic-aberration aesthetic.
2. **Spatial architecture:** Spatial depth serves primarily as a 3D source feed flattened and stylized through screen-space shader passes. Architectural immersion is secondary to surface-level graphic treatment.
3. **Visitor interaction:** Runs as a live WebGL postprocessing experiment where the composed scene animates continuously in real time. Direct user manipulation is minimal compared to OrbitControls-driven demos.
4. **Camera behavior:** Controlled continuous framing drives the scene through the EffectComposer chain without OrbitControls imports in the snippet. Demonstrates how steady camera framing pairs with aggressive screen-space shaders.
5. **Depth & perspective:** Screen-space passes (DotScreenShader, RGBShiftShader) compress perceived spatial depth into graphic print layers. Stylistically punchy, though strong halftone overlays flatten 3D perspective if overapplied.
6. **Media, object & text integration:** No external text or GLTFLoader assets are indicated in the snippet; visual transformation happens purely across RenderPass, ShaderPass, and OutputPass.
7. **Memorability:** High graphic punch due to the crisp halftone dot-screen and chromatic fringe effects. However, the pop-art glitch tone diverges from Victorian warmth unless adapted into subtle etching or plate grain.
8. **Technical techniques:** Uses Three.js, WebGLRenderer, EffectComposer, RenderPass, ShaderPass, RGBShiftShader, DotScreenShader, and OutputPass per webgl_postprocessing.html. Shows the canonical multi-pass composer chain ending in OutputPass.
9. **Worth learning:** Worth learning the exact EffectComposer -> RenderPass -> ShaderPass -> OutputPass pipeline architecture for Avi Gallery's custom film-grain, vignette, or sepia-plate shaders.
10. **Avoid copying:** Avoid heavy RGBShiftShader chromatic aberration or harsh DotScreenShader halftone patterns that feel cyberpunk rather than Victorian. Overusing screen-space filters muddies fine antique details.

#### `AVI-REF-1773` — How's Archie? *(Score: 5.0/10)*
- **Creator / Studio:** Vimeo Staff Picks Filmmaker / Motion Artist | **Platform:** Vimeo | **Date:** Fri, 11 Dec 2026 | **Format:** Motion study / film reference (Vimeo)
- **URL:** [https://vimeo.com/channels/staffpicks/1253730611](https://vimeo.com/channels/staffpicks/1253730611) | **Preview:** [Image](https://i.vimeocdn.com/video/2235321949-a2f6579f468471e950fe245282ee85c9f3a543b046b570931a7069ef460fceab-d?f=webp&region=us)
- **Evidence:** Vimeo Staff Picks RSS feed
- **Scores:** Visual `6` · Artistic `7` · Spatial `3` · Interaction `1` · Story `8` · Feasibility `5` · Memory `8` · Victorian `2`
1. **Visual composition:** A Vimeo Staff Picks film reference following two former partners co-parenting their dog, emphasizing intimate character narrative over architectural spectacle. Specific visual palette and medium remain unverified in the RSS snippet.
2. **Spatial architecture:** Built around relational handoffs and shared domestic remnants between separated lives rather than physical 3D room architecture. Offers thematic inspiration for fragmented memory spaces.
3. **Visitor interaction:** Strictly passive linear video playback on Vimeo with zero real-time interaction, spatial movement, or artifact inspection.
4. **Camera behavior:** Pre-recorded editorial camera sequence controlled by the director, providing no real-time orbit, pan, or spatial agency.
5. **Depth & perspective:** Standard flat video presentation conveying emotional distance and perspective through film editing rather than interactive 3D depth.
6. **Media, object & text integration:** Standalone Vimeo film entry paired with RSS title and production credits; no diegetic 3D text or interactive memory interface exists.
7. **Memorability:** Resonant bittersweet memorability centered on lingering attachment and a shared companion after a relationship ends. Fits poignant personal-memory storytelling well.
8. **Technical techniques:** Evidenced only by the Vimeo Staff Picks RSS feed as a motion/film reference (observed_tech_tokens is empty; no Three.js, WebGL, or shader implementation is confirmed). Offers no inspectable web stack.
9. **Worth learning:** Worth studying how shared everyday companions or keepsakes anchor fragmented relationships and bittersweet nostalgia. Useful tonal reference for writing Avi Gallery's object captions.
10. **Avoid copying:** Avoid contemporary relationship-drama framing or passive video-player dependency inside an interactive Victorian 3D gallery. Never treat linear film references as evidence of real-time shader feasibility.

#### `AVI-REF-1774` — Field of Vision - Free Lyric *(Score: 4.38/10)*
- **Creator / Studio:** Vimeo Staff Picks Filmmaker / Motion Artist | **Platform:** Vimeo | **Date:** Fri, 11 Dec 2026 | **Format:** Motion study / film reference (Vimeo)
- **URL:** [https://vimeo.com/channels/staffpicks/1243207212](https://vimeo.com/channels/staffpicks/1243207212) | **Preview:** [Image](https://i.vimeocdn.com/video/2221674657-6fcbadd96f994d6c38df944e2cf8a12350a4008d0b7cc55df62b46aa4d6a0bd5-d?f=webp&region=us)
- **Evidence:** Vimeo Staff Picks RSS feed
- **Scores:** Visual `6` · Artistic `7` · Spatial `2` · Interaction `1` · Story `7` · Feasibility `5` · Memory `6` · Victorian `1`
1. **Visual composition:** A Vimeo Staff Picks documentary/motion reference by Field of Vision revisiting an early viral moment in rap culture. Framing is documentary and retrospective in premise, though exact archival footage or motion graphics are unverified in the snippet.
2. **Spatial architecture:** Operates in cultural and media-historical memory space rather than physical architectural geometry; no 3D room or environmental layout is evidenced.
3. **Visitor interaction:** Linear video viewing on Vimeo with no spatial controls, branching paths, or interactive archival inspection.
4. **Camera behavior:** Editorial documentary cinematography and archival cutaways rather than user-steered 3D viewport navigation.
5. **Depth & perspective:** Flat 2D documentary video frame; perspective is journalistic and retrospective rather than spatial or volumetric.
6. **Media, object & text integration:** Packaged as a Vimeo RSS entry with documentary synopsis text; lacks spatialized typography or interactive 3D media artifacts.
7. **Memorability:** Memorable as an archival reckoning with early internet memory and public scrutiny, though topically far removed from Victorian atmosphere.
8. **Technical techniques:** Confirmed only via the Vimeo Staff Picks RSS feed as a film/motion reference (observed_tech_tokens is empty; no WebGL, Three.js, or shader stack verified). Purely a linear video artifact.
9. **Worth learning:** Useful primarily for observing how archival artifacts and retrospective framing can re-contextualize a remembered moment with empathy.
10. **Avoid copying:** Avoid importing modern viral-media documentary aesthetics or passive video essays into Avi Gallery's tactile Victorian 3D world.

#### `AVI-REF-0601` — Less Noise, More Good Stuff: Introducing Codrops Discover *(Score: 3.62/10)*
- **Creator / Studio:** Manoela Ilic | **Platform:** Codrops | **Date:** 2026-12-10 | **Format:** Technical tutorial / case study
- **URL:** [https://tympanus.net/codrops/2026/12/10/introducing-discover/](https://tympanus.net/codrops/2026/12/10/introducing-discover/) | **Preview:** [Image](https://tympanus.net/codrops/wp-content/uploads/2026/12/discover-launch-cover.jpg)
- **Evidence:** Codrops article; keywords: webgl | Live HTML signatures: Three.js, WebGL, WebGPU, GSAP, GLSL/Shaders
- **Scores:** Visual `3` · Artistic `5` · Spatial `1` · Interaction `3` · Story `3` · Feasibility `10` · Memory `2` · Victorian `2`
1. **Visual composition:** Editorial blog article layout on Codrops structured around clean headings ('Less Noise, More Good Stuff', 'Meet Discover', 'Picked by hand') rather than a 3D canvas composition. Visual role is curatorial clarity rather than spatial art direction.
2. **Spatial architecture:** Standard scrolling web article layout without 3D spatial architecture or navigable rooms. Serves as an index and editorial hub pointing outward to creative-web tools and experiments.
3. **Visitor interaction:** Standard web-article reading and link-browsing interaction ('Technical tutorial / case study') rather than an interactive 3D system. Visitors read editorial sections and follow curated outbound links.
4. **Camera behavior:** No 3D camera is present; navigation relies on conventional vertical document scrolling within the Codrops WordPress theme. Offers zero spatial camera mechanics directly.
5. **Depth & perspective:** Flat editorial page hierarchy relying on typography and section headings rather than 3D perspective or parallax depth. Depth exists only conceptually in the external experiments it curates.
6. **Media, object & text integration:** Structured editorial prose (H1-H3 headings) supported by standard WordPress theme scripts (jquery.js, jquery-migrate.js, avatar-manager.js, cos.js). No embedded 3D scenes or WebGL canvases are evidenced on this announcement page.
7. **Memorability:** Memorable as a high-signal creative-web discovery hub ('Less Noise, More Good Stuff') rather than as an aesthetic artifact itself. Valuable as an ongoing research feed rather than a direct visual reference.
8. **Technical techniques:** Live HTML signatures report Three.js, WebGL, WebGPU, GSAP, and GLSL/Shaders tokens alongside WordPress/jQuery scripts (jquery.js, cos.js), reflecting Codrops' creative-tech topic coverage on a CMS article page rather than an active 3D scene.
9. **Worth learning:** Worth bookmarking as an ongoing curation channel ('Picked by hand') to discover emerging Three.js, WebGL, WebGPU, GSAP, and GLSL/Shaders techniques for Avi Gallery. Useful for tracking new shader and motion patterns.
10. **Avoid copying:** Do not mistake a curatorial blog announcement or WordPress theme layout for an interactive 3D experience. Avoid imitating standard article grids inside an immersive Victorian memory gallery.

### Additional Verified Corpus Sample in Shader / Material / Motion (Full list in `01_REFERENCE_INDEX.csv`)

| Ref ID | Title | Creator | Platform | Format | Link |
|---|---|---|---|---|---|
| `AVI-REF-0468` | three.js webgl - postprocessing - depth-of-field | Three.js Contributors (mrdoob/three | Three.js Examples | Live WebGL/WebGPU experiment | [Source](https://threejs.org/examples/#webgl_postprocessing_dof2) |
| `AVI-REF-0469` | three.js webgl - postprocessing - godrays | Three.js Contributors (mrdoob/three | Three.js Examples | Live WebGL/WebGPU experiment | [Source](https://threejs.org/examples/#webgl_postprocessing_godrays) |
| `AVI-REF-0470` | three.js webgl - postprocessing - digital glitch | Three.js Contributors (mrdoob/three | Three.js Examples | Live WebGL/WebGPU experiment | [Source](https://threejs.org/examples/#webgl_postprocessing_glitch) |
| `AVI-REF-0471` | three.js WebGL - postprocessing - FXAA | Three.js Contributors (mrdoob/three | Three.js Examples | Live WebGL/WebGPU experiment | [Source](https://threejs.org/examples/#webgl_postprocessing_fxaa) |
| `AVI-REF-0472` | three.js webgl - postprocessing - GTAO | Three.js Contributors (mrdoob/three | Three.js Examples | Live WebGL/WebGPU experiment | [Source](https://threejs.org/examples/#webgl_postprocessing_gtao) |
| `AVI-REF-0473` | three.js webgl - postprocessing manual ssaa | Three.js Contributors (mrdoob/three | Three.js Examples | Live WebGL/WebGPU experiment | [Source](https://threejs.org/examples/#webgl_postprocessing_ssaa) |
| `AVI-REF-0474` | three.js webgl - postprocessing procedural effects | Three.js Contributors (mrdoob/three | Three.js Examples | Live WebGL/WebGPU experiment | [Source](https://threejs.org/examples/#webgl_postprocessing_procedural) |
| `AVI-REF-0475` | three.js webgl - postprocessing RGB Halftone | Three.js Contributors (mrdoob/three | Three.js Examples | Live WebGL/WebGPU experiment | [Source](https://threejs.org/examples/#webgl_postprocessing_rgb_halftone) |
| `AVI-REF-0476` | three.js webgl - post processing - Outline Pass | Three.js Contributors (mrdoob/three | Three.js Examples | Live WebGL/WebGPU experiment | [Source](https://threejs.org/examples/#webgl_postprocessing_outline) |
| `AVI-REF-0477` | three.js webgl - postprocessing - masking | Three.js Contributors (mrdoob/three | Three.js Examples | Live WebGL/WebGPU experiment | [Source](https://threejs.org/examples/#webgl_postprocessing_masking) |
| `AVI-REF-0478` | three.js webgl - post processing - pixelation | Three.js Contributors (mrdoob/three | Three.js Examples | Live WebGL/WebGPU experiment | [Source](https://threejs.org/examples/#webgl_postprocessing_pixel) |
| `AVI-REF-0479` | three.js webgl - post processing - Scalable Ambient Occlusio | Three.js Contributors (mrdoob/three | Three.js Examples | Live WebGL/WebGPU experiment | [Source](https://threejs.org/examples/#webgl_postprocessing_sao) |
| `AVI-REF-0480` | three.js webgl - postprocessing smaa | Three.js Contributors (mrdoob/three | Three.js Examples | Live WebGL/WebGPU experiment | [Source](https://threejs.org/examples/#webgl_postprocessing_smaa) |
| `AVI-REF-0481` | three.js webgl - postprocessing - Screen Space Ambient Occlu | Three.js Contributors (mrdoob/three | Three.js Examples | Live WebGL/WebGPU experiment | [Source](https://threejs.org/examples/#webgl_postprocessing_ssao) |
| `AVI-REF-0482` | three.js webgl - postprocessing - sobel (edge detection) | Three.js Contributors (mrdoob/three | Three.js Examples | Live WebGL/WebGPU experiment | [Source](https://threejs.org/examples/#webgl_postprocessing_sobel) |
| `AVI-REF-0483` | three.js webgl - postprocessing manual taa and ssaa | Three.js Contributors (mrdoob/three | Three.js Examples | Live WebGL/WebGPU experiment | [Source](https://threejs.org/examples/#webgl_postprocessing_taa) |
| `AVI-REF-0484` | three.js webgl - postprocessing - unreal bloom | Three.js Contributors (mrdoob/three | Three.js Examples | Live WebGL/WebGPU experiment | [Source](https://threejs.org/examples/#webgl_postprocessing_unreal_bloom) |
| `AVI-REF-0485` | three.js webgl - postprocessing - Screen Space Reflection | Three.js Contributors (mrdoob/three | Three.js Examples | Live WebGL/WebGPU experiment | [Source](https://threejs.org/examples/#webgl_postprocessing_ssr) |
| `AVI-REF-0486` | three.js webgl - postprocessing - unreal bloom selective | Three.js Contributors (mrdoob/three | Three.js Examples | Live WebGL/WebGPU experiment | [Source](https://threejs.org/examples/#webgl_postprocessing_unreal_bloom_selective) |
| `AVI-REF-0487` | three.js webgl - buffer geometry custom attributes - particl | Three.js Contributors (mrdoob/three | Three.js Examples | Live WebGL/WebGPU experiment | [Source](https://threejs.org/examples/#webgl_buffergeometry_custom_attributes_particles) |
| `AVI-REF-0488` | three.js WebGL 2 - buffergeometry - attributes - none | Three.js Contributors (mrdoob/three | Three.js Examples | Live WebGL/WebGPU experiment | [Source](https://threejs.org/examples/#webgl_buffergeometry_attributes_none) |
| `AVI-REF-0489` | three.js webgl - buffergeometry | Three.js Contributors (mrdoob/three | Three.js Examples | Live WebGL/WebGPU experiment | [Source](https://threejs.org/examples/#webgl_buffergeometry) |
| `AVI-REF-0490` | three.js WebGL 2 - buffergeometry - integer attributes | Three.js Contributors (mrdoob/three | Three.js Examples | Live WebGL/WebGPU experiment | [Source](https://threejs.org/examples/#webgl_buffergeometry_attributes_integer) |
| `AVI-REF-0491` | three.js webgl - buffergeometry - lines drawrange | Three.js Contributors (mrdoob/three | Three.js Examples | Live WebGL/WebGPU experiment | [Source](https://threejs.org/examples/#webgl_buffergeometry_drawrange) |
| `AVI-REF-0492` | three.js webgl - buffergeometry - custom VBOs | Three.js Contributors (mrdoob/three | Three.js Examples | Live WebGL/WebGPU experiment | [Source](https://threejs.org/examples/#webgl_buffergeometry_glbufferattribute) |
| `AVI-REF-0493` | three.js webgl - instancing test (single triangle) | Three.js Contributors (mrdoob/three | Three.js Examples | Live WebGL/WebGPU experiment | [Source](https://threejs.org/examples/#webgl_buffergeometry_instancing) |
| `AVI-REF-0494` | three.js webgl - instanced particles - billboards - colors | Three.js Contributors (mrdoob/three | Three.js Examples | Live WebGL/WebGPU experiment | [Source](https://threejs.org/examples/#webgl_buffergeometry_instancing_billboards) |
| `AVI-REF-0495` | three.js webgl - buffergeometry - indexed | Three.js Contributors (mrdoob/three | Three.js Examples | Live WebGL/WebGPU experiment | [Source](https://threejs.org/examples/#webgl_buffergeometry_indexed) |
| `AVI-REF-0496` | three.js webgl - buffergeometry - lines | Three.js Contributors (mrdoob/three | Three.js Examples | Live WebGL/WebGPU experiment | [Source](https://threejs.org/examples/#webgl_buffergeometry_lines) |
| `AVI-REF-0497` | three.js webgl - indexed instancing (single box), interleave | Three.js Contributors (mrdoob/three | Three.js Examples | Live WebGL/WebGPU experiment | [Source](https://threejs.org/examples/#webgl_buffergeometry_instancing_interleaved) |