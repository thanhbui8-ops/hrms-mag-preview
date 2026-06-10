# Component: Item List

**Figma node:** `171:5680`  
**File:** MAG – My Masterise (Internal)  
**Figma URL:** https://www.figma.com/design/wkBho71qHd1Rc9TQGsirvf/MAG---My-Masterise--Internal-?node-id=171-5680  
**Last extracted:** 2026-06-06  
**Aliases:** item list, list item, list row

---

## 1. Purpose

A single horizontal row used inside list/menu views. Composes a left zone (optional icon), a center label, and a right zone (action or value indicator). Rows stack vertically; the `divider` prop controls the bottom separator line between rows.

---

## 2. Props

| Prop | Type | Default | Valid values |
|---|---|---|---|
| `iconLeft` | string | `"ic24"` | `"ic40"` · `"ic24"` · `"None"` |
| `right` | string | `"Icon"` | `"Icon"` · `"Text"` · `"Text + Icon"` · `"Toggle"` · `"Label"` |
| `divider` | boolean | `true` | `true` · `false` |

### Valid `iconLeft` × `right` combinations

| | Icon | Text | Text + Icon | Toggle | Label |
|---|:---:|:---:|:---:|:---:|:---:|
| **ic40** | ✅ | ✗ | ✗ | ✗ | ✗ |
| **ic24** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **None** | ✅ | ✅ | ✅ | ✅ | ✅ |

`iconLeft="ic40"` is **only** valid with `right="Icon"`. All other `right` values require `ic24` or `None`.

---

## 3. Anatomy

```
┌──────────────────────────────────────────────────────┐
│ [left icon]  Label text              [right element] │
├──────────────────────────────────────────────────────┤  ← divider line (if divider=true)
```

| Zone | Element | Notes |
|---|---|---|
| **Left — ic40** | 40×40px circular container + icon inside | Background `var(--bg/disable)`, rounded-full. Contains an inner 24×24 icon. |
| **Left — ic24** | 24×24px icon | Placeholder icon; swap for actual icon per usage. |
| **Left — None** | *(absent)* | No left element rendered. |
| **Center** | Label text `"Item list"` | Single line, `Text Base/Regular`, `var(--text/primary)`. Flex-grows to fill space. |
| **Right — Icon** | 24×24px chevron-right arrow | Indicates row is tappable/navigable. |
| **Right — Text** | Right-aligned bold text | `Text Base/Bold`, `var(--text/primary)`. Example value: `"Nguyễn Văn A"`. |
| **Right — Text + Icon** | Bold text + 24×24px info icon | Text right-aligned, icon at far right. Gap 8px between text and icon. |
| **Right — Toggle** | 52×32px toggle switch | Always rendered in `Active` (on) state visually. See Sub-components. |
| **Right — Label** | Pill badge with text `"Label"` | See Sub-components. |
| **Bottom** | 1px horizontal divider line | Only rendered when `divider=true`. Left-inset 16px from container edge. |

---

## 4. Heights

Height is determined by the `right` prop (regardless of `iconLeft`):

| `right` value | Height |
|---|---|
| `"Icon"` | 56px (default) |
| `"Text"` with `iconLeft="None"` | 52px |
| `"Text"` with `iconLeft="ic24"` | 56px |
| `"Text + Icon"` | 56px |
| `"Toggle"` | 64px |
| `"Label"` | 61px |
| `iconLeft="ic40"` + `right="Icon"` | auto height (flex, content-driven) |

---

## 5. Visual Spec — All Variants

### Layout rules (all variants)
- Component width: 343px in Figma; use `width: 100%` in code.
- Background: `var(--bg/surface-white)` always.
- Internal padding: `var(--spacing/md)` (16px) all sides; except `right="Icon"` uses `pr: var(--spacing/xs)` (8px).
- Gap between elements: `var(--spacing/sm)` (12px).
- All items vertically centered (`align-items: center`).

### iconLeft = ic40, right = Icon
```
┌─────────────────────────────────────┐
│ [●ic40] Item list            [›]   │
└─────────────────────────────────────┘
```
- ic40 container: 40×40px, `border-radius: 9999px`, `bg: var(--bg/disable)`
- Inner icon: 24×24px (building/apartment SVG), inset 20% inside container
- Label: `Text Base/Regular`, `var(--text/primary)`, flex-grow
- Right chevron: 24×24px, rotated −90°
- Padding: `pl: var(--spacing/md)`, `pr: var(--spacing/xs)`, `py: var(--spacing/md)`
- Divider line rendered as a separate bottom element when `divider=true`

