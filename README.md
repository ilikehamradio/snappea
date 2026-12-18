<p align="center">
  <img src="snappea/data/logo.svg" alt="SnapPea Logo" width="128">
</p>

# SnapPea

A screenshot and screen recording tool for the COSMIC desktop environment with annotation capabilities.

> [!NOTE]
> **This is a fork** of [hojjatabdollahi/snappea](https://github.com/hojjatabdollahi/snappea). For the official project, packages and support, go there.
>
> This fork's `master` is upstream's code plus the changes below. Each one also lives on its own branch, based on upstream, ready to be submitted upstream as a pull request:
>
> | Branch | What it does |
> |---|---|
> | [`fix/portal-restart-without-systemd`](https://github.com/ilikehamradio/snappea/tree/fix/portal-restart-without-systemd) | Restarts `xdg-desktop-portal` without `systemctl`, so **Default screenshot app** takes effect on non-systemd distros (e.g. Artix with dinit) |
> | [`fix/portal-restart-any-init`](https://github.com/ilikehamradio/snappea/tree/fix/portal-restart-any-init) (builds on the branch above) | Further non-systemd support: tries `systemctl` only when systemd is running, adds OpenRC user services, handles supervisors (runit, s6, dinit, turnstile) that respawn the portal instantly, and adds `just restart-portal` for any init (systemd, dinit, OpenRC, runit, s6, sysvinit) |
> | [`feat/copy-and-save-as-shortcuts`](https://github.com/ilikehamradio/snappea/tree/feat/copy-and-save-as-shortcuts) | **Ctrl+C** copies the screenshot, **Ctrl+S** opens Save As |
> | [`annotate-by-default`](https://github.com/ilikehamradio/snappea/tree/annotate-by-default) | Settings toggle **Open annotation tools**: the annotate row is shown, with no tool selected, as soon as a screenshot target is chosen. On by default in this fork's `main`, off on the branch. |
>
> These changes are **not** in any packaged build (Cloudsmith, COPR, etc.); those are built from upstream. To get them, build this fork's `master` from source as below.

Screenshot Demo

https://github.com/user-attachments/assets/2db24b53-25ca-4890-b2b7-ba115880df75

Screencast Demo

https://github.com/user-attachments/assets/bf64b613-d068-46be-be07-3fec3e95534b


Disclaimer: This project is based on xdg-desktop-portal-cosmic with added features. It implements the same screenshot portal interface. When set up correctly, dbus messages sent by `cosmic-screenshot` will be handled by SnapPea instead of `xdg-desktop-portal-cosmic` (only Screenshot Portal messages).

## Features

- Interactive screenshot selection
- Screen recording with hardware acceleration
  - Multiple container formats (MP4, WebM, MKV)
  - Configurable framerate (24/30/60 fps)
  - Hardware encoder selection
  - Cursor visibility toggle
  - Live annotations while recording
  - System audio and microphone audio recording
- Video editor
  - Trim recorded video
  - Save as gif
  - Save as WebM
  - Remove audio
- Annotation tools: pixelate, arrow, shapes, pencil
- Text recognition (OCR)
- QR code detection

## Installation

Packaged builds (Debian/Ubuntu via Cloudsmith, Fedora via COPR) are upstream SnapPea without this fork's changes; see the [upstream README](https://github.com/hojjatabdollahi/snappea#installation) for those.

### From Source (with this fork's changes)

Build and install with [just](https://github.com/casey/just). This merges both branches onto upstream `main`; once upstream merges a PR, its branch is no longer needed.

```sh
git clone https://github.com/ilikehamradio/snappea.git
cd snappea
git -c user.name=build -c user.email=build@localhost merge --no-edit \
  origin/fix/portal-restart-without-systemd origin/feat/copy-and-save-as-shortcuts
just && sudo just install
```

On Artix with COSMIC, [ArtixCosmicDinitScripts.sh](https://github.com/ilikehamradio/Artix-Linux-Dinit-Scripts/blob/master/ArtixCosmicDinitScripts.sh) does this automatically and skips any branch upstream has already merged.

**Setting up a custom keyboard shortcut:**

1. Open **Settings** > **Keyboard** > **Keyboard Shortcuts** > **Custom Shortcuts**
2. Add a new shortcut:
   - Name: `SnapPea` (or `Screenshot`)
   - Command: `snappea`
   - Shortcut: `Print` (or your preferred key)

> [!NOTE]
> Running `snappea` multiple times communicates with the existing instance. If you're recording and press the shortcut again, it will stop the recording.

### Optional: Set as Default Screenshot Tool

To use SnapPea as the default screenshot portal (replacing the COSMIC screenshot tool when `Print Screen` is pressed):

1. Open SnapPea by running it from cosmic-launcher (super key) or cosmic-app-library (super+a)
2. Click the **Settings** icon
3. Enable **Default screenshot app**

This automatically registers SnapPea as the preferred screenshot portal for your user account and restarts `xdg-desktop-portal` to apply the change immediately. No root access or manual config editing required.

### Optional: Better gif quality
To get better gif quality install [gifski](https://gif.ski/).

### Optional: OCR Support

To enable text recognition (OCR), install [tesseract-ocr](https://github.com/tesseract-ocr/tesseract):

```bash
# Debian/Ubuntu
sudo apt install tesseract-ocr

# Fedora
sudo dnf install tesseract

# Arch / Artix
sudo pacman -S tesseract tesseract-data-eng
```

### Uninstalling

Turn off **Default screenshot app** in SnapPea's settings, then run `sudo just uninstall` from the source folder.

The uninstall command will warn you if `~/.config/xdg-desktop-portal/cosmic-portals.conf` still contains SnapPea configuration.

## Why SnapPea?
It Snaps Pics and it's snappy!
