# Rejected Directions, Clichés & Anti-Patterns

> **Research Deliverable 15 — Avi Gallery Victorian 3D Memory Experience**
> **Evidence Base:** 1,780 unique verified references (1,907 raw discovered; 1,684 HTTP 200/API verified; 96 listing-verified with target blocked; 160 deeply inspected).
> **Verification Disclosure:** `live_websites_interacted_via_chrome = 0` (Chrome DevTools remote debugging was disabled during collection). Interactive WebGL/3D claims reflect **841** live websites and experiments verified via HTTP 200 responses and HTML/source inspection, **695** static images, renders, and boards, plus Sketchfab/museum API metadata.

---

## 1. Executive Synthesis & Rejection Criteria

Across 160 deep-inspected references scored on eight dimensions (`artistic_quality`, `interaction_quality`, `memory_relevance`, `spatial_sophistication`, `storytelling_potential`, `technical_feasibility`, `victorian_compatibility`, `visual_originality`), a clear separation emerged between works that merely *stage* Victorian or 3D motifs and works capable of carrying **intimate, tactile, accessible memory**.

Crucially, anti-patterns did not appear only in the lowest-scoring references (`avg` 2.00–5.00). Even our highest-scoring blueprints—such as **The Manor** (`AVI-REF-0261`, 8.88), **Parikrama** (`AVI-REF-0003`, 8.50), **DISC™** (`AVI-REF-0263`, 8.25), **Victorian Room** (`AVI-REF-0859`, 8.25), and **Cartier Le Choeur Des Pierres (Makemepulse)** (`AVI-REF-0377`, 8.00)—carry explicit structural traps (`q10` warnings) that would degrade Avi Gallery if copied uncritically.

This document codifies **nine rejected directions** across visual art direction, spatial architecture, interaction design, and WebGL engineering, establishing hard negative boundaries before production begins.

---

## 2. Corpus Analytics & Verification Baseline

| Corpus Metric | Verified Count | Notes & Scope |
|---|---|---|
| Raw references discovered | 1,907 | Multi-platform sweep across 14 sources |
| Unique deduplicated references | 1,780 | Canonical corpus in `01_REFERENCE_INDEX.csv` |
| HTTP 200 or Official API verified | 1,684 | Direct source/API confirmation |
| Listing-verified (target blocked) | 96 | Verified via aggregator/platform listing |
| Deeply inspected (8-axis rubric) | 160 | Scored 1–10 per axis; top 35 and bottom 15 analyzed |
| Live websites verified via HTTP/source | 841 | Includes live sites, WebGL/WebGPU demos, Sketchfab viewers |
| Live websites interacted via Chrome | 0 | Chrome DevTools remote debugging disabled |
| Static images, renders, and boards | 695 | Museum plates, Blender renders, Are.na blocks, Vimeo stills |

**Observed Technology Footprint (1,780-Reference Corpus):**
`WebGL` (277), `GSAP` (262), `Three.js` (195), `Canvas2D/WebGL` (186), `GLSL/Shaders` (153), `WebGPU` (146), `Lenis` (105), `Next.js` (52), `Nuxt` (44), `Astro` (15), `OGL` (4).

**Category Distribution:**
Victorian / Gothic / Pre-Raphaelite (240), Interactive 3D / WebGL (237), Surreal Architectural Environment (230), Spatial Storytelling (197), Editorial & Photographic Archive (171), Digital Memory Archive & Exhibition (150), Shader / Material / Motion (148), Botanical & Decorative Art (141), Parallax & Camera-Driven (138), Interactive Photography & Memory Gallery (128).

---

## 3. Master Anti-Pattern Rejection Matrix

