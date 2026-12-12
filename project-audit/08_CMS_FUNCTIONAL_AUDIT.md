# 08 — Story Studio / CMS Functional Audit (Phase 5)

This audit evaluates every CMS workflow end-to-end (`SELECT → MODIFY → PREVIEW → SAVE → RELOAD → VERIFY`) based on source code inspection (`[VERIFIED]`/`[OBSERVED]`). Live browser interaction was `[BLOCKED]`.

---

## 1. Workflow Verification Matrix

| CMS Capability | Implemented UI | Wiring / State | Persistence (`SAVE → RELOAD`) | Published Site Reflection | Verdict |
|---|---|---|---|---|---|
| **Open / Close Studio** | `EditorFAB`, `EditorModeIndicator`, `StoryStudio` | `useEditorStore.isEditorMode` (`Ctrl+Shift+E`, `?edit=true`) | Session only (never persisted; deliberate) | N/A | **WORKING** `[OBSERVED]` |
| **Cover Mode Toggle (Video/Editorial)** | `CoverEditor.tsx:35-48` | `useAtmosphereStore.coverMode` | **NOT PERSISTED** (resets to `'editorial'` on reload) | Live preview works (`IssueCoverScene`), resets on reload | **PARTIALLY WORKING** `[VERIFIED]` |
| **Cover Hero Settings (Scale/X/Y)** | `CoverEditor.tsx:60-91` | `updateDraftDeep('cover.heroSettings.*')` | Persists to `draft.json` locally (fails on Netlify) | Reflected in `IssueCoverScene:164-165` | **WORKING (Local) / BROKEN (Netlify)** `[VERIFIED]` |
| **Cover Ghost Settings (Opacity/Blur/X/Y/Scale)** | `CoverEditor.tsx:94-143`, `EffectsEditor.tsx:42-83` | `updateDraftDeep('cover.ghostSettings.*')` | Persists to `draft.json` locally | Opacity/Blur/X/Y reflected; **`scale` is IGNORED** (`IssueCoverScene` never reads `ghostSettings.scale`) | **PARTIALLY WORKING** `[VERIFIED]` |
| **Cover Image Replacement** | `MediaLibrary.tsx` ("Assign To…") | Updates `draft.cover.{primary,secondary,tertiary}.src` | Persists to `draft.json` locally | **NOT REFLECTED**: `IssueCoverScene:36-38` reads `heroImage`, `bgImage`, `ghostImage` | **BROKEN** `[VERIFIED]` |
| **Inline Text Editing** | `EditableText.tsx` | `contentEditable` → `updateDraft` | Persists `cover.{title,issueNumber,issueEdition,recipient}` locally | Only 4 cover text nodes use `EditableText`; zero story chapters/quotes/letter use it | **PARTIALLY WORKING (Cover Only)** `[VERIFIED]` |
| **Effects Tuning** | `EffectsEditor.tsx` | `updateDraft('effects', ...)` | Persists to `draft.json` locally | Reflected in `Butterfly/Firefly/Dust/Fog`, but **crashes** if `fireflies > 40` (`> 20` on Dreams) or `dust > 150` | **PARTIALLY WORKING / CRASH RISK** `[VERIFIED]` |
| **Layout Preset Switching** | `LayoutEditor.tsx` | `updateDraft('layout', { galleryPreset })` | Persists to `draft.json` locally | Reflected only in `EditorialGallery`; per-chapter `layout.presets` unused | **PARTIALLY WORKING** `[VERIFIED]` |
| **Media Upload** | **MISSING** (`StoryStudio:84` says "Use Media tab", `MediaLibrary` has no upload UI) | `POST /api/upload` exists on backend | **UNREACHABLE** | N/A | **BROKEN / MISSING** `[VERIFIED]` |
| **Media Browse / Search / Filter** | `MediaLibrary.tsx` | Fetches `/api/media` (`media-manifest.json`) | Read-only | 105 missing files + 107 case-mismatched files; `usedUrls` misses `manifest.json` images | **BROKEN / STALE** `[VERIFIED]` |
| **Image Crop & Focal Point** | `CropModal.tsx` + `EditableFrame.tsx` | `EditableFrame` is never imported anywhere | Unreachable | `CropModal` also discards `croppedAreaPixels` (`EditableFrame:219`) | **DEAD CODE / UNWIRED** `[VERIFIED]` |
| **Drag-and-Drop Reorder / Assign** | `@dnd-kit/*` in `package.json`; `onDrop` in `EditableFrame` | `@dnd-kit` unused; `EditableFrame` unused | Unimplemented | None | **MISSING / DEAD CODE** `[VERIFIED]` |
| **Create / Edit / Delete Chapters, Traits, Memories, Moments, Letter** | **NO UI EXISTS** | Only `draft.json` manual editing | N/A | N/A | **NOT IMPLEMENTED (0%)** `[VERIFIED]` |
| **Draft vs. Published Preview** | `StoryStudio.tsx:48-52` | `previewMode` (`'draft' \| 'published'`) | `GET /api/content` loads `draft.json` into both `content` & `draft` | `previewMode` only checked in `CharacterTraits`, `MomentsTimeline`, `EditorialGallery` (which still prioritizes `draft` on line 60!) | **BROKEN / FAKE** `[VERIFIED]` |
| **Publish Changes** | `PublishTab.tsx:26-33, 93-103` | Calls `publishContent()` → `POST /api/content` | Writes `draft.json` locally; **fails on Netlify** | `handlePublish` ignores failure and always shows green `"Changes Published Successfully"` | **BROKEN (False Success + Netlify EROFS)** `[VERIFIED]` |
| **Snapshots (List / Create / Restore / Delete)** | `PublishTab.tsx:12-24, 108-151` | Reads `data.snapshots` (API returns `data.data`) | Snapshot list always empty; no Create button | Unreachable | **BROKEN** `[VERIFIED]` |
| **Blueprint Overlay (`V`)** | `BlueprintOverlay.tsx` | Inspects `draft.cover.primary` & `draft.galleries` (`{}`) | Read-only | Displays wrong cover slot & zero galleries | **BROKEN / STALE** `[VERIFIED]` |
| **Command Palette (`Ctrl+K`)** | `CommandPalette.tsx` | Opens modal with 2 static items | N/A | Search does not search frames/quotes/chapters | **PLACEHOLDER** `[VERIFIED]` |

