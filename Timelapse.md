# Timelapse

The **Timelapse** tab turns a series of frames into a video: a landscape under the night sky shot from a tripod, the sky turning over a still foreground.

## Shooting

- A tripod, and manual exposure, white balance and focus, so the frames match.
- An interval timer or the camera's interval mode; RAW or JPEG both work.
- 25 frames make one second of video at 25 fps: 250 frames give 10 seconds.

## Making the video

1. **Frames → Add…** the files or a folder. They play in file-name order (camera numbering). Click a frame to show it; **◀ ▶** step through them.
2. **RAW via**: **built-in** (default) is fast and treats every frame alike; **rawtherapee** applies the edits saved in RawTherapee's `.pp3` files, at several seconds per frame; **auto** uses RawTherapee only for frames that have a `.pp3`.
3. **Look**: exposure, contrast, highlights, midtones, shadows, whites, blacks, temperature, tint, saturation and vibrance, set for the **Whole frame**, the **Sky** or the **Foreground**. **Show the look** shows it on the selected frame. Or tick **Start from the Post-processing tab's look** to begin from the image open there.
4. **Mask (sky / foreground)**, if the sky and the ground need different looks: **✎ Paint**, **◎ Detect sky**, **All sky**, **Invert**, **Clear**, the brush's **size**, **softness** and **strength**, **Show mask**, as in [[Post-processing]]. One mask serves every frame, because the foreground doesn't move. **Mask 3**, **4** and **5** (**✚ Mask**) add looks of their own where you paint them, e.g. to fix a gradient at the horizon. For an **all-sky fisheye** pointing up, **◯ Fisheye circle** makes the sky a disc in the middle and the ring outside it foreground; **Sky circle** sets how much of it is sky and **Circle edge** softens its border.
5. **Video** (right):
   - **Deflicker**: **Light** compares each frame with its neighbours (**Smoothing**, in frames), **Strong** with three times as many. **Colour too** evens out each colour; **Region by region** evens out changes in one part of the frame (light pollution, a passing car, dawn on one side).
   - **▸ Camera move** (hidden in Simple mode): **Slider move** across the frame, **Slow zoom in**, **Start and stop gently**.
6. **Output**: **Format**, **Frame rate**, **Resolution**, **Shape**, **Quality**, **Play forward, then back**, **Hold last frame**, **Save as**. The line under them says how long the video will be and its size.
7. **▶ Make video**. A progress bar shows the time left; **✖ Cancel** stops it. A report then shows the result.

## Formats

| Format | Needs | Notes |
|---|---|---|
| **MP4** (H.264) | ffmpeg | plays everywhere |
| **WebM** (VP9) | ffmpeg | for the web |
| **Animated GIF** | nothing | large (about 1 MB per frame at 720p), for short clips |
| **Numbered images** | nothing | TIFF or PNG 16-bit, or JPEG, for editing in another program |

Install ffmpeg: Windows `winget install ffmpeg`, macOS Homebrew, Linux your package manager; or put it next to the program. The tab says where it found it.

**Shape**: *As the frames*, 16:9, 3:2, 4:3, **1:1 square** (the whole circle of an all-sky fisheye) or **9:16 vertical** (phones). The preview outlines the cut. **Resolution** is never scaled up; up to 1080p, RAW frames are read at half size, which is quicker and still sharp enough.

## Projects

**⬇ Save project…** keeps the frames, the looks, the mask and every video setting in a `.tlproj` file; **⇪ Open project…** brings it all back, also after the folder was moved.

## Without the window, and cleaning the frames

`panocli timelapse frames/ -o night.mp4` makes the video from a terminal, with the tab's settings as options (`panocli timelapse --help`), and `panocli run night.tlproj` makes a project saved in the window.

On the command line only for now, the frames can also be cleaned with their neighbours: `--hot-pixels` takes out hot pixels, `--remove-trails` the trails of planes, satellites and meteors, `--sky-frames N` averages the sky over N frames aligned on the stars (3, 5, 7 or 9: less star flicker and sky noise) and `--foreground-frames N` the foreground. `--sky-mask FILE` gives the sky for these; otherwise it is found by itself.

```
panocli timelapse frames/ --deflicker strong --hot-pixels --remove-trails --sky-frames 5 -o night.mp4
```

All controls: [manual, chapter 10](https://github.com/AstroGibbon363/panostitch/blob/v0.5/docs/manual_en.md#10-timelapse).