| # | Rejected Direction | Core Failure Mode | Corpus Evidence (`AVI-REF-XXXX`) | Avi Gallery Mandate |
|---|---|---|---|---|
| **1** | Dusty Victorian Mansions & Haunted-House Clichés | Replaces poignant remembrance with theme-park horror, grime, PSX grit, or dungeon gloom | `AVI-REF-0734` (4.75), `AVI-REF-0772`, `AVI-REF-1147` (7.62), `AVI-REF-1148` (7.50), `AVI-REF-1065` (7.38), `AVI-REF-1149` (7.38), `AVI-REF-1048` (8.00) | Candlelit, lived-in domestic warmth; restrained mourning craft over cobweb/dungeon tropes |
| **2** | Literal Museum Gallery Rooms (Flat Frames on Plaster) | Sterile white-cube walls, blank catalog furniture, and generic e-commerce/VR frame slots | `AVI-REF-0138` (7.88), `AVI-REF-0828` (5.75), `AVI-REF-0829` (5.00), `AVI-REF-0860` (7.88) | Bespoke Victorian cabinetry, hinged keepsake vessels, and volumetric light hierarchy |
| **3** | Cliché Conservatory & Ungrounded Fantasy Worlds | RPG/cartoon tropes, unnavigable gravity-free geometry, or kitsch botanical spectacle | `AVI-REF-0843` (5.38), `AVI-REF-0273` (8.50), `AVI-REF-0774`, `AVI-REF-0127` | Grounded Victorian architectural materiality with purposeful spatial thresholds |
| **4** | Unadorned Sketchfab Turntables & Unoptimized Scans | Floating props in a grey void, raw scan textures, and 1M–3M poly offline renders | `AVI-REF-0830` (7.62), `AVI-REF-0862` (5.75), `AVI-REF-0736` (5.25), `AVI-REF-1552` (5.00), `AVI-REF-1630` (3.75) | In-situ architectural framing, ~100k-face room budgets, and calibrated custom lighting |
| **5** | Raw Three.js Developer HUDs & Diagnostic Testbeds | Exposing `lil-gui`, `Stats`, `TransformControls`, or wireframe rigs to visitors | `AVI-REF-0424` (4.38), `AVI-REF-0426` (4.00), `AVI-REF-0427` (3.88), `AVI-REF-0430` (4.25), `AVI-REF-0432` (4.75), `AVI-REF-0467` (7.50) | Zero debug overlays in production; diegetic spatial triggers and tactile brass/paper controls |
| **6** | Game-Skill Progression Lockouts & Rigid Scroll Locks | Hard puzzle gates, arcade loops, and linear tracks that block free inspection | `AVI-REF-0261` (8.88), `AVI-REF-0602` (8.00), `AVI-REF-0692` (8.00), `AVI-REF-0260` (7.75), `AVI-REF-0378` (5.38), `AVI-REF-0691` (7.50) | Optional gentle keys; free pause-and-orbit inspection on every memory artifact |
| **7** | WebGL-Only Pages With Zero 2D/Keyboard Fallback | Desktop-only pointer traps, dead fallback banners, and empty initial HTML (`H1–H3: []`) | `AVI-REF-0003` (8.50), `AVI-REF-0265` (8.00), `AVI-REF-0376` (7.75), `AVI-REF-0377` (8.00), `AVI-REF-0136` (6.62) | Semantic SSR/HTML ledger, full keyboard traversal, and graceful 2D archival fallback |
| **8** | Modern SaaS, Fintech, Cyberpunk & AI-Agency Templates | Neon palettes, retro-futurist glass blur, AI-bot copy, and startup module taxonomy | `AVI-REF-0180` (7.62), `AVI-REF-0181` (7.75), `AVI-REF-0690` (7.38), `AVI-REF-0178` (6.25), `AVI-REF-0343` (5.75), `AVI-REF-0019`, `AVI-REF-0037`, `AVI-REF-0047` | Antique sepia/amber LUTs, crisp serif legibility, and poetic heirloom taxonomy |
| **9** | Repetitive Pinterest Moodboards & Editorial Listicles | Uncontextualized image grids, passive video embeds, blog wrappers, and promo listicles | `AVI-REF-1424` (5.00), `AVI-REF-0601` (3.62), `AVI-REF-0688` (2.00), `AVI-REF-0661` (4.50), `AVI-REF-0727` (4.00), `AVI-REF-1773` (5.00), `AVI-REF-1774` (4.38) | Curated chaptered memory rooms where media lives inside physicalized 3D vessels |

---

## 4. Detailed Rejection Dossiers

