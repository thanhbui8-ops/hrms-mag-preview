# Component: CheckBox

**Figma node:** `4:1431`  
**File:** MAG – My Masterise (Internal)  
**Figma URL:** https://www.figma.com/design/wkBho71qHd1Rc9TQGsirvf/MAG---My-Masterise--Internal-?node-id=4-1431  
**Last extracted:** 2026-06-06

---

## 1. Purpose

A checkbox input that toggles between checked and unchecked states. Optionally displays an inline text label beside the icon. Used in forms, selection lists, and settings screens.

---

## 2. Props

| Prop | Type | Default | Description |
|---|---|---|---|
| `isChecked` | boolean | `true` | Whether the checkbox is checked |
| `disable` | boolean | `false` | Whether the checkbox is non-interactive (disabled) |
| `showText` | boolean | `true` | Whether to show the label text beside the icon |

All 3 props are independent — every combination of their values is valid (8 variants total).

---

## 3. Variant Matrix

| `isChecked` | `disable` | `showText` | Icon asset | Label text | Text color | Root element |
|---|---|---|---|---|---|---|
| true | false | true | checked-enabled | "Checked" | `var(--text/primary)` | `<button>` |
| true | false | false | checked-enabled | *(none)* | — | `<button>` |
| false | false | true | unchecked-enabled | "Unchecked" | `var(--text/primary)` | `<button>` |
| false | false | false | unchecked-enabled | *(none)* | — | `<button>` |
| true | true | true | checked-disabled | "Disabled" | `var(--text/disable)` | `<div>` |
| true | true | false | checked-disabled | *(none)* | — | `<div>` |
| false | true | true | unchecked-disabled | "Disabled" | `var(--text/disable)` | `<div>` |
| false | true | false | unchecked-disabled | *(none)* | — | `<div>` |

---

## 4. Anatomy

```
┌──────────────────────────┐
│  [■ checkbox]  Label     │
└──────────────────────────┘
```

| Element | Description |
|---|---|
| **Checkbox icon** | 32×32px clipping container. Inner SVG vector is inset 12.5% → effective visible icon area is 24×24px. |
| **Label text** | Visible only when `showText=true`. Single line, `Text Base/Bold`, flex-grows to fill. |

---

## 5. Visual Spec — Per State

### Icon visual states

There are 3 icon appearances. The correct icon SVG must be swapped per state:

