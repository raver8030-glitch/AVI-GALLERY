# Interaction Patterns & Tactile Rituals Across the Corpus

> **Research Scope:** Synthesis of interaction mechanics, camera choreography, tactile artifact rituals, and failure modes across **160 deeply inspected references** and **841 HTTP-verified live web/WebGL/3D experiences** drawn from the **1,780-reference deduplicated corpus** (`1,907` raw discovered).
> **Target Application:** Architectural and UX specification for **Avi Gallery** (Victorian 3D Memory Sanctuary).

---

## 1. Epistemic Scope & Verification Methodology

All findings in this deliverable are grounded strictly in verifiable HTTP/HTML source inspection, official museum API records, Three.js example source code, and structured curatorial metadata captured in [01_REFERENCE_INDEX.csv](./01_REFERENCE_INDEX.csv).

**Live Browser Interaction Disclosure:** Zero (`0`) live websites were interacted with inside a live Chrome DevTools session (`live_websites_interacted_via_chrome = 0`) because Chrome DevTools remote debugging was disabled in the inspection environment. Consequently, runtime behaviors for the **841** live web/WebGL/3D experiences are established via **HTTP 200 verification and HTML/script/asset source inspection** (`references_verified_http200_or_api = 1,684`; `references_listing_verified_target_blocked = 96`), supplemented by full source code inspection on Three.js examples and documented case-study breakdowns. Where wrapper listings (such as FWA showcase pages or bundled Astro/Nuxt entry HTML) obscure internal rig parameters, camera internals are explicitly marked as inferred from documented descriptions rather than directly observed in client bundles.

### 1.1 Corpus Verification & Technology Baseline

| Metric / Signal | Verified Count | Share of Corpus (`1,780` Unique) | Analytical Implication for Interaction Design |
|---|---:|---:|---|
| **References Discovered (Raw)** | `1,907` | — | Multi-platform sweep across galleries, code labs, 3D repositories, and museum APIs |
| **References Unique (Deduplicated)** | `1,780` | `100.0%` | Canonical deduplicated index ([01_REFERENCE_INDEX.csv](./01_REFERENCE_INDEX.csv)) |
| **Verified HTTP 200 or Official API** | `1,684` | `94.6%` | High primary-source reliability across live sites, Sketchfab, Three.js, V&A, CMA, Wikimedia |
| **Listing-Verified / Target Blocked** | `96` | `5.4%` | Edge/bot-protected targets where showcase listings were verified without target payload |
| **Deeply Inspected (8-Axis Rubric)** | `160` | `9.0%` | Scored across Artistic, Interaction, Memory, Spatial, Storytelling, Feasibility, Victorian Fit, Originality |
| **Live Web / 3D Verified via HTTP Source** | `841` | `47.2%` | Combines live websites (`388`), studio case studies (`67`), listings (`28`), WebGL/WebGPU (`201`), Sketchfab (`151`), and curated web blocks (`98` live blocks; overlapping format taxonomy) |
| **Live Websites Interacted via Chrome** | `0` | `0.0%` | Chrome DevTools remote debugging disabled; no live pointer/FPS runtime telemetry claimed |
| **Static Images, Renders & Boards** | `695` | `39.0%` | Physical craft, lighting, and material benchmarks (V&A, CMA, Wikimedia, Blender Artists, Are.na) |

### 1.2 Observed Frontend & 3D Stack Signatures

Across the **841** HTTP-verified live web/3D experiences and **139** technical tutorials/case studies, production interaction relies on an unmistakable architectural convergence:

| Observed Tech Token | Verified Occurrences | Interaction Role in the Corpus |
|---|---:|---|
| **WebGL** | `277` | Baseline hardware-accelerated canvas surface for spatial storytelling and artifact inspection |
| **GSAP** | `262` | Timeline choreography, UI caption pacing, scroll-triggered transitions, and DOM/canvas sync |
| **Three.js** | `195` | Primary 3D scene graph, camera rigs (`OrbitControls`, `MapControls`), raycasting, and postprocessing |
| **Canvas2D/WebGL** | `186` | Hybrid 2D/2.5D illustrated worlds, hover spotting tableaux, and custom render layers |
| **GLSL/Shaders** | `153` | Painterly filters, LUT color grading, scene-transition dissolves, and procedural patina |
| **WebGPU** | `146` | Emerging next-gen compute/TSL shader experiments (`AVI-REF-0641`, `AVI-REF-0605`) |
| **Lenis** | `105` | Damped inertia scrolling transforming wheel/touch input into weighted camera traversal |
| **Next.js** | `52` | Hybrid SSR/app-router host shell preserving semantic routing alongside WebGL canvases |
| **Nuxt** | `44` | Studio portfolio wrapper (`Makemepulse` `AVI-REF-0376`, `AVI-REF-0377`)—prone to empty initial HTML if misused |
| **Astro** | `15` | Lean static-first shell hoisting Three.js/WebGL islands (`Parikrama` `AVI-REF-0003`, `Lusion` `AVI-REF-0344`) |
| **OGL** | `4` | Minimalist WebGL footprint for lightweight plane/shader compositions |

