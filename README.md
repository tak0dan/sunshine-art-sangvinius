# sunshine-art-sangvinius

Artwork of **Sangvinius**, the Sun of [SunshineOS](https://github.com/tak0dan/SunshineOS) that is a child of Ferruginea and replaces its Rust tools with Blood ones where it can.
Identity: red, velvet red and black.

| File | What |
|---|---|
| `logo.svg`, `logo.png` (512), `logo-256.png`, `logo-mono.svg`, `logo-mono.png` | the mark: a blood drop with a velvet fold; every length is a power of the golden ratio |
| `wallpaper-1..5-{3840x2160,1920x1080}.jpg` | 1 velvet drapery, 2 the Gate, 3 orbits, 4 emblem, 5 blood moon |
| `fastfetch.txt` | the logo as truecolor half blocks for fastfetch |
| `palette.json` | hue anchors, the five tonal ramps (50 to 950) and the Sun's colour and accent |

Everything is procedural and deterministic: no stock art, no external service. Regenerate with `tools/make-sangvinius-art.py OUTDIR` from the SunshineOS
repository (Python with Pillow and numpy, `rsvg-convert`, and the design maths). The colour is the seed `#8f1530`; the ramps reuse the Ferruginea machinery
with the anchors crimson, velvet, blood, bright red and a near-black of the velvet hue.

Images: [SunshineOS Image License](LICENSE). The package `sunshine-art-sangvinius` in SunshineOS installs these files.
