# Stria

Stria is a single-file, dependency-free tool for giving any image or gradient a fluted-glass finish in the browser. Think reeded cabinet glass or a corrugated privacy screen: a run of narrow cylindrical ribs that refract what sits behind them and catch the light along each ridge.

A sibling of [Tessera](https://github.com/definegravity/ascii-pattern-generator), built on the same shell.

## Use it

Open `index.html` in any modern browser. That's it. No build step, no dependencies. Images never leave your machine.

## Controls

| Group | Control | What it does |
|---|---|---|
| Source | Gradient / Image | Pick what sits behind the glass |
| Gradient | Presets | Ten starting points; the tile stays lit while the current gradient still matches it |
| Gradient | Linear / Radial / Conic, Angle | Gradient shape and direction (CSS angle semantics) |
| Gradient | Start, Middle, End, Middle stop | Colour stops; the middle stop can be switched off |
| Image | Drop zone | Drop, browse or paste an image |
| Image | Fit inside, Ground | Contain instead of cover, with a fill colour behind |
| Image | Match image size | Set the canvas to the image's own dimensions (capped at 1600) |
| Flutes | Pitch | Width of one rib in pixels |
| Flutes | Width jitter | Let rib widths drift around the pitch, wide to narrow, seeded |
| Flutes | Fillet | Dark seam between ribs, as a percentage of the pitch |
| Flutes | Curvature | Rib profile, from almost flat to a full half-cylinder |
| Flutes | Refraction | How far each rib bends the view: low squeezes, high flips each rib into an inverted strip |
| Flutes | Scatter | Random per-rib shift of what each rib shows, for stepped edges |
| Flutes | Wave | Smooth displacement along the ribs, so straight lines wobble |
| Flutes | Offset | Slide the rib pattern across the canvas |
| Light | Angle, Highlight, Shadow, Gloss | Where the light comes from, how bright the ridge highlight is, how dark the flanks go, how tight the highlight is |
| Light | Seam lines | Sharp bright line on the lit side of each rib junction, dark line opposite |
| Finish | Frost | Blur the source before it passes through the glass |
| Finish | Grain | Seeded per-pixel noise |
| Finish | Fringe | Chromatic split: red and blue refract a little differently |
| Canvas | Width, height | Output dimensions |
| Orientation | Vertical / Horizontal | Which way the ribs run |
| Seed | Seed, Shuffle flutes | Drives rib widths, scatter, wave and grain; Shuffle re-rolls the seed and the flute and light settings |

Every slider has an editable number field next to it.

## Export

Copy the PNG to your clipboard, or download it at 1x or 2x.

## How it works

Ribs are laid out one after another with widths that drift around the pitch: smooth noise over the rib index gives the slow wide-to-narrow drift and a per-rib random term the rougher variation. Each rib is treated as a cylindrical lens. Because every property of a rib depends only on the position across it, Stria solves refraction, lighting, seam lines and the along-rib wave once per column and reuses that lookup for every pixel down the rib; horizontal ribs transpose the bitmap in and out of the same solver. Refraction follows Snell's law through glass with an index of 1.5: the view ray bends toward the rib centre on the curved face and again on the flat back, and the Refraction slider scales how far that displaced ray travels before it meets the source. Lighting is Lambert diffuse plus a Blinn-Phong highlight on the rib's surface normal. Frost is a two-pass separable box blur applied to the source before sampling, and the blurred source is cached so flute and light changes stay instant.
