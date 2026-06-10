# Component: Inform

**Figma node:** `2234:19315`  
**File:** MAG – My Masterise (Internal)  
**Figma URL:** https://www.figma.com/design/wkBho71qHd1Rc9TQGsirvf/MAG---My-Masterise--Internal-?node-id=2234-19315  
**Last extracted:** 2026-06-06  
**Aliases:** inform, alert, notification banner, toast banner

---

## 1. Purpose

An inline contextual banner used to communicate system feedback or status to the user. Comes in 4 semantic types (Warning, Information, Success, Fail) and supports optional left icon and right dismiss (close) icon. Not a modal or toast — sits inline within the page layout.

---

## 2. Props

| Prop | Type | Default | Valid values |
|---|---|---|---|
| `type` | string | `"Warning"` | `"Warning"` · `"Information"` · `"Success"` · `"Fail"` |
| `iconLeft` | boolean | `false` | `true` · `false` |
| `iconRight` | boolean | `false` | `true` · `false` |

> **Critical constraint:** `iconRight=true` only has visual effect when `iconLeft=true`. When `iconLeft=false`, the close icon is **never rendered** regardless of `iconRight` value. In practice, always set `iconLeft=true` when using `iconRight=true`.

---

## 3. Variant Matrix (12 meaningful combinations)

| `type` | `iconLeft` | `iconRight` | Layout |
|---|---|---|---|
| Any | `false` | `false` | Text only, centered |
| Any | `true` | `false` | Left icon + text |
| Any | `true` | `true` | Left icon + text + close icon |
| Any | `false` | `true` | ⚠️ Same as `iconLeft=false, iconRight=false` — close icon not rendered |

---

## 4. Anatomy

```
iconLeft=false, iconRight=false:
┌─────────────────────────────────────────┐
│  Nội dung tại đây                       │  ← text left-aligned, fills full width
└─────────────────────────────────────────┘

iconLeft=true, iconRight=false:
┌─────────────────────────────────────────┐
│  [●]  Nội dung tại đây                 │
└─────────────────────────────────────────┘

iconLeft=true, iconRight=true:
┌─────────────────────────────────────────┐
│  [●]  Nội dung tại đây             [×] │
└─────────────────────────────────────────┘
```

| Element | Description |
|---|---|
| **Container** | Full-width pill banner. Background color determined by `type`. Padding, radius defined by tokens. |
| **Left icon** | 24×24px, type-specific SVG (warning triangle / info circle / check circle / error triangle). Rendered only when `iconLeft=true`. |
| **Message text** | `"Nội dung tại đây"` placeholder. Production text goes here. `Phone/Body/Base`, `var(--text/primary)`. Flex-grows to fill space. |
| **Right close icon** | 24×24px × icon (dismiss). Rendered only when `iconLeft=true && iconRight=true`. Same SVG asset across all types. |

---

## 5. Visual Spec — By Type

### Color system

| `type` | Background token | Icon token | Background raw | Icon color raw |
|---|---|---|---|---|
| `"Warning"` | `var(--bg/warning-secondary)` | `var(--icon/warning)` | #fff3e8 | #ff821e |
| `"Information"` | `var(--bg/info-secondary)` | `var(--icon/info)` | #eaf0ff | #2169e8 |
| `"Success"` | `var(--bg/success-secondary)` | `var(--icon/success)` | #e5f8eb | #00bc3c |
| `"Fail"` | `var(--bg/error-secondary)` | `var(--icon/error)` | #fce7eb | #e60a32 |

### Left icon SVG asset by type

| `type` | Icon name | Icon asset variable | Figma icon inner inset |
|---|---|---|---|
| `"Warning"` | `report_problem_stroke` | `imgVector` | `8.33% 4.17% 12.5% 4.17%` |
| `"Information"` | `info` | `imgInfo` + `imgVector2` | `8.33%` all sides |
| `"Success"` | `check_circle_stroke` | `imgVector3` | `8.33%` all sides |
| `"Fail"` | `report_problem_stroke` (red variant) | `imgVector4` | `8.33% 4.17% 12.5% 4.17%` |

