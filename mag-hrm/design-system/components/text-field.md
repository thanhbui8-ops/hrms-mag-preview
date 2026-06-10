# TextField (Text Input)

> Source: https://www.figma.com/design/wkBho71qHd1Rc9TQGsirvf/MAG---My-Masterise--Internal-?node-id=168-427
> Last synced: 2026-06-06

## Overview
The TextField is the standard single-line form input for the MAG internal app. It supports a label, required marker, placeholder, typed value, right-side icon (eye toggle), and an optional error message below. It has 8 distinct states covering the full lifecycle of user interaction and validation feedback.

**Use when:** collecting any single-line text input in a form — names, dates, phone numbers, passwords, etc.
**Do not use when:** multi-line text is needed (use a Textarea component). Do not use for selection/dropdown inputs.

---

## Anatomy

```
Title *                          ← label + required asterisk (always present)
┌────────────────────────────────┐
│  [value / placeholder]    [👁] │  ← field box (h-56px)
└────────────────────────────────┘
Error message                    ← only visible in Error states
```

Parts:
1. **Label row** — field name (SVN-Cera Regular 14px) + required asterisk `*` (same font, `--icon-error` red)
2. **Field box** — the interactive input area:
   - Left padding 24px, right padding 8px, vertical padding 8px
   - Border 1px, radius 8px — color changes per state
   - Text cursor (1px × 16px, brand color) — visible in Focus and Typing states
   - Placeholder or value text (SVN-Cera Bold 14px)
3. **Right icon** — `remove_red_eye` (eye icon), 24×24px within a 40×40px touch target — hidden in Disable state
4. **Error message** — Roboto Regular 12px in `--text-error` — only shown in Error states

---

## Variants & Properties

| Property | Values | Default |
|----------|--------|---------|
| state | Normal, Focus, Typing, Active, Error Normal, Error Typing, Error Active, Disable | Normal |

---

## States

Each state maps to a unique combination of border, background, text, and element visibility:

| State | Border | Background | Content shown | Icon | Error msg |
|-------|--------|------------|---------------|------|-----------|
| Normal | `--border-disable` | `--bg-surface-white` | Placeholder (grey) | ✓ | — |
| Focus | `--border-primary` | `--bg-surface-white` | Placeholder (grey) + cursor | ✓ | — |
| Typing | `--border-primary` | `--bg-surface-white` | Typed value + cursor | ✓ | — |
| Active | `--border-disable` | `--bg-surface-white` | Filled value (black) | ✓ | — |
| Disable | no border | `--bg-disable` | Filled value (grey) | ✗ | — |
| Error Normal | `--border-error` | `--bg-surface-white` | Placeholder (grey) | ✓ | ✓ |
| Error Typing | `--border-error` | `--bg-surface-white` | Typed value + cursor | ✓ | ✓ |
| Error Active | `--border-error` | `--bg-surface-white` | Filled value (black) | ✓ | ✓ |

### State transition flow
```
Normal → [user taps] → Focus → [user types] → Typing → [user leaves] → Active
Active → [validation fails] → Error Active
Normal → [form submit without input] → Error Normal
Typing → [invalid value] → Error Typing
Any → [field programmatically disabled] → Disable
```

### Text cursor
Visible in **Focus** and **Typing** states only:
- Width: 1px
- Height: 16px
- Color: `#876C47` (brand color — hardcoded, no CSS variable in Figma)

---

## Design Tokens Used

### New tokens introduced by this component

| Token | Value | Source file |
|-------|-------|-------------|
| `--border-disable` | #E5E5E5 | colors.json ⚠️ add if missing |
| `--border-primary` | #876C47 | colors.json ⚠️ add if missing |
| `--border-error` | #E60A32 | colors.json ⚠️ add if missing |
| `--text-placeholder` | #B3B3B3 | colors.json ⚠️ add if missing |
| `--text-error` | #E60A32 | colors.json ⚠️ add if missing |

### Shared tokens (from previous components)

| Token | Value | Source file |
|-------|-------|-------------|
| `--bg-surface-white` | #FFFFFF | colors.json |
| `--bg-disable` | #F2F2F2 | colors.json |
| `--text-primary` | #000000 | colors.json |
| `--text-disable` | #B3B3B3 | colors.json |
| `--icon-error` | #E60A32 | colors.json |
| `--radius-xs` | 8px | effects.json |

### Spacing

| Role | Token | Value | Source file |
|------|-------|-------|-------------|
| Label ↔ field gap | `--spacing-xs` | 8px | spacing.json |
| Field left padding | `--spacing-xl` | 24px | spacing.json ⚠️ verify |
| Field right padding | `--spacing-xs` | 8px | spacing.json |
| Field vertical padding | `--spacing-xs` | 8px | spacing.json |
| Gap between icon and text | `--spacing-sm` | 12px | spacing.json |

---

## Typography

