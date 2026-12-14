# Screenshots

Project screenshots live in this folder. The homepage loads the `_thumb` version of each image;
the full-size original is kept alongside it for reference.

| Project    | Original (full size)  | Used on the page                 |
|------------|-----------------------|----------------------------------|
| Lemmix VR  | `lemmix_vr.png`       | `lemmix_vr_thumb.png` (1280 px)  |
| Lemmix VR (icon) | `lemmix_vr_logo.jpeg` | `lemmix_vr_logo.png` (256 px, transparent) |
| LateralAI  | `lateralAI_screenshot.png` | `lateralai_thumb.png` (1280x720) |
| LateralAI (icon) | `lateralAI_logo.png`  | `lateralai_logo_thumb.png` (256 px) |
| Stream Frame | `streamframe_screenshot.png` | `streamframe_thumb.png` (1280x720) |
| Stream Frame (icon) | `streamframe_logo.jpeg` | `streamframe_logo_thumb.png` (256 px) |
| Dune Hybrid | `dune_screenshot.png` | `dune_thumb.png` (1280x720) |
| Dune Hybrid (icon) | `dune_icon.png` | `dune_icon_thumb.png` (256 px) |
| VPinball VR | `vpinball_vr_hero.png` + `vpinball_vr_logo_text.png` | `vpinball_vr_thumb.png` (1280x720) |
| VPinball VR (icon) | `vpinball_vr_logo.png` | `vpinball_vr_logo_thumb.png` (256 px, transparent) |
| CitraVR | `citravr_hero.png` + `citravr_logo_text.png` | `citravr_thumb.png` (1280x720) |
| CitraVR (icon) | `icon.png` from the Steam library art | `citravr_logo_thumb.png` (256 px, transparent) |
| ARMSX2 VR | `armsx2_vr_hero.png` + `armsx2_vr_logo_text.png` | `armsx2_vr_thumb.png` (1280x720) |
| ARMSX2 VR (icon) | `icon.png` from the Steam library art | `armsx2_vr_logo_thumb.png` (256 px, transparent) |
| Privateer 2 VR | `privateer2_vr_hero.jpg` (installer banner) | `privateer2_vr_thumb.jpg` (1280x720) |
| Privateer 2 VR (icon) | `privateer2_vr_icon.png` (installer icon) | `privateer2_vr_logo_thumb.png` (256 px, transparent) |
| Syndicate Wars VR | `syndicate_vr_hero.jpg` (launcher banner) | `syndicate_vr_thumb.jpg` (1280x720) |
| Syndicate Wars VR (icon) | `syndicate_vr_icon.png` (launcher icon) | `syndicate_vr_logo_thumb.png` (256 px, transparent) |

The Lemmix VR title icon is the app logo with its white background removed (flood-filled from the
edges) and cropped to the icon, so it sits cleanly on the dark tile. The LateralAI logo is already a
rounded app icon with transparent corners, so it is only resized. The Stream Frame icon is a square
crop of the headset from the full logo (leaving out the wordmark), on its own dark background; the
tile's rounded corners frame it. The Visual Pinball logo already has a transparent background, so it is
trimmed to the ball, centred on a square canvas and resized. The Dune Hybrid screenshot is already
16:9 and its icon already square, so both are only resized.

To regenerate a thumbnail from an original (1280 px wide, 256-color palette, well suited to pixel art):

```sh
python3 -c "
from PIL import Image
im = Image.open('lemmix_vr.png').convert('RGB')
im = im.resize((1280, round(im.height * 1280 / im.width)), Image.LANCZOS)
im.quantize(256, dither=Image.Dither.NONE).save('lemmix_vr_thumb.png', optimize=True)
"
```

For a UI screenshot, keep the full color range instead and crop to an exact 16:9 frame before
resizing, so nothing is cut off by the tile's `object-fit: cover`:

```sh
python3 -c "
from PIL import Image
im = Image.open('lateralAI_screenshot.png').convert('RGB')
w, h = im.size
tw = round(h * 16 / 9)
left = (w - tw) // 2
im.crop((left, 0, left + tw, h)).resize((1280, 720), Image.LANCZOS).save('lateralai_thumb.png', optimize=True)
"
```

The Stream Frame screenshot is wider than 16:9, so instead of cropping off the outer service tiles
it is padded to 16:9: the top edge row is stretched upward and the bottom is filled with the page's
background colour.

```sh
python3 -c "
from PIL import Image
im = Image.open('streamframe_screenshot.png').convert('RGB')
w, h = im.size
th = round(w * 9 / 16)
top = (th - h) // 2
out = Image.new('RGB', (w, th), im.getpixel((w // 2, h - 1)))
out.paste(im.crop((0, 0, w, 1)).resize((w, top)), (0, 0))
out.paste(im, (0, top))
out.resize((1280, 720), Image.LANCZOS).save('streamframe_thumb.png', optimize=True)
"
```

