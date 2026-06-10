# Component: Text View (Text Area)

**Figma node:** `168:594`  
**File:** MAG – My Masterise (Internal)  
**Figma URL:** https://www.figma.com/design/wkBho71qHd1Rc9TQGsirvf/MAG---My-Masterise--Internal-?node-id=168-594  
**Last extracted:** 2026-06-06

---

## 1. Purpose

A multi-line text input (textarea) component used to collect freeform user text. Includes a visible label above the input area and an inline error message below. It is **not** a single-line text field.

---

## 2. Anatomy

```
┌─ label ───────────────────────────────────┐
│  "Text area"  (Text Base/Regular, 14px)   │
└───────────────────────────────────────────┘
┌─ textarea container ──────────────────────┐  ← height: 122px, radius: var(--radius/xs)
│  [cursor] placeholder / typed text        │  ← padding: 16px top, 24px left/right
│                                           │
│                                           │
└───────────────────────────────────────────┘
[error message]  ← only in Error state
```

| Layer | Description |
|---|---|
| **Label** | Static text above the textarea. Always visible. |
| **Textarea container** | Rounded rectangle, 122 px tall. Background and border change per state. |
| **Placeholder text** | Shown when empty (Normal, Focus). Color `var(--text/placeholder)`. |
| **Cursor** | A 1 px vertical bar, `var(--border/primary)` color, height 16 px. Shown in Focus (before placeholder) and Typing (after last character). |
| **Content text** | The typed or filled value. Color `var(--text/primary)`. |
| **Error message** | Single line of body-sm text below the container. Only visible in `Error` state. |

---

## 3. Variants / States

The component exposes one property: **`state`**

| State | Value |
|---|---|
| Normal | `"Normal"` (default) |
| Focus | `"Focus"` |
| Typing | `"Typing"` |
| Active | `"Active"` |
| Error | `"Error"` |
| Disable | `"Disable"` |

---

## 4. Visual Spec — Per State

### Normal
- Container border: `1px solid var(--border/disable)`
- Container background: `var(--bg/surface-white)`
- Placeholder text: `"Your reason here"` — color `var(--text/placeholder)`
- Cursor: **hidden**
- Error message: **hidden**

### Focus
- Container border: `1px solid var(--border/primary)` ← **brand brown/gold**
- Container background: `var(--bg/surface-white)`
- Content area: cursor bar + placeholder side-by-side (`flex flex-row gap-[1px]`)
  - Cursor bar: `1px × 16px`, `var(--border/primary)`, shown **before** placeholder
  - Placeholder text: `"Your reason here"` — color `var(--text/placeholder)`
- Error message: **hidden**

### Typing
- Container border: `1px solid var(--border/primary)`
- Container background: `var(--bg/surface-white)`
- Content: typed text — color `var(--text/primary)`, `white-space: nowrap`
- Cursor bar: `1px × 16px`, `var(--border/primary)`, shown **after** the last character (absolute position)
- Placeholder: **hidden**
- Error message: **hidden**

### Active
- Container border: `1px solid var(--border/disable)`
- Container background: `var(--bg/surface-white)`
- Content: user text — color `var(--text/primary)`
- Cursor: **hidden**
- Placeholder: **hidden**
- Error message: **hidden**

### Error
- Container border: `1px solid var(--border/error)`
- Container background: `var(--bg/surface-white)`
- Content: user text — color `var(--text/primary)`
- Cursor: **hidden**
- Error message: **visible** — color `var(--text/error)`, font `Text SM/Regular` (12px)
- Placeholder: **hidden**

### Disable
- Container border: **none**
- Container background: `var(--bg/surface-disabled)`
- Content: user text — color `var(--text/disabled)`
- Cursor: **hidden**
- Placeholder: **hidden**
- Error message: **hidden**
- Entire component should be non-interactive (`pointer-events: none`, `cursor: not-allowed`)

---

