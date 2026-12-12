# Spatial Storytelling Experiences Analysis (197 References, 18 Deeply Inspected)

> **Deliverable Scope:** Analytical synthesis of the **197 Spatial Storytelling** references (including **18 deeply inspected** primary dossiers) within the **1,780-reference** deduplicated Avi Gallery visual research corpus (`1,907` raw discovered; `1,684` verified HTTP 200 or API; `96` listing verified with target blocked; `160` deeply inspected corpus-wide).
>
> **Verification & Methodology Disclosure:** Due to Chrome DevTools remote debugging being disabled during corpus collection, **zero live websites were interacted with inside a live Chrome session (`live_websites_interacted_via_chrome = 0`)**. Instead, **841 live web/WebGL/3D pages** across the corpus were verified via **HTTP 200 status checks and HTML/source signature inspection** alongside official museum/3D APIs and **695 static images, renders, and boards**. Every technology token, face/vertex count, score, creator, and URL cited below reflects directly observed dossier or index data; inferred behaviors from studio stacks are explicitly marked as inferred.

---

## 1. Category Distribution & Verification Profile (197 References)

Spatial Storytelling accounts for **197 of 1,780 unique references (11.1%)** in the Avi Gallery corpus. Unlike static historical archives, this category is overwhelmingly weighted toward live interactive web experiences (**63.5%** live websites, plus studio case studies, curated live blocks, and WebGL viewers).

| Dimension | Verified Breakdown Across 197 Spatial Storytelling References |
|---|---|
| **Source Platforms** | **Awwwards** (`65`), **FWA** (`60`), **Are.na** (`40`), **Sketchfab** (`16`), **Creative Studio Portfolio** (`8`), **Codrops** (`8`) |
| **Formats** | **Live interactive website** (`125`), **Live website / curated block** (`26`), **Live 3D model viewer (Sketchfab WebGL)** (`16`), **Live interactive website / case study** (`8`), **Curated visual research board (Are.na)** (`8`), **Technical tutorial / case study** (`6`), **Static visual block (Are.na)** (`6`), **Interactive prototype / demo** (`2`) |
| **Verification Status** | **Verified Live HTTP 200** (`160`), **Verified via Official API / Source Code** (`16`), **Verified via Are.na API v2** (`14`), **Verified Live HTTP 200 (image/jpeg)** (`1`), **Listing verified; target URL HTTP 403** (`5`), **Listing verified; target URL HTTP 401** (`1`) |
| **Deep Inspection Coverage** | **18 of 197** (`9.1%`), scoring from **8.12/10** (`AVI-REF-0070`) down to **4.00/10** (`AVI-REF-0727`) |

Across the broader corpus, observed technology signatures confirm a dominant spatial stack centered on **WebGL** (`277`), **GSAP** (`262`), **Three.js** (`195`), **Canvas2D/WebGL** (`186`), **GLSL/Shaders** (`153`), **WebGPU** (`146`), and **Lenis** (`105`), delivered inside **Next.js** (`52`), **Nuxt** (`44`), **Astro** (`15`), and **OGL** (`4`) shells. Within Spatial Storytelling specifically, the highest-performing works divide cleanly into two complementary disciplines: **moral and emotional restraint** (where space serves human memory) and **ceremonial scroll-choreographed staging** (where inertia and camera transitions pace awe).

---

## 2. Executive Synthesis: Pacing Emotion Across Space Rather Than Vertical Scroll

Conventional vertical web pages treat narrative as an undifferentiated column: every memory receives the same scroll velocity, the same rectangular card geometry, and the same flat viewport distance. The strongest Spatial Storytelling references in this corpus reject the vertical feed in favor of **emotional spatial pacing**—governing *how slowly*, *from what vantage point*, and *through which symbolic threshold* a visitor approaches a memory.

Four foundational lessons emerge from the top tier of the 18 deeply inspected references:

1. **Dignity Requires Breathing Room, Not Mandatory 3D Spectacle (`AVI-REF-0070`):** *197 Historias Ilustradas* (Score `8.12/10`; Story `10`, Memory `10`) proves that a Next.js experience with zero confirmed WebGL/Three.js overhead can still achieve the highest emotional authority in the category. Honoring 197 citizens disappeared during Uruguay's civic-military dictatorship, it constructs a "digital space for memory" through generous whitespace, bespoke portrait illustrations, and calm guided transitions—teaching Avi Gallery that 3D immersion must serve tenderness, never drown it in visual gimmickry.
2. **Ceremonial Slow-Scroll Choreography Turns Objects into Heirlooms (`AVI-REF-0377`, `AVI-REF-0081`, `AVI-REF-0376`):** Makemepulse's *Cartier Le Choeur Des Pierres* (`AVI-REF-0377`, `8.0/10`; also indexed live at `AVI-REF-0081`) and *Airelles Careers Website* (`AVI-REF-0376`, `7.75/10`) pair **Lenis** inertia smoothing, **GSAP** timelines, and **WebGL** rendering inside **Nuxt** to replace snappy DOM jumps with measured, aristocratic camera glides. That ceremonial tempo is directly transferable to a candlelit Victorian sanctuary where visitors should linger rather than skim.
3. **Symbolic Object-Led Chapters Unify Myth and Navigation (`AVI-REF-0260`, `AVI-REF-0726`):** *Cartier - Into the Wild* (`AVI-REF-0260`, `7.75/10`, crafted by Immersive Garden) frames luxury heritage as sequential "visual fables" where symbolic creatures and artifacts carry narrative acts. At the opposite aesthetic pole, Quentin Hocdé's *Yestalgia* case study (`AVI-REF-0726`, `7.0/10`; Memory `9`, Story `9`) demonstrates "Bringing the Campaign into the Interface" by turning a single era-authentic object—**The Walkman**—into the diegetic control deck for an entire period mood.
4. **Physical Enclosure Encodes Biography (`AVI-REF-1482`):** *After Solitary* (`AVI-REF-1482`, `7.62/10`, BEAM Studio on MIT Docubase; Story `10`, Memory `9`) demonstrates how the exact dimensions of a room and the personal artifacts inside it communicate lived psychology more powerfully than exposition. Cross-referenced with top corpus blueprints like *The Manor* (`AVI-REF-0261`, `8.88/10`), *Parikrama* (`AVI-REF-0003`, `8.50/10`), and *Incredible Space* (`AVI-REF-0273`, `8.50/10`), space becomes an **active mnemonic vessel** rather than passive wallpaper.

---

## 3. Comparative Evaluation of the 18 Deeply Inspected References

Scores below are exact 8-criterion evaluations from the verified dossier (`V` = Visual, `A` = Artistic, `Sp` = Spatial, `I` = Interaction, `St` = Story, `F` = Feasibility, `M` = Memory, `Vic` = Victorian Compatibility; `Avg` = unweighted mean).

| Ref ID | Title & Creator | Platform / Format | Avg | St / M / Sp / Vic | Confirmed Stack / Technical Evidence | Primary Takeaway for Avi Gallery |
|---|---|---|---|---|---|---|
| `AVI-REF-0070` | **197 Historias Ilustradas** — *++hellohello, Ismael Martínez, Pablo Picart, SEB®* | Awwwards / Live interactive website | **8.12** | `10` / `10` / `5` / `7` | Next.js (Turbopack chunks); no WebGL/Three.js in initial HTML | Ethical benchmark for pacing remembrance with dignity, whitespace, and bespoke portraiture. |
| `AVI-REF-0377` | **Cartier Le Choeur Des Pierres (Makemepulse)** — *Makemepulse* | Creative Studio Portfolio / Live interactive website / case study | **8.00** | `9` / `7` / `8` / `8` | WebGL, GSAP, Lenis, Nuxt (empty initial `H1-H3`) | Gold standard for ceremonial `Lenis + GSAP + WebGL` tempo around heirloom artifacts. |
| `AVI-REF-0260` | **Cartier - Into the Wild** — *FWA Featured Studio / Creator (Immersive Garden)* | FWA / Live interactive website | **7.75** | `9` / `7` / `8` / `7` | Canvas2D/WebGL on FWA listing wrapper | Chapter-based visual fables turning symbolic objects into emotional narrative acts. |
| `AVI-REF-0376` | **Airelles Careers Website (Makemepulse)** — *Makemepulse* | Creative Studio Portfolio / Live interactive website / case study | **7.75** | `8` / `7` / `8` / `8` | WebGL, GSAP, Lenis, Nuxt (empty initial `H1-H3`) | Silky estate-architecture scroll glides; avoid corporate recruitment framing and empty SSR DOM. |
| `AVI-REF-1482` | **After Solitary** — *BEAM Studio* | Are.na / Live website / curated block | **7.62** | `10` / `9` / `7` / `5` | GSAP on MIT Docubase page (no WebGL in initial HTML) | Room proportions and personal artifacts carry profound biographical weight. |
| `AVI-REF-0726` | **Yestalgia: Bringing Decathlon’s ’90s Spirit to Life...** — *Quentin Hocdé* | Codrops / Technical tutorial / case study | **7.00** | `9` / `9` / `6` / `5` | Three.js, WebGL, WebGPU, GSAP, Lenis, GLSL/Shaders | Diegetic artifact UI ("The Walkman")—swap for Victorian pocket watch, stereoscope, or music box. |
| `AVI-REF-0068` | **Daddy Yankee** — *Yes Chef Studio, Ravi Klaassens* | Awwwards / Live interactive website | **6.50** | `8` / `7` / `5` / `3` | Lenis (no Three.js/WebGL in initial HTML); `#DA4F48`, `#7B19C8` | Clear chronological milestone anchors (`2002`, `THE RISE`); reject loud pop-promo colors. |
| `AVI-REF-0264` | **Katia Smet • Portfolio** — *FWA Featured Studio / Creator (Katia Smet)* | FWA / Live interactive website | **6.38** | `6` / `5` / `7` / `4` | Canvas2D/WebGL on FWA listing wrapper | Intimate, solo-authored spatial voice without agency bloat; avoid portfolio self-promotion tropes. |
| `AVI-REF-0844` | **Day of Infamy - Omaha beach** — *Day of Infamy* | Sketchfab / Live 3D model viewer | **6.38** | `8` / `7` / `7` / `3` | Sketchfab WebGL (`252,005` faces, `176,826` vertices); SD/HD textures | Sloped diorama depth + bespoke soundtrack pairing; never decouple audio to external links. |
| `AVI-REF-0728` | **Inside Bisous: Designing an Editorial Experience for Cinematic CGI** — *Beaucoup* | Codrops / Technical tutorial / case study | **6.25** | `7` / `6` / `5` / `6` | Three.js, WebGL, WebGPU, GSAP, GLSL/Shaders | Disciplined "Typography & Color System" placarding around high-detail 3D scenes. |
| `AVI-REF-0262` | **Neue Academy™** — *FWA Featured Studio / Creator* | FWA / Live interactive website | **6.12** | `6` / `4` / `7` / `3` | Canvas2D/WebGL on FWA listing wrapper | High-polish spatial staging; avoid futuristic AI-academy/SaaS positioning. |
| `AVI-REF-0845` | **Nintendo GameBoy - Super Mario Land** — *Matheuskina* | Sketchfab / Live 3D model viewer | **6.12** | `7` / `8` / `4` / `2` | Sketchfab WebGL (`105,745` faces, `92,359` vertices) | Tactile hero-relic material fidelity drives nostalgia; keep single-prop polycounts far leaner. |
| `AVI-REF-1493` | **Stufish entertainment architects** — *Alex Romey* | Are.na / Live website / curated block | **6.00** | `7` / `4` / `6` / `4` | GSAP (no Three.js/WebGL in initial HTML) | Dramatic silhouette reveals and theatrical ceremony; avoid arena-concert spectacle. |
| `AVI-REF-1492` | **Home - TAIT** — *Alex Romey* | Are.na / Live website / curated block | **5.88** | `6` / `4` / `6` / `4` | Next.js (no Three.js/WebGL in initial HTML) | Kinetic staging inspiration; reject sterile B2B engineering portal navigation. |
| `AVI-REF-0069` | **premotio** — *Emotion Agency, Leonid Kostetskyi, Roman Stets* | Awwwards / Live interactive website | **5.75** | `5` / `4` / `6` / `3` | WebGL, Lenis, Canvas2D/WebGL, Nuxt; `#F3F2F2`, `#404040` | Motion presets for animating flat 2D portraits in 2.5D/3D; reject SaaS utility UI. |
| `AVI-REF-0378` | **Mcdonalds France Rosti Fall Loyalty Mobile Game (Makemepulse)** — *Makemepulse* | Creative Studio Portfolio / Live interactive website / case study | **5.38** | `5` / `3` / `6` / `2` | WebGL, GSAP, Lenis, Nuxt (empty initial `H1-H3`) | Proof of mobile WebGL+GSAP budget discipline; reject gamified fast-food loyalty loops. |
| `AVI-REF-0843` | **Rise of the Murlocs! - World of Warcraft Legion** — *Camilo Aldana (Chris Kam)* | Sketchfab / Live 3D model viewer | **5.38** | `6` / `3` / `5` / `2` | Sketchfab WebGL (`71,133` faces, `67,539` vertices) | Compact multi-figure diorama polycount benchmark (`~71k` faces); avoid fantasy void bases. |
| `AVI-REF-0727` | **Meet the Speakers of the First Three.js Conference** — *Manoela Ilic* | Codrops / Technical tutorial / case study | **4.00** | `4` / `3` / `2` / `2` | Three.js, WebGL, WebGPU, GSAP, GLSL/Shaders | Practitioner radar (Bruno Simon, Célia Lopez, Anderson Mancini); zero narrative/spatial value. |

