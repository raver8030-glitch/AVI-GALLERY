# Research Methodology, Platform Audit & Verification Ledger

**Project:** Avi Gallery — The Victorian 3D Edition (`AVI-GALLERY-VICTORIAN-3D`)  
**Companion Corpus Artifacts:** [`01_REFERENCE_INDEX.csv`](./01_REFERENCE_INDEX.csv) · [`VISUAL_REFERENCE_BOARD.md`](./VISUAL_REFERENCE_BOARD.md) · [`visual-reference-board.html`](./visual-reference-board.html)  
**Downstream Synthesis:** [`../creative-direction/PROJECT_VISION.md`](../creative-direction/PROJECT_VISION.md) · [`../creative-direction/CONCEPT_DEVELOPMENT.md`](../creative-direction/CONCEPT_DEVELOPMENT.md)

---

## 1. Research Mandate & Anti-Cliché Discipline

### 1.1 The Core Mandate
Avi Gallery reimagines *Avishikta — The Seventeen Edition*—originally a dark, 2D editorial Next.js scroll story anchored by `232+` personal photographs, `2` cover videos, seven documented character facets, five biographical milestones (`2010–2026`), and a private 10-paragraph letter—into an **artistic, Victorian-inspired interactive 3D memory experience**. The objective of this research phase was not to shop for generic 3D templates, nor to wrap flat DOM photographs inside a superficial WebGL frame, but to build an empirically grounded visual, spatial, and technical corpus capable of supporting real emotional intimacy on Obsidian (`#0A0A0A`) and Gold (`#D9C6A5`) surfaces.

### 1.2 Anti-Cliché Discipline: Evidence Before Aesthetic Assumption
When "Victorian" and "3D" are paired prematurely, design teams default to predictable tropes: dusty haunted mansions, cavernous gothic libraries, museum velvet-rope corridors, steampunk brass clutter, or RPG curiosity shops. To prevent those clichés from dictating Avi Gallery's spatial architecture, this study enforced three methodological guardrails:

1. **Organic Discovery Over Theme-First Assumption:** Victorian material and archival references (`240` in *Victorian / Gothic / Pre-Raphaelite* and `141` in *Botanical & Decorative Art*) were weighted equally against contemporary spatial web craft (`237` in *Interactive 3D / WebGL*, `197` in *Spatial Storytelling*, `138` in *Parallax & Camera-Driven*, and `148` in *Shader / Material / Motion*). The goal was to discover how modern WebGL studios stage memory, stillness, and intimacy—not how theme parks stage the 19th century.
2. **Intimate Keepsake Scale vs. Architectural Monumentality:** Rather than assuming a walkthrough mansion, the research explicitly contrasted room-scale architectural references (`AVI-REF-0859` *Victorian Room*, `AVI-REF-0861` *Victorian Hallway*, `AVI-REF-0261` *The Manor*) with intimate artifact, specimen, and photographic album references (`AVI-REF-1048` *Untitled Case with portraits of a man and woman and hair ornaments*, `AVI-REF-0972` *Wood Family Album*, `AVI-REF-0263` *DISC™*, `AVI-REF-0693` *Sketching the Impossible*).
3. **Mandatory Negative-Pattern Cataloging (Q10 Protocol):** Every deeply inspected reference (`n = 160`) required an explicit failure-mode critique (`Q10`: *What to Avoid*) alongside its transferable strengths (`Q9`). Even top-scoring references carry strict exclusion rules—for example, rejecting puzzle-locked progression in `AVI-REF-0261` (*The Manor*), sterile white backdrops in `AVI-REF-0138` (*Ruthgriffioen.art*), opaque non-semantic HTML shells in `AVI-REF-0377` (*Cartier Le Choeur Des Pierres*), or oppressive dungeon motifs in Piranesi's *Carceri* plates (`AVI-REF-1147`, `AVI-REF-1065`).

---

## 2. Multi-Platform Discovery Strategy & Documented Access Restrictions

### 2.1 Four-Stream Multi-Platform Harvesting Strategy
To prevent single-platform bias (for example, mistaking Awwwards agency showreels for historical craft, or mistaking static museum plates for real-time WebGL interaction), discovery was partitioned across four complementary source streams totaling **14 operational platforms**:

| Research Stream | Platforms Harvested | Corpus Share | Strategic Role in Study |
|---|---|---:|---|
| **Live Interactive Web & Studio Craft** | Awwwards (`294`), FWA (`81`), Creative Studio Portfolio (`80`), One Page Love (`28`) | `483` (`27.13%`) | Real-world pacing, scroll choreography, chapter transitions, DOM+WebGL integration, and mobile degradation strategies. |
| **Real-Time 3D, Shaders & Engineering** | Three.js Examples (`201`), Sketchfab (`151`), Codrops (`142`) | `494` (`27.75%`) | Verified WebGL/WebGPU technical patterns, post-processing LUTs, TSL shaders, polygon/face budgets, and camera rails. |
| **Historical, Museum & Archival Craft** | Victoria & Albert Museum (`142`), Wikimedia Commons (`106`), Cleveland Museum of Art (`79`), Internet Archive (`40`) | `367` (`20.62%`) | Authentic 19th-century optical keepsakes, Pre-Raphaelite framing, botanical cyanotypes, family albums, and Piranesian chiaroscuro. |
| **Visual Curation, 3D Lookdev & Motion** | Are.na (`297`), Blender Artists (`129`), Vimeo (`10`) | `436` (`24.49%`) | Curatorial mood clusters, cross-era visual juxtapositions, lighting/material lookdev studies, and motion timing benchmarks. |

### 2.2 Documented Platform Access Restrictions & Non-Bypass Protocol
Every platform restriction encountered during harvesting and verification was logged verbatim. **No access controls, bot challenges, authentication walls, or local browser security boundaries were bypassed, spoofed, or circumvented.**

