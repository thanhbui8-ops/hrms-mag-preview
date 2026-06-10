# ButtonBarSticky (Sticky Bottom Action Bar)

> Source: https://www.figma.com/design/wkBho71qHd1Rc9TQGsirvf/MAG---My-Masterise--Internal-?node-id=314-13533
> Last synced: 2026-06-06
> **Location:** `design-system/patterns/` — this is a layout pattern, not a standalone component. It composes the Button component (`components/button.md`) and enforces screen-level rules about navigation visibility.

## Overview
The ButtonBarSticky is a fixed bottom action bar that holds 1 or 2 call-to-action buttons, pinned above the iOS home indicator at the bottom of every form, detail, or confirmation screen. It floats over page content via a white background and a top divider line. It is always `position: fixed; bottom: 0` — never inline in the document flow.

**This pattern is mutually exclusive with Menu Navigation (`components/menu-navigation.md`):**
- Screens that show ButtonBarSticky **must hide** Menu Navigation.
- Screens that show Menu Navigation **must not** show ButtonBarSticky.
- Never render both on the same screen simultaneously.

**Use when:** a screen requires a primary action (Submit, Confirm, Send) that must always remain accessible regardless of scroll position.
**Do not use when:** the action is not page-level (e.g. a button inside a card or list row — use `button.md` directly). Do not use more than 2 buttons. Do not use on root/tab screens that show Menu Navigation.

---

## Anatomy

```
─────────────────────────────────────  ← 1px divider (--bg-divider-grey)
  [ Button ]  or  [ Btn ][ Btn ]        ← button group (py-8px, px-16px, gap-12px)
        ──────                           ← iOS Home Indicator (mockup only)
```

Layers top to bottom:
1. **Top divider** — 1px horizontal line, full width, `--bg-divider-grey`
2. **Button group** — contains 1 or 2 Button components
3. **Home Indicator** — iOS mockup bar (white bg, 14px vertical padding, 134×5px black pill centered) — **do NOT implement in HTML**

---

## Variants & Properties

| Property | Values | Default |
|----------|--------|---------|
| style | One Button, Vertical, Horizontal | One Button |

### One Button
Single full-width Primary button.

```
┌────────────────────────────────────┐
│─────────────────────────────────── │ ← divider
│  px-16                   px-16     │
│  ┌──────────────────────────────┐  │ py-8
│  │       Primary Button         │  │
│  └──────────────────────────────┘  │
│          ────────                  │ ← iOS indicator
└────────────────────────────────────┘
```

### Vertical (2 buttons stacked)
Primary on top, Secondary below — both full width.

```
│─────────────────────────────────── │ ← divider
│  ┌──────────────────────────────┐  │
│  │       Primary Button         │  │ gap-12px
│  ├──────────────────────────────┤  │
│  │       Secondary Button       │  │
│  └──────────────────────────────┘  │
│          ────────                  │
```

### Horizontal (2 buttons side by side)
Secondary on left, Primary on right — equal width (flex: 1 each).

```
│─────────────────────────────────── │ ← divider
│  ┌────────────┐  ┌────────────┐   │
│  │ Secondary  │  │  Primary   │   │ gap-12px
│  └────────────┘  └────────────┘   │
│          ────────                  │
```

> **Button order rule:**
> - Horizontal: Secondary LEFT — Primary RIGHT
> - Vertical: Primary TOP — Secondary BOTTOM

---

## Design Tokens Used

| Role | Token | Value | Source file |
|------|-------|-------|-------------|
| Bar background | white | #FFFFFF | — (not tokenized) |
| Top divider | `--bg-divider-grey` | #E6E6E6 | colors.json |
| Primary button fill | `--bg-brand-primary` | #876C47 | colors.json |
| Secondary button fill | `--bg-brand-secondary` | #F3F0ED | colors.json |
| Primary button text | `--text-invert` | #FFFFFF | colors.json |
| Secondary button text | `--text-brand` | #876C47 | colors.json |
| Group horizontal padding | `--spacing-md` | 16px | spacing.json |
| Group vertical padding | `--spacing-xs` | 8px | spacing.json |
| Gap between buttons | `--spacing-sm` | 12px | spacing.json |
| Button internal padding | `--spacing-md` | 16px | spacing.json |
| Button border radius | `--radius-xs` | 8px | effects.json |

