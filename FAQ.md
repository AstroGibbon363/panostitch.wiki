# FAQ

Something not answered here, a bug, or an idea? Ask or report it on the **[issue board](https://github.com/AstroGibbon363/panostitch/issues)** (see [the end of this page](#something-does-not-work-or-you-have-an-idea)).

## About the program

**Is it really free? Does it send my photos anywhere?**
Yes, it is free and open-source software under the GNU GPL, version 3 or later: no price, no account, no ads, no subscription. Anyone can read the source code, and nobody can take it away. PanoStitch never connects to the internet; your photos stay on your computer.

**Why does Windows or macOS warn about it?**
The downloads are not signed yet; signing certificates cost money. The warning is about the missing signature, not about anything found in the program. How to start it anyway: [[Installation]]. Signed Windows downloads are being worked on.

**Which systems does it run on?**
Windows 10 and 11 (64-bit), macOS (Apple Silicon and Intel) and Linux (64-bit). It is the same program with the same features on all three.

**Which cameras?**
The built-in RAW decoder reads most cameras of the last two decades: Canon, Nikon, Sony, Fuji, Olympus, Panasonic, Pentax, Samsung, DNG. For a camera it doesn't know, install LibRaw and choose **RAW via → libraw**. Phones work too (JPEG, or DNG).

**How is it different from Microsoft ICE, Sequator, Hugin or PTGui?**
- **Microsoft Image Composite Editor** and **Sequator** are simple, but when something goes wrong there is nothing to adjust: they are black boxes, and they run only on Windows. ICE is no longer developed.
- **Hugin** can do almost anything, but a night panorama can take hours of manual work.
- **PTGui** is paid.

PanoStitch does panoramas, star stacking, post-processing and timelapses in one program, on every system. It is simple by default (presets, **▶ Run all steps**), but shows every step and lets you correct it, and the manual explains what happens behind the scenes.

**Does it replace Siril or PixInsight?**
For landscape astrophotography it can do the whole job. For deep-sky work you can stack and stitch here and save **linear** FITS or XISF to continue in Siril or PixInsight.

**Which languages?**
The window and the manual are in English, Czech, German, Spanish, French and Polish.

## Using it

**Where is the Star stacking tab (or plate solving, FITS)?**
In **☀ Day** mode the tools for the night sky are hidden. Click **★ Night** at the top right. Hiding changes no setting.

**My result looks black, grey or flat.**
Night photos and astronomy frames are *linear*: the light as measured, which looks dark until it is stretched. Click **Auto stretch** (in the Panorama tab also **Auto exposure**). A file saved as **Linear (for processing)** (FITS, XISF, TIFF) looks dark in ordinary viewers; that is normal, it is meant for further processing. For a picture to look at, save **Stretched (for viewing)**, or JPEG / PNG. **View → As saved** shows what the file will hold. More in [[Files and formats]].

**Some photos stay UNLINKED.**
Check that each really overlaps a neighbour (by a third or more). Photos taken by hand or with a phone: choose the **handheld / phone / indoors** preset and **Match** again. Frames with only sky need the RAW files and **all pairs**: they are then matched by their stars. Ground close to the camera shifts between shots (parallax) and may not match at all. More in [[Tips and troubleshooting]]; as a last resort, switch on **show unlinked images** and place them with **Ctrl+drag**.

**Can it stitch the sky up to the zenith?**
Yes. Frames that show only sky are matched by their stars, and with RAW files a creeping zoom and the turning sky are measured and corrected. See [[Night panoramas]].

**My stack shows little coloured streaks or dots.**
Hot pixels of the sensor: aligning the frames on the stars smears each one into a short red, green or blue dash. Best: take dark frames (the same exposure, ISO and temperature, with the lens cap on) and add them. Without darks, **Take out hot pixels** (Star stacking, under the light frames) takes them out. See [[Star stacking]].

**It is slow, or runs out of memory.**
Turn on **half size** before loading (Panorama: **Advanced** in the left column; Star stacking: **Half size**): 4× faster, a quarter of the memory. In the Panorama tab RAW files are read again at full size for saving. The program checks the free memory before saving and never fills it: when saving needs more than is free, the message says which **Output size** fits.

**My camera's RAW files are not read, or come out turned.**
Try another converter in **RAW via**; for a camera the built-in decoder does not know, install LibRaw and choose **libraw**. Photos turned the wrong way (shot straight up, mixed orientation tags): **Ignore EXIF orientation**.

**Which format should I save?**
To share or print: JPEG (small) or 16-bit TIFF (best quality). To go on processing in the Post-processing tab, Siril or PixInsight: FITS or XISF, **Linear (for processing)**. See [[Files and formats]].

**Can I use it without the window?**
Yes: `panocli` does what the tabs do from a terminal (`panocli --help`), and `panocli run` runs a project saved in the window again, e.g. on other photos.

## Something does not work, or you have an idea?

Report it on the **[issue board](https://github.com/AstroGibbon363/panostitch/issues)**: what you did, what happened, the PanoStitch version and your system. Screenshots help; if the program closed, attach `crash.log` from the settings folder (Linux `~/.config/panostitch`, Windows `%APPDATA%\panostitch`, macOS `~/Library/Application Support/panostitch`). A free GitHub account is needed.

Other ways to help: share your results, tell others about it. Corrections to a translation are welcome too.
