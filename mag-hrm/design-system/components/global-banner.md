# Component: Global Banner

**Figma node:** `4361:22204`  
**File:** MAG – My Masterise (Internal)  
**Figma URL:** https://www.figma.com/design/wkBho71qHd1Rc9TQGsirvf/MAG---My-Masterise--Internal-?node-id=4361-22204  
**Last extracted:** 2026-06-06  
**Aliases:** global banner, system banner, announcement bar

---

## 1. Purpose

A full-width, fixed-height system-level banner that spans the entire screen width (375px). Used for high-visibility announcements, alerts, or contextual prompts — typically pinned at the top or bottom of the mobile screen. Distinct from **Inform** (inline content banner) by being full-bleed, bolder in color, and carrying a primary-tone background rather than a secondary/tinted background.

---

## 2. Props

| Prop | Type | Default | Valid values |
|---|---|---|---|
| `type` | string | `"Orange"` | `"Orange"` · `"Blue"` · `"Green"` · `"Red"` |
| `iconLeft` | boolean | `false` | `true` · `false` |
| `cta` | boolean | `true` | `true` · `false` |

All 16 combinations (4 × 2 × 2) are valid.

---

## 3. Variant Matrix

| `iconLeft` | `cta` | Layout |
|---|---|---|
| `false` | `false` | Text only, fills full width |
| `false` | `true` | Text (flex-grow) + CTA pill |
| `true` | `false` | Icon + Text (flex-grow) |
| `true` | `true` | Icon + Text (flex-grow) + CTA pill |

---

## 4. Anatomy

```
iconLeft=false, cta=false:
┌──────────────────────────────────────────────────┐
│  Nội dung tại đây                                │
└──────────────────────────────────────────────────┘

iconLeft=false, cta=true:
┌──────────────────────────────────────────────────┐
│  Nội dung tại đây                   [ Action ]  │
└──────────────────────────────────────────────────┘

iconLeft=true, cta=false:
┌──────────────────────────────────────────────────┐
│  [●]  Nội dung tại đây                          │
└──────────────────────────────────────────────────┘

iconLeft=true, cta=true:
┌──────────────────────────────────────────────────┐
│  [●]  Nội dung tại đây              [ Action ]  │
└──────────────────────────────────────────────────┘
```

| Element | Description |
|---|---|
| **Container** | Full-width horizontal bar. `width: 375px` × `min-height: 52px` (grows with content up to 2 lines). Solid bold background per type. |
| **Left icon** | 24×24px. Type-specific SVG. Shown only when `iconLeft=true`. Gap of 8px to the message text. |
| **Message text** | White bold text. `flex: 1 0 0` — always fills remaining space. Left-aligned. |
| **CTA pill** | White rounded pill. Fixed size, shrink-0. Text "Action" in black. Shown only when `cta=true`. |

---

## 5. Visual Spec — By Type

### Background colors (primary / solid tones)

| `type` | Background token | Raw value |
|---|---|---|
| `"Orange"` | `var(--bg/warning-primary)` | #ff821e |
| `"Blue"` | `var(--bg/info-primary)` | #2169e8 |
| `"Green"` | `var(--bg/success-primary)` | #00bc3c |
| `"Red"` | `var(--bg/error-primary)` | #e60a32 |

> These are **primary** (solid, saturated) tones — not the secondary (pastel) tones used in the Inform component. Do not mix them.

### Text color — all types

All text (message and CTA label) uses white or black as follows:

| Element | Color token | Raw |
|---|---|---|
| Message text | `var(--bg/surface-white)` | #ffffff |
| CTA label text | `var(--text/primary)` | #000000 |

> Note: message text references `var(--bg/surface-white)` (not a text token). This is intentional in Figma — apply `color: var(--bg/surface-white)` = white for all banner message text.

### Left icon by type

Each type has a distinct icon SVG:

| `type` | Icon name | Asset | Inner inset |
|---|---|---|---|
| `"Orange"` | `schedule` (clock/pending) | `imgSchedule` + `imgGroup` | `8.33%` all sides |
| `"Blue"` | `info_black` (info circle) | `imgInfoBlack` + `imgVector` | `8.33%` all sides |
| `"Green"` | `check_circle` (check circle) | `imgInfoBlack` + `imgVector1` | `8.33%` all sides |
| `"Red"` | `check_circle` (check circle) | `imgInfoBlack` + `imgVector1` | `8.33%` all sides |

> Green and Red share the same icon shape (`check_circle`). The icon color (white) is embedded in the SVG asset.  
> Orange is the only type with a semantically different icon (`schedule` / clock), signalling pending/time-based context.

### CTA pill

Consistent across all types — always white pill, black text.

| Property | Value |
|---|---|
| Background | `var(--bg/surface-white)` |
| Border-radius | 8px (hardcoded, no token) |
| Padding | 4px top/bottom, 8px left/right |
| Text | `"Action"` placeholder — `Text Base/Bold`, `var(--text/primary)` |
| Text alignment | center, `white-space: nowrap` |
| Display | `inline-flex`, centered content |
| Flex behaviour | `flex-shrink: 0` — never compresses |

---

## 6. Layout & Spacing

| Property | Value | Token |
|---|---|---|
| Component width | 375px (full mobile screen width; use `width: 100%`) | — |
| Component height | **`min-height: 52px`** — expands to fit content; message can wrap up to 2 lines | — |
| Padding horizontal | 16px | `var(--spacing/md)` |
| Padding vertical | 12px | `var(--spacing/sm)` |
| Gap (root level: between left zone and CTA) | 12px | `var(--spacing/sm)` |
| Gap (inner: between icon and message text) | 8px (hardcoded) | — |
| Alignment | `align-items: center` | — |

### Inner content structure when `iconLeft=true`

The left zone wraps icon + text in its own flex container:

```
root flex [gap: 12px]
  └── left-zone [flex: 1 0 0, flex-row, gap: 8px, align-items: center]
        ├── icon [24×24px, shrink-0]
        └── message [flex: 1 0 0, white, bold]
  └── CTA pill [shrink-0]   ← only if cta=true
```

When `iconLeft=false`:

```
root flex [gap: 12px]
  └── message [flex: 1 0 0, white, bold]
  └── CTA pill [shrink-0]   ← only if cta=true
```

---

## 7. Design Tokens

All confirmed from Figma variable definitions on this node.

| Token | Raw value | Usage |
|---|---|---|
| `--bg/warning-primary` | `#ff821e` | Container background — Orange |
| `--bg/info-primary` | `#2169e8` | Container background — Blue |
| `--bg/success-primary` | `#00bc3c` | Container background — Green |
| `--bg/error-primary` | `#e60a32` | Container background — Red |
| `--bg/surface-white` | `#ffffff` | Message text color; CTA pill background |
| `--text/primary` | `#000000` | CTA pill label text |
| `--spacing/md` | `16px` | Horizontal padding |
| `--spacing/sm` | `12px` | Vertical padding; root gap |

### Hardcoded values (no token — noted for token creation if needed)

| Value | Location |
|---|---|
| `8px` gap | Between icon and message text (inner left zone) |
| `8px` padding | CTA pill horizontal padding |
| `4px` padding | CTA pill vertical padding |
| `8px` border-radius | CTA pill |

### Typography

| Token | Family | Weight | Size | Line height |
|---|---|---|---|---|
| `Text Base/Bold` | SVN-Cera | 700 | 14px | 20px |

Both message text and CTA label use `Text Base/Bold`.

---

## 8. Global Banner vs. Inform — Key Differences

| | **Global Banner** | **Inform** (`inform.md`) |
|---|---|---|
| Width | **375px** (full screen bleed) | 343px (content width) |
| Height | **`min-height: 52px`**, grows up to 2-line content | Variable (driven by content + padding) |
| Background | **Primary / solid** (`--bg/warning-primary` etc.) | Secondary / pastel (`--bg/warning-secondary` etc.) |
| Text color | **White** (`var(--bg/surface-white)`) | Black (`var(--text/primary)`) |
| Font weight | **Bold always** | Regular always |
| Right element | **CTA pill** (white, black text) | **Close icon** (×, grey) |
| `iconRight` prop | No — uses `cta` boolean | Yes — uses `iconRight` boolean |
| Use context | System-level, full-bleed, pinned | Inline within content layout |