Token key: `bg/divider-grey` in JSON → CSS variable `--bg-divider-grey`.

---

## Typography

| Role | Font | Size | Weight | Line-height |
|------|------|------|--------|-------------|
| Button label | SVN-Cera Bold | 16px | 700 | 24px |

---

## States

The ButtonBarSticky itself has no interactive states — it is a layout container. The individual buttons inside follow the state rules in `components/button.md`.

| Button state | Refer to |
|---|---|
| Default, Hover, Active, Focus, Disable | `components/button.md` — Primary and Secondary Big variants |

---

## Dimensions

| Property | Value | Notes |
|----------|-------|-------|
| Width | 100% | Always full screen width |
| Button group height | ~56px | py-8px + button height (40px) = 56px |
| Home indicator area | 33px | 14px top + 5px pill + 14px bottom padding |
| Total component height | ~89px | divider(1px) + group(56px) + indicator(33px) |
| Button height | 56px Big | padding 16px × 2 + text 24px |
| Divider height | 1px | top of component |

---

## Code (HTML/CSS)

The Home Indicator (black pill) is **NOT implemented in HTML**. Use `env(safe-area-inset-bottom)` for the bottom padding on the bar itself to ensure nothing is hidden behind the device gesture area.

Page content must have `padding-bottom` equal to the bar's visible height so content is not obscured when scrolled to the bottom.

The page template must also **hide** `.tab-bar` (Menu Navigation) whenever this pattern is present — see Screen Template section below.

```html
<!-- One Button -->
<div class="btn-bar btn-bar--one">
  <div class="btn-bar__divider"></div>
  <div class="btn-bar__group">
    <button class="btn btn--primary btn--big">Send Request</button>
  </div>
</div>

<!-- Vertical (2 buttons stacked) -->
<div class="btn-bar btn-bar--vertical">
  <div class="btn-bar__divider"></div>
  <div class="btn-bar__group btn-bar__group--vertical">
    <button class="btn btn--primary btn--big">Confirm</button>
    <button class="btn btn--secondary btn--big">Cancel</button>
  </div>
</div>

<!-- Horizontal (2 buttons side by side) -->
<div class="btn-bar btn-bar--horizontal">
  <div class="btn-bar__divider"></div>
  <div class="btn-bar__group btn-bar__group--horizontal">
    <button class="btn btn--secondary btn--big">Cancel</button>
    <button class="btn btn--primary btn--big">Confirm</button>
  </div>
</div>
```

```css
/* === ButtonBarSticky container === */
.btn-bar {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  width: 100%;
  background: #ffffff;
  z-index: 300; /* above tab bar (z-index: 200) and content */

  display: flex;
  flex-direction: column;
  align-items: center;

  /* push above device gesture zone */
  padding-bottom: env(safe-area-inset-bottom);
}

/* === Top divider === */
.btn-bar__divider {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 1px;
  background: var(--bg-divider-grey);
}

/* === Button group === */
.btn-bar__group {
  display: flex;
  gap: var(--spacing-sm);
  padding: var(--spacing-xs) var(--spacing-md);
  width: 100%;
}

/* Vertical: stack column, buttons full width */
.btn-bar__group--vertical {
  flex-direction: column;
}
.btn-bar__group--vertical .btn {
  width: 100%;
  flex-shrink: 0;
}

/* Horizontal: side by side, equal width */
.btn-bar__group--horizontal {
  flex-direction: row;
}
.btn-bar__group--horizontal .btn {
  flex: 1 0 0;
  min-width: 0;
}

/* One button: default group is column, single btn full width */
.btn-bar--one .btn-bar__group {
  flex-direction: column;
}
.btn-bar--one .btn {
  width: 100%;
}

/* === Page content offset === */
/*
  Add this to the page wrapper so content isn't
  hidden behind the sticky bar when scrolled to bottom.
  Adjust value to match actual bar height.
*/
.page-with-btn-bar {
  padding-bottom: calc(89px + env(safe-area-inset-bottom));
}
```

---

## Screen Template: Mutual Exclusivity with Menu Navigation

ButtonBarSticky and Menu Navigation **never appear on the same screen**. Use one of these two templates for every screen:

### Template A — Root screen (has Menu Navigation, no ButtonBarSticky)
```html
<body>
  <header class="nav-header">...</header>     <!-- header.md -->
  <main class="page page--with-tabnav">...</main>
  <nav class="tab-bar">...</nav>              <!-- menu-navigation.md -->
  <!-- NO .btn-bar here -->
</body>
```
```css
.page--with-tabnav {
  padding-bottom: calc(83px + env(safe-area-inset-bottom));
}
```

### Template B — Sub-screen (has ButtonBarSticky, no Menu Navigation)
```html
<body>
  <header class="nav-header">...</header>     <!-- header.md -->
  <main class="page page--with-btn-bar">...</main>
  <div class="btn-bar btn-bar--one">...</div> <!-- patterns/button-bar-sticky.md -->
  <!-- NO .tab-bar here -->
</body>
```
```css
.page--with-btn-bar {
  padding-bottom: calc(89px + env(safe-area-inset-bottom));
}
```

**Decision rule:**
- Does the screen have a back-navigation Header? → **Template B** (sub-screen with ButtonBarSticky, hide Menu Navigation)
- Is the screen a root tab screen? → **Template A** (Menu Navigation, no ButtonBarSticky)

---

## z-index Layering

| Component | z-index |
|-----------|---------|
| Page content | default (0) |
| Menu Navigation (tab bar) | 200 |
| **ButtonBarSticky** | **300** |
| Modals / overlays | 400+ |

ButtonBarSticky (z-index 300) sits above Menu Navigation (z-index 200). However, they must **never coexist** on the same screen — one or the other, not both.

---

## Accessibility

- **Landmark:** wrap in `<footer>` or add `role="region" aria-label="Page actions"` so screen readers can navigate to it.
- **Button semantics:** use native `<button>` elements — never `<div>`. Follow all rules in `components/button.md`.
- **Focus order:** the bar's buttons must appear at a logical point in the tab order. Since the bar is `position: fixed`, ensure DOM order places them after the page's main content.
- **Screen reader announcement:** when the bar's content changes dynamically (e.g. switching from 1 to 2 buttons), use `aria-live="polite"`.

---

## Usage Guidelines

**Do**
- Always use `position: fixed; bottom: 0` — never let it scroll with content.
- Match button labels to the primary action of the screen ("Submit", "Confirm", "Approve").
- In Horizontal layout: always place Secondary on the LEFT and Primary on the RIGHT.
- In Vertical layout: always place Primary on TOP and Secondary on BOTTOM.
- Add `padding-bottom` to page content equal to the bar's height to prevent overlap.
- **Always hide Menu Navigation on screens that use this pattern.**

**Don't**
- Do NOT render ButtonBarSticky and Menu Navigation on the same screen — they are mutually exclusive.
- Do NOT place more than 2 buttons in the bar.
- Do NOT use Small or Extra-small button sizes inside the bar — Big only.
- Do NOT use the Horizontal layout with long labels — buttons will be too narrow.
- Do NOT position the bar with `position: absolute` — it must be `fixed`.
- Do NOT implement the iOS Home Indicator pill in HTML.

---

## AI Constraints — Do NOT

- Do NOT use raw hex values — use `--bg-brand-primary`, `--bg-brand-secondary`, `--text-invert`, `--text-brand`, `--bg-divider-grey` only.
- Do NOT use `--color-divider` — the correct token is `--bg-divider-grey` (key: `bg/divider-grey` in colors.json).
- Do NOT use `position: absolute` or `position: sticky` — always `position: fixed; bottom: 0`.
- Do NOT place Secondary button on the right in Horizontal layout — Secondary is always LEFT, Primary is always RIGHT.
- Do NOT place Secondary button on top in Vertical layout — Primary is always TOP, Secondary is BOTTOM.
- Do NOT add more than 2 buttons.
- Do NOT use any button `height` other than Big (padding: `var(--spacing-md)` = 16px).
- Do NOT implement the Home Indicator (black pill) in HTML — production uses `env(safe-area-inset-bottom)`.
- Do NOT omit `padding-bottom` on the page content wrapper — content will be hidden behind the bar.
- **Do NOT render this pattern alongside `.tab-bar` (Menu Navigation) on the same screen — they are mutually exclusive. If a screen uses ButtonBarSticky, remove Menu Navigation entirely from the DOM.**
- If `--bg-divider-grey` is missing from `colors.json`, STOP and report before building.
