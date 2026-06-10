# Button

> Source: https://www.figma.com/design/wkBho71qHd1Rc9TQGsirvf/MAG---My-Masterise--Internal-?node-id=4-1450
> Last synced: 2026-06-06

## Overview
The Button component is the primary action trigger across the MAG internal product. It comes in multiple visual types (Primary, Secondary, Ghost, Green, Red, Disable, Text link) and two physical sizes (Big, Small) plus an inline-only size (Extra small for Text links). Every button carries a label; icons are optional and can appear on either side.

**Use when:** the user needs to trigger an action — form submission, approval, rejection, navigation, expanding content.
**Do not use when:** the target is a navigation link between pages without side effects — use a plain `<a>` instead. Do not use Ghost or Text link as a primary CTA when a filled button is available on the same screen.

---

## Anatomy

- **Container** — the outer clickable surface (block or inline depending on height)
- **Leading icon** (optional) — 24×24px SVG, left of label
- **Label** — required text, SVN-Cera Bold
- **Trailing icon** (optional) — 24×24px SVG, right of label

Icon and label are wrapped in a `Content` group with `gap: var(--spacing-xs)` between them.

---

## Variants & Properties

| Property | Values | Default | Notes |
|----------|--------|---------|-------|
| type | Primary, Secondary, Green, Red, Ghost, Disable, Text link, Text link Green, Text link Red, Text link Disable | Primary | Determines fill color and text color |
| height | Big, Small, Extra small | Big | Extra small is only valid with Text link types |
| iconLeft | true, false | false | |
| iconRight | true, false | false | iconLeft and iconRight are mutually exclusive — do not set both true |

**Type → visual category mapping:**

| Type | Fill | Text color | Use case |
|------|------|------------|----------|
| Primary | `--bg-brand-primary` | `--text-invert` | Main CTA |
| Secondary | `--bg-brand-secondary` | `--text-brand` | Secondary action |
| Green | `--bg-success-primary` ⚠️ | `--text-invert` | Approve / confirm positive |
| Red (Big) | `--bg-error-primary` | `--text-invert` | Reject / destructive (prominent) |
| Red (Small) | `--bg-error-secondary` | `--text-error` | Reject (soft, less prominent) |
| Green (Small) | `--bg-success-secondary` | `--text-success` | Approve (soft) |
| Ghost | transparent | `--text-brand` | Tertiary action, "View more" |
| Disable | `--bg-disable` | `--text-disable` | Non-interactive state |
| Text link | transparent | `--text-brand` | Inline, Extra small only |
| Text link Green | transparent | `--text-success` | Inline, Extra small only |
| Text link Red | transparent | `--text-error` | Inline, Extra small only |
| Text link Disable | transparent | `--text-disable` | Inline, Extra small only |

---

## States

> ⚠️ Figma only explicitly defines the **Disable** state as a separate `type` value. Hover, active, and focus states are **not defined in Figma** and must be designed separately. The values below are implementation recommendations pending design confirmation.

| State | Visual change | Tokens involved |
|-------|---------------|-----------------|
| Default | base fill and text per type table above | see Tokens section |
| Hover | darken fill by ~8% | needs `--bg-brand-primary-hover`, `--bg-error-primary-hover`, etc. ⚠️ MISSING |
| Active / Pressed | darken fill by ~15% | needs `--bg-brand-primary-active` etc. ⚠️ MISSING |
| Focus (focus-visible) | 2px focus ring outside container | needs `--color-focus-ring` ⚠️ MISSING |
| Disable | fill `--bg-disable`, text `--text-disable`, `pointer-events: none`, `cursor: not-allowed` | `--bg-disable`, `--text-disable` |

Use the `Disable` type (not a CSS `:disabled` attribute alone) to render the disabled visual. Always also set the HTML `disabled` attribute so native semantics are correct.

---

## Design Tokens Used

### Spacing

| Role | Token | Value | Source file |
|------|-------|-------|-------------|
| Padding Big (all sides) | `--spacing-md` | 16px | spacing.json |
| Padding Small (vertical) | `--spacing-sm` | 12px | spacing.json |
| Padding Small (horizontal) | `--spacing-md` | 16px | spacing.json |
| Padding Extra small (vertical) | `--spacing-2xs` | 4px | spacing.json |
| Padding Extra small (horizontal) | `--spacing-none` | 0px | spacing.json |
| Icon ↔ Label gap | `--spacing-xs` | 8px | spacing.json |