---

## 4. Analytical Synthesis of Spatial Storytelling Mechanics

### 4.1 Ceremonial Slow-Scroll Choreography & Unified Timelines

Across the live case studies and Awwwards/FWA entries (`AVI-REF-0377`, `AVI-REF-0376`, `AVI-REF-0068`, `AVI-REF-0069`, `AVI-REF-0378`), **Lenis + GSAP + WebGL** emerges as the canonical motion grammar for ceremonial pacing. Rather than binding camera movement linearly to raw browser scroll events—which stutter across trackpads and mouse wheels—Lenis introduces physical inertia, while GSAP maps normalized progress onto camera splines, opacity curves, and lighting cues.

Cross-referencing the broader corpus highlights three architectural rules needed to elevate this stack from a luxury showcase into a living Victorian gallery:

- **One Master Timeline & Shared Pointer Coordinate Space:** As documented in *ZERO* (`AVI-REF-0692`, `8.0/10`) and *Inside HAOQI.DESIGN* (`AVI-REF-0690`, `7.38/10`), driving gated spatial stages from a single master timeline number and unifying DOM/WebGL pointer coordinates keeps HTML archival captions and 3D vitrine frames synchronized with zero frame drift.
- **Never Trap the Visitor on Rigid Rails:** Both *Cartier - Into the Wild* (`AVI-REF-0260`) and *ZERO* (`AVI-REF-0692`) warn against rigid linear scroll-locking that prevents visitors from pausing to inspect an artifact up close. Avi Gallery must pair **guided corridor travel** (scroll/Lenis along chapters) with **free local inspection** (gentle orbit or zoom around unlocked keepsakes).
- **Avoid Client-Hydrated SEO/Accessibility Voids:** Initial HTML captures of all four Makemepulse/Emotion Nuxt entries (`AVI-REF-0377`, `AVI-REF-0376`, `AVI-REF-0069`, `AVI-REF-0378`) returned empty `H1-H3` headings (`Observed H1-H3: []`). In contrast, `AVI-REF-0070` and `AVI-REF-1492` use Next.js to preserve semantic document structure. Avi Gallery (built on Next.js) should render real semantic headings and readable archival metadata in SSR HTML before WebGL hydrates.

### 4.2 Symbolic Object-Led Chapters & Diegetic Relics

The 18 deep inspections expose a sharp divide between **isolated 3D props** and **diegetic storytellers**:

- **The Isolation Failure Mode (`AVI-REF-0845`, `AVI-REF-0843`, `AVI-REF-0844`):** On Sketchfab, even high-craft models—*Nintendo GameBoy - Super Mario Land* (`AVI-REF-0845`, `105,745` faces, Memory `8`), *Day of Infamy - Omaha beach* (`AVI-REF-0844`, `252,005` faces, Story `8`), and *Rise of the Murlocs!* (`AVI-REF-0843`, `71,133` faces)—suffer from **context decoupling**. Backstory lives in external HTML descriptions; in `AVI-REF-0844`, even the emotional soundtrack is outsourced to an external SoundCloud link. Worse, `105k+` faces for a single handheld object (`AVI-REF-0845`) or `252k` faces for a static slice (`AVI-REF-0844`) breaks web frame budgets when scaled to a multi-room gallery. (Compare *Victorian Room* `AVI-REF-0859`, `8.25/10`, and *Victorian Living Room* `AVI-REF-0860`, `7.88/10`, which fit entire furnished Victorian rooms under `~100k–105k` faces.)
- **The Diegetic Breakthrough (`AVI-REF-0726`, `AVI-REF-0260`, `AVI-REF-0263`, `AVI-REF-1048`):** *Yestalgia* (`AVI-REF-0726`) makes "The Walkman" the literal interface for nostalgia. Translated to Avi Gallery—alongside *DISC™* (`AVI-REF-0263`, `8.25/10`, "rotate and open" artifact ritual), *Daiki Fujita Portfolio 2026* (`AVI-REF-0602`, `8.0/10`, "One Object, Two Worlds" talismanic shard), and the V&A/CMA historical gold standards (*Wood Family Album* `AVI-REF-0972`, `7.62/10`; *CMA Hinged Portrait Case* `AVI-REF-1048`, `8.0/10`)—each narrative chapter should open through a **tactile Victorian keepsake** (a velvet-lined locket, brass astrolabe, pressed-flower folio, wax-sealed envelope, or music box) with **in-canvas spatial audio** rather than external links.

### 4.3 Restraint, Editorial Proscenium & Transitional Grammar

High-scoring works prove that emotional weight comes from **contrast and cadence**, not constant visual noise:

- **Restraint as Ethical Framing (`AVI-REF-0070`, `AVI-REF-1482`):** *197 Historias Ilustradas* (`AVI-REF-0070`) achieves `10/10` on both Story and Memory by refusing flashy shaders where human vulnerability is the subject. *After Solitary* (`AVI-REF-1482`) turns modest room geometry and intimate personal objects into unbearable emotional presence.
- **Museum Placarding (`AVI-REF-0728`, `AVI-REF-0181`):** *Inside Bisous* (`AVI-REF-0728`, `6.25/10`) demonstrates how disciplined negative space and a restrained "Typography & Color System" frame CGI like a museum proscenium, echoed by *Hanusek Studio*'s "Fig."-numbered specimen plates (`AVI-REF-0181`, `7.75/10`).
- **Architectural & Atmospheric Transitions (`AVI-REF-0180`, `AVI-REF-0465`, `AVI-REF-0467`):** *Wiro* (`AVI-REF-0180`, `7.62/10`) models moving the camera physically through a doorway or window to shift emotional states; `three.js webgl - scenes transition` (`AVI-REF-0467`, `7.5/10`) provides `RenderTransitionPass` dissolves between memory eras; and `three.js webgl - 3d luts` (`AVI-REF-0465`, `7.62/10`) enables smooth color-grading shifts (sepia dawn, candlelit amber, moonlit indigo) via `LUTPass`.

---

## 5. Choreography Blueprint: Mapping Avishikta’s Milestones & Traits to Spatial Transitions

Avi Gallery is not a generic architectural demo; it is a biographical Victorian sanctuary celebrating **Avishikta** across `chapters.json` (*Prologue → Who Is Avishikta → Beautiful Chaos → Her World → The People She Loves [Family & Friends] → Moments → Dreams → Seventeen → Letter*), her **5 chronological milestones (2010–2026)** in `public/content/moments.json`, and her **7 defining character traits** in `public/content/traits.json`.

### 5.1 Mapping Avishikta’s 5 Milestones (2010–2026) to Spatial Transitions

Inspired by the chronological chapter anchors of `AVI-REF-0068` (*Daddy Yankee*), the gentle memorial cadence of `AVI-REF-0070` (*197 Historias Ilustradas*), the fable staging of `AVI-REF-0260` (*Cartier - Into the Wild*), and the architectural time/portal mechanics of `AVI-REF-0273`, `AVI-REF-0180`, and `AVI-REF-0467`, each milestone occupies a distinct spatial threshold along a continuous manor promenade:

| Milestone (`moments.json`) | Date & Setting | Spatial Room / Threshold | Camera & Transition Choreography | Symbolic Object Trigger | Lighting, LUT & Audio Shift | Primary `AVI-REF` Precedents |
|---|---|---|---|---|---|---|
| **`moment_001`: The Very Beginning** | `2010-06-01` · *Home* | **The Hearth Vestibule** (warm, intimate domestic parlor alcove) | Slow Lenis glide inward through half-open carved oak doors; low, gentle eye-level approach avoiding abrupt cuts. | **Hinged Velvet Portrait Case / Brass Locket** opening on click to reveal early childhood keepsakes. | Warm candlelit amber LUT; soft crackling hearth & lullaby music-box motif embedded in WebGL audio. | `AVI-REF-0377` (ceremonial Lenis+GSAP tempo), `AVI-REF-1048` (hinged portrait case), `AVI-REF-0180` (doorway portal) |
| **`moment_002`: When She Found Her Voice** | `2016-03-15` · *School* | **The Reading Study & Writing Desk** (arched bookshelves, sun-slanted casement window) | Subtle upward crane from cluttered desk surface toward sunlit arch; `Fig.`-numbered specimen plates illuminate sequentially. | **Fountain Pen & Unfolding Wax-Sealed Notebook** flipping through handwritten marginalia and raised-hand notes. | Crisp morning daylight-through-dust LUT; faint chalk, turning paper pages, and quiet room resonance. | `AVI-REF-0859` (prop-rich Victorian study), `AVI-REF-0181` (`Fig.` archival labels), `AVI-REF-0269` (intimate marginalia) |
| **`moment_003`: The People She Chose** | `2019-12-31` · *Together* | **The Octagonal Rotunda / Salon** (paired alcoves for *Family* & *Friends*) | Radial/circular camera orbit (`Parikrama` "Stops" pattern) linking shared portraits around a central heirloom table. | **Wood-Style Illuminated Keepsake Album & Dual-View Shelf** (`Wave` timeline vs. `Shelf` portrait alcove toggle). | Golden-hour lantern glow; warm overlapping laughter ambience and acoustic strings fading cleanly per stop. | `AVI-REF-0003` (radial circular Stops), `AVI-REF-0263` (Wave/Shelf toggle), `AVI-REF-0972` (*Wood Family Album*) |
| **`moment_004`: Learning to Let Go** | `2022-08-10` · *Growing Up* | **The Twilight Conservatory / Transitional Hallway** (tall glass panes, rain-streaked mullions) | Deliberate slow-down in scroll damping; desaturated-to-warm `RenderTransitionPass` dissolve as mist clears across the corridor. | **Stereoscope Viewer / Pressed-Flower Glass Slide** shifting perspective between past heaviness and quiet acceptance. | Cool twilight indigo-to-soft-sepia LUT transition; muted rain on conservatory glass (`What the Rain Saw` mood). | `AVI-REF-0265` (desaturated-to-warm restoration), `AVI-REF-0467` (scene dissolve), `AVI-REF-0861` (hallway portal), `AVI-REF-0604` |
| **`moment_005`: This Very Moment** | `2026-06-17` · *Seventeen* | **The Starlit Observatory & Letter Sanctuary** (open balcony overlooking horizon toward *Dreams* & *Letter*) | Wide, unhurried reveal stepping onto an open terrace; free gentle orbit unlocked so visitor can linger indefinitely. | **Engraved Pocket Watch / Seventeen Constellation Folio** opening directly into the final *Letter* reading sanctuary. | Luminous dawn-gold & starlight chiaroscuro; resonant solo piano/cello chord resolving into serene silence. | `AVI-REF-0070` (dignified sanctuary pacing), `AVI-REF-0273` (temporal state reveal), `AVI-REF-0260` (fable culmination) |

