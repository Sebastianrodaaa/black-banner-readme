![readme — a banner, a paragraph, the plain truth](docs/screenshots/banner.png)

black-banner-readme is a README template with a banner generator. The banner is a 1280×400 two-tone image: a
pixel-blackletter title, a monospace tagline, and two public-domain engravings dithered to black and white,
dissolving in from the edges. The README skeleton below it is plain, measured and honest: what it is, how it works,
real output, real numbers, and the limits stated up front. It is a style, not a framework. Copy two files and a
folder, and edit one dictionary.

`#readme` `#readme-template` `#github` `#documentation` `#banner` `#dithering` `#public-domain` `#pillow`

[![license](https://img.shields.io/badge/license-MIT-000000?style=flat-square&labelColor=ffffff)](LICENSE)
[![python](https://img.shields.io/badge/python-3.10%2B-000000?style=flat-square&labelColor=ffffff)](scripts/banner.py)
[![size](https://img.shields.io/badge/banner-1280x400-000000?style=flat-square&labelColor=ffffff)](docs/screenshots/banner.png)
[![palette](https://img.shields.io/badge/palette-1--bit-000000?style=flat-square&labelColor=ffffff)](scripts/banner.py)

## What You Get

| file | what it is |
|---|---|
| `README.template.md` | the README skeleton, with a guidance comment on every section |
| `NOTICE.template.md` | credits for art, fonts, data and affiliations |
| `scripts/banner.py` | the banner generator; every setting is in the `BANNER` dictionary at the top |
| `scripts/assets/` | UnifrakturMaguntia (title) and JetBrains Mono (tagline), both SIL OFL 1.1 |
| `docs/art/` | the plates the banner is cut from; this repo's banner uses one Dürer woodcut |

The sections run in this order: banner, lead paragraph, hashtags, badges, hero image, The Problem, Mechanism, The
Demo, Results, Install, Limitations, The Name, Inspirations, License. Results and the hero image are optional for
tools and required for experiments.

## Mechanism

```
 public-domain scan ──▶ crop ──▶ fit 380×400 ──▶ invert ──▶ levels ──▶ fade to centre ──▶ Floyd–Steinberg ─┐
                                                                                                         ├─▶ banner.png
 title    ──▶ UnifrakturMaguntia at 44 px, no antialiasing ──▶ ×4 nearest-neighbour ─────────────────────┤
 tagline  ──▶ JetBrains Mono at 14 px, no antialiasing     ──▶ ×2 nearest-neighbour ─────────────────────┘
```

Each plate is cropped from its source by fractions, fitted to the plate size and inverted so ink lines turn white,
then pushed through a levels curve so fine hatching survives the dither. A gradient fades it to black toward the
centre before Floyd–Steinberg reduces it to one bit. The text is drawn small with no antialiasing and scaled up with
nearest-neighbour, which gives the hard pixel edges of a bitmap face. The text block sits on clean black, centred
vertically.

## Use It

1. Copy `README.template.md` to your project as `README.md`, `NOTICE.template.md` as `NOTICE.md`, and the `scripts/`
   folder as it is.
2. Find one or two public-domain or CC0 engravings that say something about the project. Museum open-access scans
   on [Wikimedia Commons](https://commons.wikimedia.org) work well, because woodcuts and engravings dither cleanly.
   Save them to `docs/art/`.
3. Edit `BANNER` at the top of `scripts/banner.py`:
   ```python
   BANNER = {
       "title": "readme",
       "tagline": ["a banner, a paragraph, the plain truth.", "black · white · public domain"],
       # Crop boxes are fractions of the source image (left, top, right, bottom).
       "left":  {"src": "docs/art/durer_draughtsman_lute.jpg", "crop": (0.04, 0.04, 0.42, 0.62), "invert": True, "levels": (85, 2.2)},
       "right": {"src": "docs/art/durer_draughtsman_lute.jpg", "crop": (0.55, 0.22, 0.95, 0.78), "invert": True, "levels": (85, 2.2)},
       "plate_width": 380,
       "out": "docs/screenshots/banner.png",
   }
   ```
4. Render it, look at it, and adjust the crops and levels:
   ```bash
   uv run --with pillow python scripts/banner.py
   ```
5. Fill in every `{{PLACEHOLDER}}` and delete the guidance comments.

**Tuning.** `levels` is `(black point, gain)`, applied after inversion. Raise the black point when dense hatching
dithers to grey mush; raise the gain when lines come out faint. Set `invert` to `False` for sources that are already
light on dark. Crop tighter when the plate reads as texture rather than a picture: at 380 pixels wide, a face or one
object holds up better than a whole scene. Titles of 6–9 lowercase letters fit best. Blackletter turns some letters
odd (y looks like n), so check that the name still reads.

## Limitations

- **Blackletter is hard to read.** The title is a mood, not a label. The project name must also appear in plain text
  in the lead paragraph.
- **One bit loses detail.** Photographs with soft gradients turn to noise. Line art, woodcuts, engravings and
  high-contrast silhouettes work best.
- **Public domain is your job to check.** Commons lists a license for every file. Use public-domain or CC0 works
  only, and record the source in NOTICE.md.
- **The template assumes evidence.** Sections such as Results and The Demo expect real runs. If there is nothing to
  measure yet, delete them rather than filling them with placeholders.

## The Name

A README is the first picture anyone sees of a project. The banner plates are both halves of Dürer's *Draughtsman
Drawing a Lute* (1525): on the left, the man holding the string to a point on the lute; on the right, the
draughtsman at the frame, marking where the string crosses it. Together they turn an object into a picture, one
dot at a time, which is what a README does.

## Inspirations

- The banners of [shoshin](https://github.com/Sebastianrodaaa/shoshin), [mcp-audit](https://github.com/Sebastianrodaaa/mcp-audit),
  [tripwire](https://github.com/Sebastianrodaaa/tripwire) and [eyecandy-mcp](https://github.com/Sebastianrodaaa/eyecandy-mcp),
  which this template distils.
- [Best-README-Template](https://github.com/othneildrew/Best-README-Template), for the idea of a README as a
  reusable template.

## License

MIT, see [LICENSE](LICENSE). The banner art and fonts are credited in [NOTICE.md](NOTICE.md).
