# MAG Design System — Skill

**Source:** Figma `MAG / My Masterise [Internal]` — collections `Primitives` + `Tokens (Semantics)`.
All values below are **real**, read directly from Figma variables. Do not invent values.

This is a **brand-themed, semantic** design system. Two brand modes share the same structure
but swap brand colors:
- **Brand MAG HRM** (default) → brand = warm brown `#876C47`
- **Brand MOM** → brand = deep indigo `#1E1464`

---

## HARD RULES (Claude must obey)

1. **Never hardcode raw hex in components.** Always use a **semantic token** (e.g. `bg/brand-primary`,
   `text/primary`). Semantic tokens point at primitives; primitives hold the hex.
2. **Never use a primitive directly in UI code** unless no semantic token exists for that purpose.
   Primitives are the palette; semantics are the API.
3. **Brand color is mode-dependent.** Anything brand-related (`*/brand`, `*-primary` that aliases brand,
   `border/primary`) resolves to brown in MAG HRM and indigo in MOM. Wire it through the active mode,
   never pick one brand hex statically.
4. **Spacing & radius come from the scale only.** Allowed spacing px: `0, 2, 4, 8, 12, 16, 20, 24, 28, 32, 40`.
   Allowed radius px: `8 (xs), 12 (sm)`. No arbitrary values.
5. **Typography is one family: `SVN-Cera`.** Only two weights exist: `Regular`, `Bold`. Use the named
   text styles (H1–H6, Text LG/Base/SM/ESM) — do not improvise sizes.
6. **Shadows:** only `small`, `large`, `none` exist. Don't author custom shadows.
7. **Alpha-suffixed primitives** (e.g. `#876C474D`) are real opacity variants from Figma — the 8-digit
   hex is `RRGGBBAA`. Keep them as-is.
8. When a value is missing, **say so** — do not fill with a plausible guess.

---

## Core tokens (inline quick reference)

### Semantic colors — `magHrm` / `mom`
| Token | MAG HRM | MOM |
|---|---|---|
| `bg/page` | `#FAFAFA` | `#FAFAFA` |
| `bg/surface-white` | `#FFFFFF` | `#FFFFFF` |
| `bg/surface-grey` | `#F2F2F2` | `#F2F2F2` |
| `bg/brand-primary` | `#876C47` | `#1E1464` |
| `bg/brand-secondary` | `#F3F0ED` | `#E8E7EF` |
| `bg/info-primary` | `#2169E8` | `#2169E8` |
| `bg/warning-primary` | `#FF821E` | `#FF821E` |
| `bg/error-primary` | `#E60A32` | `#E60A32` |
| `bg/success-primary` | `#00BC3C` | `#00BC3C` |
| `bg/bold` | `#000000` | `#000000` |
| `bg/overlay` | `#0000004D` | `#0000004D` |
| `text/brand` | `#876C47` | `#1E1464` |
| `text/primary` | `#000000` | `#000000` |
| `text/secondary` | `#666666` | `#666666` |
| `text/placeholder` | `#B3B3B3` | `#B3B3B3` |
| `text/invert` | `#FFFFFF` | `#FFFFFF` |
| `text/error` | `#E60A32` | `#E60A32` |
| `border/primary` | `#876C47` | `#1E1464` |
| `border/enable` | `#B3B3B3` | `#B3B3B3` |
| `border/disable` | `#E5E5E5` | `#E5E5E5` |
| `border/error` | `#E60A32` | `#E60A32` |
| `icon/primary` | `#666666` | `#666666` |
| `icon/brand` | `#876C47` | `#1E1464` |
| `icon/attention` | `#FEB300` | `#FFFFFF` |

> Full color set (all bg/text/icon/border tokens + every primitive scale) is in `tokens/colors.json`.

### Brand primitives (scales)
- **MAG group (brown):** 500 `#876C47`, 400s `#9F896C`, 300s `#DBD3C8`, 200s `#E7E2DA`, 100s `#F3F0ED`
- **MOM (indigo):** 500 `#1E1464`, 400s `#4B4383`, 300s `#BBB9D1`, 200s `#D2D0E0`, 100s `#E8E7EF`
- **Status:** Blue `#2169E8`, Green `#00BC3C`, Orange `#FF821E`, Red `#E60A32`, Yellow `#FEB300`
- **Ink (neutral):** 500 `#000000`, 400s `#666666`, 300s `#B3B3B3`, 200s `#E5E5E5`, 100s `#F2F2F2`

### Spacing (px)
`none 0` · `3xs 2` · `2xs 4` · `xs 8` · `sm 12` · `md 16` · `lg 20` · `xl 24` · `2xl 28` · `3xl 32` · `4xl 40`

### Radius (px)
`xs 8` · `sm 12`

### Typography — family `SVN-Cera`, weights `Regular`/`Bold`
| Style | Size / Line-height | Weight |
|---|---|---|
| H1 | 32 / 40 | Bold |
| H2 | 28 / 32 | Bold |
| H3 | 24 / 32 | Bold |
| H4 | 20 / 28 | Bold |
| H5 | 18 / 24 | Bold |
| H6 | 16 / 24 | Bold |
| Text LG | 16 / 24 | Regular · Bold |
| Text Base | 14 / 20 | Regular · Bold |
| Text SM | 12 / 20 | Regular · Bold |
| Text ESM | 10 / 12 | Regular · Bold |

### Shadows
- `small` → `0px 3px 9px 0px rgba(0,0,0,0.05)`
- `large` → `0px 14px 35px 0px rgba(0,0,0,0.05)`
- `none` → no shadow

---

## Token files
- `tokens/colors.json` — primitives + every semantic color, both modes, with primitive refs
- `tokens/typography.json` — font sizes, line heights, families, weights, named text styles
- `tokens/spacing.json` — spacing + radius scales
- `tokens/effects.json` — drop shadows

## How to apply
1. Pick the **active brand mode** (default `magHrm`).
2. Choose a **semantic token** for the role (background / text / border / icon).
3. Read its resolved hex for the active mode from `colors.json`.
4. For spacing/radius/type/shadow, use only the scale values above.
