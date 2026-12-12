# Creative Studio & Independent Artist Discovery

**Research Deliverable:** `11_STUDIO_AND_ARTIST_DISCOVERY.md`  
**Project:** Avi Gallery — Victorian 3D Interactive Memory Sanctuary  
**Corpus Scope:** 1,780 deduplicated verified references (`01_REFERENCE_INDEX.csv`) distilled from 1,907 raw discoveries across 14 source platforms  
**Inspection Protocol:** 1,684 references verified via live HTTP 200 or official API/source code (96 listing-verified with blocked target URLs); 841 live websites/WebGL/3D pages probed via HTTP 200 and HTML/source inspection; 695 static images, renders, and visual boards; 160 deep-inspected entries. **Zero live browser sessions were executed in Chrome (`live_websites_interacted_via_chrome = 0`, Chrome DevTools remote debugging disabled)**—all runtime stack claims below strictly reflect observed initial HTML/script signatures, official API metadata, and documented technical breakdowns.

---

## 1. Executive Synthesis & Corpus Provenance

Across the 1,780-reference research corpus, creative studios and independent practitioners split into three complementary capability tiers required to build Avi Gallery:

1. **Interactive WebGL & Spatial Storytelling Studios (9 Named Studios):** Studios harvested across `Creative Studio Portfolio` (80 entries), `Awwwards` (294), `FWA` (81), and `Codrops` (142) demonstrate production architectures pairing real-time WebGL/WebGPU canvases (`WebGL: 277`, `Three.js: 195`, `Canvas2D/WebGL: 186`, `GLSL/Shaders: 153`, `WebGPU: 146`) with scroll/timeline choreography (`GSAP: 262`, `Lenis: 105`) inside modern delivery shells (`Next.js: 52`, `Nuxt: 44`, `Astro: 15`, `OGL: 4`).
2. **Independent Creative Technologists & Shader Authors:** Solo developers and micro-collectives documented on `Awwwards`, `FWA`, and `Codrops` contribute high-leverage techniques for Avi Gallery—stabilized painterly shaders (`8.38/10`), flat-plane infinite corridors without heavy 3D geometry (`8.25/10`), radial "Stops" memory navigation (`8.5/10`), single-number timeline state machines (`8.0/10`), and dual-mode memory shards (`8.0/10`).
3. **3D Environment Builders & Historical Victorian/Architectural Masters:** Verified `Sketchfab` WebGL kits (`151` entries) establish hard polygon budgets (~99k–139k faces per full Victorian room), while `Victoria & Albert Museum (V&A API)` (`142`), `Cleveland Museum of Art Open Access` (`79`), `Wikimedia Commons` (`106`), and `Internet Archive` (`40`) supply authentic 18th–19th century material, lighting, portrait, botanical, and keepsake craft references.

### Corpus Distribution Overview

| Metric / Dimension | Verified Count | Key Takeaway for Studio & Artist Discovery |
|---|---:|---|
| Raw Discovered / Unique Deduped References | 1,907 / 1,780 | 127 cross-platform duplicates removed prior to indexing |
| Verified HTTP 200 or Official API | 1,684 | 94.6% direct source verification; 96 listing-verified (target blocked, e.g. HTTP 403) |
| Deeply Inspected References | 160 | Scored 1–10 across 8 dimensions (artistic, interaction, memory, spatial, narrative, feasibility, Victorian fit, originality) |
| Live Websites Probed via HTTP/Source | 841 | Stack tokens extracted from initial HTML, bundle chunks, and official codebases |
| Chrome DevTools Live Interactions | 0 | Remote debugging disabled; client-hydrated SPA internals are noted as unverified where opaque |
| Static Images, Renders & Visual Boards | 695 | Museum plates, Blender Artists renders (`129`), and Are.na blocks/channels (`297`) |

> **Methodological Caveat on HTML Signature Attribution:**  
> 1. On `Codrops` case studies, article pages share site-wide WordPress wrapper signatures (`Three.js`, `WebGL`, `WebGPU`, `GSAP`, `Lenis`, `GLSL/Shaders`). Deep inspection separates technologies *explicitly documented in the case study* from wrapper tokens.  
> 2. On `Creative Studio Portfolio` entries using client-hydrated shells (notably `Makemepulse`'s Nuxt build and `Lusion`'s Astro hoisted bundle `/_astro/hoisted.CUO_IjfL.js`), initial HTML confirms stack markers without exposing internal scene graphs or shader code.  
> 3. `FWA` entries store `FWA Featured Studio / Creator` in `Creator_or_Studio`, while the specific studio or artist credit appears in `Title`, `Short_Description`, and `Distinctive_Visual_Characteristics`.

---

## 2. Comparative Matrix: The 9 Named Creative Studios

The table below consolidates every verified occurrence of the 9 target studios across `Creative Studio Portfolio`, `Awwwards`, `FWA`, and `Codrops` in `01_REFERENCE_INDEX.csv`.