### 4.1 Dusty Victorian Mansions & Haunted-House Clichés
* **What We Reject:** Treating the Victorian era as shorthand for Halloween decay—cobwebs, green fog, jump-scare corridors, oppressive dungeon bondage, PSX-style pixelated grime, or morbid Victorian death-fetishism.
* **Corpus Evidence:**
  * **Theme-park & viral horror contamination:** `(PSX) - Backroom` (`AVI-REF-0734`, Sketchfab, `4.75`, `victorian_compatibility=2`) demonstrates how bare corridor geometry combined with PSX pixel grit and viral Backrooms horror tropes destroys emotional intimacy. Similarly, `Haunted Mansion Project: The Greenhouse` (`AVI-REF-0772`, Sketchfab, `3,351,616` faces) shows how literal Haunted Mansion lore explodes mesh budgets while locking the atmosphere into amusement-park spookiness.
  * **Carceral & morbid overreach:** Even masterworks like Piranesi's *Le Carceri* plates—`AVI-REF-1147` (7.62), `AVI-REF-1148` (7.50), `AVI-REF-1065` (7.38), and `AVI-REF-1149` (7.38)—carry explicit `q10` warnings against replicating prison-torture motifs, grim dungeon atmospheres, or unnavigable dead-end stairways. On the artifact scale, `Untitled (Case with portraits of a man and woman and hair ornaments)` (`AVI-REF-1048`, CMA, `8.00`) proves Victorian mourning craft succeeds through poignant restraint rather than macabre camp.
* **Why It Fails for Avi Gallery:** Memory is tender, inhabited, and illuminated by recollection—not a haunted attraction. Heavy dust, oppressive darkness, and horror tropes alienate visitors from personal reflection.
* **Replacement Direction:** Warm chiaroscuro candlelight calibrated via `LUTPass` (`AVI-REF-0465`, 7.62) and lived-in study/parlor warmth modeled on `AVI-REF-0859` (8.25) and `AVI-REF-1510`–`1512` (soft domestic patina).

### 4.2 Literal Museum Gallery Rooms (Flat Frames on Plaster Walls)
* **What We Reject:** Rebuilding a sterile real-world museum—white drywall, track spotlights, evenly spaced rectangular frames along a flat perimeter, or contemporary `#FFFFFF` e-commerce art grids.
* **Corpus Evidence:**
  * **Sterile white-cube templates:** `White round exhibition gallery` (`AVI-REF-0828`, Sketchfab, `5.75`, 86,652 faces) and `G0026 Virtual Reality Art Gallery Japanese Story` (`AVI-REF-0829`, Sketchfab, `5.00`, 290,447 faces) expose the fatigue of generic slot-based wall mounting inside blank architectural shells.
  * **Contemporary gallery minimalism:** `Ruthgriffioen.art` (`AVI-REF-0138`, Awwwards, `7.88`) proves quiet typography works, yet its `q10` explicitly warns against importing stark `#FFFFFF` gallery backdrops and e-commerce checkout framing. `Later's Made You Look` (`AVI-REF-0186`, Awwwards, `7.50`) likewise cautions against 2.5D lateral panning without true volumetric enclosure, and `Victorian Living Room` (`AVI-REF-0860`, Sketchfab, `7.88`) warns against static furniture catalogs lacking focal lighting hierarchy or interactive triggers.
* **Why It Fails for Avi Gallery:** Hanging JPEGs on flat plaster turns a 3D web experience into a slower, harder-to-read webpage.
* **Replacement Direction:** Encase memories inside tactile, hinged Victorian vessels—velvet-lined leather portrait cases (`AVI-REF-1048`), desk vignettes and transitional hallways (`AVI-REF-0861`, 8.00), and multi-plane paper-theatre shadowboxes (`AVI-REF-0693`, 8.25).

### 4.3 Cliché Conservatory & Ungrounded Fantasy Worlds
* **What We Reject:** High-fantasy RPG dioramas, whimsical cartoon worlds, disconnected floating sci-fi islands, and generic glasshouse clichés devoid of personal narrative.
* **Corpus Evidence:**
  * **RPG & game-art kitsch:** `Rise of the Murlocs! - World of Warcraft Legion` (`AVI-REF-0843`, Sketchfab, `5.38`, `victorian_compatibility=1`–`3` range across similar non-historical props) illustrates how stylized fantasy action worlds clash completely with archival memory. `Museum of Love` (`AVI-REF-0127`, Awwwards) leans toward hand-drawn fairy-tale artbook whimsy rather than grounded Victorian materiality, while generic student/pack glasshouses like `Conservatory` (`AVI-REF-0774`, Sketchfab) lack bespoke narrative staging.
  * **Gravity-defying abstraction:** Even top-ranked `Incredible Space` (`AVI-REF-0273`, FWA, `8.50`) warns in `q10` against purely abstract, gravity-defying brutalist or sci-fi geometry disconnected from human memory and Victorian material weight.
