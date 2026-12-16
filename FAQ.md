# FAQ

**Is it really free?**
Yes. PanoStitch is free and open-source software under the GNU GPL, version 3 or later: no price, no account, no ads, no subscription. Anyone can read the source code, and nobody can take it away.

**Does it send my photos or any data anywhere?**
No. PanoStitch never connects to the internet. Everything happens on your computer.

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

**Can it stitch the sky up to the zenith?**
Yes. Frames that show only sky are matched by their stars, and with RAW files a creeping zoom and the turning sky are measured and corrected. See [[Night panoramas]].

**Does it need a strong computer?**
No, but more memory helps with big panoramas. Turn on **half size** for RAW files to work 4× faster with a quarter of the memory. The program checks the free memory before saving and never fills it.

**Can I use it without the window?**
Star stacking can: `panostack --help` lists the options. See [[Star stacking]].

**Which languages?**
The window and the manual are in English, Czech, German, Spanish, French and Polish.

**How can I help?**
Report bugs and ideas as [issues](https://github.com/AstroGibbon363/panostitch/issues), share your results, tell others about it. Corrections to a translation are welcome too.
