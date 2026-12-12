# 06 — Verified Media & Asset Mapping (Phase 2)

Generated via direct MD5 + header inspection of `public/images/` and `public/videos/`. **No original files were deleted.**

## 1. Summary
- **Total Disk Assets:** 342 (445.08 MB)
- **manifest.json URLs:** 232 (0 missing, 0 case mismatches, 0 `<=1px` dimensions)
- **media-manifest.json URLs:** 257 (0 missing, 0 case mismatches)
- **Legacy Placeholder WebPs (`01-cover`..`12-epilogue`):** 85 files

## 2. Format Mismatches
- `/images/01-cover/cover-01.webp`: Extension `.webp`, actual container `png` (1672x941, 1625 KB). Preserved without rename so existing references stay intact; browsers/Next Image sniff magic bytes.
- `/images/cover/a_powerful_highcontrast_blackandwhite_sideprofile_delpmaspu.png`: Extension `.png`, actual container `jpg` (2752x1536, 1863 KB). Preserved without rename so existing references stay intact; browsers/Next Image sniff magic bytes.
- `/images/her/1758884422084.jpg`: Extension `.jpg`, actual container `png` (1448x1086, 2282 KB). Preserved without rename so existing references stay intact; browsers/Next Image sniff magic bytes.

## 3. Oversized Assets (> 1 MB) & Optimization Mapping