The VPinball VR image is not a screenshot: it is built from the Steam library art that the
Steam Frame install package uses (`Doc/steam-frame-build/library-art/` in the fork), the same way
the Steam library shows it. The left 16:9 part of the hero background (without the ball) gets the
"Visual Pinball / Steam Frame Edition" logo centred on top:

```sh
python3 -c "
from PIL import Image
hero = Image.open('vpinball_vr_hero.png').convert('RGB')
logo = Image.open('vpinball_vr_logo_text.png').convert('RGBA')
h = hero.height
bg = hero.crop((0, 0, round(h * 16 / 9), h)).resize((1280, 720), Image.LANCZOS)
lw = 1000
logo = logo.resize((lw, round(logo.height * lw / logo.width)), Image.LANCZOS)
bg.paste(logo, ((1280 - lw) // 2, (720 - logo.height) // 2), logo)
bg.save('vpinball_vr_thumb.png', optimize=True)
"
```

The CitraVR image is built the same way, from the Steam library art in its fork
(`steam-frame/library-art/`): `hero.png` and `logo.png` are kept here as `citravr_hero.png` and
`citravr_logo_text.png`, and the same script with those file names gives `citravr_thumb.png`. The
title icon is the library art's `icon.png` (already 256 px with rounded transparent corners), unchanged.

The ARMSX2 VR image comes from the Steam library art in its repository (`assets/steam/`, the Alpha
version with the ALPHA badge): `hero.png` and `logo.png` are kept here as `armsx2_vr_hero.png` and
`armsx2_vr_logo_text.png`. The hero is only 1920x620 and its light-gun window starts at x = 900, so
instead of the left 16:9 part, the empty 880 px on the left are cropped to 16:9 around the middle,
then the logo goes on top as above:

```sh
python3 -c "
from PIL import Image
hero = Image.open('armsx2_vr_hero.png').convert('RGB')
logo = Image.open('armsx2_vr_logo_text.png').convert('RGBA')
w = 880
h = round(w * 9 / 16)
top = (hero.height - h) // 2
bg = hero.crop((0, top, w, top + h)).resize((1280, 720), Image.LANCZOS)
lw = 1000
logo = logo.resize((lw, round(logo.height * lw / logo.width)), Image.LANCZOS)
bg.paste(logo, ((1280 - lw) // 2, (720 - logo.height) // 2), logo)
bg.save('armsx2_vr_thumb.png', optimize=True)
"
```

The title icon is the library art's `icon.png`, unchanged. When the project leaves Alpha, the same
files from `assets/steam-final/` (without the badge) can replace these.

The Privateer 2 VR image comes from the installer artwork in its repository, built by
`scripts/make_installer_art.py` from the game's Steam library art: `installer/ui/hero.jpg` (a
1520x520 banner with the logo and VR MOD badge already on it) is kept here as
`privateer2_vr_hero.jpg`, and its left 16:9 part, which holds the whole logo and badge, is used:

```sh
python3 -c "
from PIL import Image
hero = Image.open('privateer2_vr_hero.jpg').convert('RGB')
h = hero.height
hero.crop((0, 0, round(h * 16 / 9), h)).resize((1280, 720), Image.LANCZOS).save('privateer2_vr_thumb.jpg', quality=88)
"
```

The title icon is the installer's `installer/icon.png` (512 px, rounded transparent corners, VR
badge), kept as `privateer2_vr_icon.png` and resized to 256 px.

The Syndicate Wars VR image comes from the launcher artwork in its repository (`vr/core` branch):
`launcher/assets/hero.jpg` (a 1520x520 banner with the logo on the left and the chrome face from the
game's cover art on the right) is kept here as `syndicate_vr_hero.jpg`. The left 16:9 part would cut
the face off, so the whole banner is padded to 16:9 instead: its top and bottom 90 px fade into the
banner's background colour, which fills the rest:

```sh
python3 -c "
from PIL import Image
hero = Image.open('syndicate_vr_hero.jpg').convert('RGB')
w, h = hero.size
bg = hero.getpixel((5, h // 2))
th = round(w * 9 / 16)
fade = 90
mask = Image.new('L', (w, h), 255)
for y in range(h):
    d = min(y, h - 1 - y)
    if d < fade:
        mask.paste(round(255 * (d / fade) ** 1.5), (0, y, w, y + 1))
out = Image.new('RGB', (w, th), bg)
out.paste(hero, (0, (th - h) // 2), mask)
out.resize((1280, 720), Image.LANCZOS).save('syndicate_vr_thumb.jpg', quality=88)
"
```

The title icon is the launcher's `launcher/assets/icon.png` (512 px, rounded transparent corners),
kept as `syndicate_vr_icon.png` and resized to 256 px.

If the thumbnail file is missing, the tile shows a "Screenshot coming soon" placeholder instead.
