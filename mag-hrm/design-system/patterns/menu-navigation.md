# Menu Navigation (Bottom Tab Bar)

> Source: https://www.figma.com/design/wkBho71qHd1Rc9TQGsirvf/MAG---My-Masterise--Internal-?node-id=171-5572
> Last synced: 2026-06-06
> **Location:** `design-system/patterns/` — this is a navigation pattern, not a standalone component. It defines the fixed bottom navigation structure for all root screens and is mutually exclusive with `patterns/button-bar-sticky.md`.

## Overview
The Menu Navigation is the persistent bottom tab bar of the MAG internal mobile app. It contains 5 tabs: 4 standard navigation tabs and 1 elevated center QR action button. Exactly one tab is active at a time (highlighted in brand color); the center QR button has no active/inactive state — it always renders the same. It sits on a solid white background with a top divider line.

**This pattern is mutually exclusive with ButtonBarSticky (`patterns/button-bar-sticky.md`):**
- Root/tab screens show Menu Navigation — no ButtonBarSticky.
- Sub-pages with a back-navigation Header show ButtonBarSticky — no Menu Navigation.
- Never render both on the same screen simultaneously.

**Use when:** every screen that belongs to the root navigation layer of the app. Must always be visible at the bottom of the screen.
**Do not use when:** the screen is a modal, a full-screen overlay, or a sub-page with a Header back button — those screens use `patterns/button-bar-sticky.md` instead.

---

## Anatomy

```
┌──────────────────────────────────────────────────┐  ← 83px total
│  [M]      [≡]      [▣]      [🔔 5]    [○]       │  ← icons row (top: 8px)
│ Trang chủ Tin tức          Thông báo  Tài khoản  │  ← labels (top: 36px)
│                  ──────                           │  ← iOS home indicator (bottom: 8px)
└──────────────────────────────────────────────────┘
   Tab 1   Tab 2   Tab 3    Tab 4       Tab 5
   75px    75px    75px     75px        75px
```

**5 tab slots (each 75px wide):**

1. **Trang chủ** — Masterise monochrome logo icon (24×24px) + label "Trang chủ"
2. **Tin tức** — article icon (24×24px) + label "Tin tức"
3. **QR (center action)** — brand pill background (38×38px, radius 12px) + QR scanner icon (white, 24×24px) — **no label, always same regardless of active**
4. **Thông báo** — bell icon (24×24px) + notification badge + label "Thông báo"
5. **Tài khoản** — account circle icon (24×24px) + label "Tài khoản"

**Additional layers:**
- **Solid white background** — `--bg-surface-white` (no blur/opacity)
- **Top divider** — 1px line using `--bg-divider-grey`, separates bar from page content
- **iOS Home Indicator** — decorative black pill at the very bottom (mockup only, see note)

---

## Variants & Properties

| Property | Values | Default | Notes |
|----------|--------|---------|-------|
| active | Home, News, Noti, Menu | Home | Controls which tab is highlighted in brand color |

The `active` prop maps to tabs as follows:

| active value | Highlighted tab |
|---|---|
| Home | Trang chủ (tab 1) |
| News | Tin tức (tab 2) |
| Noti | Thông báo (tab 4) |
| Menu | Tài khoản (tab 5) |

The QR center tab (tab 3) is never "active" — it is always in its elevated state.

---

## States

### Tab states

| State | Icon color | Label color | Notes |
|-------|-----------|-------------|-------|
| Active | `--text-brand` (brand color version of icon) | `--text-brand` | Only one tab active at a time |
| Inactive | `--text-secondary` (grey version of icon) | `--text-secondary` | opacity: 0.4 on the hit-area container |
| QR Center | always white icon on `--bg-brand-primary` pill | no label | Never changes between active/inactive |

### Interactive states
> ⚠️ Tap/press and focus states are **not defined in Figma**. Implement with a subtle opacity shift pending design confirmation.

| State | Recommended behavior |
|-------|---------------------|
| Tab press | `opacity: 0.7` on the tab item during press |
| Focus (keyboard/a11y) | 2px focus ring using `var(--color-focus-ring)` ⚠️ token missing |

### Notification Badge
The badge on Thông báo is always visible when there are unread notifications. The count shown in Figma is "5" — in production this is dynamic content.

| Part | Token | Value |
|------|-------|-------|
| Badge background | `--bg-error-primary` | #E60A32 |
| Badge border | `--text-invert` | #FFFFFF (2px solid) |
| Badge text color | `--text-invert` | #FFFFFF |

---

## Design Tokens Used

### Colors

| Role | Token | Value | Source file |
|------|-------|-------|-------------|
| Active tab icon & label | `--text-brand` | #876C47 | colors.json |
| Inactive tab icon & label | `--text-secondary` | #666666 | colors.json |
| Top divider | `--bg-divider-grey` | #E6E6E6 | colors.json |
| QR button background | `--bg-brand-primary` | #876C47 | colors.json |
| QR icon color | `--text-invert` | #FFFFFF | colors.json |
| Notification badge bg | `--bg-error-primary` | #E60A32 | colors.json |
| Notification badge border | `--text-invert` | #FFFFFF | colors.json |
| Notification badge text | `--text-invert` | #FFFFFF | colors.json |
| Tab bar background | `--bg-surface-white` | #FFFFFF | colors.json |