---

## 9. HTML / CSS Reference Implementation

```html
<!-- Orange, iconLeft=false, cta=true (default) -->
<div class="global-banner global-banner--orange">
  <p class="global-banner__message">Nội dung tại đây</p>
  <button class="global-banner__cta">Action</button>
</div>

<!-- Blue, iconLeft=true, cta=true -->
<div class="global-banner global-banner--blue">
  <div class="global-banner__left">
    <span class="global-banner__icon" aria-hidden="true">
      <img src="[info-icon-asset]" alt="" width="24" height="24" />
    </span>
    <p class="global-banner__message">Nội dung tại đây</p>
  </div>
  <button class="global-banner__cta">Action</button>
</div>

<!-- Green, iconLeft=true, cta=false -->
<div class="global-banner global-banner--green">
  <div class="global-banner__left">
    <span class="global-banner__icon" aria-hidden="true">
      <img src="[check-circle-asset]" alt="" width="24" height="24" />
    </span>
    <p class="global-banner__message">Nội dung tại đây</p>
  </div>
</div>

<!-- Red, iconLeft=false, cta=false -->
<div class="global-banner global-banner--red">
  <p class="global-banner__message">Nội dung tại đây</p>
</div>
```

```css
/* ── Root container ── */
.global-banner {
  display: flex;
  flex-direction: row;
  align-items: center;
  gap: var(--spacing/sm);        /* 12px — between left zone and CTA */
  width: 100%;                   /* 375px in Figma; full-width in code */
  min-height: 52px;              /* grows with content; message can wrap up to 2 lines */
  padding: var(--spacing/sm) var(--spacing/md);  /* 12px 16px */
  box-sizing: border-box;
}

/* ── Type backgrounds ── */
.global-banner--orange { background: var(--bg/warning-primary); }
.global-banner--blue   { background: var(--bg/info-primary); }
.global-banner--green  { background: var(--bg/success-primary); }
.global-banner--red    { background: var(--bg/error-primary); }

/* ── Left zone (when iconLeft=true) ── */
.global-banner__left {
  display: flex;
  flex-direction: row;
  align-items: center;
  gap: 8px;              /* hardcoded — icon to text gap */
  flex: 1 0 0;
  min-width: 0;
}

/* ── Icon ── */
.global-banner__icon {
  flex-shrink: 0;
  width: 24px;
  height: 24px;
  overflow: clip;
  display: block;
  position: relative;
}
.global-banner__icon img {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  display: block;
}

/* ── Message text ── */
.global-banner__message {
  flex: 1 0 0;
  min-width: 0;
  font-family: "SVN-Cera", sans-serif;
  font-weight: 700;
  font-size: 14px;
  line-height: 20px;
  color: var(--bg/surface-white);  /* white — uses bg token intentionally */
  word-break: break-word;
  text-align: left;
}

/* When no iconLeft, message is direct child of root — still flex: 1 0 0 */
.global-banner > .global-banner__message {
  flex: 1 0 0;
}

/* ── CTA pill ── */
.global-banner__cta {
  flex-shrink: 0;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 4px 8px;
  border-radius: 8px;
  background: var(--bg/surface-white);
  border: none;
  cursor: pointer;
  font-family: "SVN-Cera", sans-serif;
  font-weight: 700;
  font-size: 14px;
  line-height: 20px;
  color: var(--text/primary);
  white-space: nowrap;
  text-align: center;
}
```

---

## 10. Accessibility