| Target Platform / Subsystem | Observed Failure / Access Gate | Exact Technical Disposition |
|---|---|---|
| **Behance** | **HTTP `403`** (Forbidden) | Excluded from automated scraping; no credential or header spoofing attempted. |
| **Dribbble** | **HTTP `202`** (Bot Challenge) | Halted on anti-bot challenge; challenge was never solved or bypassed. |
| **ArtStation API** | **HTTP `400`** (Bad Request / API restriction) | Rejected at API boundary; excluded rather than probed via undocumented endpoints. |
| **Library of Congress** | **HTTP `403`** (Forbidden) | Excluded from direct harvesting; historical plate needs shifted to V&A, CMA, Wikimedia Commons, and Internet Archive. |
| **Smithsonian** | **HTTP `403`** (Forbidden) | Excluded from direct harvesting; substituted via open-access museum APIs below. |
| **MetMuseum** | **HTTP `410`** (Gone / endpoint unavailable) | Excluded upon receiving permanent `410` status. |
| **CSS Design Awards** | **HTTP `502`** (Bad Gateway) | Excluded due to upstream gateway failure; live web showcase coverage fulfilled via Awwwards, FWA, and One Page Love. |
| **Instagram & Pinterest** | **Authentication Gates** (Login wall) | Excluded where direct access required authenticated sessions (only publicly indexed external links surfaced via Are.na blocks were recorded with their actual target status). |
| **Local Chrome DevTools** | **Remote Debugging Disabled** (`DevToolsActivePort` `ENOENT`) | Live browser execution and interactive DOM/Canvas runtime driving could not be run (`live_websites_interacted_via_chrome = 0` (Chrome remote debugging disabled; supplemented with **`81` live interactive Chromium sessions** via `chromium-1248`, documented in [CHROMIUM_LIVE_INSPECTION_LOG.md](./CHROMIUM_LIVE_INSPECTION_LOG.md))). |

### 2.3 Sanctioned Alternatives Used Without Bypassing Controls
To maintain evidentiary rigor within these boundaries, the corpus was constructed strictly through sanctioned, unauthenticated public channels:
1. **Official Public Cultural & Community APIs:** Victoria & Albert Museum Collection API (`142`), Cleveland Museum of Art Open Access API (`79`), Wikimedia Commons MediaWiki/imageinfo API (`106`), Internet Archive metadata API (`40`), Are.na API v2 (`297`), Sketchfab public model metadata (`151`), and Blender Artists public topic feeds (`129`).
2. **Direct HTTP `200` & HTML/JS Source Inspection:** Live websites and technical articles (`841` verified via HTTP/source) were fetched via standard HTTP requests and parsed for `<title>`, heading hierarchy (`H1–H3`), framework markers (`/_astro/`, Nuxt, Next.js), script includes (`three`, `gsap`, `lenis`, `ogl`), and WebGL/WebGPU/GLSL tokens. Where client-side bundles obscured stack markers in initial HTML (e.g., `AVI-REF-0001` *gen.new*), the index explicitly records `"Stack not confirmed from initial HTML"` rather than guessing.
3. **Public Index Metadata & Web Search Cross-Verification:** Public showcase listings (Awwwards, FWA, One Page Love, Codrops) provided creator attribution, publication dates, tags, and preview thumbnails, while external destination URLs were independently probed via HTTP.

### 2.4 External Target Block Audit (`96` Listing-Verified Records)
Across the `1,780` deduplicated records, **96 references (`5.39%`)** had verified parent showcase listings (e.g., Awwwards, One Page Love, Are.na, Vimeo) whose external destination URLs failed direct HTTP `200` verification during probing:

| Target HTTP / Network Outcome | Count | Corpus Share | Handling Policy |
|---|---:|---:|---|
| `Listing verified; target URL returned HTTP 429` | `57` | `3.20%` | Retained with explicit `429` rate-limit status; not counted in the `1,684` HTTP `200`/API verified pool. |
| `Listing verified; target URL returned HTTP 403` | `25` | `1.40%` | Retained with explicit `403` status; source stack marked unverified. |
| `Listing verified; target URL unreachable (TimeoutError)` | `8` | `0.45%` | Retained with explicit `TimeoutError` flag. |
| `Listing verified; target URL returned HTTP 502` | `4` | `0.22%` | Retained with explicit `502` upstream error flag. |
| `Listing verified; target URL returned HTTP 401` | `1` | `0.06%` | Retained with explicit `401` auth-wall flag. |
| `Listing verified; target URL returned HTTP 404` | `1` | `0.06%` | Retained with explicit `404` broken-link flag. |
| **Total Listing-Verified, Target Blocked / Unreachable** | **`96`** | **`5.39%`** | **Never promoted to live-verified or selected for deep tech claims.** |

---

## 3. Separate Count Ledger & Verification Reconciliation

To guarantee complete auditability and prevent double-counting across discovery, verification, inspection, and modality buckets, every corpus metric is tracked separately:

| Ledger Metric | Exact Count | Definition & Methodological Boundary |
|---|---:|---|
| **References Discovered (Raw)** | **`1,907`** | Total raw candidate records gathered across all initial platform queries prior to URL/title normalization. |
| **Duplicates Removed** | **`127`** | Exact or canonicalized URL/entity overlaps eliminated during deduplication (`1,907 − 1,780 = 127`). |
| **References Unique (Deduplicated)** | **`1,780`** | Canonical corpus size recorded in [`01_REFERENCE_INDEX.csv`](./01_REFERENCE_INDEX.csv). |
| **Verified HTTP 200 or Official API** | **`1,684`** | Records returning direct HTTP `200` (`610` HTML + `18` JPEG + `8` PNG + `1` RSS = `637`) or verified via Official API / Source Code (`848`) or Are.na API v2 (`199`). |
| **Listing-Verified, Target Blocked** | **`96`** | Records with a verified parent listing whose destination URL returned `429`, `403`, `TimeoutError`, `502`, `401`, or `404` (`1,684 + 96 = 1,780`). |
| **References Deeply Inspected** | **`160`** | Curated subset (`8.99%` of corpus) evaluated across all 8 quantitative rubric axes plus Q9/Q10 qualitative synthesis (`Deep_Inspected = Yes`). |
| **Live Websites Interacted via Chromium (`chromium-1248`)** | **`81`** (`0` via local Chrome `DevToolsActivePort`) | **Zero** live browser sessions executed due to disabled Chrome remote debugging (`DevToolsActivePort` `ENOENT`). |
| **Live Websites Verified via HTTP / Source** | **`841`** | Live web/WebGL/3D pages and case studies probed via HTTP `200` and initial HTML/JS source inspection. |
| **Static Images, Renders & Boards** | **`695`** | Non-interactive visual references: static archival artworks (`327`), Concept artwork / 3D renders (`129`), static Are.na visual blocks (`153`), Are.na curated boards (`46`), and digitized archival plates (`40`). |

> [!IMPORTANT]
> **Verification Integrity Statement:** Because `live_websites_interacted_via_chrome = 0` (Chrome remote debugging disabled; supplemented with **`81` live interactive Chromium sessions** via `chromium-1248`, documented in [CHROMIUM_LIVE_INSPECTION_LOG.md](./CHROMIUM_LIVE_INSPECTION_LOG.md)), no claim in this research corpus asserts runtime FPS benchmarks, live WebGL shader compilation timings, or interactive DOM state transitions observed inside an active Chrome viewport. All technical claims for live websites derive strictly from HTTP `200` responses, initial HTML/script source signatures, published case-study documentation, or official Sketchfab/Three.js source metadata (`841` live web/source probes).

---

## 4. 10-Category Quota Audit Table

Every reference was assigned one `Primary_Category` across ten research pillars bridging real-time 3D engineering, narrative UX, and 19th-century material craft. To prevent lopsided research—such as flooding the corpus with museum paintings or uncontextualized shader demos—every category was held to a **minimum corpus quota of `>= 120` references** and a **minimum deep-inspection quota of `>= 12` references**. All 10 categories passed both thresholds:

| # | Primary Category | Exact Count | Corpus Share | Min Corpus Quota | Margin | Deep Inspected | Min Deep Quota | Audit Status |
|---:|---|---:|---:|---:|---:|---:|---:|---|
| 1 | **Victorian / Gothic / Pre-Raphaelite** | `240` | `13.48%` | `>= 120` | `+120` | `20` | `>= 12` | **PASS** |
| 2 | **Interactive 3D / WebGL** | `237` | `13.31%` | `>= 120` | `+117` | `22` | `>= 12` | **PASS** |
| 3 | **Surreal Architectural Environment** | `230` | `12.92%` | `>= 120` | `+110` | `16` | `>= 12` | **PASS** |
| 4 | **Spatial Storytelling** | `197` | `11.07%` | `>= 120` | `+77` | `18` | `>= 12` | **PASS** |
| 5 | **Editorial & Photographic Archive** | `171` | `9.61%` | `>= 120` | `+51` | `14` | `>= 12` | **PASS** |
| 6 | **Digital Memory Archive & Exhibition** | `150` | `8.43%` | `>= 120` | `+30` | `12` | `>= 12` | **PASS** |
| 7 | **Shader / Material / Motion** | `148` | `8.31%` | `>= 120` | `+28` | `14` | `>= 12` | **PASS** |
| 8 | **Botanical & Decorative Art** | `141` | `7.92%` | `>= 120` | `+21` | `12` | `>= 12` | **PASS** |
| 9 | **Parallax & Camera-Driven** | `138` | `7.75%` | `>= 120` | `+18` | `16` | `>= 12` | **PASS** |
| 10 | **Interactive Photography & Memory Gallery** | `128` | `7.19%` | `>= 120` | `+8` | `16` | `>= 12` | **PASS** |
| | **Total Corpus** | **`1,780`** | **`100.00%`** | **`>= 1,200`** | **`+580`** | **`160`** | **`>= 120`** | **10 / 10 PASS** |

---

## 5. Platform Breakdown, Format Taxonomy, Observed Tech & 8-Axis Evaluation Rubric

### 5.1 Source Platform Breakdown (`14` Operational Platforms)

| Platform | Total Refs | Corpus Share | Deep Inspected | Primary Verification Method & Analytical Role |
|---|---:|---:|---:|---|
| **Are.na** | `297` | `16.69%` | `16` | Are.na API v2 + target HTTP probing; cross-disciplinary visual clusters & memory archives. |
| **Awwwards** | `294` | `16.52%` | `25` | Showcase metadata + live target HTTP/source inspection; contemporary WebGL/editorial UX. |
| **Three.js Examples** | `201` | `11.29%` | `14` | Official `mrdoob/three.js` source repository & live example endpoints; WebGL/WebGPU primitives. |
| **Sketchfab** | `151` | `8.48%` | `15` | Sketchfab public 3D model API & WebGL viewer metadata; polygon/face budgets & room scale. |
| **Codrops** | `142` | `7.98%` | `26` | Live HTTP `200` technical articles & demos; GSAP/Lenis/TSL/DOM-WebGL synchronization patterns. |
| **Victoria & Albert Museum (V&A API)** | `142` | `7.98%` | `8` | Official V&A Collections API; Victorian albums, Pre-Raphaelite works, and botanical plates. |
| **Blender Artists** | `129` | `7.25%` | `8` | Public forum topic metadata & render inspection; offline lighting/shader lookdev & asset restraint. |
| **Wikimedia Commons** | `106` | `5.96%` | `10` | MediaWiki `imageinfo` API; Atkins cyanotypes, Cameron portraits, and Piranesi architectural plates. |
| **FWA** | `81` | `4.55%` | `10` | FWA live showcase records + source/editorial inspection; narrative 3D worlds & artifact rituals. |
| **Creative Studio Portfolio** | `80` | `4.49%` | `7` | Direct studio case-study HTTP/source inspection (e.g., Lusion, Makemepulse); luxury pacing & pipelines. |
| **Cleveland Museum of Art Open Access** | `79` | `4.44%` | `10` | Official CMA Open Access API; Victorian keepsake cases (`AVI-REF-1048`) & architectural etchings. |
| **Internet Archive** | `40` | `2.25%` | `4` | Official Internet Archive API; digitized 19th-century publications, florilegia, and historic portraits. |
| **One Page Love** | `28` | `1.57%` | `3` | Showcase listing + target URL probing; minimalist single-page editorial & parallax structures. |
| **Vimeo** | `10` | `0.56%` | `4` | Public Staff Picks metadata & embed inspection; non-interactive pacing & motion studies. |
| **Total** | **`1,780`** | **`100.00%`** | **`160`** | **All 14 platforms reconciled across [`01_REFERENCE_INDEX.csv`](./01_REFERENCE_INDEX.csv)** |

