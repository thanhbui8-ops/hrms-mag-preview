# Component: Toast

**Figma node:** `2487:23427`  
**File:** MAG – My Masterise (Internal)  
**Figma URL:** https://www.figma.com/design/wkBho71qHd1Rc9TQGsirvf/MAG---My-Masterise--Internal-?node-id=2487-23427  
**Last extracted:** 2026-06-06  
**Aliases:** toast, snack message, snackbar

---

## 1. Purpose

A floating, pill-shaped feedback banner displayed temporarily over the UI (typically at the bottom of the screen). Communicates a brief status message with an optional inline action button. Distinct from **Inform** and **Global Banner** by its rounded pill shape (`border-radius: 16px`) and floating/overlay usage context.

---

## 2. Typography

Font đã được cập nhật về **SVN-Cera** — nhất quán với toàn bộ design system.

| Token name | Family | Style | Weight | Size | Line height |
|---|---|---|---|---|---|
| `Text Base/Regular` | SVN-Cera | Regular | **400** | 14px | 20px |
| `Text Base/Bold` | SVN-Cera | Bold | **700** | 14px | 20px |

- **Message text** uses `Text Base/Regular` (weight 400)
- **Button label** uses `Text Base/Bold` (weight 700)

---

## 3. Props

| Prop | Type | Default | Valid values |
|---|---|---|---|
| `style` | string | `"Info"` | `"Info"` · `"Success"` · `"Warning"` · `"Error"` |
| `showIconLeft` | boolean | `true` | `true` · `false` |
| `showButton` | boolean | `true` | `true` · `false` |

---

## 4. Variant Matrix (16 combinations)

| `showIconLeft` | `showButton` | Layout |
|---|---|---|
| `true` | `true` | Icon + Message text \| Divider \| Button label |
| `true` | `false` | Icon + Message text (full right padding) |
| `false` | `true` | Message text \| Divider \| Button label |
| `false` | `false` | Message text only (full width) |

---

## 5. Anatomy

```
showIconLeft=true, showButton=true:
┌────────────────────────────────────────────────┐
│  [●]  Label Name                  │  Button   │
└────────────────────────────────────────────────┘
  ↑ icon  ↑ message (flex-grow)    ↑ divider

showIconLeft=true, showButton=false:
┌────────────────────────────────────────────────┐
│  [●]  Label Name                              │
└────────────────────────────────────────────────┘

showIconLeft=false, showButton=true:
┌────────────────────────────────────────────────┐
│  Label Name                       │  Button   │
└────────────────────────────────────────────────┘

showIconLeft=false, showButton=false:
┌────────────────────────────────────────────────┐
│  Label Name                                   │
└────────────────────────────────────────────────┘
```

| Element | Description |
|---|---|
| **Container** | Pill-shaped row. `border-radius: 16px`. Bold background per `style`. `pl: 16px` only — right padding is internal to sub-zones. |
| **Message zone** | `flex: 1 0 0`. Contains optional icon + text. `pr: 16px`, `gap: 16px` between icon and text. |
| **Icon** | 24×24px. Style-specific SVG. Shown only when `showIconLeft=true`. |
| **Message text** | `Text Base/Regular` (SVN-Cera 400), `var(--text/invert)` white. `py: 14px` on its container (drives component height). |
| **Vertical divider** | 1px line, `var(--bg/divider-white)` = semi-transparent white. Shown only when `showButton=true`. |
| **Button label** | `Text Base/Bold` (SVN-Cera 700), `var(--text/invert)` white. Right-aligned, `white-space: nowrap`. `pr: 16px` on its container. |

---

## 6. Visual Spec — By Style

### Background colors

| `style` | Background token | Raw value |
|---|---|---|
| `"Info"` | `var(--bg/info-primary)` | #2169e8 (blue) |
| `"Success"` | `var(--bg/success-primary)` | #00bc3c (green) |
| `"Warning"` | `var(--bg/warning-primary)` | #ff821e (orange) |
| `"Error"` | `var(--bg/error-primary)` | #e60a32 (red) |