## 5. Design Tokens

All tokens below are Figma variables confirmed on this node.

| Token name | Raw value | Usage |
|---|---|---|
| `--text/primary` | `#000000` | Content text (Active, Typing, Error states) |
| `--text/placeholder` | `#b3b3b3` | Placeholder text (Normal, Focus) |
| `--text/disabled` | `#b3b3b3` | Content text in Disable state |
| `--text/error` | `#e60a32` | Error message text |
| `--bg/surface-white` | `#ffffff` | Container background (all active states) |
| `--bg/surface-disabled` | `rgba(0,0,0,0.05)` | Container background (Disable state) |
| `--border/disable` | `#e5e5e5` | Container border (Normal, Active) |
| `--border/primary` | `#876c47` | Container border (Focus, Typing); cursor color |
| `--border/error` | `#e60a32` | Container border (Error) |
| `--radius/xs` | `8px` | Container border-radius |

### Typography

| Token name | Family | Weight | Size | Line height |
|---|---|---|---|---|
| `Text Base/Regular` | SVN-Cera | 400 | 14px | 20px |
| `Text SM/Regular` | SVN-Cera | 400 | 12px | 20px |

Label and content text use `Text Base/Regular`. Error message uses `Text SM/Regular`.

---

## 6. Spacing & Dimensions

| Property | Value |
|---|---|
| Component width | 343px (Figma fixed; in code: use `w-full` within a max-width container) |
| Textarea height | 122px |
| Gap (label → textarea) | 8px |
| Textarea padding-top | 16px |
| Textarea padding-left / right | 24px |
| Border radius | `var(--radius/xs)` = 8px |
| Cursor size | 1px × 16px |

---

## 7. HTML / CSS Reference Implementation

```html
<!-- Normal state -->
<div class="text-view">
  <label class="text-view__label">Text area</label>
  <div class="text-view__container text-view__container--normal">
    <span class="text-view__placeholder">Your reason here</span>
  </div>
</div>

<!-- Error state -->
<div class="text-view">
  <label class="text-view__label">Text area</label>
  <div class="text-view__container text-view__container--error">
    <span class="text-view__content">User typed text here</span>
  </div>
  <span class="text-view__error">Error message</span>
</div>

<!-- Disable state -->
<div class="text-view text-view--disabled">
  <label class="text-view__label">Text area</label>
  <div class="text-view__container text-view__container--disable">
    <span class="text-view__content text-view__content--disabled">User text</span>
  </div>
</div>
```

```css
.text-view {
  display: flex;
  flex-direction: column;
  gap: 8px;
  width: 343px;           /* or width: 100% inside a constrained layout */
}

/* Label */
.text-view__label {
  font-family: "SVN-Cera", sans-serif;
  font-weight: 400;
  font-size: 14px;
  line-height: 20px;
  color: var(--text/primary);
}

/* Textarea container */
.text-view__container {
  position: relative;
  height: 122px;
  border-radius: var(--radius/xs);
  padding: 16px 24px;
  box-sizing: border-box;
}

/* State: Normal / Active */
.text-view__container--normal,
.text-view__container--active {
  background: var(--bg/surface-white);
  border: 1px solid var(--border/disable);
}

/* State: Focus / Typing */
.text-view__container--focus,
.text-view__container--typing {
  background: var(--bg/surface-white);
  border: 1px solid var(--border/primary);
}

/* State: Error */
.text-view__container--error {
  background: var(--bg/surface-white);
  border: 1px solid var(--border/error);
}

/* State: Disable */
.text-view__container--disable {
  background: var(--bg/surface-disabled);
  border: none;
}

/* Placeholder */
.text-view__placeholder {
  font-family: "SVN-Cera", sans-serif;
  font-weight: 400;
  font-size: 14px;
  line-height: 20px;
  color: var(--text/placeholder);
}

/* Content / typed text */
.text-view__content {
  font-family: "SVN-Cera", sans-serif;
  font-weight: 400;
  font-size: 14px;
  line-height: 20px;
  color: var(--text/primary);
}

.text-view__content--disabled {
  color: var(--text/disabled);
}

/* Cursor (Focus & Typing states) */
.text-view__cursor {
  display: inline-block;
  width: 1px;
  height: 16px;
  background: var(--border/primary);
  flex-shrink: 0;
}

/* In Focus state: cursor + placeholder side-by-side */
.text-view__content-row {
  display: flex;
  flex-direction: row;
  align-items: center;
  gap: 1px;
}

/* Error message */
.text-view__error {
  font-family: "SVN-Cera", sans-serif;
  font-weight: 400;
  font-size: 12px;
  line-height: 20px;
  color: var(--text/error);
}

/* Disabled component */
.text-view--disabled {
  pointer-events: none;
  cursor: not-allowed;
}
```

