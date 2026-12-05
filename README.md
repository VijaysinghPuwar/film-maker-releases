# Film Maker

Turns numbered images and numbered narration into one video, with a slow camera move on every scene.

Free to try: every feature, no limits, with a small Film Maker mark on your videos. A one-time purchase of $50 on
Patreon removes the mark: you get a licence key to type in Settings → **Licence** → **Enter key**.

## Download

| | |
|---|---|
| **macOS** 12 or newer, Apple Silicon or Intel | [Film-Maker-mac.dmg](https://github.com/VijaysinghPuwar/film-maker-releases/releases/latest/download/Film-Maker-mac.dmg) |
| **Windows** 10 or 11, 64-bit | [Film-Maker-windows-setup.exe](https://github.com/VijaysinghPuwar/film-maker-releases/releases/latest/download/Film-Maker-windows-setup.exe) |

All versions and release notes: [Releases](https://github.com/VijaysinghPuwar/film-maker-releases/releases).

## Install

**macOS:** open the .dmg and drag Film Maker to Applications.

Film Maker isn't signed by Apple yet, so the first time macOS says it can't check it for malicious software.
To open it anyway:
1. In Applications, **right-click** (or Control-click) Film Maker and choose **Open**, then **Open** again.
2. If there is no Open button: System Settings → **Privacy & Security** → scroll down → next to the message about
   Film Maker, click **Open Anyway**, and confirm.

This is needed only once.

**Windows:** run the setup. It installs for you only, no administrator rights needed.

Film Maker isn't signed by Microsoft yet, so Windows may show "Windows protected your PC". Click **More info**,
then **Run anyway**. If your browser asks whether to keep the download, choose **Keep**.

**New version:** Film Maker updates itself. When a new version is out it asks at start, downloads it and opens again
(never while a video is rendering). Your settings, licence, recent projects and work files stay.

## System requirements

Film Maker makes H.264 video with the encoder the computer already has.

**macOS**
- macOS 12 Monterey or newer, Apple Silicon or Intel. Every Mac that runs macOS 12 can encode the video.

**Windows**
- Windows 10 or 11, 64-bit.
- One of these; the first that works is used:
  1. NVIDIA graphics (GeForce, RTX, Quadro) with driver 471.41 or newer
  2. AMD Radeon graphics (a card, or Ryzen processor graphics) with a current driver
  3. Intel graphics with Quick Sync (6th-generation Core or newer)
  4. Windows' own video encoder: works without a graphics card, but slower and with bigger files.
     Windows "N" editions need the Media Feature Pack for it.

**Both**
- AI upscaling (sharper zooms) needs a graphics card with Vulkan. Without one, images are scaled the normal way.
- Disk space: the finished video plus about the same again while rendering
  (1080p: roughly 1 GB per 35 minutes of video).

## Help

- Settings → **Send feedback** opens a new mail with your Film Maker version in it.
- Settings → **Show log file** opens `startup.log`, which lists what Film Maker found on your computer.
  Attach it when you report a problem.
