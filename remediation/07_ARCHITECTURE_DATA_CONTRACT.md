# 07 — Architecture & Data Ownership Contract (Phase 3)

This contract establishes the single authoritative ownership model across Avi Gallery while maintaining backward compatibility with existing JSON data and static Netlify CDN delivery.

---

## 1. Domain Ownership Matrix

| Domain | Authoritative Owner | Delivery / Runtime Access | Fallback |
|---|---|---|---|
| **Gallery Images & Measured Dimensions** | `scripts/generate-manifest.mjs` → `public/content/manifest.json` | Static CDN fetch via `useManifest()` (`/content/manifest.json`) | Empty section graceful collapse |
| **Media Library Inventory (Images & Videos)** | `scripts/generate-manifest.mjs` → `public/content/media-manifest.json` | `useMediaStore`: `/api/media` (local dev with `uploads/`) → static `/content/media-manifest.json` (Netlify CDN) | Local filesystem scan in `/api/media` |
| **CMS Draft State** | `public/content/draft.json` (via `useContentStore.draft`) | `GET /api/content` (local) → static `/content/draft.json` (Netlify CDN) | Split files `cover.json`, `traits.json`, `memories.json`, `moments.json`, `quotes.json`, `layout.json`, `effects.json`, `chapters.json` |
| **CMS Published State** | `public/content/published.json` (via `useContentStore.content`) | `GET /api/content` (`published` field) | Split JSON files → `draft.json` |
| **Cover Runtime Mode** | `useAtmosphereStore.coverMode` (persisted in `draft.cover.mode` in Phase 4) | In-memory Zustand + `draft.cover` | `'editorial'` |
| **Quotes & Chapter Metadata** | `activeContent.quotes` / `activeContent.chapters` (via `useContentStore`) | Consumed by `page.tsx` & `ScrollProgressNav.tsx` | Static `src/data/quotes.ts` & `src/data/chapters.ts` |

---

## 2. Data Propagation Rules

1. **Draft vs. Published Preview:** `previewMode` (`'draft' | 'published'` in `useEditorStore`) selects `activeContent = previewMode === 'draft' ? draft : content`. All CMS-aware components (`IssueCoverScene`, `CharacterTraits`, `MomentsTimeline`, `EditorialGallery`, `ScrollProgressNav`, `page.tsx` quotes/chapters) must read from `activeContent`, never bypassing `previewMode` to read `draft` directly.
2. **Saving vs. Publishing:** `POST /api/content` accepts `{ draft, action: 'draft' | 'publish' }`:
   - `action: 'draft'` writes `draft.json` only.
   - `action: 'publish'` writes both `draft.json` and `published.json`.
3. **Relation Integrity (`Traits ↔ Memories`):** `CharacterTraits` matches `memory.relatedTraits` against both canonical `trait.id` (`"trait_001"`) and case-insensitive `trait.title` (`"playful"`).
