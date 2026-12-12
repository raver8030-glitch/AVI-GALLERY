# Parallax & Camera-Driven Systems (138 References, 16 Deeply Inspected)

## 1. Corpus Scope, Verification Methodology & Quantitative Profile

This report synthesizes the **138** primary references classified under **Parallax & Camera-Driven** (out of **1,780** unique deduplicated references across the full **1,907**-item raw discovery corpus, **160** of which were deeply inspected). Within this category, **16** references underwent full 10-dimension design and architectural inspection, while all **138** entries are cataloged in [`01_REFERENCE_INDEX.csv`](file:///d:/PROJECT%20FILES/VS%20CODE/Projects/AVI-GALLERY-VICTORIAN-3D/docs/visual-research/01_REFERENCE_INDEX.csv).

Consistent with corpus-wide verification constraints, **0** live websites were interacted with via Chrome (`live_websites_interacted_via_chrome = 0`, as Chrome DevTools remote debugging was disabled); instead, **841** live web/WebGL/3D pages across the overall corpus—and **112** direct targets/APIs within the Parallax & Camera-Driven slice—were verified through HTTP 200 status checks, HTML/bundle signature parsing, and source-code inspection (`66` Verified Live HTTP 200, `46` Verified via Official API / Source Code, `23` listing-verified with target HTTP 429, `2` listing-verified with target HTTP 403, and `1` listing-verified with target `TimeoutError`).

### Category Distribution & Observed Technology Signatures

| Metric / Dimension | Parallax & Camera-Driven (`n = 138`) | Full Corpus (`n = 1,780`) | Analytical Implication for Avi Gallery |
|---|---:|---:|---|
| **Awwwards** (`Live interactive website`) | 66 (47.8%) | 294 | High density of scroll-choreographed studio and editorial camera flows |
| **Three.js Examples** (`Live WebGL/WebGPU experiment`) | 46 (33.3%) | 201 | Ground-truth source implementations of camera rigs, splines, clipping, and controls |
| **Codrops** (`Technical tutorial / case study`) | 18 (13.0%) | 142 | Deep engineering postmortems on 2.5D depth, master timelines, and DOM/WebGL sync |
| **One Page Love** (`Live interactive website (listing)`) | 8 (5.8%) | 28 | Compact single-page camera narratives and parallax pacing benchmarks |
| **WebGL** (HTML/source token) | 98 (71.0%) | 277 | Dominant real-time rendering substrate for camera-driven spatial scenes |
| **Three.js** (HTML/source token) | 76 (55.1%) | 195 | Core camera, spline, and scene-graph runtime across demos and case studies |
| **WebGPU** (HTML/source token) | 62 (44.9%) | 146 | Emerging TSL/WebGPU pipeline across modern Three.js and Codrops builds |
| **GSAP** (HTML/source token) | 40 (29.0%) | 262 | Primary timeline and scroll-scrubbing choreography engine |
| **Lenis** (HTML/source token) | 16 (11.6%) | 105 | Standard smooth-scroll inertia and velocity-damping layer |
| **GLSL/Shaders** (HTML/source token) | 18 (13.0%) | 153 | Custom refractive glass, depth, and atmospheric transition passes |
| **Canvas2D/WebGL** (HTML/source token) | 13 (9.4%) | 186 | Hybrid 2D/3D illustrated portals and lightweight parallax stages |
| **Next.js / Nuxt / Astro** | 8 / 4 / 1 | 52 / 44 / 15 | App-shell wrappers—must avoid zero-heading empty SSR shells (`AVI-REF-0376`) |

### Deeply Inspected Cohort (`16` References Ranked by Composite Score)

The 16 deeply inspected references span a wide quality spectrum—from `8.25/10` architectural benchmarks (`AVI-REF-0693`) down to `2.0/10` commercial noise (`AVI-REF-0688`)—making the cohort an effective filter for separating transferable camera engineering from superficial hype.

| Ref ID | Title | Creator / Studio | Platform | Avg Score | Primary Camera / Parallax Pattern | Core Avi Gallery Takeaway |
|---|---|---|---|---:|---|---|
| [`AVI-REF-0693`](https://tympanus.net/codrops/2026/06/11/sketching-the-impossible-a-3d-portfolio-built-without-a-single-3d-model/) | Sketching the Impossible | Tomasz Szmajda | Codrops | 8.25 | Infinite corridor of layered 2D planes in 3D space | Toy-theatre / stereoscopic engraving depth on tiny GPU budgets |
| [`AVI-REF-0692`](https://tympanus.net/codrops/2026/07/17/zero-the-engineering-behind-a-defiant-interactive-narrative/) | ZERO | Sindhur Dutta | Codrops | 8.00 | 6 stages, 5 gates driven by one scalar progress number | Master-timeline room gating paired with mobile-budgeted 3D assets |
| [`AVI-REF-0181`](https://hanusek.com) | Hanusek Studio | john-hanusek | Awwwards | 7.75 | Orbiting 3D hero + scroll parallax with `"Fig."` labels | Archival specimen numbering bound to lean Three.js rigs |
| [`AVI-REF-0180`](https://wiro.ae/) | Wiro | nasir-baradari | Awwwards | 7.62 | Camera-through-window spatial portal transition | Architectural threshold beats shifting emotional room states |
| [`AVI-REF-0186`](https://www.awwwards.com/sites/laters-made-you-look) | Later's Made You Look | WLCR | Awwwards | 7.50 | Horizontal WebGL + GSAP gallery corridor panning | Curatorial wall-walk pacing; avoid flat 2.5D-only enclosure |
| [`AVI-REF-0691`](https://tympanus.net/codrops/2026/08/07/the-department-is-open-building-the-px-push-website/) | The Department Is Open | Lewis Webber | Codrops | 7.50 | "Three Scenes, Three Jobs" behind a machine viewport | Commit to one optical-cabinet metaphor; decouple scene responsibilities |
| [`AVI-REF-0690`](https://tympanus.net/codrops/2026/08/15/inside-haoqi-design-letting-dom-and-webgl-share-a-retro-futurist-stage/) | Inside HAOQI.DESIGN | Haoqi | Codrops | 7.38 | Shared scroll source + unified DOM/WebGL pointer coords | Frame-locked Victorian serif captions over refractive vitrine glass |
| [`AVI-REF-0415`](https://onepagelove.com/sunstill) | Sunstill | Featured on OPL | One Page Love | 7.25 | Three.js + GSAP single-page parallax camera flow | Contemplative slow-burn cadence without rigid scroll-jacking |
| [`AVI-REF-0191`](https://columbus-travel.com/) | Columbus Travel | Ruler Digital Agency | Awwwards | 6.88 | Lenis + GSAP vertical altitude climb through layers | Smooth scroll inertia; insufficient without true 3D room lighting |
| [`AVI-REF-0178`](https://getfactura.app/) | Factura | Tubik, Ernest Asanov | Awwwards | 6.25 | Persistent live 3D focal hero + linear scroll beats | Anchoring multi-beat narrative copy around a central artifact |
| [`AVI-REF-0434`](https://threejs.org/examples/#webgl_clipping) | three.js webgl - clipping planes | Three.js Contributors | Three.js Examples | 5.88 | `OrbitControls` + real-time renderer clipping plane | Cross-section reveals inside keepsake lockets or diorama walls |
| [`AVI-REF-0437`](https://threejs.org/examples/#webgl_clipping_advanced) | three.js webgl - clipping planes - advanced | Three.js Contributors | Three.js Examples | 5.88 | `OrbitControls` + multi-plane clipping on `InstancedMesh` | Dissolving filigree/dust volumes along architectural boundaries |
| [`AVI-REF-0425`](https://threejs.org/examples/#webgl_camera_array) | three.js webgl - arraycamera | Three.js Contributors | Three.js Examples | 5.00 | `THREE.ArrayCamera` tiled multi-frustum single pass | Diegetic Victorian stereoscopes, peepholes, or multi-era lenses |
| [`AVI-REF-0432`](https://threejs.org/examples/#webgl_camera_logarithmicdepthbuffer) | three.js webgl - cameras - logarithmic depth buffer | Three.js Contributors | Three.js Examples | 4.75 | Extreme near/far depth precision testbed | Preventing Z-fighting on closely layered glass, frames, and halls |
| [`AVI-REF-0430`](https://threejs.org/examples/#webgl_camera) | three.js webgl - cameras | Three.js Contributors | Three.js Examples | 4.25 | Dual camera frustum comparison over `Points` field | Decoupling projection rigs from particle depth cues (no debug HUD) |
| [`AVI-REF-0688`](https://tympanus.net/codrops/2026/11/23/black-friday-deals-web-designers-2026/) | Black Friday 2026: 10 Deals | advertiser | Codrops | 2.00 | Commercial blog listicle (HTML token false positive) | Reject off-the-shelf builders (`LayerSlider`) and promo formatting |

---

## 2. 2.5D Layered-Plane Depth Without Heavy 3D Meshes

A central architectural revelation in this cohort comes from Tomasz Szmajda's **`AVI-REF-0693`** (*Sketching the Impossible: A 3D Portfolio Built Without a Single 3D Model*, `8.25/10`, Codrops). Rather than authoring high-poly sculpted assets in Blender, `AVI-REF-0693` constructs an infinite 3D corridor exclusively from flat planes arranged along the `z`-axis inside a Three.js / WebGL / GSAP / Lenis pipeline. As the camera glides down the corridor, differential parallax across depth-spaced 2D layers generates persuasive volumetric perspective at a fraction of standard mesh and texture-memory cost.

For **Avi Gallery**, this technique aligns directly with 19th-century optical craft—specifically **Pollock's Victorian toy theatres**, layered silhouette shadowboxes, paper-cut proscenium stages, and stereoscopic cabinet cards. Equally important, `AVI-REF-0693` eliminates the uncanny visual seam that plagues many mixed-media galleries when photorealistic PBR meshes collide with flat archival prints: when layered planes share one unified hand-drawn or engraved visual language, foreground filigree, mid-ground portraiture, and background architectural arches cohere naturally.

### Complementary 2.5D & Hybrid Depth Patterns in the Corpus

1. **Horizontal Exhibition Corridors (`AVI-REF-0186`)**: WLCR's *Later's Made You Look* (`7.50/10`, Awwwards) translates a physical Austin exhibition into a lateral WebGL + GSAP parallax corridor. Converting downward wheel input into sideways panning turns browser scrolling into a museum wall-walk—a pattern well suited to a Victorian portrait gallery or cabinet frieze, provided it avoids `AVI-REF-0186`'s limitation of remaining purely lateral without volumetric room enclosure.
2. **Atmospheric Altitude Strata (`AVI-REF-0191`)**: Ruler Digital Agency's *Columbus Travel* (`6.88/10`, Awwwards) uses Lenis and GSAP (without Three.js or WebGL in its initial HTML) to elevate the camera vertically through overlapping cloud planes. While effective as an ascent metaphor (transferable to a Victorian clocktower or conservatory skylight climb), `AVI-REF-0191` confirms that flat DOM parallax alone lacks the chiaroscuro lighting and tactile surface response required for intimate memory spaces.
3. **Frame-Locked DOM Overlays on WebGL Planes (`AVI-REF-0690`)**: Haoqi's *Inside HAOQI.DESIGN* (`7.38/10`, Codrops) solves one of 2.5D/3D hybrid design's most persistent engineering failures: label drift. By binding a 2D DOM typography plane and a WebGL refractive glass stage to **one shared scroll source and one unified pointer coordinate system**, HTML text remains razor-sharp for screen readers and serif legibility while WebGL vitrine glass and parallax shaders align on the exact same animation frame.

### Critical Constraint: Sightline Control vs. Billboard Exposure

`AVI-REF-0693` (Critique #10) identifies the primary failure mode of 2.5D layered planes: **unrestricted orbit cameras immediately expose paper-thin edges**, shattering spatial immersion. Avi Gallery should therefore deploy 2.5D layered-plane depth **selectively** inside:
- **Shadowbox vitrines and glass-fronted cabinets**, where viewing angles are naturally constrained to $\pm 25^\circ$;
- **Recessed corridor niches and proscenium arches**, framed inside lightweight true-3D architectural shells—referencing cross-category benchmarks such as Matthew Collings's `AVI-REF-0859` (*Victorian Room*, `8.25/10`, `<100k` faces) and `AVI-REF-0860` (*Victorian Living Room*, `7.88/10`, `~105k` faces at 50+ furnishings).

---

## 3. Master-Timeline Gated Spatial Rooms & Threshold Choreography

Whereas `AVI-REF-0693` proves how cheaply depth can be staged, Sindhur Dutta's **`AVI-REF-0692`** (*ZERO: The Engineering Behind a Defiant Interactive Narrative*, `8.00/10`, Codrops) demonstrates how to govern a multi-room 3D narrative without state chaos. `ZERO` sequences **six spatial stages separated by five dramatic gates**, all orchestrated by **one normalized scalar progress value** (`"one number drives everything"`) across a Three.js, WebGL, GSAP, and GLSL pipeline.

```
[Master Progress t ∈ 0.0 ──────────────────────────────► 1.0]
  │ Room 1        │ Gate 1   │ Room 2        │ Gate 2   │ ... │ Room 6
  │ (Parlor)      │ (Window) │ (Hallway)     │ (Arch)   │     │ (Vault)
  ▼               ▼          ▼               ▼          ▼     ▼
Local Inspect  Threshold   Corridor      Post-Pass   Local Inspect
(Orbit/Clamp)  Portal      Spline        Transition  (Relic Open)
```

### Why Single-Scalar Gating Matters for Victorian Memory Architecture

1. **Deterministic Synchronization Across Audio, Lighting, and Camera**: In a Victorian memory gallery, crossing from a candlelit parlor into a moonlit conservatory cannot rely on ad-hoc `setTimeout` chains. Driving camera position, LUT color-grading weights (`AVI-REF-0465` style), fog density, ambient audio crossfades, and chapter titles from one normalized timeline scalar guarantees reversible scrubbing (forward and backward scroll) with zero desynchronized states.
2. **Architectural Portals as Narrative Gates (`AVI-REF-0180` & `AVI-REF-0861`)**: `AVI-REF-0180` (*Wiro*, nasir-baradari, `7.62/10`, Awwwards) dramatizes its thesis by flying the camera physically **through a window** out of a cluttered interior into an ordered expanse. Paired with `AVI-REF-0861` (*Victorian Hallway*, `8.00/10`, `~139k` faces) and `AVI-REF-0467` (*three.js webgl - scenes transition*, `7.50/10`), Avi Gallery can treat doorways, staircases, and locket clasps as literal spatial gates—using `RenderTransitionPass` (`AVI-REF-0467`) or camera portal sweeps (`AVI-REF-0180`) only during the active threshold interval so two heavy rooms do not render simultaneously at full resolution longer than necessary (`AVI-REF-0467` Q10).
3. **Scene Responsibility Separation (`AVI-REF-0691`)**: Lewis Webber's *The Department Is Open* (`7.50/10`, Codrops) structures its Nuxt + Three.js architecture as **"Three Scenes, Three Jobs"** unified under one physical metaphor (an always-on machine viewport). Applying this discipline to Avi Gallery separates concerns cleanly: (a) an ambient architectural shell scene, (b) an isolated high-detail artifact inspection stage, and (c) a HUD/optical-vignette post-processing layer.
4. **Web-Optimized Asset Budgeting (`AVI-REF-0692`)**: `ZERO` explicitly pairs its single-number timeline with dedicated *"Preparing the 3D for the web"* asset optimization so desktop and mobile maintain parity—echoing `AVI-REF-0261` (*The Manor*, `8.88/10`), which provides a graceful painted-scroll tour fallback when heavy 3D rooms exceed mobile budgets.

### Escaping the Linear Scroll-Lock Trap

A recurring warning across the highest-scoring dossier entries—`AVI-REF-0692` (Q10), `AVI-REF-0415` (Q10), and cross-category `AVI-REF-0260` (*Cartier - Into the Wild*, `7.75/10`)—is **rigid linear scroll-jacking**. If a visitor scrolls into a Victorian study (`AVI-REF-0859`) and cannot pause to inspect a hinged portrait case (`AVI-REF-1048`, `8.00/10`) or read a diary entry (`AVI-REF-0269`, `8.25/10`), the gallery degenerates into a passive video. The master timeline should therefore govern **inter-room traversal and gate thresholds**, while automatically yielding control to a **free-inspection sub-state** whenever the visitor clicks a keepsake or rests at a room anchor (similar to the `"Stops"` metaphor in `AVI-REF-0003` *Parikrama*, `8.50/10`).

---

## 4. Archival Figure Numbering & Curatorial Typography Paired with Scroll Cameras

Most 3D portfolios treat typography as floating marketing billboards detached from spatial geometry. By contrast, john-hanusek's **`AVI-REF-0181`** (*Hanusek Studio*, `7.75/10`, Awwwards)—built with lean hand-coded modules (`/site.js`, `/pages.js`, `/hform.js`) and a verified Three.js runtime—pairs **scientific `"Fig."`-numbered archival plate typography** directly with an orbiting 3D hero and scroll-driven parallax chapters.

### Transferable Mechanics for Avi Gallery

| Pattern Source | Observed Mechanism | Victorian Memory Translation |
|---|---|---|
| **`AVI-REF-0181`** (*Hanusek Studio*) | `"Fig. 01"` specimen callouts anchored beside orbiting/parallax Three.js objects; minimal framework footprint | Brass museum plaques and naturalist plate indices (`Fig. IV — Mourning Locket, c. 1874`) binding archival metadata to 3D heirlooms |
| **`AVI-REF-0690`** (*Inside HAOQI.DESIGN*) | Single scroll clock + unified pointer coordinate space between CSS DOM and WebGL shaders | Crisp serif labels (`#404040` or warm parchment ink, avoiding sterile SaaS glow) tracked over WebGL glass vitrines with zero 1-frame lag |
| **`AVI-REF-0178`** (*Factura*, `6.25/10`) | Persistent live 3D centerpiece anchoring sequential narrative beats (`"start to finish"`) | Holding a central keepsake (e.g., `AVI-REF-1048` velvet case) steady in frame while scroll advances chapter marginalia beside it |
| **`AVI-REF-0696` & `AVI-REF-1709`** (Codrops) | Timeline-driven layered scenes and 3D image rotations on scroll | Turning framed daguerreotypes or album pages (`AVI-REF-0972` *Wood Family Album*, `7.62/10`) subtly toward the camera as scroll passes each plate |

What must be explicitly stripped from `AVI-REF-0181` and `AVI-REF-0178` is their commercial startup vernacular: modern AI bot crews (`AVI-REF-0181` Q10) and B2B conversion H1–H3 cadences (`AVI-REF-0178` Q10) undermine the solemnity of personal remembrance.

---

## 5. Three.js Camera Rigs & Spatial Control Topologies

Across the **46** Three.js Examples and **18** Codrops engineering articles in the `Parallax & Camera-Driven` category, specific Three.js camera primitives map cleanly to distinct visitor modes in Avi Gallery. Notice that the corpus includes explicit verified implementations of `OrbitControls` (**22** active uses across Three.js examples), `PointerLockControls` (`AVI-REF-0591`), `CatmullRomCurve3` (`AVI-REF-0451`, `0458`, `1681`, `1694`), and `ArrayCamera` (`AVI-REF-0425`), alongside specialized diagnostic examples for depth precision (`AVI-REF-0432`) and clipping planes (`AVI-REF-0434`, `0437`).

### Comparative Matrix of Three.js Camera Rigs

| Camera Rig / Primitive | Verified Corpus References | Spatial Strength | Failure Mode / Guardrail in Avi Gallery |
|---|---|---|---|
| **`OrbitControls`** | `AVI-REF-0589`, `0434`, `0437`, `0441`, `0444`, `0451`, `0458`, `0460`, `1679`, `1681`–`1683`, `1685`, `1687`, `1689`, `1690`, `1694`–`1698` | Tactile 360° inspection of keepsakes, lockets, and tabletop vignettes (`AVI-REF-0434`) | **Never use unrestricted** in enclosed Victorian rooms (`AVI-REF-0859`) or 2.5D plane corridors (`AVI-REF-0693`): cameras clip through walls or expose paper-thin edges. Clamp `minDistance`, `maxDistance`, `minPolarAngle`, `maxPolarAngle`, and `enablePan = false` during object inspection. |
| **`PointerLockControls`** | `AVI-REF-0591` (*three.js - pointerlock controls*, paired with `WebGLRenderer` and `Raycaster`) | Authentic first-person eye-level walking through corridors (`AVI-REF-0861`) with reticle-based object raycasting | High friction on desktop (requires pointer-lock gesture and `ESC` awareness), unusable on mobile touchscreens without virtual joysticks, and prone to motion sickness if uncapped. Offer as an **optional desktop "Walk Mode"** backed by collision bounds, never the sole navigation path. |
| **`CatmullRomCurve3`** | `AVI-REF-0451`, `0458`, `1681`, `1694`; Blender camera-path workflow in `AVI-REF-1707` | Smooth $C^1$-continuous spline rails (`getPointAt(t)`) choreographing graceful doorway portals (`AVI-REF-0180`), staircase climbs (`AVI-REF-0861`), and radial pedestal orbits (`AVI-REF-0003`) | Rapid tangent turns or un-smoothed `lookAt` targets induce nausea. Sample arc-length-parameterized `getPointAt(t)` and interpolate look targets independently on a separate damped spline or spherical lerp. |
| **`ArrayCamera`** | `AVI-REF-0425` (*three.js webgl - arraycamera*) | Renders multiple offset sub-camera frustums into tiled viewports in a single `WebGLRenderer` pass | Sterile and mathematical if unframed (`AVI-REF-0425` Q10). Ideal **only** when styled diegetically as a Victorian brass stereoscope, peephole cabinet, or side-by-side "then vs. now" memory lens. |
| **`FlyControls` / `TrackballControls` / `ArcballControls` / `MapControls`** | `AVI-REF-0587` (`FlyControls`), `0590` (`TrackballControls`), `0585` (`ArcballControls`), `0588` (`MapControls`) | Useful for aerial planetary/terrain views or unrestricted CAD tumbling | **Reject for primary Victorian rooms**: 6-DOF roll (`FlyControls`/`TrackballControls`) destroys architectural horizon stability and disorients non-gamer visitors. |

### Supporting Depth & Spatial Reveal Primitives

1. **Logarithmic Depth Buffers (`AVI-REF-0432`)**: *three.js webgl - cameras - logarithmic depth buffer* (`4.75/10`) demonstrates eliminating Z-fighting across extreme near-to-far camera ranges (`TextGeometry` markers spanning close-up to horizon). In Avi Gallery, closely layered Victorian picture frames, glass vitrine panes, and deep architectural corridors risk depth-buffer fighting. However, per `AVI-REF-0432` (Q10), enabling `logarithmicDepthBuffer: true` blindly introduces custom-shader compatibility overhead—prefer tight, dynamically tuned `camera.near` / `camera.far` bounds per room state (`near ≥ 0.1` in macro traversal; `near ≈ 0.02` only when focused on a miniature locket) before resorting to logarithmic depth.
2. **Real-Time Clipping Planes (`AVI-REF-0434`, `AVI-REF-0437`, `AVI-REF-0441`, `AVI-REF-0444`)**: Both `AVI-REF-0434` (`5.88/10`) and `AVI-REF-0437` (`5.88/10`, combining `InstancedMesh` and `Points`) show how renderer/material clipping planes slice cleanly through 3D solids. Adapted without `lil-gui` sliders, animated clipping planes allow visitors to peel back a Victorian room's wall cutaway or dissolve dust motes (`Points`) to expose concealed memory alcoves.
3. **Particle Depth Anchors (`AVI-REF-0430`)**: Although `AVI-REF-0430` (*three.js webgl - cameras*, `4.25/10`) is visually sterile, it underscores how sparse `Points` dispersed in 3D volume make camera velocity and frustum parallax immediately legible—readily adaptable as slow candlelit dust motes drifting across Victorian sunbeams.

---

## 6. Damping, FOV Modulation & Preventing Motion Sickness

Scroll-driven and spline-driven 3D galleries sit on a razor edge between **ceremonial weight** (as praised in `AVI-REF-0377` *Cartier Le Choeur Des Pierres* and `AVI-REF-0003` *Parikrama*) and **vestibular discomfort**. Synthesizing the `Lenis` (`16` refs in category), `GSAP` (`40` refs), and Three.js source patterns yields four non-negotiable motion-engineering rules for Avi Gallery:

### 1. Frame-Rate-Independent Exponential Damping
- **Two-stage smoothing**: Pair `Lenis` scroll inertia (`AVI-REF-0693`, `0691`, `0191`) for normalized scroll target $t_{\text{target}}$ with frame-rate-independent exponential smoothing on the Three.js camera:
  $$t_{\text{cam}} \leftarrow t_{\text{cam}} + (t_{\text{target}} - t_{\text{cam}})\left(1 - e^{-\lambda \cdot \Delta t}\right)$$
  Using fixed-factor `lerp(..., 0.05)` without $\Delta t$ causes cameras to feel sluggish at 60 Hz and twitchy at 120 Hz/144 Hz.
- **Grounded mass (`AVI-REF-0003` Q10)**: Avoid overly floaty, low-$\lambda$ damping during rapid wheel bursts. Calibrate $\lambda$ so camera momentum settles crisply at room `"Stops"` and artifact pedestals, conveying mahogany-and-stone architectural weight rather than zero-gravity drift.

### 2. Disciplined FOV Modulation
- **Architectural Traversal vs. Intimate Inspection**: Keep standard room and corridor traversal within a natural human-eye perspective band (`fov ≈ 45°–52°`), avoiding ultra-wide lenses (`>65°`) that warp vertical Victorian doorframes (`AVI-REF-0861`) and trigger peripheral swim.
- **Subtle Telephoto Compression on Relic Focus**: When transitioning from a room anchor into Artifact Inspection Mode (e.g., framing `AVI-REF-1048` on a desk), smoothly narrow `camera.fov` toward `32°–38°` (calling `camera.updateProjectionMatrix()` only while transitioning) alongside a slow dolly-in. This flattens perspective slightly like a museum macro lens without creating unsettling Hitchcock dolly-zoom vertigo.
- **Responsive Aspect Guard**: Clamp vertical/horizontal FOV scaling on narrow portrait viewports so wide parlor tableaux (`AVI-REF-0860`) never crop essential interactive keepsakes off-screen.

### 3. Anti-Motion-Sickness & Vestibular Safeguards
- **Zero Uncommanded Horizon Roll**: Keep `camera.up` locked to `(0, 1, 0)` across all `CatmullRomCurve3` (`AVI-REF-0451`, `0458`) and `PointerLockControls` (`AVI-REF-0591`) rigs. Banking or camera-bobbing during spline curves is the single fastest trigger of browser cybersickness.
- **Bounded Pointer Parallax**: Mouse-driven head-sway inside static room anchors (`AVI-REF-0690`, `0693`) must be clamped to small angular/positional offsets ($\pm 1.5^\circ\text{--}3^\circ$ yaw/pitch, damped smoothly) so peripheral walls never swim rapidly across the screen.
- **Avoid Scroll-Velocity Blur & Datamosh Spikes**: While optical distortion experiments appear in the broader category (`AVI-REF-0695` *Building 4WIDE*, `AVI-REF-1702` *Real-Time Datamosh Effect*, `AVI-REF-1697` *WebGPU Postprocessing Anamorphic*), aggressive radial blur or frame tearing tied to fast scroll induces eye strain and ruins archival text legibility (`AVI-REF-0690` Q10).
- **Single-Clock DOM/WebGL Lock (`AVI-REF-0690`)**: Update DOM `"Fig."` plaques (`AVI-REF-0181`) inside the exact same `requestAnimationFrame` tick as WebGL transforms; even a 16 ms lag between floating text and its 3D anchor produces perceptible judder.
- **`prefers-reduced-motion` First-Class Mode**: When `prefers-reduced-motion: reduce` is active (or toggled via an accessible UI switch), disable continuous spline sweeps, pointer parallax, and scroll-scrubbed camera travel; replace gates (`AVI-REF-0692`) with instantaneous or short opacity cross-dissolves (`AVI-REF-0467`) between static pre-composed camera presets.

---

## 7. Anti-Patterns & Exclusion Criteria

The lower tier of the deeply inspected cohort exposes specific traps that must be actively excluded from Avi Gallery's camera and parallax pipeline:

| Anti-Pattern | Corpus Evidence | Why It Fails for Avi Gallery |
|---|---|---|
| **Developer Debug Chrome in Production** | `AVI-REF-0434`, `0437`, `0432`, `0430` (`4.25–5.88/10`) | Exposing `Stats` FPS overlays, `lil-gui` sliders, or raw frustum/clipping helpers shatters Victorian period immersion. |
| **Promotional Noise Masquerading as WebGL** | `AVI-REF-0688` (*Black Friday 2026*, `2.00/10`) | Page-wide theme script tags (`Three.js`, `GSAP`, `Lenis`) created false-positive HTML signatures on a WordPress affiliate post pitching `LayerSlider` and drag-and-drop builders. |
| **SaaS Cadence & Empty Client Shells** | `AVI-REF-0178` (`6.25/10`), `AVI-REF-0376` (`7.75/10` critique) | Marketing H1–H3 conversion copy and empty SSR DOM shells (`Observed H1-H3: []`) undermine semantic accessibility and contemplative storytelling. |
| **Literal Retro-Tech / Arcade Gimmicks** | `AVI-REF-0691` (`7.50/10` critique), `AVI-REF-0690` (`7.38/10` critique) | CRT monitor bezels, character-select turntables, and cyber-glass blur clash with candlelit brass, mahogany, and daguerreotype patina. |
| **Flat-Only 2.5D Without Inspection Depth** | `AVI-REF-0186` (`7.50/10` critique), `AVI-REF-0191` (`6.88/10` critique) | Lateral or vertical 2.5D plane panning without true 3D room volume or tactile close-up inspection reduces a memory mansion to a decorative landing page. |

---

## 8. Avi Gallery Camera Architecture Blueprint

Synthesizing all **138** references and **16** deep inspections into a concrete state machine yields a unified, accessible **Hybrid Rail-and-Inspect Camera System** for Avi Gallery:

| Spatial State | Primary Camera Rig | FOV & Near/Far | Damping & Input Model | Archival UI & Accessibility Behavior |
|---|---|---|---|---|
| **1. Threshold & Portal Gate** (`AVI-REF-0180`, `0692`, `0467`) | `CatmullRomCurve3` segment (`getPointAt(t)`) driven by master scalar `t` | `fov: 48°` · `near: 0.1, far: 120` | Scroll (`Lenis`) + `GSAP` gate snap; $\lambda \approx 6.0$ | `RenderTransitionPass` (`AVI-REF-0467`) or doorway sweep; reduced-motion swaps to 400 ms fade |
| **2. Corridor & Gallery Walk** (`AVI-REF-0693`, `0186`, `0861`) | Constrained spline rail (`CatmullRomCurve3`) + optional desktop `PointerLockControls` (`AVI-REF-0591`) | `fov: 50°` · `near: 0.1, far: 100` | Scroll advances rail; pointer adds clamped $\pm 2^\circ$ head-sway | Hybrid 2.5D layered cutouts (`AVI-REF-0693`) kept strictly within corridor sightlines |
| **3. Room Anchor ("Stop")** (`AVI-REF-0003`, `0859`, `0860`) | Stationary eased anchor + clamped look-around (`yaw ±35°`, `pitch ±18°`) | `fov: 46°` · `near: 0.08, far: 80` | Free pause at chapter stop; `Raycaster` (`AVI-REF-0591`, `1679`) highlights glowing relics | DOM `"Fig."` plaques (`AVI-REF-0181`) synced on unified clock (`AVI-REF-0690`) |
| **4. Artifact Inspection** (`AVI-REF-0434`, `1048`, `0263`) | Clamped `OrbitControls` (`AVI-REF-0589`) around relic pivot | `fov: 35°` · `near: 0.02, far: 25` | `enableDamping = true`, `enablePan = false`, polar/azimuth clamps | Optional animated clipping-plane cutaway (`AVI-REF-0434`) or hinged lid reveal; `ESC` / button returns to Room Anchor |
| **5. Optical Stereoscope** (`AVI-REF-0425`) | `ArrayCamera` (2–3 synchronized sub-frustums) inside ornate brass bezel | `fov: 38°` per lens | Toggleable side-by-side memory era comparison | Diegetic brass binocular/stereoscope mask; single-lens fallback on narrow mobile viewports |

This architecture preserves the best of the corpus: the **featherweight depth** of `AVI-REF-0693`, the **deterministic single-scalar room gating** of `AVI-REF-0692`, the **scholarly `"Fig."` specimen clarity** of `AVI-REF-0181`, the **frame-locked DOM/WebGL integration** of `AVI-REF-0690`, and the **disciplined Three.js camera rig separation** verified across `AVI-REF-0589`, `0591`, `0451`, `0458`, `0434`, and `0425`—while honoring visitor agency and vestibular comfort at every threshold.


---

## Verified Deep-Inspection & Corpus Appendix


### Deeply Inspected References in Parallax & Camera-Driven (16 of 138 total verified)

#### `AVI-REF-0693` — Sketching the Impossible: A 3D Portfolio Built Without a Single 3D Model *(Score: 8.25/10)*
- **Creator / Studio:** Tomasz Szmajda | **Platform:** Codrops | **Date:** 2026-06-11 | **Format:** Technical tutorial / case study
- **URL:** [https://tympanus.net/codrops/2026/06/11/sketching-the-impossible-a-3d-portfolio-built-without-a-single-3d-model/](https://tympanus.net/codrops/2026/06/11/sketching-the-impossible-a-3d-portfolio-built-without-a-single-3d-model/) | **Preview:** [Image](https://tympanus.net/codrops/wp-content/uploads/2026/05/Bez-nazwy-1076-x-672-px-770-x-470-px-1200-x-900-px.png)
- **Evidence:** Codrops article; keywords: parallax | Live HTML signatures: Three.js, WebGL, WebGPU, GSAP, Lenis, GLSL/Shaders
- **Scores:** Visual `9` · Artistic `8` · Spatial `8` · Interaction `7` · Story `9` · Feasibility `9` · Memory `8` · Victorian `8`
1. **Visual composition:** Case study of an award-winning 3D portfolio featuring a hand-drawn aesthetic built entirely as an infinite corridor of flat geometry without any 3D Blender models. Evokes layered theatrical flats or illustrated pop-up books.
2. **Spatial architecture:** Constructs an infinite 3D corridor exclusively from arranged flat planes in 3D space, proving evocative spatial depth does not require sculpted meshes. The inspected Codrops URL is the creator's technical story.
3. **Visitor interaction:** Documented experience invites visitors to travel down an infinite parallax 3D corridor populated by hand-drawn flat-geometry scenes. On the Codrops article URL, visitors read the making-of breakdown.
4. **Camera behavior:** Corridor camera gliding along a depth axis through layered flat planes, leveraging parallax (`keywords: parallax`) to produce persuasive spatial depth.
5. **Depth & perspective:** Achieves rich perspective solely through z-axis spacing of 2D planes—structurally akin to a Victorian toy theatre or multiplane diorama—at minimal geometric cost.
6. **Media, object & text integration:** Hand-drawn visual assets and 3D corridor planes share one unified illustrated language, eliminating the uncanny mismatch between photorealistic 3D meshes and 2D artwork.
7. **Memorability:** Building an award-winning 3D universe with zero 3D models by turning flat hand-drawn planes into an infinite corridor is genuinely inventive and immediately recognizable.
8. **Technical techniques:** Documents building a 3D infinite corridor from flat geometry planes with parallax and a hand-drawn aesthetic. Codrops HTML signatures expose Three.js, WebGL, WebGPU, GSAP, Lenis, and GLSL/Shaders alongside WordPress jQuery scripts on the article page.
9. **Worth learning:** Directly applicable to Avi Gallery: combine real 3D room framing with layered flat-plane Victorian engravings, paper-theatre cutouts, or stereoscopic shadowboxes to achieve lush depth and illustration charm with tiny GPU budgets.
10. **Avoid copying:** Avoid relying on flat billboards where unrestricted orbit cameras can reveal paper-thin edges; keep flat-plane cutouts inside controlled corridor sightlines or framed interiors.

#### `AVI-REF-0692` — ZERO: The Engineering Behind a Defiant Interactive Narrative *(Score: 8.0/10)*
- **Creator / Studio:** Sindhur Dutta | **Platform:** Codrops | **Date:** 2026-07-17 | **Format:** Technical tutorial / case study
- **URL:** [https://tympanus.net/codrops/2026/07/17/zero-the-engineering-behind-a-defiant-interactive-narrative/](https://tympanus.net/codrops/2026/07/17/zero-the-engineering-behind-a-defiant-interactive-narrative/) | **Preview:** [Image](https://tympanus.net/codrops/wp-content/uploads/2026/07/coverzero.jpeg)
- **Evidence:** Codrops article; keywords: webgl | Live HTML signatures: Three.js, WebGL, WebGPU, GSAP, GLSL/Shaders
- **Scores:** Visual `8` · Artistic `8` · Spatial `9` · Interaction `7` · Story `9` · Feasibility `8` · Memory `8` · Victorian `7`
1. **Visual composition:** Engineering case study of ZERO, a cinematic scroll-driven WebGL narrative organized into six sequential stages separated by five dramatic gates. Designed for cohesive theatrical progression across devices.
2. **Spatial architecture:** Documented architecture sequences six 3D narrative stages behind five gated transitions, all coordinated by one scalar progress variable ("one number drives everything"). The inspected Codrops URL is the engineering postmortem.
3. **Visitor interaction:** Documented interaction uses continuous scroll-driven WebGL navigation across desktop and mobile to advance through six stages and five narrative gates. Visitors on the Codrops URL read the technical breakdown.
4. **Camera behavior:** Deterministic scroll-driven camera and stage choreography governed by a single normalized master number, ensuring consistent pacing through every gate.
5. **Depth & perspective:** True 3D WebGL depth staged with web-optimized 3D assets ("Preparing the 3D for the web") tuned to maintain perspective richness on both desktop and mobile.
6. **Media, object & text integration:** Narrative pacing directly drives the 3D engine so story chapters ("six stages, five gates") and spatial transitions operate as one synchronized system.
7. **Memorability:** Driving an entire six-stage, five-gate 3D narrative from a single master number across mobile and desktop is exceptionally disciplined and memorable. Gated thresholds give transitions emotional weight.
8. **Technical techniques:** Documents a scroll-driven WebGL pipeline with single-number state architecture, 3D web asset preparation, and desktop/mobile performance optimizations. Codrops page HTML tokens list Three.js, WebGL, WebGPU, GSAP, and GLSL/Shaders alongside WordPress scripts.
9. **Worth learning:** Highly valuable for Avi Gallery: structure memory chapters as gated rooms/stages driven by one master timeline number, and budget early for web-specific 3D asset optimization so mobile runs smoothly.
10. **Avoid copying:** Avoid rigid linear-only scroll locking that prevents visitors from pausing to freely orbit or inspect Victorian memory artifacts up close.

#### `AVI-REF-0181` — Hanusek Studio *(Score: 7.75/10)*
- **Creator / Studio:** john-hanusek | **Platform:** Awwwards | **Date:** Nov 10, 2026 | **Format:** Live interactive website
- **URL:** [https://hanusek.com](https://hanusek.com) | **Preview:** [Image](https://assets.awwwards.com/awards/submissions/2026/10/6add290266ca2249173907.png)
- **Evidence:** Awwwards tags: design-agencies, scrolling, typography, 3d, animation, parallax | Live HTML signatures: Three.js
- **Scores:** Visual `8` · Artistic `8` · Spatial `7` · Interaction `8` · Story `8` · Feasibility `9` · Memory `7` · Victorian `7`
1. **Visual composition:** Combines editorial "Fig."-numbered typography with an orbiting hero and bespoke Three.js bot crew characters. The visual voice feels tactile, hand-crafted, and playfully technical like an inventor's specification sheet.
2. **Spatial architecture:** Organized around an orbiting 3D hero focal point followed by scroll-driven parallax sections introducing the crew and workflow ("Architect. Build. Run. Care."). Hand-coded scripts keep the spatial flow lean and focused.
3. **Visitor interaction:** Visitors scroll through parallax scenes where an interactive Three.js bot crew and orbiting hero respond to progression. Its hand-coded lightweight architecture keeps interactions snappy and direct.
4. **Camera behavior:** Features orbital motion in the hero alongside scroll-driven parallax camera shifts across editorial chapters. Camera pacing highlights both 3D character silhouettes and numbered technical annotations.
5. **Depth & perspective:** True Three.js 3D geometry (orbiting hero and bot crew) provides tangible parallax depth against crisp editorial typography. The interplay of 3D figures and flat "Fig."-numbered callouts creates a diorama-like schematic depth.
6. **Media, object & text integration:** Pairs "Fig."-numbered editorial captions and punchy declarative headings ("Meet the crew.", "Architect. Build. Run. Care.") directly with 3D Three.js objects. The scientific-plate numbering system binds text to 3D models cohesively.
7. **Memorability:** Distinctively memorable for its hand-coded craft and clever "Fig."-numbered editorial system paired with charming Three.js figures. It proves a small build can achieve strong personality without heavy framework overhead.
8. **Technical techniques:** Hand-coded frontend using lightweight modular scripts (`/site.js`, `/pages.js`, `/hform.js`) paired with a verified Three.js signature for the orbiting hero and 3D bot crew.
9. **Worth learning:** Worth borrowing the "Fig."-numbered archival plate typography to label 3D memory artifacts in a Victorian naturalist or cabinet-of-curiosities style, along with its lean Three.js setup.
10. **Avoid copying:** Avoid the modern AI-agent bot crew iconography and startup-service pitch copy ("takes real work off your plate"). Translate the "Fig." specimen aesthetic into antique brass plates and Victorian memory objects instead.

#### `AVI-REF-0180` — Wiro *(Score: 7.62/10)*
- **Creator / Studio:** nasir-baradari | **Platform:** Awwwards | **Date:** Nov 10, 2026 | **Format:** Live interactive website
- **URL:** [https://wiro.ae/](https://wiro.ae/) | **Preview:** [Image](https://assets.awwwards.com/awards/submissions/2026/10/6adc79b752f4d344172959.jpg)
- **Evidence:** Awwwards tags: business-corporate, technology, art-illustration, storytelling, animation, colorful | Live HTML signatures: Canvas2D/WebGL, Next.js
- **Scores:** Visual `8` · Artistic `8` · Spatial `8` · Interaction `8` · Story `9` · Feasibility `8` · Memory `7` · Victorian `5`
1. **Visual composition:** Opens in a colourful, illustrative "chaotic office" scene before transitioning into structured clarity ("Organize Your Chaos"). Expressive art-illustration styling gives an operations platform playful theatricality.
2. **Spatial architecture:** Uses an environmental threshold narrative—opening inside a cluttered office and walking the visitor through a window into an ordered workspace ("Projects", "Clients", "Finance"). The window portal serves as a strong spatial metaphor for transformation.
3. **Visitor interaction:** Visitors progress via scroll- and camera-driven storytelling that transitions from cluttered chaos into navigable system modules. Interaction rewards scrolling with narrative world-shifting.
4. **Camera behavior:** Employs a literal spatial portal transition—moving the camera through a window from an interior chaos scene into a new vista—paired with scroll-triggered animation. Camera movement directly dramatizes the site's core thesis.
5. **Depth & perspective:** Combines Canvas2D/WebGL rendering with foreground-to-background portal transitions ("through a window") to establish clear spatial depth. Illustrative layering reinforces atmospheric perspective.
6. **Media, object & text integration:** Anchors playful illustrated scenes with concise editorial statements ("Organize Your Chaos", "One system for every page your agency runs") and modular labels. Visual metaphor and copy reinforce each other seamlessly.
7. **Memorability:** Highly memorable thanks to its theatrical "walk through a window out of chaos" opening hook. Even though it promotes an agency OS, the spatial portal concept leaves a lasting narrative impression.
8. **Technical techniques:** Built with Next.js (`/_next/static/chunks/...`) and Canvas2D/WebGL signatures powering the illustrated animated transitions. No Three.js token was observed in initial HTML.
9. **Worth learning:** Highly worth adopting the architectural portal transition—moving the camera through a window or doorway to shift emotional states (e.g., cluttered reality into a serene Victorian memory conservatory). This spatial storytelling beat fits Avi Gallery's memory theme closely.
10. **Avoid copying:** Avoid the bright, colourful agency-SaaS illustration palette and corporate module taxonomy ("Projects, Clients, Finance"). Avi Gallery requires muted Victorian patina, chiaroscuro lighting, and poetic memory artifacts.

#### `AVI-REF-0186` — Later&#039;s Made You Look *(Score: 7.5/10)*
- **Creator / Studio:** WLCR | **Platform:** Awwwards | **Date:** Oct 24, 2026 | **Format:** Live interactive website
- **URL:** [https://www.awwwards.com/sites/laters-made-you-look](https://www.awwwards.com/sites/laters-made-you-look) | **Preview:** [Image](https://assets.awwwards.com/awards/submissions/2026/10/6ac5924ab0857020652275.jpg)
- **Evidence:** Awwwards tags: business-corporate, culture-education, promotional, horizontal-layout, parallax, scrolling | Live HTML signatures: WebGL, GSAP
- **Scores:** Visual `7` · Artistic `8` · Spatial `7` · Interaction `8` · Story `8` · Feasibility `8` · Memory `8` · Victorian `6`
1. **Visual composition:** An editorial, immersive digital gallery built to translate a physical Austin SXSW exhibition into a horizontal web showcase. Composition honors creator portraiture and exhibition curation with promotional polish.
2. **Spatial architecture:** Uses a horizontal-layout gallery corridor that mirrors walking along a physical exhibition wall. Translating a real-world Austin exhibit online gives the digital space grounded curatorial logic.
3. **Visitor interaction:** Visitors traverse the horizontal exhibition via scroll-driven parallax orchestrated with GSAP and WebGL. The lateral motion evokes physically strolling past mounted gallery installations.
4. **Camera behavior:** Driven by horizontal scroll-linked camera panning (`horizontal-layout`, `Parallax & Camera-Driven`) with GSAP-eased parallax layers. Moving sideways instead of downward turns browser scrolling into a gallery walk.
5. **Depth & perspective:** WebGL rendering paired with multi-plane horizontal parallax separates exhibition foreground frames from background wall layers. Perspective simulates moving laterally across a physical gallery room.
6. **Media, object & text integration:** Frames creator exhibits and editorial storytelling within an online cultural gallery format, pairing visual installations with campaign narrative. Exhibition-style spacing keeps text integrated like wall placards.
7. **Memorability:** Memorable as a faithful digital extension of a physical cultural exhibit, transforming campaign promotion into an atmospheric stroll. The horizontal gallery walk lingers far longer than a standard vertical landing page.
8. **Technical techniques:** Verified stack uses WebGL for gallery rendering and GSAP for horizontal parallax and scroll-driven animation choreography. No Three.js token or script source sample was exposed in initial HTML.
9. **Worth learning:** Strongly worth learning how a physical exhibition translates into a horizontal parallax corridor in WebGL/GSAP, maintaining spatial continuity and curatorial pacing. Ideal inspiration for walking along a Victorian portrait gallery or memory hall.
10. **Avoid copying:** Avoid bright SXSW promotional campaign branding or purely 2.5D horizontal scrolling without true 3D room enclosure. Avi Gallery should offer volumetric depth and close object inspection, not only lateral panning.

#### `AVI-REF-0691` — The Department Is Open: Building the PX PUSH Website *(Score: 7.5/10)*
- **Creator / Studio:** Lewis Webber | **Platform:** Codrops | **Date:** 2026-08-07 | **Format:** Technical tutorial / case study
- **URL:** [https://tympanus.net/codrops/2026/08/07/the-department-is-open-building-the-px-push-website/](https://tympanus.net/codrops/2026/08/07/the-department-is-open-building-the-px-push-website/) | **Preview:** [Image](https://tympanus.net/codrops/wp-content/uploads/2026/07/PXPUSH-Codrops.jpg)
- **Evidence:** Codrops article; keywords: three.js | Live HTML signatures: Three.js, WebGL, WebGPU, GSAP, Lenis, GLSL/Shaders
- **Scores:** Visual `8` · Artistic `8` · Spatial `7` · Interaction `7` · Story `8` · Feasibility `8` · Memory `7` · Victorian `7`
1. **Visual composition:** Case study of a studio site unified around one physical metaphor—an old, always-on machine seen through a screen—blending mechanical atmosphere with clean interactive framing.
2. **Spatial architecture:** Documented architecture divides Three.js into three separate scenes with distinct jobs, including a rotating founder showcase behind a screen-framing viewport. The inspected Codrops URL is a structured editorial case study.
3. **Visitor interaction:** Documented interactions frame the visitor as looking through an active machine screen while rotating 3D subjects like a character-select interface. On the Codrops page itself, users read the stack and scene breakdown.
4. **Camera behavior:** Centered on "The Screen You're Looking Through," implying a bounded viewport perspective looking into dedicated Three.js scenes and rotating turntables.
5. **Depth & perspective:** Depth is established through multi-scene Three.js staging and rotating 3D models framed behind a persistent screen metaphor.
6. **Media, object & text integration:** Studio messaging and 3D subjects coexist inside one overarching mechanical conceit rather than feeling like separate marketing blocks.
7. **Memorability:** Anchoring every design decision to one tactile metaphor ("an old, always-on machine") and splitting Three.js into three purposeful scenes gives the build rare conceptual clarity.
8. **Technical techniques:** Explicitly documents a Nuxt and Three.js stack organized as "Three Scenes, Three Jobs" on WebGL. Codrops page HTML signatures also list WebGPU, GSAP, Lenis, and GLSL/Shaders alongside WordPress jQuery scripts on the article page.
9. **Worth learning:** Worth adopting two practices: committing to one physical governing metaphor (e.g., a Victorian optical cabinet) and splitting Three.js into specialized scenes with distinct responsibilities for cleaner architecture.
10. **Avoid copying:** Avoid literal modern subscription-studio tropes, CRT monitor gimmicks, or arcade "character-select" turntable mechanics that cheapen intimate Victorian memories.

#### `AVI-REF-0690` — Inside HAOQI.DESIGN: Letting DOM and WebGL Share a Retro-Futurist Stage *(Score: 7.38/10)*
- **Creator / Studio:** Haoqi | **Platform:** Codrops | **Date:** 2026-08-15 | **Format:** Technical tutorial / case study
- **URL:** [https://tympanus.net/codrops/2026/08/15/inside-haoqi-design-letting-dom-and-webgl-share-a-retro-futurist-stage/](https://tympanus.net/codrops/2026/08/15/inside-haoqi-design-letting-dom-and-webgl-share-a-retro-futurist-stage/) | **Preview:** [Image](https://tympanus.net/codrops/wp-content/uploads/2026/08/Cover.png)
- **Evidence:** Codrops article; keywords: webgl, shader, css | Live HTML signatures: Three.js, WebGL, WebGPU, GSAP, Lenis, GLSL/Shaders
- **Scores:** Visual `8` · Artistic `8` · Spatial `8` · Interaction `7` · Story `7` · Feasibility `8` · Memory `7` · Victorian `6`
1. **Visual composition:** Technical case study of a retro-futurist portfolio where DOM typography and CSS layouts share an exact frame with refractive WebGL glass shaders. The interplay creates a tightly unified visual surface.
2. **Spatial architecture:** Documented architecture binds a 2D DOM plane and a WebGL stage to shared scroll and pointer coordinate systems so HTML and 3D shaders occupy identical spatial positions. The Codrops URL presents this as an illustrated technical breakdown.
3. **Visitor interaction:** The documented HAOQI.DESIGN site drives synchronized scroll and pointer-reactive shader interactions across DOM and WebGL on the same frame. On the inspected Codrops URL, visitors read the technical guide.
4. **Camera behavior:** Driven by a single unified scroll source locking DOM scroll offsets and WebGL transforms together on the same frame without lag or desynchronization.
5. **Depth & perspective:** Depth emerges from layering crisp DOM content with custom GLSL glass shaders and pointer-tracked WebGL planes in a single coordinate system. This avoids the disconnected feel of typical HTML overlays on 3D canvases.
6. **Media, object & text integration:** Solves one of WebGL's hardest problems by keeping text as sharp DOM/CSS while aligning WebGL shader effects to the exact frame. Ideal for pairing legible Victorian plaques with 3D glass vitrines.
7. **Memorability:** Frame-locked DOM and WebGL synchronization with refractive glass shaders makes the page feel like a single cohesive optical instrument.
8. **Technical techniques:** Documents WebGL, custom glass GLSL shaders, CSS/DOM sync, one shared scroll source, and a unified pointer coordinate system (matching `webgl, shader, css` and Codrops HTML tokens, while the article page loads WordPress/Codrops scripts).
9. **Worth learning:** Essential pattern for Avi Gallery: use one shared scroll/clock source and unified pointer coordinates so HTML archival captions and WebGL vitrine glass shaders align with zero frame drift.
10. **Avoid copying:** Avoid retro-futurist styling, cyber palettes, or heavy full-screen glass blur that compromises crisp Victorian serif legibility and archival photo grain.

#### `AVI-REF-0415` — Sunstill *(Score: 7.25/10)*
- **Creator / Studio:** Featured on One Page Love | **Platform:** One Page Love | **Date:** Not listed | **Format:** Live interactive website (listing)
- **URL:** [https://onepagelove.com/sunstill](https://onepagelove.com/sunstill) | **Preview:** [Image](https://assets.onepagelove.com/cdn-cgi/image/width=1200,height=628,fit=cover,gravity=top,format=jpg,quality=85/wp-content/uploads/2026/11/opl-screenshot-sunstill-1795086762751-desktop.jpg)
- **Evidence:** One Page Love showcase at https://onepagelove.com/sunstill | Live HTML signatures: Three.js, GSAP
- **Scores:** Visual `7` · Artistic `8` · Spatial `7` · Interaction `7` · Story `8` · Feasibility `8` · Memory `7` · Victorian `6`
1. **Visual composition:** Single-page showcase "Sunstill" categorized under Parallax & Camera-Driven on One Page Love, emphasizing atmospheric camera-led composition. Specific visual assets are not exposed beyond the OPL directory metadata.
2. **Spatial architecture:** Built as a single-page parallax and camera-driven experience using Three.js and GSAP. Exact spatial staging is unverified because the deep snippet reflects the One Page Love listing wrapper.
3. **Visitor interaction:** Verified live interactive website listing with Three.js and GSAP signatures, indicating scroll-driven camera progression and interactive parallax responsiveness. Only OPL's listing scripts appear in the snippet sample.
4. **Camera behavior:** Explicitly categorized as Parallax & Camera-Driven, pairing Three.js and GSAP to drive smooth camera motion and layered parallax across the page. Exact easing and scroll-lock mechanics are not visible in the snippet.
5. **Depth & perspective:** Camera-driven parallax with Three.js establishes clear foreground-to-background separation and atmospheric depth. Specific FOV or shader fog parameters are unconfirmed from the listing HTML.
6. **Media, object & text integration:** Single-page editorial showcase blending narrative headings and visual plates with parallax camera motion. Direct integration details inside the target site are not captured in the OPL wrapper snippet.
7. **Memorability:** Evocative title ("Sunstill") and camera-driven parallax classification give it strong mood-setting potential for contemplative, light-drenched memory scenes.
8. **Technical techniques:** Tech evidence reports Three.js and GSAP signatures for the showcase; the One Page Love listing snippet contains `opl-masonry.js`, `opl-home-overview.js`, `opl-floating-pagi.js`, and Plausible analytics.
9. **Worth learning:** Worth studying camera-driven parallax rhythms with GSAP and Three.js to guide visitors gently through suspended, quiet moments—directly applicable to Avi Gallery's memory walkthroughs.
10. **Avoid copying:** Avoid rigid linear scroll-jacking where users cannot pause to inspect individual Victorian relics at their own pace.

#### `AVI-REF-0191` — Columbus Travel *(Score: 6.88/10)*
- **Creator / Studio:** Ruler Digital Agency | **Platform:** Awwwards | **Date:** Oct 3, 2026 | **Format:** Live interactive website
- **URL:** [https://columbus-travel.com/](https://columbus-travel.com/) | **Preview:** [Image](https://assets.awwwards.com/awards/submissions/2026/09/6aabd93ae15c3579982358.png)
- **Evidence:** Awwwards tags: business-corporate, animation, parallax, responsive-design, scrolling, 404-pages | Live HTML signatures: GSAP, Lenis
- **Scores:** Visual `7` · Artistic `7` · Spatial `6` · Interaction `7` · Story `8` · Feasibility `9` · Memory `6` · Victorian `5`
1. **Visual composition:** Frames maritime and corporate travel around a metaphorical vertical flight ascent above the clouds. Visual storytelling turns dry logistics and figures into an atmospheric journey.
2. **Spatial architecture:** Structured as a continuous vertical altitude climb—rising above the clouds—mapping services and global metrics onto atmospheric strata. Space is organized by elevation rather than enclosed rooms.
3. **Visitor interaction:** Visitors drive the ascent through smooth Lenis-powered scrolling coupled with GSAP-animated parallax clouds and data reveals. Lenis scroll inertia makes progression feel like gliding upward.
4. **Camera behavior:** Vertical scroll-driven camera ascent (`Parallax & Camera-Driven`) smoothly elevates the viewer through cloud strata via Lenis and GSAP. Motion stays locked to an ascending axis with atmospheric parallax offsets.
5. **Depth & perspective:** Depth relies on multi-layered parallax planes and GSAP animation timing rather than verified 3D WebGL geometry (no Three.js or WebGL tokens observed in initial HTML). Overlapping cloud layers still convey effective altitude.
6. **Media, object & text integration:** Integrates service copy, travel figures, and global reach statistics directly into the ascending cloud narrative. Metrics feel embedded in a voyage rather than isolated in corporate tables.
7. **Memorability:** Memorable for reframing corporate and maritime travel as a poetic flight above the clouds. That single cohesive spatial metaphor elevates otherwise conventional corporate content.
8. **Technical techniques:** Runs on a custom WordPress theme (`wp-content/themes/columbus-travel`) with jQuery 3.7.1, GSAP for animations, and Lenis for smooth scroll inertia. No WebGL or Three.js signatures were observed in initial HTML.
9. **Worth learning:** Worth adopting Lenis smooth-scroll damping paired with GSAP choreography to give vertical or ascending transitions weightless grace. A vertical ascent metaphor could inspire a Victorian hot-air balloon or clocktower memory climb.
10. **Avoid copying:** Avoid relying solely on DOM/jQuery parallax layers or corporate travel stats layouts when building a rich 3D memory world. Avi Gallery needs real-time 3D lighting and tactile objects rather than flat cloud overlays.

#### `AVI-REF-0178` — Factura *(Score: 6.25/10)*
- **Creator / Studio:** Tubik, Ernest Asanov | **Platform:** Awwwards | **Date:** Nov 24, 2026 | **Format:** Live interactive website
- **URL:** [https://getfactura.app/](https://getfactura.app/) | **Preview:** [Image](https://assets.awwwards.com/awards/submissions/2026/11/6af1b7182219c408435711.png)
- **Evidence:** Awwwards tags: technology, web-interactive, startups, parallax, typography, 3d | Live HTML signatures: Canvas2D/WebGL, Nuxt
- **Scores:** Visual `7` · Artistic `7` · Spatial `7` · Interaction `7` · Story `6` · Feasibility `9` · Memory `4` · Victorian `3`
1. **Visual composition:** Pairs clean B2B fintech typography with a live 3D hero scene (`3d` tag) as the visual centerpiece. High-clarity product storytelling balances technical credibility with dimensional polish.
2. **Spatial architecture:** Structured as a Nuxt-powered narrative landing flow anchored around a central 3D scene and parallax product sections. Space unfolds sequentially ("One invoice, start to finish") rather than as an open gallery.
3. **Visitor interaction:** Visitors scroll through parallax chapters and interact around the live 3D focal scene while reading workflow beats and customer stories. Interaction guides comprehension of a linear product journey.
4. **Camera behavior:** Driven by parallax and scroll-synchronized camera progression (`Parallax & Camera-Driven`) that steers attention through product stages. Camera framing prioritizes crisp readability over free exploration.
5. **Depth & perspective:** Uses Canvas2D/WebGL rendering for a live 3D centerpiece combined with parallax layering across feature blocks. Perspective creates dimensional hierarchy for abstract financial workflows.
6. **Media, object & text integration:** Direct, benefit-led headlines ("Get Paid on Every Invoice", "Customer story: Kestrel") sit cleanly alongside the 3D scene and parallax visuals. Copy drives functional clarity while 3D visuals serve as conceptual anchors.
7. **Memorability:** Polished and commercially persuasive for a fintech launch, though its startup utility framing is emotionally distant from memory curation. Memorable for integrating a live 3D centerpiece cleanly into a Nuxt marketing flow.
8. **Technical techniques:** Built on Nuxt (`/_nuxt/Cn0wK6-f.js`) with Canvas2D/WebGL signatures driving the live 3D scene and parallax motion. No specific Three.js token was observed in initial HTML.
9. **Worth learning:** Worth learning how a persistent live 3D focal artifact can anchor a multi-beat narrative ("start to finish") without overwhelming text legibility. Its chaptered parallax pacing translates well to guided memory sequences.
10. **Avoid copying:** Avoid the SaaS marketing cadence, conversion-focused H1-H3 copy style, and sterile fintech 3D iconography. Avi Gallery should invite contemplative wandering rather than pitching a B2B workflow.

#### `AVI-REF-0434` — three.js webgl - clipping planes *(Score: 5.88/10)*
- **Creator / Studio:** Three.js Contributors (mrdoob/three.js) | **Platform:** Three.js Examples | **Date:** Continuous (Three.js dev) | **Format:** Live WebGL/WebGPU experiment
- **URL:** [https://threejs.org/examples/#webgl_clipping](https://threejs.org/examples/#webgl_clipping) | **Preview:** [Image](https://raw.githubusercontent.com/mrdoob/three.js/dev/examples/screenshots/webgl_clipping.jpg)
- **Evidence:** Inspected source webgl_clipping.html: WebGLRenderer, OrbitControls
- **Scores:** Visual `5` · Artistic `4` · Spatial `6` · Interaction `7` · Story `6` · Feasibility `9` · Memory `6` · Victorian `4`
1. **Visual composition:** Clean geometric study showcasing real-time cross-section slicing inside WebGLRenderer. Visual emphasis rests on crisp clipped edges and material interiors rather than ornamental storytelling.
2. **Spatial architecture:** Minimal studio-like staging designed to demonstrate spatial clipping planes cutting through 3D geometry. Provides an evocative conceptual metaphor for revealing hidden interior layers inside a memory room or artifact.
3. **Visitor interaction:** Combines OrbitControls for free 3D inspection with lil-gui controls to adjust clipping planes in real time. Responsive and tactile, though mediated by a developer debug panel rather than diegetic UI.
4. **Camera behavior:** Driven by standard OrbitControls around the clipped subject, keeping the object centered while the visitor inspects cutaways from any angle. Straightforward orbit mechanics suitable for artifact inspection mode.
5. **Depth & perspective:** Real-time clipping planes expose interior volume and layered depth that would otherwise stay occluded. Offers a compelling spatial-reveal mechanic for peeking inside Victorian lockets, cabinets, or alcoves.
6. **Media, object & text integration:** No external media loaders or 3D text are present; interface elements consist strictly of lil-gui sliders and Stats readouts. All focus remains on procedural geometry slicing.
7. **Memorability:** Moderately memorable for its crisp, surgical cross-section reveals of 3D forms. Visually austere on its own, yet conceptually striking if adapted to uncover concealed memories.
8. **Technical techniques:** Uses Three.js, WebGLRenderer, OrbitControls, GUI (lil-gui.module.min.js), and Stats (stats.module.js) per webgl_clipping.html. Demonstrates renderer and material clipping plane mechanics.
9. **Worth learning:** Worth learning Three.js clipping plane mechanics for architectural cutaways, diorama cross-sections, or memory-layer reveals in Avi Gallery. Also illustrates standard pairing of OrbitControls with live parameter controls.
10. **Avoid copying:** Avoid exposing lil-gui debug panels or Stats counters to visitors, and avoid stark untextured demo geometry. Replace developer sliders with scroll, cursor, or tactile Victorian brass-dial controls.

#### `AVI-REF-0437` — three.js webgl - clipping planes - advanced *(Score: 5.88/10)*
- **Creator / Studio:** Three.js Contributors (mrdoob/three.js) | **Platform:** Three.js Examples | **Date:** Continuous (Three.js dev) | **Format:** Live WebGL/WebGPU experiment
- **URL:** [https://threejs.org/examples/#webgl_clipping_advanced](https://threejs.org/examples/#webgl_clipping_advanced) | **Preview:** [Image](https://raw.githubusercontent.com/mrdoob/three.js/dev/examples/screenshots/webgl_clipping_advanced.jpg)
- **Evidence:** Inspected source webgl_clipping_advanced.html: WebGLRenderer, OrbitControls, InstancedMesh, Points
- **Scores:** Visual `6` · Artistic `5` · Spatial `7` · Interaction `7` · Story `5` · Feasibility `8` · Memory `5` · Victorian `4`
1. **Visual composition:** Complex multi-plane slicing demonstration combining InstancedMesh arrays and Points inside WebGLRenderer. Visually denser and more sculptural than basic clipping, with crisp faceted intersections.
2. **Spatial architecture:** Spatializes repeated InstancedMesh structures and Points volumes carved by multiple intersecting clipping planes. Shows how dense repeating geometry can be sculpted dynamically in 3D space.
3. **Visitor interaction:** Visitor inspects the multi-plane carved volume using OrbitControls and manipulates clipping parameters via lil-gui. Offers high real-time responsiveness, though still framed as an engineering sandbox.
4. **Camera behavior:** Relies on OrbitControls for smooth orbiting and zooming around the instanced assembly. Keeps camera navigation predictable while clipping planes transform the visible structure.
5. **Depth & perspective:** Multiple clipping planes combined with InstancedMesh repetition and Points create rich volumetric depth and layered occlusion. The interplay of sliced solids and point clouds gives strong 3D spatial readability.
6. **Media, object & text integration:** No external media assets or 3D text are loaded; interface elements are strictly lil-gui controls and Stats. Purely geometry- and clipping-state-driven.
7. **Memorability:** More visually striking than the basic clipping example thanks to intersecting plane volumes and InstancedMesh complexity. Still reads as a mathematical sculpture rather than an emotional memory space.
8. **Technical techniques:** Built with Three.js, WebGLRenderer, OrbitControls, InstancedMesh, Points, GUI (lil-gui.module.min.js), and Stats per webgl_clipping_advanced.html. Highlights instanced rendering paired with multi-plane clipping.
9. **Worth learning:** Worth learning how InstancedMesh and Points behave under multi-plane clipping—useful for rendering dense Victorian filigree, dust motes, or repeating gallery arches that dissolve along spatial boundaries.
10. **Avoid copying:** Avoid lil-gui developer chrome and abstract geometric primitives detached from period materiality. Keep clipping transitions atmospheric rather than harsh mathematical cuts unless stylistically intentional.

#### `AVI-REF-0425` — three.js webgl - arraycamera *(Score: 5.0/10)*
- **Creator / Studio:** Three.js Contributors (mrdoob/three.js) | **Platform:** Three.js Examples | **Date:** Continuous (Three.js dev) | **Format:** Live WebGL/WebGPU experiment
- **URL:** [https://threejs.org/examples/#webgl_camera_array](https://threejs.org/examples/#webgl_camera_array) | **Preview:** [Image](https://raw.githubusercontent.com/mrdoob/three.js/dev/examples/screenshots/webgl_camera_array.jpg)
- **Evidence:** Inspected source webgl_camera_array.html: WebGLRenderer
- **Scores:** Visual `5` · Artistic `2` · Spatial `5` · Interaction `6` · Story `4` · Feasibility `10` · Memory `4` · Victorian `4`
1. **Visual composition:** Technical Three.js experiment (`webgl_camera_array.html`) splitting the canvas into a grid of synchronized sub-cameras rendered simultaneously. Purely geometric/diagnostic composition with minimal visual styling.
2. **Spatial architecture:** Minimalist demo scene built solely with core `three` primitives to illustrate multi-viewport projection rather than a cohesive 3D environment.
3. **Visitor interaction:** Minimal passive/viewport-level WebGL experiment demonstrating `ArrayCamera` via `WebGLRenderer` with no OrbitControls or GUI addons imported in the source snippet. Interaction is strictly limited to observing the multi-camera render output.
4. **Camera behavior:** Demonstrates `THREE.ArrayCamera` rendering multiple sub-camera frustums into distinct viewport tiles in a single pass, showcasing parallel perspectives rather than user-driven navigation.
5. **Depth & perspective:** Explicitly foregrounds multi-perspective projection by displaying adjacent viewpoints with slightly offset camera matrices side by side, highlighting parallax differences mathematically.
6. **Media, object & text integration:** Contains only core `three` imports (`import * as THREE from 'three'`) with no media loaders or integrated narrative typography.
7. **Memorability:** Memorable as a clever multi-viewport camera primitive (useful for stereoscopy, mirrors, or peephole/magic-lantern grids), though visually bare as a standalone demo.
8. **Technical techniques:** Inspected source (`webgl_camera_array.html`) uses `WebGLRenderer` and core `three` only, without external addon loaders or control modules.
9. **Worth learning:** Worth adapting `ArrayCamera` concepts for Victorian optical curiosities—such as stereoscopes, kaleidoscope/peephole cabinets, or multi-pane memory lenses showing different eras at once.
10. **Avoid copying:** Avoid presenting a sterile mathematical tile grid without ornate brass/mahogany framing or meaningful narrative contrast between viewpoints.

#### `AVI-REF-0432` — three.js webgl - cameras - logarithmic depth buffer *(Score: 4.75/10)*
- **Creator / Studio:** Three.js Contributors (mrdoob/three.js) | **Platform:** Three.js Examples | **Date:** Continuous (Three.js dev) | **Format:** Live WebGL/WebGPU experiment
- **URL:** [https://threejs.org/examples/#webgl_camera_logarithmicdepthbuffer](https://threejs.org/examples/#webgl_camera_logarithmicdepthbuffer) | **Preview:** [Image](https://raw.githubusercontent.com/mrdoob/three.js/dev/examples/screenshots/webgl_camera_logarithmicdepthbuffer.jpg)
- **Evidence:** Inspected source webgl_camera_logarithmicdepthbuffer.html: WebGLRenderer
- **Scores:** Visual `4` · Artistic `3` · Spatial `5` · Interaction `6` · Story `3` · Feasibility `9` · Memory `5` · Victorian `3`
1. **Visual composition:** Technical precision demo pairing TextGeometry scale markers with extreme depth ranges rendered via WebGLRenderer. Visual layout is analytical and benchmark-driven, prioritizing legibility across vast scales over mood.
2. **Spatial architecture:** Organized across extreme spatial scales—from close-up proximity to distant horizons—to stress-test depth buffer precision. There is no enclosed room architecture, only scale-spanning 3D space.
3. **Visitor interaction:** Live WebGL experiment allowing interactive inspection across extreme depth scales during camera traversal. Interaction serves technical comparison rather than curated object discovery.
4. **Camera behavior:** Directly addresses camera frustum near/far behavior when spanning vast distances in a Parallax & Camera-Driven setup. Relevant when a camera must move smoothly from an intimate keepsake to a deep hall without Z-fighting.
5. **Depth & perspective:** Centers entirely on depth-buffer precision across extreme perspective ranges, eliminating Z-fighting between closely layered surfaces. Directly relevant to coexisting Victorian frames, glass plaques, and deep corridors.
6. **Media, object & text integration:** Integrates 3D typography via FontLoader and TextGeometry directly in WebGL space alongside Stats telemetry. Demonstrates spatialized text placement across scale, though styled strictly for technical labeling.
7. **Memorability:** Memorable primarily to graphics engineers solving Z-fighting across large scale transitions rather than as an aesthetic destination. The spatialized 3D labels give it slightly stronger identity than a blank camera test.
8. **Technical techniques:** Uses Three.js, WebGLRenderer, FontLoader, TextGeometry, and Stats (stats.module.js) as documented in webgl_camera_logarithmicdepthbuffer.html. Focuses on logarithmic depth buffer configuration at the renderer level.
9. **Worth learning:** Worth learning how WebGLRenderer logarithmic depth buffering prevents Z-fighting when fine micro-details coexist with deep architectural vistas. Also serves as a concise reference for FontLoader and TextGeometry setup.
10. **Avoid copying:** Avoid enabling logarithmic depth buffering blindly if shader compatibility or GPU overhead is unneeded, and avoid clinical benchmark typography. Keep Stats debug overlays hidden in production.

#### `AVI-REF-0430` — three.js webgl - cameras *(Score: 4.25/10)*
- **Creator / Studio:** Three.js Contributors (mrdoob/three.js) | **Platform:** Three.js Examples | **Date:** Continuous (Three.js dev) | **Format:** Live WebGL/WebGPU experiment
- **URL:** [https://threejs.org/examples/#webgl_camera](https://threejs.org/examples/#webgl_camera) | **Preview:** [Image](https://raw.githubusercontent.com/mrdoob/three.js/dev/examples/screenshots/webgl_camera.jpg)
- **Evidence:** Inspected source webgl_camera.html: WebGLRenderer, Points
- **Scores:** Visual `3` · Artistic `3` · Spatial `4` · Interaction `6` · Story `3` · Feasibility `9` · Memory `4` · Victorian `2`
1. **Visual composition:** Minimalist technical demo contrasting camera views against a Points-based particle field inside a WebGLRenderer viewport. Composition is utilitarian and diagnostic rather than curated or atmospheric.
2. **Spatial architecture:** Spatial layout serves purely as a testbed for camera framing and Points distribution across 3D depth. No architectural enclosure, rooms, or narrative staging are present.
3. **Visitor interaction:** Runs as a live WebGL experiment focused on camera state inspection without OrbitControls or lil-gui imported in the snippet. Interaction is functional and diagnostic rather than tactile or exploratory.
4. **Camera behavior:** Camera behavior is the core subject of this Parallax & Camera-Driven experiment, highlighting how projection modes alter scene framing. Its clean separation of camera perspectives is instructive for Avi Gallery's room transitions.
5. **Depth & perspective:** Uses Points dispersed in 3D space to make frustum depth, near/far bounds, and perspective distortion immediately legible. Demonstrates how spatial particle density reinforces depth cues.
6. **Media, object & text integration:** No external media loaders, glTF assets, or 3D typography are present—only Points geometry and a Stats overlay. Narrative artifacts and archival text are absent.
7. **Memorability:** Technically clear as a camera reference, but visually bare and unmemorable as a standalone spatial experience. Its value lies in reference mechanics rather than emotional resonance.
8. **Technical techniques:** Built with Three.js (import * as THREE from 'three'), WebGLRenderer, Points, and Stats (stats.module.js) as confirmed in webgl_camera.html. Uses core rendering primitives without postprocessing or addon controls.
9. **Worth learning:** Worth studying how Three.js decouples camera projection behavior and visualizes frustums against sparse Points depth cues. Useful when engineering Avi Gallery's memory-framing camera rigs.
10. **Avoid copying:** Avoid the bare diagnostic aesthetic, exposed Stats performance overlay, and lack of narrative framing. A Victorian memory gallery needs warm, tactile materiality rather than sterile wireframe testbeds.

#### `AVI-REF-0688` — Black Friday 2026: 10 Deals for Web Designers and Front-End Developers *(Score: 2.0/10)*
- **Creator / Studio:** advertiser | **Platform:** Codrops | **Date:** 2026-11-23 | **Format:** Technical tutorial / case study
- **URL:** [https://tympanus.net/codrops/2026/11/23/black-friday-deals-web-designers-2026/](https://tympanus.net/codrops/2026/11/23/black-friday-deals-web-designers-2026/) | **Preview:** [Image](https://tympanus.net/codrops/wp-content/uploads/2026/11/Featured-Image-–-Collage.png)
- **Evidence:** Codrops article; keywords: scroll | Live HTML signatures: Three.js, WebGL, WebGPU, GSAP, Lenis, GLSL/Shaders
- **Scores:** Visual `1` · Artistic `1` · Spatial `1` · Interaction `2` · Story `1` · Feasibility `8` · Memory `1` · Victorian `1`
1. **Visual composition:** Sponsored Black Friday 2026 deals roundup for commercial WordPress plugins and AI site builders. Contains no bespoke art direction or visual composition relevant to a 3D gallery.
2. **Spatial architecture:** Standard blog listicle organized by vendor headings (Brizy AI, IvyForms, Mobirise, LayerSlider). Completely flat with zero spatial architecture.
3. **Visitor interaction:** Static promotional article with standard document scrolling and outbound deal links; no interactive 3D or gallery mechanics are documented.
4. **Camera behavior:** None; standard vertical browser scrolling on a WordPress post.
5. **Depth & perspective:** None; purely flat 2D promotional text and product blurbs.
6. **Media, object & text integration:** Commercial product descriptions paired with percentage-off headings. Purely transactional with no narrative or curatorial integration.
7. **Memorability:** Unmemorable seasonal affiliate roundup with zero artistic or experiential value.
8. **Technical techniques:** Standard WordPress blog post loading jQuery and Codrops theme scripts; despite page-wide HTML signature tokens (Three.js, WebGL, WebGPU, GSAP, Lenis, GLSL/Shaders), the content merely advertises third-party builders and plugins.
9. **Worth learning:** Nothing worth learning for Avi Gallery; this record is commercial advertising noise that should be excluded from design inspiration.
10. **Avoid copying:** Avoid everything here: generic drag-and-drop website builders, off-the-shelf slider plugins like LayerSlider, and promotional listicle formatting.

### Additional Verified Corpus Sample in Parallax & Camera-Driven (Full list in `01_REFERENCE_INDEX.csv`)

| Ref ID | Title | Creator | Platform | Format | Link |
|---|---|---|---|---|---|
| `AVI-REF-0177` | fitlab | UNCOMMON, Ravi Klaassens, Sander Ro | Awwwards | Live interactive website | [Source](https://www.fitlab.nl/) |
| `AVI-REF-0179` | HITIQ | Superkind UX | Awwwards | Live interactive website | [Source](https://www.hitiq.com/) |
| `AVI-REF-0182` | iRoom | DEV_IN_THE_HOOD | Awwwards | Live interactive website | [Source](https://iroom.devinthehood.com/) |
| `AVI-REF-0183` | Pyzhevsky | Vide Infra | Awwwards | Live interactive website | [Source](https://www.awwwards.com/sites/pyzhevsky) |
| `AVI-REF-0184` | Deebak Tamilmani Portfolio | deebak-tamilmani-14 | Awwwards | Live interactive website | [Source](https://www.awwwards.com/sites/deebak-tamilmani-portfolio) |
| `AVI-REF-0185` | Apricode | Apricode | Awwwards | Live interactive website | [Source](https://www.awwwards.com/sites/apricode) |
| `AVI-REF-0187` | Sphere Recruitment | Fhoke | Awwwards | Live interactive website | [Source](https://www.awwwards.com/sites/sphere-recruitment) |
| `AVI-REF-0188` | BMW Next Move - F3 RRFI | Format-3 | Awwwards | Live interactive website | [Source](https://www.awwwards.com/sites/bmw-next-move-f3-rrfi) |
| `AVI-REF-0189` | OLYMPIC SUBSEA | KIND | Awwwards | Live interactive website | [Source](https://www.awwwards.com/sites/olympic-subsea) |
| `AVI-REF-0190` | Rogers-O&#039;Brien Construction | Hart Studio | Awwwards | Live interactive website | [Source](https://r-o.com) |
| `AVI-REF-0192` | OffPossible | Elisey Soloviev | Awwwards | Live interactive website | [Source](https://offpossible.com/) |
| `AVI-REF-0193` | Loam House | FrontageDigital | Awwwards | Live interactive website | [Source](https://www.awwwards.com/sites/loam-house) |
| `AVI-REF-0194` | Maison AUGE | AUGE EXPERIENCE | Awwwards | Live interactive website | [Source](https://www.awwwards.com/sites/maison-auge) |
| `AVI-REF-0195` | Crency Agency | Mykola Slukovskyi, Mariia Onyshsche | Awwwards | Live interactive website | [Source](https://www.awwwards.com/sites/crency-agency) |
| `AVI-REF-0196` | Cassandra Vale | Artem Markovsky | Awwwards | Live interactive website | [Source](https://www.awwwards.com/sites/cassandra-vale) |
| `AVI-REF-0197` | Moves (You) Portfolio | LaurensRamsenthaler | Awwwards | Live interactive website | [Source](https://www.awwwards.com/sites/moves-you-portfolio) |
| `AVI-REF-0198` | Vander Hotel | .RAW | Awwwards | Live interactive website | [Source](https://www.awwwards.com/sites/vander-hotel) |
| `AVI-REF-0199` | Le Saint Georges | Ludovic Dind | Awwwards | Live interactive website | [Source](https://lesaintgeorges.ch/) |
| `AVI-REF-0200` | WaveRun Media | PopArt Studio | Awwwards | Live interactive website | [Source](https://www.awwwards.com/sites/waverun-media) |
| `AVI-REF-0201` | Goats | Matt Michalak, Jacek Zielinski | Awwwards | Live interactive website | [Source](https://www.awwwards.com/sites/goats) |
| `AVI-REF-0202` | SuperPlay | AwesomeDeloitte | Awwwards | Live interactive website | [Source](https://www.awwwards.com/sites/superplay) |
| `AVI-REF-0203` | Storey Architecture | Dirty Martini | Awwwards | Live interactive website | [Source](https://www.awwwards.com/sites/storey-architecture) |
| `AVI-REF-0204` | Weichie | Weichie.com | Awwwards | Live interactive website | [Source](https://www.awwwards.com/sites/weichie) |
| `AVI-REF-0205` | I-Creativ Studio V7 | I-Creativ Studio | Awwwards | Live interactive website | [Source](https://i-creativ.net/en) |
| `AVI-REF-0206` | Rezonbio | widelab.co, Grzegorz Leśniewicz | Awwwards | Live interactive website | [Source](https://www.awwwards.com/sites/rezonbio) |
| `AVI-REF-0212` | La table de Joakim | Cete Studio, Cinq septembre | Awwwards | Live interactive website | [Source](https://www.awwwards.com/sites/la-table-de-joakim) |
| `AVI-REF-0413` | Damián Panes | Featured on One Page Love | One Page Love | Live interactive website (listing) | [Source](https://onepagelove.com/damian-panes) |
| `AVI-REF-0414` | Soma | Featured on One Page Love | One Page Love | Live interactive website (listing) | [Source](https://onepagelove.com/soma) |
| `AVI-REF-0416` | GEOFORM® | Featured on One Page Love | One Page Love | Live interactive website (listing) | [Source](https://onepagelove.com/geoform) |
| `AVI-REF-0417` | Fonting | Featured on One Page Love | One Page Love | Live interactive website (listing) | [Source](https://onepagelove.com/fonting) |