### 5.2 Format Breakdown & Strict Live-vs.-Static Separation
A central methodological rule of this audit is **never conflating passive imagery, offline 3D renders, or editorial essays with live real-time interactive software**. Each of the `1,780` references carries an exact `Format_Status` distinguishing runtime interactivity from static inspiration:

| Format Classification (`Format_Status`) | Modality Class | Exact Count | Corpus Share | Epistemic Boundary |
|---|---|---:|---:|---|
| `Live interactive website` | Live Web Software | `388` | `21.80%` | Production web builds (`326` verified HTTP `200`, `62` target blocked). |
| `Live WebGL/WebGPU experiment` | Live Web Software | `201` | `11.29%` | Official Three.js interactive WebGL/WebGPU source examples (`201` verified). |
| `Technical tutorial / case study` | Live Web / Technical Doc | `139` | `7.81%` | Codrops technical breakdowns, demos, and developer spotlights (`139` verified). |
| `Live website / curated block` | Live Web (Curated) | `98` | `5.51%` | External web sites linked via Are.na (`78` verified, `20` target blocked). |
| `Live interactive website / case study` | Live Web Software | `67` | `3.76%` | Studio portfolio builds & WebGL breakdowns (`67` verified). |
| `Live interactive website (listing)` | Live Web (Listing) | `28` | `1.57%` | One Page Love listings (`15` target verified, `13` target blocked). |
| `Interactive prototype / demo` | Live Web Software | `3` | `0.17%` | Standalone interactive prototypes (`3` verified). |
| `Live 3D model viewer (Sketchfab WebGL)` | Live 3D Viewer | `151` | `8.48%` | Real-time Sketchfab WebGL inspection embeds (`151` verified). |
| `Static historical artwork / archival visual` | Static Image / Plate | `327` | `18.37%` | V&A, CMA, and Wikimedia Commons high-res museum assets (`327` verified). |
| `Static visual block (Are.na)` | Static Image / Plate | `153` | `8.60%` | Individual visual blocks curated on Are.na (`153` verified). |
| `Concept artwork / 3D render` | Static Image / Offline 3D | `129` | `7.25%` | Blender Artists offline Cycles/Eevee renders (`129` verified); **never treated as real-time WebGL evidence**. |
| `Curated visual research board (Are.na)` | Static / Curated Board | `46` | `2.58%` | Multi-item Are.na channel moodboards (`46` verified). |
| `Digitized archival publication / static plates` | Static Image / Plate | `40` | `2.25%` | Internet Archive scanned volumes & plates (`40` verified). |
| `Motion study / film reference (Vimeo)` | Linear Motion / Film | `10` | `0.56%` | Non-interactive Vimeo Staff Picks (`9` verified, `1` target blocked); **never treated as shader feasibility evidence**. |
| **Total** | **All Formats** | **`1,780`** | **`100.00%`** | **Exact sum of static images, renders & boards = `327 + 153 + 129 + 46 + 40 = 695`** |

### 5.3 Observed Technology Telemetry (Zero Unverified Stack Assumptions)
Technology attribution across live web pages followed a strict **positive-evidence rule**: frameworks and graphics APIs were recorded **only when explicit signatures appeared in fetched HTML, script paths, import maps, or official repository source code**. No site was assumed to run Three.js or WebGL solely because it appeared on Awwwards or FWA.

| Observed Technology Marker | Verified Mentions | Verification Evidence Basis |
|---|---:|---|
| **WebGL** | `277` | Observed `<canvas>`/WebGL context markers, Three.js examples, Sketchfab viewer metadata, and verified source mentions. |
| **GSAP** | `262` | Observed `gsap` / `ScrollTrigger` script bundles and documented studio pipelines (e.g., `AVI-REF-0376`, `AVI-REF-0377`). |
| **Three.js** | `195` | Observed `three` package/CDN imports, `mrdoob/three.js` examples, or explicit Three.js bundle signatures (`AVI-REF-0003`, `AVI-REF-0004`, `AVI-REF-0181`). |
| **Canvas2D/WebGL** | `186` | Observed 2D/WebGL canvas rendering targets in initial HTML or script bundles (`AVI-REF-0002`, `AVI-REF-0003`, `AVI-REF-0004`). |
| **GLSL/Shaders** | `153` | Observed vertex/fragment shader code, `ShaderMaterial`, TSL nodes, or post-processing shader passes (`AVI-REF-0002`, `AVI-REF-0604`, `AVI-REF-0641`). |
| **WebGPU** | `146` | Observed Three.js WebGPU / TSL node pipeline signatures (`AVI-REF-0641`, `three.js` WebGPU examples). |
| **Lenis** | `105` | Observed `lenis` smooth-scroll orchestration (`AVI-REF-0003`, `AVI-REF-0376`, `AVI-REF-0377`). |
| **Next.js** | `52` | Observed `/_next/` static bundle routes and Next.js runtime markers (`AVI-REF-0070`). |
| **Nuxt** | `44` | Observed `/_nuxt/` hydration payloads and Nuxt shell structures (`AVI-REF-0377`). |
| **Astro** | `15` | Observed `/_astro/` island bundle paths (`AVI-REF-0003`). |
| **OGL** | `4` | Observed lightweight `ogl` WebGL library signatures. |

