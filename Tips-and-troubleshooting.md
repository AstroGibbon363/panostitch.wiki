# Tips and troubleshooting

## Starting

**Windows says "Windows protected your PC".** Click **More info → Run anyway**. Smart App Control blocks the program without that button; see [[Installation]].

**macOS says the app can't be opened.** **System Settings → Privacy & Security → Open Anyway**; see [[Installation]].

**No window appears.** On Windows a message says why. On Linux and macOS start the program from a terminal and read the error there. The window needs OpenGL 2.0 or newer: update the graphics driver.

**The program closed unexpectedly.** At the next start the status line says so. The details are in `crash.log` in the settings folder ([[Files and formats]]); please attach it to an [issue](https://github.com/AstroGibbon363/panostitch/issues).

**Controls are cut off at the side.** Drag the edge between a side panel and the image wider.

**A tool or a tab is missing.** Switch to **★ Night** (the Star stacking tab and the astro tools are hidden in Day mode) and untick **Simple** (it hides the **Advanced ▸** sections).

## Panoramas

**Images are marked UNLINKED.**
- Check that they really overlap another image (30–50 %).
- Photos taken by hand or with a phone: **Preset → handheld / phone / indoors**, then **Match** again.
- Loosen the matching (**Advanced ▸**): **Ratio test** 0.85–0.9, **Max distance** 0.4, lower **Min. inliers**, higher **Denoise**; then **Match**.
- Link a pair by hand: **✚ Control points…** (Matching panel), click the same point in both photos (**snap to stars** for the sky); two points are enough.
- Still failing: switch on **show unlinked images** (**Advanced**) and place them by hand with **Ctrl+drag**.

**A hole at the zenith, or sky-only frames UNLINKED.** Use the RAW files (their focal length and capture time are needed), keep **Pairs → all pairs** and **plate solve photos of the sky** on, and **Match** again. Each sky frame needs a few dozen stars and a good overlap; the photos found on the star catalogue are marked ★ in the list.

**Ground rows or the nadir UNLINKED.** Close ground shifts with the smallest camera movement (parallax), and grass at night is mostly noise. Shoot those rows from a panoramic head that turns around the lens, or patch the nadir later.

**Clouds or water.** They change between shots and can't be matched reliably. Shoot such parts quickly, or place them by hand.

**A wrong pair** (lines in all directions, an image in the wrong place). Choose it in the **Pair** menu and click **Discard pair**.

**Ghosts (doubled objects).** Keep **refine** on and **Blend → smart**. What remains comes from things that changed between shots or from parallax (the camera not turned around the lens).

**Visible brightness steps, or a patchy sky.** **Even out** runs by itself after matching and evens out brightness and colour (phones change both from shot to shot); click it again after changing photos, then fine-tune with **Brightness (sel.)**. In a clear night sky, **◌ Vignetting** works better.

**The horizon is curved or tilted.** **⟷ Auto horizon**, or **✎ Horizon by hand** (click two or more points along it, then **✔ Level horizon**). By hand: **Pitch** for a smile or a frown, **Roll** for a tilt.

**Bands in the sky where the photos meet.** **◌ Vignetting** takes out the darker corners; **Gradients per photo** a gradient that differs between the photos (a town, the moon, the dawn on one side).

**A satellite or plane trail is left, or only partly found.** **Find trails** misses very faint trails and parts of dashed trails (planes with blinking lights). Draw them with **✎ Draw a trail** (Satellite and aircraft trails, under the image list); for a very bright trail, raise **Width (px)**. A trail found by mistake (two stars in a row, a gap in a tree): untick it.

**Something moved and the blend took the wrong photo** (a person, a branch, a car). **✐ Source masks** above the view: Shift+click picks a photo, then paint where it must be used.

**The top or bottom is strongly stretched.** Use the **spherical** projection; for an all-sky panorama, **stereographic** or **fisheye**. An orange line under **Output size** says when parts are enlarged over the camera's pixels.

**The panorama is squeezed or stretched sideways.** Adjust **Focal (× auto)** between 0.8 and 1.2.

**Auto crop keeps only a thin strip.** The panorama is bent: straighten it with Pitch and Roll first.

**The panorama is almost black.** **Auto exposure**, or **Exposure (EV)** +1.5 to +4. FITS and other linear data: **Auto stretch**.

**The saved file looks almost black, but it looked fine in the program.** It was saved **linear** (FITS and XISF are, unless you choose otherwise). That is right for Siril, PixInsight or the Post-processing tab, which stretch it. To get a picture to view or share, choose **Stretched (for viewing)** and save again. The line under the picture says beforehand what the file will hold.

## Star stacking

**Frames are left out.** The **Frame report** says why: clouds or dew (dim stars), few stars, blurred or elongated stars. Click a frame to include it anyway.

**Trees or buildings are blurred.** They were counted as sky. Correct the **Sky region**; **◎ Detect sky** is only a first guess.

**Short trails in the corners.** Turn on **Reduce distor. effects** (Auto).

**Little red, green or blue streaks or dots all over the stack.** Hot pixels, smeared by aligning on the stars. Best: dark frames. Without them, leave **Take out hot pixels** (under the light frames) on.

**A gradient that won't go away.** Light pollution that changed during the night: **Remove each frame's gradient** (light frames) before stacking. On an all-sky stack, the **RBF** background model follows uneven light pollution; a lower **Strength** keeps more of a large nebula.

**Freeze ground refuses to start.** It needs a sky region (not *All sky*) and at least 4 light frames.

**Fine streaks in the result.** Noisy flats can cause them: their noise is stamped onto every frame and smeared as the stars drift. PanoStitch smooths noisy flats on its own and says so in the process log; more and brighter flats fix it at the source.

**Not enough room.** The estimate under **Save as** turns orange (⚠): turn on **half size** under RAW conversion, or save on a disk with more free space.

## Timelapse

**An orange note says ffmpeg was not found, and Make video is greyed out.** MP4 and WebM need ffmpeg: install it (see [[Timelapse]]) or put it next to the program, then click **Look for ffmpeg again**. Or choose **Animated GIF** or **Numbered images**, which need nothing.

**The video flickers.** **Deflicker → Strong**, more **Smoothing**, **Colour too**; **Region by region** for changes in one part of the frame.

## Memory and speed

- Turn on **half size** before loading RAW files: 4× faster, ¼ of the memory.
- Lower **Preview size** (Panorama stitcher).
- A full-size 24 MP photo takes about 300 MB in memory (75 MB at half size).
- Before saving, the program says how much memory it needs and refuses, with advice, rather than freezing the computer. A lower **Output size** or a crop helps.

## Reporting a problem

Open an [issue](https://github.com/AstroGibbon363/panostitch/issues) with:
- your system and the PanoStitch version (in the window title);
- a screenshot, and the status line or the process log;
- `crash.log` from the settings folder, if the program closed;
- if you can, a few of the photos that went wrong.

The manual's full table: [chapter 14](https://github.com/AstroGibbon363/panostitch/blob/v0.5/docs/manual_en.md#14-troubleshooting).