| Role | Font | Size | Weight | Line-height | Color token |
|------|------|------|--------|-------------|-------------|
| Label | SVN-Cera Regular | 14px | 400 | 20px | `--text-primary` |
| Required asterisk | SVN-Cera Regular | 14px | 400 | 20px | `--icon-error` |
| Placeholder (Normal, Error, Active states) | SVN-Cera **Bold** | 14px | 700 | 20px | `--text-placeholder` |
| Placeholder (Focus state only) | **Neurial Grotesk Medium** | 14px | 500 | 21px | `--text-placeholder` |
| Typed / filled value | SVN-Cera Bold | 14px | 700 | 20px | `--text-primary` |
| Disabled value | SVN-Cera Bold | 14px | 700 | 20px | `--text-disable` |
| Error message | **Roboto Regular** | 12px | 400 | 18px | `--text-error` |

> ⚠️ **3 fonts are used in this component:**
> - **SVN-Cera** (Regular + Bold) — labels, values, placeholder in most states
> - **Neurial Grotesk Medium** — placeholder in Focus state only (design inconsistency — follow Figma as-is)
> - **Roboto Regular** — error message only
>
> Ensure all 3 fonts are loaded in the project.

---

## Dimensions

| Property | Value |
|----------|-------|
| Component width | 343px in Figma (full-width in production: `width: 100%`) |
| Field height | 56px |
| Label height | 20px (line-height) |
| Gap (label → field) | 8px |
| Error message height | 18px (line-height) |
| Eye icon touch target | 40×40px |
| Eye icon visual size | 24×24px |
| Border width | 1px |
| Border radius | `--radius-xs` = 8px |
| Text cursor height | 16px |
| Text cursor width | 1px |

---

## Code (HTML/CSS)

The eye icon is a password-visibility toggle — it switches `input[type]` between `"password"` and `"text"`. In Figma the icon is `remove_red_eye` for both states; in production typically use a second icon for "eye-off".

State is driven by CSS classes on the root element, not inline styles.

```html
<!-- Normal state -->
<div class="text-field text-field--normal">
  <label class="text-field__label" for="field-1">
    Title<span class="text-field__required" aria-hidden="true">*</span>
    <span class="sr-only">(required)</span>
  </label>
  <div class="text-field__wrap">
    <input
      class="text-field__input"
      id="field-1"
      type="text"
      placeholder="Nhập giá trị"
      required
      aria-required="true"
    />
    <button class="text-field__eye" type="button" aria-label="Show value" tabindex="-1">
      <!-- remove_red_eye SVG 24×24 -->
    </button>
  </div>
</div>

<!-- Error Active state -->
<div class="text-field text-field--error">
  <label class="text-field__label" for="field-2">
    Title<span class="text-field__required" aria-hidden="true">*</span>
    <span class="sr-only">(required)</span>
  </label>
  <div class="text-field__wrap">
    <input
      class="text-field__input"
      id="field-2"
      type="text"
      value="Nguyen Anh Tu"
      required
      aria-required="true"
      aria-invalid="true"
      aria-describedby="field-2-error"
    />
    <button class="text-field__eye" type="button" aria-label="Show value" tabindex="-1">
      <!-- remove_red_eye SVG 24×24 -->
    </button>
  </div>
  <p class="text-field__error" id="field-2-error" role="alert">Error message</p>
</div>

<!-- Disable state -->
<div class="text-field text-field--disable">
  <label class="text-field__label" for="field-3">
    Title<span class="text-field__required" aria-hidden="true">*</span>
  </label>
  <div class="text-field__wrap">
    <input
      class="text-field__input"
      id="field-3"
      type="text"
      value="Nguyen Anh Tu"
      disabled
      aria-disabled="true"
    />
    <!-- No eye icon in Disable state -->
  </div>
</div>
```

