# hy-memhub-win

English | [中文](README.zh.md)

> **Non-official build notice**
>
> This repository is a **distribution repository for Windows desktop installers** adapted and built by a third party (the community) for the [Tencent-Hunyuan/Hy-Memory](https://github.com/Tencent-Hunyuan/Hy-Memory) project.
> This repository is **not affiliated with, partnered with, or endorsed by** Tencent, the Hunyuan team, or the Hy-Memory project officially. The installers here are **not official releases** and do not represent the official position.
> To download the official version or view the official source code, please go to [Tencent-Hunyuan/Hy-Memory](https://github.com/Tencent-Hunyuan/Hy-Memory).

This repository **only publishes prebuilt Windows installers and documentation; it does not contain source code**. The official project is open source under the Apache License 2.0; for source code, architecture, and full documentation, see the official repository.

> **About the interface**: This Windows Community Edition is not a simple port of the official interface. It is **based on the official release but has undergone a major UI rework (a "heavily modified" build, or 魔改 as the Chinese community calls it)**: the desktop window and sidebar have been rewritten, a dark/light dual-theme system has been introduced, the Overview, App Access, Memory Library, Model Usage, and Runtime Status pages have been redesigned, and a dedicated Windows desktop tray popover has been added. The data layer, local Core, and host-integration capabilities follow the official project.

---

## Interface Preview

> The screenshots below are taken from this Windows community build. The interface has been extensively reworked (heavily modified) on top of the official release, and includes both dark and light themes, redesigned feature pages, and a standalone tray popover.
> All memory and conversation text in the screenshots is **sample content for demonstration** and does not represent any real user data.

### Dark / Light Theme Support

| Dark theme · Overview | Light theme · Overview |
| --- | --- |
| ![Overview · Dark theme](docs/screenshots/overview-dark.png) | ![Overview · Light theme](docs/screenshots/overview-light.png) |

### Desktop Tray Widget

The desktop tray popover shares the same design system and themes as the main application: the three metrics at the top come from the same source as the overview in the main window (raw conversations / current mode / last update), and below them are the live import stream and recent tasks.

| Tray popover · Dark | Tray popover · Light |
| --- | --- |
| ![Desktop tray popover · Dark](docs/screenshots/tray-popover-dark.png) | ![Desktop tray popover · Light](docs/screenshots/tray-popover-light.png) |

### App Access Management

Manage AI applications on this machine in one place: which apps can read conversations, which apps have permission to use memory, and where the data flows. You can view details per application and revoke authorization for an individual app. Memory-use states use one shared vocabulary: Not connected / Pending approval / Connection error / Disconnected / Connected / Unsupported.

![App access management](docs/screenshots/applications-dark.png)

### Memory Library Management

A layered memory view (L0–L7) with a two-column library list / detail layout, supporting search, filtering, source and emotion tags, correction, and deletion.

![Memory library management](docs/screenshots/memory-library-dark.png)

### Model Usage

Per-model call counts, input/output tokens, and usage trend charts, with a switchable time range; the trend aggregates by 10 minutes (today) / hour (this week) / day (all), and legends show bare model names.

![Model usage](docs/screenshots/model-usage-dark.png)

### Settings

The Settings page uses a separate grouped navigation layout, with a unified title specification across its 7 sub-pages; page descriptions have moved into an info icon next to the title and can be viewed on hover or keyboard focus.

![Settings · Memory mode](docs/screenshots/settings-memory-dark.png)

> **Rounded content panel**: The window frame (title bar / sidebar / bottom bar) uses a single unified frame color, and the main content area sits flush against the window edges as a `--bg` rounded panel (14px radius on the top-left corner only), consistently across dark and light themes.
>
> **Unified title and page standards**: Site-wide page titles are standardized at 20px/600 (24px top padding), and Settings sub-page titles at 18px/600; title areas share consistent left/right alignment, descriptive copy is no longer permanently visible on the page and instead appears in an ⓘ icon next to the title (shown on hover / focus), and page action areas are consistently right-aligned.

---

## Download

Please download the latest version from the [Releases](../../releases) page of this repository. Do not commit or store installers in this repository's git history.

| Item | Value |
| --- | --- |
| Release version | `v1.0.8-win.6` |
| Installer | `MemHub-1.0.8-win-x64-unofficial.exe` |
| Platform | Windows 10 / 11 x64 |
| Installer size | approx. 269.8 MB (282,945,722 bytes) |
| Build date | 2027-01-01 |

Each Release also provides a `SHA256SUMS.txt`; verify the checksum after downloading and before installing.

## System Requirements

- Windows 10 (version 1809 or later) or Windows 11, x64 architecture
- We recommend at least 2 GB of free disk space (includes the local Core runtime and the built-in embedding model)
- No separate installation of Python, Node.js, or a package manager is required

## Installation

1. Download `MemHub-1.0.8-win-x64-unofficial.exe` and `SHA256SUMS.txt` from the Release page.
2. Verify the SHA256 hash in PowerShell (it should match the value in `SHA256SUMS.txt`):

   ```powershell
   Get-FileHash .\MemHub-1.0.8-win-x64-unofficial.exe -Algorithm SHA256
   ```

   Checksum for the current version:

   ```text
   d696f5291713bdd263aaf5a313e44152a61b91d65d5777751dfbb8b497b1f2b1  MemHub-1.0.8-win-x64-unofficial.exe
   ```

3. Double-click to run the setup wizard. The installer lets you choose a custom installation directory and creates desktop shortcuts by default.
4. On first launch, you will be guided through initialization and model configuration, and the local Core runtime is prepared on this machine.

### About the Windows SmartScreen Warning

This installer is **not Authenticode code-signed**, so Windows may display "Windows protected your PC" / "Unknown publisher". This is normal behavior for unsigned programs and **does not mean the installer is necessarily safe** — be sure to complete the SHA256 verification above and confirm that the file comes from this repository's Releases page before choosing "More info → Run anyway".

## What's in This Build

- A Windows desktop community adaptation built on the official open-source project:
  - Electron desktop main application with a custom-drawn window UI
  - Windows tray icon, tray popover, and exit behavior
  - Desktop UI for App Access management, memory-usage permissions, diagnostics, and more
  - Local Core (frozen Python runtime + built-in embedding model) and packaging of the host-bridge / CLI
  - UI and copy adjustments for Chinese-language scenarios
- License files bundled with the installer: `resources/LICENSE`, `resources/NOTICE`, `resources/THIRD_PARTY_NOTICES.md`, `resources/SBOM.spdx.json`

---

## Known Limitations

- **Windows x64 only**; no macOS / Linux builds are provided.
- **Unsigned**: SmartScreen may warn; if your enterprise environment has a code-signing policy, check with your administrator first.
- **No auto-update**: new versions must be downloaded manually and installed over the existing installation; in-app features such as "Check for updates" are not configured for this distribution channel.
- **Non-official**: the interface and features come from a community adaptation branch and may differ from later official versions; the official project does not provide support for this build.
- **Host integration**: integration with third-party hosts such as WorkBuddy, Codex, and Claude Code depends on each host's own version, configuration files, and permissions; after a host upgrade, re-integration or fixes may be required.
- This repository does not guarantee any data migration or rollback capability; back up your local data before upgrading or uninstalling.

## Privacy and Data

- The application is designed to be local-first. Data is stored by default in the current user's directory (e.g. `%USERPROFILE%\.one-memory`) and in the system application data directory; back it up before uninstalling or reinstalling.
- This repository only distributes installers and does not collect or upload any user data. Network activity while the application is running (e.g. calling the model services you configure in the app, downloading or verifying model resources) is determined by your configuration.
- When filing an issue, do not include API keys, real conversation content, personal paths, or other sensitive information; redact logs first.

## License and Notices

- This project is licensed under the **Apache License 2.0**, see [`LICENSE`](./LICENSE) in this repository.
- The original copyright and attribution notice is in [`NOTICE`](./NOTICE):
  `One Memory · Copyright 2026 Tencent`
- Third-party component attributions and license information are in [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md) and [`SBOM.spdx.json`](./SBOM.spdx.json), and are distributed together with the installer.
- **Modification notice**: Pursuant to Section 4(b) of the Apache License 2.0, what this repository releases is a modified version of the original project (Windows desktop adaptation, UI and packaging changes); the original copyright, license, and attribution notices are retained unchanged.
- There is no trademark license or official endorsement between this repository and the official project; names and marks such as "MemHub", "Hy Memory", "Tencent", and "Hunyuan" belong to their respective owners and are used here only to indicate the project from which this work is derived.

## Feedback

- For questions, suggestions, and compatibility feedback about **this Windows community build**, please open an issue in this repository and include: the version number (see "Settings → About" / 设置 → 关于), your Windows version, steps to reproduce, expected/actual results, and redacted logs.
- For general issues with the official project itself, please use the official channels at [Tencent-Hunyuan/Hy-Memory](https://github.com/Tencent-Hunyuan/Hy-Memory); please do not report problems with this community build to the official repository.
- Before filing, please read [`SECURITY.md`](https://github.com/Tencent-Hunyuan/Hy-Memory/blob/main/SECURITY.md) (do not disclose details of security vulnerabilities in public issues) and [`CODE_OF_CONDUCT.md`](https://github.com/Tencent-Hunyuan/Hy-Memory/blob/main/CODE_OF_CONDUCT.md).

## Build Information

| Item | Value |
| --- | --- |
| Release tag | `v1.0.8-win.6` |
| Desktop version | `1.0.8-win.6` (release tag injected at build time; shown in the app sidebar and under "Settings → About → Windows desktop version" / 设置 → 关于 → Windows 桌面端版本; the bundled Core version is `1.0.8`) |
| Adaptation branch commit | `478f703` (community Windows adaptation branch, not included in the official repository) |
| Build environment | Windows 11 x64 · Electron 44 · NSIS (`assisted` setup wizard) |
| Build date | 2027-01-01 |

> The Commit shown under "Settings → About" in the app is the commit ID of the community adaptation branch; it cannot be found in the official GitHub repository, which is expected.