**Key Macro Finding:** The corpus bifurcates sharply between **choreographed narrative rigs** (`Lenis + GSAP + Three.js/WebGL` inside `Next.js`/`Astro`/`Nuxt` shells, scoring `7.5–8.88/10`) and **unwrapped diagnostic viewers** (`OrbitControls + lil-gui + Stats` on empty void stages, scoring `3.88–5.88/10`). High-scoring memory experiences never hand the visitor raw 3D viewport tooling; they bind movement to physical rituals—walking a circle, unclasping a case, sliding a jewel lid, scrubbing time, or hovering over marginalia.

---

## 2. Master Taxonomy of Corpus Interaction Patterns

Across the 160 deep inspections, every interactive and visual reference falls into one of **eight structural interaction archetypes** (seven constructive patterns and one composite failure class):

| Archetype | Core Input Mechanic | Camera / Spatial Topology | Primary Corpus Exemplars | Avg Score Band | Avi Gallery Role |
|---|---|---|---|---|---|
| **1. Radial / Orbital Circumambulation** | `Lenis`-damped scroll mapped to orbital angle around central landmark | Closed circular loop looking inward at curated "Stops" or rotunda alcoves | `AVI-REF-0003` (*Parikrama*), `AVI-REF-0828` (*White round exhibition gallery*), `AVI-REF-0002` (*GOKYO*) | `5.75–8.50` | **Primary Room Traversal** around central parlor pedestals or rotunda shrines |
| **2. Dual-View Toggle & Rotate-to-Open Ritual** | Mode switch (`Wave` vs. `Shelf`) + direct drag-rotation & hinge open | Macro collection plane transitioning to tight macro-object inspection | `AVI-REF-0263` (*DISC™*), `AVI-REF-0726` (*Yestalgia*), `AVI-REF-0662` (*DKTON*) | `6.88–8.25` | **Archive Organization & Keepsake Unsealing** (lockets, music boxes, journals) |
| **3. Hinged Case Unclasping (Physical Vessel)** | Push-clasp release → hinged lid swing → recessed compartment reveal | Macro inspection swoop timed to nested leather, velvet, and bezel elevations | `AVI-REF-1048` (*CMA Case w/ Portraits & Hair*), `AVI-REF-0972` (*Wood Family Album*), `AVI-REF-0269` (*The Last Reviews*) | `7.62–8.25` | **Hero Memory Artifact Pattern** for primary Victorian mourning/keepsake boxes |
| **4. Talismanic Shard Dual-World Switching** | Single anchor artifact bridges curated linear reading and 3D dream exploration | Dual-state spatial reality (`Awake` guide vs. `Dream` 3D traversal) | `AVI-REF-0602` (*Daiki Fujita Portfolio 2026*), `AVI-REF-0467` (`RenderTransitionPass`), `AVI-REF-0180` (*Wiro*), `AVI-REF-0265` (*Unhued*) | `7.50–8.00` | **Chapter Portal & State Shift** (daylight archive ↔ candlelit memory sanctuary) |
| **5. Time-Scrubbing & Field-Note Annotation** | Continuous temporal scrubber morphing architectural states + poetic margin notes | Traveler-following or master-timeline camera witnessing structural decay/renewal | `AVI-REF-0273` (*Incredible Space*), `AVI-REF-0692` (*ZERO*), `AVI-REF-0465` (*3D LUTs*), `AVI-REF-0377` (*Cartier*) | `7.62–8.50` | **Temporal Memory Layer** showing rooms across remembered eras & lighting moods |
| **6. Spot-the-Story Hover Marginalia** | Pointer hover over dense illustrated/staged tableau reveals hidden stories | Stationary or shallow-parallax tableau prioritizing observational curiosity | `AVI-REF-0232` (*Pre-Stealth*), `AVI-REF-0181` (*Hanusek Studio*), `AVI-REF-0693` (*Sketching the Impossible*), `AVI-REF-0859` (*Victorian Room*) | `7.00–8.25` | **Desk & Wall Micro-Discovery** (`Fig.` specimen plates, scattered letters, portraits) |
| **7. Hybrid 2D Accessible Index + 3D Canvas** | Semantic `Next.js` DOM index synchronized with `Canvas2D/WebGL` stage + fallback | Scroll/pointer-coupled layered planes with accessible route transitions | `AVI-REF-1401` (*V–A–C Foundation*), `AVI-REF-0690` (*HAOQI.DESIGN*), `AVI-REF-0261` (*The Manor*), `AVI-REF-0070` (*197 Historias*) | `7.12–8.88` | **Core Application Architecture** ensuring keyboard, screen-reader, and mobile parity |
| **8. Anti-Patterns (What Breaks Interaction)** | Raw debug HUDs, forced puzzle/skill gates, pointer traps, inert props | Unconstrained wall-clipping orbit, rigid scroll lock, void test stages | `AVI-REF-0424/0426/0427/0430`, `AVI-REF-0261/0265` (risks), `AVI-REF-0859/0861` (inert props), `AVI-REF-1424/1552` | `2.00–5.88` | **Explicit Exclusion List** governing QA acceptance gates |

---

## 3. Deep Comparative Analysis of the Seven Constructive Patterns

### 3.1 Radial / Orbital Exploration (`Parikrama` — `AVI-REF-0003`)