* **Why It Fails for Avi Gallery:** Fantasy escapism erases the historical gravity that makes a Victorian memory feel real.
* **Replacement Direction:** Architecturally plausible rooms linked by light-motivated portals, staircases, and windows (`AVI-REF-0861`, `AVI-REF-0180`), using restrained desaturated-to-warm restoration cues (`AVI-REF-0265`, 8.00) rather than magical particle spectacle.

### 4.4 Unadorned Sketchfab Turntables & Unoptimized Scans/Renders
* **What We Reject:** Dropping a raw `.glb` onto a neutral background with default `OrbitControls`, shipping unlit/ungraded photogrammetry scans, or attempting to port multi-million-polygon offline Blender scenes directly to the browser.
* **Corpus Evidence:**
  * **Turntable isolation:** `Victorian chair` (`AVI-REF-0862`, Sketchfab, `5.75`, 42,464 faces) and `Bunker Hill by Michael C. McMillen scan` (`AVI-REF-0830`, Sketchfab, `7.62`, 121k faces) demonstrate two clear limits: `AVI-REF-0862` is a lone prop in a void (and warns against spending 21k vertices on background seating), while `AVI-REF-0830`'s `q10` explicitly rejects unadorned Sketchfab turntable canvases and raw scan textures lacking atmospheric framing.
  * **Polycount & offline-render traps:** `Neon Moon Bedroom` (`AVI-REF-0736`, Sketchfab, `5.25`) weighs **2,883,758 faces** (1,522,299 vertices)—an instant mobile crash outside Sketchfab's streaming LODs. Offline Blender renders like `Tug Boat` (`AVI-REF-1552`, `5.00`), `VALTÈRNO espresso machine` (`AVI-REF-1551`, `5.50`), and `Botan shrimp Sushi` (`AVI-REF-1630`, `3.75`) fail both thematically and technically as non-interactive isolated renders.
* **Why It Fails for Avi Gallery:** Orbiting an isolated object in grey space strips away context, scale, and emotional resonance, while unbudgeted meshes destroy 60 fps WebGL budgets.
* **Replacement Direction:** Full-room budgets anchored around ~100k–140k faces (`AVI-REF-0859` under 100k; `AVI-REF-0860` at ~105k; `AVI-REF-0861` at ~139k), supplemented by `BatchedMesh` + `three-mesh-bvh` + LOD (`AVI-REF-0428`, 5.50) and constrained interior cameras that never clip through walls.

### 4.5 Raw Three.js Developer HUDs & Diagnostic Testbeds
* **What We Reject:** Shipping any developer control panels (`lil-gui`), framerate/memory meters (`Stats`), wireframe IK/bone helpers (`CCDIKHelper`), `TransformControls` gizmos, or clinical benchmark typography inside the visitor-facing product.
* **Corpus Evidence:**
  * Six of our lowest-scoring deep inspections come directly from bare `three.js` example testbeds:
    * `three.js webgl - animation - skinning` (`AVI-REF-0427`, `3.88`)
    * `three.js webgl - additive animation - skinning` (`AVI-REF-0426`, `4.00`)
    * `three.js webgl - cameras` (`AVI-REF-0430`, `4.25`)
    * `three.js webgl - animation - skinning - ik` (`AVI-REF-0424`, `4.38`)
    * `three.js webgl - cameras - logarithmic depth buffer` (`AVI-REF-0432`, `4.75`)
  * Even high-value shader/transition references like `three.js webgl - scenes transition` (`AVI-REF-0467`, `7.50`) explicitly instruct replacing `lil-gui` triggers with spatial thresholds, and `AVI-REF-0432` warns against blindly enabling `logarithmicDepthBuffer` when unneeded GPU/shader overhead hurts compatibility.
* **Why It Fails for Avi Gallery:** Nothing shatters historical immersion faster than a floating `#1a1a1a` checkbox drawer and a green FPS graph in the top-left corner.
* **Replacement Direction:** Diegetic interaction triggers (clasps, brass plaques, candlelit focal points, scroll thresholds) and clean `EffectComposer -> RenderPass -> ShaderPass -> OutputPass` pipelines (`AVI-REF-0463`, `5.62`) with all debug tooling strictly stripped behind dev-only build flags.

