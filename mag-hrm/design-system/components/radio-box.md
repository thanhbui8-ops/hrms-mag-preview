# Component: RadioBox

**Figma node:** `4:1488`  
**File:** MAG – My Masterise (Internal)  
**Figma URL:** https://www.figma.com/design/wkBho71qHd1Rc9TQGsirvf/MAG---My-Masterise--Internal-?node-id=4-1488  
**Last extracted:** 2026-06-06

---

## 1. Purpose

A single radio button option with an inline label. Used inside radio groups where only one option can be selected at a time. Always rendered with a visible text label — there is no label-hidden variant (unlike CheckBox).

---

## 2. Props

| Prop | Type | Default | Description |
|---|---|---|---|
| `isActive` | boolean | `true` | Whether this radio option is interactive (enabled). `false` = disabled. |
| `isChecked` | boolean | `true` | Whether this radio option is currently selected. |

All 4 combinations are valid.

> **Key difference from CheckBox:** RadioBox has **no `showText` prop** — the label is always visible. Also, the root element is always `<div>`, not `<button>`.

---

## 3. Variant Matrix

| `isActive` | `isChecked` | Icon | Label text | Label color | Root |
|---|---|---|---|---|---|
| true | true | `radio-checked-active` (image asset) | `"Checked"` | `var(--text/primary)` | `<div>` |
| true | false | CSS circle — `var(--border/enable)` | `"Unchecked"` | `var(--text/primary)` | `<div>` |
| false | true | `radio-checked-disabled` (image asset) | `"Disabled"` | `var(--text/disable)` | `<div>` |
| false | false | CSS circle — `var(--border/disable)` | `"Disabled"` | `var(--text/disable)` | `<div>` |

---

## 4. Anatomy

```
┌─────────────────────────┐
│  ( •)  Label text       │
└─────────────────────────┘
  ↑ 28×28px icon
        ↑ Text Base/Bold, 14px
```

| Element | Description |
|---|---|
| **Radio icon** | 28×28px. Two rendering methods depending on state — see Section 5. |
| **Label text** | Always visible. Single line, `Text Base/Bold`, `white-space: nowrap`. |

---

## 5. Visual Spec — Per State

### Icon rendering — two methods

#### Method A — Image asset (Checked states only)
Used when `isChecked=true`. A single `<img>` fills the entire 28×28px container (`inset: 0`).

| State | Asset name | Visual |
|---|---|---|
| `isActive=true`, `isChecked=true` | `radio-checked-active` (`imgGroup110`) | Outer ring stroke + filled brand-brown center dot |
| `isActive=false`, `isChecked=true` | `radio-checked-disabled` (`imgGroup111`) | Same shape but all tones muted/grey |

#### Method B — CSS-drawn circle (Unchecked states only)
Used when `isChecked=false`. A `<div>` sized 28×28px with `border-radius: 100px` and 1px border — no fill, no inner dot.

| State | Border token | Fill |
|---|---|---|
| `isActive=true`, `isChecked=false` | `var(--border/enable)` | none (transparent) |
| `isActive=false`, `isChecked=false` | `var(--border/disable)` | none (transparent) |

---

### Layout

| Property | Value |
|---|---|
| Root display | `flex`, `flex-direction: row`, `align-items: center` |
| Gap (icon → label) | `var(--spacing/xs)` = 8px |
| Icon container size | **28×28px** (not 32px — different from CheckBox) |
| Root element | `<div>` always (both enabled and disabled) |
| Width | `auto` — Figma shows fixed label-dependent widths; in code use `width: auto` |
| Height | 28px (driven by icon height) |

### Label

| State | Text | Color | Font |
|---|---|---|---|
| Active + Checked | `"Checked"` | `var(--text/primary)` | `Text Base/Bold` |
| Active + Unchecked | `"Unchecked"` | `var(--text/primary)` | `Text Base/Bold` |
| Disabled (any `isChecked`) | `"Disabled"` | `var(--text/disable)` | `Text Base/Bold` |

> `"Checked"` / `"Unchecked"` / `"Disabled"` are Figma placeholder strings. In production, replace with the actual option label (e.g., `"Hà Nội"`, `"Hồ Chí Minh"`). The label is always bold regardless of state.

---

## 6. Design Tokens

All confirmed from Figma variable definitions on this node.