```css
/* === Root wrapper === */
.text-field {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-xs);
  width: 100%; /* 343px in Figma → fluid in production */
}

/* === Label === */
.text-field__label {
  display: flex;
  gap: 0;
  align-items: center;
  font-family: 'SVN-Cera', sans-serif;
  font-weight: 400;
  font-size: 14px;
  line-height: 20px;
  color: var(--text-primary);
  white-space: nowrap;
}
.text-field__required {
  color: var(--icon-error);
}
/* Screen-reader only helper */
.sr-only {
  position: absolute; width: 1px; height: 1px;
  padding: 0; margin: -1px; overflow: hidden;
  clip: rect(0,0,0,0); white-space: nowrap; border: 0;
}

/* === Field wrapper === */
.text-field__wrap {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: var(--spacing-sm);
  height: 56px;
  padding: var(--spacing-xs) var(--spacing-xs) var(--spacing-xs) var(--spacing-xl);
  border-radius: var(--radius-xs);
  background: var(--bg-surface-white);
  border: 1px solid var(--border-disable);
  width: 100%;
  box-sizing: border-box;
}

/* === Input === */
.text-field__input {
  flex: 1 0 0;
  min-width: 0;
  font-family: 'SVN-Cera', sans-serif;
  font-weight: 700;
  font-size: 14px;
  line-height: 20px;
  color: var(--text-primary);
  background: transparent;
  border: none;
  outline: none;
  caret-color: #876c47; /* cursor color — no token yet, flag if needed */
}
.text-field__input::placeholder {
  color: var(--text-placeholder);
  font-family: 'SVN-Cera', sans-serif;
  font-weight: 700;
}
/* Focus state: placeholder switches to Neurial Grotesk per Figma */
.text-field__input:focus::placeholder {
  font-family: 'Neurial Grotesk', sans-serif;
  font-weight: 500;
  line-height: 21px;
}

/* === Eye icon button === */
.text-field__eye {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  flex-shrink: 0;
  background: transparent;
  border: none;
  cursor: pointer;
  padding: 0;
}
.text-field__eye svg {
  width: 24px;
  height: 24px;
}

/* === Error message === */
.text-field__error {
  font-family: 'Roboto', sans-serif;
  font-weight: 400;
  font-size: 12px;
  line-height: 18px;
  color: var(--text-error);
}

/* ======================== */
/* State modifier classes   */
/* ======================== */

/* Focus / Typing — brand border */
.text-field__wrap:focus-within,
.text-field--typing .text-field__wrap {
  border-color: var(--border-primary);
}

/* Error states — red border */
.text-field--error .text-field__wrap {
  border-color: var(--border-error);
}

/* Disable — grey background, no border */
.text-field--disable .text-field__wrap {
  background: var(--bg-disable);
  border-color: transparent;
}
.text-field--disable .text-field__input {
  color: var(--text-disable);
}
.text-field--disable .text-field__input::placeholder {
  color: var(--text-disable);
}
```

---

## Accessibility

- **Element:** always use a native `<input>` — never `<div contenteditable>`.
- **Label association:** `<label for="...">` must match the `<input id="...">`.
- **Required:** set `required` and `aria-required="true"`. The visible `*` is `aria-hidden="true"` — use a `<span class="sr-only">(required)</span>` for screen readers instead.
- **Error state:** set `aria-invalid="true"` on the `<input>` and `aria-describedby="error-id"` pointing to the error message `<p>`. Add `role="alert"` on the error paragraph so it's announced immediately when it appears.
- **Disable:** set the `disabled` HTML attribute (not just a CSS class). Screen readers will announce the field as unavailable.
- **Eye icon:** the button gets `aria-label="Show value"` / `"Hide value"` (toggle). Set `tabindex="-1"` if the field already provides keyboard-accessible value reveal (optional — follow product accessibility guidelines).
- **Contrast:**
  - `--text-primary` (black) on `--bg-surface-white` (white) — passes easily.
  - `--text-placeholder` (#B3B3B3) on white — ⚠️ #B3B3B3 does **not** meet 4.5:1 for normal text. Consider using a darker placeholder or ensuring sufficient context.
  - `--text-error` (#E60A32) on white — verify ≥ 4.5:1.
  - `--text-disable` (#B3B3B3) on `--bg-disable` (#F2F2F2) — exempt from contrast under WCAG 1.4.3 for disabled controls.

---

## Usage Guidelines

**Do**
- Apply state classes in response to actual user interaction and validation — not just visually.
- Always show the label; never rely on placeholder as a substitute for a label.
- Show the error message text immediately after validation fails — do not wait for form submission.
- Use `aria-describedby` to link the error message to the input.
- Keep the eye icon on all non-Disable states to allow value inspection.

**Don't**
- Do NOT show the eye icon in Disable state — it is hidden per Figma.
- Do NOT use the error border without also showing an error message below.
- Do NOT hardcode `width: 343px` — use `width: 100%` and let the container constrain it.
- Do NOT use placeholder text as the only label — it disappears when the user types.
- Do NOT use this for multi-line text — use a `<textarea>` component instead.

---

## AI Constraints — Do NOT

- Do NOT use raw hex values — reference only the CSS variables listed above.
- Do NOT use `font-family: 'SVN-Cera'` for the error message — it uses **Roboto Regular**.
- Do NOT use `font-family: 'SVN-Cera'` for placeholder in **Focus state** — it uses **Neurial Grotesk Medium** per Figma.
- Do NOT apply `--border-error` without also rendering the `.text-field__error` paragraph below.
- Do NOT show the eye icon button (`.text-field__eye`) in Disable state.
- Do NOT use `position: fixed` — this component is inline in the document flow.
- Do NOT omit `aria-invalid="true"` and `aria-describedby` in Error states.
- Do NOT set `border-color: transparent` in Normal/Focus/Typing states — those use `--border-disable` or `--border-primary`.
- If `--border-disable`, `--border-primary`, `--border-error`, `--text-placeholder`, or `--text-error` is missing from `colors.json`, STOP and report rather than hardcoding.