### Colors

| Role | Token | Value | Source file |
|------|-------|-------|-------------|
| Primary fill | `--bg-brand-primary` | #876C47 | colors.json |
| Secondary fill | `--bg-brand-secondary` | #F3F0ED | colors.json |
| Disable fill | `--bg-disable` | #F2F2F2 | colors.json |
| Error fill (prominent) | `--bg-error-primary` | #E60A32 | colors.json |
| Error fill (soft) | `--bg-error-secondary` | #FCE7EB | colors.json |
| Success fill (soft) | `--bg-success-secondary` | #E5F8EB | colors.json |
| Inverted text (on filled) | `--text-invert` | #FFFFFF | colors.json |
| Brand text | `--text-brand` | #876C47 | colors.json |
| Disable text | `--text-disable` | #B3B3B3 | colors.json |
| Error text | `--text-error` | #E60A32 | colors.json |
| Success text | `--text-success` | #00BC3C | colors.json |

### Border radius

| Role | Token | Value | Source file |
|------|-------|-------|-------------|
| Primary / Secondary | `--radius-xs` | 8px | effects.json |
| Green / Red / Ghost / Disable | `--radius-sm` | 5px | effects.json |

### Typography

| Role | Token / Value | Source file |
|------|---------------|-------------|
| Label Big + Small | SVN-Cera Bold, 16px / line-height 24px | typography.json |
| Label Extra small | SVN-Cera Bold, 14px / line-height 20px | typography.json |

> ⚠️ **Missing tokens — must be created before building:**
> 1. `--bg-success-primary` (= `#00BC3C`) — Green Big variant fill is hardcoded in Figma, no token exists yet
> 2. `--radius-sm` (= `5px`) — Green/Red/Ghost/Disable use a hardcoded 5px radius, not yet tokenized
> 3. Hover/Active/Focus tokens — not defined in Figma (see States section)

---

## Code (HTML/CSS)

The button renders as a native `<button>` element. Use BEM-style modifier classes to express type and height. Width is fluid (100% of container) by default; Big variants in Figma are shown at 343px but should stretch to fill their layout slot.

```html
<!-- Primary Big -->
<button class="btn btn--primary btn--big">Send Request</button>

<!-- Primary Big with leading icon -->
<button class="btn btn--primary btn--big btn--icon-left">
  <span class="btn__icon" aria-hidden="true"><!-- SVG --></span>
  <span class="btn__label">Send Request</span>
</button>

<!-- Secondary Small -->
<button class="btn btn--secondary btn--small">Send Request</button>

<!-- Green Small with trailing icon -->
<button class="btn btn--green btn--small btn--icon-right">
  <span class="btn__label">Approve</span>
  <span class="btn__icon" aria-hidden="true"><!-- SVG --></span>
</button>

<!-- Text link Extra small -->
<button class="btn btn--text-link btn--xs">Send Request</button>

<!-- Disabled -->
<button class="btn btn--primary btn--big" disabled aria-disabled="true">Send Request</button>
```