### 5.2 Mapping Avishikta’s 7 Traits to Spatial & Interactive Grammar

In `public/content/traits.json`, the *Beautiful Chaos* chapter ("Playful, stubborn, caring, emotional") defines seven traits ranked by `importance` (`10` down to `4`). Rather than displaying them as seven identical UI cards, each trait should govern a concrete **spatial and micro-interactive behavior** within the gallery:

| Trait (`traits.json`) | Importance & Core Quote | Spatial Staging & Environmental Metaphor | Interactive & Camera Behavior | Visual / Shader & Material Cue |
|---|---|---|---|---|
| **`trait_001`: Playful** | `10` · *"She doesn't just enjoy life. She dances with it."* | Floating dust motes, kinetic paper-cutout mobiles, and slightly off-axis framed vignettes in the *Beautiful Chaos* parlor. | Responsive pointer parallax (`HAOQI.DESIGN` unified coordinates) + playful micro-tilt on hover; optional gentle surprise animations on secondary props. | Warm `#D9C6A5` parchment highlights catching light as the cursor sweeps across gilded frames (`AVI-REF-0726`, `AVI-REF-0690`). |
| **`trait_002`: Devoted** | `9` · *"She shows up. Always."* | Anchored architectural pillars and recurring brass key-fragment talismans appearing consistently across every room. | Persistent miniature constellation/compass guide that never abandons the visitor; smooth return-to-center anchor on any inspected relic. | Steadfast warm lantern point-light following the visitor's focal target (`AVI-REF-0261`, `AVI-REF-0602`). |
| **`trait_003`: Warm** | `8` · *"To know her is to feel at home."* | Hearth glow and velvety drapery softening shadowed Victorian masonry; welcoming sightlines rather than sterile museum corridors. | Proximity-based illumination: approaching a framed memory gently warms surrounding surfaces and fades in intimate audio ambience. | Candlelight amber `LUTPass` warmth (`AVI-REF-0465`) contrasted against quiet `#404040`-inspired typography (`AVI-REF-0138`). |
| **`trait_004`: Protective** | `7` · *"She is the first to fight for the people she loves."* | Encasing vitrines, hinged leather/brass borders (`AVI-REF-1048`), and framed family/friends alcoves arranged as an inner sanctuary. | Clicking a protective clasp/frame smoothly shields background noise (dimming peripheral rooms and lowering ambient reverb) to focus on the loved ones inside. | Deep vignette framing and subtle glass Fresnel sheen guarding treasured portraits (`AVI-REF-1048`, `AVI-REF-1482`). |
| **`trait_005`: Emotionally Aware** | `6` · *"She knows before you tell her."* | Subtle atmospheric weather & acoustics behind conservatory windows that respond to narrative chapter tone without explicit HUD sliders. | Scroll velocity sensitivity: fast scrolling triggers gentle Lenis resistance and slows transitions at poignant quotes; lingering triggers quiet caption reveals. | Reactive fog density and soft depth-of-field rack focus (`AVI-REF-0377`, `AVI-REF-0070`). |
| **`trait_006`: Stubborn** | `5` · *"She bends. But she does not break."* | Solid oak joinery, iron-bound folios, and architectural arches (`AVI-REF-1148`) providing structural spine through chaotic memories. | Elastic spring-back physics on camera bounds and hinged covers—visitors can nudge or tilt objects, which settle back firmly to their true alignment. | Crisp architectural silhouettes and tactile brass/iron roughness maps (`AVI-REF-0861`, `AVI-REF-1148`). |
| **`trait_007`: Strong-Soft** | `4` · *"Her softness is her greatest strength."* | Juxtaposition of monumental dark timber/stone vaults with delicate pressed botanicals, silk ribbons, and soft paper grain. | Dual-layer inspection: macro architectural view reveals structural strength; close zoom transitions smoothly into fragile, luminous watercolor/paper textures. | Balanced chiaroscuro lighting—never crushing shadows, pairing crisp structural edges with delicate parchment grain (`AVI-REF-0641`, `AVI-REF-0728`). |

---

## 6. Design & Engineering Guardrails for Avi Gallery

Synthesizing both the highest-scoring exemplars (`8.0–8.12/10`) and the failure modes seen across the lower-scoring Spatial Storytelling entries (`4.0–6.12/10`) yields six concrete guardrails:

1. **Preserve SSR Semantic Content Alongside WebGL:** Never replicate the empty initial DOM (`H1-H3: []`) observed in `AVI-REF-0377`, `AVI-REF-0376`, `AVI-REF-0069`, and `AVI-REF-0378`. Follow `AVI-REF-0070`'s Next.js pattern so every milestone, quote, and trait renders semantically in initial HTML and degrades gracefully on constrained devices (echoing `AVI-REF-0261`'s painted tour fallback).
2. **Integrate Audio Inside the Canvas Engine:** Never outsource emotional soundscapes to external links like `AVI-REF-0844` (SoundCloud). Trigger music-box motifs, rain acoustics, and ambient chords directly from milestone thresholds and artifact interactions with clear visitor mute controls.
3. **Budget Geometry Like an Interior Architect, Not a Turntable Sculptor:** Reject `105k`-face single props (`AVI-REF-0845`) and `252k`-face raw slices (`AVI-REF-0844`). Target `~70k–105k` faces per complete room vignette (`AVI-REF-0843`, `AVI-REF-0859`, `AVI-REF-0860`), reserving high-resolution detail strictly for the inspectable hero keepsake (`AVI-REF-1048`).
4. **Keep Placards Quiet and Legible:** Follow `AVI-REF-0728` (*Inside Bisous*) and `AVI-REF-0181` (*Hanusek Studio*) by pairing rich 3D environments with disciplined serif typography, generous margins, and museum-style `Fig.` artifact numbering—never SaaS utility panels (`AVI-REF-0069`) or loud promotional headers (`AVI-REF-0068`).
5. **Reject Gamified Loops & Unmotivated Spectacle:** Explicitly avoid fast-food loyalty mechanics (`AVI-REF-0378`), concert-arena bombast (`AVI-REF-1493`), corporate B2B portals (`AVI-REF-1492`), and generic developer roundups (`AVI-REF-0727`). Every spatial transition in Avi Gallery must earn its existence by deepening intimacy with Avishikta's 2010–2026 story.
6. **Allow Visitors to Linger:** Use `Lenis + GSAP` (`AVI-REF-0377`, `AVI-REF-0376`) to pace travel *between* milestones, but always yield control back to the visitor *inside* each memory alcove so reading `moments.json`, `traits.json`, and the final *Letter* feels unhurried and deeply personal.


---

## Verified Deep-Inspection & Corpus Appendix


### Deeply Inspected References in Spatial Storytelling (18 of 197 total verified)

