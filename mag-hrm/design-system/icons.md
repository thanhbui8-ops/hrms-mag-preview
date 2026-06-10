# Icons

> Source: Material Symbols Outlined (Google)
> Figma workflow: Downloaded from Material Icons → created as Figma components → used as instances in designs

## How icons work in this project

Icons are stored in Figma as individual components. Each component wraps a 24×24px SVG layer whose **layer name = the Material Symbols Outlined name** (e.g. `remove_red_eye`, `arrow_back_ios`).

When Figma MCP returns a design with an icon, the icon SVG appears as an image asset URL (Figma rasterizes it). **Do NOT use that image URL in HTML.** Instead, read the Figma layer name and render the corresponding Material Symbol:

```
Figma layer name          →   HTML output
─────────────────────────────────────────────────────────
remove_red_eye            →   <span class="material-symbols-outlined">remove_red_eye</span>
arrow_back_ios            →   <span class="material-symbols-outlined">arrow_back_ios</span>
notifications             →   <span class="material-symbols-outlined">notifications</span>
```

## Icon component structure in Figma

```
[Icon wrapper]  40×40px  ← touch target container
└── [icon-name] 24×24px  ← layer name = Material Symbol name ✓
    └── Vector           ← SVG paths (ignore — use Material Symbols instead)
```

The layer name is visible in:
- Figma MCP response: `data-name="remove_red_eye"`
- Design context output: `data-name="arrow_back_ios"`

## Rendering rule

```html
<!-- ✅ CORRECT — use layer name as Material Symbol -->
<span class="material-symbols-outlined">remove_red_eye</span>

<!-- ❌ WRONG — never use the Figma image asset URL -->
<img src="https://www.figma.com/api/mcp/asset/..." />

<!-- ❌ WRONG — never hand-draw icon paths -->
<svg><path d="M12 4.5C7 4.5 2.73 7.61 1 12c1.73 4.39..."/></svg>
```

## Icon sizing

Default size is 24px (set in `base.css`). Override per use case via `font-size`:

```html
<!-- 20px icon -->
<span class="material-symbols-outlined" style="font-size: 20px">search</span>

<!-- 16px icon -->
<span class="material-symbols-outlined" style="font-size: 16px">close</span>
```

Do NOT set `width` or `height` — Material Symbols icons are a font, sized via `font-size`.

## Icon fill style — Outlined vs Solid

This design system supports both icon styles:

### Outlined (unfilled) — default
```html
<span class="material-symbols-outlined">notifications</span>
```
CSS: `FILL: 0` (already default)

### Solid (filled)
```html
<span class="material-symbols-outlined" style="font-variation-settings: 'FILL' 1">notifications</span>
```
CSS: Add `font-variation-settings: 'FILL' 1`

**Note:** Use CSS utility class for reusability:
```css
.icon-solid {
  font-variation-settings: 'FILL' 1;
}
```

```html
<span class="material-symbols-outlined icon-solid">notifications</span>
```

## Icon color

Icons inherit `color` from their parent. Override with a `--icon-*` or `--text-*` token:

```css
/* brand color icon */
.my-icon { color: var(--icon-brand); }

/* white icon (on dark background) */
.my-icon { color: var(--icon-inverse); }

/* error icon */
.my-icon { color: var(--icon-error); }
```

Never use raw hex for icon color.

## Icons used in this design system

Sourced from component and pattern docs:

| Location | Layer name | Material Symbol |
|----------|-----------|-----------------|
| Header — back button | `arrow_back_ios` | `arrow_back_ios` |
| TextField — password reveal | `remove_red_eye` | `remove_red_eye` |
| Menu Navigation — news tab | `article` | `article` |
| Menu Navigation — notification tab | `notifications` | `notifications` |
| Menu Navigation — account tab | `account_circle` | `account_circle` |
| Menu Navigation — QR center | `qr_code_scanner` | `qr_code_scanner` |
| Tabbar — default icon | `access_time` | `access_time` |

## Common icons (reference)

| Use case | Material Symbol name |
|----------|---------------------|
| Search | `search` |
| Add / plus | `add` |
| Close / dismiss | `close` |
| Back (chevron) | `chevron_left` |
| Back (ios style) | `arrow_back_ios` |
| Forward | `chevron_right` |
| Check / done | `check` |
| Check circle | `check_circle` |
| Error / alert | `error` |
| Warning | `warning` |
| Info | `info` |
| Calendar | `calendar_today` |
| Clock / time | `access_time` |
| Eye / show | `remove_red_eye` |
| Eye off / hide | `visibility_off` |
| Filter | `filter_list` |
| Sort | `sort` |
| Menu | `menu` |
| More (vertical) | `more_vert` |
| More (horizontal) | `more_horiz` |
| Edit | `edit` |
| Delete | `delete` |
| Download | `download` |
| Upload | `upload` |
| Share | `share` |
| Home | `home` |
| Person / user | `person` |
| People / group | `group` |
| Settings | `settings` |
| Notification bell | `notifications` |
| Email | `email` |
| Phone | `phone` |
| Location | `location_on` |
| Document | `description` |
| Article / news | `article` |
| QR scanner | `qr_code_scanner` |
| Account circle | `account_circle` |
| Attach file | `attach_file` |
| Image | `image` |
| Camera | `camera_alt` |
| Refresh | `refresh` |
| Lock | `lock` |
| Visibility | `visibility` |
| Visibility off | `visibility_off` |
| Star / favorite | `star` |
| Heart | `favorite` |
| Thumb up | `thumb_up` |

> If the icon you need is not in this list, find it at https://fonts.google.com/icons — search by keyword, copy the icon name exactly as shown.

## AI Constraints — Do NOT

- Do NOT embed the Figma image asset URL (`https://www.figma.com/api/mcp/asset/...`) as an `<img>` in HTML — it is a temporary render of the SVG, not the icon source.
- Do NOT hand-draw SVG paths for any icon — use Material Symbols.
- Do NOT use `width`/`height` to size icons — use `font-size` on the `.material-symbols-outlined` span.
- Do NOT use raw hex for icon color — use `--icon-*` or `--text-*` tokens.
- When you see `data-name="some_icon_name"` in Figma MCP output, that IS the Material Symbol name — render it as `<span class="material-symbols-outlined">some_icon_name</span>`.
- For **Solid (filled) icons:** add `style="font-variation-settings: 'FILL' 1"` to the span. Do NOT use custom CSS or attempt to change the appearance any other way.