* **Primary Exemplar:** *Parikrama* by Atul (`AVI-REF-0003`, Awwwards, `https://parikrama.world/`, Overall Score: **8.50/10** — Artistic `9`, Interaction `8`, Memory `9`, Spatial `9`, Storytelling `9`).
* **Observed Technical Signatures:** Live HTTP 200 HTML confirms `Three.js`, `WebGL`, `Lenis`, `Canvas2D/WebGL`, and `GLSL/Shaders` delivered via Astro island bundles (`/_astro/...`), including an explicit capability fallback when the 3D island cannot initialize (`"Sorry, the island can't take off here"`).
* **Mechanics & Spatial Ritual:** Named after the devotional act of *parikrama* (circumambulation—walking a circle with intent), the site maps `Lenis`-smoothed vertical scroll onto a continuous orbital flight camera circling a central 3D travelogue island composed of aerial films and still photography. Rather than drifting aimlessly through an unbounded 3D void, spatial memory is anchored to discrete **"Stops"** placed along the perimeter. Looking inward toward one central landmark guarantees perpetual spatial orientation: the visitor always knows where they are relative to the core, while changing silhouettes, horizon depth, and first-light shading reward continuous progression.
* **Cross-Corpus Corroboration:**
  * *GOKYO* (`AVI-REF-0002`, NiderLabs, Awwwards, `7.12/10`) uses a similar twelve-camp sequential waypoint progression with dawn GLSL light shifts and sound-audio over terrain.
  * *White round exhibition gallery* (`AVI-REF-0828`, Sketchfab, `5.75/10`) demonstrates the architectural topology of a circular rotunda—grouping central pedestals with perimeter alcoves—but lacks *Parikrama*'s custom scroll-damped rail and narrative triggers.
  * *Directing a Free Fall* (`AVI-REF-0603`, Evan Fasquelle, Codrops, `7.12/10`) adapts the radial concept vertically into a helical array orbiting a translucent glass centerpiece.
* **Transfer & Guardrails for Avi Gallery:** Translate *Parikrama*'s "Stops" directly into **Victorian cabinet pedestals or parlor alcoves** arranged around a central heirloom table or conservatory rotunda. Keep scroll-driven orbital motion grounded with architectural floor/plinth references so aerial flight never feels weightless (`AVI-REF-0003` q10), and upgrade its blunt WebGL failure notice into a graceful 2D archival tour.

---

### 3.2 Wave-vs-Shelf Dual View & Rotate-to-Open Artifact Rituals (`DISC™` — `AVI-REF-0263`)

* **Primary Exemplar:** *DISC™* by Yi Xiang (`AVI-REF-0263`, FWA, `https://thefwa.com/w/disc`, Overall Score: **8.25/10** — Artistic `9`, Interaction `9`, Memory `9`, Spatial `8`, Storytelling `9`).
* **Observed Technical Signatures:** FWA listing HTML confirms `WebGL` and `Canvas2D/WebGL` signatures alongside documented 3D jewel-case rotation, hinge opening, audio previews, liner notes, and session timelines. (Specific internal 3D engine beyond WebGL is encapsulated outside the FWA wrapper HTML.)
* **Mechanics & Spatial Ritual:** *DISC™* solves the classic tension between **expressive spatial poetry** and **legible archive browsing** by offering an explicit **Wave vs. Shelf** dual-view toggle:
  1. **Wave View:** Items float in a sculptural, rhythmic spatial curve that conveys emotional cadence and visual flow across 16 releases.
  2. **Shelf View:** Items snap into a disciplined archival shelf for rapid scanning, comparison, and selection.
  3. **Rotate-and-Open Ritual:** Clicking a release does not instantly dump text into a flat modal. Instead, the camera locks tightly onto the object in 3D space; the visitor physically **rotates the jewel case and swings it open** to reveal liner notes, audio previews, and session timelines inside.
* **Cross-Corpus Corroboration:**
  * *Yestalgia* (`AVI-REF-0726`, Quentin Hocdé, Codrops, `7.00/10`) reinforces this diegetic object philosophy—turning era-authentic physical media (a 1990s Walkman) into the playable interface itself.
  * *DKTON* (`AVI-REF-0662`, Barry Baris Dogan, Codrops, `6.88/10`) demonstrates how a single shared Web Audio engine keeps tactile controls (playable faders, live meters) synchronized without audio glitches during object inspection.
* **Transfer & Guardrails for Avi Gallery:** Replace plastic CD jewel cases and modern alt-pop cataloging with **Victorian keepsake vessels**—brass-bound daguerreotype cases, inlaid music boxes, wax-sealed correspondence folios, and leather-bound albums. Offer a **Parlor Constellation (Wave)** vs. **Cabinet Index (Shelf)** view toggle so visitors can either wander poetically or locate a specific memory cleanly, while avoiding sterile commercial-catalog grid uniformity (`AVI-REF-0263` q10).

---

### 3.3 Hinged Case Unclasping & Multi-Material Micro-Elevation (`CMA 2017.9` — `AVI-REF-1048`)