| Original Asset | Dimensions | Current Size | Target Optimized Form (Recommended) | Active References | Usage |
|---|---|---|---|---|---|
| `/videos/Main intro.mp4` | video | 15.75 MB | Re-encode H.264 CRF 23–25 (`<=1080p`, target <5 MB) | media-manifest.json | Main intro.mp4 |
| `/videos/Loop.mp4` | video | 10.11 MB | Re-encode H.264 CRF 23–25 (`<=1080p`, target <5 MB) | media-manifest.json | Loop.mp4 |
| `/images/her/IMG_20260123_153030.jpg` | 2784x3712 | 8.99 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/moments/img_20260123_152711.jpg` | 6528x4896 | 8.66 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | moments |
| `/images/her/IMG_20260122_200905.jpg` | 6528x4896 | 8.29 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/moments/img_20260122_200905.jpg` | 6528x4896 | 8.29 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | moments |
| `/images/her/IMG_20260123_213351.jpg` | 2784x3712 | 8.19 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/her/IMG_20260122_214032.jpg` | 6528x4896 | 8.14 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/moments/freepik_skin-enhancer_43803-_1_.jpg` | 3584x4800 | 7.95 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | moments |
| `/images/family/img_20260124_003515.jpg` | 2784x3712 | 7.90 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | family |
| `/images/family/img_20260124_003346.jpg` | 2784x3712 | 7.84 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | family |
| `/images/family/img_20260124_003509.jpg` | 3712x2784 | 7.80 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | family |
| `/images/family/img_20250930_103727.jpg` | 2784x3712 | 7.79 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | family |
| `/images/her/IMG_20260123_234112.jpg` | 2784x3712 | 7.66 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/her/IMG_20260126_001059.jpg` | 2784x3712 | 7.42 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/her/IMG_20260126_001100.jpg` | 2784x3712 | 7.29 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/her-world/img_20260126_001100.jpg` | 2784x3712 | 7.29 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her-world |
| `/images/her/IMG_20260126_001058_1.jpg` | 2784x3712 | 7.28 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/her/IMG_20260131_111549.jpg` | 2784x3712 | 7.27 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/her-world/img_20260131_111549.jpg` | 2784x3712 | 7.27 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her-world |
| `/images/cover/6b637fd6-aa44-4549-8d2d-1fde9295babd-topaz-gigapixel-2x-scale.png` | 3344x1882 | 7.27 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | media-manifest.json | cover |
| `/images/her/IMG_20260126_001057.jpg` | 2784x3712 | 7.24 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/moments/img_20260123_212214.jpg` | 6528x4896 | 7.22 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | moments |
| `/images/moments/img_20260124_003028.jpg` | 6528x4896 | 7.17 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | moments |
| `/images/her/IMG_20250930_103752.jpg` | 2784x3712 | 6.87 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/her-world/img_20250930_103752.jpg` | 2784x3712 | 6.87 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her-world |
| `/images/her/B612_20260129_000308_269.jpg` | 2784x3712 | 6.77 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/her-world/b612_20260129_000308_269.jpg` | 2784x3712 | 6.77 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her-world |
| `/images/moments/img_20260131_134134.jpg` | 6528x4896 | 6.13 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | moments |
| `/images/her/IMG_20260125_230642.jpg` | 3712x2784 | 6.07 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/her-world/20260126_001126_0_.jpg` | 4000x2252 | 5.90 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her-world |
| `/images/her/20260126_001124.jpg` | 4000x2252 | 5.89 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/her/IMG_20260130_153827.jpg` | 5416x4896 | 5.56 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/moments/img_20251022_223606.jpg` | 6528x4896 | 5.47 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | moments |
| `/images/moments/img_20260122_204402.jpg` | 6528x4896 | 5.42 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | moments |
| `/images/moments/img_20251022_223605.jpg` | 6528x4896 | 5.37 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | moments |
| `/images/her/IMG_20251029_205859.jpg` | 4896x6528 | 4.89 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/moments/img_20251022_223412.jpg` | 6528x4896 | 4.61 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | moments |
| `/images/her/IMG_20251223_191140.jpg` | 6528x4896 | 4.56 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/her/IMG_20250926_141912.jpg` | 6528x4896 | 4.45 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/moments/img_20251029_202429.jpg` | 6528x4896 | 4.35 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | moments |
| `/images/her/IMG_20251022_191134.jpg` | 4896x6528 | 4.11 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/moments/img_20251022_191134.jpg` | 4896x6528 | 4.11 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | moments |
| `/images/her/Edit_the_uploaded_4k_202601020659 (1).jpg` | 3072x5504 | 3.98 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/her-world/edit_the_uploaded_4k_202601020659-_1_.jpg` | 3072x5504 | 3.98 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her-world |
| `/images/moments/img_20250929_191718.jpg` | 4896x6528 | 3.72 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | moments |
| `/images/her/IMG_20251030_214121.jpg` | 3072x4096 | 3.10 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/her-world/img_20251030_214121.jpg` | 3072x4096 | 3.10 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her-world |
| `/images/moments/img_20251030_214121.jpg` | 3072x4096 | 3.10 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | moments |
| `/images/beautiful-chaos/img_20260114_013744.jpg` | 3024x4032 | 2.54 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json, draft.json | beautiful-chaos |
| `/images/beautiful-chaos/img_20260114_013154.jpg` | 2248x3076 | 2.35 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json, draft.json | beautiful-chaos |
| `/images/cover/AVI TRANSPARENT.png` | 1536x1024 | 2.27 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | media-manifest.json | cover |
| `/images/cover/avi-transparent.png` | 1536x1024 | 2.27 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | media-manifest.json | cover |
| `/images/cover/574f30bf-63fc-4172-a20f-2a8c69e67cca.png` | 1448x1086 | 2.23 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | media-manifest.json, draft.json | cover |
| `/images/her/1758884422084.jpg` | 1448x1086 | 2.23 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/cover/7c94756a-0932-4125-84cc-bf2cce06729b.png` | 1672x941 | 2.15 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | media-manifest.json | cover |
| `/images/her/IMG_20260129_000735.jpg` | 2780x3200 | 2.06 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/her-world/img_20260129_000735.jpg` | 2780x3200 | 2.06 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her-world |
| `/images/her/Picsart_25-09-27_13-55-55-724.jpg` | 2988x4096 | 2.02 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/her/IMG_20260130_231634.jpg` | 2252x4000 | 1.97 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/her/IMG_20251023_102026.jpg` | 3072x4096 | 1.97 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/cover/b4038621-92e0-4f50-a101-29df3b6b5c29.png` | 1448x1086 | 1.92 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | media-manifest.json | cover |
| `/images/cover/afd7348f-6080-436f-945b-6b7271ea8b7f.png` | 1672x941 | 1.83 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | media-manifest.json | cover |
| `/images/cover/1c985037-f051-4207-8ce9-7ecd3c2805ba.png` | 1672x941 | 1.83 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | media-manifest.json, draft.json | cover |
| `/images/cover/a_powerful_highcontrast_blackandwhite_sideprofile_delpmaspu.png` | 2752x1536 | 1.82 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | media-manifest.json | cover |
| `/images/her/Picsart_25-05-02_13-44-52-549.jpg` | 2307x4096 | 1.80 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/her/Picsart_25-05-03_10-01-39-066 (1).jpg` | 2252x4000 | 1.79 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/her/Picsart_25-05-03_10-01-39-066.jpg` | 2252x4000 | 1.78 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/her/Picsart_25-05-02_13-18-46-728.jpg` | 2307x4096 | 1.69 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/cover/eb26ad8d-4c6f-41cf-8cab-ab70368c9667.png` | 1448x1086 | 1.67 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | media-manifest.json | cover |
| `/images/her/Picsart_25-05-02_13-18-46-728 (1).jpg` | 2307x4096 | 1.66 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/her-world/picsart_25-05-02_13-18-46-728-_1_.jpg` | 2307x4096 | 1.66 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her-world |
| `/images/her/Picsart_25-05-02_13-45-03-682.jpg` | 2307x4096 | 1.65 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/01-cover/cover-01.webp` | 1672x941 | 1.59 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | draft.json, cover.json | 01-cover |
| `/images/cover/6b637fd6-aa44-4549-8d2d-1fde9295babd.png` | 1672x941 | 1.59 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | media-manifest.json | cover |
| `/images/cover/AVI BG.png` | 1672x941 | 1.59 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | media-manifest.json | cover |
| `/images/cover/avi-bg.png` | 1672x941 | 1.59 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | media-manifest.json | cover |
| `/images/cover/chatgpt-image-jun-3_-2026_-06_26_46-pm.png` | 1672x941 | 1.57 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | media-manifest.json | cover |
| `/images/her/Picsart_25-05-02_13-18-46-728 (2).jpg` | 2307x4096 | 1.55 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/her/IMG_20260126_001100~2.jpg` | 2086x3712 | 1.55 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/her/IMG_20251224_001352.jpg` | 3072x4096 | 1.39 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/her/IMG_20251114_213841.jpg` | 3072x4096 | 1.26 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/moments/img_20251114_213841.jpg` | 3072x4096 | 1.26 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | moments |
| `/images/friends/img-20251004-wa0042.jpg` | 3120x4160 | 1.25 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | friends |
| `/images/her/Picsart_25-10-13_13-56-53-688.jpg` | 2304x4096 | 1.11 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/her/IMG-20260113-WA0272.jpg` | 3024x4032 | 1.11 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/her/IMG-20260115-WA0008.jpg` | 3024x4032 | 1.11 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |
| `/images/family/img-20260129-wa0019.jpg` | 4160x3120 | 1.06 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | family |
| `/images/her/Picsart_25-09-27_13-54-31-366.jpg` | 1942x3452 | 1.01 MB | Resize <=2048px long edge, WebP/JPEG q82 (~200-450 KB) | manifest.json, media-manifest.json | her |

