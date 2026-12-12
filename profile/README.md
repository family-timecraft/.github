# Family TimeCraft

Privacy-first screen-time management and positive habit building for families on Linux.

> [!IMPORTANT]
> **Public alpha (v0.1.0) & source transparency.** The GNOME Shell extension, the Wayland usage tracker, the shared SQLite schemas and domain contracts, and the UI library are already open source. The main desktop application repository — which houses the Tauri interface, the local rules engine, and collector packaging — remains private during active stabilization and will be published under AGPL-3.0 before the v1.0 release.

## Overview

Traditional parental controls rely on silent surveillance, cloud tracking, and arbitrary lockouts — often sparking conflict at home and failing to work properly on modern Linux desktops.

TimeCraft takes a collaborative approach. Instead of spying, it builds clear agreements between parents and kids. Children view their daily screen-time allowances alongside a checklist of real-world responsibilities (homework, chores, reading, outdoor time) and earn extra play time or permanent virtual coins when they complete them.

## Screenshots

Every tab of the desktop shell, in navigation order. The Setup capture is real; the other eight are placeholders in [`profile/images/`](https://github.com/family-timecraft/.github/tree/main/profile/images) — dropping a real capture over the placeholder file makes it render.

| | |
| :--- | :--- |
| **Setup** (AppImage only) ![Setup tab](images/desktop-setup-tab.png) | **Dashboard** ![Dashboard tab — screenshot pending](images/desktop-dashboard-tab.png) |
| **Details** ![Details tab — screenshot pending](images/desktop-details-tab.png) | **Rules** ![Rules tab — screenshot pending](images/desktop-rules-tab.png) |
| **Todos** ![Todos tab — screenshot pending](images/desktop-todos-tab.png) | **Coins** ![Coins tab — screenshot pending](images/desktop-coins-tab.png) |
| **Bonus** ![Bonus tab — screenshot pending](images/desktop-bonus-tab.png) | **Devices** ![Devices tab — screenshot pending](images/desktop-devices-tab.png) |
| **Settings** ![Settings tab — screenshot pending](images/desktop-settings-tab.png) | |

## Why TimeCraft?

### 1. 100% Local-First & Zero Telemetry

* **Your data stays home:** window activity logs and session histories live strictly on your machine in a local SQLite database.
* **No cloud tracking:** browsing habits and window titles are never sent to external servers or analytics platforms.
* **Privacy by design:** built around strict data-minimization principles for minors (GDPR Article 25).

### 2. Positive Reinforcement Over Punishment

* **Transparent rules:** clear daily budgets and quiet hours replace sudden, unexplained lockouts.
* **Earn bonus time:** kids submit completed chores or study blocks to immediately unlock extra screen time.
* **Persistent coin wallet:** tasks can award virtual coins that carry over day to day, helping children practice saving and goal-setting.

### 3. Built for Modern Linux

* **Native Wayland & GNOME support:** a lightweight GNOME Shell bridge and D-Bus communication instead of legacy X11 hacks.
* **Flexible app categorization:** group installed apps into Education, Development, Entertainment, or Gaming using custom matching rules (curated community presets coming soon).
* **Two deployment modes:** use the portable AppImage for personal time tracking, or deploy the `.deb` package for tamper-resistant family enforcement.

## Project Roadmap & Status

* [x] GNOME Shell window bridge, Wayland usage tracker, shared contracts & UI library (open source & ready)
* [x] Desktop app, local rules & usage collector engine (signed alpha v0.1.0 binaries; `.deb` installer in testing)
* [ ] Community rule presets (in progress — repository public, preset bundles in development)
* [ ] Open-sourcing the desktop repository (in progress — planned before v1.0)
* [ ] Mobile companion PWA & stateless relay (in development — closed source and not planned for open publication; not yet available for public testing)

## Ecosystem Architecture

TimeCraft is organized into modular repositories:

| Repository | Role | Status |
| :--- | :--- | :--- |
| [**gnome-shell-extension-focused-window**](https://github.com/family-timecraft/gnome-shell-extension-focused-window) | GNOME Shell 45+ extension exposing active window metadata over the session D-Bus | Public · GPL-2.0-or-later |
| [**timecraft-wayland-tracker**](https://github.com/family-timecraft/timecraft-wayland-tracker) | Unprivileged Wayland usage collector running as a systemd user service (SQLite, WAL) | Public · AGPL-3.0 |
| [**timecraft-ts-shared**](https://github.com/family-timecraft/timecraft-ts-shared) | TypeScript domain contracts, message envelopes, and SQLite DDL | Public · AGPL-3.0 |
| [**timecraft-ui-shared**](https://github.com/family-timecraft/timecraft-ui-shared) | SolidJS component kit shared by the TimeCraft clients | Public · AGPL-3.0 |
| [**timecraft-community-presets**](https://github.com/family-timecraft/timecraft-community-presets) | App categorization rules and schedule templates (bundles in development) | Public · CC0-1.0 data / MIT tooling |
| [**timecraft-desktop-linux**](https://github.com/family-timecraft/timecraft-desktop-linux) | Tauri v2 + Rust desktop application, settings interface, and collector packaging | Private during alpha · AGPL-3.0 at v1.0 |

The mobile companion PWA and the stateless relay behind phone-side approvals are under active development in private repositories. This code is **closed source and not planned for publication**.

## Getting Started

Prebuilt release files (`.AppImage`, `.deb`, and `SHA256SUMS`) are published on the [public alpha releases page](https://github.com/family-timecraft/.github/releases) while the desktop repository stays private. Choose the installation mode that fits your use case.

### 1. Personal mode & quick evaluation: AppImage (no root)

Best for personal time management or previewing the UI safely without modifying system files. Because it runs strictly in user space without elevated privileges, it is not intended for tamper-resistant parental enforcement.

1. Download `timecraft-desktop_<version>_amd64.AppImage` and `SHA256SUMS` from the [public alpha releases](https://github.com/family-timecraft/.github/releases).
2. Verify file integrity before running:

   ```bash
   sha256sum --ignore-missing -c SHA256SUMS
   ```

3. Make it executable and launch:

   ```bash
   chmod +x timecraft-desktop_*.AppImage
   ./timecraft-desktop_*.AppImage
   ```

When launched as an AppImage, a built-in **Setup** tab walks you through enabling the GNOME Shell extension, starting the background collector, and optionally adding an app-menu shortcut or autostart entry.

#### The Setup tab

The **Setup** tab appears as the first tab of the window only for this launch type — it is hidden in the managed `.deb` install and during development — and walks you through everything the image cannot do on its own:

![TimeCraft Desktop Setup tab showing all settings](images/desktop-setup-tab.png)

* **Host prerequisites** — a live check of the session and display environment the tracker depends on.
* **Window-tracking extension** — installs and enables the GNOME Shell extension that reports the focused window, showing its state from *Not installed* through *Installed* to *Active*.
* **Background collector** — starts, stops, and supervises the Wayland collector for your account.
* **Launcher and login start** — creates an app-menu and Desktop launcher pointing at the image file, and optionally starts TimeCraft at login. Both write only under your home directory and can be removed from the same tab.

### 2. Managed family mode (full parental control): `.deb` package

Required for real parental control and bypass protection on Ubuntu 24.04+ or Debian-based systems. The `.deb` installer configures system-level services, system-wide policies, and stores the SQLite database in a protected system directory so a non-root child account cannot terminate the tracker or tamper with rules.

> [!CAUTION]
> **The `.deb` package is in active testing and may still contain critical bugs.** Install it only if you accept that risk; for evaluation, prefer the `.AppImage` above, which does not touch system files.

> [!WARNING]
> **Never install packages from third-party sources if you do not understand what you are doing, have not reviewed the code, or do not trust the author.** If any of these apply to you, do not install this package.

> [!NOTE]
> **Security & verification note.** Because the desktop and collector repository is still private during alpha testing, we recommend verifying the `SHA256SUMS` file, auditing our open-source GNOME Shell extension, Wayland tracker, and SQLite schemas, or testing the AppImage first before installing a `.deb` package with sudo. Releases are signed off by [@antmuraha](https://github.com/antmuraha).

```bash
sudo apt install ./timecraft_amd64.deb
```

Launch **TimeCraft** from your applications menu to configure the administrative parent password and family schedules.

### Mobile companion (not yet available)

> [!NOTE]
> Mobile pairing and the PWA client are currently not available for public testing. The roadmap above tracks their release.

## Security Model & Child-Bypass Prevention

To prevent children from disabling tracking or altering time limits, TimeCraft relies on standard Linux privilege separation when deployed via the `.deb` package:

* **Standard user account for kids:** your child must use a standard Linux desktop account without sudo / administrator privileges, while parents manage the system from a separate admin account.
* **System services & policies:** managed installation registers system-level services and configuration policies that an unprivileged user cannot stop, uninstall, or override.
* **Protected database storage:** the SQLite database holding usage logs, coin balances, and active rules is placed in a system-protected path inaccessible for direct editing or deletion by the child's user account.
* **Administrative password lock:** any rule, schedule, or reward adjustments inside the UI require the hashed parent password.

## Feedback, Contribution Policy & Maintainer

TimeCraft is created and maintained by Ruslan Kryvko ([@antmuraha](https://github.com/antmuraha) · [LinkedIn](https://www.linkedin.com/in/ruslan-kryvko/)).

* **Contribution policy:** TimeCraft is open source for transparency, auditing, and personal forks, but external code pull requests are not accepted for the core application and tracker. Organization-wide policy (commit conventions, review hygiene, linking rules) is documented in the [contributing guide](https://github.com/family-timecraft/.github/blob/main/CONTRIBUTING.md).
* **Feedback & bug reports:** bug reports, UX feedback, feature suggestions, and rule-preset ideas are warmly welcome. Please open an issue in the relevant repository (or in [.github/issues](https://github.com/family-timecraft/.github/issues) for desktop client feedback) following the [support guide](https://github.com/family-timecraft/.github/blob/main/SUPPORT.md), or reach out via [email](mailto:muraha.dev+timecraft@gmail.com).
* **Security-sensitive reports:** follow the [security policy](https://github.com/family-timecraft/.github/blob/main/SECURITY.md) instead of public issue filing.
* **Community:** participation is governed by the [code of conduct](https://github.com/family-timecraft/.github/blob/main/CODE_OF_CONDUCT.md).

## Licensing

* **Core applications, daemons & shared libraries** (desktop app, Wayland tracker, shared contracts, UI library): **AGPL-3.0** — protecting against proprietary cloud exploitation.
* **Mobile companion PWA & stateless relay:** closed source, distributed only as part of the alpha, and not planned for publication.
* **GNOME Shell extension:** **GPL-2.0-or-later**, in compliance with upstream GNOME Shell standards.
* **Community rule data & schemas:** **CC0-1.0** (public domain); **tooling:** **MIT**.