* **Primary Exemplar:** *Untitled (Case with portraits of a man and woman and hair ornaments)* (`AVI-REF-1048`, Unrecorded Artist, Cleveland Museum of Art Open Access, `https://clevelandart.org/art/2017.9`, Overall Score: **8.00/10** — Artistic `9`, Memory `10`, Storytelling `10`, Victorian Compatibility `10`, Interaction `2` as static archival record).
* **Observed Technical Signatures:** Static CC0 Open Access archival photograph (`#294348`, c. 1870s) with zero web runtime tokens, serving as Avi Gallery's physical-materiality and nested-enclosure blueprint.
* **Mechanics & Spatial Ritual:** Even as a static museum photograph, `AVI-REF-1048` prescribes the exact kinematic sequence missing from generic 3D galleries:
  1. **Outer Shell & Push-Clasp:** Grained dark leather exterior sealed by a miniature metal push-clasp—establishing a threshold between public parlor and private grief/affection.
  2. **Hinged Velvet Reveal:** Pressing the clasp releases tension, swinging the hinged lid open to expose twin recessed deep-pile velvet wells.
  3. **Multi-Elevation Relics:** Inside the wells sit tarnished copper-alloy bezels framing glossy enamel portraits paired with hair-work lockets inked on cream backing beneath protective glass. Every layer—leather, clasp, velvet cavity, bevelled metal rim, glass pane, enamel/hair—occupies a distinct physical micro-elevation.
* **Cross-Corpus Corroboration:**
  * *Wood Family Album* (`AVI-REF-0972`, Catherine Mary Wood, V&A Museum, `7.62/10`) extends this physical craft to bound paper: black-and-gold geometric covers opening onto pasted photographic cutouts layered at 2.5D bas-relief elevation over watercolour washes and affectionate personal captions.
  * *The Last Reviews* (`AVI-REF-0269`, FWA, `8.25/10`) validates anchoring intimate everyday written fragments (letters, ledgers, marginalia) to physical vessels and lost rooms.
* **Transfer & Guardrails for Avi Gallery:** Make the **push-clasp release → hinged lid arc → macro camera swoop** Avi Gallery's signature hero interaction for milestone memories. Model true recessed cavities and bevelled bezels in PBR materials (never flatten hinged keepsakes into 2D decals on a cube, `AVI-REF-1048` q10), and pair tactile click/velvet-hush audio cues with sincere emotional restraint rather than morbid Victorian cliché.

---

### 3.4 Talismanic Shard Dual-World Switching (`Daiki Fujita Portfolio 2026` — `AVI-REF-0602`)

* **Primary Exemplar:** *Sites for Waking, Worlds for Dreaming: Daiki Fujita Portfolio 2026* by Daiki Fujita (`AVI-REF-0602`, Codrops, `https://tympanus.net/codrops/2026/12/09/daiki-fujita-portfolio-2026/`, Overall Score: **8.00/10** — Memory `10`, Storytelling `9`, Artistic `8`, Spatial `8`).
* **Observed Technical Signatures:** Codrops technical case study documenting `Three.js`, `WebGL`, `WebGPU`, `GSAP`, `Lenis`, and `GLSL/Shaders` powering a dual-mode portfolio architecture.
* **Mechanics & Spatial Ritual:** Structured around the maxim **"One Object, Two Worlds"**, a single talismanic **"memory shard"** acts as the persistent ontological bridge between two modes of engagement:
  * **Awake Mode (The Waking World):** The shard guides the visitor sequentially through curated storytelling and legible editorial framing—low cognitive load, high clarity.
  * **Dream Mode (The Dreaming World):** The visitor enters a navigable 3D dream space where the same talisman anchors spatial traversal to recover ("win back") the underlying memories.
* **Cross-Corpus Corroboration:**
  * *three.js webgl - scenes transition* (`AVI-REF-0467`, Three.js Examples, `7.50/10`) supplies the exact rendering primitive (`RenderTransitionPass` + `TWEEN`) to dissolve cleanly between two distinct 3D worlds using custom mask textures (ink-blot spreads, burnt parchment edges, or frosted-glass wipes).
  * *Wiro* (`AVI-REF-0180`, nasir-baradari, Awwwards, `7.62/10`) uses an architectural window/doorway portal transition to pivot emotional states from cluttered reality into a serene interior.
  * *Unhued* (`AVI-REF-0265`, 4WIDE / FWA, `8.00/10`) pairs a luminous guide object with a monochrome-to-chromatic restoration arc as memories are rekindled.
* **Transfer & Guardrails for Avi Gallery:** Use a persistent Victorian talisman (e.g., an engraved brass pocket-watch key, stereoscope lens, or glowing locket shard) to let visitors toggle effortlessly between **Curated Archive Mode (Waking)** and **Candlelit Conservatory Mode (Dreaming)**. Crucially, follow `AVI-REF-0602`'s q10 guardrail: **never force visitors to beat a difficult game loop to read core memories**—make Dream exploration an enriching spatial layer, not a tollbooth.

---

### 3.5 Time-Scrubbing Architectural States & Field Notes (`Incredible Space` — `AVI-REF-0273`)

