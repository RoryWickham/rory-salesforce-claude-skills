---
description: Process images for a Retail Cloud (PredictSpring) POS tab layout — adds white padding and rounded corners so photos match the native tile aesthetic. Use when building or updating any tab layout (Shop, Clienteling, POS, etc.) and the source images need to be processed before uploading to CMS.
---

# Retail Cloud Tab Tile Image Processor

Generates white-padded, rounded-corner versions of images for use in PredictSpring POS tab layouts. Matches the native inventory tab tile aesthetic: equal visible white border on all outer edges, equal bar between adjacent tiles.

## Background: how PredictSpring renders tile images

- Canvas width: **960px**
- Split cells (`splitVertical`, 50/50): each child is **480px wide**
- Full-width entity cells: **960px wide**
- Cell height comes from the layout JSON
- Output images at **2× logical dimensions** (SCALE=2) so iOS Retina downscaling antialiases the rounded corners smooth
- Display scale = cell_width / image_width = 480/960 = **0.5** for split tiles

## Confirmed working parameters

```
PAD_OUTER = 20   # logical px — outer edges of all tiles; top/bottom of all tiles
PAD_INNER = 10   # logical px — inner edges of splitVertical pairs only
                 # (combined middle bar = PAD_INNER + PAD_INNER = 20px visible)
RADIUS_1X = 15   # logical corner radius
SCALE     = 2    # 2× for Retina
```

At display scale 0.5: `PAD_OUTER` → 20px visible, `PAD_INNER×2` → 20px visible middle bar.

## Step 1 — Understand the layout

Ask the user for one or two layout JSON files:
- **Structure source**: the layout to read cell heights and positions from (can be an NTO reference layout)
- **Image source**: the layout (or the same file) to read the current image URLs from

If two files are provided, use structure from one and image URLs from the other.

Parse the layout to extract:
1. Number of rows and cell type per row (`entity` = full-width, `splitVertical` = two halves)
2. Cell height for each row (from `cell.height`)
3. Image URLs (from `child.fullImageUrl` or `child.firstChild.fullImageUrl` / `child.secondChild.fullImageUrl`)

```python
import json

def find_images(obj, path=''):
    results = []
    if isinstance(obj, dict):
        for k, v in obj.items():
            if k == 'fullImageUrl' and isinstance(v, str) and v and 'blank-cell' not in v:
                results.append((path, v))
            else:
                results.extend(find_images(v, path + '.' + k))
    elif isinstance(obj, list):
        for i, v in enumerate(obj):
            results.extend(find_images(v, path + f'[{i}]'))
    return results
```

## Step 2 — Map cells to tile positions

For each row, determine:

| Row type | Cell width | Left padding | Right padding | Top/Bottom |
|----------|-----------|-------------|--------------|------------|
| `entity` (full-width) | 960px | PAD_OUTER | PAD_OUTER | PAD_OUTER |
| `splitVertical` firstChild | 480px | PAD_OUTER | PAD_INNER | PAD_OUTER |
| `splitVertical` secondChild | 480px | PAD_INNER | PAD_OUTER | PAD_OUTER |

**Critical:** ALL split tile images in a layout must have the **same logical height** as their cell. If two split rows have different cell heights, process each row's images at their respective cell height. A height mismatch causes PredictSpring to scale+crop the image, compressing or eliminating visible padding.

## Step 3 — Get output names

Ask the user what each tile should be named in the output files. Use camelCase (e.g. `productSearch`, `returnsExchanges`, `shopHeader`). These become the filename: `{name}_v{VERSION}.png`.

If the user doesn't care, use descriptive names derived from the original image filenames.

## Step 4 — Download originals

Download each source image to a project subfolder (e.g. `~/claude-projects/<project>/tile-rounding/<tab>-originals/`). Use curl. Name files clearly (e.g. `r0_left.jpg`, `header.png`, `footer.png`).

## Step 5 — Run the processing script

Create `process_<tab>_tiles.py` in the tile-rounding folder. Use this template:

