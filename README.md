# Obsidian — a Hermes Agent dashboard theme

Habitable cyberpunk for the [Hermes Agent](https://hermes-agent.nousresearch.com)
web dashboard. Warm charcoal canvas, orange fire, cyan data.

![obsidian theme preview](./screenshots/obsidian.png)

## What's in it

- **Palette** — `#17191e` warm charcoal background, `#e8e6e1` off-white text,
  `#ff7701` orange primary, `#00b8cc` cyan secondary
- **Typography** — [Rubik](https://fonts.google.com/specimen/Rubik) for body
  (rounded, friendly), [Syne](https://fonts.google.com/specimen/Syne) for the
  logo wordmark, JetBrains Mono for code
- **Glass-blur header** with orange active-tab glow
- **Custom robot head** logo mark (inline SVG, no external assets)
- **Decoupled accent system** — pills cyan (status-ish), icons orange
  (attention-ish)
- Flat card surfaces, no fake drop shadows, no atmospheric gradients

## Install

Drop [`obsidian.yaml`](./obsidian.yaml) into your Hermes dashboard themes
directory:

```bash
mkdir -p ~/.hermes/dashboard-themes
curl -o ~/.hermes/dashboard-themes/obsidian.yaml \
  https://raw.githubusercontent.com/TumbleweedLabs/ObsidianHermesTheme/main/obsidian.yaml
```

Restart the gateway (or just refresh if the dashboard is already running —
YAML themes are picked up on page load):

```bash
hermes gateway restart
```

Then select **Obsidian** from the theme switcher in the top-right of the
dashboard.

## Requirements

- Hermes Agent ≥ `0.11.0` (earlier versions may work but aren't tested)
- An internet connection on first load — Rubik / Syne / JetBrains Mono are
  loaded from Google Fonts

## Optional dashboard patches

Two of the theme's visual features require patches to Hermes core files
because they can't be expressed through the theme API alone. The theme works
without these patches; it just skips the corresponding features gracefully
(the CSS rules no-op on selectors that don't exist).

### Logo mark
The robot-head logo needs a `data-logo="hermes"` attribute on the brand
Typography element in `App.tsx`. Without it, the CSS targeting that selector
simply doesn't match and you get the default "Hermes Agent" text treatment.

Add this attribute:

```tsx
// web/src/App.tsx — around the header brand Typography
<Typography
  data-logo="hermes"          // ← add this
  className="font-bold ..."
  style={{ mixBlendMode: "plus-lighter" }}
>
  Hermes
  <br />
  Agent
</Typography>
```

### Status page hero
The "Everything is nominal." headline, status-aware subtitle, and hero action
row are a restructure of `StatusPage.tsx`, not a theme feature. Without the
restructure, the theme's `.hero-*` and `.stat-*` rules no-op and you see
the default status page (which still looks fine in Obsidian colors).

If you want the full Obsidian experience, see the companion patchset (TBD
— will be posted here as a patch file once the upstream Hermes PR lands).

## What the theme overrides

| Category | Touched |
|---|---|
| Palette | bg, mg, fg, warmGlow, noiseOpacity |
| Typography | sans, mono, font URL, size, line-height, tracking |
| Layout | radius, density |
| Color overrides | card, mutedForeground, primary, primaryForeground, ring, destructive, success, warning |
| Component styles | header.background, backdrop.fillerOpacity |
| Custom CSS | ~10 scoped rules for glass blur, nav active state, logo mark, pill recolors, hero classes |

Full details inline as comments in [`obsidian.yaml`](./obsidian.yaml).

## Design decisions

- **Charcoal, not black.** Jet black reads as "terminal" and gets harsh under
  LED lighting. `#17191e` keeps the same mood without the eye strain.
- **Orange as attention, cyan as status.** Two accents that don't compete —
  the orange draws you to what's active, cyan labels what it is. Green was
  retired entirely because it fought the orange for attention.
- **No gradients, no fake depth.** The underlying Hermes design has a lot of
  atmospheric glow and simulated drop shadow. Obsidian strips both —
  everything reads as flat, modern, and direct.
- **Rounded typography.** Rubik's soft corners on every letter keep the
  dark palette from feeling cold. Syne on the wordmark adds just enough
  display-font character to read as branded.

## Credits

Built against the Hermes Agent web dashboard theme API documented at
[hermes-agent.nousresearch.com/docs/user-guide/features/web-dashboard](https://hermes-agent.nousresearch.com/docs/user-guide/features/web-dashboard).

Fonts:
- [Rubik](https://fonts.google.com/specimen/Rubik) — Hubert & Fischer,
  Meir Sadan, Cyreal. OFL.
- [Syne](https://fonts.google.com/specimen/Syne) — Bonjour Monde. OFL.
- [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) —
  JetBrains. OFL.

## License

[MIT](./LICENSE)