---

## 2. Notable "Fake" / Misleading UI Behaviors

1. **False Publish Success (`PublishTab.tsx:26-32`):** `publishContent()` catches errors internally (`useContentStore.ts:95-98`) without rethrowing or returning a boolean. `handlePublish()` unconditionally sets `setPublishSuccess(true)` after `await publishContent()`, displaying **"Changes Published Successfully"** even if `POST /api/content` returned HTTP 500!
2. **Draft vs. Published Illusion (`EditorialGallery.tsx:60`):** Even when toggled to `Viewing: published`, line 60 evaluates `(draft?.layout?.galleryPreset ...) || (activeContent?.layout?.galleryPreset ...)`, reading `draft` first!
3. **Upload Direction Banner (`StoryStudio.tsx:81-86`):** Instructs editors *"Use the Media tab to upload images & videos"*, but `MediaLibrary.tsx` contains zero `<input type="file">`, dropzone, or upload button.
4. **Live/Unsaved Indicator (`StoryStudio.tsx:39-42`):** Shows green `"Live"` on boot even when `draft.json` differs from split JSONs, because `content` and `draft` are initialized identically from `draft.json`.
5. **Dual Duplicate Ghost Controls (`CoverEditor.tsx` & `EffectsEditor.tsx`):** Both tabs edit `draft.cover.ghostSettings` (`opacity`, `blur`, `scale`), with `CoverEditor` capping `scale` at `150` while `EffectsEditor` allows `200` — and `IssueCoverScene` ignores `scale` altogether.
