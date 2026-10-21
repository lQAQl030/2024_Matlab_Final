# Image Collage Maker (MATLAB App Designer)

![MATLAB](https://img.shields.io/badge/MATLAB-App%20Designer-orange)
![Image Processing Toolbox](https://img.shields.io/badge/Toolbox-Image%20Processing-blue)

A GUI application for composing a photo collage from multiple images. Images are positioned, resized and layered on a canvas with a live, WYSIWYG preview, and the finished collage can be exported as an image file.

Final project for MATLAB Programming at NYCU (Fall 2024).

---

## Screenshots

| Editing a collage | Exported result |
| --- | --- |
| ![GUI](P5_110704010_gui.jpg) | ![Collage output](P5_110704010_out.jpg) |

---

## Features

### Image list management
- **Add** images through a file dialog that only accepts valid image formats
- **Delete** images from the collage
- **Up / Down** buttons to reorder the list, which controls the drawing (layering) order
- The selected image is highlighted on the canvas with a colored bounding box

### Per-image editing
- **Position** (top-left corner) and **size** (width and height, independent of the source image's size)
- **Rotation** in degrees
- **Frame** — an extra border of configurable width around the image
- **Cropping** with a user-defined rectangle
<!-- TODO: keep only the editing features you implemented, and add any extras -->

### Live preview and export
- Changing any value immediately redraws the collage, and an **Update** button forces a full redraw
- **Save Collage** exports the result through a save dialog

---

## How It Works

- **Structured image data.** Each source image is stored in a struct together with all of its editing parameters. Default values are assigned when an image is added.
- **Non-destructive editing.** Source images are never modified. On every redraw, an edited copy of each image is generated with `imresize`, `imcrop` and `imrotate`, then composited onto a blank RGB canvas in list order.
- **Edge clipping.** Any part of an edited image that falls outside the canvas is cropped before it is copied, so images can be placed partly outside the collage safely.
- **Rotation masking.** `imrotate` fills the corners of a rotated image with black background pixels. To avoid copying them, a binary mask of the same size is rotated by the same angle and used as a logical mask, so only real image pixels are written to the collage.
- **Single update path.** All edit controls call one shared `update_output` function from their `ValueChanged` callbacks, keeping the preview logic in one place.

---

## Getting Started

**Requirements:** MATLAB with the Image Processing Toolbox.

1. Clone or download this repository.
2. Open `P5_110704010.mlapp` in MATLAB App Designer.
3. Click **Run**.

---

## Author

**Ricky Chou** · [@RickyChou030](https://github.com/RickyChou030)
