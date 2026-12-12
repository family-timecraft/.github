# Family TimeCraft

An Open-Source, Privacy-Preserving Digital Wellbeing Platform for Modern Linux

## Coming soon

---

## Overview

TimeCraft is a digital wellbeing and screen-time management platform designed specifically for families using Linux desktop environments.

Rather than functioning as restrictive surveillance software or cloud-connected monitoring tools, TimeCraft establishes a transparent partnership between parents and children. It pairs native screen-time awareness with collaborative gamification, allowing children to earn entertainment time and virtual rewards by completing everyday responsibilities such as studies, household chores, and physical activity.

---

## Core Pillars for Families

### 1. Data Sovereignty and Zero-Telemetry Privacy

* **Local-First Storage**: All detailed application usage logs, active window titles, and session histories reside exclusively on your home computer in local SQLite databases.
* **No Cloud Surveillance**: Browsing habits, private window titles, and personal activity logs are never transmitted to corporate servers, commercial analytics platforms, or external clouds.
* **GDPR Privacy by Design**: Fully compliant with European privacy regulations (GDPR Article 25) regarding data minimization for minors.

### 2. Partnership and Positive Reinforcement

* **Collaborative Agreements**: Replaces arbitrary lockouts and secret monitoring with explicit family rules and clear daily allowances.
* **Task Engine and Bonus Time**: Children view their daily checklist and submit tasks for confirmation. Completed tasks immediately unlock bonus screen time.
* **Permanent Coin Economy**: Tasks can also award virtual coins that never expire overnight. Children can save coins in their personal wallet, fostering patience, budgeting skills, and long-term goal setting.

### 3. Seamless Cross-Device Supervision

* **Instant Mobile Companion**: Parents and children can access the platform from any smartphone or tablet via an installable Progressive Web Application (PWA).
* **Stateless Synchronization**: Remote interactions (approving tasks, granting extra time, viewing current status) route through an encrypted, stateless relay. The server acts purely as a real-time router and retains zero personal family data.

---

## Key Features

* **Native Wayland and GNOME Compatibility**: Operates seamlessly within modern Wayland display servers and GNOME Shell on Ubuntu, Fedora, and Debian-based distributions.
* **Intelligent Application Categorization**: Automatically categorizes software into Education, Development, Entertainment, or Gaming using flexible matching rules.
* **Curfew and Schedule Enforcement**: Defines strict quiet hours (such as bedtime or study hours) during which recreational applications are suspended.
* **Parental Security Controls**: Settings and limit modifications are protected by administrative password hashing.
* **Community Presets**: Import curated, community-tested rules for identifying educational tools, popular games, and productivity applications without manual configuration.

---

## Ecosystem Repositories

The platform is maintained as a collection of focused, open-source repositories under the family-timecraft organization:

| Repository | Description | Key Technologies |
| :--- | :--- | :--- |
| [**timecraft-desktop-linux**](https://github.com/family-timecraft/timecraft-desktop-linux) | Primary desktop application, administrative dashboard, and settings interface | Tauri v2, Rust, SolidJS, SQLite |
| [**timecraft-wayland-tracker**](https://github.com/family-timecraft/timecraft-wayland-tracker) | Background system service capturing active window sessions on Wayland | Python 3, D-Bus, SQLite (WAL) |
| [**gnome-shell-extension-focused-window**](https://github.com/family-timecraft/gnome-shell-extension-focused-window) | Native GNOME Shell bridge reporting active window metadata to session D-Bus | JavaScript (GJS, ESM), Mutter API |
| [**timecraft-ts-shared**](https://github.com/family-timecraft/timecraft-ts-shared) | Shared domain contracts, message envelopes, and schema definitions | TypeScript, Zod |
| [**timecraft-ui-shared**](https://github.com/family-timecraft/timecraft-ui-shared) | Shared SolidJS UI component library for the TimeCraft clients | SolidJS, TypeScript |
| [**timecraft-community-presets**](https://github.com/family-timecraft/timecraft-community-presets) | Open catalog of application categorization rules and daily schedule templates | JSON Schema, Declarative Rules |

---

## Getting Started

### Availability During Active Development

During the period of active development, the desktop and tracker repositories remain closed. Prebuilt assemblies are available at [https://github.com/family-timecraft/.github/releases](https://github.com/family-timecraft/.github/releases) — each release ships the `.deb`, the `.AppImage`, and a `SHA256SUMS` file. The `.deb` package is in the process of testing.

### Desktop Installation

TimeCraft is packaged for Debian and Ubuntu distributions as an all-in-one system package. The installer sets up the desktop user interface, background tracker, and system integrations in a single step:

> [!WARNING]
> **Never install packages from third-party sources if you do not understand what you are doing, have not reviewed the code, or do not trust the author.** If any of these apply to you, do not install this package.

```bash
# Download the release package
# Install package and system dependencies
sudo apt install ./timecraft_amd64.deb
```

Once installed, launch **TimeCraft** from your system applications menu. Follow the onboarding wizard to configure the administrative parent password and default family schedules.

> [!TIP]
> If you know me personally on [LinkedIn](https://www.linkedin.com/in/ruslan-kryvko/), you can test the package and report your experience directly.

### AppImage (Try Without Installing)

An alternative way to try the app is the personal AppImage: a single file with no installation, no `sudo`, and nothing written outside your home directory.

1. Download `timecraft-desktop_<version>_amd64.AppImage` and `SHA256SUMS` from the [releases page](https://github.com/family-timecraft/.github/releases).
2. Verify the download:

   ```bash
   sha256sum --ignore-missing -c SHA256SUMS
   ```

3. Make it executable and run it:

   ```bash
   chmod +x timecraft-desktop_*.AppImage
   ./timecraft-desktop_*.AppImage
   ```

The image carries the background collector and the GNOME Shell extension, so tracking needs no system-wide installation.

#### The Setup Tab

When TimeCraft runs from an AppImage, a **Setup** tab appears as the first tab of the window. It exists only for this launch type — it is hidden in the managed `.deb` install and during development — and walks you through everything the image cannot do on its own:

![TimeCraft Desktop Setup tab showing all settings](images/desktop-setup-tab.png)

* **Host prerequisites** — a live check of the session and display environment the tracker depends on.
* **Window-tracking extension** — installs and enables the GNOME Shell extension that reports the focused window, showing its state from *Not installed* through *Installed* to *Active*.
* **Background collector** — starts, stops, and supervises the Wayland collector for your account.
* **Launcher and login start** — creates an app-menu and Desktop launcher pointing at the image file, and optionally starts TimeCraft at login. Both write only under your home directory and can be removed from the same tab.

### Mobile Pairing

> [!NOTE]
> Mobile pairing and the PWA client are currently not available for public testing.

To monitor and approve tasks from a smartphone:

1. Open **TimeCraft Desktop** and navigate to the **Connected Devices** section.
2. Select **Pair New Device** to generate a secure, single-use pairing QR code.
3. Open the camera or browser on your mobile device, scan the code, and choose your access mode (Parent or Child).
4. Save the page to your home screen for immediate, full-screen mobile access.

---

## Open Source Licensing

TimeCraft is dedicated to digital sovereignty and user freedom:

* **Desktop Application, Session Daemon, and Shared Libraries** (`timecraft-desktop-linux`, `timecraft-wayland-tracker`, `timecraft-ts-shared`, `timecraft-ui-shared`): Licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)** to protect against proprietary cloud exploitation.
* **GNOME Shell Integration** (`gnome-shell-extension-focused-window`): Licensed under **GPL-2.0-or-later** in compliance with upstream GNOME Shell standards.
* **Community Presets and Schemas** (`timecraft-community-presets`): Preset, rule, and schedule data and their schemas are dedicated to the public domain under **CC0-1.0**; tooling code is licensed under the **MIT License**.

---

## Feedback & Bug Reports

Code contributions are not currently accepted; suggestions, bug reports, and comments are welcome. Use the issue forms in the affected repository to file feedback — see the [support guide](https://github.com/family-timecraft/.github/blob/main/SUPPORT.md) for writing effective bug reports and suggestions. Organization-wide policy (commit conventions, review hygiene, linking rules) is documented in the [contributing guide](https://github.com/family-timecraft/.github/blob/main/CONTRIBUTING.md); participation is governed by the [code of conduct](https://github.com/family-timecraft/.github/blob/main/CODE_OF_CONDUCT.md). Security-sensitive reports follow the [security policy](https://github.com/family-timecraft/.github/blob/main/SECURITY.md).