| Token | Raw value | Usage |
|---|---|---|
| `--text/primary` | `#000000` | Label — active state |
| `--text/disable` | `#b3b3b3` | Label — disabled state |
| `--bg/brand-primary` | `#876c47` | Radio inner dot fill — checked + active (embedded in SVG asset) |
| `--bg/disable` | `#f2f2f2` | Radio fill — checked + disabled (embedded in SVG asset) |
| `--border/enable` | `#b3b3b3` | Radio circle border — unchecked + active |
| `--border/disable` | `#e5e5e5` | Radio circle border — unchecked + disabled |
| `--spacing/xs` | `8px` | Gap between icon and label |

### Typography

| Token | Family | Weight | Size | Line height | Letter spacing |
|---|---|---|---|---|---|
| `Text Base/Bold` | SVN-Cera | 700 | 14px | 20px | 0 |

---

## 7. HTML / CSS Reference Implementation

```html
<!-- Active + Checked -->
<div class="radio" role="radio" aria-checked="true" tabindex="0">
  <span class="radio__icon radio__icon--checked-active" aria-hidden="true">
    <img src="[radio-checked-active-asset]" alt="" />
  </span>
  <span class="radio__label">Checked</span>
</div>

<!-- Active + Unchecked -->
<div class="radio" role="radio" aria-checked="false" tabindex="0">
  <span class="radio__icon radio__icon--unchecked-active" aria-hidden="true"></span>
  <span class="radio__label">Unchecked</span>
</div>

<!-- Disabled + Checked -->
<div class="radio radio--disabled" role="radio" aria-checked="true" aria-disabled="true" tabindex="-1">
  <span class="radio__icon radio__icon--checked-disabled" aria-hidden="true">
    <img src="[radio-checked-disabled-asset]" alt="" />
  </span>
  <span class="radio__label radio__label--disabled">Disabled</span>
</div>

<!-- Disabled + Unchecked -->
<div class="radio radio--disabled" role="radio" aria-checked="false" aria-disabled="true" tabindex="-1">
  <span class="radio__icon radio__icon--unchecked-disabled" aria-hidden="true"></span>
  <span class="radio__label radio__label--disabled">Disabled</span>
</div>
```

```css
/* ── Root ── */
.radio {
  display: inline-flex;
  flex-direction: row;
  align-items: center;
  gap: var(--spacing/xs); /* 8px */
  cursor: pointer;
  width: auto;
  height: 28px;
}

.radio--disabled {
  pointer-events: none;
  cursor: default;
}

/* ── Icon container (always 28×28px) ── */
.radio__icon {
  flex-shrink: 0;
  width: 28px;
  height: 28px;
  position: relative;
  display: block;
}

/* Checked states — image fills the container */
.radio__icon--checked-active img,
.radio__icon--checked-disabled img {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  display: block;
}

/* Unchecked + Active — CSS-drawn circle */
.radio__icon--unchecked-active {
  border: 1px solid var(--border/enable);
  border-radius: 100px;
  background: transparent;
}

/* Unchecked + Disabled — CSS-drawn circle, faded */
.radio__icon--unchecked-disabled {
  border: 1px solid var(--border/disable);
  border-radius: 100px;
  background: transparent;
}

/* ── Label ── */
.radio__label {
  flex-shrink: 0;
  font-family: "SVN-Cera", sans-serif;
  font-weight: 700;
  font-size: 14px;
  line-height: 20px;
  color: var(--text/primary);
  white-space: nowrap;
  word-break: break-word;
}

.radio__label--disabled {
  color: var(--text/disable);
}
```

### Radio group wrapper (parent responsibility)

```html
<div role="radiogroup" aria-labelledby="group-label-id">
  <p id="group-label-id">Choose an option</p>
  <div class="radio" role="radio" aria-checked="true" tabindex="0">…</div>
  <div class="radio" role="radio" aria-checked="false" tabindex="-1">…</div>
  <div class="radio" role="radio" aria-checked="false" tabindex="-1">…</div>
</div>
```

---

## 8. Critical Differences vs. CheckBox

| Aspect | CheckBox (`4:1431`) | RadioBox (`4:1488`) |
|---|---|---|
| Root element (enabled) | `<button>` | `<div>` (always) |
| `showText` prop | ✅ Yes — label can be hidden | ✗ No — label always visible |
| Props | `isChecked`, `disable`, `showText` | `isActive`, `isChecked` |
| "Disabled" prop name | `disable` (boolean) | `isActive` (boolean, inverted — `false` = disabled) |
| Icon size | 32×32px container (24px inner inset 12.5%) | **28×28px** — image fills full container |
| Unchecked rendering | Image asset | **CSS-drawn circle** |
| Role | `role="checkbox"` | `role="radio"` inside `role="radiogroup"` |
| Multi-select | Yes | No — only one checked at a time per group |