### Left icon by style

| `style` | Icon name | Inner inset |
|---|---|---|
| `"Info"` | `info_black` (info circle) | `8.33%` all sides |
| `"Success"` | `check_circle` (check circle) | `8.33%` all sides |
| `"Warning"` | `report_problem` (warning triangle) | `top: 8.33%, right: 4.17%, bottom: 12.5%, left: 4.17%` |
| `"Error"` | `report_problem` (warning triangle) | `top: 8.33%, right: 4.17%, bottom: 12.5%, left: 4.17%` |

> Warning and Error share the same warning triangle icon shape. They are distinguished only by background color (orange vs red).

All icons are white — color is embedded in SVG assets (`--icon/inverse` = white).

---

## 7. Layout & Spacing

### Component dimensions

| Property | Value |
|---|---|
| Width | 343px in Figma — use `width: 100%` in constrained layout |
| Height | Auto — driven by `py: 14px` on message text container. Single-line: **48px** (14 + 20 + 14) |
| Border-radius | **16px** (pill shape — not 8px used elsewhere) |

### Padding breakdown (no uniform padding on root)

| Zone | Padding |
|---|---|
| Root container | `pl: 16px` only (left) |
| Message zone | `pr: 16px` (right), `gap: 16px` between icon and text |
| Message text container | `py: 14px` top/bottom |
| Button zone | `py: 12px`, `h: 48px` |
| Button text container | `pr: 16px` (right) |

> Root has **no `pr`** — right padding is provided by whichever right-side sub-element is rendered last (message zone's `pr-16px` when no button; button text container's `pr-16px` when button is shown).

### Vertical divider

| Property | Value |
|---|---|
| Width | 1px |
| Height | 24px |
| Color | `var(--bg/divider-white)` = `#ffffff66` (semi-transparent white ~40% opacity) |
| Technique | Element rotated 90° within a `width: 0` container — takes no flex space |

---

## 8. Design Tokens

All confirmed from Figma variable definitions on this node.

| Token | Raw value | Usage |
|---|---|---|
| `--bg/info-primary` | `#2169e8` | Container background — Info |
| `--bg/success-primary` | `#00bc3c` | Container background — Success |
| `--bg/warning-primary` | `#ff821e` | Container background — Warning |
| `--bg/error-primary` | `#e60a32` | Container background — Error |
| `--text/invert` | `#ffffff` | All text (message + button label) |
| `--icon/inverse` | `#ffffff` | All icons (embedded in SVG) |
| `--bg/divider-white` | `#ffffff66` | Vertical divider line |

### Hardcoded values (no token)

| Value | Location |
|---|---|
| `16px` | Root `pl`, message zone `pr`, button container `pr`, icon-text gap, button zone gap |
| `14px` | Message text container `py` |
| `12px` | Button zone `py` |
| `48px` | Button zone `h` |
| `24px` | Icon size; divider height |
| `16px` | Border-radius |

---

## 9. HTML / CSS Reference Implementation

```html
<!-- Info, showIconLeft=true, showButton=true -->
<div class="toast toast--info" role="status" aria-live="polite">
  <div class="toast__message">
    <span class="toast__icon" aria-hidden="true">
      <img src="[info-icon-asset]" alt="" width="24" height="24" />
    </span>
    <div class="toast__text-wrap">
      <p class="toast__text">Label Name</p>
    </div>
  </div>
  <div class="toast__action">
    <span class="toast__divider" aria-hidden="true"></span>
    <div class="toast__btn-wrap">
      <button class="toast__btn">Button</button>
    </div>
  </div>
</div>

<!-- Success, showIconLeft=true, showButton=false -->
<div class="toast toast--success" role="status" aria-live="polite">
  <div class="toast__message">
    <span class="toast__icon" aria-hidden="true">
      <img src="[check-circle-asset]" alt="" width="24" height="24" />
    </span>
    <div class="toast__text-wrap">
      <p class="toast__text">Label Name</p>
    </div>
  </div>
</div>

<!-- Warning, showIconLeft=false, showButton=true -->
<div class="toast toast--warning" role="status" aria-live="polite">
  <div class="toast__message toast__message--no-icon">
    <div class="toast__text-wrap">
      <p class="toast__text">Label Name</p>
    </div>
  </div>
  <div class="toast__action">
    <span class="toast__divider" aria-hidden="true"></span>
    <div class="toast__btn-wrap">
      <button class="toast__btn">Button</button>
    </div>
  </div>
</div>

<!-- Error, showIconLeft=false, showButton=false -->
<div class="toast toast--error" role="status" aria-live="polite">
  <div class="toast__message toast__message--no-icon">
    <div class="toast__text-wrap">
      <p class="toast__text">Label Name</p>
    </div>
  </div>
</div>
```

