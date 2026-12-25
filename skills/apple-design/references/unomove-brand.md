# UnoMove brand

Every Unomove screen carries the company mark. This file says which asset, where it sits in the
Apple-style layouts, and how it relates to the Unomove house design language. The assets live in
`assets/brand/` next to this skill; `assets/brand/unomove-brand.css` is the brand layer to load
after `assets/apple-style.css`.

## Assets

The canonical set is copied from unoai's `web/static/img/` (the company logo set). Do not edit the
PNGs; recolor, stretch, or redraw none of them.

| File | Size (px) | Surface | Use |
| --- | --- | --- | --- |
| `assets/brand/younuo-logo-horizontal.png` | 3000 × 838 | light | Primary lockup: charcoal mark and "UnoMove" wordmark. Sidebar header, toolbar, sign-in |
| `assets/brand/younuo-logo-horizontal-dark.png` | 3000 × 838 | dark | Same lockup, white recolored for dark mode. Derived from the horizontal asset; geometry unchanged |
| `assets/brand/younuo-logo-stacked.png` | 1400 × 1315 | light | Stacked lockup: gradient mark over the dark wordmark. Large brand surfaces (welcome, about, splash) |
| `assets/brand/younuo-logo-stacked-dark.png` | 1400 × 1315 | dark | Stacked lockup with the white wordmark for dark mode |
| `assets/brand/younuo-mark.png` | 698 × 768 | both | The gradient mark alone: favicon, app icon, or a slot narrower than the lockup |

All five are RGBA PNGs with transparent backgrounds. They are the company's own assets, not Apple's;
`LICENSE` and `NOTICE.md` in this skill cover the upstream text only.

## Placement in the Apple-style layouts

Load `assets/brand/unomove-brand.css` after `assets/apple-style.css` and use the pair below so the
light and dark lockups switch with the system appearance. Never show both at once.

```html
<a class="brand" href="/">
  <img class="brand__logo brand__logo--light" src="brand/younuo-logo-horizontal.png" alt="UnoMove" width="3000" height="838">
  <img class="brand__logo brand__logo--dark" src="brand/younuo-logo-horizontal-dark.png" alt="UnoMove" width="3000" height="838">
</a>
```

- **Wide layout (sidebar):** put the brand in a `.brand-row` at the top of the sidebar, above the
  sidebar rows. Height 28 px at the default text size (`--brand-logo-height`). If the app has a home
  screen, the brand links to it.
- **Narrow layout (toolbar):** the brand sits at the leading end of the toolbar. Do not centre it;
  the centre is for the page title. The floating tab bar never carries the brand.
- **First run and sign-in (onboarding):** the brand at `brand--lg` (64 px, `--brand-logo-height-lg`)
  above the title. This is the one screen where the lockup may stand alone.
- **Favicon and app icon:** `assets/brand/younuo-mark.png` —
  `<link rel="icon" href="brand/younuo-mark.png">`. The mark is the gradient shape; do not put the
  lockup in a 16 px slot.
- **Once per screen.** The brand is a header element, not decoration: it does not repeat inside
  cards, sheets, lists, or empty states.

Sizes are this skill's suggestions (`[suggestion]`); Apple gives no company-logo metric. The 44 px
hit region on `.brand` is Apple's (`buttons.md › Best practices`).

## Clear space and minimums

- **Clear space:** keep at least half the logo's height free on every side — no text, icons,
  separators, or glass edges inside it.
- **Minimum:** 20 px logo height for the horizontal lockup; below that use `younuo-mark.png` alone
  at 16 to 24 px. The stacked lockup's wordmark is unreadable under 48 px height.
- Size by **height** with `width: auto`. Never set both width and height to fixed values.

## Don't

- Do not recolor, outline, add shadows, rotate, or crop the mark. Dark mode uses
  `younuo-logo-horizontal-dark.png`, not a CSS filter.
- Do not place the gradient mark directly on a busy photo; give it a solid or glass surface first
  (`web-build.md › Components` — content-layer surfaces are not glass, so use `--bg-cell`).
- Do not replace the wordmark with type set in the system font.

## Relationship to the Unomove house language

The Unomove house visual language (Song-minimalist, Suzhou-garden: rice-paper surfaces, ink text,
one cinnabar accent) is the company's own token set, defined in unocoding's `ui-rules.md` §8.28
(`house-design-language`). This skill supplies the HIG-grounded structure, accessibility,
typography, and interaction craft on top of it. Two things follow:

- **Structure and behaviour** come from this skill; **brand surface, accent, and typography**
  follow the product's theme module. A product on the house language uses the cinnabar accent and
  rice-paper surface with these components.
- If a product changes the accent away from this skill's `--accent` family, re-run the contrast
  check before delivering:
  `node scripts/contrast.mjs --fg "#ffffff" --bg "<accent-fill>"` and the same for `--accent-text`
  on `--bg-cell` and `--bg-grouped`, in light and dark mode.

## Delivering

In a self-contained HTML artifact, copy the logos beside the HTML (`brand/…`) or inline them as
base64 data URIs; keep the file names and the `alt="UnoMove"` text. `assets/exemplo.html` shows
the brand row in the sidebar and the logo in the narrow toolbar.