* **Primary Exemplar:** *Incredible Space* by Vince Lee (`AVI-REF-0273`, FWA, `https://thefwa.com/w/incredible-space`, Overall Score: **8.50/10** — Spatial `10`, Visual Originality `10`, Artistic `9`, Interaction `9`, Memory `9`, Storytelling `9`).
* **Observed Technical Signatures:** FWA listing HTML confirms `Canvas2D/WebGL` signatures and WebGL browser execution combining procedural architectural geometry, time-scrubbing controls, sound, and poetic field-note overlays.
* **Mechanics & Spatial Ritual:** Rather than treating 3D architecture as frozen masonry, *Incredible Space* turns **time itself into a direct manipulation axis**. Visitors scrub forward and backward along a temporal continuum to watch structures morph, assemble, and dissolve while following a lone traveler. Poetic **field-note annotations** float at key temporal inflection points, translating spatial transformation into literary reflection rather than technical telemetry.
* **Cross-Corpus Corroboration:**
  * *ZERO: The Engineering Behind a Defiant Interactive Narrative* (`AVI-REF-0692`, Sindhur Dutta, Codrops, `8.00/10`) formalizes this pattern mathematically: driving six gated stages and five narrative beats from **one normalized master timeline number** (`t ∈ [0, 1]`), guaranteeing deterministic synchronization across camera, shader state, and mobile/desktop viewports.
  * *three.js webgl - 3d luts* (`AVI-REF-0465`, Three.js Examples, `7.62/10`) enables instant temporal color-grading transitions via `LUTPass` (shifting smoothly from crisp daylight to warm candlelit amber, faded sepia, or nocturnal moonlight).
  * *Cartier Le Choeur Des Pierres* (`AVI-REF-0377`, Makemepulse, `8.00/10`) demonstrates ceremonial `Lenis + GSAP + WebGL` tempo for slow, unhurried heirloom pacing.
* **Transfer & Guardrails for Avi Gallery:** Bind a **temporal memory scrubber** (styled as an antique brass dial or calendar ledger rule) to room lighting, dust/patina density, `LUTPass` color grade, and subtle architectural state—allowing visitors to witness a Victorian parlor age into sepia twilight and rekindle into warm candlelight while reading date-stamped field notes. Reject *Incredible Space*'s gravity-defying brutalist/sci-fi geometry (`AVI-REF-0273` q10) in favor of grounded timber, plaster, and glass materiality.

---

### 3.6 Spot-the-Story Hover Marginalia (`Pre-Stealth` — `AVI-REF-0232`)

* **Primary Exemplar:** *Pre-Stealth* by Dominik Vacikar (`AVI-REF-0232`, Awwwards, `https://pre-stealth.com`, Overall Score: **7.00/10** — Editorial & Photographic Archive).
* **Observed Technical Signatures:** Live HTTP 200 HTML confirms `Canvas2D/WebGL` signatures paired with bespoke modular scripts (`/spot.js`, `/park.js`, `/model.js`), framing a coined lexicon entry (*"pre-stealth"*) above an interactive crowded scene (`"Can you spot them? Hover over anyone"`).
* **Mechanics & Spatial Ritual:** *Pre-Stealth* proves that **low-friction micro-investigation** can outperform complex 3D navigation in emotional engagement. By pairing a single evocative dictionary definition with a dense visual scene, the hover loop turns passive reading into active curiosity: every character or object in the scene hides an unspoken interior thought or narrative clue surfaced only when the pointer pauses over it.
* **Cross-Corpus Corroboration:**
  * *Hanusek Studio* (`AVI-REF-0181`, john-hanusek, Awwwards, `7.75/10`) introduces `"Fig."`-numbered archival plate typography that fits naturally as Victorian naturalist/curio hover marginalia.
  * *Sketching the Impossible* (`AVI-REF-0693`, Tomasz Szmajda, Codrops, `8.25/10`) achieves rich corridor parallax solely from z-spaced 2D illustrated planes—resembling a **Victorian toy theatre or stereoscopic shadowbox** at minimal GPU cost.
  * *Victorian Room* (`AVI-REF-0859`, Matthew Collings, Sketchfab, `8.25/10`) demonstrates a prop-rich study packed under `100k` faces where scattered notes, books, and sketches cry out for *Pre-Stealth*-style hover marginalia rather than remaining inert geometry.
* **Transfer & Guardrails for Avi Gallery:** Turn every desk surface, mantelpiece, and portrait wall into an observational curiosity field. Hovering over a wax seal, folded letter, teacup, or background photograph triggers a quiet **brass-plate `"Fig."` marginalia tooltip** and subtle surface response (e.g., candle-glow lift or slight `≤ 4°` tilt) without forcing a full modal interruption. Ensure touch devices map tap-to-peek cleanly since hover does not exist on mobile.

---

### 3.7 Hybrid 2D Accessible Index + 3D Spatial Canvas (`V–A–C Foundation` — `AVI-REF-1401`)

* **Primary Exemplar:** *V–A–C Foundation* curated by H H (`AVI-REF-1401`, Are.na block `#16419202`, `https://v-a-c.org/en`, Overall Score: **7.12/10** — Editorial & Photographic Archive).
* **Observed Technical Signatures:** Live HTTP 200 HTML signatures explicitly confirm **`Next.js`** + **`Canvas2D/WebGL`** working in tandem (`observed_tech_tokens: ["Canvas2D/WebGL", "Next.js"]`), preserving crisp institutional grid typography and route structure alongside dynamic canvas layers.
* **Mechanics & Spatial Ritual:** Rather than burying content inside an opaque, un-indexable full-screen WebGL blob, the *V–A–C Foundation* architecture pairs **structured 2D curatorial indexing** (semantic navigation, legible exhibition lists, fast Next.js route transitions) with a **responsive Canvas2D/WebGL visual surface**. Visitors can browse with screen readers, keyboards, or quick index jumps while still experiencing atmospheric depth and visual fluidity.
* **Cross-Corpus Corroboration:**
  * *Inside HAOQI.DESIGN* (`AVI-REF-0690`, Haoqi, Codrops, `7.38/10`) supplies the critical technical contract: **one shared scroll/clock source and unified pointer coordinates** so HTML archival captions and WebGL shader planes stay aligned with zero frame drift.
  * *197 Historias Ilustradas* (`AVI-REF-0070`, ++hellohello et al., Awwwards, `8.12/10`) proves how a `Next.js` foundation dignifies delicate personal remembrance with clean routing and unhurried pacing.
  * *The Manor* (`AVI-REF-0261`, Jean-Marc Le Doux / Terraform, FWA, `8.88/10`) demonstrates the gold-standard cross-device hybrid strategy: full walkable 3D manor on desktop paired with an intentional **"painted scroll tour"** carrying the identical narrative on phones.
  * *Contrast Warning — `Airelles Careers Website`* (`AVI-REF-0376`, Makemepulse, `7.75/10`): Leaves initial HTML completely empty of server-rendered headings (`Observed H1-H3: []`), breaking SSR accessibility and fallback legibility.