| Creative Studio | Corpus Entries | Source Platforms | Verified Stack Signatures (Observed in Corpus) | Deep-Inspected Refs & Scores | Primary Strategic Value for Avi Gallery |
|---|---:|---|---|---|---|
| **Unseen Studio** | 29 | Portfolio (25), FWA (3), Codrops (1) | `WebGL` (25/25), `Canvas2D/WebGL` (25/25), `GSAP` (17/25); Codrops page: `Three.js`, `WebGPU`, `GLSL/Shaders` | `AVI-REF-0274` (**7.62/10**) | Geographic/estate route-map navigation (`Route 66 - Centennial`) and atmospheric spatial worlds |
| **Lusion** | 20 | Portfolio (19), FWA (1) | `WebGL` (19/19), `Canvas2D/WebGL` (19/19), `Astro` hoisted bundle (4/19), `Three.js` (2/19) | `AVI-REF-0344` (**7.12/10**), `AVI-REF-0341` (**5.88/10**), `AVI-REF-0342` (**5.88/10**), `AVI-REF-0343` (**5.75/10**) | Fast Astro HTML entry shell paired with hoisted WebGL bundles; tactile material craft (`Oryzo AI`, `Of The Oak`) |
| **Noomo Agency** | 16 | Portfolio (15), Awwwards (1) | `Nuxt` (15/15), `GSAP` (15/15), `WebGL` (3/16 incl. Showcase), `Three.js` (1/15) | — | Interactive 3D showcase architectures (`Noomo Showcase`) and Nuxt + GSAP storytelling pipelines |
| **Utsubo** | 14 | Portfolio/Works (13), FWA (1) | `WebGPU` (7/13), `Astro` (7/13), `WebGL` (4/13), `Next.js` (4/13), `Three.js` (3/13), `GLSL/Shaders` (1/13), `GSAP` (1/13), `Lenis` (1/13) | — | Bleeding-edge `WebGPU` + `Three.js` + `Astro` production builds (`utsubo.com`, `fwa.utsubo.com`, `expo-2025.utsubo.com`) |
| **makemepulse** | 10 | Portfolio (8), Awwwards (1, HTTP 403), Codrops (1) | Uniform `WebGL + GSAP + Lenis + Nuxt` (8/8 portfolio case studies); Codrops page: `Three.js`, `WebGPU`, `GLSL/Shaders` | `AVI-REF-0377` (**8.00/10**), `AVI-REF-0376` (**7.75/10**), `AVI-REF-0378` (**5.38/10**) | Ceremonial luxury pacing around heirloom-grade artifacts (`Cartier`, `Airelles`) and mobile WebGL budgets |
| **OFF+BRAND** | 4 | Awwwards (3), Codrops (1) | `Three.js`, `WebGL`, `Lenis`, `Canvas2D/WebGL` (`The Fold`); `Lenis`, `Canvas2D/WebGL` (`Made Good`) | — | Governing physical-to-digital metaphors (print fold/press; architectural blueprints resolving into photos on scroll) |
| **Merci-Michel** | 4 | Awwwards (2), FWA (2) | `WebGL` (2/2 Awwwards), `Canvas2D/WebGL` (2/2 FWA) | — | Playful, responsive game-like WebGL microsites and tactile physical interaction loops |
| **Active Theory** | 2 | Awwwards (1), FWA (1) | `Canvas2D/WebGL` (`Santioni Spirits`); client bundle unconfirmed in initial HTML (`Cyera AI Guardian`) | — | Illustrated nocturnal journey framing (`The Notturno Experience`) and multi-stage interactive chapters |
| **Resn** | 2 | FWA (1), Codrops (1) | Codrops wrapper tokens (`Three.js`, `WebGL`, `WebGPU`, `GLSL/Shaders`); `UFO` unconfirmed | `AVI-REF-0698` (**5.62/10**) | Anti-catalog studio ethos: uniting brand, narrative, and technology so exploration feels rewarding |

---

## 3. Studio Profiles (9 Named Studios)

