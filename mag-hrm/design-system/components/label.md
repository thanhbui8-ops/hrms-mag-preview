# Label (Badge / Status Tag)

> Source: https://www.figma.com/design/wkBho71qHd1Rc9TQGsirvf/MAG---My-Masterise--Internal-?node-id=324-9295
> Last synced: 2026-06-06

## Overview
The Label is a compact, non-interactive status badge used to communicate a category, state, or semantic meaning inline with content (e.g. "Pending", "Approved", "Urgent"). It comes in 6 color families × 2 style weights = 12 visual variants. It has no click, hover, or focus behavior — it is purely a display element.

**Use when:** showing a status, category, or classification on a card, list row, or detail page.
**Do not use when:** a clickable filter chip or action button is needed — the Label has no interactive state.

---

## Anatomy

```
┌──────────────┐
│    Label     │  ← text only, no icon
└──────────────┘
  ↑          ↑
 px-8px    py-2px   radius: 8px
```

Parts:
- **Container** — rounded pill, color driven by variant
- **Label text** — SVN-Cera Bold 14px, centered, no wrapping

No icon. No trailing element. Width is content-driven (shrink-to-fit).

---

## Variants & Properties

| Property | Values | Default |
|----------|--------|---------|
| label | Orange, Blue, Green, Red, Grey, Ink | Ink |
| style | Heavy, Light | Heavy |

**Heavy** = solid/saturated background, white text — high visual weight, draws attention.
**Light** = pale tint background, colored text — subtle, blends into content.

---

## Full Color Matrix

### Heavy style — solid background, white text (`--text-invert`)

| label | Background token | Background value |
|-------|-----------------|-----------------|
| Ink | `--bg-bold` | #000000 |
| Orange | `--bg-warning-primary` | #FF821E |
| Blue | `--bg-info-primary` | #2169E8 |
| Green | `--bg-success-primary` | #00BC3C |
| Red | `--bg-error-primary` | #E60A32 |
| Grey | `--bg-overlay` | rgba(0,0,0,0.3) |

