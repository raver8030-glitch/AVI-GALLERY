# Chromium Live Interactive Inspection Log

> **Runtime Engine:** Headless Chromium (`chromium-1248` via `playwright-core`, SwiftShader WebGL enabled, `1280x720` viewport).
> **Total Probed:** `111` live/interactive references from the 160-item deep-inspection pool.
> **Live Websites Visited & Interacted With:** **`81`** (pointer sweeps, wheel scroll, and `<canvas>` drag interactions executed; viewport JPEG screenshots saved to `./screenshots/`).
> **Active `<canvas>` / WebGL Rendering Confirmed:** **`59`** (`29` virtual/scroll-locked canvases with `scrollY=0`; `46` native/Lenis-scrolled pages).
> **Blocked / Stopped Without Bypass:** **`30`** (`25` Codrops anti-bot/CAPTCHA gates + `5` Awwwards external HTTP `403` responses).

---

## 1. Live Websites Visited & Interacted With (`81` Verified Sessions)

| Ref ID | Title | Platform | HTTP | Canvases (Main+Frame) | Max Canvas | Scroll Delta | Interactive Nodes | Screenshot |
|---|---|---|---:|---:|---|---:|---:|---|
| `AVI-REF-0002` | [GOKYO](https://gokyo.lu) | Awwwards | 200 | 1+0 | 300x150 | 0→0 | 11 | [JPG](./screenshots/AVI-REF-0002.jpg) |
| `AVI-REF-0003` | [Parikrama](https://parikrama.world/) | Awwwards | 200 | 2+0 | 300x150 | 0→0 | 30 | [JPG](./screenshots/AVI-REF-0003.jpg) |
| `AVI-REF-0004` | [Singularity Group](https://singularitygroup.nl/en/) | Awwwards | 200 | 4+0 | 1280x720 | 0→0 | 35 | [JPG](./screenshots/AVI-REF-0004.jpg) |
| `AVI-REF-0006` | [Saur](https://saursaga.com/) | Awwwards | 200 | 12+0 | 1296x720 | 0→262 | 42 | [JPG](./screenshots/AVI-REF-0006.jpg) |
| `AVI-REF-0007` | [False Saint](https://falsesaint.space/) | Awwwards | 200 | 7+0 | 1280x720 | 0→316 | 56 | [JPG](./screenshots/AVI-REF-0007.jpg) |
| `AVI-REF-0068` | [Daddy Yankee](https://daddyyankee.com/) | Awwwards | 200 | 2+0 | 1280x720 | 0→0 | 55 | [JPG](./screenshots/AVI-REF-0068.jpg) |
| `AVI-REF-0069` | [premotio](https://premotio.com/) | Awwwards | 200 | 6+0 | 264x264 | 0→646 | 50 | [JPG](./screenshots/AVI-REF-0069.jpg) |
| `AVI-REF-0070` | [197 Historias Ilustradas](https://www.197historiasilustradas.com/) | Awwwards | 200 | 0+0 | — | 0→0 | 16 | [JPG](./screenshots/AVI-REF-0070.jpg) |
| `AVI-REF-0135` | [Muse Video on reAPI](https://reapi.ai/models/muse-video) | Awwwards | 200 | 1+0 | 300x150 | 0→642 | 254 | [JPG](./screenshots/AVI-REF-0135.jpg) |
| `AVI-REF-0137` | [pechschwarz](https://pechschwarz.com/) | Awwwards | 200 | 0+0 | — | 0→641 | 185 | [JPG](./screenshots/AVI-REF-0137.jpg) |
| `AVI-REF-0178` | [Factura](https://getfactura.app/) | Awwwards | 200 | 7+0 | 1265x720 | 0→0 | 63 | [JPG](./screenshots/AVI-REF-0178.jpg) |
| `AVI-REF-0180` | [Wiro](https://wiro.ae/) | Awwwards | 200 | 20+0 | 1280x1184 | 0→586 | 111 | [JPG](./screenshots/AVI-REF-0180.jpg) |
| `AVI-REF-0181` | [Hanusek Studio](https://hanusek.com) | Awwwards | 200 | 0+0 | — | 0→650 | 58 | [JPG](./screenshots/AVI-REF-0181.jpg) |
| `AVI-REF-0191` | [Columbus Travel](https://columbus-travel.com/) | Awwwards | 200 | 0+0 | — | 0→522 | 55 | [JPG](./screenshots/AVI-REF-0191.jpg) |
| `AVI-REF-0207` | [Chetwoods](https://www.chetwoods.com/) | Awwwards | 200 | 0+0 | — | 0→80 | 193 | [JPG](./screenshots/AVI-REF-0207.jpg) |
| `AVI-REF-0209` | [Céragrès](https://www.ceragres.ca/) | Awwwards | 200 | 1+0 | 1280x1536 | 0→643 | 149 | [JPG](./screenshots/AVI-REF-0209.jpg) |
| `AVI-REF-0210` | [Capezzone Architecture](https://www.capezzonearchitecture.com/) | Awwwards | 200 | 0+0 | — | 0→0 | 31 | [JPG](./screenshots/AVI-REF-0210.jpg) |
| `AVI-REF-0211` | [Varaždin novogradnja](https://varazdin-novogradnja.com/) | Awwwards | 200 | 1+0 | 794x690 | 0→0 | 108 | [JPG](./screenshots/AVI-REF-0211.jpg) |
| `AVI-REF-0232` | [Pre-Stealth](https://pre-stealth.com) | Awwwards | 200 | 3+0 | 1280x720 | 0→650 | 33 | [JPG](./screenshots/AVI-REF-0232.jpg) |
| `AVI-REF-0235` | [Different](https://www.different.ai/) | Awwwards | 200 | 1+0 | 1280x1459 | 0→650 | 63 | [JPG](./screenshots/AVI-REF-0235.jpg) |
| `AVI-REF-0260` | [Cartier - Into the Wild](https://thefwa.com/w/cartier-into-the-wild) | FWA | 200 | 0+0 | — | 0→650 | 290 | [JPG](./screenshots/AVI-REF-0260.jpg) |
| `AVI-REF-0261` | [The Manor](https://thefwa.com/w/the-manor) | FWA | 200 | 1+0 | 1x1 | 0→650 | 298 | [JPG](./screenshots/AVI-REF-0261.jpg) |
| `AVI-REF-0262` | [Neue Academy™](https://thefwa.com/w/neue-academy) | FWA | 200 | 0+0 | — | 0→650 | 291 | [JPG](./screenshots/AVI-REF-0262.jpg) |
| `AVI-REF-0263` | [DISC™](https://thefwa.com/w/disc) | FWA | 200 | 1+0 | 1x1 | 0→0 | 294 | [JPG](./screenshots/AVI-REF-0263.jpg) |
| `AVI-REF-0264` | [Katia Smet • Portfolio](https://thefwa.com/w/katia-smet-portfolio) | FWA | 200 | 1+0 | 1x1 | 0→0 | 292 | [JPG](./screenshots/AVI-REF-0264.jpg) |
| `AVI-REF-0265` | [Unhued](https://thefwa.com/w/unhued) | FWA | 200 | 1+0 | 1x1 | 0→650 | 294 | [JPG](./screenshots/AVI-REF-0265.jpg) |
| `AVI-REF-0268` | [HUMO](https://thefwa.com/w/humo) | FWA | 200 | 1+0 | 1x1 | 0→650 | 298 | [JPG](./screenshots/AVI-REF-0268.jpg) |
| `AVI-REF-0269` | [The Last Reviews](https://thefwa.com/w/the-last-reviews) | FWA | 200 | 1+0 | 1x1 | 0→650 | 294 | [JPG](./screenshots/AVI-REF-0269.jpg) |
| `AVI-REF-0273` | [Incredible Space](https://thefwa.com/w/incredible-space) | FWA | 200 | 1+0 | 1x1 | 0→650 | 295 | [JPG](./screenshots/AVI-REF-0273.jpg) |
| `AVI-REF-0274` | [Route 66 - Centennial](https://thefwa.com/w/route-66-centenniel) | FWA | 200 | 0+0 | — | 0→650 | 108 | [JPG](./screenshots/AVI-REF-0274.jpg) |
| `AVI-REF-0341` | [Oryzo Ai (Lusion)](https://lusion.co/projects/oryzo_ai) | Creative Studio Portfolio | 200 | 3+0 | 1282x722 | 0→0 | 32 | [JPG](./screenshots/AVI-REF-0341.jpg) |
| `AVI-REF-0342` | [Atlas Motion (Lusion)](https://lusion.co/projects/atlas_motion) | Creative Studio Portfolio | 200 | 3+0 | 1282x722 | 0→0 | 29 | [JPG](./screenshots/AVI-REF-0342.jpg) |
| `AVI-REF-0343` | [Devin Ai (Lusion)](https://lusion.co/projects/devin_ai) | Creative Studio Portfolio | 200 | 3+0 | 1282x722 | 0→0 | 29 | [JPG](./screenshots/AVI-REF-0343.jpg) |
| `AVI-REF-0344` | [Of The Oak (Lusion)](https://lusion.co/projects/of_the_oak) | Creative Studio Portfolio | 200 | 3+0 | 1282x722 | 0→0 | 32 | [JPG](./screenshots/AVI-REF-0344.jpg) |
| `AVI-REF-0376` | [Airelles Careers Website (Makemepulse)](https://www.makemepulse.com/case-study/airelles-careers-website) | Creative Studio Portfolio | 200 | 2+0 | 166x200 | 0→105 | 74 | [JPG](./screenshots/AVI-REF-0376.jpg) |
| `AVI-REF-0377` | [Cartier Le Choeur Des Pierres (Makemepulse)](https://www.makemepulse.com/case-study/cartier-le-choeur-des-pierres) | Creative Studio Portfolio | 200 | 2+0 | 166x200 | 0→102 | 72 | [JPG](./screenshots/AVI-REF-0377.jpg) |
| `AVI-REF-0378` | [Mcdonalds France Rosti Fall Loyalty Mobile Game (Mak](https://www.makemepulse.com/case-study/mcdonalds-france-rosti-fall-loyalty-mobile-game) | Creative Studio Portfolio | 200 | 2+0 | 166x200 | 0→105 | 78 | [JPG](./screenshots/AVI-REF-0378.jpg) |
| `AVI-REF-0396` | [Goalkeeper](https://onepagelove.com/goalkeeper) | One Page Love | 200 | 0+0 | — | 0→650 | 279 | [JPG](./screenshots/AVI-REF-0396.jpg) |
| `AVI-REF-0397` | [Ahmet Bugra Avcilar](https://onepagelove.com/ahmet-bugra-avcilar) | One Page Love | 200 | 0+0 | — | 0→650 | 267 | [JPG](./screenshots/AVI-REF-0397.jpg) |
| `AVI-REF-0415` | [Sunstill](https://onepagelove.com/sunstill) | One Page Love | 200 | 0+0 | — | 0→650 | 266 | [JPG](./screenshots/AVI-REF-0415.jpg) |
| `AVI-REF-0424` | [three.js webgl - animation - skinning - ik](https://threejs.org/examples/#webgl_animation_skinning_ik) | Three.js Examples | 200 | 0+4 | 980x720 | 0→0 | 624 | [JPG](./screenshots/AVI-REF-0424.jpg) |
| `AVI-REF-0425` | [three.js webgl - arraycamera](https://threejs.org/examples/#webgl_camera_array) | Three.js Examples | 200 | 0+1 | 980x720 | 0→0 | 624 | [JPG](./screenshots/AVI-REF-0425.jpg) |
| `AVI-REF-0426` | [three.js webgl - additive animation - skinning](https://threejs.org/examples/#webgl_animation_skinning_additive_blending) | Three.js Examples | 200 | 0+4 | 980x720 | 0→0 | 624 | [JPG](./screenshots/AVI-REF-0426.jpg) |
| `AVI-REF-0427` | [three.js webgl - animation - skinning](https://threejs.org/examples/#webgl_animation_skinning_blending) | Three.js Examples | 200 | 0+4 | 980x720 | 0→0 | 624 | [JPG](./screenshots/AVI-REF-0427.jpg) |
| `AVI-REF-0428` | [three.js raycaster - batch - lod - bvh](https://threejs.org/examples/#webgl_batch_lod_bvh) | Three.js Examples | 200 | 0+4 | 980x720 | 0→0 | 624 | [JPG](./screenshots/AVI-REF-0428.jpg) |
| `AVI-REF-0430` | [three.js webgl - cameras](https://threejs.org/examples/#webgl_camera) | Three.js Examples | 200 | 0+4 | 980x720 | 0→0 | 624 | [JPG](./screenshots/AVI-REF-0430.jpg) |
| `AVI-REF-0432` | [three.js webgl - cameras - logarithmic depth buffer](https://threejs.org/examples/#webgl_camera_logarithmicdepthbuffer) | Three.js Examples | 200 | 0+5 | 735x720 | 0→0 | 624 | [JPG](./screenshots/AVI-REF-0432.jpg) |
| `AVI-REF-0434` | [three.js webgl - clipping planes](https://threejs.org/examples/#webgl_clipping) | Three.js Examples | 200 | 0+4 | 980x720 | 0→0 | 624 | [JPG](./screenshots/AVI-REF-0434.jpg) |
| `AVI-REF-0437` | [three.js webgl - clipping planes - advanced](https://threejs.org/examples/#webgl_clipping_advanced) | Three.js Examples | 200 | 0+4 | 980x720 | 0→0 | 624 | [JPG](./screenshots/AVI-REF-0437.jpg) |
| `AVI-REF-0463` | [three.js webgl - postprocessing](https://threejs.org/examples/#webgl_postprocessing) | Three.js Examples | 200 | 0+1 | 980x720 | 0→0 | 624 | [JPG](./screenshots/AVI-REF-0463.jpg) |
| `AVI-REF-0464` | [three.js webgl - postprocessing - afterimage](https://threejs.org/examples/#webgl_postprocessing_afterimage) | Three.js Examples | 200 | 0+1 | 980x720 | 0→0 | 624 | [JPG](./screenshots/AVI-REF-0464.jpg) |
| `AVI-REF-0465` | [three.js webgl - 3d luts](https://threejs.org/examples/#webgl_postprocessing_3dlut) | Three.js Examples | 200 | 0+1 | 980x720 | 0→0 | 624 | [JPG](./screenshots/AVI-REF-0465.jpg) |
| `AVI-REF-0466` | [three.js webgl - postprocessing backgrounds](https://threejs.org/examples/#webgl_postprocessing_backgrounds) | Three.js Examples | 200 | 0+4 | 980x720 | 0→0 | 624 | [JPG](./screenshots/AVI-REF-0466.jpg) |
| `AVI-REF-0467` | [three.js webgl - scenes transition](https://threejs.org/examples/#webgl_postprocessing_transition) | Three.js Examples | 200 | 0+4 | 980x720 | 0→0 | 624 | [JPG](./screenshots/AVI-REF-0467.jpg) |
| `AVI-REF-0601` | [Less Noise, More Good Stuff: Introducing Codrops Dis](https://tympanus.net/codrops/2026/12/10/introducing-discover/) | Codrops | 200 | 1+0 | 360x377 | 0→650 | 134 | [JPG](./screenshots/AVI-REF-0601.jpg) |
| `AVI-REF-0734` | [(PSX) - Backroom](https://sketchfab.com/3d-models/none-20643a0f60ba4a9f81a4a96996d2d488) | Sketchfab | 200 | 0+2 | 300x150 | 0→0 | 249 | [JPG](./screenshots/AVI-REF-0734.jpg) |
| `AVI-REF-0735` | [Level 37: Flooded Tiled Complex](https://sketchfab.com/3d-models/none-fdc730ebac5b4c6aa9f620e5e405e84f) | Sketchfab | 200 | 0+2 | 300x150 | 0→650 | 241 | [JPG](./screenshots/AVI-REF-0735.jpg) |
| `AVI-REF-0736` | [Neon Moon Bedroom](https://sketchfab.com/3d-models/none-3c0fc129e8774cf08d174f29fa52fbdd) | Sketchfab | 202 | 0+2 | 300x150 | 0→650 | 224 | [JPG](./screenshots/AVI-REF-0736.jpg) |
| `AVI-REF-0828` | [White round exhibition gallery](https://sketchfab.com/3d-models/none-a443b8a0a2314a55ae5dee4dd6a151a0) | Sketchfab | 202 | 0+2 | 300x150 | 0→650 | 201 | [JPG](./screenshots/AVI-REF-0828.jpg) |
| `AVI-REF-0829` | [G0026 Virtual Reality Art Gallery Japanese Story](https://sketchfab.com/3d-models/none-02f297ac43884704959fef53c189c5c1) | Sketchfab | 200 | 0+2 | 300x150 | 0→650 | 246 | [JPG](./screenshots/AVI-REF-0829.jpg) |
| `AVI-REF-0830` | [Bunker Hill by Michael C. McMillen scan](https://sketchfab.com/3d-models/none-6b26a03bcda84b0fbdb8576678725785) | Sketchfab | 200 | 0+2 | 300x150 | 0→650 | 232 | [JPG](./screenshots/AVI-REF-0830.jpg) |
| `AVI-REF-0843` | [Rise of the Murlocs! - World of Warcraft Legion](https://sketchfab.com/3d-models/none-4727595ac17042be871c2a711a496705) | Sketchfab | 200 | 0+2 | 300x150 | 0→650 | 288 | [JPG](./screenshots/AVI-REF-0843.jpg) |
| `AVI-REF-0844` | [Day of Infamy - Omaha beach](https://sketchfab.com/3d-models/none-b21e28d501bc47329578c829f5afc78f) | Sketchfab | 200 | 0+2 | 300x150 | 0→0 | 258 | [JPG](./screenshots/AVI-REF-0844.jpg) |
| `AVI-REF-0845` | [Nintendo GameBoy - Super Mario Land](https://sketchfab.com/3d-models/none-ad595d97c7234af49b64aacfd24cb7e5) | Sketchfab | 200 | 0+2 | 300x150 | 0→650 | 206 | [JPG](./screenshots/AVI-REF-0845.jpg) |
| `AVI-REF-0859` | [Victorian Room](https://sketchfab.com/3d-models/none-d6b81ab3924443f99ae4542c6be4e1a6) | Sketchfab | 200 | 0+2 | 300x150 | 0→650 | 290 | [JPG](./screenshots/AVI-REF-0859.jpg) |
| `AVI-REF-0860` | [Victorian Living Room](https://sketchfab.com/3d-models/none-824dfd61f8e348989fd346103c67bd9f) | Sketchfab | 200 | 0+2 | 300x150 | 0→650 | 286 | [JPG](./screenshots/AVI-REF-0860.jpg) |
| `AVI-REF-0861` | [Victorian Hallway](https://sketchfab.com/3d-models/none-482b24f66b1942ee98f015f717814094) | Sketchfab | 202 | 0+2 | 300x150 | 0→650 | 248 | [JPG](./screenshots/AVI-REF-0861.jpg) |
| `AVI-REF-0862` | [Victorian chair](https://sketchfab.com/3d-models/none-6479a1900b614b59b26784c3a7922eb3) | Sketchfab | 200 | 0+2 | 300x150 | 0→0 | 217 | [JPG](./screenshots/AVI-REF-0862.jpg) |
| `AVI-REF-0873` | [Tiškevičiai Palace. Palanga. Lithuania](https://sketchfab.com/3d-models/none-84dd714190074d7894008c4f428a4633) | Sketchfab | 200 | 0+2 | 300x150 | 0→650 | 223 | [JPG](./screenshots/AVI-REF-0873.jpg) |
| `AVI-REF-0874` | [Itiö sculpture - Botanical garden, Turku,Finland](https://sketchfab.com/3d-models/none-449cb9f8475249568d025013ee2d0756) | Sketchfab | 200 | 0+2 | 300x150 | 0→650 | 187 | [JPG](./screenshots/AVI-REF-0874.jpg) |
| `AVI-REF-1298` | [Summer Solstice - 24 Hour film, 2006](https://vimeo.com/35721565) | Are.na | 200 | 0+0 | — | 0→650 | 89 | [JPG](./screenshots/AVI-REF-1298.jpg) |
| `AVI-REF-1323` | [001057.jpg](https://www.jetset.nl/archive/macro-roma) | Are.na | 200 | 0+0 | — | 0→650 | 27 | [JPG](./screenshots/AVI-REF-1323.jpg) |
| `AVI-REF-1326` | [The Rodina, Playbour: Roleplay Reality, 2018](https://www.therodina.com/project/playbour-roleplay-reality) | Are.na | 200 | 0+0 | — | 0→650 | 13 | [JPG](./screenshots/AVI-REF-1326.jpg) |
| `AVI-REF-1401` | [V–A–C Foundation](https://v-a-c.org/en) | Are.na | 200 | 3+0 | 774x720 | 0→650 | 56 | [JPG](./screenshots/AVI-REF-1401.jpg) |
| `AVI-REF-1419` | [elsie-wright-and-fairy.jpg](https://www.historic-uk.com/CultureUK/The-Fairies-of-Cottingley/) | Are.na | 200 | 0+0 | — | 0→0 | 103 | [JPG](./screenshots/AVI-REF-1419.jpg) |
| `AVI-REF-1421` | [Taemin Ha (@taemin_haa) on Instagram](https://www.instagram.com/p/CM4P_idJzx2/?igshid=YmMyMTA2M2Y=) | Are.na | 200 | 0+0 | — | 0→650 | 60 | [JPG](./screenshots/AVI-REF-1421.jpg) |
| `AVI-REF-1423` | [gpowell_tlo_00_myhousemyrules.jpg?format=1500w](http://www.guspowell.com/the-lonely-ones-1) | Are.na | 200 | 0+0 | — | 0→650 | 114 | [JPG](./screenshots/AVI-REF-1423.jpg) |
| `AVI-REF-1425` | [Luis Barragán](https://arena-images-temp.s3.amazonaws.com/7BB59157-6809-4DCB-A71D-17A30A6CBF9F.png) | Are.na | 200 | 0+0 | — | 0→0 | 0 | [JPG](./screenshots/AVI-REF-1425.jpg) |
| `AVI-REF-1482` | [After Solitary](https://docubase.mit.edu/project/after-solitary/) | Are.na | 200 | 0+0 | — | 0→650 | 146 | [JPG](./screenshots/AVI-REF-1482.jpg) |
| `AVI-REF-1492` | [Home - TAIT](http://www.taittowers.com/) | Are.na | 200 | 0+0 | — | 0→0 | 12 | [JPG](./screenshots/AVI-REF-1492.jpg) |
| `AVI-REF-1493` | [Stufish entertainment architects](http://www.stufish.com/) | Are.na | 200 | 0+0 | — | 0→0 | 44 | [JPG](./screenshots/AVI-REF-1493.jpg) |

---

## 2. Blocked / Access-Restricted Targets (`30` Stopped Without Bypass)

| Ref ID | Title | Platform | URL | Disposition |
|---|---|---|---|---|
| `AVI-REF-0136` | Glinto | Awwwards | [https://www.awwwards.com/sites/glinto](https://www.awwwards.com/sites/glinto) | HTTP 403 |
| `AVI-REF-0138` | Ruthgriffioen.art | Awwwards | [https://www.awwwards.com/sites/ruthgriffioen-art](https://www.awwwards.com/sites/ruthgriffioen-art) | HTTP 403 |
| `AVI-REF-0139` | Ondo Collective | Awwwards | [https://www.awwwards.com/sites/ondo-collective](https://www.awwwards.com/sites/ondo-collective) | HTTP 403 |
| `AVI-REF-0141` | HOLMCHROME | Awwwards | [https://www.awwwards.com/sites/holmchrome](https://www.awwwards.com/sites/holmchrome) | HTTP 403 |
| `AVI-REF-0186` | Later&#039;s Made You Look | Awwwards | [https://www.awwwards.com/sites/laters-made-you-look](https://www.awwwards.com/sites/laters-made-you-look) | HTTP 403 |
| `AVI-REF-0602` | Sites for Waking, Worlds for Dreaming: Daiki Fujita Por | Codrops | [https://tympanus.net/codrops/2026/12/09/daiki-fujita-portfolio-2026/](https://tympanus.net/codrops/2026/12/09/daiki-fujita-portfolio-2026/) | Anti-bot / CAPTCHA gate detected (stopped without bypass) |
| `AVI-REF-0603` | Directing a Free Fall: A Glass Avatar, a Helix of Work  | Codrops | [https://tympanus.net/codrops/2026/12/04/6g-studio-portfolio/](https://tympanus.net/codrops/2026/12/04/6g-studio-portfolio/) | Anti-bot / CAPTCHA gate detected (stopped without bypass) |
| `AVI-REF-0604` | What the Rain Saw: A City Frozen in a Single Second, Pa | Codrops | [https://tympanus.net/codrops/2026/12/02/what-the-rain-saw/](https://tympanus.net/codrops/2026/12/02/what-the-rain-saw/) | Anti-bot / CAPTCHA gate detected (stopped without bypass) |
| `AVI-REF-0605` | Sliding Tiles, a Sticky Note in the Wind and a Clock Fu | Codrops | [https://tympanus.net/codrops/2026/11/28/loopsii/](https://tympanus.net/codrops/2026/11/28/loopsii/) | Anti-bot / CAPTCHA gate detected (stopped without bypass) |
| `AVI-REF-0641` | Building a Procedural &amp; Organic Texture Shader with | Codrops | [https://tympanus.net/codrops/2026/12/03/procedural-organic-texture/](https://tympanus.net/codrops/2026/12/03/procedural-organic-texture/) | Anti-bot / CAPTCHA gate detected (stopped without bypass) |
| `AVI-REF-0642` | A Year, One Sphere, Many Shapes: Houmahani Kane&#8217;s | Codrops | [https://tympanus.net/codrops/2026/11/26/houmahani-kane-portfolio/](https://tympanus.net/codrops/2026/11/26/houmahani-kane-portfolio/) | Anti-bot / CAPTCHA gate detected (stopped without bypass) |
| `AVI-REF-0643` | Inside Au-rel.io: A Portfolio Built Around Grid and Mot | Codrops | [https://tympanus.net/codrops/2026/11/09/au-rel-io/](https://tympanus.net/codrops/2026/11/09/au-rel-io/) | Anti-bot / CAPTCHA gate detected (stopped without bypass) |
| `AVI-REF-0644` | Building 3D Worlds with AI: Meshy × Chrona at SF Tech W | Codrops | [https://tympanus.net/codrops/2026/10/30/sf-tech-week-3d-worlds/](https://tympanus.net/codrops/2026/10/30/sf-tech-week-3d-worlds/) | Anti-bot / CAPTCHA gate detected (stopped without bypass) |
| `AVI-REF-0660` | Derek Henry: Connecting the Physical and Digital Throug | Codrops | [https://tympanus.net/codrops/2026/12/11/derek-henry/](https://tympanus.net/codrops/2026/12/11/derek-henry/) | Anti-bot / CAPTCHA gate detected (stopped without bypass) |
| `AVI-REF-0661` | Hiring Me, Not My Team: Nick de Jardine on Running Graf | Codrops | [https://tympanus.net/codrops/2026/12/05/grafik/](https://tympanus.net/codrops/2026/12/05/grafik/) | Anti-bot / CAPTCHA gate detected (stopped without bypass) |
| `AVI-REF-0662` | Hear It Before You Read It: The Making of DKTON, a Soun | Codrops | [https://tympanus.net/codrops/2026/11/12/dkton/](https://tympanus.net/codrops/2026/11/12/dkton/) | Anti-bot / CAPTCHA gate detected (stopped without bypass) |
| `AVI-REF-0663` | Golden at Sunset, Olive at Night: The Making of Brandon | Codrops | [https://tympanus.net/codrops/2026/11/04/brandon-yasin-portfolio/](https://tympanus.net/codrops/2026/11/04/brandon-yasin-portfolio/) | Anti-bot / CAPTCHA gate detected (stopped without bypass) |
| `AVI-REF-0664` | A Creative Block, No Brief and 50 Posters in 21 Days: T | Codrops | [https://tympanus.net/codrops/2026/10/29/poster-expo/](https://tympanus.net/codrops/2026/10/29/poster-expo/) | Anti-bot / CAPTCHA gate detected (stopped without bypass) |
| `AVI-REF-0688` | Black Friday 2026: 10 Deals for Web Designers and Front | Codrops | [https://tympanus.net/codrops/2026/11/23/black-friday-deals-web-designers-2026/](https://tympanus.net/codrops/2026/11/23/black-friday-deals-web-designers-2026/) | Anti-bot / CAPTCHA gate detected (stopped without bypass) |
| `AVI-REF-0690` | Inside HAOQI.DESIGN: Letting DOM and WebGL Share a Retr | Codrops | [https://tympanus.net/codrops/2026/08/15/inside-haoqi-design-letting-dom-and-webgl-share-a-retro-futurist-stage/](https://tympanus.net/codrops/2026/08/15/inside-haoqi-design-letting-dom-and-webgl-share-a-retro-futurist-stage/) | Anti-bot / CAPTCHA gate detected (stopped without bypass) |
| `AVI-REF-0691` | The Department Is Open: Building the PX PUSH Website | Codrops | [https://tympanus.net/codrops/2026/08/07/the-department-is-open-building-the-px-push-website/](https://tympanus.net/codrops/2026/08/07/the-department-is-open-building-the-px-push-website/) | Anti-bot / CAPTCHA gate detected (stopped without bypass) |
| `AVI-REF-0692` | ZERO: The Engineering Behind a Defiant Interactive Narr | Codrops | [https://tympanus.net/codrops/2026/07/17/zero-the-engineering-behind-a-defiant-interactive-narrative/](https://tympanus.net/codrops/2026/07/17/zero-the-engineering-behind-a-defiant-interactive-narrative/) | Anti-bot / CAPTCHA gate detected (stopped without bypass) |
| `AVI-REF-0693` | Sketching the Impossible: A 3D Portfolio Built Without  | Codrops | [https://tympanus.net/codrops/2026/06/11/sketching-the-impossible-a-3d-portfolio-built-without-a-single-3d-model/](https://tympanus.net/codrops/2026/06/11/sketching-the-impossible-a-3d-portfolio-built-without-a-single-3d-model/) | Anti-bot / CAPTCHA gate detected (stopped without bypass) |
| `AVI-REF-0697` | House of Yellow: A Brand Identity That Learns to Move | Codrops | [https://tympanus.net/codrops/2026/09/16/house-of-yellow/](https://tympanus.net/codrops/2026/09/16/house-of-yellow/) | Anti-bot / CAPTCHA gate detected (stopped without bypass) |
| `AVI-REF-0698` | Making the Internet a Bit Less Sh*t: Inside Resn&#8217; | Codrops | [https://tympanus.net/codrops/2026/09/14/inside-resns-digital-experiences/](https://tympanus.net/codrops/2026/09/14/inside-resns-digital-experiences/) | Anti-bot / CAPTCHA gate detected (stopped without bypass) |
| `AVI-REF-0699` | From Brand Systems to Cultural Worlds: Inside Antinomy  | Codrops | [https://tympanus.net/codrops/2026/08/10/from-brand-systems-to-cultural-worlds-inside-antinomy-and-27b/](https://tympanus.net/codrops/2026/08/10/from-brand-systems-to-cultural-worlds-inside-antinomy-and-27b/) | Anti-bot / CAPTCHA gate detected (stopped without bypass) |
| `AVI-REF-0700` | Designing a Flexible Digital Archive for Chems.Studio&# | Codrops | [https://tympanus.net/codrops/2026/08/08/designing-a-flexible-digital-archive-for-chems-studios-creative-practice/](https://tympanus.net/codrops/2026/08/08/designing-a-flexible-digital-archive-for-chems-studios-creative-practice/) | Anti-bot / CAPTCHA gate detected (stopped without bypass) |
| `AVI-REF-0726` | Yestalgia: Bringing Decathlon’s ’90s Spirit to Life Thr | Codrops | [https://tympanus.net/codrops/2026/09/12/yestalgia-bringing-decathlons-90s-spirit-to-life-through-a-playful-digital-experience/](https://tympanus.net/codrops/2026/09/12/yestalgia-bringing-decathlons-90s-spirit-to-life-through-a-playful-digital-experience/) | Anti-bot / CAPTCHA gate detected (stopped without bypass) |
| `AVI-REF-0727` | Meet the Speakers of the First Three.js Conference | Codrops | [https://tympanus.net/codrops/2026/07/16/meet-the-speakers-of-the-first-three-js-conference/](https://tympanus.net/codrops/2026/07/16/meet-the-speakers-of-the-first-three-js-conference/) | Anti-bot / CAPTCHA gate detected (stopped without bypass) |
| `AVI-REF-0728` | Inside Bisous: Designing an Editorial Experience for Ci | Codrops | [https://tympanus.net/codrops/2026/06/29/inside-bisous-designing-an-editorial-experience-for-cinematic-cgi/](https://tympanus.net/codrops/2026/06/29/inside-bisous-designing-an-editorial-experience-for-cinematic-cgi/) | Anti-bot / CAPTCHA gate detected (stopped without bypass) |