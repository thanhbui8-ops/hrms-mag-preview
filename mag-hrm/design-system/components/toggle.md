# Component: Toggle

**Figma node:** `4:1507`  
**File:** MAG – My Masterise (Internal)  
**Figma URL:** https://www.figma.com/design/wkBho71qHd1Rc9TQGsirvf/MAG---My-Masterise--Internal-?node-id=4-1507  
**Last extracted:** 2026-06-06  
**Aliases:** toggle, switch

---

## 1. Purpose

A standalone on/off switch control. Has no built-in label — label text is always provided by the parent context (e.g. an Item List row). Covers 4 distinct visual states across 2 dimensions: **on/off** × **enabled/disabled**.

---

## 2. Props

| Prop | Type | Default | Valid values |
|---|---|---|---|
| `state` | string | `"Active"` | `"Active"` · `"Inactive"` · `"Disabled Active"` · `"Disabled"` |

---

## 3. State Semantics

| `state` value | On/Off | Interactive | Meaning |
|---|---|---|---|
| `"Active"` | ON | ✅ Yes | Toggle is switched ON, user can interact |
| `"Inactive"` | OFF | ✅ Yes | Toggle is switched OFF, user can interact |
| `"Disabled Active"` | ON | ✗ No | Toggle is ON but locked/non-interactive |
| `"Disabled"` | OFF | ✗ No | Toggle is OFF and locked/non-interactive |

> The root element is always `<div>`. There is no `<button>` variant — interactive behaviour and keyboard handling must be added by the parent or a wrapper component.

---

## 4. Anatomy

```
┌──────────────────────────────────────────┐
│  ┌───────────────────────────────────┐   │  ← Track (52×32px, border-radius: 45px)
│  │                       ┌────────┐  │   │
│  │                       │  Thumb │  │   │  ← Thumb (24×24px, white, border-radius: 45px)
│  │                       └────────┘  │   │
│  └───────────────────────────────────┘   │
└──────────────────────────────────────────┘
       ON state: thumb on RIGHT
       OFF state: thumb on LEFT
```

| Element | Description |
|---|---|
| **Track** | Pill-shaped background. 52×32px, `border-radius: 45px`. Color changes per state. |
| **Thumb** | White circle. 24×24px, `border-radius: 45px`, `background: var(--bg/surface-white)`. Positioned LEFT (off) or RIGHT (on). |

---

## 5. Visual Spec — All States

### Dimensions (fixed, all states)

| Property | Value |
|---|---|
| Component width | 52px |
| Component height | 32px |
| Track border-radius | 45px |
| Thumb size | 24×24px (inset 12.5% = 4px from top/bottom edges) |
| Thumb border-radius | 45px |
| Thumb background | `var(--bg/surface-white)` always |

### Thumb position (via CSS `inset`)

| Toggle position | `inset` value | Computed position |
|---|---|---|
| **ON (right)** | `12.5% 7.69% 12.5% 46.15%` | top: 4px, right: 4px, bottom: 4px, left: 24px |
| **OFF (left)** | `12.5% 46.15% 12.5% 7.69%` | top: 4px, right: 24px, bottom: 4px, left: 4px |

### Track color per state

| `state` | Track background token | Thumb position | Track raw value |
|---|---|---|---|
| `"Active"` | `var(--bg/brand-primary)` | RIGHT (ON) | #876c47 |
| `"Inactive"` | `var(--border/enable)` | LEFT (OFF) | #b3b3b3 |
| `"Disabled Active"` | `var(--bg/disable)` | RIGHT (ON) | #f2f2f2 |
| `"Disabled"` | `var(--bg/disable)` | LEFT (OFF) | #f2f2f2 |

> `"Disabled"` and `"Disabled Active"` share the same track token (`var(--bg/disable)`). The only visual difference between them is **thumb position** (left vs right).

---

## 6. Design Tokens

All confirmed from Figma variable definitions on this node.

| Token | Raw value | Usage |
|---|---|---|
| `--bg/brand-primary` | `#876c47` | Track — Active (ON + enabled) |
| `--border/enable` | `#b3b3b3` | Track — Inactive (OFF + enabled) |
| `--bg/disable` | `#f2f2f2` | Track — both Disabled states |
| `--bg/surface-white` | `#ffffff` | Thumb — all states |

No typography tokens — Toggle has no built-in text.

---

## 7. HTML / CSS Reference Implementation

```html
<!-- Active (ON + enabled) -->
<div class="toggle toggle--active" role="switch" aria-checked="true" tabindex="0">
  <div class="toggle__track"></div>
  <div class="toggle__thumb"></div>
</div>

<!-- Inactive (OFF + enabled) -->
<div class="toggle toggle--inactive" role="switch" aria-checked="false" tabindex="0">
  <div class="toggle__track"></div>
  <div class="toggle__thumb"></div>
</div>

<!-- Disabled Active (ON + disabled) -->
<div class="toggle toggle--disabled-active" role="switch" aria-checked="true" aria-disabled="true" tabindex="-1">
  <div class="toggle__track"></div>
  <div class="toggle__thumb"></div>
</div>

<!-- Disabled (OFF + disabled) -->
<div class="toggle toggle--disabled" role="switch" aria-checked="false" aria-disabled="true" tabindex="-1">
  <div class="toggle__track"></div>
  <div class="toggle__thumb"></div>
</div>
```

