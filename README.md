<p align="center"><img src="docs/banner.jpg" alt="TakeSync" width="720"></p>

# TakeSync

**Multicam sync by sound — no timecode, no slate, no clapping.**

TakeSync lines up every camera, recorder and lav mic by their audio and hands a synced timeline to **Adobe Premiere Pro**, **Final Cut Pro** or **DaVinci Resolve**.

For Mac and Windows. 7-day free trial with every feature, then a license from $3/month ([pricing](https://takesync.uk/#pricing)). Works offline.

**[⬇ Download the latest version](https://github.com/Melnyk27/TakeSync/releases/latest)** · [Website](https://takesync.uk) · [Changelog](CHANGELOG.md) · [Install guide](INSTALL.md)

<p align="center"><img src="docs/demo.gif" alt="TakeSync demo" width="720"></p>

> This repository hosts releases, release notes and documentation only. The source code is not public.

---

## Video

**36-second overview**

https://github.com/user-attachments/assets/71b4e188-e7a5-4fd3-82b8-45617fcfb941

**Step-by-step tutorial (2½ min)**

https://github.com/user-attachments/assets/a44636d8-412d-4975-a158-ba44f8f8c873

## Screenshots

| Drop every card in | Fast analysis |
|---|---|
| ![Drop folders](docs/1-drop.jpg) | ![Analysis](docs/2-analysis.jpg) |
| **Every clip in the order it was shot** | **Straight to your editor** |
| ![Timeline](docs/3-timeline.jpg) | ![Export](docs/4-export.jpg) |

## What it does

- **Synced by sound** — every clip is matched to the others by its audio. Any camera, phone, recorder or lav works.
- **Nothing gets lost** — b-roll without a sound partner is placed by the camera's clock, at the time of day it was shot.
- **False matches caught** — every match is checked against the device clocks; impossible ones are dropped.
- **The day, in order** — the timeline follows real time of day; long gaps where nobody recorded are squeezed out.
- **Recorder sound, swapped in** — an extra sequence where camera audio is replaced by the recorder or lav.
- **Drift correction** — detects recorders running slightly fast or slow and corrects the audio.
- **Private and offline** — footage never leaves your Mac.
- **Fast on any drive** — adapts reading to SSD, HDD or network share; analysed footage is never decoded twice.

## How it works

1. **Drop your folders** — each camera / recorder / mic folder becomes a track (AVCHD, P2, XDCAM, DCIM, Canon XF recognised; proxies detected).
2. **Press Sync** — by sound first, by clock for the rest.
3. **Import into your editor** — export XML (Premiere, Resolve) or FCPXML (Final Cut) and use File → Import.

## Requirements

| | |
|---|---|
| macOS | 12 Monterey or newer, **Apple Silicon (M1 or newer)** |
| Editors | Premiere Pro, Final Cut Pro, DaVinci Resolve |
| Formats | MP4, MOV, WAV, AIFF, M4A, MP3 out of the box; MXF, MTS, MKV after installing FFmpeg from Settings |
| Windows | 10 or 11, 64-bit |

## Updates

The app updates itself (Settings → check for updates). You can also download any version from [Releases](https://github.com/Melnyk27/TakeSync/releases).

## Feedback and bugs

Use **Report a problem** in the app, or open an [issue](https://github.com/Melnyk27/TakeSync/issues): OS version, TakeSync version (bottom of Settings), cameras/recorders used, what happened.

## License

Commercial software, closed source. Use is governed by the EULA shown in the app and the [Terms](https://takesync.uk/terms.html). © 2026 TakeSync.