| State | Icon name | Visual description | Token driving color |
|---|---|---|---|
| Checked + Enabled | `check_box_selected` | Rounded square filled `var(--bg/brand-primary)` with a white checkmark | `--bg/brand-primary` (#876c47) |
| Unchecked + Enabled | `check_box_unselect` | Rounded square outline only, no fill, no checkmark | `--border/enable` (#b3b3b3) |
| Unchecked + Disabled | `check_box_unselect` (disabled tint) | Same shape as unchecked, but stroke faded | `--border/disable` (#e5e5e5) |
| Checked + Disabled | `check_box_selected` (disabled tint) | Rounded square filled grey with faded checkmark | `--bg/disable` (#f2f2f2) fill, `--border/disable` stroke area |

> **Note:** In Figma the checkbox icon is embedded as an SVG asset, not a CSS-drawn shape. The 4 visual states correspond to 4 distinct SVG files. If re-implementing in CSS, use the token values above to match the intent.

### Layout

| Property | Value |
|---|---|
| Root display | `flex`, `flex-direction: row`, `align-items: center` |
| Gap (icon → text) | `var(--spacing/xs)` = 8px |
| Icon container | 32×32px, `overflow: hidden` |
| Inner icon inset | 12.5% on all sides (→ 24×24px effective) |
| Root element (enabled) | `<button>`, `cursor: pointer` |
| Root element (disabled) | `<div>`, `pointer-events: none`, `cursor: default` |
| Width | `width: auto` (Figma shows fixed widths per variant label length; in code use auto) |

### Label text

| State | Text content | Color | Font |
|---|---|---|---|
| Checked + Enabled | `"Checked"` | `var(--text/primary)` | `Text Base/Bold` |
| Unchecked + Enabled | `"Unchecked"` | `var(--text/primary)` | `Text Base/Bold` |
| Checked + Disabled | `"Disabled"` | `var(--text/disable)` | `Text Base/Bold` |
| Unchecked + Disabled | `"Disabled"` | `var(--text/disable)` | `Text Base/Bold` |

> Both checked and unchecked disabled states share the same label text `"Disabled"`. The actual label text in production should be the real field name (e.g., "Remember me", "Agree to terms") — `"Checked"` / `"Unchecked"` / `"Disabled"` are Figma placeholder strings only.

---

## 6. Design Tokens

All confirmed from Figma variable definitions on this node.

| Token | Raw value | Usage |
|---|---|---|
| `--text/primary` | `#000000` | Label text — enabled state |
| `--text/disable` | `#b3b3b3` | Label text — disabled state |
| `--bg/brand-primary` | `#876c47` | Checkbox fill — checked + enabled |
| `--bg/disable` | `#f2f2f2` | Checkbox fill — checked + disabled |
| `--border/enable` | `#b3b3b3` | Checkbox stroke — unchecked + enabled |
| `--border/disable` | `#e5e5e5` | Checkbox stroke — unchecked + disabled |
| `--spacing/xs` | `8px` | Gap between icon and label |

### Typography

| Token | Family | Weight | Size | Line height |
|---|---|---|---|---|
| `Text Base/Bold` | SVN-Cera | 700 | 14px | 20px |

Label text always uses `Text Base/Bold` regardless of state.

---

## 7. HTML / CSS Reference Implementation

```html
<!-- Checked + Enabled + showText -->
<button class="checkbox" aria-checked="true" role="checkbox">
  <span class="checkbox__icon checkbox__icon--checked-enabled" aria-hidden="true"></span>
  <span class="checkbox__label">Checked</span>
</button>

<!-- Unchecked + Enabled + showText -->
<button class="checkbox" aria-checked="false" role="checkbox">
  <span class="checkbox__icon checkbox__icon--unchecked-enabled" aria-hidden="true"></span>
  <span class="checkbox__label">Unchecked</span>
</button>

<!-- Checked + Disabled + showText -->
<div class="checkbox checkbox--disabled" aria-checked="true" aria-disabled="true" role="checkbox">
  <span class="checkbox__icon checkbox__icon--checked-disabled" aria-hidden="true"></span>
  <span class="checkbox__label checkbox__label--disabled">Disabled</span>
</div>

<!-- Unchecked + Disabled + showText -->
<div class="checkbox checkbox--disabled" aria-checked="false" aria-disabled="true" role="checkbox">
  <span class="checkbox__icon checkbox__icon--unchecked-disabled" aria-hidden="true"></span>
  <span class="checkbox__label checkbox__label--disabled">Disabled</span>
</div>

<!-- showText=false (icon only) — any state, just omit the label span -->
<button class="checkbox" aria-checked="true" role="checkbox" aria-label="[field name]">
  <span class="checkbox__icon checkbox__icon--checked-enabled" aria-hidden="true"></span>
</button>
```

```css
/* ── Root ── */
.checkbox {
  display: inline-flex;
  flex-direction: row;
  align-items: center;
  gap: var(--spacing/xs); /* 8px */
  cursor: pointer;
  background: none;
  border: none;
  padding: 0;
  /* width: auto — do not fix width */
}

.checkbox--disabled {
  pointer-events: none;
  cursor: default;
}

/* ── Icon container ── */
.checkbox__icon {
  flex-shrink: 0;
  width: 32px;
  height: 32px;
  overflow: hidden;
  position: relative;
  display: block;
  border-radius: 4px; /* approximate — driven by SVG shape */
}

/* ── Icon visual states (CSS-drawn fallback) ── */
/* If using SVG assets, swap the src per state instead of these CSS rules */

/* Checked + Enabled */
.checkbox__icon--checked-enabled {
  background: var(--bg/brand-primary);
  /* Checkmark drawn via SVG asset or pseudo-element */
}

/* Unchecked + Enabled */
.checkbox__icon--unchecked-enabled {
  background: transparent;
  border: 1.5px solid var(--border/enable);
}

/* Checked + Disabled */
.checkbox__icon--checked-disabled {
  background: var(--bg/disable);
  /* Faded checkmark via SVG asset */
}

/* Unchecked + Disabled */
.checkbox__icon--unchecked-disabled {
  background: transparent;
  border: 1.5px solid var(--border/disable);
}

/* ── Inner icon sizing (matches Figma's inset 12.5%) ── */
.checkbox__icon img,
.checkbox__icon svg {
  position: absolute;
  inset: 12.5%; /* → effective 24×24px inside 32×32px container */
  width: auto;
  height: auto;
}

/* ── Label ── */
.checkbox__label {
  flex: 1 0 0;
  min-width: 0;
  font-family: "SVN-Cera", sans-serif;
  font-weight: 700;
  font-size: 14px;
  line-height: 20px;
  color: var(--text/primary);
  word-break: break-word;
  text-align: left;
}

.checkbox__label--disabled {
  color: var(--text/disable);
}
```

---

## 8. Accessibility

| Requirement | Detail |
|---|---|
| Role | `role="checkbox"` on the root element |
| Checked state | `aria-checked="true"` or `aria-checked="false"` |
| Disabled | `aria-disabled="true"` on the `<div>` root; do **not** use `disabled` attribute (it is not a form element here) |
| Label | When `showText=true`: the visible text label is the accessible name. When `showText=false`: add `aria-label="[field name]"` to the root element. |
| Keyboard | `Space` key toggles checked state when enabled (handled by `<button>` natively or via `onKeyDown` if using `<div>`) |
| Focus ring | Do NOT remove the browser default focus outline on `<button>`. Supplement with a visible focus ring using `focus-visible` if needed. |
| Contrast — label (enabled) | `var(--text/primary)` #000 on white → **21:1** passes AAA |
| Contrast — label (disabled) | `var(--text/disable)` #b3b3b3 on white → **2.33:1** — below WCAG AA; this is by design for the disabled affordance |
| Contrast — icon (checked) | `var(--bg/brand-primary)` #876c47 on white → **3.85:1** — passes AA for UI components (3:1) |

---

## 9. Keyboard Interactions

| Key | Behaviour |
|---|---|
| `Tab` | Moves focus to the checkbox (when enabled) |
| `Space` | Toggles `isChecked` between true and false |
| `Enter` | No effect (checkbox convention; Enter is for buttons/links) |
| *(disabled)* | No keyboard focus, no interaction |

---

## 10. AI Constraints — Do NOT

- **Do NOT** use `<input type="checkbox">` — the Figma design uses a custom icon, not a native checkbox. Use `role="checkbox"` on a `<button>` or `<div>`.
- **Do NOT** render the root as `<button>` when `disable=true`. The disabled variant uses a non-interactive `<div>`.
- **Do NOT** change the icon container size. It must remain **32×32px** (not 24×24px — the 24px is the inner SVG area after 12.5% inset).
- **Do NOT** use `Text Base/Regular` for the label. The font weight is always **Bold** (`Text Base/Bold`, weight 700) regardless of state.
- **Do NOT** show any label text when `showText=false` — remove the element entirely, do not hide with `visibility: hidden`.
- **Do NOT** change the label content. In production, the label text should match the real field name, not the placeholder strings "Checked" / "Unchecked" / "Disabled".
- **Do NOT** add hover or active state styling. No interaction states beyond default/disabled are defined in the Figma component.
- **Do NOT** add a gap or padding inside the 32×32 icon container itself — the spacing between icon and text is controlled by `gap: var(--spacing/xs)` on the root.
- **Do NOT** use raw hex values — use CSS custom properties from Section 6 for all colors.
- **Do NOT** add a background color to the root element. The checkbox sits on whatever background the parent provides (`var(--bg/surface-white)` is implied).

---

## 11. Token Registry — Fully Resolved

All values confirmed as named tokens. No raw values in this component.

| Token | Raw value | Status |
|---|---|---|
| `--text/primary` | `#000000` | ✅ Confirmed |
| `--text/disable` | `#b3b3b3` | ✅ Confirmed |
| `--bg/brand-primary` | `#876c47` | ✅ Confirmed |
| `--bg/disable` | `#f2f2f2` | ✅ Confirmed |
| `--border/enable` | `#b3b3b3` | ✅ Confirmed |
| `--border/disable` | `#e5e5e5` | ✅ Confirmed |
| `--spacing/xs` | `8px` | ✅ Confirmed |

---

## 12. Related Components

- **Item List** (`item-list.md`) — rows that may contain a checkbox or toggle on the right
- **Toggle** — embedded in Item List; alternative binary selection control
- **Text View** (`text-view.md`) — multi-line text input, often accompanies checkboxes in forms
