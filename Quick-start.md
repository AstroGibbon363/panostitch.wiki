# Quick start

## The first start

The **welcome window** asks for:

- the **language**: English, Czech, German, Spanish, French or Polish;
- the **look**: dark, light or red night, modern or classic;
- what you photograph: **☀ Day photos** or **★ Night sky**.

You can change all of these later in the top bar.

## The top bar

| Control | What it does |
|---|---|
| **☀ Day / ★ Night** | **Day** shows only what daylight photos need and hides the night-sky tools (the Star stacking tab, stretching linear data, FITS / XISF …). **Night** shows everything. Hiding a control never changes its setting. |
| **Simple** | Leaves out the **Advanced ▸** sections with the rarely needed settings, and in the Panorama tab a few more (each comes back while in use). In Night mode the first preview is stretched by itself. |
| **Appearance ▾** | **☼ Light**, **☾ Dark** or **● Red night** (everything red on black, to keep your eyes used to the dark outside; saved files are not changed), the **◆ Modern** look, an **Accent colour** for the buttons, and the **Colours of the marks** (horizon line, stars, crop frame, sky grid, trails …). |
| **Tour ▾** | A short tour of the tab you are in, and the welcome window. |
| **Language** | Switches at once. |
| **? Help** (F1) | The manual, opened at the chapter of the tab you are in. |
| **Recent projects** | Opens a recent project in its tab. |

Every slider has a number box: click it, type a value, press **Enter**. Double-click a slider to reset it. You can drop images, folders and project files onto the window.

## Panorama stitcher

1. Choose a **Preset** (left column): *day landscape*, *handheld / phone / indoors*, *astro / night landscape*, *deep-sky mosaic* …
2. **Add…** the photos, or type their folder into the path box and press **Enter**. The order does not matter.
3. **▶ Run all steps** (Ctrl+Enter), and wait until the status line says *Done*.
4. On the right, pick a **projection**: *cylindrical* for one row, *spherical* for several rows or anything reaching far up or down. **Auto exposure** if it is dark, **Pitch** / **Roll** to straighten the horizon, **Auto crop** to cut away the ragged edges.
5. **Save panorama…**. **Save project…** keeps everything for later in a `.ppr` file.

Night photos: the photos of the sky are found on a star catalogue (marked ★), **⊕ Sky grid** shows the coordinates and constellations, and **Satellite and aircraft trails** (under the image list) removes trails. Day photos: **Even out** evens the brightness and colour of the photos by itself after matching.

Details: [[Night panoramas]].

## Star stacking (Night mode)

1. Choose a preset: **Milky Way landscape**, **Star trails**, **Deep sky (telescope)** or **Narrowband / mono (telescope)** (one stack per filter, combined into colour).
2. Highlight **Light frames** and **Add…** your sky shots (RAW is best). Optionally add dark, flat and bias frames.
3. Highlight **Sky region**: draw a **Boundary line** along the horizon, or click **◎ Detect sky** and correct the mask.
4. **◐ Quick preview** (Ctrl+P) checks the settings on up to 10 frames. Then **▶ Start**. Without dark frames, **Take out hot pixels** (on by default) keeps the hot pixels from becoming coloured streaks.
5. Adjust the post-processing on the right; **⬇ Save result…** saves again.

Details: [[Star stacking]].

## Post-processing

**Open…** an image, or send one here with **✎ Use in Post-processing** (Star stacking) or **✎ Post-process** (after saving a panorama). Work down the sections on the left, then save on the right.

Details: [[Post-processing]].

## Timelapse

Add the frames, set the **Look** (and a sky / foreground mask if you need one), choose **Deflicker** and the **Output** on the right, then **▶ Make video**.

Details: [[Timelapse]].

## Without the window

`panocli` does what each tab does from a terminal: `panocli pano`, `stack`, `combine`, `finish`, `timelapse`, and `panocli run PROJECT` for a project saved in the window. `panocli --help` lists the commands; the manual's chapter [Use without the window](https://github.com/AstroGibbon363/panostitch/blob/v0.5/docs/manual_en.md#15-use-without-the-window) has examples.