---

## 9. Accessibility

| Requirement | Detail |
|---|---|
| Role | Each option: `role="radio"`. Parent group: `role="radiogroup"` with `aria-labelledby` pointing to group label. |
| Checked state | `aria-checked="true"` or `aria-checked="false"` |
| Disabled | `aria-disabled="true"` + `tabindex="-1"` on disabled options |
| Focus management | Only the checked (or first) option in the group should have `tabindex="0"`. All others: `tabindex="-1"`. Arrow keys move focus within the group. |
| Label | Visible `<span class="radio__label">` provides the accessible name. Do not use `aria-label` unless the visible text is absent. |
| Keyboard (group) | `Tab` → enters group (focuses current selection). `Arrow Up/Down` or `Arrow Left/Right` → moves selection within group. |
| Contrast — label (active) | `var(--text/primary)` #000 on white → **21:1** passes AAA |
| Contrast — label (disabled) | `var(--text/disable)` #b3b3b3 on white → **2.33:1** — below AA; intentional for disabled affordance |
| Contrast — unchecked border | `var(--border/enable)` #b3b3b3 on white → **2.33:1** — meets non-text UI threshold (3:1 is recommended; flag for review) |

---

## 10. Keyboard Interactions

| Key | Behaviour |
|---|---|
| `Tab` | Enters the radio group; focuses the currently checked option (or first option if none checked) |
| `Shift + Tab` | Exits the radio group |
| `Arrow Down` / `Arrow Right` | Moves to and selects the next option in the group |
| `Arrow Up` / `Arrow Left` | Moves to and selects the previous option in the group |
| `Space` | Selects the focused option (if not already selected) |
| *(on disabled option)* | No focus, no interaction |

---

## 11. AI Constraints — Do NOT

- **Do NOT** use `<input type="radio">` — this is a fully custom component. Use `role="radio"` and `role="radiogroup"`.
- **Do NOT** use `<button>` as the root element. The Figma component always uses `<div>` — keyboard and click handling must be wired manually.
- **Do NOT** change the icon size to 32px. The RadioBox icon is **28×28px** (4px smaller than CheckBox).
- **Do NOT** apply the 12.5% inset used in CheckBox. For RadioBox, checked-state images fill the full 28×28px container (`inset: 0`).
- **Do NOT** draw the unchecked icon as an image. Use a CSS-only circle (`border-radius: 100px`, `border: 1px solid var(--border/enable)`).
- **Do NOT** hide the label — there is no `showText=false` variant. The label is always rendered.
- **Do NOT** use `Text Base/Regular` for the label. Always **Bold** (`font-weight: 700`).
- **Do NOT** allow multiple RadioBox items to have `isChecked=true` simultaneously within the same group.
- **Do NOT** add a fill/background color to the unchecked circle. Both unchecked states have `background: transparent`.
- **Do NOT** invert the `isActive` prop name to `disable` — in RadioBox, `isActive=false` means disabled (the prop is named differently from CheckBox's `disable`).
- **Do NOT** use raw hex values. Use CSS custom properties from Section 6.
- **Do NOT** add hover state styling. No hover/press states are defined in the Figma component.

---

## 12. Token Registry — Fully Resolved

All values confirmed as named tokens. No raw values in this component.

| Token | Raw value | Status |
|---|---|---|
| `--text/primary` | `#000000` | ✅ Confirmed |
| `--text/disable` | `#b3b3b3` | ✅ Confirmed |
| `--bg/brand-primary` | `#876c47` | ✅ Confirmed (in SVG asset) |
| `--bg/disable` | `#f2f2f2` | ✅ Confirmed (in SVG asset) |
| `--border/enable` | `#b3b3b3` | ✅ Confirmed |
| `--border/disable` | `#e5e5e5` | ✅ Confirmed |
| `--spacing/xs` | `8px` | ✅ Confirmed |

---

## 13. Related Components

- **CheckBox** (`checkbox.md`) — binary toggle; similar visual pattern but different semantics, icon size, and `showText` prop
- **Item List** (`item-list.md`) — rows that may embed a radio or toggle option
