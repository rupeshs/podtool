<div align="center">

<img src="assets/logo.png" width="112" alt="PodTool logo">

# PodTool

**A fast, lightweight desktop app for managing [Podman](https://podman.io) containers, images, volumes, and networks.**

[![Release](https://img.shields.io/github/v/release/rupeshs/podtool?style=flat-square&color=7c6cf6)](https://github.com/rupeshs/podtool/releases/latest)
[![License](https://img.shields.io/github/license/rupeshs/podtool?style=flat-square&color=7c6cf6)](./LICENSE)
[![Platforms](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-7c6cf6?style=flat-square)](#-download)
[![Built with Tauri](https://img.shields.io/badge/built%20with-Tauri%20v2-24C8DB?style=flat-square&logo=tauri&logoColor=white)](https://tauri.app)

[Features](#-features) • [Download](#-download) • [Getting started](#-getting-started) • [Development](#-development)

<br>

<img src="assets/screenshot.jpg" width="850" alt="PodTool showing a list of containers">

</div>

## ✨ Features

- 📦 **Containers** — start, stop, restart, and remove
- 💾 **Images, volumes, and networks** — browse, filter, and remove
- 📜 **Logs** — search with match highlighting
- 📊 **Live stats** — CPU, memory, network I/O, and disk I/O per container
- 🔍 **Inspect** — readable details for any resource, plus raw JSON
- ✅ **Bulk actions** — select multiple items and remove them together
- 🧹 **Clean up** — clear unused containers, images, volumes, and networks in one action
- 🔌 **Podman machine** — start it right from the app
- 🌗 **Themes** — light, dark, or follow the system
- 🔔 **Tray and updates** — minimizes to the tray and tells you about new versions
- 🪶 **Lightweight** — a single binary under 10 MB, with no Electron

## 📥 Download

| Platform | Get PodTool |
| --- | --- |
| **Windows** | [Installer or portable `.exe`](https://github.com/rupeshs/podtool/releases/latest) |
| **Linux** | [`.AppImage`, `.deb`, or `.rpm`](https://github.com/rupeshs/podtool/releases/latest) |
| **macOS** | No prebuilt download yet, [build from source](#-development) |

## 🚀 Getting started

PodTool only needs the **Podman CLI** on your `PATH`. Podman Desktop is not required.

### Windows

**1. Install the Podman CLI**

```powershell
winget install -e --id Podman.CLI
```

**2. Create the Podman machine** (one time only, in a **new** terminal)

```powershell
podman machine init
```

**3. Open PodTool** and click **Start Podman Machine**.

> [!NOTE]
> Podman on Windows runs containers in WSL 2. If WSL isn't installed yet, run `wsl --install --no-distribution` in an administrator terminal and reboot before step 2.

### Linux and macOS

Install Podman using the [official instructions](https://podman.io/docs/installation), then open PodTool. On macOS, run `podman machine init` once first.

## 💻 Development

You'll need [Node.js](https://nodejs.org), [Rust](https://www.rust-lang.org/tools/install), and the [Tauri prerequisites](https://tauri.app/start/prerequisites/) for your platform.

```bash
git clone https://github.com/rupeshs/podtool.git
cd podtool
npm install
npm run tauri dev
```

<details>
<summary><b>Building a release</b></summary>

<br>

```bash
npm run tauri build -- --no-bundle   # binary only, no installer
npm run tauri build                  # binary + OS installer
```

On Windows, the first full build downloads the WiX Toolset and NSIS to create the installers. If that download times out, use `--no-bundle` to get a working binary in `src-tauri/target/release/`.

</details>

<details>
<summary><b>Checking your changes</b></summary>

<br>

```bash
npx tsc --noEmit              # typecheck the frontend
cd src-tauri && cargo check   # typecheck the Rust backend
```

There's no automated test suite yet, so please also try your changes in the app against a real Podman install.

</details>

## 🤝 Contributing

Bug reports, ideas, and pull requests are welcome. [Open an issue](https://github.com/rupeshs/podtool/issues) to get started.

## 📄 License

Released under the [MIT License](./LICENSE).