```css
/* === Base === */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: var(--spacing-xs);
  font-family: 'SVN-Cera', sans-serif;
  font-weight: 700;
  font-size: 16px;
  line-height: 24px;
  border: none;
  cursor: pointer;
  text-align: center;
  white-space: nowrap;
  width: 100%;
}
.btn__icon {
  width: 24px;
  height: 24px;
  flex-shrink: 0;
}

/* === Sizes === */
.btn--big  { padding: var(--spacing-md); border-radius: var(--radius-xs); }
.btn--small { padding: var(--spacing-sm) var(--spacing-md); border-radius: var(--radius-xs); }
.btn--xs   {
  display: inline-flex;
  width: auto;
  padding: var(--spacing-2xs) var(--spacing-none);
  font-size: 14px;
  line-height: 20px;
}

/* === Types === */
.btn--primary   { background: var(--bg-brand-primary);  color: var(--text-invert); }
.btn--secondary { background: var(--bg-brand-secondary); color: var(--text-brand); }
.btn--green     { background: var(--bg-success-primary); color: var(--text-invert); border-radius: 5px; /* use --radius-sm once token exists */ }
.btn--red       { background: var(--bg-error-primary);   color: var(--text-invert); border-radius: 5px; }
.btn--ghost     { background: transparent; color: var(--text-brand); border-radius: 5px; }
.btn--text-link { background: transparent; color: var(--text-brand); }
.btn--text-link-green { background: transparent; color: var(--text-success); }
.btn--text-link-red   { background: transparent; color: var(--text-error); }

/* Red Small (soft) — different from Red Big */
.btn--red.btn--small {
  background: var(--bg-error-secondary);
  color: var(--text-error);
}
/* Green Small (soft) */
.btn--green.btn--small {
  background: var(--bg-success-secondary);
  color: var(--text-success);
}

/* === Disabled === */
.btn[disabled],
.btn--disable {
  background: var(--bg-disable);
  color: var(--text-disable);
  cursor: not-allowed;
  pointer-events: none;
}
.btn--text-link.btn--disable,
.btn--text-link[disabled] {
  background: transparent;
  color: var(--text-disable);
}

/* === Hover / Active / Focus — implement once tokens are confirmed === */
/* .btn--primary:hover { background: var(--bg-brand-primary-hover); } */
/* .btn--primary:active { background: var(--bg-brand-primary-active); } */
/* .btn:focus-visible { outline: 2px solid var(--color-focus-ring); outline-offset: 2px; } */
```

---

## Accessibility

- **Element:** always use a native `<button>` — never `<div>` or `<span>`.
- **Keyboard:** Enter and Space activate. Tab includes in focus order unless `disabled`.
- **ARIA:**
  - Set `disabled` attribute (not just the visual class) on non-interactive variants so screen readers announce "dimmed/unavailable".
  - Set `aria-disabled="true"` alongside `disabled` for maximum compatibility.
  - Icons are decorative — wrap in `<span aria-hidden="true">`.
  - If the label is icon-only, add `aria-label` to the `<button>`.
- **Contrast requirements:**
  - `--text-invert` on `--bg-brand-primary` (white on #876C47) — verify ≥ 4.5:1
  - `--text-invert` on `--bg-error-primary` (white on #E60A32) — verify ≥ 4.5:1
  - `--text-invert` on `--bg-success-primary` (white on #00BC3C) — verify ≥ 3:1 (large text) or 4.5:1 (normal)
  - `--text-brand` on `--bg-brand-secondary` (#876C47 on #F3F0ED) — verify ≥ 4.5:1
  - `--text-disable` on `--bg-disable` — exempt from contrast for disabled elements per WCAG 1.4.3

---

## Usage Guidelines

**Do**
- Use one Primary button per screen section as the dominant CTA.
- Use Green and Red variants specifically for approval/rejection flows (e.g. admin review panels).
- Use Ghost or Text link for tertiary actions to reduce visual weight.
- Keep label text short and verb-first: "Send Request", "Approve", "View More".
- Use Small height when two buttons appear side-by-side (e.g. Approve + Reject pair in a list row).

**Don't**
- Place two Primary buttons side-by-side — differentiate with Secondary.
- Use Text link Extra small as a standalone CTA in a form; use Small or Big.
- Use Green or Red just for color — reserve them strictly for success/error semantics.
- Mix iconLeft and iconRight on the same button instance.
- Apply Big height inside tight containers like table rows or list cells — use Small.

---

## AI Constraints — Do NOT

- Do NOT use raw hex values (e.g. `#876C47`, `#E60A32`) anywhere in CSS or HTML. Reference only the CSS variables listed in the Tokens section above.
- Do NOT hardcode `width: 343px` or `width: 168px` — buttons must be fluid or fit their grid slot.
- Do NOT use `--radius-xs` (8px) for Green, Red, Ghost, or Disable types — they use 5px (`--radius-sm` once defined, otherwise literal `5px` with a comment).
- Do NOT invent new color variants beyond the 10 types documented above.
- Do NOT set both `iconLeft` and `iconRight` to true simultaneously.
- Do NOT render a `<div>` or `<span>` as a button — always use native `<button>`.
- Do NOT skip the `disabled` HTML attribute on Disable-type buttons; the visual class alone is not enough.
- Do NOT use font weight below 700 for button labels — SVN-Cera Bold only.
- If a required token (`--bg-success-primary`, `--radius-sm`, hover/focus tokens) is not yet in the token files, STOP and report the missing token instead of hardcoding the value.
