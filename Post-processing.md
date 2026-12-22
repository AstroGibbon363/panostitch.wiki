# Post-processing

The **Post-processing** tab does the last steps on a stack, a panorama or any photo, so you don't need another program for them.

## Getting an image in

- **Open…** (Ctrl+O), type a path and press **Enter**, or drop the file onto the window;
- **✎ Use in Post-processing** in the Star stacking tab;
- **✎ Post-process** or **⬇ Save & post-process…** in the Panorama stitcher.

FITS and XISF are treated as **linear** data and start with an automatic stretch; JPEG, TIFF and PNG as finished images. **Linear data (needs stretching)** switches this by hand.

## The sections, top to bottom

They always run in this order:

| Section | What it does |
|---|---|
| **Turn and crop** | Quarter turns, mirror, rotate by any angle, cut away the empty corners, crop to a shape (3:2, 16:9, 1:1 …). **✂ Crop** above the image draws the frame. |
| **Stretch** (linear data) | Background extraction and colour calibration first, then the stretch: **MTF, automatic** (like Siril's AutoStretch), **MTF, manual**, **Arcsinh** (keeps star colours) or **GHS**. |
| **White balance** | **◎ Sample grey** and drag over something neutral (sky background, a cloud); **Neutral background**; **Temperature** and **Tint**. |
| **Light** | Exposure, contrast, highlights, midtones, shadows, whites, blacks. |
| **Curves** | RGB and each colour. Click to add a point, right-click to remove it. |
| **Colour** | Saturation and vibrance. |
| **Detail** | Noise reduction, colour noise, star reduction, sharpening. |
| **Sky and foreground** | A look of their own for each, through a mask (below). |

The preview works on a copy of at most 2000 px, so it follows the sliders almost at once. Saving processes the full image with exactly the same settings.

## A typical night landscape

1. From a linear stack: leave **MTF, automatic**, add **Background extraction** and **Colour calibration**.
2. **White balance → Neutral background**, then fine-tune **Temperature** and **Tint**.
3. **Light**: lift the **Shadows**, hold back the **Highlights**.
4. Open **Sky and foreground**: **◎ Detect sky** (sky at the top) or **✎ Paint** the mask (left button sky, right button foreground, wheel = brush size). For a circular fisheye pointing up, **◯ Fisheye circle**.
5. Choose **Sky**: some **Noise reduction** and **Star reduction**. Choose **Foreground**: brighter and warmer. **Soft edge** blends the two at the border.
6. Hold **◐ Compare** (or **B**) to see where you started.

## Saving

On the right: **Size** (full, or a longest side such as 2048 px for forums), file name and type, JPEG quality. The line below says how much memory saving needs.

- **Linear (for processing)** saves only the linear steps (turn, crop, background extraction, colour calibration, white balance), for further processing elsewhere. **Stretched (for viewing)** saves everything as shown. An orange line says when the file will hold only the linear steps, because the preview always shows the finished look.
- **Keep settings for the next image** gives several images the same look, e.g. the panels of a panorama.

## Presets

Type a name under the image and **Save** to keep the current look (stretch, white balance, light, curves, colour, detail, sky and foreground). **Preset** applies it to another image. The turn, the crop and the export size are not part of a preset; they belong to one image.

## Shortcuts

| Key | Action |
|---|---|
| Ctrl+O | Open an image |
| Ctrl+S / Ctrl+Shift+S | Save / Save as… |
| B (hold) | Compare with the starting point |
| F | Fit the preview |
| Ctrl+Z, Ctrl+Y | Undo, redo |

All controls: [manual, chapter 9](https://github.com/AstroGibbon363/panostitch/blob/v0.4.7/docs/manual_en.md#9-post-processing).