```css
/* ── Root container ── */
.toast {
  display: flex;
  flex-direction: row;
  align-items: center;
  width: 343px;               /* or width: 100% in constrained layout */
  border-radius: 16px;        /* pill shape — NOT 8px */
  padding-left: 16px;         /* left only; right padding handled per zone */
  box-sizing: border-box;
  overflow: hidden;
}

/* ── Style backgrounds ── */
.toast--info    { background: var(--bg/info-primary); }
.toast--success { background: var(--bg/success-primary); }
.toast--warning { background: var(--bg/warning-primary); }
.toast--error   { background: var(--bg/error-primary); }

/* ── Message zone ── */
.toast__message {
  display: flex;
  flex-direction: row;
  align-items: center;
  flex: 1 0 0;
  min-width: 0;
  gap: 16px;
  padding-right: 16px;
}

/* ── Icon ── */
.toast__icon {
  flex-shrink: 0;
  width: 24px;
  height: 24px;
  overflow: clip;
  display: block;
  position: relative;
}
.toast__icon img {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  display: block;
}

/* ── Text wrapper (drives height via py) ── */
.toast__text-wrap {
  display: flex;
  flex: 1 0 0;
  min-width: 0;
  align-items: center;
  padding-top: 14px;
  padding-bottom: 14px;    /* 14+20+14 = 48px total height */
}

/* ── Message text ── */
.toast__text {
  flex: 1 0 0;
  min-width: 0;
  font-family: "SVN-Cera", sans-serif;
  font-weight: 400;           /* Text Base/Regular */
  font-size: 14px;
  line-height: 20px;
  color: var(--text/invert);  /* white */
  word-break: break-word;
}

/* ── Action zone (button side) ── */
.toast__action {
  display: flex;
  flex-direction: row;
  align-items: center;
  flex-shrink: 0;
  height: 48px;
  padding-top: 12px;
  padding-bottom: 12px;
  gap: 16px;
}

/* ── Vertical divider ── */
.toast__divider {
  display: block;
  width: 1px;
  height: 24px;
  background: var(--bg/divider-white);  /* #ffffff66 */
  flex-shrink: 0;
}

/* ── Button wrapper ── */
.toast__btn-wrap {
  display: flex;
  align-items: flex-start;
  padding-right: 16px;
  flex-shrink: 0;
}

/* ── Button label ── */
.toast__btn {
  font-family: "SVN-Cera", sans-serif;
  font-weight: 700;           /* Text Base/Bold */
  font-size: 14px;
  line-height: 20px;
  color: var(--text/invert);  /* white */
  white-space: nowrap;
  text-align: right;
  background: none;
  border: none;
  padding: 0;
  cursor: pointer;
}
```

---

## 10. Toast vs. Other Banner Components

| | **Toast** | **Inform** (`inform.md`) | **Global Banner** (`global-banner.md`) |
|---|---|---|---|
| Shape | **Pill — `border-radius: 16px`** | Rounded rect — 8px | Square — no radius |
| Width | 343px (floating, centered) | 343px (inline) | 375px (full screen bleed) |
| Font | SVN-Cera (400 Regular / 700 Bold) | SVN-Cera (400 / —) | SVN-Cera (700) |
| Background | Primary / solid | **Secondary / pastel** | Primary / solid |
| Text color | `--text/invert` (white) | `--text/primary` (black) | `--bg/surface-white` (white) |
| Right action | **Button label** (text inline) | **Close ×** icon | **CTA pill** (white pill) |
| Divider | Semi-transparent white vertical line | None | None |
| Usage context | Floating overlay, ephemeral | Inline in content | Full-width pinned bar |

