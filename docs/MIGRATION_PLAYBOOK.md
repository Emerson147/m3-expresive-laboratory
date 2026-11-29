# Material 3 Expressive — Pure-Code Migration Playbook (Step 0 to Step 5)

> **Living Mirror**: This document mirrors the **Biblia M3** migration guide rendered in-app at `/design-system/playbook` (`src/app/features/design-system/pages/playbook/`). Both describe the exact verified copy-paste boundary of this repository.

## 1. Philosophy: 100% Pure Code, Unidirectional Dependencies

This design system does **not** ship as an external UI framework (no Angular Material, PrimeNG, or third-party component package). It is **pure, copy-paste Angular + Tailwind CSS v4 code** that you own completely.

Migration follows one strict **unidirectional dependency chain** — each step consumes only the previous ones and never reaches backwards:

```text
[Step 0: Prerequisites & Fonts]
            │
            ▼
[Step 1: Styles & OKLCH Tokens]    ← Pure CSS + Tailwind v4 @theme bridge (0% Angular)
            │
            ▼
[Step 2: Foundations & Layout]     ← 5 M3 Breakpoints, 48x48dp targets, accessible focus
            │
            ▼
[Step 3: Shared M3 Components]     ← Pure UI catalog (inputs/outputs, 0% business logic)
            │
            ▼
[Step 4: Motion & Core UI]         ← ThemeService, dark mode reveal, Top Layer overlays
            │
            ▼
[Step 5: Your Domain & Deploy]     ← features/ + Ports & Adapters + Vercel SPA rewrites
```

---

## 2. Verified Portability Map (Copy-Paste Pure vs. Demo Shell)

Every path below has been verified by import audit across `src/`:

### 100% Portable Pure-Code Kit (copy, paste, and compile)
Zero imports to demo models (`ui.models.ts`), feature modules, or business services:

| Layer | Path | Notes |
| :--- | :--- | :--- |
| Build & Fonts | `.postcssrc.json`, font tags from `src/index.html` | Enables Tailwind CSS v4 and Material Symbols Rounded |
| Styles | `src/styles/` (entire directory) | Entry point is `src/styles/m3-expressive.css` |
| Foundations | `src/app/core/layout/adaptive-layout.service.ts` | 5 M3 Window Size Classes (`compact` to `extra-large`) |
| Components | `src/app/shared/components/` (entire directory) | Internal sibling links only (`button -> progress`, `dialog -> button`) |
| Utilities | `src/app/shared/utils/clipboard.util.ts` | Optional clipboard helper |
| Core UI | `src/app/core/theme/theme.service.ts` | Controls `--seed-hue`, `--seed-chroma`, `data-theme`, `data-contrast`, `data-motion-scheme` |
| Overlays | `src/app/core/dialog/stage-overlay.service.ts` | Optional root portal & `runViewTransition()` helper |

### Demo Shell Reference Only (do NOT copy verbatim)
These files import `src/app/shared/models/ui.models.ts` or demo routes and will not compile in a clean target repo without adaptation:

- `src/app/shared/ui/*` (`navigation.component.ts`, `header.component.ts`, `dialog-container.component.ts`, `command-palette.component.ts`)
- `src/app/core/dialog/dialog.service.ts`
- `RouteTransitionCoordinator` in `src/app/app.config.ts` (references `DESIGN_SYSTEM_STEPS` for forward/backward classification)
- `src/app/features/*` (POS, Clinic, Telemetry, Kanban, and Design System showcase pages)

---

## 3. Step-by-Step Migration Guide

### Step 0 · Prerequisites & Fonts
- **Install dependencies** in the target Angular project:
  ```bash
  npm install tailwindcss @tailwindcss/postcss postcss
  # Optional — only install if you need Virtual Scroll for lists > 100 rows:
  npm install @angular/cdk
  ```
- **Copy `.postcssrc.json`** to the target project root:
  ```json
  {
    "plugins": {
      "@tailwindcss/postcss": {}
    }
  }
  ```
- **Add to target `src/index.html` `<head>`**:
  ```html
  <meta name="color-scheme" content="light dark">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:ital,wght@0,400..800;1,400..800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Material+Symbols+Rounded:opsz,wght,FILL,GRAD@24,400,0..1,0" />
  ```