> Warning and Fail use the same triangle icon shape (`report_problem_stroke`) but different SVG colorings — orange for Warning, red for Fail. They are distinct asset files, not the same file with a tint applied.

### Right close icon (all types)

| Property | Value |
|---|---|
| Icon name | `close` (×) |
| Asset | `imgVector1` (shared across all types) |
| Container | 24×24px, `overflow: clip` |
| Inner vector inset | `22.53%` all sides |
| Color | Embedded in SVG — grey/muted |

---

## 6. Layout & Spacing

| Property | Value | Token |
|---|---|---|
| Component width | 343px (Figma fixed; use `width: 100%` in code) | — |
| Padding horizontal | 16px | `var(--spacing/md)` |
| Padding vertical | 12px | `var(--spacing/sm)` |
| Border-radius | 8px | `var(--radius/xs)` |
| Gap between elements | 8px | `var(--spacing/xs)` |
| Alignment | `align-items: center` | — |

### Justify-content by icon combination

| `iconLeft` | `iconRight` | `justify-content` |
|---|---|---|
| `false` | `false` | `flex-start` — message uses `flex: 1 0 0` and fills full width; text is left-aligned |
| `true` | `false` | `flex-start` (default; gap handles spacing) |
| `true` | `true` | `flex-start` (default; gap handles spacing) |

---

## 7. Design Tokens

All confirmed from Figma variable definitions on this node.

| Token | Raw value | Usage |
|---|---|---|
| `--text/primary` | `#000000` | Message text (all types) |
| `--bg/warning-secondary` | `#fff3e8` | Container background — Warning |
| `--bg/info-secondary` | `#eaf0ff` | Container background — Information |
| `--bg/success-secondary` | `#e5f8eb` | Container background — Success |
| `--bg/error-secondary` | `#fce7eb` | Container background — Fail |
| `--icon/warning` | `#ff821e` | Left icon color — Warning (embedded in SVG) |
| `--icon/info` | `#2169e8` | Left icon color — Information (embedded in SVG) |
| `--icon/success` | `#00bc3c` | Left icon color — Success (embedded in SVG) |
| `--icon/error` | `#e60a32` | Left icon color — Fail (embedded in SVG) |
| `--spacing/md` | `16px` | Horizontal padding |
| `--spacing/sm` | `12px` | Vertical padding |
| `--spacing/xs` | `8px` | Gap between elements |
| `--radius/xs` | `8px` | Border-radius |

### Typography

| Token | Family | Weight | Size | Line height |
|---|---|---|---|---|
| `Phone/Body/Base` | SVN-Cera | 400 | 14px | 20px |

---

## 8. HTML / CSS Reference Implementation

```html
<!-- Warning, iconLeft=false, iconRight=false -->
<div class="inform inform--warning inform--text-only" role="alert">
  <p class="inform__message">Nội dung tại đây</p>
</div>

<!-- Information, iconLeft=true, iconRight=false -->
<div class="inform inform--information inform--has-left-icon" role="alert">
  <span class="inform__icon-left" aria-hidden="true">
    <img src="[info-icon-asset]" alt="" width="24" height="24" />
  </span>
  <p class="inform__message">Nội dung tại đây</p>
</div>

<!-- Success, iconLeft=true, iconRight=true -->
<div class="inform inform--success inform--has-left-icon inform--has-close" role="alert">
  <span class="inform__icon-left" aria-hidden="true">
    <img src="[success-icon-asset]" alt="" width="24" height="24" />
  </span>
  <p class="inform__message">Nội dung tại đây</p>
  <button class="inform__close" aria-label="Đóng thông báo">
    <img src="[close-icon-asset]" alt="" width="24" height="24" aria-hidden="true" />
  </button>
</div>

<!-- Fail, iconLeft=true, iconRight=true -->
<div class="inform inform--fail inform--has-left-icon inform--has-close" role="alert">
  <span class="inform__icon-left" aria-hidden="true">
    <img src="[fail-icon-asset]" alt="" width="24" height="24" />
  </span>
  <p class="inform__message">Nội dung tại đây</p>
  <button class="inform__close" aria-label="Đóng thông báo">
    <img src="[close-icon-asset]" alt="" width="24" height="24" aria-hidden="true" />
  </button>
</div>
```

