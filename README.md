# Yellowstone Echoes for Omarchy

**Yellowstone Echoes** — Eight native 4K (3840×2160) WPA-gouache & psychedelic screenprint vistas of Yellowstone — an Old Faithful eruption intro, six seamless ambient loops of thermal springs, waterfalls, articulated elk, and Yellowstone Lake, plus one static 4K vista.

▶ **[Watch all 7 animations & 8 vistas live side by side](https://crueber.github.io/omarchy-yellowstone-echoes-theme/)** (click any scene for a native 4K lightbox — or open [`index.html`](index.html) locally)

![Yellowstone Echoes desktop preview](preview.png)

![All 8 scenes of Yellowstone Echoes for Omarchy](screenshots/yellowstone-echoes.webp)

## Scenes

| Wallpaper | Location | Animation |
| --- | --- | --- |
| [1. Old Faithful Eruption at Dusk](backgrounds/1-old-faithful-twilight.webp) | Upper Geyser Basin | [Intro (6s)](backgrounds/intros/1-old-faithful-twilight.mp4) — Opens on a quiet simmering cone beneath unobstructed twilight sky, then Old Faithful erupts with flow-advected boiling water jets, ballistic droplets, billowing rose-gold steam clouds, and rippling runoff pools. |
| [2. Mammoth Hot Springs — Canary Terraces](backgrounds/2-mammoth-canary-terraces.webp) | Mammoth | [Seamless loop (8s)](backgrounds/loops/2-mammoth-canary-terraces.mp4) — Vector flow-map advection and falling water droplets rush continuously over the stepped ivory-and-saffron travertine cascades while volumetric violet-cream steam billows past skeletal trees. |
| [3. Morning Glory Pool](backgrounds/3-morning-glory-pool.webp) | Upper Geyser Basin | [Seamless loop (8s)](backgrounds/loops/3-morning-glory-pool.mp4) — Radial outward flow-map convection visibly wells up from the deep emerald center with concentric shimmering rings, billowing volumetric steam puffs, and rippling reflections across the dark shallows. |
| [4. Tower Fall & Basalt Pinnacles](backgrounds/4-tower-fall-pinnacles.webp) | Tower-Roosevelt | [Seamless loop (8s)](backgrounds/loops/4-tower-fall-pinnacles.mp4) — High-velocity downward flow-map advection plus gravity-accelerated foam and ballistic splash droplets thunder down between volcanic pinnacles into churning rapids and swirling emerald chasm mist. |
| [5. Norris Geyser Basin — Porcelain Twilight](backgrounds/5-norris-porcelain-basin.webp) | Norris | [Seamless loop (8s)](backgrounds/loops/5-norris-porcelain-basin.mp4) — Flow-advected fumaroles and volumetric steam puffs rise organically from all six vents while directional flow-map currents and dancing specular highlights drive the glowing thermal channels forward. |
| [6. Madison River — Cottonwoods & Elk](backgrounds/6-madison-river-elk-dusk.webp) | Madison Junction | [Seamless loop (8s)](backgrounds/loops/6-madison-river-elk-dusk.mp4) — Articulated animated wildlife: the left bull elk gracefully lowers his antlered head to drink (sending expanding concentric ripples across the river) and lifts back up while the right elk raises his head alertly, with live moving inverted reflections and drifting evening mist. |
| [7. Excelsior Crater & Firehole River](backgrounds/7-excelsior-crater-firehole.webp) | Midway Geyser Basin | Static 4K wallpaper — High-resolution 4K WPA-gouache vista of Excelsior Geyser Crater spilling turquoise mineral cascades down travertine cliffs into the Firehole River. |
| [8. Yellowstone Lake — Sedge Bay](backgrounds/8-sedge-bay-yellowstone-lake.webp) | Sedge Bay | [Seamless loop (8s)](backgrounds/loops/8-sedge-bay-yellowstone-lake.mp4) — Placid Yellowstone Lake swells and sunset specular glints roll toward the cove while volumetric sunset clouds glide overhead and distant Steamboat Point steam rises softly over crisp foreground sedge. |

Each animation also has a lightweight `640×360` web preview in [`screenshots/web/`](screenshots/web/).

## Use the theme

Install directly with Omarchy:

```sh
omarchy theme install https://github.com/crueber/omarchy-yellowstone-echoes-theme
omarchy theme set "Yellowstone Echoes"
```

Or from a local clone:

```sh
git clone https://github.com/crueber/omarchy-yellowstone-echoes-theme
cd omarchy-yellowstone-echoes-theme
ln -sT "$PWD" ~/.config/omarchy/themes/yellowstone-echoes
omarchy theme set "Yellowstone Echoes"
```

Cycle between the 8 animated scenes anytime with `Super + Ctrl + Space` or `omarchy theme bg next`. If intros are disabled on your system, enable them with `omarchy theme bg intro enable`.

## Palette

The [color palette](colors.toml) pairs a volcanic obsidian background (`#060a0e`, luminance `0.0029`) with warm travertine ivory foreground (`#f4efe2`, **17.30:1 AAA** contrast) and deep thermal teal-navy selection (`#172d3b`, **12.40:1 AAA**). Accents draw from Grand Prismatic electric turquoise (`#3ee3d8`, 12.47:1), sulfur-marigold (`#ffd25a`, 13.82:1), bacterial-mat vermilion (`#ff8a4c`, 8.50:1), canyon rose (`#ff7a90`, 7.98:1), lodgepole emerald (`#7ae096`, 12.23:1), sapphire pool blue (`#6db6ff`, 9.25:1), geyser-steam lavender (`#cf9bff`, 9.25:1), and travertine ochre (`#c99563`, 7.53:1). The 45° turquoise-to-sulfur-gold active Hyprland border (`rgba(3ee3d8ff) rgba(ffd25aff) 45deg`) echoes Yellowstone’s geothermal pools.

## Note & License

Original AI-assisted WPA-gouache / psychedelic-screenprint artwork was generated with Nano Banana and animated locally at native 4K (`3840×2160`) using a custom compiled C99 + OpenMP procedural VFX engine (dual-phase vector flow-map advection, Gerstner water reflections, ballistic waterfall/geyser particles, volumetric steam/fog puffs, pixel-locked lighting reveals, and articulated wildlife rigging). Theme configuration, documentation, artwork, and showcase code are released under the [MIT License](LICENSE).
