# Files and formats

## What PanoStitch reads

| Type | Notes |
|---|---|
| **JPEG, TIFF, PNG** | Finished images. Portrait photos are turned upright by their orientation tag. |
| **Camera RAW** | Canon CR2 and CR3, Nikon NEF and NRW, Sony ARW and SRF, DNG, Fuji RAF, Olympus ORF, Panasonic RW2, Pentax PEF, Samsung SRW and others. A decoder is built in. |
| **FITS** (`.fits`, `.fit`, `.fts`) | 8- to 64-bit integer and float, colour, mono and colour-camera raw (Bayer) frames. Tile-compressed `.fz` files must be decompressed first (e.g. with `funpack`). |
| **XISF** | PixInsight's format. |

### RAW decoders (RAW via)

| Option | When |
|---|---|
| **auto** (recommended) | The first decoder that works; RawTherapee first if the photo has a `.pp3` file. |
| **built-in** | Always available and fast; the camera's colours and white balance, no automatic brightening, so all frames keep the same exposure. |
| **libraw** | LibRaw's `dcraw_emu`, if installed: for cameras the built-in decoder doesn't know. |
| **rawtherapee** | Uses your RawTherapee edits (`photo.NEF.pp3`). |
| **darktable**, **dcraw** | If installed. |

Star stacking needs linear data, so it uses only built-in, libraw or dcraw. Nothing is ever written next to your photos.

## What to save

| Format | Bits | Use |
|---|---|---|
| **TIFF** | 16 | Further editing. Saved as shown. |
| **PNG** | 16 | As shown. |
| **JPEG** | 8 | Sharing; the smallest file. |
| **FITS**, **XISF** | 32-bit float | Astronomy software (Siril, PixInsight). Linear unless you choose otherwise. |

**Linear or stretched.** Astro data straight from the camera is *linear*: the detail sits in the darkest few percent and the image looks almost black until it is stretched.

- **Linear (for processing)** saves the data unstretched, for Siril, PixInsight or the Post-processing tab. Use FITS, XISF or TIFF; JPEG and PNG don't have enough levels for it.
- **Stretched (for viewing)** saves what you see.

Until you choose, FITS and XISF are saved linear and TIFF, PNG and JPEG stretched.

### What you see and what you save

So that the screen never misleads you:

- **View: As saved** (above the picture, the default in Panorama and Star stacking) shows what the file will hold. A linear file is shown brightened for the screen only; the file stays linear.
- A line under the picture says what the file will hold: the stretched picture or the linear data.
- The other **View** entries are Siril's display modes (Logarithm, Asinh, AutoStretch …). They change only the screen, and an orange **view only** note stays next to them. Stretch changes don't show in them: go back to **As saved** to judge the stretch.
- When the file will hold linear data, the settings that would not be in it are greyed: **5 · Stretch** in Panorama, **High dynamic range**, **Tone** and **Color space** in Star stacking. Post-processing shows an orange line instead, because its preview shows the finished look.
- To save the picture as you see it, choose **Stretched (for viewing)**.

**Colour profile and camera data.** TIFF, PNG and JPEG carry a colour profile (ICC), so editors and viewers show the right colours, and the camera data (EXIF) of the reference photo: camera, lens, exposure, ISO, date. Untick **Camera data (EXIF)** to leave it out. The **GPS position** goes along only when its own box is ticked, so a shared picture does not give the place away.

## Projects

Each tab saves its work as a project file:

| File | Tab | Keeps |
|---|---|---|
| `.ppr` | Panorama stitcher | the images, every setting, the matches (no re-matching), manual moves, the crop, control points, source masks, pre-edits and trails. Older `.panoproj` projects still open, and keep their name when saved. |
| `.stackproj` | Star stacking | the file lists, the sky region, every setting |
| `.tlproj` | Timelapse | the frames, the looks, the mask, every video setting |

Projects store where the photos are, not the photos themselves. Move the project file together with the photos (e.g. the whole folder) and they are still found. Open a project with **Open project…**, from **Recent projects**, by dropping it on the window, or with `panostitch my.ppr`. `panocli run my.ppr` makes a project's result without the window. Projects are readable text (TOML).

## The settings folder

| System | Folder |
|---|---|
| Windows | `%APPDATA%\panostitch` |
| macOS | `~/Library/Application Support/panostitch` |
| Linux | `~/.config/panostitch` |

It holds `ui.toml` (language, Day / Night, appearance), `remembered/` (settings kept between sessions), `presets/` (Post-processing looks), `recent_projects.txt`, `last_folder.txt` and, after a crash, `crash.log`. Delete it to start afresh.

More: manual chapters [11 RAW](https://github.com/AstroGibbon363/panostitch/blob/v0.5/docs/manual_en.md#11-raw-files), [12 FITS](https://github.com/AstroGibbon363/panostitch/blob/v0.5/docs/manual_en.md#12-fits-files-astronomy) and [13 Saving](https://github.com/AstroGibbon363/panostitch/blob/v0.5/docs/manual_en.md#13-saving).
