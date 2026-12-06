<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/banner-light.svg">
  <img alt="Tech & Cyber Daily — Ad-free daily tech, cybersecurity and AI magazine" src="docs/assets/banner-dark.svg" width="100%">
</picture>

<br/>

[![Release](https://img.shields.io/github/v/release/wk0t/Tech-Daily?style=flat-square&labelColor=0d1117&color=10b981)](https://github.com/wk0t/Tech-Daily/releases/latest)
[![Platforms](https://img.shields.io/badge/platforms-Win%20%C2%B7%20Android%20%C2%B7%20Linux%20%C2%B7%20iOS-0d1117?style=flat-square&labelColor=0d1117&color=06b6d4)](#install)
[![Sources](https://img.shields.io/badge/RSS%20outlets-27-0d1117?style=flat-square&labelColor=0d1117&color=38bdf8)](#how-it-works)
[![Languages](https://img.shields.io/badge/UI-EN%20%2F%20FR-0d1117?style=flat-square&labelColor=0d1117&color=f59e0b)](#features)
[![License: MIT](https://img.shields.io/badge/license-MIT-0d1117?style=flat-square&labelColor=0d1117&color=22c55e)](LICENSE)

<p>
  <a href="#preview">Preview</a> &nbsp;&middot;&nbsp;
  <a href="#features">Features</a> &nbsp;&middot;&nbsp;
  <a href="#install">Install</a> &nbsp;&middot;&nbsp;
  <a href="#build-it-yourself">Build</a> &nbsp;&middot;&nbsp;
  <a href="#how-it-works">How It Works</a> &nbsp;&middot;&nbsp;
  <a href="#repo-layout">Layout</a> &nbsp;&middot;&nbsp;
  <a href="#license">License</a>
</p>

</div>

---

A daily **tech, cybersecurity, and AI magazine** for PC and mobile — built to replace hopping across fifteen ad-filled sites and cookie banners just to read the stories that actually matter.

The app pulls articles from **27 outlets** (French and English), aggressively filters out non-tech noise (deals, politics), strips ads, translates non-English stories into your chosen language (`EN` / `FR`), and opens every article **right inside the app**. **No account, no ads, no tracking.**

## Preview

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshot.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/screenshot-light.png">
  <img alt="Tech & Cyber Daily editorial reader preview" src="docs/screenshot.png" width="100%">
</picture>

<details>
<summary><strong>Compare Dark &amp; Light themes side by side</strong></summary>

<br/>

| Dark Theme | Light Theme |
| :---: | :---: |
| ![Tech & Cyber Daily dark theme](docs/screenshot.png) | ![Tech & Cyber Daily light theme](docs/screenshot-light.png) |

</details>

<sub>Screenshots use sample articles.</sub>

## Features

| Area | Highlights |
| :--- | :--- |
| **Daily Edition** | Last 24 hours of tech, cyber &amp; AI news — sorted, aggressively filtered, cleaned, translated, with cover images and full in-app text |
| **Cybersecurity Focus** | **Threat alert** banner for critical stories (zero-days, ransomware, actively exploited flaws), daily **threat level**, security quiz, and tip of the day |
| **Reading Comfort** | Search by keyword/topic/source, **tracked topics** (e.g. `ransomware`, `Apple`) floated &amp; highlighted, offline saved stories, read items dimmed, reading time |
| **Quick Comprehension** | One-line **TL;DR summary** at the top of each article and **tap-to-define glossary** for technical terms |
| **Audio &amp; Modes** | **Podcast mode** (hands-free chained voice reading), single-article read-aloud, light/dark themes, 7-day archives, sharing |
| **Bilingual &amp; Updates** | `EN` / `FR` language picker in Settings; passive update banner comparing against `version.json` / latest GitHub release *(never downloads automatically)* |

## Install

All release binaries are on the [**latest release**](https://github.com/wk0t/Tech-Daily/releases/latest) page:

| Platform | File | Notes |
| :--- | :--- | :--- |
| **Windows** | `TechCyberDaily.exe` | Opens today's magazine in your browser. Optional FR edition: `powershell -File pc\TechCyberDaily.ps1 -Lang fr`. Unsigned (SmartScreen &rarr; *More info* &rarr; *Run anyway*). Morning autostart: `pc/enable-autostart.ps1` (`pc/disable-autostart.ps1` to remove). |
| **Android** | `TechCyberDaily.apk` | Android 7.0+. Allow installs from unknown sources (Play Protect warns on sideloaded APKs &rarr; *Install anyway*). |
| **Linux** | `TechCyberDaily-x86_64.AppImage` | `chmod +x TechCyberDaily-x86_64.AppImage && ./TechCyberDaily-x86_64.AppImage` (requires `python3`). |
| **iPhone (iOS)** | `TechCyberDaily-unsigned.ipa` | **Unsigned** `.ipa`. Re-sign with your Apple ID via [AltStore](https://altstore.io) or Sideloadly (EU DMA sideloading; free Apple ID requires re-signing every 7 days, developer account lasts 1 year). |

## Build It Yourself

| Target | Command / Workflow | Requirements |
| :--- | :--- | :--- |
| **Windows (`.exe`)** | `pc\build_exe.ps1` | Nothing extra — uses Windows' built-in C# compiler |
| **Android (`.apk`)** | `android\build_apk.ps1` | JDK 17 + Android SDK `build-tools 34` (`aapt` + `d8` + `apksigner`, **no Gradle**) |
| **Linux (`.AppImage`)** | `linux/build_appimage.sh` or `.github/workflows/build-linux.yml` | Runs automatically on `v*` tags or manual *workflow_dispatch* |
| **iOS (`.ipa`)** | `cd ios && xcodegen generate` or `.github/workflows/build-ios.yml` | macOS + Xcode 16 + XcodeGen (runs on `v*` tags or *workflow_dispatch*) |

> [!NOTE]
> The Android signing key (`techcyber.jks`) is deliberately excluded from the repository — `android\build_apk.ps1` generates one on first build.

## How It Works

```mermaid
flowchart LR
    RSS["27 Public RSS Feeds\n(EN & FR)"] -->|Direct fetch| ENG["PC: PowerShell Engine\nAndroid: Java Bridge"]
    ENG -->|Strip ads & noise| EXT["Full Article Extractor"]
    EXT -->|Optional EN/FR| TR["Google Translate\n(public free endpoint)"]
    TR --> UI["Shared Editorial Web UI\n(local device only)"]
```

Nothing goes through an intermediary server, and **nothing is stored anywhere except on your device**.

## Repo Layout

```text
pc/            Windows PowerShell engine, autostart scripts, and .exe packager
android/       WebView + native Java bridge (CORS bypass, encoding handling) + .apk builder
linux/         AppImage build recipe
ios/           Swift WKWebView recipe + XcodeGen configuration
docs/          Screenshots and README visual assets
version.json   Published version metadata used by the in-app update check
```

## License

[MIT](LICENSE) — personal project provided as-is. Articles remain the property of their respective outlets, and every story keeps a direct link to its original source.