### 4.6 Game-Skill Progression Lockouts & Rigid Scroll Locks
* **What We Reject:** Hard puzzle gates that withhold core memories until visitors solve cryptic riddles, RPG skill/inventory friction, commercial loyalty-game loops, and rigid on-rails scroll timelines that forbid pausing to examine artifacts.
* **Corpus Evidence:**
  * **Puzzle & unlock friction:** Our top reference `The Manor` (`AVI-REF-0261`, FWA, `8.88`) directly warns in `q10`: *"Avoid locking core memories behind frustrating puzzle gates if visitors just want to reminisce—make puzzles optional or gentle keys rather than hard blockers."* `Sites for Waking, Worlds for Dreaming` (`AVI-REF-0602`, Codrops, `8.00`) repeats this warning against difficult game loops, and `The Department Is Open` (`AVI-REF-0691`, Codrops, `7.50`) rejects arcade "character-select" turntable gimmicks.
  * **On-rails rigidity & gamification:** `ZERO` (`AVI-REF-0692`, Codrops, `8.00`) warns against rigid linear-only scroll locking that prevents free artifact inspection, while `Cartier - Into the Wild` (`AVI-REF-0260`, FWA, `7.75`) cautions against on-rails spectacle that overrides intimate readability. Commercial mobile-game mechanics like `Mcdonalds France Rosti Fall Loyalty Mobile Game` (`AVI-REF-0378`, Makemepulse, `5.38`) are categorically incompatible with quiet remembrance.
* **Why It Fails for Avi Gallery:** Visitors arrive to witness and reflect on memories, not to fail a skill check or fight a hijacked scrollbar.
* **Replacement Direction:** Gentle, optional discovery keys (`AVI-REF-0261`), chaptered scroll-scrubbed timelines that release control cleanly into free close-up inspection (`AVI-REF-0263` "rotate and open" ritual), and a "Stops" navigation index (`AVI-REF-0003`) for direct jumping.

### 4.7 WebGL-Only Pages With Zero 2D/Keyboard Fallback & Empty DOM Shells
* **What We Reject:** Experiences that hard-crash on low-power GPUs or reduced-motion browsers with a dead error screen, trap all navigation in mouse-drag canvas events without keyboard focus/tabbing, or ship blank HTML bodies (`H1–H3: []`) invisible to screen readers and crawlers.
* **Corpus Evidence:**
  * **Dead-end fallbacks & PC-only traps:** `Parikrama` (`AVI-REF-0003`, `8.50`) notes that while its *"Sorry, the island can't take off here"* message is honest, Avi Gallery must offer smoother degraded access rather than a dead stop. `Unhued` (`AVI-REF-0265`, `8.00`) warns against PC-only controls that sacrifice mobile accessibility, and `The Manor` (`AVI-REF-0261`, `8.88`) highlights the need for graceful mobile continuity (such as its painted scroll tour, without treating mobile as a second-class strip-down).
  * **Opaque client-only DOM shells:** Source inspections of `Cartier Le Choeur Des Pierres` (`AVI-REF-0377`, `8.00`), `Airelles Careers Website` (`AVI-REF-0376`, `7.75`), and `Glinto` (`AVI-REF-0136`, `6.62`) revealed empty initial semantic headings (`Observed H1-H3: []`).
* **Why It Fails for Avi Gallery:** An archival memory space that excludes keyboard users, screen readers, or integrated-GPU laptops fails its core stewardship purpose.
* **Replacement Direction:** Server-rendered semantic HTML headings and archival index (`AVI-REF-0343` / `AVI-REF-0070` disciplined HTML separation), unified DOM+WebGL coordinate synchronization (`AVI-REF-0690`, 7.38), full keyboard Next/Prev/Inspect/Close bindings, and a dignified 2D illustrated/photographic fallback view when WebGL is unavailable or `prefers-reduced-motion` is active.

