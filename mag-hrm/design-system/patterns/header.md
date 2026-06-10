# Header (Navigation Bar)

> Source: https://www.figma.com/design/wkBho71qHd1Rc9TQGsirvf/MAG---My-Masterise--Internal-?node-id=178-2916
> Last synced: 2026-06-06
> **Location:** `design-system/patterns/` — this is a navigation pattern, not a standalone component. It defines the top navigation structure for all sub-pages and always pairs with `patterns/button-bar-sticky.md` at the bottom.

## Overview
The Header is the top navigation bar for mobile screens. It provides a back-navigation action on the left, a page title in the center-left, and an optional contextual action on the right. It renders on top of the iOS status bar area, giving a total height of 88px (44px status bar + 44px navigation bar).

**Use when:** every screen that has a parent screen (sub-page). Always present on interior pages alongside `patterns/button-bar-sticky.md`.
**Do not use when:** the screen is a root/tab-level screen — those screens use `patterns/menu-navigation.md` instead (no back arrow).

---

## Anatomy

The component has two vertical layers:

**Layer 1 — Status Bar (top 44px):** Decorative iOS system status bar (time, signal, wifi, battery). This is a **mockup-only element** — do NOT implement it in production HTML. In production, the native iOS/mobile browser renders its own status bar over this area. The background color must extend behind it via the page background or `safe-area-inset`.

**Layer 2 — Navigation Bar (bottom 44px):**
- **Back icon** — `arrow_back_ios`, 24×24px, at far left
- **Page title** — text label, SVN-Cera Bold 18px, left of center, positioned 24px gap from back icon
- **Right action** (optional) — icon (24×24px) + short label, aligned to far right; only present when `actionRight = true`

```
┌─────────────────────────────────────────┐  ← 44px status bar (mockup only)
│  9:41                          ▓▓ ◈ ▬  │
├─────────────────────────────────────────┤  ← 44px nav bar
│  ‹  Leave                  + Plan your leave │
└─────────────────────────────────────────┘
   ↑                              ↑
  left 16px                    right 16px
```

---

## Variants & Properties

| Property | Values | Default | Notes |
|----------|--------|---------|-------|
| actionRight | true, false | false | Shows/hides the right-side icon + label action |

The right action slot is a generic action area — its icon and label text are passed as content, not fixed. In the Figma example it shows a `+` (add) icon with "Plan your leave".

---

## States

| State | Visual change | Tokens involved |
|-------|---------------|-----------------|
| Default | Brand background, white text and icons | `--bg-brand-primary`, `--text-invert` |
| Scroll / sticky | No visual change — header stays fixed at top, always opaque | same |
| Back icon tap | Navigation action — no visual state defined in Figma | ⚠️ Tap/press state not designed |
| Right action tap | Navigation/action — no visual state defined in Figma | ⚠️ Tap/press state not designed |

> ⚠️ Hover and press states for the back icon and right action are not defined in Figma.

---

## Design Tokens Used

| Role | Token | Value | Source file |
|------|-------|-------|-------------|
| Header background | `--bg-brand-primary` | #876C47 | colors.json |
| Back icon color | `--text-invert` | #FFFFFF | colors.json |
| Page title color | `--text-invert` | #FFFFFF | colors.json |
| Right action icon color | `--text-invert` | #FFFFFF | colors.json |
| Right action text color | `--text-invert` | #FFFFFF | colors.json |
| Left/right edge padding | `--spacing-md` | 16px | spacing.json |
| Icon ↔ title gap | `--spacing-xl` | 24px | spacing.json |
| Icon ↔ right label gap | `--spacing-2xs` | 4px | spacing.json |

> ⚠️ Press/tap state tokens for back icon and right action hit areas — not defined in Figma.

---

## Dimensions

| Property | Value | Notes |
|----------|-------|-------|
| Total height | 88px | 44px status bar + 44px nav bar |
| Nav bar height | 44px | The actual product component |
| Width | 100% | Fills the screen width (375px in Figma = iPhone base width) |
| Back icon size | 24×24px | |
| Right action icon size | 24×24px | |
| Right action tap target | 44px height | Full height of nav bar |
| Back button tap target | minimum 44×44px | Extend hit area beyond 24px icon |

---

## Code (HTML/CSS)

The Status Bar layer is **not implemented in HTML** — the mobile browser's native status bar renders on top. Only implement the Navigation Bar (44px). Use `padding-top: env(safe-area-inset-top)` on the page wrapper to push content below the device status bar.

```html
<!-- Without right action -->
<header class="nav-header">
  <div class="nav-header__left">
    <button class="nav-header__back" aria-label="Go back">
      <!-- SVG: arrow_back_ios, 24x24 -->
      <svg class="nav-header__icon" aria-hidden="true">...</svg>
    </button>
    <span class="nav-header__title">Leave</span>
  </div>
</header>

<!-- With right action -->
<header class="nav-header">
  <div class="nav-header__left">
    <button class="nav-header__back" aria-label="Go back">
      <svg class="nav-header__icon" aria-hidden="true">...</svg>
    </button>
    <span class="nav-header__title">Leave</span>
  </div>
  <button class="nav-header__action" aria-label="Plan your leave">
    <svg class="nav-header__icon" aria-hidden="true">...</svg>
    <span class="nav-header__action-label">Plan your leave</span>
  </button>
</header>
```