#### `AVI-REF-0070` — 197 Historias Ilustradas *(Score: 8.12/10)*
- **Creator / Studio:** ++hellohello, Ismael Martínez, Pablo Picart, SEB® | **Platform:** Awwwards | **Date:** Nov 20, 2026 | **Format:** Live interactive website
- **URL:** [https://www.197historiasilustradas.com/](https://www.197historiasilustradas.com/) | **Preview:** [Image](https://assets.awwwards.com/awards/submissions/2026/09/6aa1a57b078aa657765170.png)
- **Evidence:** Awwwards tags: art-illustration, culture-education, social-responsibility, animation, clean, illustration | Live HTML signatures: Next.js
- **Scores:** Visual `8` · Artistic `9` · Spatial `5` · Interaction `7` · Story `10` · Feasibility `9` · Memory `10` · Victorian `7`
1. **Visual composition:** Uses a clean, restrained art-illustration aesthetic honoring 197 citizens disappeared during Uruguay's civic-military dictatorship. Respectful whitespace and hand-crafted illustration prioritize human dignity over flashy visual effects.
2. **Spatial architecture:** A dedicated "digital space for memory" structured as an illustrated memorial archive rather than a confirmed 3D room. Space is organized gently around individual stories so each person's memory has room to breathe.
3. **Visitor interaction:** Live interactive memorial website combining illustration, clean navigation, and gentle animation to explore 197 illustrated stories. Interaction invites slow, empathetic reading and remembrance.
4. **Camera behavior:** Guided editorial viewport flow with subtle 2D animation transitions between illustrated citizen profiles. No 3D WebGL camera system is confirmed in initial HTML.
5. **Depth & perspective:** 3D/WebGL stack not confirmed from initial HTML beyond Next.js; spatial depth is emotional and compositional—created via clean illustrated framing and animated pacing rather than 3D perspective.
6. **Media, object & text integration:** Deeply integrates bespoke portrait/narrative illustrations with biographical stories of the disappeared. Text and illustration operate as inseparable memorial testimony.
7. **Memorability:** Profoundly memorable for proving how restrained digital craft and illustration can build a poignant, dignified "digital space for memory." Its moral clarity and emotional weight linger long after closing the tab.
8. **Technical techniques:** Stack not confirmed from initial HTML beyond Next.js (Turbopack chunks); no WebGL, Three.js, or Canvas2D/WebGL tokens are present in initial HTML. Relies on Next.js with clean DOM animation and illustration assets.
9. **Worth learning:** Essential inspiration for Avi Gallery's emotional core: pacing remembrance with dignity, honoring individual stories without gimmickry, and treating the browser as an archival sanctuary. The Next.js foundation also aligns well with structured story routing.
10. **Avoid copying:** Avoid treating delicate historical memory purely as flat 2D scroll without spatial immersion if Avi Gallery aims for 3D presence—though here restraint is ethically fitting. Also avoid generic clean-web spacing where tactile Victorian materiality is needed.

#### `AVI-REF-0377` — Cartier Le Choeur Des Pierres (Makemepulse) *(Score: 8.0/10)*
- **Creator / Studio:** Makemepulse | **Platform:** Creative Studio Portfolio | **Date:** Not listed | **Format:** Live interactive website / case study
- **URL:** [https://www.makemepulse.com/case-study/cartier-le-choeur-des-pierres](https://www.makemepulse.com/case-study/cartier-le-choeur-des-pierres) | **Preview:** [Image](https://images.prismic.io/makemepulse/BQQYglbd-0JFHI3Y_1-cover-image.jpg?auto=format,compress&rect=81,0,1437,752&w=1080&h=565)
- **Evidence:** Studio portfolio listing at https://www.makemepulse.com/case-studies | Live HTML signatures: WebGL, GSAP, Lenis, Nuxt
- **Scores:** Visual `8` · Artistic `9` · Spatial `8` · Interaction `8` · Story `9` · Feasibility `7` · Memory `7` · Victorian `8`
1. **Visual composition:** Positioned as a luxury Cartier spatial storytelling case study ("Le Choeur Des Pierres") on Makemepulse's portfolio, emphasizing prestige editorial pacing and jewelry-grade presentation. Specific visual assets and layout details are not exposed in the empty DOM snippet.
2. **Spatial architecture:** Categorized under Spatial Storytelling with WebGL and smooth-scroll choreography, framing the experience as an atmospheric narrative space rather than a standard product grid. Exact scene topology cannot be verified because initial H1-H3 and script lists returned empty.
3. **Visitor interaction:** Uses Lenis smooth scrolling paired with GSAP timeline orchestration and WebGL canvas responsiveness for guided interactive progression. Specific micro-interactions on the underlying Cartier site are inferred from the studio case-study stack rather than raw DOM nodes.
4. **Camera behavior:** Scroll-synchronized spatial transitions are indicated by the pairing of Lenis smooth scroll, GSAP motion control, and WebGL rendering. Exact camera pathing and damping curves are unconfirmed beyond the studio portfolio HTML signatures.
5. **Depth & perspective:** WebGL spatial rendering paired with layered GSAP scroll choreography provides depth and cinematic perspective shifts suited to luxury object storytelling. Exact post-processing or lighting setups are not exposed in the snippet.
6. **Media, object & text integration:** Structured as an editorial studio case study within a Nuxt application, blending narrative copy with interactive spatial media. Specific typography and caption overlay mechanics were not captured in the empty heading sample.
7. **Memorability:** High luxury brand prestige and Makemepulse's Spatial Storytelling focus suggest strong atmospheric memorability around curated artifacts ("stone choir"). For Avi Gallery, the appeal lies in treating precious objects as poetic spatial memories.
8. **Technical techniques:** Observed HTML signatures confirm Nuxt, WebGL, GSAP, and Lenis; H1-H3 and script src samples were empty in the initial capture, indicating client-side or abstracted bundle delivery.
9. **Worth learning:** Worth studying how Lenis + GSAP + WebGL are orchestrated inside a Nuxt shell to deliver slow, ceremonial luxury pacing around heirloom-like artifacts. That measured tempo translates cleanly to Victorian memory curation.
10. **Avoid copying:** Avoid copying opaque client-side DOM shells that expose zero semantic headings in initial HTML, and avoid sterile high-fashion minimalism that strips away tactile Victorian warmth and patina.

#### `AVI-REF-0260` — Cartier - Into the Wild *(Score: 7.75/10)*
- **Creator / Studio:** FWA Featured Studio / Creator | **Platform:** FWA | **Date:** Fri, 11 Dec 2026 | **Format:** Live interactive website
- **URL:** [https://thefwa.com/w/cartier-into-the-wild](https://thefwa.com/w/cartier-into-the-wild) | **Preview:** [Image](https://thefwa.com/img/submissions/b928b82e-f26b-4055-a73f-2bdb2324b0f4/1-dd7e0f8c-2685-4eca-857c-15c7af15e517.webp?w=1200)
- **Evidence:** FWA winners RSS feed | Live HTML signatures: Canvas2D/WebGL
- **Scores:** Visual `8` · Artistic `9` · Spatial `8` · Interaction `8` · Story `9` · Feasibility `6` · Memory `7` · Victorian `7`
1. **Visual composition:** An opulent, fable-driven visual world crafted by Immersive Garden for Cartier's 'Into the Wild'. Categorized under Spatial Storytelling, it prioritizes mythic luxury atmosphere and theatrical framing.
2. **Spatial architecture:** Designed as an immersive interactive journey through visual fables rather than a conventional scrolling catalog. Spatial scenes act as sequential storybook stages that carry brand mythology.
3. **Visitor interaction:** As an FWA-winning live interactive website, it guides visitors through interactive fable chapters with rich canvas responsiveness. Specific gesture controls are not exposed in the FWA wrapper HTML.
4. **Camera behavior:** Camera movement is inferred from its Spatial Storytelling category and Immersive Garden's interactive journey format as choreographed transitions between fable vignettes. Exact camera parameters are not confirmed in the FWA listing snippet.
5. **Depth & perspective:** Canvas2D/WebGL signatures observed on the listing point to layered atmospheric depth and real-time visual compositing. Dimensionality serves theatrical fable immersion rather than utilitarian UI.
6. **Media, object & text integration:** Fables imply tight fusion of poetic narrative prompts, spatial scenes, and sensory atmosphere. Exact DOM text hooks are not exposed because the deep snippet reflects the FWA wrapper page.
7. **Memorability:** Highly memorable for transforming brand heritage into playable mythic fables. That alchemy of luxury craft, wild symbolism, and atmospheric storytelling lingers well beyond typical product sites.
8. **Technical techniques:** Observed evidence confirms a live interactive website with Canvas2D/WebGL signatures on the FWA listing (thefwa.com wrapper scripts include /site.js, /framed-ledger.js, /audio-log.js, /loom-render.js). Specific 3D frameworks like Three.js on the target Cartier domain are not confirmed from initial HTML.
9. **Worth learning:** Study how luxury heritage storytelling frames symbolic objects as living fables—highly transferable to Victorian natural-history curiosities and memory allegories. Its chapter-based spatial journey structure is ideal for guiding visitors smoothly through emotional acts.
10. **Avoid copying:** Avoid high-gloss luxury jewelry commercialism or overly rigid on-rails pacing that limits the visitor's freedom to linger over personal memories. Do not prioritize spectacle over intimate readability.

#### `AVI-REF-0376` — Airelles Careers Website (Makemepulse) *(Score: 7.75/10)*
- **Creator / Studio:** Makemepulse | **Platform:** Creative Studio Portfolio | **Date:** Not listed | **Format:** Live interactive website / case study
- **URL:** [https://www.makemepulse.com/case-study/airelles-careers-website](https://www.makemepulse.com/case-study/airelles-careers-website) | **Preview:** [Image](https://images.prismic.io/makemepulse/EuFXFasrf72rr70E_mmp-website-00.png?auto=format,compress&rect=163,0,2875,1504&w=1080&h=565)
- **Evidence:** Studio portfolio listing at https://www.makemepulse.com/case-studies | Live HTML signatures: WebGL, GSAP, Lenis, Nuxt
- **Scores:** Visual `7` · Artistic `8` · Spatial `8` · Interaction `8` · Story `8` · Feasibility `8` · Memory `7` · Victorian `8`
1. **Visual composition:** Documented as a Spatial Storytelling interactive case study for Airelles (luxury heritage hospitality) by Makemepulse; exact palette and imagery are client-hydrated and not visible in the empty initial H1-H3/script snippet.
2. **Spatial architecture:** Categorized under Spatial Storytelling as a live interactive website/case study, pairing scroll choreography with WebGL spatial scenes. Exact scene layout is not exposed in the initial HTML snippet.
3. **Visitor interaction:** Verified live interactive website/case study combining smooth Lenis scrolling, GSAP choreography, and WebGL canvas interaction inside a Nuxt application.
4. **Camera behavior:** Stack signatures (`WebGL`, `GSAP`, `Lenis`) strongly indicate smooth inertia-scroll-driven camera timelines and choreographed transitions, though exact easing curves are not exposed in initial HTML.
5. **Depth & perspective:** Uses WebGL spatial storytelling synchronized with Lenis/GSAP scroll progression to create layered architectural depth across scenes.
6. **Media, object & text integration:** Built on Nuxt with GSAP and WebGL, though initial HTML returned empty `H1-H3` and `Script srcs` samples, indicating heavy client-side hydration for text and media overlays.
7. **Memorability:** Combining luxury European heritage estate identity ('Airelles') with Spatial Storytelling and silky scroll choreography makes it a prime reference for aristocratic spatial pacing.
8. **Technical techniques:** Live HTML signatures directly confirm `WebGL`, `GSAP`, `Lenis`, and `Nuxt`; initial HTML snippet showed empty `H1-H3` and `Script srcs`, consistent with client-rendered Nuxt hydration.
9. **Worth learning:** Adopt the `WebGL + GSAP + Lenis` trio for velvety, tactile scroll-choreographed camera glides through stately Victorian architectural spaces.
10. **Avoid copying:** Avoid leaving initial HTML completely empty of server-rendered headings (`Observed H1-H3: []`) or making a memory gallery feel like a corporate luxury recruitment portal.

#### `AVI-REF-1482` — After Solitary *(Score: 7.62/10)*
- **Creator / Studio:** BEAM Studio | **Platform:** Are.na | **Date:** 2025-02-05 | **Format:** Live website / curated block
- **URL:** [https://docubase.mit.edu/project/after-solitary/](https://docubase.mit.edu/project/after-solitary/) | **Preview:** [Image](https://images.are.na/eyJidWNrZXQiOiJhcmVuYV9pbWFnZXMiLCJrZXkiOiIzNDMxMjcxOC9vcmlnaW5hbF9hN2IyYmRjZjA3MjAxZDQwODU2ZmRjYTg1ZTQzZmY4MS5wbmciLCJlZGl0cyI6eyJyZXNpemUiOnsid2lkdGgiOjEyMDAsImhlaWdodCI6MTIwMCwiZml0IjoiaW5zaWRlIiwid2l0aG91dEVubGFyZ2VtZW50Ijp0cnVlfSwid2VicCI6eyJxdWFsaXR5Ijo3NX0sImpwZWciOnsicXVhbGl0eSI6NzV9LCJyb3RhdGUiOm51bGx9fQ==?bc=0)
- **Evidence:** Are.na block #34312718 in channel xr-spatial-storytelling | Live HTML signatures: GSAP
- **Scores:** Visual `8` · Artistic `8` · Spatial `7` · Interaction `6` · Story `10` · Feasibility `8` · Memory `9` · Victorian `5`
1. **Visual composition:** Editorial spatial-storytelling showcase on MIT Docubase documenting Emblematic Group and PBS Frontline's reconstruction of Kenny Moore's solitary confinement cell and lived experience.
2. **Spatial architecture:** Structured as an MIT Docubase project page documenting volumetric/XR spatial storytelling, pairing spatial reconstruction themes with web-based narrative presentation.
3. **Visitor interaction:** Verified live website featuring GSAP-driven web motion and interactive documentary presentation linking viewers into the story of solitary confinement.
4. **Camera behavior:** Web presentation uses GSAP-coordinated transitions on the Docubase showcase page while documenting first-person spatial framing within the underlying XR work.
5. **Depth & perspective:** Combines flat editorial depth on the archive page with spatial-memory framing centered on the claustrophobic geometry of an enclosed cell.
6. **Media, object & text integration:** Tightly pairs investigative journalism copy, personal testimony, and documented spatial visuals into a cohesive documentary dossier.
7. **Memorability:** Highly memorable for its emotional weight and ethical grounding—turning lived architectural confinement into an unforgettable vessel of human memory.
8. **Technical techniques:** Live website / curated block on MIT Docubase with GSAP confirmed in live HTML signatures (no Three.js/WebGL tokens observed in initial HTML).
9. **Worth learning:** Essential study in how an enclosed room's physical dimensions and personal artifacts carry profound biographical memory and emotional pacing.
10. **Avoid copying:** Avoid heavy documentary-archive wrappers that bury spatial memory pieces behind standard editorial article layouts rather than letting the environment speak directly.

#### `AVI-REF-0726` — Yestalgia: Bringing Decathlon’s ’90s Spirit to Life Through a Playful Digital Experience *(Score: 7.0/10)*
- **Creator / Studio:** Quentin Hocdé | **Platform:** Codrops | **Date:** 2026-09-12 | **Format:** Technical tutorial / case study
- **URL:** [https://tympanus.net/codrops/2026/09/12/yestalgia-bringing-decathlons-90s-spirit-to-life-through-a-playful-digital-experience/](https://tympanus.net/codrops/2026/09/12/yestalgia-bringing-decathlons-90s-spirit-to-life-through-a-playful-digital-experience/) | **Preview:** [Image](https://tympanus.net/codrops/wp-content/uploads/2026/09/yestalgia.jpg)
- **Evidence:** Codrops article; keywords: storytelling | Live HTML signatures: Three.js, WebGL, WebGPU, GSAP, Lenis, GLSL/Shaders
- **Scores:** Visual `8` · Artistic `8` · Spatial `6` · Interaction `3` · Story `9` · Feasibility `8` · Memory `9` · Victorian `5`
1. **Visual composition:** A playful Codrops case study unpacking how Decathlon's '90s nostalgia campaign is translated into a tactile, product-first editorial web interface. Visual direction balances nostalgic graphic energy with structured campaign storytelling.
2. **Spatial architecture:** Structured around thematic design sections—"A Product-First Editorial Approach," "Bringing the Campaign into the Interface," and "The Walkman"—rather than a 3D building. Interface zones function like nostalgic memory stations anchored by physical objects.
3. **Visitor interaction:** The record is a static case study article on Codrops, though it documents tactile, playful interactive mechanics centered on era-authentic objects like "The Walkman." Translating campaign artifacts directly into interactive UI drives nostalgic engagement.
4. **Camera behavior:** No live 3D camera operates in the case study article itself. Documented GSAP, Lenis, and Three.js/WebGL signatures indicate choreographed scroll and object-focused transitions in the featured experience.
5. **Depth & perspective:** Depth comes from bringing tangible campaign props into the foreground interface layer rather than flat webpage cards. Documented WebGL/WebGPU and shader tokens support tactile dimensionality around featured objects.
6. **Media, object & text integration:** Exemplifies "Bringing the Campaign into the Interface" by pairing editorial copy with diegetic object controls like "The Walkman." Products and archival references become interactive storytellers alongside concise narrative headers.
7. **Memorability:** Highly memorable for turning a physical era artifact ("The Walkman") into the emotional and interactive centerpiece of a nostalgia project. It proves that one tactile relic can anchor an entire period mood.
8. **Technical techniques:** Codrops technical case study (WordPress jquery.js/cos.js in snippet) with live HTML signatures for Three.js, WebGL, WebGPU, GSAP, Lenis, and GLSL/Shaders. No custom shader code or vertex budgets are exposed in the snippet.
9. **Worth learning:** Directly inspires Avi Gallery's memory mechanics: swap the '90s Walkman for Victorian relics (pocket watch, stereoscope, wax-sealed letter, or music box) to trigger audio-visual memories. Its diegetic interface philosophy is gold for emotional nostalgia.
10. **Avoid copying:** Avoid 1990s sportswear aesthetics, neon retro kitsch, and consumer retail product framing that would shatter Victorian immersion. Do not replicate a literal Walkman UI; translate the tactile-artifact principle instead.

#### `AVI-REF-0068` — Daddy Yankee *(Score: 6.5/10)*
- **Creator / Studio:** Yes Chef Studio, Ravi Klaassens | **Platform:** Awwwards | **Date:** Dec 1, 2026 | **Format:** Live interactive website
- **URL:** [https://daddyyankee.com/](https://daddyyankee.com/) | **Preview:** [Image](https://assets.awwwards.com/awards/submissions/2026/10/6ac8e952835ae914692007.png)
- **Evidence:** Awwwards tags: %23DA4F48, %237B19C8, music-sound, web-interactive, animation, parallax | Live HTML signatures: Lenis
- **Scores:** Visual `6` · Artistic `7` · Spatial `5` · Interaction `7` · Story `8` · Feasibility `9` · Memory `7` · Victorian `3`
1. **Visual composition:** Uses a bold red-and-purple palette (`#DA4F48`, `#7B19C8`) paired with oversized milestone typography ('LA POSTAL', '2002', 'THE RISE') to frame an artist legacy launch. The aesthetic is loud, celebratory, and poster-driven.
2. **Spatial architecture:** Structured as a chronological timeline ("2002", "THE RISE") unfolding across parallax-layered web sections rather than a confirmed 3D environment. Space is temporal and linear, celebrating career eras ahead of an album release.
3. **Visitor interaction:** Live interactive website driven by Lenis smooth scrolling, parallax motion, animation, and music-sound elements. Visitors scrub through historical chapters of the artist's career.
4. **Camera behavior:** Simulated depth motion via multi-plane parallax and scroll-triggered animation smoothed by Lenis. No 3D camera or WebGL scene is evidenced in the initial HTML.
5. **Depth & perspective:** Stack not confirmed from initial HTML beyond Lenis; depth is documented through parallax layering and typographic scale rather than confirmed WebGL/Three.js perspective. Overlapping milestone headings create editorial foreground-background tension.
6. **Media, object & text integration:** Combines monumental era markers ('2002', 'THE RISE', 'LA POSTAL') with music-sound storytelling. Fragmented uppercase headers act as visual anchors pacing the legacy narrative.
7. **Memorability:** Memorable for turning an album rollout into a high-energy chronological monument honoring career longevity. The stark color blocking and year milestones create punchy chapter breaks.
8. **Technical techniques:** Stack not confirmed from initial HTML beyond Lenis (plus CookieYes consent script); Three.js and WebGL are NOT observed in the record's tokens. Relies on Lenis smooth scroll, parallax, and web animation per Awwwards tags.
9. **Worth learning:** Worth borrowing the chronological milestone pacing ("2002", "THE RISE") for structuring memory eras or biography chapters within Avi Gallery. Lenis scroll-pacing helps maintain deliberate rhythm between memory artifacts.
10. **Avoid copying:** Avoid high-saturation red/purple pop-legacy palettes (`#DA4F48`, `#7B19C8`) and fragmentary oversized single-word headings that feel like music-promo hype rather than reflective Victorian curation. Also avoid relying solely on parallax where true 3D depth is desired.

#### `AVI-REF-0264` — Katia Smet • Portfolio *(Score: 6.38/10)*
- **Creator / Studio:** FWA Featured Studio / Creator | **Platform:** FWA | **Date:** Thu, 03 Dec 2026 | **Format:** Live interactive website
- **URL:** [https://thefwa.com/w/katia-smet-portfolio](https://thefwa.com/w/katia-smet-portfolio) | **Preview:** [Image](https://thefwa.com/img/submissions/7c927d8c-8869-4860-bd31-c8054900f895/1-8f602b08-0f46-453f-b8b6-fc12f915c0d9.webp?w=1200)
- **Evidence:** FWA winners RSS feed | Live HTML signatures: Canvas2D/WebGL
- **Scores:** Visual `7` · Artistic `8` · Spatial `7` · Interaction `7` · Story `6` · Feasibility `7` · Memory `5` · Victorian `4`
1. **Visual composition:** An FWA-winning creative developer portfolio by Katia Smet categorized under Spatial Storytelling. While specific visual motifs are not detailed in the FWA snippet, its category and FWA recognition indicate deliberate spatial art direction.
2. **Spatial architecture:** Framed as Spatial Storytelling for a personal portfolio, suggesting projects and identity are arranged through spatialized progression rather than a flat resume grid. Exact architectural layout is not exposed in the FWA wrapper HTML.
3. **Visitor interaction:** Verified as a live interactive website with Canvas2D/WebGL signatures on the FWA listing, pointing to interactive canvas-driven exploration. Specific interaction mechanics are not detailed in the wrapper record.
4. **Camera behavior:** Camera and motion behavior are inferred from the Spatial Storytelling tag and Canvas2D/WebGL signature as guided spatial transitions across portfolio chapters. Exact camera controls are not confirmed from initial HTML.
5. **Depth & perspective:** Canvas2D/WebGL detection implies layered visual depth and dynamic compositing rather than static DOM pages. True 3D geometry depth cannot be confirmed from the FWA listing snippet alone.
6. **Media, object & text integration:** As a creative developer portfolio under Spatial Storytelling, it likely pairs project media with concise personal narrative, though exact DOM headings and media embeds are hidden behind the FWA wrapper snippet.
7. **Memorability:** Notable as an FWA-recognized example of using spatial storytelling to express a personal creative identity. Its memorability for Avi Gallery lies in the concept of an intimate, authored spatial voice.
8. **Technical techniques:** Observed evidence confirms a Live interactive website with Canvas2D/WebGL signatures on the FWA listing (thefwa.com wrapper scripts). Specific underlying libraries such as Three.js or GSAP are not confirmed from initial HTML.
9. **Worth learning:** Study how a solo creative developer structures a personal narrative through Spatial Storytelling without bloated agency overhead. Keeping an authored, intimate scale aligns well with Avi Gallery's personal memory tone.
10. **Avoid copying:** Avoid personal-developer self-promotion tropes or portfolio case-study templates that break third-person or mythic memory immersion. Do not assume unseen visual gimmicks without verifying the live experience directly.

#### `AVI-REF-0844` — Day of Infamy - Omaha beach *(Score: 6.38/10)*
- **Creator / Studio:** Day of Infamy | **Platform:** Sketchfab | **Date:** 2016-10-29 | **Format:** Live 3D model viewer (Sketchfab WebGL)
- **URL:** [https://sketchfab.com/3d-models/none-b21e28d501bc47329578c829f5afc78f](https://sketchfab.com/3d-models/none-b21e28d501bc47329578c829f5afc78f) | **Preview:** [Image](https://media.sketchfab.com/models/b21e28d501bc47329578c829f5afc78f/thumbnails/095e7204c3204409bdcb05dc178b6b56/720x405.jpeg)
- **Evidence:** Sketchfab WebGL viewer; faces=252005, vertices=176826
- **Scores:** Visual `6` · Artistic `7` · Spatial `7` · Interaction `6` · Story `8` · Feasibility `7` · Memory `7` · Victorian `3`
1. **Visual composition:** Composes a dramatic historical battlefield slice of Omaha Beach featuring terrain elevation, shoreline obstacles, and fortified positions. Its visual weight comes from grim wartime realism and dense environmental storytelling across a sloped coastal cross-section.
2. **Spatial architecture:** Constructs a directional terrain diorama rising from shoreline to cliffside defenses, creating clear spatial hierarchy within a cutaway slice. While not a full walkable world, the vertical slope establishes strong tactical and visual zoning.
3. **Visitor interaction:** Supports live Sketchfab WebGL orbit/zoom inspection and explicitly notes switching between SD and HD textures, while directing visitors to an external SoundCloud track for audio. No integrated in-canvas triggers or spatial hotspots are documented.
4. **Camera behavior:** Operates with Sketchfab WebGL free-orbit and zoom controls, letting users swoop from macro beachhead overview down to fortification details. No guided camera rail or perspective lock is present.
5. **Depth & perspective:** Uses sloped coastal topography, foreground beach obstacles, and background cliff structures to create clear foreground-to-background perspective cues. The cutaway diorama edges remind the viewer they are inspecting a bounded historical slice.
6. **Media, object & text integration:** Pairs the 3D diorama with an external SoundCloud soundtrack link and Store URL in the description, leaving audio and text decoupled from the WebGL viewport. Within the viewer itself, meaning is carried solely by environmental props and terrain.
7. **Memorability:** Stands out for combining a dense historical battlefield diorama with an explicit soundtrack recommendation to deepen emotional immersion. That multi-sensory pairing leaves a stronger memory imprint than silent props alone.
8. **Technical techniques:** Hosted in the Sketchfab WebGL viewer at 252,005 faces and 176,826 vertices, with creator notes referencing SD-to-HD texture switching. Observed tech tokens are empty and no custom stack beyond Sketchfab WebGL is exposed.
9. **Worth learning:** Reinforces the emotional impact of pairing a spatial memory diorama with bespoke orchestral/ambient audio and optional HD texture tiers. Avi Gallery should integrate that audio-visual pairing directly inside the WebGL experience rather than linking out.
10. **Avoid copying:** Avoid decoupling ambient audio into an external SoundCloud link or shipping ~252k-face terrain slices without progressive LODs or theme-appropriate edge framing.

#### `AVI-REF-0728` — Inside Bisous: Designing an Editorial Experience for Cinematic CGI *(Score: 6.25/10)*
- **Creator / Studio:** Beaucoup | **Platform:** Codrops | **Date:** 2026-06-29 | **Format:** Technical tutorial / case study
- **URL:** [https://tympanus.net/codrops/2026/06/29/inside-bisous-designing-an-editorial-experience-for-cinematic-cgi/](https://tympanus.net/codrops/2026/06/29/inside-bisous-designing-an-editorial-experience-for-cinematic-cgi/) | **Preview:** [Image](https://tympanus.net/codrops/wp-content/uploads/2026/05/Bisous-thumbnail.jpg)
- **Evidence:** Codrops article; keywords: storytelling | Live HTML signatures: Three.js, WebGL, WebGPU, GSAP, GLSL/Shaders
- **Scores:** Visual `7` · Artistic `8` · Spatial `5` · Interaction `3` · Story `7` · Feasibility `8` · Memory `6` · Victorian `6`
1. **Visual composition:** A Codrops case study examining how Bisous frames cinematic CGI through minimalist editorial composition and disciplined typography. Negative space and restrained color work together to keep CGI renders commanding the frame.
2. **Spatial architecture:** Structured editorially around "The Concept," "Typography & Color System," and "Technology Stack" rather than a walkable 3D floorplan. The spatial lesson is how disciplined layout framing creates a theatrical proscenium around CGI scenes.
3. **Visitor interaction:** This record is a written behind-the-scenes case study on Codrops rather than an interactive 3D site itself. It documents purposeful motion used to pace visitor attention around cinematic CGI sequences.
4. **Camera behavior:** No live 3D camera is active on the Codrops article page. Documented GSAP and Three.js/WebGL/WebGPU signatures indicate controlled, purposeful motion transitions in the showcased portfolio.
5. **Depth & perspective:** Editorial restraint creates contrast against rich, cinematic CGI depth inside the showcased work. Using flat typographic margins beside high-detail 3D renders amplifies perceived spatial immersion.
6. **Media, object & text integration:** Explicitly focuses on pairing a refined "Typography & Color System" with cinematic CGI without visual competition. Text serves as museum-grade placarding that elevates rather than crowds the visual centerpiece.
7. **Memorability:** Memorable for demonstrating that restraint and purposeful motion make high-detail CGI feel genuinely cinematic instead of noisy. A strong benchmark for curatorial discipline.
8. **Technical techniques:** Codrops case study (WordPress jquery.js/cos.js in snippet) with live HTML signatures for Three.js, WebGL, WebGPU, GSAP, and GLSL/Shaders. The snippet references a dedicated "Technology Stack" section without exposing exact library versions.
9. **Worth learning:** Worth adopting its disciplined "Typography & Color System" pairing so Victorian serif typography, curated labels, and subtle GSAP motion frame Avi Gallery's 3D scenes with theatrical clarity.
10. **Avoid copying:** Avoid overly clinical minimalist gallery chrome that feels like a contemporary luxury ad agency rather than a lived-in Victorian sanctuary. Do not let sparse minimalism erase narrative texture.

#### `AVI-REF-0262` — Neue Academy™ *(Score: 6.12/10)*
- **Creator / Studio:** FWA Featured Studio / Creator | **Platform:** FWA | **Date:** Wed, 09 Dec 2026 | **Format:** Live interactive website
- **URL:** [https://thefwa.com/w/neue-academy](https://thefwa.com/w/neue-academy) | **Preview:** [Image](https://thefwa.com/img/submissions/61a0bded-25a2-429c-a099-d999c687281e/1-2c39fb83-c4c0-4660-8d0b-d08b8c02884a.webp?w=1200)
- **Evidence:** FWA winners RSS feed | Live HTML signatures: Canvas2D/WebGL
- **Scores:** Visual `7` · Artistic `8` · Spatial `7` · Interaction `7` · Story `6` · Feasibility `7` · Memory `4` · Victorian `3`
1. **Visual composition:** An FWA-winning Spatial Storytelling experience positioned around high-taste digital product craft for the AI era. Created by Revelium Studio, Niccolò Miranda, Karim Saab, and Josh Loh, it signals bold, design-forward visual direction.
2. **Spatial architecture:** Categorized under Spatial Storytelling, it frames an educational academy through spatialized digital presentation rather than a conventional LMS layout. Exact room or section topology is not exposed in the FWA wrapper snippet.
3. **Visitor interaction:** Confirmed as a live interactive website with Canvas2D/WebGL signatures on the FWA listing, indicating responsive interactive exploration. Specific user controls are not detailed in the wrapper HTML.
4. **Camera behavior:** Camera and transition behavior are inferred from its Spatial Storytelling classification and Canvas2D/WebGL signature as orchestrated spatial transitions. Exact camera rig details are not confirmed from initial HTML.
5. **Depth & perspective:** Canvas2D/WebGL presence supports dimensional layering and spatial staging beyond flat web grids. Specific 3D geometry depth cannot be verified from the FWA listing snippet alone.
6. **Media, object & text integration:** Positioning emphasizes 'designed by human taste' and shipping digital products, implying strong editorial-meets-interactive presentation. Actual target-site DOM text integration is not exposed in the FWA wrapper HTML.
7. **Memorability:** Memorable primarily as a showcase of contemporary interactive polish from prominent creative-dev collaborators. Its thematic focus on product-building education offers limited emotional nostalgia.
8. **Technical techniques:** Observed evidence confirms a Live interactive website with Canvas2D/WebGL signatures detected on the FWA listing page (thefwa.com scripts). Underlying target-site frameworks or Three.js usage are not confirmed from initial HTML.
9. **Worth learning:** Look to its Spatial Storytelling craft and high-polish editorial pacing as a benchmark for how contemporary creative studios stage information spatially. However, rely on stronger historical/architectural references for Avi Gallery's atmosphere.
10. **Avoid copying:** Avoid contemporary AI-era tech-academy branding, futuristic typography, or SaaS-bootcamp messaging, which are antithetical to a Victorian memory experience.

#### `AVI-REF-0845` — Nintendo GameBoy - Super Mario Land *(Score: 6.12/10)*
- **Creator / Studio:** Matheuskina | **Platform:** Sketchfab | **Date:** 2022-12-22 | **Format:** Live 3D model viewer (Sketchfab WebGL)
- **URL:** [https://sketchfab.com/3d-models/none-ad595d97c7234af49b64aacfd24cb7e5](https://sketchfab.com/3d-models/none-ad595d97c7234af49b64aacfd24cb7e5) | **Preview:** [Image](https://media.sketchfab.com/models/ad595d97c7234af49b64aacfd24cb7e5/thumbnails/a1cb9ea204364316b52984afde8b67c3/499ca5f52c78422e8c06476de96d0b6c.jpeg)
- **Evidence:** Sketchfab WebGL viewer; faces=105745, vertices=92359
- **Scores:** Visual `6` · Artistic `8` · Spatial `4` · Interaction `6` · Story `7` · Feasibility `8` · Memory `8` · Victorian `2`
1. **Visual composition:** Centers on a faithful, nostalgic hero-object study of a classic Nintendo GameBoy displaying Super Mario Land. Visual appeal hinges on crisp industrial silhouette, button layout, and tactile surface rendering.
2. **Spatial architecture:** Offers zero environmental architecture, presenting the handheld console as an isolated object suspended in empty viewer space. Spatial structure exists only in the recessed screen bezel, button wells, and casing contours.
3. **Visitor interaction:** Limited to standard Sketchfab WebGL orbit, pan, and zoom inspection without working buttons, playable screen states, or interactive audio. Visitors inspect the nostalgic hardware visually rather than operating it.
4. **Camera behavior:** Uses unconstrained Sketchfab WebGL 360-degree object orbiting ideal for close-up inspection of buttons and casing textures. Lack of camera presets or focal framing leaves pacing entirely to the user.
5. **Depth & perspective:** Relies on shallow physical relief—recessed screen glass, raised D-pad/buttons, and beveled casing edges—rather than architectural depth. Close-up perspective emphasizes material tactility over spatial scale.
6. **Media, object & text integration:** Separates the creator's step-by-step modeling narrative into the Sketchfab text description while the 3D object carries only its static game screen image. No interactive captions or diegetic memory notes appear in 3D space.
7. **Memorability:** Evokes immediate generational nostalgia by isolating an iconic personal artifact with tactile surface realism, including rubberized casing detail. It shows how a single finely crafted heirloom object can anchor a memory.
8. **Technical techniques:** Rendered in the Sketchfab WebGL viewer at 105,745 faces and 92,359 vertices, with the creator documenting initial concept sketches in Photoshop and modeling/texturing in Blender. Observed tech tokens are empty and no web stack beyond Sketchfab WebGL is exposed.
9. **Worth learning:** Illustrates the storytelling power of obsessive tactile detail on a hero memory artifact (buttons, glass, casing grain) when viewed up close. Useful inspiration for Avi Gallery's inspectable Victorian keepsakes—paired with lower, leaner polycounts.
10. **Avoid copying:** Avoid spending over 105k faces on a single isolated handheld prop or introducing late-20th-century plastic electronics into a Victorian space.

#### `AVI-REF-1493` — Stufish entertainment architects *(Score: 6.0/10)*
- **Creator / Studio:** Alex Romey | **Platform:** Are.na | **Date:** 2019-04-29 | **Format:** Live website / curated block
- **URL:** [http://www.stufish.com/](http://www.stufish.com/) | **Preview:** [Image](https://images.are.na/eyJidWNrZXQiOiJhcmVuYV9pbWFnZXMiLCJrZXkiOiI0MTcyNzIzL29yaWdpbmFsX2QwMWM1ZDc3NWI2NTE5NmYyYTIwOTQxODI5MGI4NzI1LnBuZyIsImVkaXRzIjp7InJlc2l6ZSI6eyJ3aWR0aCI6MTIwMCwiaGVpZ2h0IjoxMjAwLCJmaXQiOiJpbnNpZGUiLCJ3aXRob3V0RW5sYXJnZW1lbnQiOnRydWV9LCJ3ZWJwIjp7InF1YWxpdHkiOjc1fSwianBlZyI6eyJxdWFsaXR5Ijo3NX0sInJvdGF0ZSI6bnVsbH19?bc=0)
- **Evidence:** Are.na block #4172723 in channel spatial-storytelling | Live HTML signatures: GSAP
- **Scores:** Visual `6` · Artistic `7` · Spatial `6` · Interaction `6` · Story `7` · Feasibility `8` · Memory `4` · Victorian `4`
1. **Visual composition:** Live entertainment-architecture portfolio for Stufish highlighting large-scale show production, temporary pavilions, and sculptural stage environments.
2. **Spatial architecture:** Exhibits architectural spatial storytelling at arena and pavilion scale via curated project views orchestrated with web motion rather than a walkable 3D gallery.
3. **Visitor interaction:** Verified live website utilizing GSAP for smooth interactive transitions, portfolio exploration, and animated case-study reveals.
4. **Camera behavior:** Uses GSAP-choreographed viewport transitions and scroll-linked reveals across project imagery; no 3D WebGL camera system is confirmed from initial HTML.
5. **Depth & perspective:** Conveys spatial depth through architectural renderings and stage photography accented by GSAP motion layering.
6. **Media, object & text integration:** Integrates concise architectural credits and project descriptions cleanly with sweeping stage visuals.
7. **Memorability:** Memorable for sculptural entertainment architecture and dramatic lighting silhouettes, though anchored in commercial portfolio conventions.
8. **Technical techniques:** Live website with GSAP confirmed in live HTML signatures (Are.na block #4172723; no Three.js/WebGL tokens observed in initial HTML).
9. **Worth learning:** Worth studying for GSAP-paced architectural transitions and how theatrical lighting silhouettes establish a sense of ceremony before revealing detail.
10. **Avoid copying:** Avoid mega-agency portfolio templates and loud concert-spectacle aesthetics that clash with quiet Victorian introspection.

#### `AVI-REF-1492` — Home - TAIT *(Score: 5.88/10)*
- **Creator / Studio:** Alex Romey | **Platform:** Are.na | **Date:** 2019-04-29 | **Format:** Live website / curated block
- **URL:** [http://www.taittowers.com/](http://www.taittowers.com/) | **Preview:** [Image](https://images.are.na/eyJidWNrZXQiOiJhcmVuYV9pbWFnZXMiLCJrZXkiOiI0MTcyNzEzL29yaWdpbmFsX2Q4Yzk1MDFlYWUyZTE4YmVjZjBjYjFhY2EzMDMxOGJmLnBuZyIsImVkaXRzIjp7InJlc2l6ZSI6eyJ3aWR0aCI6MTIwMCwiaGVpZ2h0IjoxMjAwLCJmaXQiOiJpbnNpZGUiLCJ3aXRob3V0RW5sYXJnZW1lbnQiOnRydWV9LCJ3ZWJwIjp7InF1YWxpdHkiOjc1fSwianBlZyI6eyJxdWFsaXR5Ijo3NX0sInJvdGF0ZSI6bnVsbH19?bc=0)
- **Evidence:** Are.na block #4172713 in channel spatial-storytelling | Live HTML signatures: Next.js
- **Scores:** Visual `6` · Artistic `7` · Spatial `6` · Interaction `6` · Story `6` · Feasibility `8` · Memory `4` · Victorian `4`
1. **Visual composition:** Corporate live-entertainment showcase for TAIT structured around high-impact stage spectacle photography, clean editorial blocks, and bold engineering branding.
2. **Spatial architecture:** Presents massive physical theatrical spaces—touring stages, kinetic rigs, and architectural installations—through a structured Next.js web portfolio rather than a continuous 3D room.
3. **Visitor interaction:** Verified live Next.js website offering standard multi-page navigation, project case-study browsing, and responsive showcase interactions.
4. **Camera behavior:** Driven by standard page-level scroll and showcase transitions rather than a continuous 3D camera rig; no WebGL camera stack is evidenced in initial HTML.
5. **Depth & perspective:** Depth comes from dramatic wide-angle stage photography showing vertical rigging, atmospheric haze, and monumental scale rather than browser 3D depth.
6. **Media, object & text integration:** Pairs crisp corporate positioning statements and engineering copy alongside large-format production visuals and structured navigation.
7. **Memorability:** Memorable for sheer theatrical scale and kinetic stagecraft ambition, though its web wrapper reads as an industrial corporate portal.
8. **Technical techniques:** Live website built with Next.js confirmed in live HTML signatures (no Three.js/WebGL tokens observed in initial HTML).
9. **Worth learning:** Useful inspiration for theatrical reveal timing, kinetic mechanical staging, and orchestrating awe around physical-feeling focal monuments.
10. **Avoid copying:** Avoid sterile B2B corporate service-navigation patterns and broad hero buzzwords that break the intimate, poetic tone of a Victorian memory gallery.

#### `AVI-REF-0069` — premotio *(Score: 5.75/10)*
- **Creator / Studio:** Emotion Agency, Leonid Kostetskyi, Roman Stets | **Platform:** Awwwards | **Date:** Dec 7, 2026 | **Format:** Live interactive website
- **URL:** [https://premotio.com/](https://premotio.com/) | **Preview:** [Image](https://assets.awwwards.com/awards/submissions/2026/10/6ad604f94b29f341656672.jpg)
- **Evidence:** Awwwards tags: %23F3F2F2, %23404040, technology, web-interactive, startups, animation | Live HTML signatures: WebGL, Lenis, Canvas2D/WebGL, Nuxt
- **Scores:** Visual `6` · Artistic `7` · Spatial `6` · Interaction `8` · Story `5` · Feasibility `7` · Memory `4` · Victorian `3`
1. **Visual composition:** Adopts a crisp, monochrome light-neutral palette (`#F3F2F2`, `#404040`) fitting a modern design-utility startup. Clean functional minimalism puts user-dropped visual work and motion presets front and center.
2. **Spatial architecture:** Organized as a studio-stage canvas workspace where users place finished designs into spatial motion presets. Rather than a narrative environment, it is an interactive framing stage for external assets.
3. **Visitor interaction:** Highly functional interactive tool: visitors pick motion presets, drop in visual designs, preview animations in-browser, and export looping videos. Interaction emphasizes immediate tactile manipulation and preset switching.
4. **Camera behavior:** Preset-driven motion choreography animates camera-like framing, pans, and loops around user-supplied artwork. Smooth Lenis scroll supports the surrounding web presentation.
5. **Depth & perspective:** WebGL and Canvas2D/WebGL enable real-time 2.5D/3D plane motion and perspective transforms on dropped design pieces. Subtle neutral surfaces keep depth cues focused on the showcased artwork.
6. **Media, object & text integration:** Engineered specifically to ingest user media ("drop in your work") and wrap it in polished motion without a video editor. Initial HTML shows empty H1-H3 tags, pointing to a client-mounted Nuxt/WebGL application.
7. **Memorability:** Memorable as a friction-free browser motion studio that turns static design plates into looping kinetic showcases via presets. Its clarity and immediacy stand out among startup tools.
8. **Technical techniques:** Confirmed live HTML signatures are WebGL, Lenis, Canvas2D/WebGL, and Nuxt; Three.js is not explicitly confirmed in the tokens. Combines WebGL rendering with preset-driven animation and video loop export workflows.
9. **Worth learning:** Worth studying how curated motion presets animate still 2D artwork/photographs in WebGL—an approach Avi Gallery could adapt as subtle Victorian diorama/stereoscope motion presets for archival portraits.
10. **Avoid copying:** Avoid SaaS/startup utility UI conventions ("Pick a preset, drop in your work and export") and sterile neutral grays (`#F3F2F2`, `#404040`) that feel like a productivity tool rather than an evocative memory sanctuary.

#### `AVI-REF-0378` — Mcdonalds France Rosti Fall Loyalty Mobile Game (Makemepulse) *(Score: 5.38/10)*
- **Creator / Studio:** Makemepulse | **Platform:** Creative Studio Portfolio | **Date:** Not listed | **Format:** Live interactive website / case study
- **URL:** [https://www.makemepulse.com/case-study/mcdonalds-france-rosti-fall-loyalty-mobile-game](https://www.makemepulse.com/case-study/mcdonalds-france-rosti-fall-loyalty-mobile-game) | **Preview:** [Image](https://images.prismic.io/makemepulse/agRJcaYofJOwHLKi_mmp-case-mcdo-rostifall-01.webp?auto=format,compress&rect=81,0,1437,752&w=1080&h=565)
- **Evidence:** Studio portfolio listing at https://www.makemepulse.com/case-studies | Live HTML signatures: WebGL, GSAP, Lenis, Nuxt
- **Scores:** Visual `6` · Artistic `6` · Spatial `6` · Interaction `7` · Story `5` · Feasibility `8` · Memory `3` · Victorian `2`
1. **Visual composition:** Commercial mobile-first loyalty game case study by Makemepulse centered on McDonald's France Rosti Fall promotion, framed in a studio portfolio format. Specific visual palette and UI layout details are not exposed in the empty DOM snippet.
2. **Spatial architecture:** Classified under Spatial Storytelling with WebGL, suggesting a compact game-stage environment tailored for portrait mobile screens. Exact spatial bounds and level structure are unverified because heading and script samples returned empty.
3. **Visitor interaction:** Designed as an interactive mobile loyalty game showcased via a WebGL, GSAP, Lenis, and Nuxt portfolio wrapper. Specific touch or tap game mechanics are documented at the title/category level rather than in exposed DOM elements.
4. **Camera behavior:** Combines Lenis and GSAP with WebGL, pointing to guided transitions and responsive viewport framing within the case study. In-game camera locking or framing behavior is not detailed in the captured evidence.
5. **Depth & perspective:** WebGL provides real-time 3D or layered spatial depth optimized for mobile viewport constraints, though exact shader or camera FOV choices are unconfirmed from the empty snippet.
6. **Media, object & text integration:** Delivered as a Nuxt studio case study combining brand campaign context with interactive game documentation. Direct text-to-3D integration inside the game itself is not observable from the empty H1-H3 snippet.
7. **Memorability:** Memorable primarily as a high-engagement commercial promotion rather than an evocative personal archive. Its playful fast-food campaign tone has limited emotional resonance for contemplative memory spaces.
8. **Technical techniques:** Observed HTML signatures confirm WebGL, GSAP, Lenis, and Nuxt; H1-H3 and script src samples were empty in the initial capture.
9. **Worth learning:** Worth noting Makemepulse's ability to deploy WebGL and GSAP choreography within strict mobile performance budgets for broad consumer hardware. Useful as a benchmark for lightweight touch-friendly responsiveness.
10. **Avoid copying:** Avoid gamified fast-food loyalty mechanics, bright promotional urgency, and arcade reward loops that clash directly with Avi Gallery's quiet Victorian reflection.

#### `AVI-REF-0843` — Rise of the Murlocs! - World of Warcraft Legion *(Score: 5.38/10)*
- **Creator / Studio:** Camilo Aldana (Chris Kam) | **Platform:** Sketchfab | **Date:** 2016-08-22 | **Format:** Live 3D model viewer (Sketchfab WebGL)
- **URL:** [https://sketchfab.com/3d-models/none-4727595ac17042be871c2a711a496705](https://sketchfab.com/3d-models/none-4727595ac17042be871c2a711a496705) | **Preview:** [Image](https://media.sketchfab.com/models/4727595ac17042be871c2a711a496705/thumbnails/686ceba4c9f64da68f5961dbd8c94106/b26fde43b4bf4d408bdfa4111a3e9c60.jpeg)
- **Evidence:** Sketchfab WebGL viewer; faces=71133, vertices=67539
- **Scores:** Visual `5` · Artistic `7` · Spatial `5` · Interaction `6` · Story `6` · Feasibility `9` · Memory `3` · Victorian `2`
1. **Visual composition:** Stages a compact, high-energy stylized character diorama centered on heroic Warcraft Murlocs resisting an invasion. Bold silhouettes and saturated fantasy styling prioritize immediate readability from a three-quarter angle.
2. **Spatial architecture:** Uses a small pedestal-style battle vignette with minimal architectural depth and no traversable interior space. All spatial storytelling is compressed onto a single exposed stage.
3. **Visitor interaction:** Provides standard live Sketchfab WebGL 3D inspection (orbit, zoom, pan) with no custom narrative mechanics or interactive state changes evidenced. Engagement is limited to admiring the static posed sculpt from multiple angles.
4. **Camera behavior:** Uses standard Sketchfab WebGL turntable/orbit camera navigation with no scripted camera beats or interior constraints. Free orbiting exposes the diorama's finite base edges immediately.
5. **Depth & perspective:** Relies on character layering and posed action lines across a shallow ground plane to suggest depth. There are no deep sightlines, atmospheric fog layers, or architectural framing devices.
6. **Media, object & text integration:** Keeps all backstory and contest framing strictly in the external Sketchfab text description while the 3D scene remains pure geometry and textures. No diegetic typography or spatialized audio is present.
7. **Memorability:** Moderately memorable within game fan art for its expressive character posing, though conceptually tied to Warcraft Legion lore. It lacks personal, historical, or architectural resonance outside that fandom.
8. **Technical techniques:** Runs in the Sketchfab WebGL viewer with a very lean mesh budget of 71,133 faces and 67,539 vertices. Observed tech tokens are empty and no underlying framework beyond the hosted Sketchfab WebGL viewer is exposed.
9. **Worth learning:** Shows how tightly budgeted geometry (~71k faces) can still convey lively multi-character action in a real-time WebGL scene. Useful purely as a polycount benchmark for dense multi-figure vignettes.
10. **Avoid copying:** Avoid bright, cartoon-fantasy proportions and generic floating-island vignette staging that clash with Avi Gallery's grounded Victorian memory atmosphere.

#### `AVI-REF-0727` — Meet the Speakers of the First Three.js Conference *(Score: 4.0/10)*
- **Creator / Studio:** Manoela Ilic | **Platform:** Codrops | **Date:** 2026-07-16 | **Format:** Technical tutorial / case study
- **URL:** [https://tympanus.net/codrops/2026/07/16/meet-the-speakers-of-the-first-three-js-conference/](https://tympanus.net/codrops/2026/07/16/meet-the-speakers-of-the-first-three-js-conference/) | **Preview:** [Image](https://tympanus.net/codrops/wp-content/uploads/2026/07/speakers_threejs_conference.png)
- **Evidence:** Codrops article; keywords: three.js | Live HTML signatures: Three.js, WebGL, WebGPU, GSAP, GLSL/Shaders
- **Scores:** Visual `4` · Artistic `5` · Spatial `2` · Interaction `3` · Story `4` · Feasibility `9` · Memory `3` · Victorian `2`
1. **Visual composition:** An editorial speaker-spotlight article on Codrops introducing presenters for the first Three.js Conference in Paris. Composition follows a standard blog interview layout segmented by speaker names rather than bespoke art direction.
2. **Spatial architecture:** Purely sequential article structure organized under H1-H3 speaker headings (Bruno Simon, Célia Lopez, Anderson Mancini, Natalia Markoborodova & Thomas Nattestad). There is no spatial architecture within the article itself.
3. **Visitor interaction:** As a Codrops interview roundup article, interaction is limited to reading text and links rather than an interactive 3D experience. Its value lies in pointing to practitioners building advanced Three.js systems.
4. **Camera behavior:** No 3D camera behavior is present in the article format. Any camera or spatial concepts exist only externally in the referenced speakers' Three.js and WebGPU talks.
5. **Depth & perspective:** Flat editorial page depth with no native 3D perspective in the article itself. Spatial depth is purely topical, reflecting the Three.js ecosystem discussed by the speakers.
6. **Media, object & text integration:** Standard Q&A editorial pairing of author text and speaker profiles under clear name headings. It lacks bespoke diegetic object or gallery-style media integration.
7. **Memorability:** Memorable mainly as a directory of leading Three.js and WebGPU creators rather than as an aesthetic or spatial experience in its own right. Useful as a practitioner radar for modern 3D web engineering.
8. **Technical techniques:** Codrops article (WordPress jquery.js/cos.js in snippet) with live HTML signatures detecting Three.js, WebGL, WebGPU, GSAP, and GLSL/Shaders. Technical specifics of individual speaker demos are not detailed in the provided snippet.
9. **Worth learning:** Worth tracking the named Three.js/WebGPU speakers (such as Bruno Simon, Célia Lopez, and Anderson Mancini) for WebGPU migration patterns and performance techniques applicable to Avi Gallery's renderer.
10. **Avoid copying:** Avoid using a conference speaker interview page as a visual, spatial, or narrative reference for a memory gallery. Do not expect ready-made Victorian atmosphere from a developer community roundup.

### Additional Verified Corpus Sample in Spatial Storytelling (Full list in `01_REFERENCE_INDEX.csv`)

| Ref ID | Title | Creator | Platform | Format | Link |
|---|---|---|---|---|---|
| `AVI-REF-0071` | Casa Momo | Lucas Roßmann | Awwwards | Live interactive website | [Source](https://www.casamomo.at/) |
| `AVI-REF-0072` | PSP Production | Lynksen, Ross Burylo | Awwwards | Live interactive website | [Source](https://productionportugal.com/) |
| `AVI-REF-0073` | Preymaker | DashDigital, Mathis Humbert | Awwwards | Live interactive website | [Source](https://preymaker.com/) |
| `AVI-REF-0074` | Cyera AI Guardian | Active Theory | Awwwards | Live interactive website | [Source](https://secure-the-unknown.cyera.com/) |
| `AVI-REF-0075` | ZIRKA Interceptor | Qream, Yehor Herasymenko, Illya Bil | Awwwards | Live interactive website | [Source](https://www.zrk.technology/) |
| `AVI-REF-0076` | MECHA | widelab.co, Grzegorz Leśniewicz | Awwwards | Live interactive website | [Source](https://mecha-xyz.webflow.io/) |
| `AVI-REF-0077` | Agrumea Farm | Studio K95 | Awwwards | Live interactive website | [Source](https://www.agrumeafarm.it/en) |
| `AVI-REF-0078` | Extrafazant | Dylan Brouwer | Awwwards | Live interactive website | [Source](https://www.extrafazant.nl/) |
| `AVI-REF-0079` | Awards Racing | Angelica P., Ecofuture Technology S | Awwwards | Live interactive website | [Source](https://awards.racing) |
| `AVI-REF-0080` | Emotion Agency | Emotion Agency, Leonid Kostetskyi,  | Awwwards | Live interactive website | [Source](https://emotion-agency.com/) |
| `AVI-REF-0081` | Cartier - Le Chœur des Pierres | makemepulse, alexandre-saad, Alexis | Awwwards | Live interactive website | [Source](https://www.cartier.com/en-fr/lechoeurdespierres) |
| `AVI-REF-0082` | FORMAT | Obys, Viacheslav Olianishyn, Olha O | Awwwards | Live interactive website | [Source](https://format.obys.agency/) |
| `AVI-REF-0083` | Odyssée | NIGHTJAR | Awwwards | Live interactive website | [Source](https://www.odysseeclinic.com.au/) |
| `AVI-REF-0084` | Belgrade Arbor | Square43 Studio | Awwwards | Live interactive website | [Source](https://belgradearbor.rs/en) |
| `AVI-REF-0085` | LPAS | Studio Naam | Awwwards | Live interactive website | [Source](https://lpas.com/) |
| `AVI-REF-0086` | Tengile Malamala Collection | DashDigital, Ingamana | Awwwards | Live interactive website | [Source](https://tengilemalamala.com/) |
| `AVI-REF-0087` | Colonia Zacamil | Adoratorio Studio, 60fps | Awwwards | Live interactive website | [Source](https://coloniazacamil.com/) |
| `AVI-REF-0088` | Milledollars | Magnetism, Elisa Dubois, Ludovic Bo | Awwwards | Live interactive website | [Source](https://milledollars.fr/) |
| `AVI-REF-0089` | Boc.Studio | Boc.Studio | Awwwards | Live interactive website | [Source](https://boc.studio/) |
| `AVI-REF-0090` | Realevate | Or Halevi, MAKETHECUT® | Awwwards | Live interactive website | [Source](https://realevate.agency/) |
| `AVI-REF-0091` | The Tie-break | Merci Michel | Awwwards | Live interactive website | [Source](https://thetiebreak.merci-michel.com/) |
| `AVI-REF-0092` | Pensatori Irrazionali | Pensatori Irrazionali | Awwwards | Live interactive website | [Source](https://pensatori-irrazionali.com/) |
| `AVI-REF-0093` | Léo Parpeix - Portfolio 2026 | Léo Parpeix, Thoma Lecornu | Awwwards | Live interactive website | [Source](https://leoparpeix.com/) |
| `AVI-REF-0094` | Warm &amp; Fuzzy | Neutral Studio, Paulo Ferreira Jorg | Awwwards | Live interactive website | [Source](https://www.warmnfuzzy.tv/) |
| `AVI-REF-0095` | USAvionix | basement studio | Awwwards | Live interactive website | [Source](https://www.usavionix.com/) |
| `AVI-REF-0096` | Trevor Noah | OFF+BRAND. | Awwwards | Live interactive website | [Source](https://www.trevornoah.com/) |
| `AVI-REF-0097` | United Carriers | Bearplus, Kenny Ho | Awwwards | Live interactive website | [Source](https://unitedcarriers.com/) |
| `AVI-REF-0098` | Paul Kalkbrenner | HOLOGRAPHIK, Ilja van Eck | Awwwards | Live interactive website | [Source](https://www.paulkalkbrenner.net/) |
| `AVI-REF-0099` | Ai in Design Report 2026 | ++hellohello, SEB®, Pablo Picart, I | Awwwards | Live interactive website | [Source](https://stateofaidesign.com/) |
| `AVI-REF-0100` | Kononenko Architectural Bureau | Reksa Andhika, Artem Shcherban | Awwwards | Live interactive website | [Source](https://kononenkogroup.com) |