```python
#!/usr/bin/env python3
from PIL import Image, ImageDraw
import os

ORIGINALS_DIR = os.path.join(os.path.dirname(__file__), "<tab>-originals")
PROCESSED_DIR = os.path.join(os.path.dirname(__file__), "<tab>-processed")
os.makedirs(PROCESSED_DIR, exist_ok=True)

SCALE     = 2
PAD_OUTER = 20
PAD_INNER = 10
RADIUS_1X = 15
VERSION   = 1   # bump before each regeneration

CANVAS_W = 960

# Map filename (no ext) → (logical_w, logical_h, output_name, position)
# position: "full" | "left" | "right"
CELL_MAP = {
    # examples — populate from layout analysis:
    # "header":    (CANVAS_W, 400, "shopHeader",   "full"),
    # "r1_left":   (480,      663, "women",         "left"),
    # "r1_right":  (480,      663, "men",           "right"),
    # "footer":    (CANVAS_W, 670, "gameDay",       "full"),
}

def scale_crop_center(img, target_w, target_h):
    src_ar = img.width / img.height
    tgt_ar = target_w / target_h
    if src_ar > tgt_ar:
        new_h = target_h
        new_w = round(img.width * target_h / img.height)
    else:
        new_w = target_w
        new_h = round(img.height * target_w / img.width)
    img = img.resize((new_w, new_h), Image.LANCZOS)
    left = (new_w - target_w) // 2
    top  = (new_h - target_h) // 2
    return img.crop((left, top, left + target_w, top + target_h))

def round_corners(img, radius):
    mask = Image.new("L", img.size, 0)
    draw = ImageDraw.Draw(mask)
    draw.rounded_rectangle([(0, 0), (img.width - 1, img.height - 1)], radius=radius, fill=255)
    img.putalpha(mask)
    return img

def process(filename):
    base = os.path.splitext(filename)[0]
    cfg = CELL_MAP.get(base)
    if not cfg:
        print(f"  SKIP {filename} — no cell mapping")
        return
    log_w, log_h, tile_name, position = cfg

    out_w  = log_w * SCALE
    out_h  = log_h * SCALE
    radius = RADIUS_1X * SCALE

    top    = PAD_OUTER * SCALE
    bottom = PAD_OUTER * SCALE
    if position == "left":
        left  = PAD_OUTER * SCALE
        right = PAD_INNER * SCALE
    elif position == "right":
        left  = PAD_INNER * SCALE
        right = PAD_OUTER * SCALE
    else:  # full
        left  = PAD_OUTER * SCALE
        right = PAD_OUTER * SCALE

    src = os.path.join(ORIGINALS_DIR, filename)
    img = Image.open(src).convert("RGBA")

    photo_w = out_w - left - right
    photo_h = out_h - top - bottom
    photo = scale_crop_center(img, photo_w, photo_h)
    photo = round_corners(photo, radius)

    canvas = Image.new("RGBA", (out_w, out_h), (255, 255, 255, 255))
    canvas.paste(photo, (left, top), photo)

    out_path = os.path.join(PROCESSED_DIR, f"{tile_name}_v{VERSION}.png")
    canvas.convert("RGB").save(out_path, "PNG", optimize=True)
    print(f"  {filename} -> {tile_name}_v{VERSION}.png  [{position}]  {out_w}x{out_h}  L={left} R={right} T={top} B={bottom}")

files = [f for f in os.listdir(ORIGINALS_DIR) if not f.startswith(".")]
print(f"Processing {len(files)} images...")
for f in sorted(files):
    process(f)
print("Done. Processed files in:", PROCESSED_DIR)
```

Run with: `python3 process_<tab>_tiles.py`

## Step 6 — Verify output

Check the console output confirms all tiles processed (no SKIPs). Spot-check one image to confirm white padding and rounded corners are visible. Output files land in `<tab>-processed/` named `{tileName}_v1.png`.

## Step 7 — Iterate

If the user uploads the images and reports a visual issue:

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| Middle vertical bar too thick | Native PS split gap adds to PAD_INNER×2 | Already handled by PAD_INNER=10 (half of PAD_OUTER) |
| Horizontal bars thin/nonexistent | Cell height mismatch OR wrong layout loaded in CMS | Verify all split tile images match cell height exactly; confirm user is loading the correct layout |
| White only on top/bottom, no rounding | Image aspect ratio mismatch with cell | Ensure CELL_MAP height matches layout JSON cell height |
| Choppy corners on iPad | Images generated at 1× | Set SCALE=2 |
| Outer padding too large | PAD_OUTER too high | Reduce; inventory reference is PAD_OUTER=20 |

## Step 8 — Versioning

Before each regeneration, bump `VERSION` in the script. Output filenames include the version: `{tileName}_v2.png`. This allows multiple versions to coexist in CMS and makes it easy to reference the correct image in the layout JSON.

## Gotchas

- **Pillow must be available.** Run `python3 process_<tab>_tiles.py` (not `/usr/bin/python3`).
- **Height mismatch is subtle but critical.** If two split rows in the same layout have different cell heights, process them at their actual cell heights. Don't assume they're the same.
- **NTO layouts may have spacer cells** (small entity cells at ~35px with `blank-cell.png`) between rows. These are not needed if images have correct padding, but can be added to the layout JSON if gaps are still invisible.
- **Always verify correct layout is active in CMS.** A common cause of "literally no change" is editing a different layout version than the one the POS is currently displaying.
- **Cell heights in PredictSpring use sub-pixel values** (e.g. `376.8070395977373px`). Round to nearest integer for CELL_MAP.
