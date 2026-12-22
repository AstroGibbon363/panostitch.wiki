# Star stacking

The **Star stacking (landscape / trails)** tab (Night mode) combines many exposures from a tripod into one image: a low-noise sky with sharp stars over a sharp foreground, or star trails. It does what Sequator does, without the black box: every frame is measured and scored, a chart shows the measures, and a log lists each step and what it did.

## Shooting

- **10–20 or more light frames** (sky shots) with the same focal length, aperture, ISO and exposure. RAW is best.
- **10–20 dark frames** right after, without moving anything: lens cap on, same ISO and exposure time. They remove thermal noise and hot pixels; even a few help a lot at high ISO. Without darks, **Take out hot pixels** (see below) is an emergency measure.
- Optional: **flat frames** (an evenly lit white surface, same focal length and aperture) against vignetting and dust; **bias frames** (shortest exposure, cap on); **flat-dark frames**.
- Optional: one **foreground image** from the same tripod position, at blue hour or as a long, low-ISO exposure. It replaces the noisy stacked ground.

## A Milky Way over a sharp landscape

1. **Preset → Milky Way landscape** (freeze ground, sky detected automatically, distortion correction, light pollution).
2. Highlight **Light frames** → **Add…** (or type a folder into the path box). Add the calibration frames to their groups the same way. Click any entry in the lists to see its options and an explanation.
3. Highlight **Sky region**:
   - **Boundary line**: drag a line along the horizon in the base image view;
   - **Gradient**: the line plus a soft transition;
   - **Irregular mask**: paint the sky (left button) and erase (right button);
   - **◎ Detect sky** paints a first mask. It is a quick start, not the last word: trees and buildings counted as sky get blurred by the alignment.
4. No darks? Leave **Take out hot pixels** (under the light frames, on by default) on: aligning on the stars would turn every hot pixel into a short red, green or blue streak. What stays at the same place in most frames is taken out of every frame; the log says how many.
5. **◐ Quick preview** (Ctrl+P): a fast result from up to 10 frames, nothing saved.
6. Open the **Frame report**: the chart shows at once which frames are worse (clouds, dew, wind, a bumped tripod). Click a frame to exclude or include it.
7. Check the **Save as** row (name, type, folder) and the space estimate under it, then **▶ Start** (Ctrl+Enter).
8. Adjust the post-processing on the right; it applies at once. **⬇ Save result…** saves again with the new settings.

### Composition

| Composition | Use |
|---|---|
| **Align stars → Freeze ground** | Aligns only the sky, so sky and foreground both stay sharp. Needs a sky region and at least 4 frames. The usual choice for landscapes. |
| **Align stars → Select best pixels** | Aligns on the stars and drops outliers (planes, satellites). When the foreground doesn't matter. |
| **Align stars → Accumulation** | Plain average of the aligned frames. |
| **Align stars → Align only** | Just writes the aligned frames, for another program. |
| **Star trails** | No alignment; see below. |

### Useful settings (under Advanced ▸)

- **Frame rejection** leaves out frames clearly worse than the typical one.
- **Reduce distor. effects** corrects the lens distortion that leaves short trails in the corners of long sequences (**Auto**, **Lens**, **Complex**).
- **Reduce dynamic noises** removes hot pixels when you have no darks.
- **Normalisation** (light frames) brings every frame to the base frame's sky: *Additive* for a background that changes (light pollution, the Moon, twilight), *Multiplicative* for other exposures or nights, *Additive with scaling* as Siril does for rejection.
- **Remove each frame's gradient** takes out a gradient that changes from frame to frame (light pollution moving with the night) before stacking, which the stacked image could no longer lose.
- **RAW conversion → half size**: 4× fewer pixels, much faster, for trying things out.
- **Merge 4 pixels**: adds up 2×2 pixels, brighter and less noisy at half the size.

### Post-processing in the tab

On the right: **Background extraction** (gradients from light pollution, moonlight, vignetting; for all-sky frames the flexible **RBF** model, a **Strength** that keeps more of a large nebula, and **Fisheye: inside the image circle only** for circular fisheyes), **Color calibration** (auto: neutral background, white stars), **Reduce colour noise**, **Light pollution**, **Enhance star light**, **Auto brightness**, **High dynamic range** and the **Tone** curve (sRGB, MTF, Arcsinh, GHS). For more, **✎ Use in Post-processing**.

**Linear (for processing)** saves the light as measured, for Siril, PixInsight or the Post-processing tab (use FITS, XISF or TIFF). **Stretched (for viewing)** saves the stretched image. With linear saving, High dynamic range, Tone and Color space are greyed (they shape only a stretched file), and **View: As saved** shows the linear result brightened for the screen; a line under the result says what the file will hold.

## Filters and narrowband (mono cameras)

A mono camera takes the colour through filters: L, R, G, B, or Hα, OIII and SII.

1. **Preset → Narrowband / mono (telescope)**.
2. Add the whole night as light frames (a folder works). Darks, flats and bias go to their groups by their FITS header or file name, and each frame gets its filter from the header (FILTER) or the name (…_OIII_…). A line per filter under the input list shows its frames and where its flats and darks come from (**Auto**, **Own**, **Shared**, another filter's, or **None**). A filter wheel that writes only its position (*FILTER = '1'*) gets an orange line where you choose the filter once.
3. **▶ Start** stacks each filter, aligns the stacks on their stars and cuts them to the area they all cover.
4. **Combine the filters** (right): **Palette** SHO, HOO, HSO, HOS, OHS, RGB, LRGB, HaRGB or HaLRGB; **Even out the filters' levels**, a **Strength** per filter, **Reduce green** and **Reduce magenta**. Every change shows at once, without stacking again.

Each filter's stack is saved too (*name_Ha.fits*, *name_OIII.fits* …). Stacks made elsewhere are combined in [[Post-processing]] (**Combine channels**).

## Star trails

1. **Preset → Star trails**, add the frames, set a sky region if there is a foreground.
2. **Fill gaps between frames** fills the short breaks of the camera's interval along the measured star motion: continuous lines instead of dashes.
3. **Trail fade**: **Fade in** (Sequator's motion effect), **Fade out** or **Both ends** (comet-like).
4. **▶ Start**.

## Stacked panorama panels

A low-noise Milky Way panorama: shoot several frames at each panorama position, with overlap between the positions.

1. Stack the frames of the first position (**▶ Start**), then **⇄ Use in the Stitcher (panorama panel)**.
2. Replace the light frames with the next position's, give the output a new name, **▶ Start**, **⇄ Use in the Stitcher** again, and so on.
3. In the Panorama stitcher tab, **▶ Run all steps** joins the panels.

Save every panel as `.tif` with the same post-processing, so their brightness and colours match.

## Projects and the command line

**Save project…** writes a `.stackproj` with the file lists, the sky region and every setting.

`panocli stack` (next to the program; `panostack` is the same) runs the same stacking from a terminal; `panocli stack --help` lists the options. `panocli run night.stackproj` stacks a project saved in the window.

```
panocli stack --preset milky-way --darks darks/ -o night.tif lights/
panocli stack --mode trails --fade in --fill-gaps --auto-sky -o trails.jpg lights/
panocli stack --preset narrowband --darks darks/ --flats flats/ -o m16.fits lights/
panocli stack --preview lights/        # quick check, nothing saved
```

All controls: [manual, chapter 8](https://github.com/AstroGibbon363/panostitch/blob/v0.5/docs/manual_en.md#8-star-stacking).
