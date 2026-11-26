# Installation

1. Download the zip for your system from [Releases](https://github.com/AstroGibbon363/panostitch/releases) (the one marked *Latest*).
2. Unzip it anywhere.
3. Run **panostitch** (`panostitch.exe` on Windows).

Nothing else is needed. Optional extras:

| Extra | What for |
|---|---|
| **ffmpeg** | MP4 / WebM videos in the Timelapse tab (GIF and numbered images work without it) |
| **zenity** or **kdialog** (Linux) | File dialogs. Usually installed with the desktop; without them, type paths into the path box |
| LibRaw, RawTherapee, darktable or dcraw | Other RAW decoders (the built-in one works for most cameras) |

**Windows** may warn about an unknown publisher the first time: *More info → Run anyway*.

**macOS**: no download yet; build from source:

```
cargo build --release      # needs Rust from https://rustup.rs
```

Settings are kept between sessions; projects can be saved from each tab.