```css
/* ── Root ── */
.toggle {
  position: relative;
  width: 52px;
  height: 32px;
  cursor: pointer;
  flex-shrink: 0;
}

.toggle--disabled,
.toggle--disabled-active {
  pointer-events: none;
  cursor: default;
}

/* ── Track ── */
.toggle__track {
  position: absolute;
  inset: 0;
  border-radius: 45px;
}

/* Track colors per state */
.toggle--active      .toggle__track { background: var(--bg/brand-primary); }
.toggle--inactive    .toggle__track { background: var(--border/enable); }
.toggle--disabled    .toggle__track { background: var(--bg/disable); }
.toggle--disabled-active .toggle__track { background: var(--bg/disable); }

/* ── Thumb ── */
.toggle__thumb {
  position: absolute;
  border-radius: 45px;
  background: var(--bg/surface-white);
  /* top: 12.5% = 4px, bottom: 12.5% = 4px → height: 24px */
}

/* Thumb ON (right) */
.toggle--active .toggle__thumb,
.toggle--disabled-active .toggle__thumb {
  /* inset: 12.5% 7.69% 12.5% 46.15% */
  top: 12.5%;       /* 4px */
  bottom: 12.5%;    /* 4px */
  left: 46.15%;     /* 24px */
  right: 7.69%;     /* 4px */
}

/* Thumb OFF (left) */
.toggle--inactive .toggle__thumb,
.toggle--disabled .toggle__thumb {
  /* inset: 12.5% 46.15% 12.5% 7.69% */
  top: 12.5%;       /* 4px */
  bottom: 12.5%;    /* 4px */
  left: 7.69%;      /* 4px */
  right: 46.15%;    /* 24px */
}
```

### Animated version (optional, not in Figma spec)

```css
/* Smooth thumb transition — add only if animation is desired */
.toggle__thumb {
  transition: left 0.2s ease, right 0.2s ease;
}
```

---

## 8. Accessibility

| Requirement | Detail |
|---|---|
| Role | `role="switch"` on the root element |
| Checked state | `aria-checked="true"` (Active / Disabled Active) or `aria-checked="false"` (Inactive / Disabled) |
| Disabled | `aria-disabled="true"` + `tabindex="-1"` for both Disabled states |
| Label | **Toggle has no built-in label.** The parent must associate a visible label via `aria-labelledby="[label-id]"` or `aria-label="[field name]"`. Without a label, assistive technology cannot describe the toggle's purpose. |
| Keyboard | `Space` toggles between Active ↔ Inactive (when enabled); wire via `onKeyDown` on the `<div>` |
| Focus ring | Add a `focus-visible` outline since the `<div>` has no native focus style |
| Contrast — Active track | `var(--bg/brand-primary)` #876c47 on white → **3.85:1** (passes AA for UI components ≥ 3:1) |
| Contrast — Inactive track | `var(--border/enable)` #b3b3b3 on white → **2.33:1** (below 3:1 for non-text UI; flag for review) |
| Contrast — Disabled track | `var(--bg/disable)` #f2f2f2 on white → **1.13:1** — intentionally low, conveys non-interactive state |

---

## 9. Keyboard Interactions

| Key | Behaviour |
|---|---|
| `Tab` | Moves focus to the toggle (when enabled; `tabindex="0"`) |
| `Shift + Tab` | Moves focus away |
| `Space` | Toggles between `"Active"` and `"Inactive"` |
| `Enter` | No effect (switch convention) |
| *(disabled states)* | No keyboard focus (`tabindex="-1"`), no interaction |

---

## 10. Usage in Context

Toggle appears as an embedded sub-component inside **Item List** (`item-list.md`) when `right="Toggle"`. In that context:

- Item List always renders Toggle in `"Active"` visual state (ON)
- If the parent screen requires an OFF state, the parent must pass `state="Inactive"` explicitly
- The accessible label comes from the Item List row's center label text (e.g. `"Receive notifications"`)

---

## 11. AI Constraints — Do NOT

- **Do NOT** use `<button>`, `<input type="checkbox">`, or any semantic interactive element as the root. Always use `<div role="switch">` and add interactivity manually.
- **Do NOT** change the fixed dimensions: width **52px**, height **32px**. These are non-negotiable.
- **Do NOT** change the border-radius. Both track and thumb use **45px** exactly.
- **Do NOT** add a border to the track in any state. No border is defined in Figma.
- **Do NOT** change the thumb color. It is always `var(--bg/surface-white)` in all 4 states.
- **Do NOT** add a drop shadow or elevation to the thumb or track.
- **Do NOT** use different track tokens for `"Disabled"` and `"Disabled Active"` — both use `var(--bg/disable)`.
- **Do NOT** render any label text inside the Toggle. It is a label-free control; the parent provides the label.
- **Do NOT** use raw hex values — always use CSS custom properties from Section 6.
- **Do NOT** add animation or transition unless explicitly requested. The Figma spec defines only static states.
- **Do NOT** add hover state styling. No hover/press states are defined in the Figma component.

---

## 12. State Transition Logic (Parent responsibility)

```
Enabled states:   "Active"  ←→  "Inactive"   (user can toggle)
Disabled states:  "Disabled Active"  |  "Disabled"   (no user interaction)

On user click/Space (when enabled):
  "Active"   → "Inactive"
  "Inactive" → "Active"
```

---

## 13. Token Registry — Fully Resolved

All values confirmed as named tokens. No raw values in this component.

| Token | Raw value | Status |
|---|---|---|
| `--bg/brand-primary` | `#876c47` | ✅ Confirmed |
| `--border/enable` | `#b3b3b3` | ✅ Confirmed |
| `--bg/disable` | `#f2f2f2` | ✅ Confirmed |
| `--bg/surface-white` | `#ffffff` | ✅ Confirmed |

---

## 14. Related Components

- **Item List** (`item-list.md`) — embeds Toggle as `right="Toggle"` sub-element; provides the accessible label
- **CheckBox** (`checkbox.md`) — binary toggle alternative; semantically different (multi-select vs on/off)
- **RadioBox** (`radio-box.md`) — single-select option; uses `role="radio"` not `role="switch"`