- **Connects to**: Step 1 (`@import "tailwindcss"` and typography/icon rendering).
- **Verify**: `ng build` succeeds and `<span class="material-symbols-rounded">check</span>` renders an icon instead of plain text `"check"`.

---

### Step 1 · Styles & OKLCH Tokens (`src/styles/`)
- **Copy**: the entire `src/styles/` folder into your target `src/styles/`.
- **Connect in target `src/styles.css`**:
  ```css
  @import "./styles/m3-expressive.css";

  html, body {
    background-color: var(--md-sys-color-surface);
    color: var(--md-sys-color-on-surface);
    font-family: var(--md-ref-typeface-plain);
    margin: 0;
  }
  ```
  > `m3-expressive.css` intentionally omits app-shell `html`/`body` resets so it stays portable; include the 6-line base rule above in your target `src/styles.css`.
- **Internal cascade guaranteed by `m3-expressive.css`**:
  `tailwindcss` -> `_token.css` -> `_shape.css` -> `_motion.css` -> `_elevation.css` -> `_typography.css` -> `_interaction.css` -> `_button.css` .. `_overlays.css` -> `_theme.css` (Tailwind v4 `@theme` bridge).
- **Connects to**: Steps 2, 3, and 4 consume semantic utilities (`bg-surface`, `bg-surface-box`, `bg-primary-box`, `text-main`, `text-muted`, `border-outline-sub`, `rounded-m3-xl`).
- **Verify**: Page background reflects `--md-sys-color-surface`; editing `--seed-hue` on `:root` updates all surfaces and accent roles coherently.
- **Avoid**: Hardcoded hex colors (`#1e293b`) or raw `--md-ref-palette-*` variables inside feature templates.

---

### Step 2 · Foundations & Responsive Breakpoints (`core/layout/`)
- **Copy**: `src/app/core/layout/adaptive-layout.service.ts`.
- **Use already-imported utilities from `src/styles/_interaction.css`**:
  - `.touch-target-48` (minimum 48x48dp hitbox)
  - `.focus-ring-m3` (dual focus ring + `@media (forced-colors: active)` fallback)
  - Logical spacing utilities (`ps-*`, `pe-*`, `text-start`) for LTR/RTL readiness
- **Connects to**: Your own app shell injects `AdaptiveLayoutService` and reads `windowSizeClass()` to pick Bottom Bar (`compact` < 600dp), Navigation Rail (`medium`/`expanded`), or Drawer (`large`/`extra-large`).
- **Verify**: Resizing the viewport updates `adaptiveLayout.windowSizeClass()` and keyboard Tab navigation displays a clear focus ring.
- **Avoid**: Copying `src/app/shared/ui/navigation.component.ts` verbatim without removing its dependency on `ui.models.ts`.

---

### Step 3 · Pure UI Components (`shared/components/`) — The 80/20 Rule
- **Copy**: `src/app/shared/components/` (entire folder) and optionally `src/app/shared/utils/clipboard.util.ts`.
- **Start migrating screens with the 4 core 80/20 components**:
  1. `<m3-button>` — 1 `filled` primary action per section/dialog; `tonal`/`outlined` secondary; `text` dismiss/cancel.
  2. `<m3-card>` — `outlined` for dense grids, `filled` for tonal grouping, `elevated` for KPI highlights.
  3. `<m3-chip>` — `filter`, `input`, `assist`, `suggestion`.
  4. `<m3-text-field>` — `outlined` for multi-field forms, `filled` for compact dialogs/search.
- **Expand with the rest of the catalog as needed**: `switch`, `checkbox`, `radio`, `slider`, `tabs`, `progress` (`linear`, `circular`, `loading-indicator`), `dialog`, `snackbar`, `button-group`, `fab`.
- **Connects to**: Consumes Step 1 tokens and Step 2 ergonomics automatically. Components communicate strictly via `input()`, `output()`, and `model()`.
- **Verify**: Render `<m3-button variant="filled" (action)="onSave()">Save</m3-button>` and confirm hover state layer + `(action)` firing.
- **Avoid**:
  - Binding `(clicked)` instead of `(action)` on `M3ButtonComponent`, `M3CardComponent`, and `M3ChipComponent` (`M3SplitButtonComponent` uses `(primaryAction)` / `(itemAction)`).
  - Injecting `HttpClient` or business services inside `shared/components/`.
  - Nesting `<m3-button>` or links inside `<m3-card [interactive]="true">` (violates WCAG nested interactives).