### iconLeft = ic24, right = Icon
```
┌─────────────────────────────────────┐
│ [ic] Item list               [›]   │
└─────────────────────────────────────┘
```
- Left: 24×24px icon
- Center label: `Text Base/Regular`, `var(--text/primary)`, flex-grow
- Right: chevron icon 24×24px
- Padding: `pl: var(--spacing/md)`, `pr: var(--spacing/xs)`, `py: var(--spacing/md)`

### iconLeft = None, right = Icon
- Same as ic24/Icon but no left icon. Label starts at left padding edge.

### iconLeft = ic24 / None, right = Text
```
┌─────────────────────────────────────┐
│ [ic] Item list       Nguyễn Văn A  │
└─────────────────────────────────────┘
```
- Left label: `Text Base/Regular`, `var(--text/primary)`, flex-grow
- Right value: `Text Base/Bold`, `var(--text/primary)`, right-aligned, flex-grow
- Padding: `var(--spacing/md)` all sides (16px)

### iconLeft = ic24 / None, right = Text + Icon
```
┌─────────────────────────────────────────┐
│ [ic] Item list   Nguyễn Văn A  [info]  │
└─────────────────────────────────────────┘
```
- Right zone: flex row, gap 8px
  - Bold text: `Text Base/Bold`, `var(--text/primary)`, right-aligned, flex-grow
  - Info icon: 24×24px

### iconLeft = ic24 / None, right = Toggle
```
┌─────────────────────────────────────┐
│ [ic] Item list            [toggle] │
└─────────────────────────────────────┘
```
- Right: Toggle sub-component (52×32px). See Section 6.

### iconLeft = ic24 / None, right = Label
```
┌─────────────────────────────────────┐
│ [ic] Item list              [Label]│
└─────────────────────────────────────┘
```
- Right: Label sub-component. See Section 6.

### Divider line
- When `divider=true`: a 1px horizontal line rendered at the bottom of the row.
- Color: `var(--bg/divider-grey)`
- Left inset: 16px from container left edge; extends to right edge.
- When `divider=false`: no line rendered.

---

## 6. Sub-components

### Label (badge/pill)
Used as the right element when `right="Label"`.

| Property | Value |
|---|---|
| Background | `var(--bg/disable)` |
| Border radius | 8px |
| Padding | 2px top/bottom, 8px left/right |
| Text | `"Label"` — `Text Base/Bold`, `var(--text/secondary)` |
| Display | inline-flex, centered |

```html
<span class="label-badge">Label</span>
```
```css
.label-badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 2px 8px;
  border-radius: 8px;
  background: var(--bg/disable);
  font-family: "SVN-Cera", sans-serif;
  font-weight: 700;
  font-size: 14px;
  line-height: 20px;
  color: var(--text/secondary);
  white-space: nowrap;
}
```

### Toggle
Used as the right element when `right="Toggle"`. Always shown in **Active (ON)** visual state.

| Property | Value |
|---|---|
| Width | 52px |
| Height | 32px |
| Track border-radius | 45px (pill) |
| Track background (active) | `var(--bg/brand-primary)` |
| Thumb | white circle, inset `12.5% 7.69% 12.5% 46.15%` within track |
| Thumb background | `var(--bg/surface-white)` |
| Thumb border-radius | 45px |

```html
<div class="toggle toggle--active">
  <div class="toggle__track"></div>
  <div class="toggle__thumb"></div>
</div>
```
```css
.toggle {
  position: relative;
  width: 52px;
  height: 32px;
}
.toggle__track {
  position: absolute;
  inset: 0;
  border-radius: 45px;
  background: var(--bg/brand-primary);
}
.toggle__thumb {
  position: absolute;
  /* Active/ON position — thumb on right */
  top: 12.5%;
  bottom: 12.5%;
  left: 46.15%;
  right: 7.69%;
  border-radius: 45px;
  background: var(--bg/surface-white);
}
```

> ⚠️ The Toggle sub-component here is always rendered visually as ON. If the parent screen requires an OFF state, the toggle needs its own full state management (OFF: thumb left, track bg `var(--bg/disable)`). This doc covers only what is defined in the Figma component.

---

## 7. Design Tokens

All confirmed from Figma variable definitions on this node.

