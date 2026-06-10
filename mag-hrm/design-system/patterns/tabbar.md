# Tabbar (Tab Strip)

> Source: https://www.figma.com/design/wkBho71qHd1Rc9TQGsirvf/MAG---My-Masterise--Internal-?node-id=177-5411
> Last synced: 2026-06-06
> **Location:** `design-system/patterns/` — this is a layout pattern, not a standalone component. It orchestrates the relationship between Tab items, their active state, and the content panels they control.

## Overview
The Tabbar is a horizontal tab strip used to switch between content sections within a page. It is **not** the bottom navigation bar (see `components/menu-navigation.md`) — it lives inside page content to filter or segment views. Exactly one tab is active at a time, indicated by a brand-colored bottom border and label. Tabs can optionally show a leading icon.

**Use when:** a page needs to switch between 3–5 content views at the same level (e.g. Pending / Approved / Rejected filter, or Days / Weeks / Months toggle).
**Do not use when:** navigation between separate pages is needed — use `components/menu-navigation.md` instead. Do not use for more than 5 tabs without scroll mode.

---

## Anatomy

**Tabbar** — the outer container, holds N Tab items side by side.

**Tab** — one item within the Tabbar:

```
┌──────────────────────────────┐
│  [icon]  Name                │  ← 48px height, 12px v-pad, 16px h-pad
│______________________________│  ← 2px brand underline (active only)
```

Parts of a single Tab:
- **Icon** (optional) — 24×24px leading icon, tinted brand or secondary color
- **Label** — text, SVN-Cera Bold 14px
- **Active indicator** — 2px solid bottom border in `--bg-brand-primary` (active tab only)

---

## Variants & Properties

### Tab (individual item)

| Property | Values | Default | Notes |
|----------|--------|---------|-------|
| active | true, false | true | Controls underline + label/icon color |
| icon | true, false | true | Show or hide the leading icon slot |

### Tabbar (container)

| Property | Values | Default | Notes |
|----------|--------|---------|-------|
| icon | true, false | true | Passed to all child Tab items |
| scroll | true, false | false | Controls number of tabs and layout mode |

**scroll=false (default):** 3 tabs, each `flex: 1` — fills full container width equally.
**scroll=true:** 5 tabs, each fixed width — container scrolls horizontally when tabs overflow.

---

## Tab width by mode

| Mode | Icon | Tab width | Number of tabs |
|------|------|-----------|----------------|
| scroll=false | any | `flex: 1 0 0` (equal split) | 3 |
| scroll=true | icon=true | 141px fixed | 5 |
| scroll=true | icon=false | 109px fixed | 5 |

---

## States

| State | Bottom border | Label color | Icon color |
|-------|--------------|-------------|------------|
| Active | 2px solid `--bg-brand-primary` | `--text-brand` | Brand-tinted icon |
| Inactive | none | `--text-secondary` | Secondary/grey icon |

> ⚠️ Hover, focus, and press states are **not defined in Figma**. Implement with a subtle cue pending design confirmation.

| State | Recommended behavior |
|-------|---------------------|
| Hover | lighten label to ~80% opacity or add a subtle underline |
| Press / Active | immediate switch to active state |
| Focus (focus-visible) | 2px focus ring using `var(--color-focus-ring)` ⚠️ token missing |
| Disabled | not defined in Figma — do not implement unless confirmed |

---

## Design Tokens Used

| Role | Token | Value | Source file |
|------|-------|-------|-------------|
| Tab background | `--bg-surface-white` | #FFFFFF | colors.json ⚠️ verify |
| Active underline | `--bg-brand-primary` | #876C47 | colors.json |
| Active label color | `--text-brand` | #876C47 | colors.json |
| Inactive label color | `--text-secondary` | #666666 | colors.json |
| Active icon tint | brand (matches `--text-brand`) | #876C47 | — |
| Inactive icon tint | secondary (matches `--text-secondary`) | #666666 | — |
| Tab height | 48px | not tokenized | — |
| Vertical padding | `--spacing-sm` | 12px | spacing.json |
| Horizontal padding | `--spacing-md` | 16px | spacing.json |
| Icon–label gap | `--spacing-xs` | 8px | spacing.json |
| Active border width | 2px | not tokenized | — |

