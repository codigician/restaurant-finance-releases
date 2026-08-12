# Restaurant Finance Desktop — Releases

Public distribution of **Restaurant Finance Desktop**, a POS application for restaurant table & order tracking. Built with Electron + React + TypeScript, backed by Firebase Firestore with offline-first sync and ESC/POS thermal printing.

---

## Download

Head to the [**Releases**](../../releases) page and grab the latest installer for your platform.

| Platform | File | Notes |
|----------|------|-------|
| **Windows** | `.exe` (Squirrel installer) | Run the installer and launch from the Start Menu |
| **macOS** | `.dmg` | Open, drag to Applications, right-click → Open on first launch |
| **Linux** | `.deb` / `.rpm` | Install with `dpkg -i` / `rpm -i`, or use your package manager |

---

## System Requirements

| | Minimum |
|---|---|
| **OS** | Windows 10+, macOS 11+, Ubuntu 20.04+ |
| **RAM** | 512 MB |
| **Disk** | 200 MB free |
| **Network** | Internet required for first sign-in; works offline after that |

---

## Features

- **Offline-first** — writes queue locally and sync when the network returns
- **Real-time sync** — shares the same Firebase backend as the mobile app; tables, recipes and categories stay in sync across all devices
- **ESC/POS thermal printing** — configure a customer/bar printer and a kitchen printer independently (USB or TCP/IP)
- **Keyboard shortcuts** — `Enter` to send to kitchen, `P` to print bill, `K` to reprint kitchen ticket, `Esc` to go back to tables

---

## Installation

### Windows
1. Download the `.exe` installer from the latest release.
2. Run the installer — it installs silently and launches the app automatically.
3. Future updates are applied automatically in the background.

### macOS
1. Download the `.dmg` from the latest release.
2. Open the `.dmg` and drag **Restaurant Finance Desktop** into your `/Applications` folder.
3. On first launch, right-click the app icon and choose **Open** to bypass Gatekeeper.

### Linux (Debian/Ubuntu)
```bash
sudo dpkg -i restaurant-finance-desktop_*.deb
```

---

## Reporting a Bug

Please open an issue using the [**Bug Report**](.github/ISSUE_TEMPLATE/bug_report.md) template in this repository. Include your OS version, app version (visible in the title bar), and steps to reproduce.

---

## Source Code & Contributing

This repository contains **release artifacts only**. The source code lives at [restaurant-finance-desktop](https://github.com/codigician/restaurant-finance-desktop). Open feature requests and pull requests there.

---

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for details.