| Token | Raw value | Usage |
|---|---|---|
| `--text/primary` | `#000000` | Center label text, right Text value |
| `--text/secondary` | `#666666` | Label badge text |
| `--bg/surface-white` | `#ffffff` | Row background |
| `--bg/disable` | `#f2f2f2` | ic40 icon container bg, Label badge bg |
| `--bg/brand-primary` | `#876c47` | Toggle track (active) |
| `--bg/divider-grey` | `rgba(0,0,0,0.05)` | Divider line color |
| `--icon/primary` | `#666666` | Default icon tint |
| `--icon/brand` | `#876c47` | Brand-colored icon tint |
| `--icon/placeholder` | `#b3b3b3` | Placeholder icon tint |
| `--spacing/xs` | `8px` | Right padding (Icon right variant) |
| `--spacing/sm` | `12px` | Gap between elements |
| `--spacing/md` | `16px` | Padding (top, bottom, left) |

### Typography

| Token | Family | Weight | Size | Line height |
|---|---|---|---|---|
| `Text Base/Regular` | SVN-Cera | 400 | 14px | 20px |
| `Text Base/Bold` | SVN-Cera | 700 | 14px | 20px |

Center label uses `Text Base/Regular`. Right `Text` / `Text + Icon` values use `Text Base/Bold`.

---

## 8. HTML / CSS Reference Implementation

```html
<!-- ic24 + Icon + divider (most common variant) -->
<div class="item-list item-list--has-divider">
  <div class="item-list__inner item-list__inner--pr-xs">
    <img class="item-list__icon-left" src="[icon-src]" width="24" height="24" alt="" aria-hidden="true" />
    <span class="item-list__label">Item list</span>
    <img class="item-list__chevron" src="[chevron-src]" width="24" height="24" alt="" aria-hidden="true" />
  </div>
  <div class="item-list__divider"></div>
</div>

<!-- None + Text + no divider -->
<div class="item-list">
  <div class="item-list__inner item-list__inner--p-all">
    <span class="item-list__label">Item list</span>
    <span class="item-list__value-text">Nguyễn Văn A</span>
  </div>
</div>

<!-- ic24 + Toggle + divider -->
<div class="item-list item-list--toggle item-list--has-divider">
  <div class="item-list__inner item-list__inner--p-all">
    <img class="item-list__icon-left" src="[icon-src]" width="24" height="24" alt="" aria-hidden="true" />
    <span class="item-list__label">Item list</span>
    <div class="toggle toggle--active" role="switch" aria-checked="true">
      <div class="toggle__track"></div>
      <div class="toggle__thumb"></div>
    </div>
  </div>
  <div class="item-list__divider"></div>
</div>
```

```css
/* ── Container ── */
.item-list {
  position: relative;
  width: 100%;
  background: var(--bg/surface-white);
  height: 56px; /* default */
}
.item-list--toggle { height: 64px; }
.item-list--label  { height: 61px; }
.item-list--text-none { height: 52px; } /* right=Text, iconLeft=None */

/* ── Inner row ── */
.item-list__inner {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  gap: var(--spacing/sm); /* 12px */
}
/* Default padding: left 16, right 16 */
.item-list__inner--p-all {
  padding: var(--spacing/md);
}
/* Icon-right variant: right padding reduced */
.item-list__inner--pr-xs {
  padding: var(--spacing/md) var(--spacing/xs) var(--spacing/md) var(--spacing/md);
}

/* ── Left icon (ic24) ── */
.item-list__icon-left {
  flex-shrink: 0;
  width: 24px;
  height: 24px;
  overflow: clip;
}

/* ── ic40 container ── */
.item-list__icon-ic40 {
  flex-shrink: 0;
  width: 40px;
  height: 40px;
  border-radius: 9999px;
  background: var(--bg/disable);
  position: relative;
}
.item-list__icon-ic40 img {
  position: absolute;
  inset: 20%;
  width: auto;
  height: auto;
}

/* ── Center label ── */
.item-list__label {
  flex: 1 0 0;
  min-width: 0;
  font-family: "SVN-Cera", sans-serif;
  font-weight: 400;
  font-size: 14px;
  line-height: 20px;
  color: var(--text/primary);
  word-break: break-word;
}

/* ── Right: chevron icon ── */
.item-list__chevron {
  flex-shrink: 0;
  width: 24px;
  height: 24px;
}

/* ── Right: Text value ── */
.item-list__value-text {
  flex: 1 0 0;
  min-width: 0;
  font-family: "SVN-Cera", sans-serif;
  font-weight: 700;
  font-size: 14px;
  line-height: 20px;
  color: var(--text/primary);
  text-align: right;
}

/* ── Right: Text + Icon ── */
.item-list__value-text-icon {
  flex: 1 0 0;
  min-width: 0;
  display: flex;
  align-items: center;
  gap: 8px;
}
.item-list__value-text-icon .item-list__value-text {
  flex: 1 0 0;
}
.item-list__info-icon {
  flex-shrink: 0;
  width: 24px;
  height: 24px;
  overflow: clip;
}

/* ── Divider ── */
.item-list__divider {
  position: absolute;
  bottom: 0;
  left: 16px;
  right: 0;
  height: 1px;
  background: var(--bg/divider-grey);
}
```

