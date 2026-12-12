# Original 2D Architecture vs. New Victorian 3D Architecture

---

## 1. Side-by-Side Architectural Evolution

```mermaid
flowchart TB
    subgraph Original ["Original Remediated Architecture (Avi Gallery)"]
        O1["src/app/page.tsx (2D Client Scroll)"] --> O2["useManifest (/content/manifest.json)"]
        O1 --> O3["DOM Block Components (HeroImage, EditorialGallery, PolaroidFrame)"]
        O1 --> O4["2D Canvas Overlays (FireflySystem, DustSystem, FogLayer, ButterflySystem)"]
        O5["Story Studio (Cover, Media, Effects, Layout, Publish)"] --> O6["Zustand Stores + Local/Guarded APIs"]
    end

    subgraph Victorian3D ["New Hybrid Spatial 3D Architecture (AVI-GALLERY-VICTORIAN-3D)"]
        N1["src/app/page.tsx (Hybrid Shell + WebGL Fallback)"] --> N2["Shared Data Layer (UNIFIED: useManifest + useContentStore + WebGL Texture Window)"]
        N1 --> N3["<SpatialCanvas /> (Dynamic Client R3F + Lenis Scroll Rig)"]
        N3 --> N4["Spline Camera + Stereoscope Slides + Tactile Folio Letter + Instanced Atmosphere"]
        N1 --> N5["Accessible DOM Layer (Semantic Titles, Prose, Letter, Optical HUD, Inspection Modal)"]
        N6["Story Studio (Upgraded w/ Spatial Controls)"] --> N2
    end
```

---

## 2. What Stays vs. What Upgrades

| Layer | Original (`Avi Gallery`) | Victorian 3D (`AVI-GALLERY-VICTORIAN-3D`) | Migration Rationale |
|---|---|---|---|
| **Data & CMS Stores** | `useManifest`, `useContentStore`, `useMediaStore`, `useEditorStore`, `useAtmosphereStore` | **PRESERVED & EXTENDED** | All 232 real photos, traits, moments, quotes, letter, and Story Studio edits carry straight into the 3D scene. |
| **Manifest Pipeline** | `scripts/generate-manifest.mjs` (`manifest.json` + `media-manifest.json`) | **EXTENDED** with pre-optimized `<=1600px` display/WebGL texture tier | Prevents 32 MP GPU VRAM crashes while preserving originals in backup/CDN. |
| **Public Rendering** | Vertical DOM sections (`HeroImage`, `SplitImage`, `EditorialGallery`, `FriendsWall`, `FamilyGrid`, `MomentsTimeline`) | **Hybrid R3F WebGL Canvas + Accessible DOM Overlay** | Keeps semantic HTML for typography, SEO, screen readers, and fallback while moving photography, frames, depth, and transitions into WebGL. |
| **Atmosphere** | 2D `<canvas>` (`FireflySystem`, `DustSystem`) + CSS `FogLayer` + `body::after` grain | **Unified 3D `InstancedMesh` / `Points` + Scene `FogExp2` + Post-FX Vignette/Grain** | Eliminates multiple stacked full-screen DOM canvases, CSS grain flicker, and `ctx.shadowBlur` overhead. |
| **Cover Scene** | Flat stacked `next/image` (`IssueCoverScene`) + `VideoCover` | **3D Optical Cover Aperture** (multi-plane parallax portrait + `VideoCover` layer) | Preserves both Video and Editorial cover modes with genuine spatial depth. |
| **Resilience** | 2D-only | **WebGL + Automatic 2D Editorial Fallback** | Guarantees 100% accessibility even if WebGL fails or `prefers-reduced-motion` is enabled. |

---

## 3. Safe Incremental Migration Path (Post-Review)

1. **Do not delete 2D block components** during Phase 5 prototyping—mount the new experimental 3D prototype on a dedicated route (e.g., `/prototype` or behind a feature switch) inside `AVI-GALLERY-VICTORIAN-3D` first.
2. **Validate texture memory, 60fps mobile budget, and slide inspection UX** in the prototype before promoting the 3D stage to `/`.
3. **Keep original `Avi Gallery` and `AVI-GALLERY-ORIGINAL-ARCHIVE-2026-12-12` untouched** throughout the entire redevelopment lifecycle.