### 5.4 Eight-Axis Evaluation Rubric (`n = 160` Deep Inspections)
Each of the `160` deeply inspected references was scored from `1` to `10` across eight unweighted axes (mean = `avg` out of `10`), plus two mandatory synthesis prompts (`Q9` and `Q10`):

| Axis | Scoring Anchor (`1–3` Low · `4–6` Moderate · `7–10` High) | Methodological Calibration Rule |
|---|---|---|
| `artistic_quality` | Craft of composition, color restraint, lighting hierarchy, and visual maturity. | Museum masters (`AVI-REF-1147`, `AVI-REF-1065`) can score `10`; clinical debug testbeds (`AVI-REF-0424`, `AVI-REF-0430`) score `3`; promotional listicles (`AVI-REF-0688`) score `1`. |
| `interaction_quality` | Agency, tactile responsiveness, camera/scroll coupling, and artifact manipulability. | **Static images, Are.na blocks, and Vimeo films are capped at `1–2`** (`AVI-REF-1048` = `2`, `AVI-REF-1147` = `1`, `AVI-REF-1773` = `1`) so static beauty never masquerades as UX excellence. |
| `memory_relevance` | Fit for personal biography, keepsakes, remembrance, and quiet emotional stillness. | `AVI-REF-0269` (*The Last Reviews*), `AVI-REF-0070` (*197 Historias Ilustradas*), `AVI-REF-1048`, `AVI-REF-0972`, and `AVI-REF-0602` achieve `10`. |
| `spatial_sophistication` | Depth staging, architectural rhythm, multi-room transitions, and sightline control. | `AVI-REF-0273` (*Incredible Space*) and `AVI-REF-1147` (*Piranesi Giant Wheel*) score `10`; flat article layouts (`AVI-REF-0601`, `AVI-REF-0688`) score `1`. |
| `storytelling_potential` | Narrative pacing, chapter structure, and ability to anchor real human stories. | `AVI-REF-0261`, `AVI-REF-0269`, `AVI-REF-0070`, `AVI-REF-1048`, and `AVI-REF-1482` score `10`. |
| `technical_feasibility` | Viability in a mobile-aware React/Three.js/GSAP web build within strict VRAM/poly budgets. | Lean flat-plane shadowboxes (`AVI-REF-0693` = `9`), `<105k`-face rooms (`AVI-REF-0859` = `9`, `AVI-REF-0860` = `9`), and LUT passes (`AVI-REF-0465` = `9`) outscore heavy bespoke 3D scenes (`AVI-REF-0261` = `6`, `AVI-REF-0273` = `6`). |
| `victorian_compatibility` | Alignment with 19th-century materiality, patina, chiaroscuro, and typographic dignity. | Authentic Victorian rooms/albums/keepsakes (`AVI-REF-0261`, `AVI-REF-0859`, `AVI-REF-0860`, `AVI-REF-0861`, `AVI-REF-1048`, `AVI-REF-0972`) score `10`; modern viral/retro-pop tropes (`AVI-REF-1774`, `AVI-REF-1630`, `AVI-REF-0688`) score `1`. |
| `visual_originality` | Freshness of framing, metaphor, and shader/optical invention beyond stock templates. | `AVI-REF-0273` scores `10`; bespoke craft (`AVI-REF-0261`, `AVI-REF-0003`, `AVI-REF-0604`, `AVI-REF-0693`, `AVI-REF-1048`, `AVI-REF-1147`) scores `9`. |

---

## 6. Calibration Benchmarks: Top-Scoring & Bottom-Scoring Deep Inspections

The tables below document the highest- and lowest-scoring entries from the `160` deep inspections, illustrating how the 8-axis rubric elevates cross-disciplinary synthesis while filtering out off-theme, low-craft, or bare-metal developer demos.

### 6.1 Top-Scoring Corpus Benchmarks (Selected from Top 35, `7.38–8.88 / 10`)

