# CLAUDE

# CLAUDE

# CLAUDE.md

@design-system/SKILL.md
@design-system/tokens/colors.json
@design-system/tokens/typography.json
@design-system/tokens/spacing.json
@design-system/tokens/effects.json

> Root instructions for Claude Code. **Read this before every task.**
> 

## Project: MAG / My Masterise

This repo uses a **Figma-sourced design system**. All UI work must go through it.

### ⛔ Figma workflow — mandatory before building any screen

**Every screen must be fetched individually from Figma before writing a single line of code.**

Rules — no exceptions:

1. **Never use a summary/overview frame** (a frame containing multiple screens) as the design source. Its `get_design_context` response will be too large to read fully and visual details will be lost.
2. **Always fetch each screen by its own node ID** using `get_design_context` or `get_screenshot` with `enableBase64Response: true`.
3. **If `get_design_context` response is truncated or too large**: do NOT guess or infer from partial output. Immediately fall back to `get_screenshot` for that specific node instead.
4. **Never fill in missing visual details by assumption** — background color, input style, button position, pattern images, layout alignment must all come from Figma, not from spec text or memory.
5. When the user provides a Figma URL, extract the `node-id` and fetch that exact node. If the node turns out to be a multi-screen frame, identify child screen nodes and fetch each one individually.

---

### ⛔ Before writing any UI / styling code

1. **Every HTML file must load `base.css` as the first stylesheet — no exceptions:**
    
    ```html
    <link rel="stylesheet" href="../design-system/base.css">
    ```
    
    This file provides: SVN-Cera font, Material Symbols, all CSS tokens, base reset.
    **Do NOT redeclare any token, font, or reset that `base.css` already defines.**
    
2. **Read `design-system/SKILL.md` first.** It holds the hard rules and a quick token reference.
3. **Resolve exact values from `design-system/tokens/*.json`** — never from memory:
    - `tokens/colors.json` — primitives + semantic colors (2 brand modes)
    - `tokens/typography.json` — font sizes, line heights, text styles
    - `tokens/spacing.json` — spacing + radius scales
    - `tokens/effects.json` — shadows
4. **Look up the doc for every component or pattern you are about to build:**
    - Check `design-system/components/<name>.md` for atomic elements (Button, Label, TextField…)
    - Check `design-system/patterns/<name>.md` for layout patterns (Header, MenuNavigation, ButtonBarSticky, Tabbar…)
    - **If a doc exists, read it before writing a single line of code for that element.**
    - The doc’s rules override your assumptions — no exceptions.
    - If no doc exists yet, follow the general token rules and note what’s missing.

### Non-negotiable rules

- **Use semantic tokens, not raw hex.** `bg/brand-primary`, `text/primary`, `border/enable`, etc.
Primitives (`color/ink/...`, `color/mag-group/...`) are the palette — not for direct use in components.
- **Brand color is mode-aware.** Default mode is **Brand MAG HRM** (brown `#876C47`).
The alternate mode **Brand MOM** swaps brand to indigo `#1E1464`. Wire brand through the active mode;
never hardcode one brand hex.
- **Spacing px ∈ {0, 2, 4, 8, 12, 16, 20, 24, 28, 32, 40}.** Radius px ∈ {8, 12}. Nothing else.
- **Typography:** single family `SVN-Cera`, weights `Regular` / `Bold` only. Use named styles H1–H6 and
Text LG / Base / SM / ESM. See font rules below.
- **Shadows:** only `small`, `large`, `none`. Do not invent shadow values.
- **Dividers:** use `bg/divider-grey` token — never substitute a shadow where a divider is specified.
- **If a token doesn’t exist, stop and say so.** Do not invent a value to fill the gap.

### Font rules — SVN-Cera (enforced by base.css)

`base.css` loads SVN-Cera and sets it on `body`, `input`, `button`, `select`, `textarea`.

- **Do NOT declare `@font-face` or `font-family` manually** — `base.css` already does this.
- **Do NOT use system fonts** (`apple-system`, `BlinkMacSystemFont`, `Arial`, `Inter`, etc.) anywhere.
- Only 2 weights are valid: `400` (Regular) and `700` (Bold). No `500`, `600`, or other intermediates.
- Use typography utility classes when possible: `.h1`–`.h6`, `.text-lg-bold`, `.text-base-regular`, `.text-sm-bold`, `.text-esm-regular`, etc.

### Icon rules — Material Symbols (enforced by base.css)

`base.css` imports Material Symbols Outlined from Google CDN and sets base styles on `.material-symbols-outlined`.