## 4. Duplicate Hash Groups (Real Asset Folders — Preserved)

| MD5 (prefix) | Size | Identical Files (Preserved) |
|---|---|---|
| `4d6dd8bf1f` | 744 KB | `/images/beautiful-chaos/img-20250929-wa0180.jpg`<br>`/images/her/IMG-20250929-WA0180.jpg`<br>`/images/moments/img-20250929-wa0180.jpg` |
| `e436c56208` | 198 KB | `/images/beautiful-chaos/img_20250611_173426_178.jpg`<br>`/images/her/IMG_20250611_173426_178.jpg`<br>`/images/moments/img_20250611_173426_178.jpg` |
| `a9c8ef0503` | 187 KB | `/images/beautiful-chaos/img_20250611_173427_437.jpg`<br>`/images/her/IMG_20250611_173427_437.jpg` |
| `b1e3dd0914` | 91 KB | `/images/beautiful-chaos/img_20251008_234247_068.jpg`<br>`/images/her/IMG_20251008_234144_413.jpg`<br>`/images/her/IMG_20251008_234247_068.jpg` |
| `add3e4e9e0` | 658 KB | `/images/beautiful-chaos/img_20260130_231520.jpg`<br>`/images/her/IMG_20260130_231520.jpg` |
| `88ef2b0cb5` | 2282 KB | `/images/cover/574f30bf-63fc-4172-a20f-2a8c69e67cca.png`<br>`/images/her/1758884422084.jpg` |
| `cd216a278d` | 1625 KB | `/images/cover/6b637fd6-aa44-4549-8d2d-1fde9295babd.png`<br>`/images/cover/AVI BG.png`<br>`/images/cover/avi-bg.png` |
| `8d302e2172` | 2328 KB | `/images/cover/AVI TRANSPARENT.png`<br>`/images/cover/avi-transparent.png` |
| `081eba8bd8` | 124 KB | `/images/friends/eb6f6004093644138e4f0997ae58b595.jpg`<br>`/images/moments/eb6f6004093644138e4f0997ae58b595.jpg` |
| `42e1716899` | 153 KB | `/images/friends/img-20250509-wa0339.jpg`<br>`/images/moments/img-20250509-wa0339.jpg` |
| `a3942be69f` | 6931 KB | `/images/her/B612_20260129_000308_269.jpg`<br>`/images/her-world/b612_20260129_000308_269.jpg` |
| `c7835546f6` | 4074 KB | `/images/her/Edit_the_uploaded_4k_202601020659 (1).jpg`<br>`/images/her-world/edit_the_uploaded_4k_202601020659-_1_.jpg` |
| `adadc8851b` | 292 KB | `/images/her/IMG-20250430-WA0189.jpg`<br>`/images/her-world/img-20250430-wa0189.jpg` |
| `f50b3d6e50` | 246 KB | `/images/her/IMG-20250430-WA0216.jpg`<br>`/images/her-world/img-20250430-wa0216.jpg` |
| `a638ca2927` | 193 KB | `/images/her/IMG-20250509-WA0001.jpg`<br>`/images/her-world/img-20250509-wa0001.jpg` |
| `7d2a3c2dfe` | 76 KB | `/images/her/IMG-20250509-WA0131.jpg`<br>`/images/her-world/img-20250509-wa0131.jpg` |
| `37bad1a5c2` | 316 KB | `/images/her/IMG-20250509-WA0228.jpg`<br>`/images/her/IMG-20251122-WA0005.jpg`<br>`/images/her-world/img-20250509-wa0228.jpg`<br>`/images/moments/img-20251122-wa0005.jpg` |
| `8e9cd73f5f` | 100 KB | `/images/her/IMG-20250509-WA0417.jpg`<br>`/images/moments/img-20250509-wa0417.jpg` |
| `0b570ed7cd` | 122 KB | `/images/her/IMG-20250926-WA0008.jpg`<br>`/images/moments/img-20250926-wa0008.jpg` |
| `445a2cf5c2` | 871 KB | `/images/her/IMG-20251210-WA0016.jpg`<br>`/images/moments/img-20251210-wa0016.jpg` |
| `3560ac5801` | 1137 KB | `/images/her/IMG-20260113-WA0272.jpg`<br>`/images/her/IMG-20260115-WA0008.jpg` |
| `b789cc0934` | 7031 KB | `/images/her/IMG_20250930_103752.jpg`<br>`/images/her-world/img_20250930_103752.jpg` |
| `111ac984b2` | 98 KB | `/images/her/IMG_20251008_234218_602.jpg`<br>`/images/her/IMG_20251008_234310_552.jpg` |
| `5fde9827fd` | 226 KB | `/images/her/IMG_20251008_234306_618.jpg`<br>`/images/her/photo_6161010439153107591_y.jpg` |
| `076a56afe7` | 198 KB | `/images/her/IMG_20251008_234307_678.jpg`<br>`/images/her/photo_6161010439153107592_y.jpg` |
| `88f5d8957a` | 128 KB | `/images/her/IMG_20251008_234324_062.jpg`<br>`/images/her/photo_6161010439153107599_y.jpg` |
| `54036484f1` | 135 KB | `/images/her/IMG_20251008_234351_443.jpg`<br>`/images/her/photo_6161010439153107610_y.jpg` |
| `1393cf4f85` | 124 KB | `/images/her/IMG_20251008_234356_128.jpg`<br>`/images/her-world/photo_6161010439153107612_y.jpg` |
| `13793960a0` | 180 KB | `/images/her/IMG_20251008_234359_511.jpg`<br>`/images/her-world/img_20251008_234359_511.jpg` |
| `c18a4acb81` | 319 KB | `/images/her/IMG_20251008_234400_890.jpg`<br>`/images/her/photo_6161010439153107614_y.jpg`<br>`/images/her-world/img_20251008_234400_890.jpg` |
| `b8a2e264fb` | 312 KB | `/images/her/IMG_20251008_234403_450.jpg`<br>`/images/her/photo_6161010439153107615_y.jpg` |
| `5e9d86ee99` | 225 KB | `/images/her/IMG_20251008_234407_682.jpg`<br>`/images/her/photo_6161010439153107617_y.jpg`<br>`/images/her-world/img_20251008_234407_682.jpg` |
| `dc5e98cdf9` | 4209 KB | `/images/her/IMG_20251022_191134.jpg`<br>`/images/moments/img_20251022_191134.jpg` |
| `a1712968eb` | 484 KB | `/images/her/IMG_20251023_142839.jpg`<br>`/images/her-world/img_20251023_142839.jpg` |
| `5ff80806b2` | 3172 KB | `/images/her/IMG_20251030_214121.jpg`<br>`/images/her-world/img_20251030_214121.jpg`<br>`/images/moments/img_20251030_214121.jpg` |
| `0a0d75ceff` | 1288 KB | `/images/her/IMG_20251114_213841.jpg`<br>`/images/moments/img_20251114_213841.jpg` |
| `4eed2270f4` | 8488 KB | `/images/her/IMG_20260122_200905.jpg`<br>`/images/moments/img_20260122_200905.jpg` |
| `29425a3aca` | 7464 KB | `/images/her/IMG_20260126_001100.jpg`<br>`/images/her-world/img_20260126_001100.jpg` |
| `7b9027f91c` | 2113 KB | `/images/her/IMG_20260129_000735.jpg`<br>`/images/her-world/img_20260129_000735.jpg` |
| `3107a8d9d0` | 7449 KB | `/images/her/IMG_20260131_111549.jpg`<br>`/images/her-world/img_20260131_111549.jpg` |
| `fff0318cf1` | 77 KB | `/images/her/Photo from AJAY KUMAR [PRIME](5).jpg`<br>`/images/her-world/photo-from-ajay-kumar-_prime_5_.jpg` |
| `499f41ed14` | 278 KB | `/images/her/photo_6161010439153107613_y.jpg`<br>`/images/her-world/photo_6161010439153107613_y.jpg` |
| `296b0ee13c` | 1700 KB | `/images/her/Picsart_25-05-02_13-18-46-728 (1).jpg`<br>`/images/her-world/picsart_25-05-02_13-18-46-728-_1_.jpg` |
| `60a4123249` | 261 KB | `/images/her-aesthetic/img-20260110-wa0023.jpg`<br>`/images/her-world/img-20260110-wa0023.jpg` |
| `4d4cda35ef` | 283 KB | `/images/her-aesthetic/img-20260110-wa0025.jpg`<br>`/images/her-world/img-20260110-wa0025.jpg` |