```css
.nav-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 44px;
  padding: 0 var(--spacing-md);
  background: var(--bg-brand-primary);
  position: sticky;
  top: 0;
  z-index: 100;
  /* Extend background behind iOS status bar */
  padding-top: env(safe-area-inset-top);
  height: calc(44px + env(safe-area-inset-top));
}

.nav-header__left {
  display: flex;
  align-items: center;
  gap: var(--spacing-xl);
}

.nav-header__back {
  display: flex;
  align-items: center;
  justify-content: center;
  /* Extend tap target to 44x44 */
  min-width: 44px;
  min-height: 44px;
  margin-left: calc(-1 * var(--spacing-md)); /* bleed into padding */
  background: transparent;
  border: none;
  cursor: pointer;
  color: var(--text-invert);
}

.nav-header__icon {
  width: 24px;
  height: 24px;
  flex-shrink: 0;
  color: var(--text-invert);
}

.nav-header__title {
  font-family: 'SVN-Cera', sans-serif;
  font-weight: 700;
  font-size: 18px;
  line-height: 24px;
  color: var(--text-invert);
  white-space: nowrap;
}

.nav-header__action {
  display: flex;
  align-items: center;
  gap: var(--spacing-2xs);
  min-height: 44px;
  background: transparent;
  border: none;
  cursor: pointer;
  color: var(--text-invert);
  margin-right: calc(-1 * var(--spacing-md)); /* bleed into padding */
  padding: 0 var(--spacing-md);
}

.nav-header__action-label {
  font-family: 'SVN-Cera', sans-serif;
  font-weight: 700;
  font-size: 14px;
  line-height: 20px;
  color: var(--text-invert);
  white-space: nowrap;
}

/* Press/tap state — implement once tokens are confirmed */
/* .nav-header__back:active,
   .nav-header__action:active { opacity: 0.7; } */
```

---

## Accessibility

- **Element:** use semantic `<header>` for the outer wrapper and native `<button>` for all interactive zones (back, right action).
- **Back button:** must have `aria-label="Go back"` (or localised equivalent) since it shows only an icon.
- **Right action:** if icon-only, add `aria-label` describing the action. If it has a text label ("Plan your leave"), the text is sufficient — no extra `aria-label` needed.
- **Icons:** all SVGs inside buttons are decorative — set `aria-hidden="true"`.
- **Page title:** the `<span class="nav-header__title">` is presentational only. The actual page `<h1>` should exist in the page body for screen readers; the header title is a visual repeat.
- **Focus:** back button and right action must be keyboard-focusable and show a visible focus ring (use `var(--color-focus-ring)` once defined).
- **Contrast:** `--text-invert` (#FFFFFF) on `--bg-brand-primary` (#876C47) — verify ≥ 4.5:1 (brand brown is dark enough; confirm at exact value).
- **Safe area:** on iPhone X+ and Android with notch, the component must account for `env(safe-area-inset-top)` so content is not obscured by the device status bar.

---

## Usage Guidelines

**Do**
- Keep the page title short — it must fit on one line at 18px with no truncation.
- Always include the back button on non-root screens.
- Use the right action slot sparingly — one icon+label maximum, for the single most relevant contextual action on that screen.
- Extend the component background to cover the device status bar area using `safe-area-inset-top`.

**Don't**
- Do NOT implement the iOS status bar (notch, battery, wifi, signal) in HTML — that is the native device UI.
- Do NOT place more than one action in the right slot.
- Do NOT use the Header on root/tab screens that have no back navigation.
- Do NOT hardcode `height: 88px` — the nav bar is 44px; the extra 44px is the native status bar handled by `safe-area-inset`.
- Do NOT center the title — it is left-aligned, next to the back icon, not centered in the bar.

---

## AI Constraints — Do NOT

- Do NOT implement the Status Bar (notch, battery icon, wifi, signal bars) in HTML/CSS — it is a Figma mockup asset only, rendered by the device OS in production.
- Do NOT use raw hex values (`#876C47`, `#FFFFFF`) — reference only `--bg-brand-primary` and `--text-invert`.
- Do NOT hardcode `height: 88px` on the `<header>` — use `44px + env(safe-area-inset-top)`.
- Do NOT center the back icon + title group — it is left-aligned with `padding-left: var(--spacing-md)`.
- Do NOT make the back arrow or right action a `<div>` or `<span>` — they must be native `<button>` elements.
- Do NOT omit `aria-label` on the back button.
- Do NOT hardcode `24px` as the gap between back icon and title — always use `var(--spacing-xl)`.
- If `--color-focus-ring` is missing from the token files, STOP and report rather than hardcoding.