---

## 11. Accessibility

| Requirement | Detail |
|---|---|
| Live region | `role="status"` + `aria-live="polite"` for non-urgent toasts; use `role="alert"` + `aria-live="assertive"` for Error/Warning |
| Button | Use native `<button>` for the action label — keyboard accessible by default |
| Icon | `aria-hidden="true"` — decorative; meaning conveyed by color + message text |
| Dismiss / auto-hide | Not defined in Figma spec. If toast auto-hides, ensure focus is returned to the triggering element |
| Contrast — text | `var(--text/invert)` #fff on Info #2169e8 → **4.64:1** ✅ AA; on Success #00bc3c → **2.52:1** ⚠️; on Warning #ff821e → **2.95:1** ⚠️; on Error #e60a32 → **4.58:1** ✅ |
| Contrast — divider | Semi-transparent white (#ffffff66) — decorative separator only, no contrast requirement |

> ⚠️ White text on Success (#00bc3c) and Warning (#ff821e) does not meet WCAG AA (4.5:1). Same issue as Global Banner — design decision; flag if compliance is required.

---

## 12. Keyboard Interactions

| Key | Behaviour |
|---|---|
| `Tab` | Moves focus to the action button (if `showButton=true`) |
| `Enter` / `Space` | Activates the action button |
| *(no button)* | Toast is non-interactive; no focusable elements |

---

## 13. AI Constraints — Do NOT

- **Do NOT** use `font-weight: 700` for message text — message uses `Text Base/Regular` (**400**), only button label uses Bold (**700**).
- **Do NOT** use `border-radius: 8px`. Toast uses **16px** — the pill shape is a key visual identifier.
- **Do NOT** add `padding-right` to the root container. Right padding is handled internally by the message zone (`pr-16px`) and button zone (`pr-16px`).
- **Do NOT** render the divider when `showButton=false`. It only appears when there is an action label.
- **Do NOT** use `color: var(--text/primary)` (black) for any text. All text is `var(--text/invert)` = white.
- **Do NOT** use the secondary background tokens (`--bg/info-secondary`, etc.). Toast uses primary solid backgrounds.
- **Do NOT** add a drop-shadow, border, or outline to the container unless explicitly requested — none is defined in Figma.
- **Do NOT** make the CTA a pill/badge like Global Banner. Toast's action is a plain text `<button>`, separated by a divider line.
- **Do NOT** change icon sizes. Both icon and divider height are **24px**.
- **Do NOT** use raw hex values — use CSS custom properties from Section 8.

---

## 14. Token Registry — Fully Resolved

All values confirmed as named tokens. No missing tokens.

| Token | Raw value | Status |
|---|---|---|
| `--bg/info-primary` | `#2169e8` | ✅ Confirmed |
| `--bg/success-primary` | `#00bc3c` | ✅ Confirmed |
| `--bg/warning-primary` | `#ff821e` | ✅ Confirmed |
| `--bg/error-primary` | `#e60a32` | ✅ Confirmed |
| `--text/invert` | `#ffffff` | ✅ Confirmed |
| `--icon/inverse` | `#ffffff` | ✅ Confirmed |
| `--bg/divider-white` | `#ffffff66` | ✅ Confirmed |

---

## 15. Related Components

- **Inform** (`inform.md`) — inline content banner; pastel bg, SVN-Cera Regular, black text, close ×
- **Global Banner** (`global-banner.md`) — full-width pinned bar; primary bg, SVN-Cera Bold, CTA pill
- **CheckBox** (`checkbox.md`) / **RadioBox** (`radio-box.md`) — form elements that may trigger a Toast on submission