### Spacing & Sizing

| Role | Value | Token | Source file |
|------|-------|-------|-------------|
| Component height | 83px | not tokenized | — |
| Tab slot width | 75px (= 375px ÷ 5) | not tokenized | — |
| Icon top offset | 8px | `--spacing-2xs` (4px)? | check spacing.json ⚠️ |
| Icon size | 24×24px | — | — |
| QR pill size | 38×38px | not tokenized | — |
| QR pill radius | 12px | `--radius-sm` | effects.json (note: `--radius-sm` = 12px here, distinct from the 5px hardcoded in some Button variants) |
| Label top offset | 36px (= 8px + 24px + 4px gap) | — | — |
| Icon–label gap | ~4px | `--spacing-2xs` | spacing.json |
| Badge size | 24×24px circle | — | — |
| Badge border | 2px solid | — | — |
| Home indicator width | 134px | — | — |
| Home indicator height | 5px | — | — |

### Typography

| Role | Font | Size | Weight | Line-height | Source file |
|------|------|------|--------|-------------|-------------|
| Tab labels | SVN-Cera Regular | 10px | 400 | 12px | typography.json |
| Badge count | SVN-Cera Bold | 12px | 700 | 18px | typography.json |

---

> ⚠️ `--color-focus-ring` — not yet defined (needed for accessibility focus ring on tab items)

---

## Dimensions

| Property | Value |
|----------|-------|
| Total height | 83px |
| Nav content height | ~49px (8px top + 24px icon + 4px + 12px label + remainder) |
| iOS home indicator area | 34px (bottom, mockup-only) |
| Width | 100% (375px in Figma) |
| Tab tap target | 75px × 83px per tab |

---

## Code (HTML/CSS)

The iOS Home Indicator (black pill at bottom) is **not implemented in HTML** — it is a Figma mockup asset. Use `padding-bottom: env(safe-area-inset-bottom)` to ensure the bar sits above the device gesture area on iPhone X+.

```html
<nav class="tab-bar" role="navigation" aria-label="Main navigation">

  <!-- Tab 1: Trang chủ -->
  <button class="tab-bar__item tab-bar__item--active" aria-current="page" aria-label="Trang chủ">
    <span class="tab-bar__icon" aria-hidden="true"><!-- Masterise logo SVG --></span>
    <span class="tab-bar__label">Trang chủ</span>
  </button>

  <!-- Tab 2: Tin tức -->
  <button class="tab-bar__item" aria-label="Tin tức">
    <span class="tab-bar__icon" aria-hidden="true"><!-- article SVG --></span>
    <span class="tab-bar__label">Tin tức</span>
  </button>

  <!-- Tab 3: QR — center action, not a navigation tab -->
  <button class="tab-bar__item tab-bar__item--qr" aria-label="Scan QR code">
    <span class="tab-bar__qr-pill" aria-hidden="true">
      <!-- qr_code_scanner SVG -->
    </span>
  </button>

  <!-- Tab 4: Thông báo (with badge) -->
  <button class="tab-bar__item" aria-label="Thông báo, 5 thông báo chưa đọc">
    <span class="tab-bar__icon-wrap">
      <span class="tab-bar__icon" aria-hidden="true"><!-- notifications SVG --></span>
      <span class="tab-bar__badge" aria-hidden="true">5</span>
    </span>
    <span class="tab-bar__label">Thông báo</span>
  </button>

  <!-- Tab 5: Tài khoản -->
  <button class="tab-bar__item" aria-label="Tài khoản">
    <span class="tab-bar__icon" aria-hidden="true"><!-- account_circle SVG --></span>
    <span class="tab-bar__label">Tài khoản</span>
  </button>

</nav>
```