* **Transfer & Guardrails for Avi Gallery:** This is Avi Gallery's mandatory structural spine. Pair `Next.js` semantic DOM landmarks (accessible chapter index, keyboard focus rings, full-text transcripts) with the `Three.js`/`WebGL` spatial canvas synchronized on a single mutable scroll/pointer clock (`AVI-REF-0690`). Guarantee that `prefers-reduced-motion`, keyboard-only traversal, and `webglcontextlost` fall back seamlessly into the 2D painted/editorial reader (`AVI-REF-0261`, `AVI-REF-1401`).

---

## 4. Comparative Matrix of Constructive Patterns

| Pattern & Primary Ref | Primary Input | Camera Rig | Spatial Topology | Accessibility & Mobile Parity | GPU / Asset Budget | Emotional Register |
|---|---|---|---|---|---|---|
| **1. Radial / Orbital** (`AVI-REF-0003` *Parikrama*) | `Lenis` wheel/touch scroll | Circular orbital rail looking inward | Closed ring of discrete "Stops" around central landmark | High if paired with stop-jump nav; needs fallback beyond blunt error banner | Moderate (single island/rotunda + media textures) | Contemplative, ceremonial circumambulation |
| **2. Wave-vs-Shelf + Rotate-to-Open** (`AVI-REF-0263` *DISC™*) | Toggle + drag-rotate + click hinge | Macro collection → centered macro artifact | Dual mode: sculptural curve ↔ archival shelf | High (Shelf view aids scanning & keyboard selection) | Low–Moderate (instanced collection + 1 active detailed hero mesh) | Tactile nostalgia, curatorial pride |
| **3. Hinged Case Unclasping** (`AVI-REF-1048` *CMA Case*) | Click/tap clasp → timed open | Macro inspection swoop into recessed wells | Nested container (leather → clasp → velvet → bezel) | High (clear discrete open/close state for keyboard/tap) | High micro-detail (PBR leather, velvet, copper, glass on 1 hero asset) | Intimate, reverent, heirloom secrecy |
| **4. Talismanic Dual-World** (`AVI-REF-0602` *Daiki Fujita*) | Talisman click / mode switch | Guided linear shard vs. 3D dream traversal | Two parallel realities linked by one anchor object | High *only if* Awake mode exposes full narrative without game gates | High if transitions hold 2 scenes (`AVI-REF-0467` memory spike warning) | Enchantment, dreamlike threshold crossing |
| **5. Time-Scrubbing Field Notes** (`AVI-REF-0273` *Incredible Space*) | Timeline scrub (`t ∈ [0,1]`) | Traveler-following or timeline-driven morph | Morphing architectural states + margin annotations | Moderate–High (slider/step buttons map cleanly to ARIA `slider`) | Moderate–High (procedural/blend-shape states + `LUTPass`) | Elegiac, reflective passage of time |
| **6. Spot-the-Story Marginalia** (`AVI-REF-0232` *Pre-Stealth*) | Pointer hover / tap-to-peek | Stationary or shallow parallax (`z`-planes) | Dense observational tableau / desk vignette | Requires explicit tap-peek parity on touch & focus tooltips on keyboard | Very Low (`Canvas2D/WebGL` or layered 2D planes `AVI-REF-0693`) | Playful curiosity, quiet discovery |
| **7. Hybrid 2D Index + 3D Canvas** (`AVI-REF-1401` *V–A–C Foundation*) | Scroll + DOM links + canvas pointer | Shared scroll/clock sync (`AVI-REF-0690`) | Semantic DOM index overlaid/paired with WebGL stage | **Highest** (native keyboard, screen reader, SSR HTML, 2D fallback) | Scalable (progressive enhancement across tiers) | Dignified, legible, museum-grade sanctuary |

---

## 5. Pattern 8 — What Breaks Interaction: Corpus Anti-Patterns & Failure Modes

The bottom-15 deep inspections (`avg 2.00–5.00/10`), Sketchfab viewer audits, and `q10` exclusion notes across top-scoring entries reveal **four systemic failure modes** that break spatial immersion, alienate non-technical visitors, or destroy Victorian emotional resonance.

### 5.1 Exposed Developer Chrome (`lil-gui`, `Stats`, `TransformControls`, `CCDIKHelper`)