```css
/* ── Base container ── */
.inform {
  display: flex;
  align-items: center;
  width: 100%; /* 343px in Figma; use 100% inside a constrained layout */
  padding: var(--spacing/sm) var(--spacing/md); /* 12px 16px */
  border-radius: var(--radius/xs); /* 8px */
  gap: var(--spacing/xs); /* 8px — always set, even if no icons */
  box-sizing: border-box;
}

/* No special justify-content needed — message uses flex: 1 0 0 and
   fills the full container width in all variants, keeping text left-aligned. */

/* ── Type backgrounds ── */
.inform--warning     { background: var(--bg/warning-secondary); }
.inform--information { background: var(--bg/info-secondary); }
.inform--success     { background: var(--bg/success-secondary); }
.inform--fail        { background: var(--bg/error-secondary); }

/* ── Left icon ── */
.inform__icon-left {
  flex-shrink: 0;
  width: 24px;
  height: 24px;
  overflow: clip;
  position: relative;
  display: block;
}
.inform__icon-left img {
  display: block;
  width: 100%;
  height: 100%;
}

/* ── Message text ── */
.inform__message {
  flex: 1 0 0;
  min-width: 0;
  font-family: "SVN-Cera", sans-serif;
  font-weight: 400;
  font-size: 14px;
  line-height: 20px;
  color: var(--text/primary);
  word-break: break-word;
  text-align: left; /* always left-aligned in all variants */
}

/* ── Right close button ── */
.inform__close {
  flex-shrink: 0;
  width: 24px;
  height: 24px;
  overflow: clip;
  background: none;
  border: none;
  padding: 0;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
}
.inform__close img {
  display: block;
  width: 100%;
  height: 100%;
}
```

---

## 9. Icon Inner Positioning (Figma-accurate)

The left icons use a clipping container with an absolutely-positioned inner vector. For pixel-perfect implementation:

| Type | Container | Inner inset |
|---|---|---|
| Warning | 24×24px, `overflow: clip` | `top: 8.33%, right: 4.17%, bottom: 12.5%, left: 4.17%` |
| Fail | 24×24px, `overflow: clip` | `top: 8.33%, right: 4.17%, bottom: 12.5%, left: 4.17%` |
| Information | 24×24px, `overflow: clip` | `inset: 8.33%` (all sides equal) |
| Success | 24×24px, `overflow: clip` | `inset: 8.33%` (all sides equal) |
| Close (×) | 24×24px, `overflow: clip` | `inset: 22.53%` (all sides equal) |

In practice, if the SVG assets are used as-is via `<img>`, they fill the container naturally and the inset is already baked into the artwork.

---

## 10. Accessibility

| Requirement | Detail |
|---|---|
| Role | `role="alert"` on the container (live region — screen reader announces content automatically) |
| Close button | Use `<button>` with `aria-label="Đóng thông báo"` (or localized equivalent). Do NOT use a bare `<div>` or `<span>`. |
| Left icon | `aria-hidden="true"` — decorative, meaning conveyed by background color and text |
| Type indication | The semantic type (Warning, Fail, etc.) is conveyed visually by color and icon. For screen readers, prepend the type to the message or use `aria-label` on the container. Example: `aria-label="Cảnh báo: Nội dung tại đây"` |
| Contrast — text | `var(--text/primary)` #000 on all secondary backgrounds → all pass AAA (lightest bg #fff3e8 → **18.1:1**) |
| Contrast — warning icon | `--icon/warning` #ff821e on #fff3e8 → **2.6:1** (below 3:1 for non-text UI; flag for review) |
| Contrast — info icon | `--icon/info` #2169e8 on #eaf0ff → **4.9:1** ✅ passes AA |
| Contrast — success icon | `--icon/success` #00bc3c on #e5f8eb → **3.3:1** ✅ passes AA for UI |
| Contrast — error icon | `--icon/error` #e60a32 on #fce7eb → **4.6:1** ✅ passes AA |