### 4.8 Modern SaaS, Fintech, Cyberpunk & AI-Agency Templates
* **What We Reject:** Importing 2026 startup visual grammar—glassmorphic dashboards, neon cyan/magenta accents, retro-futurist CRT/glitch shaders, crypto vaults, B2B fintech SaaS copy, or AI-agent bot mascots.
* **Corpus Evidence:**
  * **SaaS & Fintech crossover traps:** `Wiro` (`AVI-REF-0180`, `7.62`) has a great portal transition but explicitly warns against bright SaaS agency palettes and `"Projects, Clients, Finance"` module taxonomy. `Hanusek Studio` (`AVI-REF-0181`, `7.75`) warns against AI-agent bot icons and startup pitch copy. `Factura` (`AVI-REF-0178`, `6.25`), `Devin Ai (Lusion)` (`AVI-REF-0343`, `5.75`), `Carmelo Bisignano Portfolio` (`AVI-REF-0019`), `Torque Studio` (`AVI-REF-0037`), `HODL.swiss` (`AVI-REF-0047`), and `Middle Finance Interactive Design` (`AVI-REF-0372`) all exemplify modern B2B/SaaS/crypto/AI framing that immediately breaks period authenticity.
  * **Retro-futurist & neon clashes:** `Inside HAOQI.DESIGN` (`AVI-REF-0690`, `7.38`) cautions against retro-futurist cyber palettes and heavy full-screen glass blur that ruins serif legibility, `The Department Is Open` (`AVI-REF-0691`, `7.50`) rejects CRT monitor gimmicks, and `Neon Moon Bedroom` (`AVI-REF-0736`, `5.25`) illustrates how cyberpunk/neon lighting overwhelms Victorian mood.
* **Why It Fails for Avi Gallery:** Even a single neon gradient, pill badge, or sans-serif SaaS card instantly collapses the 19th-century illusion into a tech demo.
* **Replacement Direction:** Engraved brass-plate `"Fig."` specimen typography (`AVI-REF-0181` adapted), crisp archival serif legibility, and calibrated sepia/amber/moonlight grading (`AVI-REF-0465`).

### 4.9 Repetitive Pinterest Moodboards, Uncontextualized Boards & Editorial Listicles
* **What We Reject:** Infinite masonry/Pinterest-style image dumps, passive uncontextualized image blocks, standard blog/interview/conference pages, WordPress theme grids, and passive linear video embeds masquerading as interactive 3D rooms.
* **Corpus Evidence:**
  * **Uncontextualized board fragments:** `30150ps000001-r3-025-11.jpg` (`AVI-REF-1424`, Are.na, `5.00`, `spatial_sophistication=2`, `interaction_quality=1`) represents the trap of treating raw, captionless moodboard blocks as UX blueprints or settling for passive flat gallery grids.
  * **Editorial, blog, & promo clutter:** `Black Friday 2026: 10 Deals for Web Designers and Front-End Developers` (`AVI-REF-0688`, Codrops, `2.00`—lowest score in the entire corpus) rejects generic drag-and-drop builders, LayerSlider carousels, and promotional listicles. `Less Noise, More Good Stuff: Introducing Codrops Discover` (`AVI-REF-0601`, `3.62`), `Meet the Speakers of the First Three.js Conference` (`AVI-REF-0727`, `4.00`), and `Hiring Me, Not My Team` (`AVI-REF-0661`, `4.50`) prove standard blog/interview layouts and 1990s web nostalgia have zero spatial memory presence. `After Solitary` (`AVI-REF-1482`, Are.na, `7.62`) warns against burying spatial pieces behind heavy documentary article wrappers.
  * **Passive video dependency:** `How's Archie?` (`AVI-REF-1773`, Vimeo, `5.00`) and `Field of Vision - Free Lyric` (`AVI-REF-1774`, Vimeo, `4.38`) both score `interaction_quality=1` and warn against passive video-player dependency or confusing pre-rendered film aesthetics with real-time WebGL feasibility. Likewise, `Wood Family Album` (`AVI-REF-0972`, V&A, `7.62`) cautions against reducing a 3D gallery into a gimmicky 2D flipbook.
* **Why It Fails for Avi Gallery:** A masonry moodboard flattens distinct human memories into interchangeable aesthetic wallpaper.
* **Replacement Direction:** Intentional spatial curation (`AVI-REF-0269`, `8.25`) where each photograph, letter, or audio whisper belongs to a specific room, pedestal, or keepsake container—never an endless anonymous feed.

---

## 5. Bottom-15 Deep-Inspection Postmortem

All 15 lowest-scoring references from the 160 deep inspections (`avg` 2.00–5.00) are cataloged below as explicit negative benchmarks.