* **Corpus Evidence:** Across the deeply inspected Three.js Examples subset, **`lil-gui` / `GUI`** appears in **9** examples (`AVI-REF-0424`, `AVI-REF-0426`, `AVI-REF-0427`, `AVI-REF-0428`, `AVI-REF-0434`, `AVI-REF-0437`, `AVI-REF-0464`, `AVI-REF-0466`, `AVI-REF-0467`) and **`Stats`** (`stats.module.js`) appears in **10** examples (all of the above except `AVI-REF-0464`, plus `AVI-REF-0430` and `AVI-REF-0432`), dragging utilitarian sandbox scores down to **`3.88–5.88/10`** (with only `AVI-REF-0466` at `5.88`, `AVI-REF-0467` at `7.50` for its transition pass, and `AVI-REF-0465` at `7.62` for its LUT pass rising above diagnostic framing despite high technical feasibility of `8–9/10`).
* **Why It Breaks Interaction:**
  * `AVI-REF-0424` (*skinning - ik*, `4.38/10`) pairs `OrbitControls` with visible `TransformControls` gizmos, `CCDIKHelper` wireframe bones, `Stats`, and `lil-gui`—turning an articulated figure into an engineering workbench.
  * `AVI-REF-0426` (`4.00/10`) and `AVI-REF-0427` (`3.88/10`) expose raw blend-weight sliders over empty void stages.
  * `AVI-REF-0432` (*logarithmic depth buffer*, `4.75/10`) and `AVI-REF-0430` (*cameras*, `4.25/10`) demonstrate clinical benchmark typography and diagnostic `Stats` boxes devoid of narrative context.
* **Design Rule:** Every runtime tuning widget (`lil-gui`, FPS/draw-call `Stats`, bone/frustum helpers) must be **strictly stripped or gated behind dev-only flags** in Avi Gallery. Visitor-facing controls (like temporal scrubbing or lighting warmth) must wear **diegetic Victorian materiality** (brass dials, candle sliders, index plates)—never developer debug panels (`AVI-REF-0434`, `AVI-REF-0467`).

### 5.2 Game-Skill Lockouts, Hard Puzzle Gates & Hardware Exclusion

* **Corpus Evidence:** Explicitly flagged as primary risk vectors in three of the highest-scoring interactive references:
  * *The Manor* (`AVI-REF-0261`, `8.88/10`, q10): Warns explicitly against **locking core memories behind frustrating puzzle gates** if visitors simply want to reminisce.
  * *Unhued* (`AVI-REF-0265`, `8.00/10`, q10): Tagged **"PC only"** on FWA; warns against locking visitors into PC-only exploration controls or game-only loops that sacrifice mobile accessibility and archival detail.
  * *Daiki Fujita Portfolio 2026* (`AVI-REF-0602`, `8.00/10`, q10): Warns against forcing visitors to **"win the work back"** through difficult game loops before accessing core narrative content.
  * *The Rodina — Playbour: Roleplay Reality* (`AVI-REF-1326`, `6.25/10`): Contrasts twitch/combat mechanics against a **"non-violent exploratory"** ethos where movement and observation—not skill tests—constitute the loop.
* **Why It Breaks Interaction:** Avi Gallery is an intimate birthday/memory sanctuary visited by family and friends across desktop and mobile devices. Requiring WASD precision, timed reflexes, or mandatory riddle-solving turns remembrance into an obstacle course and locks out non-gamer visitors.
* **Design Rule:** Puzzles, hidden drawers, and key fragments (`AVI-REF-0261`) may act as **optional atmospheric delights**, never hard progression gates. Every core memory must remain directly reachable via the deterministic scroll spine and accessible chapter index.

### 5.3 Pointer-Trap Disorientation, Camera Lockouts & Unconstrained Orbit Clipping

* **Corpus Evidence Across Three Sub-Modes:**
  1. **Unconstrained Orbit Wall-Clipping & Billboard Collapse:** Sketchfab's default viewer (`AVI-REF-0859` *Victorian Room*, `AVI-REF-0861` *Victorian Hallway*) lets `OrbitControls` swing freely outside or through interior walls, snapping perspective abruptly; `AVI-REF-0861` specifically concludes that corridor spaces require **constrained rail or first-person-guided cameras over free orbit**. Similarly, `AVI-REF-0693` (*Sketching the Impossible*) warns that free orbit cameras expose paper-thin 2D cutout edges, while `AVI-REF-1065` (Piranesi Plate 10) warns against disorienting labyrinthine geometry that frustrates 3D traversal.
  2. **Pointer-Trap / Full-Viewport Capture vs. Scroll Lockout:** Noticeably, zero (`0`) of the 160 deep-inspected HTML/Three.js sources relied on `PointerLockControls` FPS mouse-trapping—because trapping a user's cursor inside a browser viewport without visible exit cues creates immediate panic and accessibility failure on trackpads and touchscreens. Conversely, the opposite extreme—**rigid linear scroll-locking** (`AVI-REF-0692` q10)—breaks agency by preventing visitors from pausing to inspect artifacts up close, while `AVI-REF-0427` demonstrates **static camera lockouts** omitting `OrbitControls` altogether.
  3. **Disorienting Transitions & Shader Blur:** `AVI-REF-0604` (*What the Rain Saw*, `8.38/10`) and `AVI-REF-0641` (*Procedural Organic Texture*, `7.62/10`) warn that unstabilized painterly Kuwahara shaders or procedural ink drift under camera movement smear faces and turn legible archival text/engravings into motion-sick mush; `AVI-REF-0690` warns against heavy full-screen glass blur over serif typography.