> ⚠️ **Missing / unverified tokens:**
> 1. `--bg-surface-white` — verify this exists in colors.json (may just be `white`)
> 2. `--text-secondary` — verify exists as #666666 (also needed in menu-navigation)
> 3. `--color-focus-ring` — not yet defined (needed for accessibility)

---

## Typography

| Role | Font | Size | Weight | Line-height |
|------|------|------|--------|-------------|
| Tab label | SVN-Cera Bold | 14px | 700 | 20px |

---

## Code (HTML/CSS)

The icon shown in Figma is `access_time` (clock) — this is a placeholder. In production, each tab's icon is passed as content.

```html
<!-- Tabbar: scroll=false, icon=true (3 tabs, equal width) -->
<div class="tabbar" role="tablist" aria-label="Content filter">

  <button class="tabbar__tab tabbar__tab--active tabbar__tab--icon" role="tab" aria-selected="true" id="tab-1" aria-controls="panel-1">
    <span class="tabbar__icon" aria-hidden="true"><!-- SVG icon --></span>
    <span class="tabbar__label">Name</span>
  </button>

  <button class="tabbar__tab tabbar__tab--icon" role="tab" aria-selected="false" id="tab-2" aria-controls="panel-2" tabindex="-1">
    <span class="tabbar__icon" aria-hidden="true"><!-- SVG icon --></span>
    <span class="tabbar__label">Name</span>
  </button>

  <button class="tabbar__tab tabbar__tab--icon" role="tab" aria-selected="false" id="tab-3" aria-controls="panel-3" tabindex="-1">
    <span class="tabbar__icon" aria-hidden="true"><!-- SVG icon --></span>
    <span class="tabbar__label">Name</span>
  </button>

</div>

<!-- Matching tab panels -->
<div role="tabpanel" id="panel-1" aria-labelledby="tab-1"><!-- content --></div>
<div role="tabpanel" id="panel-2" aria-labelledby="tab-2" hidden><!-- content --></div>
<div role="tabpanel" id="panel-3" aria-labelledby="tab-3" hidden><!-- content --></div>


<!-- Tabbar: scroll=true, icon=false (5 tabs, fixed width, scrollable) -->
<div class="tabbar tabbar--scroll" role="tablist" aria-label="Content filter">
  <button class="tabbar__tab tabbar__tab--active tabbar__tab--fixed" role="tab" aria-selected="true">
    <span class="tabbar__label">Name</span>
  </button>
  <button class="tabbar__tab tabbar__tab--fixed" role="tab" aria-selected="false" tabindex="-1">
    <span class="tabbar__label">Name</span>
  </button>
  <!-- repeat for all 5 tabs -->
</div>
```

```css
/* === Tabbar container === */
.tabbar {
  display: flex;
  align-items: center;
  overflow: hidden;
  width: 100%;
  background: var(--bg-surface-white, #fff);
}

/* Scroll mode — enable horizontal scroll */
.tabbar--scroll {
  overflow-x: auto;
  overflow-y: hidden;
  -webkit-overflow-scrolling: touch;
  /* hide scrollbar visually */
  scrollbar-width: none;
}
.tabbar--scroll::-webkit-scrollbar {
  display: none;
}

/* === Tab item (base) === */
.tabbar__tab {
  /* Equal-width by default (scroll=false) */
  flex: 1 0 0;
  min-width: 1px;

  display: flex;
  align-items: center;
  justify-content: center;
  gap: var(--spacing-xs);
  height: 48px;
  padding: var(--spacing-sm) var(--spacing-md);

  background: var(--bg-surface-white, #fff);
  border: none;
  border-bottom: 2px solid transparent; /* reserve space, avoid layout shift */
  cursor: pointer;

  /* Inactive colors */
  color: var(--text-secondary);
}

/* Fixed-width tab for scroll mode */
.tabbar__tab--fixed {
  flex: 0 0 109px; /* icon=false */
  width: 109px;
}
.tabbar__tab--icon.tabbar__tab--fixed {
  flex: 0 0 141px; /* icon=true */
  width: 141px;
}

/* === Active state === */
.tabbar__tab--active,
.tabbar__tab[aria-selected="true"] {
  border-bottom-color: var(--bg-brand-primary);
  color: var(--text-brand);
}

/* === Icon === */
.tabbar__icon {
  width: 24px;
  height: 24px;
  flex-shrink: 0;
  color: inherit; /* inherits --text-brand or --text-secondary from tab */
}

/* === Label === */
.tabbar__label {
  font-family: 'SVN-Cera', sans-serif;
  font-weight: 700;
  font-size: 14px;
  line-height: 20px;
  white-space: nowrap;
  color: inherit;
}

/* === Focus === */
.tabbar__tab:focus-visible {
  outline: 2px solid var(--color-focus-ring, var(--bg-brand-primary));
  outline-offset: -2px;
}

/* === Hover (pending design confirmation) === */
.tabbar__tab:not(.tabbar__tab--active):hover,
.tabbar__tab:not([aria-selected="true"]):hover {
  color: var(--text-brand);
  opacity: 0.7;
}
```

