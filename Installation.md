# Installation

There is nothing to install: PanoStitch is one program file plus its manuals.

1. Download the zip for your system from the [website](https://astrogibbon.github.io) (the button picks your system) or from [Releases](https://github.com/AstroGibbon363/panostitch/releases/latest). The **v0.5 beta** this wiki describes is on the [list of all releases](https://github.com/AstroGibbon363/panostitch/releases), marked *Pre-release*:
   - `panostitch-…-windows-x86_64.zip` for Windows 10 and 11 (64-bit)
   - `panostitch-…-macos.zip` for macOS, Apple Silicon and Intel
   - `panostitch-…-linux-x86_64.zip` for Linux (64-bit)
2. Unzip it anywhere: your desktop, a USB stick, a programs folder.
3. Start the program, as below.

The downloads are **not signed yet**, so Windows and macOS warn you the first time.

## Windows

Double-click `panostitch.exe`.

- **"Windows protected your PC"** (SmartScreen): click **More info**, then **Run anyway**. This is asked only once.
- **Smart App Control** (Windows 11) blocks unsigned programs and has no "run anyway" button. If it is switched on (*Windows Security → App & browser control → Smart App Control*), PanoStitch cannot start until signed downloads are available; they are being worked on.

## macOS

Open `PanoStitch.app` (drag it to *Applications* if you like). It runs on Apple Silicon and Intel Macs.

The first time, macOS refuses to open it because it is not signed by Apple:

- open **System Settings → Privacy & Security** and click **Open Anyway**;
- on macOS 14 and older: right-click the app and choose **Open**;
- or, once, in Terminal: `xattr -dr com.apple.quarantine` followed by the unzipped folder.

## Linux

Run `panostitch` (if your file manager unzipped it without the execute permission: `chmod +x panostitch`). It needs a graphics driver with OpenGL and X11 or Wayland, as every desktop has.

## Optional extras

| Extra | What for | How |
|---|---|---|
| **ffmpeg** | MP4 and WebM videos in the Timelapse tab (animated GIF and numbered images work without it) | Windows: `winget install ffmpeg`; macOS: Homebrew (`brew install ffmpeg`); Linux: your package manager. Or put `ffmpeg` next to the program. The tab says where it found it. |
| **zenity**, **kdialog** or **yad** (Linux) | File dialogs. Most desktops have one; without them, type paths into the path box. | your package manager |
| **LibRaw** (`dcraw_emu`), **RawTherapee**, **darktable**, **dcraw** | Other RAW decoders, e.g. to use your RawTherapee edits (`.pp3`). The built-in decoder works for most cameras. | your package manager or their websites |

## Updating

Download the new zip and use it instead of the old one. Your settings, presets and recent projects are kept in the settings folder, not next to the program, so they carry over.

## Uninstalling

Delete the unzipped folder. To remove the settings too, delete the settings folder:

| System | Settings folder |
|---|---|
| Windows | `%APPDATA%\panostitch` |
| macOS | `~/Library/Application Support/panostitch` |
| Linux | `~/.config/panostitch` |

## Building from source

Needs Rust (<https://rustup.rs>); on Linux also the usual X11/Wayland and OpenGL development libraries.

```
git clone https://github.com/AstroGibbon363/panostitch
cd panostitch
git checkout v0.5        # the beta; v0.4.7 for the stable release
cargo build --release     # target/release/panostitch, panocli and panostack
```

Next: [[Quick start]].