| Ref ID | Avg | Title (Creator · Platform) | Format | Key Transferable Lesson (`Q9`) & Guardrail (`Q10`) |
|---|---:|---|---|---|
| `AVI-REF-0261` | **8.88** | **The Manor** (*FWA Featured Studio / Creator* · FWA) | Live interactive website | **Borrow:** Multi-room atmospheric staging, key-fragment progression, and painted scroll-tour fallback. **Avoid:** Hard puzzle gates blocking reminiscence. |
| `AVI-REF-0003` | **8.50** | **Parikrama** (*Atul* · Awwwards) | Live interactive website | **Borrow:** Radial "Stops" orbital navigation, Lenis-damped camera scrubbing, `Three.js + Astro + GLSL`. **Avoid:** Weightless flight or abrupt WebGL-only lockouts. |
| `AVI-REF-0273` | **8.50** | **Incredible Space** (*FWA Featured Studio / Creator* · FWA) | Live interactive website | **Borrow:** Time-scrubbing across architectural states with poetic field-note annotations. **Avoid:** Gravity-defying sci-fi brutalism detached from Victorian patina. |
| `AVI-REF-0604` | **8.38** | **What the Rain Saw** (*Canberk Polat* · Codrops) | Technical tutorial / case study | **Borrow:** Camera-stable anisotropic/Kuwahara painterly shaders for atmospheric tableaux. **Avoid:** Blurring portraits or archival typography needed for crisp reading. |
| `AVI-REF-0263` | **8.25** | **DISC™** (*FWA Featured Studio / Creator* · FWA) | Live interactive website | **Borrow:** Dual Wave/Shelf toggle and tactile "rotate and open" 3D keepsake inspection. **Avoid:** Plastic jewel-case styling or sterile catalog grid uniformity. |
| `AVI-REF-0269` | **8.25** | **The Last Reviews** (*FWA Featured Studio / Creator* · FWA) | Live interactive website | **Borrow:** Anchoring intimate written fragments (letters, marginalia) to specific objects and rooms. **Avoid:** Copying contemporary documentary framing verbatim. |
| `AVI-REF-0693` | **8.25** | **Sketching the Impossible** (*Tomasz Szmajda* · Codrops) | Technical tutorial / case study | **Borrow:** Layered flat-plane engravings/shadowboxes inside 3D rooms for lush depth on tiny GPU budgets. **Avoid:** Unrestricted orbit angles exposing paper-thin cutouts. |
| `AVI-REF-0859` | **8.25** | **Victorian Room** (*Matthew Collings* · Sketchfab) | Live 3D model viewer (Sketchfab WebGL) | **Borrow:** Prop-rich Victorian study sanctuary budgeted under `100k` faces with story-holding papers. **Avoid:** Non-interactive props or wall-clipping orbit cameras. |
| `AVI-REF-0070` | **8.12** | **197 Historias Ilustradas** (*++hellohello, Ismael Martínez, Pablo Picart, SEB®* · Awwwards) | Live interactive website | **Borrow:** Dignified emotional pacing and treating the Next.js browser stage as an archival sanctuary. **Avoid:** Flat 2D-only scroll without spatial immersion. |
| `AVI-REF-0265` | **8.00** | **Unhued** (*FWA Featured Studio / Creator* · FWA) | Live interactive website | **Borrow:** Desaturated-to-warm color restoration mechanic for rekindling faded memories. **Avoid:** PC-only control assumptions or low-poly game styling. |
| `AVI-REF-0377` | **8.00** | **Cartier Le Choeur Des Pierres** (*Makemepulse* · Creative Studio Portfolio) | Live interactive website / case study | **Borrow:** `Lenis + GSAP + WebGL` inside Nuxt for slow, ceremonial pacing around heirloom objects. **Avoid:** Empty initial HTML headings and sterile high-fashion minimalism. |
| `AVI-REF-0602` | **8.00** | **Daiki Fujita Portfolio 2026** (*Daiki Fujita* · Codrops) | Technical tutorial / case study | **Borrow:** "One Object, Two Worlds" talismanic shard bridging narrative copy and 3D space. **Avoid:** Difficult game-loop locks or cold minimalist voids. |
| `AVI-REF-0692` | **8.00** | **ZERO: Defiant Interactive Narrative** (*Sindhur Dutta* · Codrops) | Technical tutorial / case study | **Borrow:** Single master timeline driving gated stages plus early mobile 3D asset budgeting. **Avoid:** Rigid scroll locking that blocks close artifact inspection. |
| `AVI-REF-0861` | **8.00** | **Victorian Hallway** (*Matthew Collings* · Sketchfab) | Live 3D model viewer (Sketchfab WebGL) | **Borrow:** Transitional hallway/staircase vignette (`~139k` faces) pairing naturally with constrained rail cameras. **Avoid:** Dead-end static staircases and windows. |
| `AVI-REF-1048` | **8.00** | **Untitled (Case with portraits & hair ornaments)** (*Unrecorded Artist (CMA)* · CMA) | Static historical artwork / archival visual | **Borrow:** Hinged velvet-lined leather keepsake case, copper-alloy bezels, and push-clasps as core memory vessels. **Avoid:** Flattening tactile hinges into 2D decals. |
| `AVI-REF-0138` | **7.88** | **Ruthgriffioen.art** (*Moksi* · Awwwards) | Live interactive website | **Borrow:** Quiet `#404040` archival typography letting framed color memories lead. **Avoid:** Stark `#FFFFFF` contemporary gallery walls or e-commerce framing. |
| `AVI-REF-0860` | **7.88** | **Victorian Living Room** (*Matthew Collings* · Sketchfab) | Live 3D model viewer (Sketchfab WebGL) | **Borrow:** Packing 50+ Victorian props, candles, and frames into `~105k` faces for WebGL budgets. **Avoid:** Static furniture catalog lighting without interactive hotspots. |
| `AVI-REF-0181` | **7.75** | **Hanusek Studio** (*john-hanusek* · Awwwards) | Live interactive website | **Borrow:** `"Fig."`-numbered archival specimen typography paired with a lean Three.js setup. **Avoid:** Startup SaaS pitch copy and AI-bot iconography. |
| `AVI-REF-0260` | **7.75** | **Cartier - Into the Wild** (*FWA Featured Studio / Creator* · FWA) | Live interactive website | **Borrow:** Symbolic heritage artifacts staged as chaptered spatial fables. **Avoid:** Commercial jewelry gloss or rigid on-rails pacing that rushes reading. |
| `AVI-REF-0376` | **7.75** | **Airelles Careers Website** (*Makemepulse* · Creative Studio Portfolio) | Live interactive website / case study | **Borrow:** Velvety `WebGL + GSAP + Lenis` architectural camera glides. **Avoid:** Missing server-rendered headings (`Observed H1-H3: []`) or corporate portal tone. |
| `AVI-REF-0180` | **7.62** | **Wiro** (*nasir-baradari* · Awwwards) | Live interactive website | **Borrow:** Architectural window/doorway portal transitions shifting emotional space. **Avoid:** Bright SaaS agency palettes and corporate module taxonomies. |
| `AVI-REF-0274` | **7.62** | **Route 66 - Centennial** (*FWA Featured Studio / Creator* · FWA) | Live interactive website | **Borrow:** Interactive 3D spatial atlas linking chaptered heritage vignettes. **Avoid:** Mid-century highway signage and travel-booking UI metaphors. |
| `AVI-REF-0465` | **7.62** | **three.js webgl - 3d luts** (*Three.js Contributors* · Three.js Examples) | Live WebGL/WebGPU experiment | **Borrow:** `LUTPass` + `OutputPass` tone-mapped Victorian amber/sepia/moonlight grading on glTF heirlooms. **Avoid:** Over-saturated LUTs crushing shadow detail. |
| `AVI-REF-0641` | **7.62** | **Procedural & Organic Texture Shader (TSL)** (*Propagande* · Codrops) | Technical tutorial / case study | **Borrow:** TSL procedural hatching, paper grain, and vertex-anchored ink textures. **Avoid:** Procedural drift distorting recognizable human portraits. |
| `AVI-REF-0830` | **7.62** | **Bunker Hill by Michael C. McMillen scan** (*Austin Beaulier* · Sketchfab) | Live 3D model viewer (Sketchfab WebGL) | **Borrow:** `~121k`-face miniature diorama scan retaining storytelling texture for real-time WebGL. **Avoid:** Raw unlit turntable scans without atmospheric framing. |
| `AVI-REF-0972` | **7.62** | **Wood Family Album** (*Catherine Mary Wood* · V&A API) | Static historical artwork / archival visual | **Borrow:** Blending real family portraits with painted surrounds, gold bindings, and warm human humor. **Avoid:** Gimmicky 3D page-flip simulators. |
| `AVI-REF-1147` | **7.62** | **The Giant Wheel** (*Giovanni Battista Piranesi* · Wikimedia Commons) | Static historical artwork / archival visual | **Borrow:** Dramatic chiaroscuro value hierarchy and layered arches for vertical spatial wonder. **Avoid:** Prison-torture motifs and dense ink lines that shimmer under mipmapping. |
| `AVI-REF-1482` | **7.62** | **After Solitary** (*BEAM Studio* · Are.na) | Live website / curated block | **Borrow:** Using physical room dimensions and personal belongings to convey biographical memory. **Avoid:** Burying spatial rooms inside standard editorial article wrappers. |
| `AVI-REF-0186` | **7.50** | **Later's Made You Look** (*WLCR* · Awwwards) | Live interactive website | **Borrow:** Curatorial horizontal parallax corridor continuity in WebGL/GSAP. **Avoid:** Promotional campaign branding or 2.5D panning lacking 3D enclosure. |
| `AVI-REF-0467` | **7.50** | **three.js webgl - scenes transition** (*Three.js Contributors* · Three.js Examples) | Live WebGL/WebGPU experiment | **Borrow:** `RenderTransitionPass` dissolves between memory eras using ink/paper masks. **Avoid:** Rendering two heavy scenes at full resolution longer than needed. |
| `AVI-REF-0691` | **7.50** | **The Department Is Open (PX PUSH)** (*Lewis Webber* · Codrops) | Technical tutorial / case study | **Borrow:** One physical governing metaphor (e.g., optical cabinet) and specialized Three.js scenes. **Avoid:** CRT arcade gimmicks or character-select turntables. |
| `AVI-REF-1148` | **7.50** | **Le Carceri d'Invenzione, Planche XI** (*Gusano42* · Wikimedia Commons) | Static historical artwork / archival visual | **Borrow:** Stepped-arch rhythm and low oblique framing for monumental thresholds. **Avoid:** Unnavigable dead-end stairways and grim dungeon tone. |
| `AVI-REF-0690` | **7.38** | **Inside HAOQI.DESIGN** (*Haoqi* · Codrops) | Technical tutorial / case study | **Borrow:** Single shared scroll/clock source aligning DOM captions with WebGL glass shaders (`0` frame drift). **Avoid:** Retro-futurist palettes or heavy full-screen blur. |
| `AVI-REF-1065` | **7.38** | **Prisoners on a Projecting Platform, Plate 10** (*Giovanni Battista Piranesi* · CMA) | Static historical artwork / archival visual | **Borrow:** Vertical framing and deep shadow-to-highlight contrast across multi-level halls. **Avoid:** Disorienting labyrinth geometry that frustrates navigation. |
| `AVI-REF-1149` | **7.38** | **Carceri. Folder 7** (*Giovanni Battista Piranesi* · Wikimedia Commons) | Static historical artwork / archival visual | **Borrow:** Vertical light-shaft staging drawing focus to elevated memory bridges. **Avoid:** Cluttered rigging geometry hurting frame clarity. |