---

## Accessibility

- **Roles:** use the full ARIA tab pattern — `role="tablist"` on the container, `role="tab"` on each button, `role="tabpanel"` on each content panel.
- **`aria-selected`:** `"true"` on the active tab, `"false"` on all others. Do not use `aria-current` here — that's for navigation, not tabs.
- **`tabindex`:** only the active tab has `tabindex="0"` (default). All inactive tabs get `tabindex="-1"` so keyboard users move between tabs with Arrow keys, not Tab.
- **Keyboard pattern:** Left/Right arrows move between tabs and activate them. Home/End jump to first/last tab. Tab key moves focus out of the tablist.
- **`aria-controls` / `aria-labelledby`:** link each tab button to its panel and vice versa via matching IDs.
- **Icons:** all icons are `aria-hidden="true"` — the label provides the accessible name.
- **`aria-label` on tablist:** give the `<div role="tablist">` a descriptive label, e.g. `aria-label="Leave status filter"`.
- **Contrast:**
  - `--text-brand` (#876C47) on white — verify ≥ 4.5:1 for 14px Bold text.
  - `--text-secondary` (#666666) on white — verify ≥ 4.5:1.

---

## Usage Guidelines

**Do**
- Use 3 tabs in default (non-scroll) mode — they fill the full width evenly.
- Use 5 tabs in scroll mode — tabs have fixed widths and the strip scrolls.
- Keep tab labels short (1–2 words max) to avoid truncation, especially in scroll mode.
- Pair each tab with a corresponding content panel that shows/hides based on active tab.
- Use icon=true when icons add meaningful context; use icon=false for purely text labels.

**Don't**
- Do NOT use more than 5 tabs without scroll mode.
- Do NOT use this pattern as a page-level navigation bar — use `components/menu-navigation.md` for that.
- Do NOT make all tabs inactive simultaneously — exactly one must always be active.
- Do NOT use different label sizes or weights within the same Tabbar.
- Do NOT use this for destructive or irreversible actions — tabs are for filtering/viewing.

---

## AI Constraints — Do NOT

- Do NOT use raw hex values — reference only `--bg-brand-primary`, `--text-brand`, `--text-secondary`, `--bg-surface-white`.
- Do NOT hardcode the active indicator as a background or box-shadow — it is `border-bottom: 2px solid var(--bg-brand-primary)` only.
- Do NOT set a fixed `width` on tabs in non-scroll mode — use `flex: 1 0 0` so they split equally.
- Do NOT use `<a>` tags for tabs — use `<button role="tab">` and manage panel visibility in JS.
- Do NOT omit the `role="tabpanel"` and `hidden` attribute on inactive panels — they must be present for accessibility.
- Do NOT apply `tabindex="0"` to inactive tabs — only the active tab is in the tab order; others use Arrow keys.
- Do NOT confuse this pattern with `components/menu-navigation.md` — this is an in-page content filter, not a page navigation bar.
- If `--bg-surface-white`, `--text-secondary`, or `--color-focus-ring` is missing from token files, STOP and report rather than hardcoding.