| Requirement | Detail |
|---|---|
| Role | `role="banner"` if placed at page top; `role="alert"` for urgent system messages |
| CTA button | Use native `<button>` — already interactive with keyboard and screen readers |
| Icon | `aria-hidden="true"` — decorative; meaning conveyed by background color + message text |
| Message semantics | Wrap text in `<p>` for proper block semantics |
| Type indication | Color alone does not convey type for screen readers — consider prepending context in the message text (e.g. "Cảnh báo: …", "Lỗi: …") |
| Contrast — message text | White on all type backgrounds: Orange (#ff821e) → **2.95:1** ⚠️ below 3:1 for text; Blue (#2169e8) → **4.64:1** ✅; Green (#00bc3c) → **2.52:1** ⚠️; Red (#e60a32) → **4.58:1** ✅ |
| Contrast — CTA label | `var(--text/primary)` #000 on white → **21:1** ✅ passes AAA |

> ⚠️ White text on Orange (#ff821e) and Green (#00bc3c) does not meet WCAG AA (4.5:1 for normal text). This is a design decision — flag if accessibility compliance is required.

---

## 11. Keyboard Interactions

| Key | Behaviour |
|---|---|
| `Tab` | Moves focus to the CTA button (if present) |
| `Enter` / `Space` | Activates the CTA button |
| *(no CTA)* | Banner is non-interactive; no focusable elements |

---

## 12. AI Constraints — Do NOT

- **Do NOT** set a fixed pixel width. Use `width: 100%` — the banner always spans the full container/screen.
- **Do NOT** set `height: 52px` (fixed). Use `min-height: 52px` — the banner must grow vertically when the message wraps to 2 lines.
- **Do NOT** use the secondary background tokens (`--bg/warning-secondary`, etc.). Global Banner always uses **primary** bold backgrounds.
- **Do NOT** use `color: var(--text/primary)` for the message text. Message text is white — use `color: var(--bg/surface-white)`.
- **Do NOT** use `Text Base/Regular`. Font weight is always **Bold (700)** for all text in this component.
- **Do NOT** add a border or border-radius to the root container. It is a full-bleed bar with no rounding.
- **Do NOT** mix icon types between `type` values. Orange always uses the clock/schedule icon; Blue always uses info; Green and Red always use check-circle.
- **Do NOT** make the root container `role="button"` or add a `cursor: pointer` to it. Only the CTA pill is interactive.
- **Do NOT** compress the CTA pill — it is always `flex-shrink: 0`.
- **Do NOT** use raw hex values. Use CSS custom properties from Section 7.
- **Do NOT** add rounded corners to the banner container. Only the CTA pill has `border-radius: 8px`.

---

## 13. Token Registry

All background and text tokens confirmed. The following values are hardcoded (no token in this component):

| Value | Location | Create token? |
|---|---|---|
| `8px` | Icon-to-text gap (inner left zone) | Optional: `--spacing/xs` already = 8px, can reuse |
| `8px` | CTA horizontal padding | Optional: `--spacing/xs` = 8px |
| `4px` | CTA vertical padding | No equivalent token; add `--spacing/xxs` if needed |
| `8px` | CTA border-radius | Already `--radius/xs` = 8px — can reuse |

**Confirmed tokens:**

| Token | Raw value | Status |
|---|---|---|
| `--bg/warning-primary` | `#ff821e` | ✅ Confirmed |
| `--bg/info-primary` | `#2169e8` | ✅ Confirmed |
| `--bg/success-primary` | `#00bc3c` | ✅ Confirmed |
| `--bg/error-primary` | `#e60a32` | ✅ Confirmed |
| `--bg/surface-white` | `#ffffff` | ✅ Confirmed |
| `--text/primary` | `#000000` | ✅ Confirmed |
| `--spacing/md` | `16px` | ✅ Confirmed |
| `--spacing/sm` | `12px` | ✅ Confirmed |

---

## 14. Related Components

- **Inform** (`inform.md`) — inline content banner; secondary/pastel tones, Regular font, close icon, narrower (343px)
- **Toggle** (`toggle.md`) — uses same primary color tokens in its Active state (`--bg/brand-primary`)
- **Item List** (`item-list.md`) — sits in the content area below where a Global Banner might be pinned