All Heavy variants: text color = `--text-invert` (#FFFFFF).

### Light style — tint background, semantic text color

| label | Background token | Background value | Text token | Text value |
|-------|-----------------|-----------------|------------|------------|
| Ink | `--bg-disable` | #F2F2F2 | `--text-primary` | #000000 |
| Grey | `--bg-disable` | #F2F2F2 | `--text-secondary` | #666666 |
| Orange | `--bg-warning-secondary` | #FFF3E8 | `--text-warning` | #FF821E |
| Blue | `--bg-info-secondary` | #EAF0FF | `--text-info` | #2169E8 |
| Green | `--bg-success-secondary` | #E5F8EB | `--text-success` | #00BC3C |
| Red | `--bg-error-secondary` | #FCE7EB | `--text-error` | #E60A32 |

---

## Design Tokens Used

### Background tokens

| Token | Value | Source file |
|-------|-------|-------------|
| `--bg-bold` | #000000 | colors.json |
| `--bg-overlay` | rgba(0,0,0,0.3) | colors.json |
| `--bg-warning-primary` | #FF821E | colors.json |
| `--bg-warning-secondary` | #FFF3E8 | colors.json |
| `--bg-info-primary` | #2169E8 | colors.json |
| `--bg-info-secondary` | #EAF0FF | colors.json |
| `--bg-error-primary` | #E60A32 | colors.json |
| `--bg-error-secondary` | #FCE7EB | colors.json |
| `--bg-success-primary` | #00BC3C | colors.json |
| `--bg-success-secondary` | #E5F8EB | colors.json |
| `--bg-disable` | #F2F2F2 | colors.json |

### Text tokens

| Token | Value | Source file |
|-------|-------|-------------|
| `--text-invert` | #FFFFFF | colors.json |
| `--text-primary` | #000000 | colors.json |
| `--text-secondary` | #666666 | colors.json |
| `--text-warning` | #FF821E | colors.json ⚠️ verify exists |
| `--text-info` | #2169E8 | colors.json ⚠️ verify exists |
| `--text-success` | #00BC3C | colors.json |
| `--text-error` | #E60A32 | colors.json |

> ⚠️ `--text-warning` and `--text-info` are introduced by this component — verify they exist in `colors.json`. If missing, add them before building.

### Spacing & Shape

| Role | Token | Value | Source file |
|------|-------|-------|-------------|
| Horizontal padding | `--spacing-xs` | 8px | spacing.json |
| Vertical padding | 2px (literal) | — | not tokenized |
| Border radius | 8px (literal) | — | verify `--radius-xs` in effects.json |

---

## Typography

| Role | Font | Size | Weight | Line-height |
|------|------|------|--------|-------------|
| Label text | SVN-Cera Bold | 14px | 700 | 20px |

---

## States

This component is **non-interactive** — no hover, active, focus, or disabled states are defined or needed.

| State | Behavior |
|-------|----------|
| Default | Renders based on `label` + `style` props |
| Hover | None — not clickable |
| Focus | None — not focusable |
| Disabled | N/A |

---

## Code (HTML/CSS)

Use `<span>` inline or `<div>` standalone. Never `<button>`.

```html
<span class="label label--ink label--heavy">Pending</span>
<span class="label label--green label--light">Approved</span>
<span class="label label--red label--heavy">Rejected</span>
<span class="label label--orange label--light">In Review</span>
<span class="label label--blue label--heavy">New</span>
<span class="label label--grey label--light">Archived</span>
```

```css
/* === Base === */
.label {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 2px var(--spacing-xs);
  border-radius: 8px;
  white-space: nowrap;
  font-family: 'SVN-Cera', sans-serif;
  font-weight: 700;
  font-size: 14px;
  line-height: 20px;
  text-align: center;
}

/* ===================== */
/* Heavy variants        */
/* ===================== */
.label--ink.label--heavy    { background: var(--bg-bold);             color: var(--text-invert); }
.label--orange.label--heavy { background: var(--bg-warning-primary);  color: var(--text-invert); }
.label--blue.label--heavy   { background: var(--bg-info-primary);     color: var(--text-invert); }
.label--green.label--heavy  { background: var(--bg-success-primary);  color: var(--text-invert); }
.label--red.label--heavy    { background: var(--bg-error-primary);    color: var(--text-invert); }
.label--grey.label--heavy   { background: var(--bg-overlay);          color: var(--text-invert); }

/* ===================== */
/* Light variants        */
/* ===================== */
.label--ink.label--light    { background: var(--bg-disable);            color: var(--text-primary);   }
.label--grey.label--light   { background: var(--bg-disable);            color: var(--text-secondary); }
.label--orange.label--light { background: var(--bg-warning-secondary);  color: var(--text-warning);   }
.label--blue.label--light   { background: var(--bg-info-secondary);     color: var(--text-info);      }
.label--green.label--light  { background: var(--bg-success-secondary);  color: var(--text-success);   }
.label--red.label--light    { background: var(--bg-error-secondary);    color: var(--text-error);     }
```

---

## Accessibility

- **Element:** use `<span>` inline or `<div>` standalone — never `<button>` or `<a>`.
- **Screen readers:** label text is the accessible name — keep it meaningful ("Approved", not "Label").
- **Dynamic status:** if the label changes at runtime, wrap in `<span role="status" aria-live="polite">`.
- **Contrast checks (Heavy variants):**
  - Orange Heavy (#FF821E) — white text may not meet 4.5:1; use Light variant for smaller contexts
  - Green Heavy (#00BC3C) — verify ≥ 3:1 for large text, 4.5:1 for normal
  - All others (Ink, Blue, Red) — expected to pass
- **Contrast checks (Light variants):** all `--text-*` on their paired `--bg-*-secondary` tints — verify each pair meets 4.5:1.

---

## Usage Guidelines

**Do**
- Use consistent color semantics across the product:
  - Red = error / rejected / danger
  - Green = success / approved
  - Orange = warning / pending / in review
  - Blue = informational / new
  - Grey/Ink = neutral / archived / default
- Use Heavy for critical statuses that must stand out.
- Use Light for secondary or neutral classifications.
- Keep label text to 1–2 words maximum.

**Don't**
- Do NOT make the Label clickable or focusable.
- Do NOT use different colors for the same semantic meaning across screens.
- Do NOT stretch the Label to full width — it is content-sized only.
- Do NOT use Grey Heavy (`--bg-overlay`) over light backgrounds where transparency creates contrast issues.

---

## AI Constraints — Do NOT

- Do NOT use raw hex values — reference only the CSS tokens listed in the matrix above.
- Do NOT use `--icon-error` for Red Heavy background — the correct token is `--bg-error-primary`.
- Do NOT use `--bg-*` tokens as text color for Light variants — Light text uses `--text-warning`, `--text-info`, `--text-success`, `--text-error`, `--text-primary`, `--text-secondary`.
- Do NOT make this component interactive — no `<button>`, no `cursor: pointer`, no hover/active styles.
- Do NOT wrap text — `white-space: nowrap` always.
- Do NOT apply a fixed width — the component is content-sized.
- If `--text-warning` or `--text-info` is missing from `colors.json`, STOP and report before building.