**Usage:**

```html
<span class="material-symbols-outlined">arrow_back_ios</span>
```

**Common icon names used in this design system:**

| UI element | Icon name |
| --- | --- |
| Back button | `arrow_back_ios` |
| Eye / password reveal | `remove_red_eye` |
| Notification bell | `notifications` |
| QR scanner | `qr_code_scanner` |
| Home tab | *(Masterise logo — use SVG asset, not Material)* |
| News tab | `article` |
| Account tab | `account_circle` |
| Clock / time | `access_time` |
| Search | `search` |
| Add / plus | `add` |
| Check / success | `check_circle` |
| Close | `close` |
| Error | `error` |
| Calendar | `calendar_today` |
| Menu | `menu` |

**Rules:**
- Do NOT hand-draw `<svg>` paths for any icon that exists in Material Symbols.
- Do NOT use emoji as icons.
- Do NOT use a different icon library (Heroicons, Feather, Font Awesome, etc.).
- Size icons by setting `font-size` on the `<span>`, not `width`/`height`.
- Color icons via `color: inherit` or a specific `--text-*` token, never hardcoded hex.
- The Masterise logo (tab 1 in Menu Navigation) is an SVG asset — it is the only exception to the Material Symbols rule.

---

### Divider vs Shadow — hard rule

Pattern docs specify exactly which separator to use. Never substitute one for the other:

| Pattern | Separator | Correct CSS |
| --- | --- | --- |
| `button-bar-sticky.md` | Top divider | `border-top: 1px solid var(--bg-divider-grey)` |
| `menu-navigation.md` | Top divider | `border-top: 1px solid var(--bg-divider-grey)` |
| Cards, sections | Shadow | `box-shadow: var(--shadow-small)` |

If the pattern doc says “divider”, use `border-top` with `--bg-divider-grey`.
If it says “shadow”, use the shadow token.
**Never apply `box-shadow` to a component whose doc specifies a divider.**

### Workflow for a styling task

```
1. open design-system/SKILL.md                      → rules + quick reference
2. open the relevant component or pattern .md        → exact spec for what you're building
3. open the relevant tokens/*.json                   → exact values
4. pick active brand mode (default magHrm)
5. map each UI role → semantic token → resolved value for that mode
6. implement using only scale values for spacing / radius / type / shadow
7. verify: SVN-Cera declared? divider vs shadow correct? icons from Material Symbols?
```

---

## HTML Output Structure

### Folder Convention

**Always follow this structure for new HTML files:**

| Folder | Purpose | Contains |
| --- | --- | --- |
| `src/` | **Application pages** (user-facing screens) | nhan-su.html, them-nhan-su.html, etc. |
| `demo/` | **Design system showcase** (component/pattern examples) | demo pages for design tokens, patterns |
| `design-system/` | **Design tokens only — NO HTML files** | base.css, tokens/, components/, patterns/ |

**Rule:** Never place `.html` files in `design-system/` — it’s for design spec only.

### CSS Path Setup

Since `src/` is one level deep, reference base.css with **relative path**:

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
  <title>Page Title</title>
  <!-- src/ → ../design-system/base.css -->
  <link rel="stylesheet" href="../design-system/base.css">
</head>
<body>
  <!-- content -->
</body>
</html>
```

### Local Dev Server (Required for CSS to load)

Since HTML in `src/` can’t reach `/design-system/base.css` with absolute paths, **run a local server from project root**:

**Option A — Python 3 (easiest):**

```bash
cd /Users/om-thanhbui8-m3/Downloads/claude/mag-hrm
python3 -m http.server 8000
```

Then visit: `http://localhost:8000/src/nhan-su.html`

**Option B — Node.js:**

```bash
cd /Users/om-thanhbui8-m3/Downloads/claude/mag-hrm
npx http-server . -p 8000
```

**Option C — Live Server (VS Code extension):**
Right-click `src/nhan-su.html` → “Open with Live Server”

### HTML Template for Claude

When generating new pages, use this template:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
  <title>Page Title — MAG HRM</title>
  <link rel="stylesheet" href="../design-system/base.css">
  <style>
    /* Your CSS here — follow design system rules */
  </style>
</head>
<body>
  <!-- Your HTML here -->
</body>
</html>
```

---

### Source of truth

Tokens are generated from Figma file `MAG / My Masterise [Internal]`
(collections `Primitives` + `Tokens (Semantics)`). If Figma changes, regenerate the JSON —
do not hand-edit values to drift from Figma.