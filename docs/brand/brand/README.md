# noradrive brand kit

The logo is the Frozen hard drive: an ice blue hard drive with its lid off, the platter frozen still and a snowflake at its hub. Colours are Snowfield: night, snow, ice and glacier. Open `guide.html` for the visual guide.

## What's inside

- `logo/svg` and `logo/png`: the logo files.
  - `noradrive-icon`: the ice drive on a square canvas with no background. The main logo and app icon.
  - `noradrive-icon-light`: the night drive, for light backgrounds where the ice drive is too pale.
  - `noradrive-symbol`: the ice drive with more space around it. `-dark` is the night drive.
  - `noradrive-lockup`: icon plus the name. Use this wherever there is room. `-white` is for dark backgrounds.
  - `noradrive-stacked`: icon above the name, for square spaces. `-white` is for dark backgrounds.
  - `noradrive-wordmark`: the name alone. `-white` is for dark backgrounds.
  - `noradrive-mono`: one colour, for print, stamps and engraving. `-white` is the same in white.
- `icons`: app icon PNGs from 16 to 1024 px (`icon-` the ice drive, `icon-light-` the night drive, both transparent), `favicon.ico` (16, 32, 48), `favicon.svg`, `apple-touch-icon-180.png`, `android-chrome-192.png` and `-512.png`, `maskable.svg` with 192 and 512 PNGs, `monochrome.svg` and `monochrome-512.png`, and a ready `site.webmanifest`.
- `social`: `github-avatar-500` for the organization, and `banner-1280x640` (dark) and `banner-light-1280x640` for repo social previews and README headers, as SVG and PNG.
- `colors`: `palette.css` (CSS variables, light and dark), `tokens.json`, and `palette.svg` and `palette.png`.

## Quick use

Organization avatar: GitHub, organization Settings, Profile picture, upload `social/github-avatar-500.png`.

Repo social preview: repo Settings, General, Social preview, upload `social/banner-1280x640.png`.

Website `<head>`:

```html
<link rel="icon" href="/favicon.ico" sizes="any">
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="/apple-touch-icon-180.png">
<link rel="manifest" href="/site.webmanifest">
<meta name="theme-color" content="#0E1A26">
```

Every icon, the favicon included, is the same drive with no square behind it. Icons that need a background (`maskable`, the Apple touch icon and the GitHub avatar) use plain white. `maskable` and `monochrome` are cropped to a circle by Android, so the drive sits inside the safe zone with extra room around it.

## Colours

| Name | Hex | Use |
|---|---|---|
| Night | #0E1A26 | Dark backgrounds, text on light |
| Snow | #EAF6FB | Frozen platter, text on dark |
| Ice | #A9D8EA | Drive body |
| Glacier | #6EC1E4 | Status light; accent on dark backgrounds |
| Canvas | #F5FAFC | Light page background |
| Muted | #4E6070 | Secondary text on light (6.2:1 on canvas) |
| Accent light | #1D6F95 | Links and buttons on light (5.3:1 on canvas) |
| Surface dark | #152434 | Cards on dark backgrounds |

Glacier is too light for text on white. On light backgrounds use Accent light for links and buttons.

## Type

The name is always lowercase: "noradrive", one word. The wordmark is Outfit SemiBold (600) with slightly tight spacing; body text is Inter 400 and 600. Both are free on Google Fonts. The logo SVGs have the text turned into outlines, so they need no fonts installed.

## Rules

- Clear space around the drive is a quarter of its width. Smallest sizes: icon 16 px, lockup 120 px wide.
- Keep the drive upright. Don't rotate it, flip it or move the read arm, the snowflake or the status light.
- Use the files as they are: no stretching, outlines, shadows, gradients, or colours outside the palette.
- The drive with no square is the main logo. The old square versions are in `../brand-square`, for places that want a square.
- On dark backgrounds use the icon, the symbol or the `-white` lockup. On light backgrounds use the lockup, or the night drive where the ice drive is too pale.

## Rebuilding

Every SVG and PNG is drawn from one geometry. Re-export PNGs from the SVGs rather than editing them by hand.