---

### Step 4 · Motion & Core UI Services (`core/theme/` + Overlays)
- **Copy**:
  - `src/app/core/theme/theme.service.ts` — manages `toggleThemeMode($event)` (circular reveal via View Transitions + Web Animations fallback), `setThemeHue()`, `setSeedChroma()`, `setContrastLevel()`, and `setMotionScheme('expressive' | 'standard')`.
  - `src/app/core/dialog/stage-overlay.service.ts` — optional, only if you need root overlay template portals or `runViewTransition()`.
- **Connects to**: Mutates root attributes (`data-theme="dark"`, `data-contrast`, `data-motion-scheme`) and CSS variables (`--seed-hue`, `--seed-chroma`) defined in Step 1.
- **Verify**: Calling `themeService.toggleThemeMode($event)` transitions smoothly between Light and Dark modes, and `<m3-dialog>` opens cleanly in the native browser Top Layer (`showModal()`).
- **Avoid**:
  - Copying `src/app/core/dialog/dialog.service.ts` verbatim (coupled to demo `ui.models.ts`).
  - Animating `rounded-full` (`9999px` creates a ~1s visual dead zone); animate bounded radii (`24px <-> 12px`).
  - Using `.transition-all` or applying `filter: blur()` on an ancestor that contains child modals.

---

### Step 5 · Your Domain & Production Deployment (`features/` + `vercel.json`)
- **Structure feature modules** under `src/app/features/<domain>/`:
  - Keep business access behind typed Ports (`abstract class` or `InjectionToken`) with interchangeable Adapters in `src/app/core/`.
  - Defer heavy subtrees with `@defer (on viewport/interaction)` + `.m3-skeleton.m3-skeleton-shimmer` placeholders to stay within the initial bundle budget (`< 1MB` in `angular.json`).
  - Virtualize lists with > 100 rows using `CdkVirtualScrollViewport` (`@angular/cdk/scrolling`).
- **Configure `vercel.json`** at the target repository root for Angular SPA routing (replace `<your-project-name>` with the project name from your `angular.json`):
  ```json
  {
    "$schema": "https://openapi.vercel.sh/vercel.json",
    "buildCommand": "npm run build",
    "outputDirectory": "dist/<your-project-name>/browser",
    "rewrites": [
      {
        "source": "/(.*)",
        "destination": "/index.html"
      }
    ]
  }
  ```
- **Verify**: Hard-refreshing (`F5`) any deep client route in production loads the app without a `404`.

---

## 4. Quick Copy Script (From This Seed Repository)

Run from the root of `m3-expressive-ui`, replacing `../target-app` with your destination repository:

```bash
# 1. Install CSS dependencies in the target Angular project
# cd ../target-app && npm install tailwindcss @tailwindcss/postcss postcss
# Optional for Virtual Scroll (>100 rows): npm install @angular/cdk

# 2. Copy the 100% portable kit (0% demo coupling)
cp .postcssrc.json vercel.json ../target-app/
cp -r src/styles/ ../target-app/src/styles/
cp -r src/app/shared/components/ ../target-app/src/app/shared/components/
mkdir -p ../target-app/src/app/shared/utils ../target-app/src/app/core/dialog
cp src/app/shared/utils/clipboard.util.ts ../target-app/src/app/shared/utils/
cp -r src/app/core/{theme,layout} ../target-app/src/app/core/
cp src/app/core/dialog/stage-overlay.service.ts ../target-app/src/app/core/dialog/

# 3. Then manually update in ../target-app:
# - src/index.html (font links + color-scheme meta)
# - src/styles.css (@import "./styles/m3-expressive.css"; + html, body base rule)
# - vercel.json (replace "m3-expressive-ui" with your angular.json project name)
```

---

## 5. Related Deep-Dive References

- [MASTER_ARCHITECTURE_MANUAL.md](./MASTER_ARCHITECTURE_MANUAL.md) — Philosophy, View Transitions, Stage Recess, and daily workflows
- [m3-styles-tokens-reference.md](./m3-styles-tokens-reference.md) — Complete OKLCH token pipeline, typography, shape, and elevation scales
- [m3-foundations-reference.md](./m3-foundations-reference.md) — Adaptive layout anatomy, ergonomics, accessibility, and RTL
- [m3-components-reference.md](./m3-components-reference.md) — Full API reference for every component in `src/app/shared/components/`