```css
/* === Tab Bar container === */
.tab-bar {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  height: 83px;
  display: flex;
  align-items: flex-start;

  background: var(--bg-surface-white);
  border-top: 1px solid var(--bg-divider-grey);

  /* iPhone X+ safe area */
  padding-bottom: env(safe-area-inset-bottom);

  z-index: 200;
}

/* === Tab item (base) === */
.tab-bar__item {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding-top: 8px;
  gap: 4px;
  height: 83px;
  background: transparent;
  border: none;
  cursor: pointer;
  opacity: 0.4;
  color: var(--text-secondary);
}

/* Active tab */
.tab-bar__item--active {
  opacity: 1;
  color: var(--text-brand);
}

/* === Icon === */
.tab-bar__icon {
  width: 24px;
  height: 24px;
  flex-shrink: 0;
}

/* === Icon wrapper (for badge positioning) === */
.tab-bar__icon-wrap {
  position: relative;
  display: inline-flex;
}

/* === Label === */
.tab-bar__label {
  font-family: 'SVN-Cera', sans-serif;
  font-weight: 400;
  font-size: 10px;
  line-height: 12px;
  text-align: center;
  white-space: nowrap;
  color: inherit;
}

/* === Notification badge === */
.tab-bar__badge {
  position: absolute;
  top: -4px;
  right: -12px;
  min-width: 24px;
  height: 24px;
  padding: 0 4px;
  border-radius: 16px;

  background: var(--bg-error-primary);
  border: 2px solid var(--text-invert);
  color: var(--text-invert);

  font-family: 'SVN-Cera', sans-serif;
  font-weight: 700;
  font-size: 12px;
  line-height: 18px;
  text-align: center;
  white-space: nowrap;
}

/* === QR center button === */
.tab-bar__item--qr {
  opacity: 1; /* always full opacity, never inactive */
  flex: 1;
  padding-top: 6px; /* pill starts slightly higher */
  color: var(--text-invert);
}

.tab-bar__qr-pill {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 38px;
  height: 38px;
  border-radius: var(--radius-sm); /* 12px — distinct from 5px used in Button variants */
  background: var(--bg-brand-primary);
  color: var(--text-invert);
}

.tab-bar__qr-pill svg {
  width: 24px;
  height: 24px;
}

/* Press state — pending design confirmation */
.tab-bar__item:active {
  opacity: 0.6;
}
.tab-bar__item--qr:active {
  opacity: 0.8;
}

/* Focus ring */
.tab-bar__item:focus-visible {
  outline: 2px solid var(--color-focus-ring, #876c47);
  outline-offset: 2px;
  border-radius: 4px;
}
```

---

## Accessibility

- **Element:** `<nav role="navigation" aria-label="Main navigation">` wrapping all tabs.
- **Each tab:** native `<button>`. The active tab gets `aria-current="page"`.
- **Icons:** all SVGs are `aria-hidden="true"` — the label provides the accessible name.
- **Badge:** do NOT put the badge count in the visual label. Instead encode it in the button's `aria-label`: `aria-label="Thông báo, 5 thông báo chưa đọc"`. The visual badge is `aria-hidden="true"`.
- **QR button:** icon-only → must have `aria-label="Scan QR code"` (or localised equivalent).
- **Keyboard:** all 5 tabs must be focusable via Tab key and activatable via Enter/Space.
- **Contrast:**
  - `--text-brand` (#876C47) on white background — verify ≥ 4.5:1 for the 10px label (small text requires higher ratio; 10px is very small — consider adding `font-weight: 700` if contrast fails).
  - `--text-invert` (#FFFFFF) on `--bg-error-primary` (#E60A32) for badge — verify ≥ 4.5:1.
  - `--text-invert` (#FFFFFF) on `--bg-brand-primary` (#876C47) for QR icon — verify ≥ 4.5:1.
- **Safe area:** add `padding-bottom: env(safe-area-inset-bottom)` so the bar doesn't overlap the device gesture area.

---

## Usage Guidelines

**Do**
- Keep exactly 5 tabs — this layout is fixed and not designed for 3 or 4 tabs.
- Highlight exactly one tab at a time via the `active` prop.
- Show the notification badge dynamically — update the count and `aria-label` from live data.
- Keep the tab bar fixed at the bottom across all root screens.
- Add `padding-bottom: 83px` (+ `env(safe-area-inset-bottom)`) to page content so it isn't hidden behind the bar.

**Don't**
- Do NOT change the tab order or replace any of the 5 tab items without a design decision.
- Do NOT apply the active state to the QR center button.
- Do NOT hide the tab bar on root screens — only hide it inside sub-pages and modals.
- Do NOT implement the iOS Home Indicator pill in HTML.
- Do NOT use `position: absolute` for the tab bar — use `position: fixed`.

---

## AI Constraints — Do NOT

- Do NOT use raw hex values (`#876C47`, `#E60A32`, `#666666`, `#FFFFFF`) — reference only the CSS variables listed above.
- Do NOT set the QR center button opacity to 0.4 — it is always full opacity (1) regardless of which tab is active.
- Do NOT add a text label under the QR center button — there is no label for this tab.
- Do NOT make tab items `<a>` tags — use `<button>` and handle navigation in JavaScript.
- Do NOT use Roboto for the badge count — all typography uses SVN-Cera Bold.
- Do NOT implement the iOS Home Indicator (black pill) in HTML/CSS — it is a Figma mockup element only.
- Do NOT hardcode `width: 375px` — the bar must be full-width (`width: 100%`).
- Do NOT omit `aria-current="page"` on the active tab or `aria-hidden="true"` on the badge element.
- Do NOT put the badge number in the visible label text — it belongs in `aria-label` only.
- If `--radius-sm` or `--color-focus-ring` is missing from token files, STOP and report rather than hardcoding.