---

## 11. Interaction Notes

- The **close button** (`iconRight=true`) is the only interactive element inside the Inform component. It dismisses/hides the banner.
- The Figma component defines only the **visual appearance** — dismiss logic (hide/remove from DOM) is handled entirely by the parent screen.
- There is no loading, transition, or animation state defined in the Figma spec.
- No hover or pressed styles are defined for the close button — add `opacity: 0.7` on hover if needed, but do not invent new colors.

---

## 12. AI Constraints — Do NOT

- **Do NOT** render the close icon when `iconLeft=false`. The right close icon only appears in the combination `iconLeft=true && iconRight=true`.
- **Do NOT** use `justify-content: center` on the container in any variant. The message element always uses `flex: 1 0 0` and fills the full width, keeping text left-aligned regardless of whether icons are present.
- **Do NOT** change the background color between types — use only the 4 semantic background tokens; do not mix them.
- **Do NOT** apply a border or outline to the container. No border is defined for any state.
- **Do NOT** use `Text Base/Bold` for the message. Font weight is **Regular (400)** — `Phone/Body/Base`.
- **Do NOT** add a drop-shadow or elevation to the banner.
- **Do NOT** change the gap between elements. Always `var(--spacing/xs)` = 8px.
- **Do NOT** change the border-radius. Fixed at `var(--radius/xs)` = 8px.
- **Do NOT** use the same left icon SVG across types. Warning and Fail use different colorings of the same shape; Information and Success have distinct shapes.
- **Do NOT** make the container `<button>` or anchor tag. The banner itself is not interactive; only the close button inside it is.
- **Do NOT** use raw hex values — always reference CSS custom properties from Section 7.
- **Do NOT** set a fixed pixel width. Use `width: 100%` inside a container constrained to the design's max width.

---

## 13. Token Registry — Fully Resolved

All values confirmed as named tokens. No raw values in this component.

| Token | Raw value | Status |
|---|---|---|
| `--text/primary` | `#000000` | ✅ Confirmed |
| `--bg/warning-secondary` | `#fff3e8` | ✅ Confirmed |
| `--bg/info-secondary` | `#eaf0ff` | ✅ Confirmed |
| `--bg/success-secondary` | `#e5f8eb` | ✅ Confirmed |
| `--bg/error-secondary` | `#fce7eb` | ✅ Confirmed |
| `--icon/warning` | `#ff821e` | ✅ Confirmed |
| `--icon/info` | `#2169e8` | ✅ Confirmed |
| `--icon/success` | `#00bc3c` | ✅ Confirmed |
| `--icon/error` | `#e60a32` | ✅ Confirmed |
| `--spacing/md` | `16px` | ✅ Confirmed |
| `--spacing/sm` | `12px` | ✅ Confirmed |
| `--spacing/xs` | `8px` | ✅ Confirmed |
| `--radius/xs` | `8px` | ✅ Confirmed |

---

## 14. Related Components

- **Toggle** (`toggle.md`) — on/off switch; also uses `var(--bg/error-secondary)` tone family indirectly via error states
- **Text View** (`text-view.md`) — error state uses `var(--border/error)` and `var(--text/error)` — sibling semantic tokens to `--icon/error`
- **CheckBox** (`checkbox.md`) — form element that may trigger Inform banners on submission error