### 3.1 Unseen Studio (29 Corpus Entries)
- **Corpus Footprint:** Largest single-studio presence in the dataset, anchored by 25 portfolio case studies ([unseen.co/projects/*](https://unseen.co/projects/illoca/), `AVI-REF-1746`–`AVI-REF-1770`), two FWA Website winners (`AVI-REF-0274`, `AVI-REF-0297`), one FWA Loom session (`AVI-REF-0336`), and one Codrops studio feature (`AVI-REF-0679`).
- **Verified Stack & Craft:** Every inspected portfolio project page (`25/25`) exposes `WebGL` and `Canvas2D/WebGL` signatures, with `17/25` pairing `GSAP` for motion choreography. Projects span spatial architecture (`CLOU Architects` `AVI-REF-1759`, `illoca` `AVI-REF-1746` / `AVI-REF-0297`), typography worlds (`Nikolas Type — Casa di Solare` `AVI-REF-1754`), ocean/conservation storytelling (`Blue Marine — The Sea We Breathe` `AVI-REF-1764`, `Blue Marine XR` `AVI-REF-1755`), surreal 3D environments (`Dreamscapes` `AVI-REF-1761`), and heritage cartography (`Route 66 - Centennial` with Expedia Group, `AVI-REF-0274` & `AVI-REF-0336`).
- **Avi Gallery Application (`AVI-REF-0274`, Score 7.62/10):** *Route 66 - Centennial* (`https://thefwa.com/w/route-66-centenniel`) models how an interactive 3D route map anchors historical people, places, and milestone stories to spatial coordinates. **Adopt** the chaptered waypoint-atlas paradigm for navigating an Avi Gallery estate plan or memory corridor; **avoid** mid-century highway aesthetics or travel-booking UI patterns that break Victorian intimacy.

### 3.2 Lusion (20 Corpus Entries)
- **Corpus Footprint:** 19 studio portfolio case studies (`AVI-REF-0341`–`AVI-REF-0359`, all verified HTTP 200) plus FWA Website winner *Oryzo AI* (`AVI-REF-0303`, `https://thefwa.com/w/oryzo-ai`). Four portfolio entries underwent deep inspection (`AVI-REF-0341`–`AVI-REF-0344`).
- **Verified Stack & Craft:** `19/19` portfolio pages expose `WebGL` and `Canvas2D/WebGL` signatures. Deep inspection of `AVI-REF-0341` (*Oryzo Ai*, `5.88/10`), `AVI-REF-0342` (*Atlas Motion*, `5.88/10`), `AVI-REF-0343` (*Devin Ai*, `5.75/10`), and `AVI-REF-0344` (*Of The Oak*, `7.12/10`) confirms an **Astro shell** delivering a unified hoisted client script (`/_astro/hoisted.CUO_IjfL.js`), while `AVI-REF-0345`–`AVI-REF-0359` span experimental R&D (`Lusion Labs` `AVI-REF-0354`), interactive storytelling (`My Little Story Book` `AVI-REF-0355`, `The Turn Of The Screw` `AVI-REF-0358`), and physical-material studies (`Maxmara Bearings Gifts` `AVI-REF-0359`, `Porsche Dream Machine` `AVI-REF-0346`).
- **Avi Gallery Application (`AVI-REF-0344`, Score 7.12/10; `AVI-REF-0303`):** *Oryzo AI* transforms an ordinary cork coaster into a tactile narrative object, while *Of The Oak* (`https://lusion.co/projects/of_the_oak`) pairs organic heritage framing with fast Astro entry markup. **Adopt** the disciplined separation between lightweight semantic HTML navigation and hoisted WebGL bundles, plus Lusion's obsession with close-up material storytelling for humble keepsakes.

### 3.3 Noomo Agency (16 Corpus Entries)
- **Corpus Footprint:** 15 portfolio case studies (`AVI-REF-0360`–`AVI-REF-0374` on `noomoagency.com/work/*`) and 1 Awwwards-featured 3D showcase (`AVI-REF-0112`, *Noomo Showcase*, `https://showcase.noomoagency.com`).
- **Verified Stack & Craft:** `15/15` portfolio pages run on a uniform **Nuxt + GSAP** stack, with explicit `WebGL` signatures on `AVI-REF-0112`, `AVI-REF-0362` (*Vogue Business Gen Z Report*), and `AVI-REF-0374` (*Orcad Website*), and explicit `Three.js` on `AVI-REF-0360` (*Golden State Warriors & Coinbase Collectible*). Their R&D and storytelling range includes `Noomo Labs — The Jellyfish` (`AVI-REF-0368`), `Dandy Vision Storytelling Website` (`AVI-REF-0365`), and enterprise 3D activations (`Salesforce` `AVI-REF-0361`, `AMD AI Factory` `AVI-REF-0363`, `Intel Booth` `AVI-REF-0369`).
- **Avi Gallery Application:** *Noomo Showcase* (`AVI-REF-0112`) proves the value of replacing passive video showreels with an interactive 3D exhibition of artifacts. Keep the spatial showcase principle while stripping away enterprise SaaS/tech-booth branding.

### 3.4 Utsubo (14 Corpus Entries)
- **Corpus Footprint:** 13 works references harvested from `works.utsubo.com` (`AVI-REF-0383`–`AVI-REF-0395`) and 1 FWA Website winner (*IVRESS SPIN A TALE* with Laugh Mind, `AVI-REF-0301`, `https://thefwa.com/w/ivress-spin-a-tale`).
- **Verified Stack & Craft:** Utsubo exhibits the highest concentration of **WebGPU** adoption among the 9 studios (`7/13` corpus works: `works.utsubo.com` `AVI-REF-0383`, `expo-2025.utsubo.com` `AVI-REF-0386`, `utsubo.com` `AVI-REF-0388`, `2024.utsubo.com` `AVI-REF-0389`, `konpi.com` `AVI-REF-0390`, `fwa.utsubo.com` `AVI-REF-0393`, and `AVI-REF-0395`). Its primary stack pairs **Astro** (`7/13`) or **Next.js** (`4/13`) with **Three.js** (`AVI-REF-0387`, `AVI-REF-0388`, `AVI-REF-0393`), `GLSL/Shaders` (`vectrfl.com` `AVI-REF-0384`), and `GSAP + Lenis` (`utsubo.com` `AVI-REF-0388`).
- **Avi Gallery Application:** Utsubo's `Next.js`/`Astro` + `Three.js` + `WebGPU` trajectory serves as a forward-looking technical benchmark for progressive WebGPU upgrades (such as TSL procedural paper/engraving shaders) with WebGL2 fallbacks.

### 3.5 makemepulse (10 Corpus Entries)
- **Corpus Footprint:** 8 studio portfolio case studies (`AVI-REF-0375`–`AVI-REF-0382`, including 3 deep-inspected entries), 1 Awwwards listing (`AVI-REF-0081`, *Cartier - Le Chœur des Pierres*, listing verified / target URL returned HTTP 403), and 1 Codrops 15-year retrospective (`AVI-REF-0712`).
- **Verified Stack & Craft:** `8/8` portfolio case studies confirm an identical **`WebGL + GSAP + Lenis + Nuxt`** architecture. Deep inspection of `AVI-REF-0376` (*Airelles Careers Website*, `7.75/10`), `AVI-REF-0377` (*Cartier Le Choeur Des Pierres*, `8.00/10`), and `AVI-REF-0378` (*McDonald's France Rosti Fall Loyalty Mobile Game*, `5.38/10`) notes that initial HTML returned empty `H1-H3` and script source lists due to client-hydrated Nuxt bundles—an SEO and progressive-accessibility pitfall.
- **Avi Gallery Application (`AVI-REF-0377`, Score 8.00/10; `AVI-REF-0376`, Score 7.75/10):** Makemepulse excels at **ceremonial luxury pacing** around heirloom-grade objects (gemstones, gouaches, heritage architecture) via Lenis inertia + GSAP scroll timelines + WebGL scenes (`https://www.makemepulse.com/case-study/cartier-le-choeur-des-pierres`). **Adopt** the measured tempo and `WebGL + GSAP + Lenis` choreography; **avoid** empty SSR HTML shells (`Observed H1-H3: []`) in Avi Gallery's Next.js routes, and avoid sterile high-fashion minimalism that strips away Victorian patina.

### 3.6 OFF+BRAND (4 Corpus Entries)
- **Corpus Footprint:** 3 Awwwards works (`AVI-REF-0024` *The Fold*, `AVI-REF-0031` *Made Good*, `AVI-REF-0096` *Trevor Noah*) plus 1 Codrops studio profile (`AVI-REF-0671`, *Creativity at Enterprise-Scale, Without Compromise: The OFF+BRAND. Story*).
- **Verified Stack & Craft:** *The Fold* (`https://thefold.news`, `AVI-REF-0024`) confirms `Three.js + WebGL + Lenis + Canvas2D/WebGL` to render a newspaper emerging off a WebGL press and arriving folded; *Made Good* (`https://madegood.space/`, `AVI-REF-0031`) pairs `Lenis + Canvas2D/WebGL` so architectural rooms start as technical blueprints and resolve into photographs on scroll; *Trevor Noah* (`AVI-REF-0096`) unifies tour, books, and podcast media in one spatial home.
- **Avi Gallery Application:** OFF+BRAND demonstrates **metaphor-first interactive engineering**. Transitioning a Victorian study or keepsake from an engraved architectural plate/blueprint into an illuminated photographic memory as the visitor scrolls (`Made Good`) or unfolding folded archival broadsheets (`The Fold`) translates directly to Avi Gallery's print-and-memory aesthetic.

### 3.7 Merci-Michel (4 Corpus Entries)
- **Corpus Footprint:** 2 Awwwards projects (`AVI-REF-0091` *The Tie-break* for New Balance x Miu Miu, `https://thetiebreak.merci-michel.com/`; `AVI-REF-0109` *Lacoste Ace Breaker*, `https://members-play.lacoste.com/ace-breaker-rg`) and 2 FWA winners (`AVI-REF-0286` *No Mercy Michel*, `https://thefwa.com/w/no-mercy-michel`; `AVI-REF-0300` *Lacoste Ace Breaker*, `https://thefwa.com/w/lacoste-ace-breaker`).
- **Verified Stack & Craft:** Both Awwwards builds confirm `WebGL`, and both FWA listings confirm `Canvas2D/WebGL`, oriented around high-responsiveness `games-entertainment` mechanics and tactile interactive loops.
- **Avi Gallery Application:** Useful reference for tactile feedback and playful curiosity (e.g., gentle object physics when inspecting keepsakes), though Avi Gallery must restrain arcade energy in favor of contemplative Victorian stillness.

### 3.8 Active Theory (2 Corpus Entries)
- **Corpus Footprint:** Represented via `AVI-REF-0074` (*Cyera AI Guardian*, `https://secure-the-unknown.cyera.com/`, Awwwards; client bundle stack unverified in initial HTML) and `AVI-REF-0298` (*Santioni Spirits: The Notturno Experience*, co-credited with Plan8, `https://thefwa.com/w/santioni-spirits-the-notturno-experience`, FWA winner confirming `Canvas2D/WebGL`). Note: Active Theory had zero entries in the 80-item `Creative Studio Portfolio` harvest.
- **Avi Gallery Application:** *The Notturno Experience* illustrates how an atmospheric, nocturnal illustrated universe can structure sequential brand/story discovery, while *Cyera AI Guardian* demonstrates piloting/traversing distinct thematic realms—though Avi Gallery should replace sci-fi/comic styling with chiaroscuro Victorian interiors.

### 3.9 Resn (2 Corpus Entries)
- **Corpus Footprint:** Represented via `AVI-REF-0337` (*Artwork: UFO*, 2009 FWA wallpaper set in motion, `https://thefwa.com/artwork/2009-ufo-2`) and deep-inspected Codrops retrospective `AVI-REF-0698` (*Making the Internet a Bit Less Sh*t: Inside Resn's Digital Experiences*, `5.62/10`, `https://tympanus.net/codrops/2026/09/14/inside-resns-digital-experiences/`). Zero direct Resn portfolio case studies appeared in `Creative Studio Portfolio`.
- **Avi Gallery Application (`AVI-REF-0698`, Score 5.62/10):** While the inspected Codrops record is an editorial essay (mentioning *Squarespace Foundations* and *Savor*) without project-level tech stack confirmation, Resn's core principle remains vital: fuse story, aesthetic daring, and engineering so visitors *actively want to explore* artifacts rather than skimming a static catalog.

---

## 4. Independent Creator & Artist Spotlights (20 Verified Profiles)

Beyond major agencies, the 1,780-reference dataset surfaced **independent creative technologists, 3D environment modelers, photogrammetry specialists, and historical Victorian/architectural masters** whose work supplies the sharpest, most actionable blueprints for Avi Gallery.

### 4.1 Contemporary WebGL, Shader & Narrative Creators (10 Spotlights)

| Creator | Ref IDs | Platform(s) | Top Deep Score | Verified Stack / Medium | Core Technique & Avi Gallery Blueprint |
|---|---|---|---:|---|---|
| **Atul** (Atul Khola) | `AVI-REF-0003`, `AVI-REF-0299` | Awwwards, FWA | **8.50/10** | `Three.js`, `WebGL`, `Lenis`, `Canvas2D/WebGL`, `GLSL/Shaders` in `Astro` (`/_astro/...`) | Radial "Parikrama" circular camera orbit around a central island with "Stops" weaving photography + audio + explicit WebGL fallback |
| **Canberk Polat** | `AVI-REF-0604`, `AVI-REF-0141`, `AVI-REF-0625` | Codrops, Awwwards | **8.38/10** | `Three.js`, `GLSL`, Kuwahara underpainting, Framer+WebGL+GSAP | Temporally stable anisotropic/Kuwahara oil-painting shader (`What the Rain Saw`); restrained `#F3F2F2`/`#404040` gallery framing (`HOLMCHROME`) |
| **Tomasz Szmajda** | `AVI-REF-0693` | Codrops | **8.25/10** | `Three.js`, flat geometry planes, parallax, hand-drawn textures | Infinite 3D corridor built *without 3D models*—layered flat-plane cutouts & paper-theatre shadowbox depth on tiny GPU budgets |
| **++hellohello & Ismael Martínez** (+ Pablo Picart, SEB®) | `AVI-REF-0070`, `AVI-REF-0158`, `AVI-REF-0626` | Awwwards, Codrops | **8.12/10** | `Next.js` (Turbopack, DOM) on `AVI-REF-0070`; `Three.js`, `WebGL`, `GSAP`, React Router on `0158`/`0626` | Dignified, non-gimmicky memory pacing (`197 Historias Ilustradas`); single-timeline parallel page transitions with persistent 3D scenes |
| **Daiki Fujita** | `AVI-REF-0602`, `AVI-REF-0016`, `AVI-REF-0270`, `AVI-REF-0319` | Codrops, Awwwards, FWA | **8.00/10** | `WebGL`, `Canvas2D/WebGL` (portfolio & *A DAY — Seasons of Youth*) | "One Object, Two Worlds" (Awake curated memory shard vs. Dream 3D world); time-of-day and four-season dials over one continuous street |
| **Sindhur Dutta** | `AVI-REF-0692`, `AVI-REF-0299` | Codrops, FWA | **8.00/10** | Scroll-driven `WebGL` pipeline, single-number state architecture | Gated rooms/chapters driven by one master timeline number + early desktop/mobile 3D asset optimization (`ZERO`) |
| **Moksi** | `AVI-REF-0138` | Awwwards | **7.88/10** | `WebGL` + `GSAP` (no `Three.js` token observed) | Flowing interactive painting wall for Dutch painter Ruth Griffioen with quiet `#404040` typography elevating colorful memories |
| **john-hanusek** | `AVI-REF-0181` | Awwwards | **7.75/10** | Hand-coded modular JS (`/site.js`, `/pages.js`, `/hform.js`) + `Three.js` | `"Fig."`-numbered archival plate typography paired with a lean, hand-coded Three.js orbiting hero—ideal for Victorian specimen plaques |
| **Propagande** (+ Gil Huybrecht, Annexe Contre Intuitiv) | `AVI-REF-0641`, `AVI-REF-0609`, `AVI-REF-1717` | Codrops, Awwwards | **7.62/10** | `Three.js`, **TSL on WebGPU**, `GLSL/Shaders`, `OGL`, `Nuxt` | Procedural Voronoi, ink hatching, grain, gradient maps, and vertex-anchored noise in TSL/WebGPU for real-time Victorian engravings & paper |
| **Tomoya Okada** | `AVI-REF-0139`, `AVI-REF-0695` | Awwwards, Codrops | **7.25/10** | `Three.js`, `WebGL`, `GSAP` | Charcoal/light contrast and controlled distortion/blur transitions between self-contained visual worlds (`Ondo Collective`, `4WIDE`) |

#### Deep Dive Notes — Contemporary Creators
- **Atul (`AVI-REF-0003`, *Parikrama*, `https://parikrama.world/`, Score 8.50/10):** Tied for second-highest overall score in the 160-entry deep inspection. Built in `Astro` (`/_astro/...`) with `Three.js`, `WebGL`, `Lenis`, `Canvas2D/WebGL`, and `GLSL/Shaders`, *Parikrama* organizes travel photographs and audio around a circular walk ("Stops") around a central 3D island and includes an honest capability fallback when 3D cannot initialize. For Avi Gallery, radial orbital navigation around a centerpiece vitrine or parlor pedestal offers an intuitive alternative to disorienting free-roam FPS controls.
- **Canberk Polat (`AVI-REF-0604`, *What the Rain Saw*, `https://tympanus.net/codrops/2026/12/02/what-the-rain-saw/`, Score 8.38/10; `AVI-REF-0141`, *HOLMCHROME*, `https://www.awwwards.com/sites/holmchrome`, Score 7.12/10; `AVI-REF-0625`):** Highest-scoring Codrops entry in the corpus. Solves a notorious real-time shader problem—keeping directional oil-painting and Kuwahara underpainting strokes stable under camera movement in `Three.js` and `GLSL`. In Avi Gallery, apply this selectively to painted memory tableaux and dream-state transitions, while keeping archival photographs and legibly engraved text crisp.
- **Tomasz Szmajda (`AVI-REF-0693`, *Sketching the Impossible*, `https://tympanus.net/codrops/2026/06/11/sketching-the-impossible-a-3d-portfolio-built-without-a-single-3d-model/`, Score 8.25/10):** Proves that an infinite 3D corridor with hand-drawn character can be assembled purely from flat geometry planes and parallax. Directly applicable to Victorian **paper-theatre cutouts, layered engravings, and stereoscopic shadowboxes** inside constrained corridor sightlines (avoiding unrestricted orbit cameras that expose paper-thin edges).
- **Daiki Fujita (`AVI-REF-0602`, `https://tympanus.net/codrops/2026/12/09/daiki-fujita-portfolio-2026/`, Score 8.00/10; `AVI-REF-0016`, `https://aday.daikifujita.com`):** Bridges curated memory (`Awake mode`, guided by a single talismanic memory shard) and spatial exploration (`Dream mode`), while *A DAY — Seasons of Youth* (`AVI-REF-0016`, `AVI-REF-0270`) uses dual dials for time-of-day and season over a single road—a direct template for shifting an Avi Gallery parlor from sunlit afternoon to candlelit midnight.
- **Sindhur Dutta (`AVI-REF-0692`, *ZERO*, `https://tympanus.net/codrops/2026/07/17/zero-the-engineering-behind-a-defiant-interactive-narrative/`, Score 8.00/10; `AVI-REF-0299`):** Documents driving gated narrative stages from a single master timeline number alongside early mobile asset budgeting. Avi Gallery should adopt the master-progress-number state architecture while allowing visitors to pause and freely inspect keepsakes at each stop.
- **Supporting Codrops & Awwwards Specialists Worth Bookmarking:** **Lewis Webber** (`AVI-REF-0691`, *PX PUSH*, `7.50/10`, `https://tympanus.net/codrops/2026/08/07/the-department-is-open-building-the-px-push-website/` — `Nuxt + Three.js` split into "Three Scenes, Three Jobs" around one governing optical-machine metaphor), **Haoqi** (`AVI-REF-0690`, *HAOQI.DESIGN*, `7.38/10`, `https://tympanus.net/codrops/2026/08/15/inside-haoqi-design-letting-dom-and-webgl-share-a-retro-futurist-stage/` — unified scroll/clock + pointer coordinates syncing HTML captions with WebGL glass shaders at zero drift), **nasir-baradari** (`AVI-REF-0180`, *Wiro*, `7.62/10`, `https://wiro.ae/` — `Next.js + Canvas2D/WebGL` architectural window portal transition), and **WLCR** (`AVI-REF-0186`, *Later's Made You Look*, `7.50/10`, `https://www.awwwards.com/sites/laters-made-you-look` — `WebGL + GSAP` physical exhibition translated into a horizontal parallax corridor).

---

### 4.2 Independent 3D Environment Builders & Scan Artists (3 Spotlights)

| Artist | Ref IDs | Platform | Deep Scores | Mesh Budget (Sketchfab WebGL) | Avi Gallery Technical & Spatial Insight |
|---|---|---|---:|---|---|
| **Matthew Collings** | `AVI-REF-0859`, `AVI-REF-0861`, `AVI-REF-0860` | Sketchfab | **8.25**, **8.00**, **7.88/10** | Study: **98,893 faces** / 55,427 verts; Living Room: **104,981 faces** / 58,028 verts (50+ props); Hallway: **139,367 faces** / 81,339 verts | Definitive polygon-budget proof for Avi Gallery: prop-rich Victorian study, 50+ asset parlor, and transitional staircase hallway each fit under ~100k–139k faces |
| **Austin Beaulier** | `AVI-REF-0830`, `AVI-REF-0746` | Sketchfab | **7.62/10** | *Bunker Hill* scan: **121,098 faces** / 63,267 verts; *Brain Wrinkle Chair*: **74,394 faces** / 37,207 verts | Proves complex physical miniature assemblages and furniture cleaned from Polycam/Blender retain narrative richness at ~74k–121k faces |
| **Saulius.Zaura** | `AVI-REF-0873` | Sketchfab | **7.12/10** | *Tiškevičiai Palace (1893–1897)*: **963,105 faces** / 1,070,527 verts | Authentic late-Victorian Neo-Renaissance architecture + park reference, AND a hard warning: un-decimated ~1M-face heritage scans must be retopologized/LOD-baked before WebGL |

- **Matthew Collings (`AVI-REF-0859` [https://sketchfab.com/3d-models/none-d6b81ab3924443f99ae4542c6be4e1a6], `AVI-REF-0860` [https://sketchfab.com/3d-models/none-824dfd61f8e348989fd346103c67bd9f], `AVI-REF-0861` [https://sketchfab.com/3d-models/none-482b24f66b1942ee98f015f717814094]):** Collings' three modular kits are the corpus's strongest empirical proof of Victorian WebGL feasibility. *Victorian Room* (`8.25/10`) frames a detective's firelit study filled with scattered notes and sketches at `98,893` faces; *Victorian Living Room* (`7.88/10`) packs 50+ distinct furnishings, frames, candles, and plants into `104,981` faces; *Victorian Hallway* (`8.00/10`) demonstrates why narrow corridors with staircases and antique desks (`139,367` faces) require constrained rail or first-person cameras rather than free orbit that clips through walls.
- **Austin Beaulier (`AVI-REF-0830`, `https://sketchfab.com/3d-models/none-6b26a03bcda84b0fbdb8576678725785`, Score 7.62/10):** Digitizing Michael C. McMillen's miniature assemblage *Bunker Hill* at `121,098` faces demonstrates how physical diorama memory artifacts can be scanned and optimized for browser inspection—provided they are staged with custom chiaroscuro lighting and memory hotspots rather than an unadorned turntable.

---

### 4.3 Historical Victorian, Architectural, Photographic & Botanical Masters (7 Spotlights)

All historical entries below were verified via official museum/archive APIs (`Victoria & Albert Museum V&A API`, `Cleveland Museum of Art Open Access`, `Wikimedia Commons`, `Internet Archive`) and contain **zero** interactive web runtime tokens—their role is authentic material, lighting, tonal, and curatorial grammar.

| Historical Creator / Collection | Corpus Count & Primary Ref IDs | Archive Platform(s) | Top Deep Score | Medium & Material Grammar | Avi Gallery Art-Direction & Artifact Translation |
|---|---|---|---:|---|---|
| **Unrecorded Keepsake Maker (CMA)** | `AVI-REF-1048` (7 CMA unrecorded entries total) | Cleveland Museum of Art | **8.00/10** | Enamel portraits, copper-alloy bezels, leather case, metal push-clasp, velvet lining, hair ornaments (c. 1870s) | Gold-standard **hero memory vessel**: multi-material PBR hinged locket/case acting as an interactive memory-unlock artifact |
| **Catherine Mary Wood** | `AVI-REF-0972` | V&A API (`O1430960`) | **7.62/10** | 1870 photograph album combining real portraits, painted environments, black-and-gold geometric binding | Inspires layered 2D-in-3D collage planes, cutout photo decals, and affectionate human humor (avoiding gimmicky 2D flipbooks) |
| **Giovanni Battista Piranesi** (+ Francesco Piranesi, uploader Gusano42) | **30** entries (`AVI-REF-1147`, `1148`, `1149`, `1065`, `1067`, `1064`) | Wikimedia Commons, CMA | **7.62/10** | 18th-c. intaglio etching, engraving, sulphur tint/open bite, burnishing, brown/gray ink washes | Dramatic scale contrast, stepped-arch spatial rhythm, cantilevered bridges, and chiaroscuro vertical shafts for monumental vault corridors (avoiding dungeon motifs and mipmap-shimmering cross-hatch) |
| **Julia Margaret Cameron** (+ Henry Herschel Hay Cameron / Adam Cuerden) | **22** entries (`AVI-REF-1162`, `1164`, `0924`, `1044`) | V&A API, CMA, Wikimedia Commons | **7.38/10** | 1864–1874 albumen prints (wet collodion negatives) & carbon prints (Tennyson, Darwin, Julia Jackson) | Soft-focus vignette, warm albumen/carbon tonal curve, and directional key lighting to give archived portraits physical presence in dark Victorian rooms |
| **James Reynolds** (+ engraver John Emslie) | `AVI-REF-1251` | Internet Archive | **7.12/10** | 1859 London hand-colored engraved scientific chart (*View of nature in all climates*) | Stratified climatic diagrams and engraved solar-angle graphics for chapter dividers or an estate/memory atlas |
| **William Henry Millais** & **Pre-Raphaelite Circle** (D. G. Rossetti, E. Burne-Jones, W. Morris) | `AVI-REF-1028` (Millais); `AVI-REF-0889` (Burne-Jones); 10 each for **William Morris** (`AVI-REF-0910`) & **Dante Gabriel Rossetti** (`AVI-REF-0894`) | V&A API, CMA | **7.00/10** | 1860 watercolor/gouache with scratch-away highlights & margin color tests (`1028`); 1880 oil glazes (`0889`); Morris textiles | Garden-steps outdoor-to-interior threshold motif and margin color swatches (`1028`); translucent drapery glazes (`0889`); authentic Morris wallpaper/textile pattern grammar (`0910`) |
| **Anna Atkins** | **15** entries (`AVI-REF-1107`, `1109`, `1097`) | Wikimedia Commons, CMA | **6.88/10** | 1840s–1854 cyanotype contact photograms on paper (*Ferns*, *Cystoseira ericoides*, *Scolopendrium Vulgare*) | Prussian-blue cyanotype palette, translucent contact shadows, and taxonomic specimen-album typography for conservatory drawers & memory imprints |

#### Selected Verified Historical URLs
- **Catherine Mary Wood — *Wood Family Album* (`AVI-REF-0972`, 7.62/10):** [collections.vam.ac.uk/item/O1430960/](https://collections.vam.ac.uk/item/O1430960/)
- **Unrecorded Artist (CMA) — *Case with portraits of a man and woman and hair ornaments* (`AVI-REF-1048`, 8.00/10):** [clevelandart.org/art/2017.9](https://clevelandart.org/art/2017.9)
- **Giovanni Battista Piranesi — *The Giant Wheel* (`AVI-REF-1147`, 7.62/10):** [commons.wikimedia.org/wiki/File:Giovanni_Battista_Piranesi,_Italian_-_The_Giant_Wheel_-_Google_Art_Project.jpg](https://commons.wikimedia.org/wiki/File:Giovanni_Battista_Piranesi,_Italian_-_The_Giant_Wheel_-_Google_Art_Project.jpg)
- **Giovanni Battista Piranesi (via Gusano42) — *L'Arche aux gradins* (`AVI-REF-1148`, 7.50/10):** [commons.wikimedia.org/wiki/File:Giovanni_Battista_Piranesi,_Le_Carceri_d%27Invenzione,_planche_XI,_L%27Arche_aux_gradins.jpg](https://commons.wikimedia.org/wiki/File:Giovanni_Battista_Piranesi,_Le_Carceri_d%27Invenzione,_planche_XI,_L%27Arche_aux_gradins.jpg)
- **Giovanni Battista Piranesi — *Prisoners on a Projecting Platform, Plate 10* (`AVI-REF-1065`, 7.38/10):** [clevelandart.org/art/1941.26.8](https://clevelandart.org/art/1941.26.8)
- **Julia Margaret Cameron — *Alfred Tennyson* (`AVI-REF-1162`, 7.38/10):** [commons.wikimedia.org/wiki/File:Alfred_Tennyson,_by_Julia_Margaret_Cameron.jpg](https://commons.wikimedia.org/wiki/File:Alfred_Tennyson,_by_Julia_Margaret_Cameron.jpg)
- **Julia Margaret Cameron / Adam Cuerden — *Charles Darwin, c. 1868* (`AVI-REF-1164`, 7.38/10):** [commons.wikimedia.org/wiki/File:Charles_Darwin_by_Julia_Margaret_Cameron,_c._1868.jpg](https://commons.wikimedia.org/wiki/File:Charles_Darwin_by_Julia_Margaret_Cameron,_c._1868.jpg)
- **James Reynolds & John Emslie — *View of nature in all climates* (`AVI-REF-1251`, 7.12/10):** [archive.org/details/dr_view-of-nature-in-all-climates-from-the-equator-to-the-arctic-circle-feby-14340002](https://archive.org/details/dr_view-of-nature-in-all-climates-from-the-equator-to-the-arctic-circle-feby-14340002)
- **Anna Atkins — *Ferns. Specimen of Cyanotype, 1840s* (`AVI-REF-1107`, 6.88/10):** [commons.wikimedia.org/wiki/File:Anna_Atkins,_Ferns._Specimen_of_Cyanotype,_1840s,_NGA_136477.jpg](https://commons.wikimedia.org/wiki/File:Anna_Atkins,_Ferns._Specimen_of_Cyanotype,_1840s,_NGA_136477.jpg)
- **William Henry Millais — *Steps in a Garden* (`AVI-REF-1028`, 7.00/10):** [clevelandart.org/art/2013.240](https://clevelandart.org/art/2013.240)
- **Sir Edward Coley Burne-Jones — *Cupid's Hunting Fields* (`AVI-REF-0889`, 6.75/10):** [collections.vam.ac.uk/item/O80571/](https://collections.vam.ac.uk/item/O80571/)

---

## 5. Additional High-Scoring Benchmarks & Anti-Pattern Guardrails

### 5.1 Unattributed FWA Architectural Benchmarks (Top 5 Deep Scores)
Five of the highest-scoring references in the 160-entry deep inspection originated on `FWA` (listed in `01_REFERENCE_INDEX.csv` under `FWA Featured Studio / Creator`), providing architectural models that reinforce the named studio findings:
- **`AVI-REF-0261` (*The Manor*, `8.88/10`, [thefwa.com/w/the-manor](https://thefwa.com/w/the-manor)):** #1 ranked reference overall (`victorian_compatibility: 10`, `storytelling_potential: 10`). Models a multi-room atmospheric manor with collectible key fragments and a graceful "painted scroll tour" mobile fallback—just ensure gentle keys rather than frustrating puzzle gates.
- **`AVI-REF-0273` (*Incredible Space*, `8.50/10`, [thefwa.com/w/incredible-space](https://thefwa.com/w/incredible-space)):** `spatial_sophistication: 10`. Demonstrates time-scrubbing across architectural decay/reconstruction states with poetic field notes.
- **`AVI-REF-0263` (*DISC™*, `8.25/10`, [thefwa.com/w/disc](https://thefwa.com/w/disc)):** Dual Wave/Shelf view toggle and tactile "rotate and open" 3D artifact ritual—adaptable directly to Victorian hinged cases (`AVI-REF-1048`), music boxes, and daguerreotypes.
- **`AVI-REF-0269` (*The Last Reviews*, `8.25/10`, [thefwa.com/w/the-last-reviews](https://thefwa.com/w/the-last-reviews)):** `memory_relevance: 10`, `storytelling_potential: 10`. Anchors intimate written marginalia and everyday fragments to specific lost rooms or objects.
- **`AVI-REF-0265` (*Unhued*, `8.00/10`, [thefwa.com/w/unhued](https://thefwa.com/w/unhued)):** Uses a desaturated-to-warm-color restoration mechanic and luminescent guide motif to represent rekindling faded memories.

### 5.2 Anti-Patterns Identified Across the Bottom-15 Deep-Inspected Corpus
Examining the lowest-scoring deep-inspected entries (`2.00/10` to `5.00/10`) establishes explicit guardrails for Avi Gallery:
1. **Never Ship Developer Diagnostic Overlays (`AVI-REF-0424` `4.38/10`, `0426` `4.00/10`, `0427` `3.88/10`, `0430` `4.25/10`, `0432` `4.75/10`):** Raw Three.js testbeds expose `Stats` FPS counters, `lil-gui` panels, `CCDIKHelper` bones, and `TransformControls` gizmos on void stages—all strictly forbidden in visitor-facing rooms.
2. **Never Confuse Editorial/Promotional Wrappers with Spatial 3D (`AVI-REF-0688` `2.00/10`, `0601` `3.62/10`, `0727` `4.00/10`, `0661` `4.50/10`):** Codrops listicles, theme announcements, speaker roundups, and text interviews score high on technical feasibility (`8–10`) only because they are standard HTML pages; they offer zero spatial, lighting, or Victorian memory value.
3. **Never Rely on Uncontextualized Flat Grids or Linear Video (`AVI-REF-1424` `5.00/10`, `1773` `5.00/10`, `1774` `4.38/10`):** Raw Are.na image blocks and passive Vimeo films lack spatial framing and interactive WebGL feasibility.
4. **Never Import Off-Theme 3D Assets or Unlit PSX Corridors (`AVI-REF-0734` `4.75/10`, `1552` `5.00/10`, `1630` `3.75/10`):** Viral Backrooms PSX grit, industrial tugboats, and isolated modern food renders violate both Victorian material integrity and real-time narrative staging.

---

## 6. Actionable Studio-to-Creator Synthesis for Avi Gallery

| Architectural Layer | Recommended Studio & Creator Benchmarks | Concrete Implementation Rule |
|---|---|---|
| **App Shell & Routing** | `Lusion` (`Astro` hoisted bundles), `++hellohello` (`Next.js` `AVI-REF-0070`), `OFF+BRAND` (`The Fold` / `Made Good`) | Keep Next.js SSR semantic headings intact (avoid `makemepulse`'s empty initial HTML `H1-H3` in `AVI-REF-0376`/`0377`) while isolating heavy WebGL scenes behind clean route boundaries |
| **Scene & Timeline State** | `Sindhur Dutta` (`AVI-REF-0692`), `Lewis Webber` (`AVI-REF-0691`), `Haoqi` (`AVI-REF-0690`) | Drive room chapters from one master timeline number, split specialized 3D scenes by responsibility, and share one unified scroll/clock/pointer coordinate source between DOM plaques and WebGL glass |
| **Spatial Navigation** | `Atul` (`AVI-REF-0003`), `Unseen Studio` (`AVI-REF-0274`), `WLCR` (`AVI-REF-0186`), `Tomasz Szmajda` (`AVI-REF-0693`) | Combine radial pedestal orbits (`Parikrama`), estate-map waypoints (`Route 66`), and constrained corridor rails with flat-plane paper-theatre depth for low-GPU vignettes |
| **3D Geometry & Scan Budgets** | `Matthew Collings` (`AVI-REF-0859`–`0861`), `Austin Beaulier` (`AVI-REF-0830`), `Saulius.Zaura` (`AVI-REF-0873`) | Cap full Victorian rooms at **~100k–140k faces** (`Collings`) and scanned miniature vignettes at **~75k–120k faces** (`Beaulier`); never ship raw ~1M-face scans (`Zaura`) |
| **Shaders, Grading & Keepsakes** | `Canberk Polat` (`AVI-REF-0604`), `Propagande` (`AVI-REF-0641`), `Three.js` (`AVI-REF-0465`, `0467`), `CMA` (`AVI-REF-1048`) | Use `LUTPass` (`0465`) for candlelit/sepia grading, `RenderTransitionPass` (`0467`) for ink/paper-burn room dissolves, `TSL/Kuwahara` selectively on painted tableaux, and multi-material PBR hinged cases (`1048`) as interactive memory vessels |
| **Victorian Material & Portrait Grammar** | `Julia Margaret Cameron` (`AVI-REF-1162`/`1164`), `Catherine Mary Wood` (`AVI-REF-0972`), `Anna Atkins` (`AVI-REF-1107`), `Piranesi` (`AVI-REF-1147`), `Morris/Millais` (`0910`/`1028`) | Pair Cameron's warm albumen/carbon vignettes and Wood's collage-album intimacy with Atkins' Prussian-blue cyanotypes, Piranesi's vertical chiaroscuro shafts, and `john-hanusek`'s `"Fig."`-numbered archival labels (`AVI-REF-0181`) |