---

## 8. Accessibility

| Requirement | Detail |
|---|---|
| Role | Native `<textarea>` element (preferred) or `role="textbox" aria-multiline="true"` |
| Label association | Use `<label for="...">` with matching `id` on the textarea, or `aria-labelledby` |
| Disabled | Set `disabled` attribute on `<textarea>` (not just CSS) |
| Error | Set `aria-invalid="true"` on textarea + `aria-describedby` pointing to the error message element |
| Focus ring | Do NOT remove the browser focus ring; the primary border change is a visual supplement, not a replacement |
| Contrast — placeholder | `var(--text/placeholder)` #b3b3b3 on `var(--bg/surface-white)` #ffffff → **2.33:1** — below WCAG AA for text; flag for design review |
| Contrast — content text | `var(--text/primary)` #000000 on `var(--bg/surface-white)` #ffffff → **21:1** — passes WCAG AAA |
| Contrast — error text | `var(--text/error)` #e60a32 on white → **4.58:1** — passes WCAG AA |

---

## 9. Keyboard Interactions

| Key | Behaviour |
|---|---|
| `Tab` | Focus moves into the textarea (Focus state) |
| Any printable key | Transitions to Typing state; cursor advances |
| `Shift + Tab` | Focus leaves the textarea; reverts to Active (if has value) or Normal |
| `Escape` | No special behaviour for this component; deferred to parent form |

---

## 10. AI Constraints — Do NOT

- **Do NOT** invent border colors. Only use the tokens listed in Section 5 for borders.
- **Do NOT** change the border-radius. It is fixed at `var(--radius/xs)` = 8px.
- **Do NOT** add a box-shadow or drop-shadow on any state. None exists in the Figma design.
- **Do NOT** display the cursor element in Normal, Active, Error, or Disable states.
- **Do NOT** display the error message in any state other than `Error`.
- **Do NOT** show the placeholder text in Active, Typing, or Error states.
- **Do NOT** change the textarea height (122px) or the label-to-textarea gap (8px).
- **Do NOT** use raw hex values or raw rgba values in code — reference CSS variables (`var(--border/primary)`, `var(--bg/surface-disabled)`, etc.) for all properties.
- **Do NOT** add icons, buttons, or additional elements inside the textarea container. The Figma design has none.
- **Do NOT** use a different font family. Only `SVN-Cera` is specified.
- **Do NOT** restructure the two-layer DOM (label + container). Preserve this hierarchy.

---

## 11. Token Registry — Fully Resolved

All values in this component are covered by named tokens. No raw values remain.

| Token | Raw value | Status |
|---|---|---|
| `--bg/surface-disabled` | `rgba(0,0,0,0.05)` | ✅ Confirmed |
| `--text/disabled` | `#b3b3b3` | ✅ Confirmed |

---

## 12. Related Components

- **Text Input (single-line)** — single-line variant of this pattern (not documented here)
- **Form Field wrapper** — may wrap this component to add required indicators, helper text