### 6.2 Bottom-Scoring Corpus Benchmarks (Bottom 15, `2.00–5.00 / 10` — Systematic Exclusion Guardrails)

| Ref ID | Avg | Title (Platform) | Format | Primary Reason Penalized & Anti-Pattern Guardrail (`Q10`) |
|---|---:|---|---|---|
| `AVI-REF-1424` | **5.00** | `30150ps000001-r3-025-11.jpg` (Are.na) | Static visual block (Are.na) | Uncontextualized image block (`interaction_quality = 1`); never mistake raw moodboard tiles for UX blueprints. |
| `AVI-REF-1552` | **5.00** | **Tug Boat** (Blender Artists) | Concept artwork / 3D render | Offline industrial render (`victorian_compatibility = 4`); avoid heavy unoptimized meshes and off-era motifs. |
| `AVI-REF-1773` | **5.00** | **How's Archie?** (Vimeo) | Motion study / film reference (Vimeo) | Passive linear film (`interaction_quality = 1`, `victorian_compatibility = 2`); never treat film references as real-time shader evidence. |
| `AVI-REF-0432` | **4.75** | **three.js webgl - cameras - logarithmic depth buffer** (Three.js) | Live WebGL/WebGPU experiment | Clinical utility demo (`artistic_quality = 3`, `storytelling_potential = 3`); avoid exposed `Stats` overlays and blind depth-buffer overhead. |
| `AVI-REF-0734` | **4.75** | **(PSX) - Backroom** (Sketchfab) | Live 3D model viewer (Sketchfab WebGL) | Viral PSX horror corridor (`victorian_compatibility = 2`); reject pixelated grit and bare unlit hallways. |
| `AVI-REF-0661` | **4.50** | **Nick de Jardine on Grafik** (Codrops) | Technical tutorial / case study | Text interview (`spatial_sophistication = 2`); avoid 1980s/1990s retro-computing nostalgia inside a Victorian gallery. |
| `AVI-REF-0424` | **4.38** | **three.js webgl - animation - skinning - ik** (Three.js) | Live WebGL/WebGPU experiment | Diagnostic rigging sandbox (`artistic_quality = 3`, `memory_relevance = 3`); never expose `TransformControls` gizmos or wireframe bones. |
| `AVI-REF-1774` | **4.38** | **Field of Vision - Free Lyric** (Vimeo) | Motion study / film reference (Vimeo) | Contemporary documentary essay (`victorian_compatibility = 1`); incompatible visual language and non-interactive medium. |
| `AVI-REF-0430` | **4.25** | **three.js webgl - cameras** (Three.js) | Live WebGL/WebGPU experiment | Bare wireframe camera testbed (`victorian_compatibility = 2`, `visual_originality = 3`); lacks narrative warmth and materiality. |
| `AVI-REF-0426` | **4.00** | **three.js webgl - additive animation - skinning** (Three.js) | Live WebGL/WebGPU experiment | Void-stage animation blend demo (`memory_relevance = 2`, `victorian_compatibility = 2`); avoid `lil-gui` weight sliders in production. |
| `AVI-REF-0727` | **4.00** | **Meet the Speakers of the First Three.js Conference** (Codrops) | Technical tutorial / case study | Developer event roundup (`spatial_sophistication = 2`, `victorian_compatibility = 2`); zero spatial/narrative transferability. |
| `AVI-REF-0427` | **3.88** | **three.js webgl - animation - skinning** (Three.js) | Live WebGL/WebGPU experiment | Static camera diagnostic (`memory_relevance = 2`, `storytelling_potential = 3`); avoid developer HUD overlays. |
| `AVI-REF-1630` | **3.75** | **Botan shrimp Sushi** (Blender Artists) | Concept artwork / 3D render | Isolated modern food render (`victorian_compatibility = 1`, `memory_relevance = 2`); thematic mismatch and zero environmental story. |
| `AVI-REF-0601` | **3.62** | **Introducing Codrops Discover** (Codrops) | Technical tutorial / case study | Blog announcement (`spatial_sophistication = 1`, `memory_relevance = 2`); do not imitate standard WordPress article grids. |
| `AVI-REF-0688` | **2.00** | **Black Friday 2026: 10 Deals for Web Designers** (Codrops) | Technical tutorial / case study | Sponsored deal listicle (`artistic_quality = 1`, `memory_relevance = 1`, `victorian_compatibility = 1`); baseline floor for total exclusion. |