---

## 9. Accessibility

| Requirement | Detail |
|---|---|
| Row role | Navigable rows: use `<button>` or `<a>` with `role="listitem"` inside a `<ul role="list">` |
| Toggle | `role="switch"`, `aria-checked="true/false"`, keyboard-activatable with `Space` |
| Icon-only elements | All decorative icons: `aria-hidden="true"`, empty `alt=""` |
| Label badge | Static text, no special ARIA needed |
| Chevron icon | `aria-hidden="true"` — the row itself is the interactive target |
| Contrast — label text | `var(--text/primary)` #000 on white → **21:1** passes AAA |
| Contrast — badge text | `var(--text/secondary)` #666 on `var(--bg/disable)` #f2f2f2 → **5.74:1** passes AA |
| Disabled state | Not defined in Figma for this component; do not implement without design spec |

---

## 10. Keyboard Interactions

| Key | Behaviour |
|---|---|
| `Tab` | Moves focus to the row (if interactive) or to the Toggle |
| `Enter` / `Space` | Activates the row action, or toggles the Toggle switch |
| Arrow keys | If inside a list, navigate between rows per parent list implementation |

---

## 11. AI Constraints — Do NOT

- **Do NOT** use `iconLeft="ic40"` with any `right` value other than `"Icon"`. That combination does not exist in the design.
- **Do NOT** change row heights. Use the exact height per `right` prop as defined in Section 4.
- **Do NOT** add borders to the row itself. The only divider is the 1px bottom line inside `--bg/divider-grey`.
- **Do NOT** change the gap between elements. It is always `var(--spacing/sm)` = 12px.
- **Do NOT** add hover or pressed state styling. No interaction states are defined in the Figma component.
- **Do NOT** render the Toggle in an OFF visual state. The Figma component only defines the ON (Active) appearance.
- **Do NOT** wrap the right `Text` value in a separate container — it is a bare `<span>` or `<p>` that flex-grows.
- **Do NOT** change the divider inset. It is always `left: 16px`; it does not follow the icon indent.
- **Do NOT** add shadows or elevation to the row.
- **Do NOT** use raw hex values; always use CSS custom properties from Section 7.
- **Do NOT** add a sub-label or description line under the main label. The ic40 variant in Figma shows a single label line only (gap-[2px] container is reserved but empty in the extracted design).

---

## 12. Variant Matrix — Quick Reference

| `iconLeft` | `right` | `divider` | Height | Left | Right element |
|---|---|---|---|---|---|
| ic40 | Icon | true / false | auto | 40px circle icon | Chevron |
| ic24 | Icon | true / false | 56px | 24px icon | Chevron |
| None | Icon | true / false | 56px | — | Chevron |
| ic24 | Text | true / false | 56px | 24px icon | Bold text |
| None | Text | true / false | 52px | — | Bold text |
| ic24 | Text + Icon | true / false | 56px | 24px icon | Bold text + info icon |
| None | Text + Icon | true / false | 56px | — | Bold text + info icon |
| ic24 | Toggle | true / false | 64px | 24px icon | Toggle switch |
| None | Toggle | true / false | 64px | — | Toggle switch |
| ic24 | Label | true / false | 61px | 24px icon | Pill badge |
| None | Label | true / false | 61px | — | Pill badge |

---

## 13. Related Components

- **Text View** (`text-view.md`) — multi-line text input, often appears in forms below list screens
- **Toggle** — embedded sub-component; not a standalone component in this design system
- **Label / Badge** — embedded sub-component in this row; may appear as a standalone chip elsewhere
