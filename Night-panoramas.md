# Night panoramas

A Milky Way panorama over a landscape, from shooting to the saved file.

## Shooting

- **Overlap** neighbouring shots by 30–50 %, also between rows.
- **Turn the camera around the lens**, not around yourself. A tripod helps; a panoramic head (one that turns around the lens) helps most, especially for close foreground.
- **Manual everything:** exposure, white balance and focus stay the same for every frame.
- **Tape the zoom ring.** Pointed up, a zoom lens can creep by its own weight. PanoStitch copes with it (see below), but a fixed focal length matches best.
- **Keep the camera level**; a tilted camera bends the horizon (fixable, but less cropping is needed if it is level).
- **Shoot RAW.** RAW files carry the focal length and the time of each shot, which PanoStitch uses for the zenith and the turning sky.
- **Up to the zenith:** frames that show only sky are matched by their **stars**, so they need a few dozen stars each and a good overlap with their neighbours.
- **Shoot the rows quickly.** The sky turns 15° an hour. PanoStitch measures and corrects that, but clouds and other moving things cannot be matched.

## Stitching

1. Night mode on. **Preset → astro / night landscape** (strong denoising, looser matching, spherical projection).
2. For a first try leave **half size** on (left column, **Advanced ▸**): about 4× faster. RAW files are read again at full size when you save above 50 %.
3. **Add…** the RAW files (the order does not matter), then **▶ Run all steps**.
4. Read the status line. Good signs:
   - a **typical pair error** of 1–3 px;
   - *(stars)* pairs counted: sky-only frames were matched by their stars;
   - *the sky turned 14.9°/hour*: close to 15 means the turning sky was measured and corrected;
   - *The zoom changed between the shots (15–17 mm)*: a creeping zoom was found and fitted for each photo.
5. Images marked **UNLINKED** are left out, so they cannot spoil the panorama. See [[Tips and troubleshooting]] if one is missing.

## Shaping the panorama

- **Projection:** *spherical* for most night panoramas; *transverse_cylindrical* for a vertical Milky Way arch; *fisheye* or *tunnel* (sky in the middle, horizon around it) for all-sky views; *little_planet* for the ground in the middle. The manual compares all 14: [Projections](https://github.com/AstroGibbon363/panostitch/blob/v0.4.7/docs/manual_en.md#6-projections).
- **Yaw** chooses what is in the centre (e.g. the Milky Way core). **Pitch** straightens a horizon that bends like a smile or a frown, **Roll** levels a tilted one.
- **Brightness:** **Auto exposure**, or **Exposure (EV)**; night shots often need +1.5 to +4. **Even out** matches the brightness of neighbouring frames.
- **Crop:** **Auto crop** keeps the largest fully covered rectangle (straighten first). **✂ Crop** above the view lets you draw the part to keep; only that part is rendered and saved, which also saves memory.
- **Blend** stays on *smart*: no ghosts of things that moved, no visible joins.

## Saving

- **Output size**: 100 % keeps all the detail; ½ or ¼ is quicker and enough for sharing. Under it, an estimate says how much memory saving needs; it turns orange (⚠) if it doesn't fit.
- **Format**: 16-bit **TIFF** for further editing, **JPEG** to share, **FITS** / **XISF** for astronomy software.
- **Linear (for processing)** saves without the stretch, for Siril, PixInsight or the Post-processing tab; **Stretched (for viewing)** saves the stretched picture. With linear saving, **5 · Stretch** is greyed and **View: As saved** shows the linear data brightened; see [What you see and what you save](Files-and-formats#what-you-see-and-what-you-save).
- **⬇ Save & post-process…** (above the view) saves and opens the result in [[Post-processing]].
- **Save project…** writes a `.panoproj` with all settings and the matches, so nothing has to be matched again.

## A low-noise panorama: stack first, then stitch

Shoot several frames at each position, stack each position in the Star stacking tab and send it here with **⇄ Use in the Stitcher**. See [Star stacking: stacked panorama panels](Star-stacking#stacked-panorama-panels).