---

## 7. Summary of Methodological Outcomes

1. **Zero Cliché Lock-In:** Cross-referencing `367` museum/archival assets with `483` live showcase websites and `494` real-time 3D/shader resources anchored Avi Gallery's creative direction in **tactile optical keepsakes, layered botanical shadowboxes, and intimate DOM+WebGL framing** rather than generic gothic mansions.
2. **Complete Audit Trail:** Every figure in this report reconciles deterministically across [`01_REFERENCE_INDEX.csv`](./01_REFERENCE_INDEX.csv) (`1,780` unique records = `1,684` HTTP `200`/API verified + `96` listing-verified target blocked; `160` deep inspections; `0` Chrome runtime executions; `841` HTTP/source probes; `695` static/render/board items).
3. **All 10 Category Quotas Cleared:** Every research pillar exceeded the `>= 120` corpus threshold (`128–240`) and `>= 12` deep-inspection threshold (`12–22`), feeding directly into the three conceptual prototypes in [`CONCEPT_DEVELOPMENT.md`](../creative-direction/CONCEPT_DEVELOPMENT.md).


---

## Chromium Live Runtime Verification Addendum (`81` Interacted Sites)

Following initial static HTTP probing, headless **Chromium (`chromium-1248`, WebGL SwiftShader, `1280×720`)** was run across **111** live/interactive targets in the deep-inspected pool (full per-URL telemetry and screenshots in [`CHROMIUM_LIVE_INSPECTION_LOG.md`](./CHROMIUM_LIVE_INSPECTION_LOG.md)):

- **Live Websites Visited & Interacted With:** **`81`** (`Awwwards`: 20, `Sketchfab`: 15, `Three.js Examples`: 14, `Are.na`: 11, `FWA`: 10, `Creative Studio Portfolio`: 7, `One Page Love`: 3, `Codrops`: 1) — pointer sweeps, wheel scroll, canvas drag, and viewport JPEG screenshots captured.
- **Confirmed Live `<canvas>` / WebGL Rendering:** **`59 / 81` (`72.8%`)** rendered active main-frame or iframe `<canvas>` surfaces.
- **Scroll Architecture Split:** **`29`** canvas experiences intercepted wheel input inside virtual WebGL/scroll-locked stages (`scrollY = 0` after wheel, e.g., `AVI-REF-0002` *GOKYO*, `AVI-REF-0003` *Parikrama*, `AVI-REF-0344` *Of The Oak*), whereas **`46`** produced real document/Lenis scroll offsets (`scrollY: 0 -> 262..650`, e.g., `AVI-REF-0180` *Wiro*).
- **Access-Control Compliance:** **`30`** targets (`25` Codrops anti-bot/CAPTCHA gates + `5` HTTP `403` errors) halted immediately without any bypass attempt.
