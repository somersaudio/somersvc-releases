# SomerSVC Downloads

AI-powered voice conversion for macOS.

## Download

Latest release: see the [Releases](https://github.com/somersaudio/somersvc-releases/releases/latest) page.

## Installation

1. Download the `.dmg` from the latest release
2. Open it and drag **SomerSVC.app** to your Applications folder
3. **First launch only** — open Terminal and run this once to allow the app to open:

   ```bash
   xattr -d com.apple.quarantine /Applications/SomerSVC.app
   ```

4. Open SomerSVC from Applications

## System Requirements

- macOS 12 (Monterey) or later
- Apple Silicon (M1/M2/M3/M4) — Intel Macs not currently supported
- ~3 GB free disk space
- 8 GB RAM recommended

## First-Time Setup

After opening the app, click the gear icon (bottom-right) to go to Settings:

1. **Get a RunPod API key** — required for cloud GPU training
2. **Auto-Setup SSH Key** — generates an SSH key and uploads it to RunPod automatically

That's it — you're ready to train voice models.

## Updates

SomerSVC checks for updates automatically on launch. When a new version is available, you'll get a one-click prompt to install it.