| Ref ID | Title | Creator | Platform | Avg | Key Weak Axes (`<=3`) | Primary Rejection Lesson |
|---|---|---|---|---|---|---|
| `AVI-REF-0688` | [Black Friday 2026: 10 Deals for Web Designers and Front-End Developers](https://tympanus.net/codrops/2026/11/23/black-friday-deals-web-designers-2026/) | advertiser | Codrops | 2.00 | Art 1, Int 2, Mem 1, Spa 1, Sto 1, Vic 1, Ori 1 | Reject drag-and-drop builders, LayerSlider plugins, and promotional listicles |
| `AVI-REF-0601` | [Less Noise, More Good Stuff: Introducing Codrops Discover](https://tympanus.net/codrops/2026/12/10/introducing-discover/) | Manoela Ilic | Codrops | 3.62 | Int 3, Mem 2, Spa 1, Sto 3, Vic 2, Ori 3 | Do not mistake curatorial blog announcements or WordPress grids for 3D space |
| `AVI-REF-1630` | [Botan shrimp Sushi](https://blenderartists.org/t/botan-shrimp-sushi/1265576) | Blender Artists Member | Blender Artists | 3.75 | Int 2, Mem 2, Spa 3, Sto 3, Vic 1 | Reject off-theme props and isolated tabletop renders without environmental context |
| `AVI-REF-0427` | [three.js webgl - animation - skinning](https://threejs.org/examples/#webgl_animation_skinning_blending) | Three.js Contributors (`mrdoob/three.js`) | Three.js Examples | 3.88 | Art 3, Mem 2, Spa 3, Sto 3, Vic 2, Ori 3 | Reject static camera lockouts and exposed `lil-gui` / `Stats` developer HUDs |
| `AVI-REF-0426` | [three.js webgl - additive animation - skinning](https://threejs.org/examples/#webgl_animation_skinning_additive_blending) | Three.js Contributors (`mrdoob/three.js`) | Three.js Examples | 4.00 | Art 3, Mem 2, Spa 3, Sto 3, Vic 2, Ori 3 | Reject void-stage character testbeds and exposed `lil-gui` weight sliders |
| `AVI-REF-0727` | [Meet the Speakers of the First Three.js Conference](https://tympanus.net/codrops/2026/07/16/meet-the-speakers-of-the-first-three-js-conference/) | Manoela Ilic | Codrops | 4.00 | Int 3, Mem 3, Spa 2, Vic 2 | Reject developer conference roundup/interview layouts as spatial references |
| `AVI-REF-0430` | [three.js webgl - cameras](https://threejs.org/examples/#webgl_camera) | Three.js Contributors (`mrdoob/three.js`) | Three.js Examples | 4.25 | Art 3, Vic 2, Ori 3, Sto 3 | Reject bare diagnostic wireframe aesthetics and exposed `Stats` overlays |
| `AVI-REF-0424` | [three.js webgl - animation - skinning - ik](https://threejs.org/examples/#webgl_animation_skinning_ik) | Three.js Contributors (`mrdoob/three.js`) | Three.js Examples | 4.38 | Art 3, Mem 3, Sto 3, Vic 3, Ori 3 | Never expose `TransformControls` gizmos, `CCDIKHelper` bones, `Stats`, or `lil-gui` |
| `AVI-REF-1774` | [Field of Vision - Free Lyric](https://vimeo.com/channels/staffpicks/1243207212) | Vimeo Staff Picks Filmmaker / Motion Artist | Vimeo | 4.38 | Int 1, Spa 2, Vic 1 | Reject viral-media documentary styles and passive video-essay formats |
| `AVI-REF-0661` | [Hiring Me, Not My Team: Nick de Jardine on Running Grafik as a One-Person Practice](https://tympanus.net/codrops/2026/12/05/grafik/) | Nick de Jardine | Codrops | 4.50 | Int 2, Spa 2, Vic 3 | Reject text-interview formatting and 1980s/1990s retro-computing nostalgia (C64/1996 HTML) |
| `AVI-REF-0432` | [three.js webgl - cameras - logarithmic depth buffer](https://threejs.org/examples/#webgl_camera_logarithmicdepthbuffer) | Three.js Contributors (`mrdoob/three.js`) | Three.js Examples | 4.75 | Art 3, Sto 3, Vic 3 | Avoid enabling `logarithmicDepthBuffer` blindly; keep `Stats` and benchmark UI hidden |
| `AVI-REF-0734` | [(PSX) - Backroom](https://sketchfab.com/3d-models/none-20643a0f60ba4a9f81a4a96996d2d488) | Kasugay𓅂 | Sketchfab | 4.75 | Vic 2 | Reject PSX pixelated grit, viral Backrooms horror tropes, and bare unlit corridors |
| `AVI-REF-1424` | [30150ps000001-r3-025-11.jpg](https://www.are.na/block/27544065) | Sean Auciello | Are.na | 5.00 | Int 1, Spa 2 | Reject raw uncontextualized moodboard blocks and passive flat gallery grids |
| `AVI-REF-1552` | [Tug Boat](https://blenderartists.org/t/tug-boat/1659679) | Adam | Blender Artists | 5.00 | Int 2 | Reject passive offline still renders, off-theme vessels, and un-decimated high-poly meshes |
| `AVI-REF-1773` | [How's Archie?](https://vimeo.com/channels/staffpicks/1253730611) | Vimeo Staff Picks Filmmaker / Motion Artist | Vimeo | 5.00 | Int 1, Spa 3, Vic 2 | Reject contemporary relationship-drama framing and linear video-player dependency |

---

## 6. Guardrails Within Top-Scoring Blueprints (What Not to Inherit)

Even the top 35 deep-inspected references contain specific technical or aesthetic liabilities documented during inspection (`q10`). Adopting their strengths requires explicitly excising these traps:

* **Painterly & Procedural Shader Over-Processing (`AVI-REF-0604` 8.38, `AVI-REF-0641` 7.62, `AVI-REF-1147` 7.62, `AVI-REF-0465` 7.62):** Never apply anisotropic Kuwahara oil-painting passes, procedural ink drift, or dense cross-hatching across legible archival letters, portraits, or fine engravings where crisp readability is required; keep `LUTPass` calibrated alongside `OutputPass` so shadows in dark interiors are not crushed.
* **Camera & Cutout Illusion Breaks (`AVI-REF-0693` 8.25, `AVI-REF-0859` 8.25, `AVI-REF-0861` 8.00):** When combining flat-plane Victorian engravings or stereoscopic shadowboxes (`AVI-REF-0693`) with 3D rooms, constrain sightlines so free orbit cameras never expose paper-thin edges; never leave staircases, windows, or narrative papers as non-interactive dead ends.
* **Dual-Scene Transition Spikes (`AVI-REF-0467` 7.50):** Do not render two heavy 3D rooms simultaneously at full resolution during `RenderTransitionPass` longer than necessary, as simultaneous dual-scene rendering spikes GPU frame times.
* **Aesthetic & Brand Contamination (`AVI-REF-0263` 8.25, `AVI-REF-0269` 8.25, `AVI-REF-0274` 7.62):** Borrow structural mechanics (`DISC™` Wave/Shelf toggle and hinge-open inspection; `The Last Reviews` intimate room-anchored notes; `Route 66` estate atlas) while stripping plastic jewel cases, alt-pop branding, sensitive real-world documentary photos, and mid-century Americana signage.

---

## 7. Pre-Ship Technical & Accessibility Red-Lines

Before any build of Avi Gallery advances past prototype review, it must pass every negative-boundary gate below:

1. **Zero Developer Chrome:** No `lil-gui`, `Stats`, `TransformControls`, `CCDIKHelper`, or raw wireframe helpers active in production bundles.
2. **Zero WebGL Dead-Ends:** Every scene must provide semantic server-rendered/initial HTML headings (`H1–H3` populated), full keyboard navigation (`Tab`, `Enter`/`Space`, `Esc`, arrow/chapter stepping), `prefers-reduced-motion` support, and a coherent 2D archival fallback view when WebGL context creation fails.
3. **Disciplined Poly & Shader Budgets:** Room shells stay within ~100k–140k faces (`AVI-REF-0859`, `AVI-REF-0860`, `AVI-REF-0861`), background props use instancing/LODs (`AVI-REF-0428`), and archival text/portraits remain optically crisp under post-processing.
4. **Zero Off-Era UI Leakage:** No neon/cyberpunk gradients, SaaS card templates, glassmorphic blur over serif copy, or horror/fantasy/Pinterest-grid clichés.
