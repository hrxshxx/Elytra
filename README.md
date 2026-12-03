<p align="center">
  <img src="screenshots/icon.png" width="128" alt="Elytra app icon">
</p>

<h1 align="center">Elytra: Live Wallpapers for Mac</h1>

<p align="center"><b>Animated video wallpapers for your Mac desktop and lock screen, without the battery tax.</b><br>
Elytra is a free, native macOS app that plays any video, GIF or animated WebP as your desktop wallpaper, behind your icons, and pauses itself when you can't see it. A lightweight Wallpaper Engine alternative for Mac, built for both Apple silicon and Intel.</p>

<p align="center">
  <a href="../../releases/latest"><b>Download Elytra for Mac (free) ▸</b></a>
</p>

![Elytra live wallpaper app for Mac: an animated Aurora video wallpaper on the desktop, with the Elytra Library window and menu bar controls](screenshots/hero.png)

## Why Elytra

- **Uses almost no power.** Playback uses the Mac's hardware media engine. It pauses itself when windows cover the desktop, on battery, in Low Power Mode, under thermal pressure or when the screen locks, and after five minutes paused it unloads the video completely. **0% CPU when paused · about 2% while playing 4K.**
- **Native and light.** SwiftUI and AVFoundation, Liquid Glass from the system itself on macOS 26. No Electron, no web views, no background services. The whole app is under 25 MB.
- **Plays almost anything.** Drop in MP4, MOV, WebM, MKV, AVI, GIF, animated WebP and more. Anything the Mac can't hardware-decode is converted once, on import, to efficient HEVC.
- **One simple window.** Library and Settings live together in one window that shows in the Dock while it's open, then tucks back into the menu bar when you close it.
- **Updates itself.** When a new version is out, an **Update** button appears in the menu bar. One click installs it, and a What's New window shows what changed.
- **You stay in control.** Pick when wallpapers play, per display and per wallpaper, with global shortcuts for pause and next.

## Features

**Playback**
- Seamless loops, with trim points, speed (¼×–2×), Fill / Fit / Stretch / Center, dimming, optional sound
- Play modes: *Always*, *Pause when an app is focused* (with an allow-list), *Pause when covered*, *Pause in full-screen apps*, *Manual*
- Extra pause rules: battery, Low Power Mode, screen locked, screen sharing, high thermal pressure
- Respects Reduce Motion (shows a still frame)
- Pause / Resume, Next / Previous, Mute, *Pause for 1 Hour*
- Global keyboard shortcuts you choose (⌃⌥⌘P, ⌃⌥⌘N by default)

**Displays**
- Same wallpaper everywhere (decoded once and shared) or a different one on each display
- Handles monitors being plugged and unplugged automatically

**Library**
- Drag and drop files or whole folders, then search and filter
- Codec and resolution badges, plus a one-click **Convert to HEVC** for files that waste power
- Still images (JPG, PNG, HEIC) as a zero-cost option

**Lock screen and screen saver**
- **Animated lock screen (experimental):** your video plays on the Mac's lock screen, even when Elytra is closed. One click to turn it on, one click to restore Apple's wallpaper
- Or keep it simple: the wallpaper's still frame (you pick the frame) becomes your lock screen, login and Mission Control background
- Optional bundled screen saver that plays your current wallpaper when the Mac is idle
- Your original wallpaper comes back when you quit

## Screenshots

![Elytra Library: a grid of video wallpapers with codec and resolution badges, in one window with Settings](screenshots/library.png)

<p align="center">
  <img src="screenshots/popover.png" width="320" alt="Elytra menu bar controls: now playing, pause, next wallpaper, mute and play mode">
</p>

