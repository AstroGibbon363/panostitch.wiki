# Night panoramas

A Milky Way panorama over a landscape, from shooting to the saved file.

## Shooting

- **Overlap** neighbouring shots by 30–50 %, also between rows.
- **Turn the camera around the lens**, not around yourself. A tripod helps; a panoramic head (one that turns around the lens) helps most, especially for close foreground.
- **Manual everything:** exposure, white balance and focus stay the same for every frame.
- **Tape the zoom ring.** Pointed up, a zoom lens can creep by its own weight. PanoStitch copes with it (see below), but a fixed focal length matches best.
- **Keep the camera level**; a tilted camera bends the horizon (fixable, but less cropping is needed if it is level).
- **Shoot RAW.** RAW files carry the focal length and the time of each shot, which PanoStitch uses for the zenith and the turning sky.
- **Up to the zenith:** frames that show only sky are matched by their **stars** and found on a star catalogue (plate solving), so they need a few dozen stars each and a good overlap with their neighbours.
- **Shoot the rows quickly.** The sky turns 15° an hour. PanoStitch measures and corrects that, but clouds and other moving things cannot be matched.

## Stitching

1. Night mode on. **Preset → astro / night landscape** (strong denoising, looser matching, spherical projection).
2. For a first try leave **half size** on (left column, **Advanced ▸**): about 4× faster. RAW files are read again at full size when you save above 50 %.
3. **Add…** the RAW files (the order does not matter), then **▶ Run all steps**.
4. Read the status line. Good signs:
   - a **typical pair error** of 1–3 px;
   - *(stars)* pairs counted: sky-only frames were matched by their stars;
   - photos marked **★** in the image list were found on the star catalogue (**plate solve photos of the sky**, on by default). Two such photos are linked by the stars they share, even where the matching failed;
   - *the sky turned 14.9°/hour*: close to 15 means the turning sky was measured and corrected;
   - *The zoom changed between the shots (15–17 mm)*: a creeping zoom was found and fitted for each photo.
5. Images marked **UNLINKED** are left out, so they cannot spoil the panorama. See [[Tips and troubleshooting]] if one is missing; **✚ Control points…** (Matching panel) lets you link a pair by hand.

## Cleaning the photos first

Under the image list (Night mode):

- **Pre-edit photos:** exposure and white balance (**Temperature**, **Tint**) before stitching, as in a raw converter: for all photos, or for groups (**✚ Group from selection**, or **Groups by rows**: one group per row of the panorama, so the horizon rows can get another exposure than the zenith). **Apply to N photos** applies them.
- **Take out hot pixels:** the sensor's pixels that stick out at the same place in at least half of the photos. The stars move between the photos, so they stay.
- **Satellite and aircraft trails:** **Find trails** lists the trails in every photo; each can be switched off (check box) or deleted (**✖**). **✎ Draw a trail** adds one the search missed: drag along it on the photo; **Width (px)** sets how wide a band is painted over. **View fixed** shows the photo as it goes into the panorama. Trails are painted over with the sky beside them, and where another photo shows the same place, the panorama takes it from there, with the real stars. Very faint trails, and the dashed trails of planes with blinking lights, can be missed in part: draw those.

## Shaping the panorama

- **Projection:** *spherical* for most night panoramas; *transverse_cylindrical* for a vertical Milky Way arch; *fisheye*, *stereographic* or *tunnel* (sky in the middle, horizon around it) for all-sky views; *little_planet* for the ground in the middle. The manual compares all 14: [Projections](https://github.com/AstroGibbon363/panostitch/blob/v0.5/docs/manual_en.md#6-projections).
- **The horizon:** **⟷ Auto horizon** finds it and sets pitch and roll; **✎ Horizon by hand**: click two or more points along it (two for a straight, tilted horizon), then **✔ Level horizon**; **⊙ Centre a point** turns a clicked point to the middle of the view. By hand: **Yaw** chooses what is in the centre (e.g. the Milky Way core), **Pitch** straightens a horizon that bends like a smile or a frown, **Roll** levels a tilted one.
- **Brightness:** **Auto exposure**, or **Exposure (EV)**; night shots often need +1.5 to +4.
- **Even sky:** **◌ Vignetting** measures the darker corners of the photos where they overlap and takes them out, so no bands show where the photos meet. **Gradients per photo** (on by default) also takes out a gradient that differs from photo to photo (a town, the dawn, the moon on one side). For night skies, use these rather than **Even out**.
- **⊕ Sky grid** (above the view) draws the sky's coordinates over the panorama from the plate-solved photos. **▾** chooses what it shows: RA / Dec, an altitude / azimuth grid with the compass directions, constellation lines, names and borders, names of stars and objects. It's drawn on the view only, not saved.
- **✐ Source masks** (above the view): where the blend took the wrong photo (a person who walked through, a branch that moved), Shift+click picks a photo and you paint where it must be used.
- **Crop:** **Auto crop** keeps the largest fully covered rectangle (straighten first). **✂ Crop** above the view lets you draw the part to keep; only that part is rendered and saved, which also saves memory. **◧ Fill empty areas** fills the empty corners with made-up sky and ground instead. An orange line warns that the filled parts aren't real sky, and a FITS or XISF file gets no sky coordinates while it's on.
- **Blend** (**Advanced**) stays on *smart*: no ghosts of things that moved, no visible joins.

## Saving

- **Output size**: 100 % keeps all the detail; ½ or ¼ is quicker and enough for sharing, and less noisy too (each pixel is the average of the photo pixels it covers). Under it, an estimate says how much memory saving needs; it turns orange (⚠) if it doesn't fit. Another orange line says when parts of the panorama would be **enlarged** over the camera's pixels (softer, larger file, no more detail): choose a smaller size, or for a panorama up to the zenith, Stereographic or Fisheye instead of Mercator.
- **Format**: 16-bit **TIFF** for further editing, **JPEG** to share, **FITS** / **XISF** for astronomy software. With plate-solved photos, FITS and XISF carry the **sky coordinates (WCS)**, so Siril or PixInsight can annotate the panorama without solving it again.
- **Linear (for processing)** saves without the stretch, for Siril, PixInsight or the Post-processing tab; **Stretched (for viewing)** saves the stretched picture. With linear saving, **5 · Stretch** is greyed and **View: As saved** shows the linear data brightened; see [What you see and what you save](Files-and-formats#what-you-see-and-what-you-save).
- **⬇ Save & post-process…** (above the view) saves and opens the result in [[Post-processing]].
- **Save project…** writes a `.ppr` file with all settings, the matches, the pre-edits, the trails and the masks, so nothing has to be done again. Older `.panoproj` projects still open.

## A low-noise panorama: stack first, then stitch

Shoot several frames at each position, stack each position in the Star stacking tab and send it here with **⇄ Use in the Stitcher**. See [Star stacking: stacked panorama panels](Star-stacking#stacked-panorama-panels).
