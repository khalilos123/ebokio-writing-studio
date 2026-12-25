# Ebokio Writing Studio
<img width="2752" height="1536" alt="introducing studio" src="https://github.com/user-attachments/assets/bc00adb5-2d23-467d-b947-c15a9d27189e" />

**The Windows app for [publishing.ebokio.com](https://publishing.ebokio.com)** — your writing room on your own disk. Plan and write your book offline, with the story bible, outline, maps, timeline, goals and cover studio; everything posts to your Ebokio account the moment you're back online.

Free with any Ebokio account. AI features (Muse, portraits, cover tools) run on Premium and Pro.

## Download

**[publishing.ebokio.com/download](https://publishing.ebokio.com/download)** — the download page shows the current version, its SHA-256, and the walkthrough for Windows SmartScreen (the installer is not yet code-signed, so Windows shows "Windows protected your PC" → *More info* → *Run anyway*).

<!-- latest-edition -->
Latest edition: **0.2.1** — [Ebokio-Writing-Studio-Setup-0.2.1.exe](https://github.com/khalilos123/ebokio-writing-studio/releases/download/v0.2.1/Ebokio-Writing-Studio-Setup-0.2.1.exe) · [release notes](https://github.com/khalilos123/ebokio-writing-studio/releases/tag/v0.2.1) · SHA-256 `f0784b412f7c03b1cef81260b7b68ac38b1b6c90fe284855aca95a341b3674f2`
<!-- /latest-edition -->

Requirements: Windows 10 or 11, 64-bit.

## What this repository is

This repository holds **only** the released installers and their signed update manifests. It is the feed the installed app checks for new editions: an update is downloaded in the background and installs when you close the app.

- `Ebokio-Writing-Studio-Setup-<version>.exe` — the installer (installs per-user, no admin rights)
- `latest.yml` / `beta.yml` — the update manifest, plus its `.sig` (ed25519 signature verified by the app before it downloads anything)
- `.blockmap` — lets updates download only what changed

There is no source code here. The app is built from the Ebokio publishing codebase.

## Channels

- **stable** — `latest.yml`; what the download page offers.
- **beta** — `beta.yml`; opt in from the app's Settings → Updates.

## Privacy

The app talks only to `api.ebokio.com` and, for updates, to this repository's releases. It keeps your library in `%APPDATA%\Ebokio Studio` and never uploads diagnostics without you exporting them yourself.

---

© Ebokio Ltd