![Elytra Playback settings: play mode, apps that don't pause, battery and Low Power Mode rules, keyboard shortcuts](screenshots/settings.png)

![Elytra Lock Screen settings: still frame, animated screen saver and the experimental animated lock screen](screenshots/lock-screen.png)

## Supported formats

| You drop in | Elytra does |
|---|---|
| MP4 · MOV · M4V (H.264, HEVC, HEVC with alpha, ProRes, AV1*) | Plays directly with the hardware decoder |
| WebM (VP8/VP9/AV1) · MKV · AVI · FLV · WMV · MPG · TS/M2TS · 3GP · OGV | Converts once to HEVC, or remuxes losslessly when possible |
| Animated GIF · WebP · APNG | Converts once to HEVC |
| JPG · PNG · HEIC | Static wallpaper |

\*AV1 plays natively on Macs with AV1 hardware decoding (M3 and later).

## Install

1. Download **Elytra-x.y.z-AppleSilicon.dmg** (M-series Macs) or **Elytra-x.y.z-Intel.dmg** (Intel Macs) from [Releases](../../releases/latest).
2. Open it and drag **Elytra** into **Applications**.
3. Launch Elytra. Its window opens with your Library and Settings side by side, and it shows in the Dock while the window is open.
4. Drop in a video. Close the window and Elytra keeps running quietly in the menu bar; choose **Open Elytra** there (or click it in the Dock) to bring it back.

**Updating:** from 1.4.0 on, Elytra updates itself and picks the download for your Mac. If you have 1.3.0 or earlier, install 1.4.0 from Releases once.

> This build is not notarised. If macOS says it can't verify the developer, right-click **Elytra** in Applications, choose **Open**, then **Open** again. You only need to do this once.

**Requirements:** macOS 14 Sonoma or later, on Apple silicon or Intel, with a separate download built for each. The animated lock screen needs a Mac that can encode 10-bit HEVC, which includes all Apple silicon Macs.

## Tips for the best wallpapers

- **HEVC** at your screen's resolution is the most efficient format.
- Short loops (10–30 seconds) at 24–30 fps look smooth and cost little.
- If your menu bar is crowded, the notch can hide the Elytra icon. Open Elytra again from the Dock, Finder or Spotlight.

## Privacy

Elytra has no analytics or tracking. Its only network request is checking this GitHub page for new versions. Your wallpapers stay in `~/Library/Application Support/Elytra`.

## FAQ

**Is there a Wallpaper Engine for Mac?**
Wallpaper Engine itself only runs on Windows. Elytra is a native Mac app that does the core job, live video wallpapers behind your desktop icons, and is built for macOS from the ground up so it uses very little power.

**How do I set a video as my wallpaper on a Mac?**
Install Elytra, open it, and drag a video (MP4, MOV, WebM, MKV and more) or a GIF into the Library. Click it and it becomes your desktop wallpaper right away, on every display or just one.

**Do live wallpapers drain the battery on a Mac?**
They can, which is why Elytra pauses by default whenever windows cover the desktop, on battery, in Low Power Mode or when the Mac gets hot. It decodes video on the Mac's hardware media engine: about 2% CPU while playing 4K and 0% when paused.

**Is Elytra free?**
Yes. Download it from [Releases](../../releases/latest). There are no ads, accounts or in-app purchases.

**Which download do I need?**
**AppleSilicon** for Macs with an M1 or later chip, **Intel** for Intel Macs. Not sure? Open the Apple menu > About This Mac: "Chip: Apple M…" means Apple silicon.

**Can Elytra animate the lock screen?**
Yes, as an experimental option. macOS has no official API for this, so Elytra uses the same approach as other wallpaper apps: it re-encodes your video once (about 2 minutes) into the format of Apple's Aerial wallpapers and swaps it into one Aerial slot. Each wallpaper is prepared once, so switching back to one you've used before is instant. While the Mac is locked, the desktop wallpaper and its sound pause, because the lock screen plays its own silent copy. A macOS update can undo it; turn on **Re-apply after macOS updates** if you want Elytra to put it back automatically. **Restore Apple Wallpaper** reverts everything.

**Does it slow down games or video calls?**
With the default *Pause when covered* mode, a full-screen or maximised window pauses the wallpaper, and after five minutes the video is unloaded from memory entirely.

## Acknowledgements

Elytra includes [FFmpeg](https://ffmpeg.org) 8.0, used only to convert imported videos. It is licensed under the [GNU LGPL v2.1 or later](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html) and built without GPL or non-free components (`--disable-autodetect --enable-videotoolbox --enable-audiotoolbox --enable-zlib --enable-bzlib`) from the [official source](https://ffmpeg.org/releases/ffmpeg-8.0.tar.xz). It ships as a separate, replaceable executable at `Elytra.app/Contents/Helpers/ffmpeg`.

---

© 2026 hrxshxx. All rights reserved.