* **Design Rule:** Enforce **Guided Discovery, Never Disorientation**. Never trap the pointer (`PointerLock`) and never allow unconstrained orbit cameras to clip behind parlor walls. Use **clamped rail splines** for room traversal paired with **bounded local inspection orbits** (e.g., `±35°` azimuthal clamp and `≤ 4°` hover tilt) that release cleanly via `Esc`, backdrop click, or close control.

### 5.4 Inert Props, Empty DOM Shells & Passive-Asset Illusions

* **Corpus Evidence:**
  * **Inert 3D Props:** Across Sketchfab architectural rooms (`AVI-REF-0859`, `AVI-REF-0860`, `AVI-REF-0861`, `AVI-REF-0845` *GameBoy*), rich narrative props—scattered letters, books, candles, staircases, console buttons—sit completely non-interactive inside generic orbit viewers, wasting spatial affordance.
  * **Opaque Client-Only DOM Shells:** `AVI-REF-0376` (*Airelles*), `AVI-REF-0377` (*Cartier*), `AVI-REF-0136` (*Glinto*), and `AVI-REF-0141` (*HOLMCHROME*) expose zero static headings (`Observed H1-H3: []`) in initial HTML, breaking SEO, screen-reader landmarks, and zero-JS resilience.
  * **Passive Media Mistaken for Spatial UX:** Bottom-tier references (`AVI-REF-1424` raw Are.na block `5.00/10`, `AVI-REF-1552` Blender Artists still render `5.00/10`, `AVI-REF-1773` Vimeo film `5.00/10`, `AVI-REF-1774` `4.38/10`, `AVI-REF-0661` text interview `4.50/10`, `AVI-REF-0601` blog announcement `3.62/10`, `AVI-REF-0688` Black Friday listicle `2.00/10`, `AVI-REF-0734` PSX Backroom `4.75/10`) confirm that passive videos, static forum renders, bare corridor packs, and listicle grids provide **zero interactive spatial grammar**.

---

## 6. Synthesis: Recommended Interaction Stack for Avi Gallery

Synthesizing the highest-scoring evidence across the 160 deep inspections yields a concrete, low-friction Victorian interaction architecture:

1. **Structural Hybrid Shell (`AVI-REF-1401` + `AVI-REF-0690` + `AVI-REF-0070`):**
   * Host the `Three.js` / `WebGL` canvas inside a semantic **`Next.js`** DOM shell with server-rendered chapter headings (`<h1>`–`<h3>`) and keyboard-focusable `<nav>` / `<button>` mirrors for every memory artifact.
   * Drive both DOM captions and WebGL camera/shaders from **one shared `Lenis` scroll clock (`t ∈ [0, 1]`, `AVI-REF-0692`) and unified pointer coordinates (`AVI-REF-0690`)** with zero per-frame React re-renders.
2. **Macro Navigation (`AVI-REF-0003` + `AVI-REF-0263` + `AVI-REF-0861`):**
   * Traverse rooms along **clamped corridor/parlor rails** (`AVI-REF-0861`) leading into **radial parlor stops** (`AVI-REF-0003`) where discrete pedestals organize memories.
   * Provide a **Constellation (Wave) vs. Cabinet Index (Shelf)** view toggle (`AVI-REF-0263`) so visitors can shift between poetic wandering and direct chapter/memory lookup.
3. **Micro-Discovery & Tactile Rituals (`AVI-REF-0232` + `AVI-REF-0181` + `AVI-REF-1048` + `AVI-REF-0263`):**
   * **Hover Layer:** Raycasted desk notes, framed portraits, and curios surface `"Fig."`-numbered brass marginalia tooltips (`AVI-REF-0232`, `AVI-REF-0181`), gently lift subtle candle illumination, and tilt glass slides `≤ 4°`—mapped to tap-to-peek on touch devices.
   * **Hero Artifact Ritual:** Clicking a primary keepsake pauses scroll advancement smoothly, swings the camera into macro framing, releases a **metal push-clasp**, opens the **hinged velvet-lined leather lid** (`AVI-REF-1048`), and reveals the paired portrait, inscription, and Web Audio whisper/score (`AVI-REF-0263`, `AVI-REF-0662`).
4. **Temporal & Dual-World Depth (`AVI-REF-0602` + `AVI-REF-0273` + `AVI-REF-0465` + `AVI-REF-0467`):**
   * Offer a diegetic **brass temporal/mood dial** (`AVI-REF-0273`) backed by calibrated `LUTPass` presets (`AVI-REF-0465`) and optional talismanic switching (`AVI-REF-0602`) between archival daylight clarity and candlelit memory atmosphere—keeping Kuwahara/grain shaders restrained off portrait faces (`AVI-REF-0604`, `AVI-REF-0641`).
5. **Strict QA Exclusions (`AVI-REF-0261` + `AVI-REF-0265` + `AVI-REF-0424`):**
   * Zero `lil-gui`/`Stats`/`TransformControls` in production; zero `PointerLock` cursor traps; zero mandatory game-skill puzzle lockouts; and an automatic **"Painted Scroll Tour" / 2D Editorial Reader** fallback (`AVI-REF-0261`, `AVI-REF-1401`) whenever `prefers-reduced-motion` is active or WebGL context initialization fails.
