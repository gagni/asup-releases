<div align="center">

<img src="assets/asup.svg" alt="aSup logo" width="112">

# aSup

**The native desktop for AI coding agents.**

Run **Claude Code** and **Codex** side by side, across all your projects, servers and your phone,
from one fast window written in Rust.

[![Latest release](https://img.shields.io/github/v/release/gagni/asup-releases?label=release&color=6d5ce8)](https://github.com/gagni/asup-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/gagni/asup-releases/total?color=6d5ce8)](https://github.com/gagni/asup-releases/releases)
[![Platforms](https://img.shields.io/badge/platforms-Linux%20%7C%20Windows%20%7C%20Android-6d5ce8)](#install)
[![License](https://img.shields.io/badge/free-personal%20use%20and%20small%20organizations-6d5ce8)](LICENSE.md)

[**Download**](https://github.com/gagni/asup-releases/releases/latest) · [Install](#install) · [Features](#features) · [Comparison](#how-asup-compares) · [Add-ons](#add-ons) · [FAQ](#faq)

<img src="assets/asup-demo.webp" alt="aSup running four agents at once on three projects: one asks for an approval, the others finish with their tests and changed files" width="900">

<sub>Four agents on three projects, 2x speed. [Download the full demo](https://github.com/gagni/asup-releases/raw/main/assets/asup-demo.mp4) (84 s, MP4, 8 MB).</sub>

</div>

---

aSup is a desktop app built around AI agents, not around a text editor. It drives the official
**Claude Code** and **Codex** agents with your own accounts, runs dozens of conversations at once,
and gives them everything they need: files, terminals, Git, servers, databases, documents, a
browser, and a phone app to follow them from anywhere.

It is written in Rust with [GPUI](https://www.gpui.rs), the GPU-accelerated UI framework of the Zed
editor. No Electron and no web view for the interface: the window is built to stay around
**100 MB of RAM** and close to **0% CPU when idle**, even with many agents at work.

<p align="center"><img src="assets/screenshots/agents.webp" alt="aSup: a Claude Code conversation with its tests and a latency chart, next to the projects, Git and servers" width="900"></p>

## Why aSup

| | |
|---|---|
| ⚡ **Light and fast** | Native code drawn by the GPU. Nothing redraws or polls while nothing changes, and the interface never waits for the disk or the network. |
| 🤖 **Your agents, your accounts** | Claude Code and Codex with your Claude or ChatGPT plan, or an API key. Several Claude accounts, switched automatically when one reaches its usage limit. |
| 🗂️ **Dozens of conversations at once** | Tabs, split grid, workspaces, unread badges, and a notification when an agent finishes or needs you. |
| 🧰 **Everything built in** | 40+ MCP servers ready for your agents: terminal, servers, Kubernetes, databases, Git forges, tickets, mail, documents, browser. |
| 🌍 **Work anywhere** | Agents on SSH hosts, WSL and containers, a headless server mode, and an Android app with end-to-end encryption. |
| 💸 **Fewer tokens spent** | The prompt cache of long conversations kept warm, a warning before an expired context is sent again, summaries to go on from a fresh context. |
| 🔒 **Private** | No telemetry, no aSup account, no aSup cloud. Signed updates. |

```mermaid
flowchart LR
    phone["📱 aSup mobile<br/>(Android)"]
    subgraph pc["Your PC"]
        app["aSup"]
        cc["Claude Code"]
        cx["Codex"]
        mcp["40+ built-in<br/>MCP servers"]
        app --> cc
        app --> cx
        cc --> mcp
        cx --> mcp
    end
    remote["SSH hosts · WSL · containers"]
    phone -.->|end-to-end encrypted, peer-to-peer| app
    app -->|SSH| remote
```

## Install

**Linux** (x86_64): aSup and every add-on, each file checked against the signed catalog.

```bash
curl -fsSL https://raw.githubusercontent.com/gagni/asup-releases/main/install.sh | sh
```

**Windows 10 or later** (x86_64), in PowerShell:

```powershell
irm https://raw.githubusercontent.com/gagni/asup-releases/main/install.ps1 | iex
```

or download and run [`install.bat`](https://raw.githubusercontent.com/gagni/asup-releases/main/install.bat).
Run the installer again to update. aSup alone, without its add-ons: `sh -s -- --no-addons` after the
pipe on Linux, `install.bat -NoAddons` on Windows. The Linux installer needs `curl`, `tar`, `zstd`,
`unzip` and `python3`.

**Android**: install the `asup-mobile-*.apk` file of the [releases page](https://github.com/gagni/asup-releases/releases),
then pair the phone by scanning the QR code shown by aSup.

Then start `asup`. The welcome assistant installs Claude Code and Codex if they are missing and signs
you in. Prefer a single file? The `asup-light-*` archive of the [latest release](https://github.com/gagni/asup-releases/releases/latest)
holds one executable, with no installer; add-ons install later from the Extensions view.

| | Linux | Windows |
|---|---|---|
| CPU | x86_64 | x86_64 |
| System | A recent distribution with a Vulkan driver (Mesa or your GPU vendor's) | Windows 10 or later |
| Agents | Claude Code and/or Codex, installed by the welcome assistant | Same |

macOS is not supported yet. Every file, option and folder: [INSTALL.md](INSTALL.md). Configuring
aSup without the interface: [CONFIG.md](CONFIG.md).

## Features

### 🤖 Agents and conversations

- **Claude Code and Codex** in the same window, each with its model, mode and reasoning effort.
  Switch the agent or the model in the middle of a conversation, with the cost shown before you confirm.
- **Several Claude accounts**: 5-hour and 7-day usage gauges, one-click switch, and automatic
  rotation when an account reaches its limit.
- **Tabs, split grid and workspaces**, saved layouts, closed-tab history, unread badges and desktop
  notifications when an agent finishes or waits for an approval.
- **Approvals as cards**, and command rules that block a command (`git push`, `rm -rf`) or ask for
  approval, even in auto mode, wherever it hides in the line (`&&`, `$(…)`, `bash -c`, `sudo`).
- **Fork, threads and summaries**: fork a conversation, open a side thread, or go on from a summary
  in a fresh context.
- **Search every conversation**, Claude and Codex alike, by words or by meaning.
- **Supervisor**: an agent that drives aSup itself, by text or voice. It reads the screen and opens
  views, tabs, files, servers and pages for you.
- **Tasks and workflows**: a prompt run every N minutes or on a cron schedule until a condition is
  met, and pipelines of agents.
- **Voice**: local dictation, reading aloud and translation of any message.
- **Skills, MCP servers and shared instructions**, for one workspace or for every agent.
- **Usage under control**: context gauge, prompt cache timer, the cache of long unread
  conversations kept warm, and an optimized mode that trims what every request carries.

### 🧑‍💻 Code, files and Git

- **Files**: a tree with search in names and contents, search and replace across the project, go to
  file (Ctrl+P), drag and drop, undo, and file comparison you can edit.
- **Viewer and editors**: code with language intelligence, a minimap, sticky scroll, an outline and
  breadcrumbs; Markdown edited like a document, CSV as a spreadsheet with filters and formulas, text
  files of several gigabytes, JSON and YAML trees, images, videos and archives.
- **Terminal and debugger**: an integrated terminal with shell integration, a debugger (DAP) with
  compound launches and inline values, and extensions from the VS Code Marketplace or Open VSX for
  languages, debugging, source control and tests.
- **Git and forges**: changes, history and branches, a three-way merge editor; GitLab and GitHub
  pipelines with their job logs, merge requests, protected branches, and a search of your
  repositories by meaning.
- **Tickets**: GitLab, GitHub, Linear, Notion and Trello, watched for you and handled by your agents.
- **HTTP requests**: a Postman-style client that your agents can use too.
- **Vision** (add-on): a map of a project's architecture (front end, back end, data, services).

<p align="center"><img src="assets/screenshots/code.webp" alt="aSup: the files a turn changed, with their diff, next to the project's Git panel" width="900"></p>

### 🖥️ Machines and infrastructure

- **Remote machines**: every host of your `~/.ssh/config`, WSL distributions, Docker and Podman
  containers. Agents run there, driven from this PC.
- **Servers**: live and historical monitoring (CPU, memory, disks, network, processes, containers),
  profiling, port forwarding, SSH keys and file transfers.
- **Infrastructure**: Kubernetes and Docker Swarm clusters; databases (PostgreSQL, MySQL and MariaDB,
  SQLite, Redis, MongoDB, Elasticsearch and OpenSearch, Cassandra and ScyllaDB, StarRocks, LevelDB);
  message brokers (Kafka, NATS, RabbitMQ); container registries; storage (S3, SFTP, FTP, WebDAV);
  observability and network tools.
- **Monitor**: every Claude and Codex process of your PC, started by aSup, VS Code or a terminal,
  with its CPU, memory and disk use, grouped by conversation.
- **Headless mode**: `asup --server` on a machine without a screen, `asup --client HOST` to open
  aSup on a remote host.

### 📄 Documents and media

- **Docs, Sheets and Slides** (add-on): Word, Excel and PowerPoint files, edited in pure Rust.
- **PDF** (add-on): annotate, fill and create forms, sign, OCR, redact, compare, edit text and images.
- **Images**, **Montage** (video), **Boards** (UX/UI design) and **Dashboards** as add-ons;
  **Diagrams** built in.
- **Web tabs and the agents' browser** (add-on): screenshots, console, network, performance traces and
  Lighthouse audits for your agents.
- **Screen recording**, screenshots and a color picker.

<p align="center"><img src="assets/screenshots/asup.boards.webp" alt="Boards: three mobile screens and the inspector of a selected button" width="900"></p>

### 💬 Communication and organization

- **Mail and calendar**: IMAP and SMTP, Outlook, Google and Microsoft calendars.
- **Messaging**: Slack, Teams and Mattermost, plus aSup rooms with audio and video calls (add-ons).
- **Organizations**: share with your team without any server, or through a relay server you host.
- **Notes, timesheet and activity**: sticky notes, the time spent per project, and a searchable log
  of what your agents did.

### 📱 Phone and remote access

- **aSup mobile** (Android): the Claude and Codex conversations running on your PC, their approvals,
  files, web pages, the monitor, SSH servers and the PC's screen.
- **No VPN, no open port, no account**: peer-to-peer QUIC through [iroh](https://iroh.computer),
  end-to-end encrypted, with a relay only when a direct path is blocked.
- **Sharing**: texts, files and images between the PC and the phone.

### 🔒 Privacy and security

- **No telemetry, no aSup account.** aSup talks to your agents' providers, to GitHub to check for
  updates (this can be turned off), and to the services you connect.
- **Signed updates**: an Ed25519-signed catalog and SHA-256 checked downloads; nothing installs
  without a click.
- **Optional startup password**: the configuration and its tokens encrypted with Argon2id and
  AES-256-GCM.
- **The interface first**: on Linux, agents run in their own systemd scopes with a lower CPU weight,
  so aSup stays responsive under load.

## How aSup compares

aSup is the place where your agents work, with everything around them: a code editor that runs
VS Code extensions, terminals, servers, databases, tickets and office files.

| | **aSup** | VS Code | Cursor | Zed | Claude Code app |
|---|---|---|---|---|---|
| Built with | Rust, native GPU UI | Electron | Electron (VS Code fork) | Rust, native GPU UI | Electron |
| Claude Code with your Claude plan | ✅ | 🧩 Claude Code extension | 🧩 Claude Code extension | ⚠️ In a terminal thread | ✅ |
| Codex with your ChatGPT plan | ✅ | 🧩 Codex extension | 🧩 Codex extension | ✅ Through ACP | ❌ |
| Several Claude accounts, switched at the usage limit | ✅ | ❌ | ❌ | ❌ | ❌ |
| Phone app for agents running on your own machines | ✅ Claude and Codex | ⚠️ Browser, through Remote Tunnels | ⚠️ Cloud agents only | ❌ | ✅ Remote Control |
| Agents on remote machines | ✅ SSH, WSL, containers | 🧩 SSH, WSL, containers | 🧩 SSH, WSL, containers | ✅ SSH, WSL | ✅ SSH |
| Built-in agent tools for servers, databases, clusters, tickets and office files | ✅ 40+ MCP servers | 🧩 Third-party servers | 🧩 Third-party servers | 🧩 Third-party servers | 🧩 Third-party servers |
| Servers, Kubernetes, databases, brokers and HTTP client in the window | ✅ | 🧩 Extensions | 🧩 Extensions | ❌ | ❌ |
| Word, Excel, PowerPoint, PDF, image and video editors | ✅ Free add-ons | 🧩 Some viewers | 🧩 Some viewers | ❌ | ❌ |
| VS Code extensions | ✅ VS Code Marketplace or Open VSX, except notebooks and comment threads | ✅ | ✅ Open VSX | ❌ | ❌ |
| Code editor | ✅ Language intelligence, debugger, merge editor, search and replace | ✅ Full IDE | ✅ Full IDE | ✅ Full editor | ⚠️ Built-in editor |
| Platforms | Linux, Windows, Android companion | Windows, macOS, Linux | Windows, macOS, Linux | macOS, Linux, Windows | macOS, Windows, Linux (beta) |
| Price | Free for personal use, and for organizations under 500 employees with fewer than 100 users | Free, AI through Copilot plans | Free tier, Pro from $20/month | Free, paid AI plans | Included in Claude plans |
| Source code | Closed, free binaries | Open source core (MIT) | Closed | Open source | Closed |

✅ built in · 🧩 through an extension or a third-party server · ⚠️ partial · ❌ not available.
Compared on December 9, 2026, from each product's public documentation. These products change
quickly: if a cell is out of date, [tell us in the discussions](https://github.com/gagni/asup-releases/discussions).

## Add-ons

aSup stays small: heavy features live in add-ons, installed in one click from the Extensions view
(or all at once by the installer), started only when needed and stopped after a few minutes without
use. Without an add-on, its feature is simply hidden.

| | Add-on | What it adds | Download |
|---|---|---|---|
| <img src="assets/icons/asup.web.svg" width="28" alt=""> | [**Web**](extensions/asup.web/README.md) | Web tabs, HTML previews and the agents' browser (Chromium) | ≈ 160 to 190 MB |
| <img src="assets/icons/asup.docs-sheets-slides.svg" width="28" alt=""> | [**Docs, Sheets and Slides**](extensions/asup.docs-sheets-slides/README.md) | Word, Excel and PowerPoint editors in pure Rust, with agent tools | ≈ 290 to 300 MB |
| <img src="assets/icons/asup.pdf.svg" width="28" alt=""> | [**PDF**](extensions/asup.pdf/README.md) | PDF viewer and editor: annotate, fill, sign, OCR, redact, compare | ≈ 9 MB |
| <img src="assets/icons/asup.images.svg" width="28" alt=""> | [**Images**](extensions/asup.images/README.md) | A Paint-like image editor, for you and your agents | ≈ 20 to 30 MB |
| <img src="assets/icons/asup.video.svg" width="28" alt=""> | [**Video**](extensions/asup.video/README.md) | The Montage video editor and conversions (MP4, WebM, GIF, MP3...) | ≈ 17 MB |
| <img src="assets/icons/asup.boards.svg" width="28" alt=""> | [**Boards**](extensions/asup.boards/README.md) | UX/UI design boards that agents draw and edit | ≈ 10 MB |
| <img src="assets/icons/asup.dashboards.svg" width="28" alt=""> | [**Dashboards**](extensions/asup.dashboards/README.md) | Dashboards with alerts and probes | ≈ 22 to 32 MB |
| <img src="assets/icons/asup.vision-engine.svg" width="28" alt=""> | [**Vision**](extensions/asup.vision-engine/README.md) | The architecture map of your projects | ≈ 10 MB |
| <img src="assets/icons/asup.ctranslate2.svg" width="28" alt=""> | [**Local models**](extensions/asup.ctranslate2/README.md) | Offline translation and commit messages | ≈ 3 to 12 MB |
| <img src="assets/icons/asup.pdf-conversion.svg" width="28" alt=""> | [**PDF conversion**](extensions/asup.pdf-conversion/README.md) | Word and PowerPoint previews, Markdown to PDF | ≈ 24 MB |
| <img src="assets/icons/asup.messaging.svg" width="28" alt=""> | [**Messaging**](extensions/asup.messaging/README.md) | Rooms and messages between members of your organizations | ≈ 3 MB |
| <img src="assets/icons/asup.call-message.svg" width="28" alt=""> | [**Calls**](extensions/asup.call-message/README.md) | Peer-to-peer audio and video calls, screen sharing | ≈ 7 MB |
| <img src="assets/icons/asup.office-com.svg" width="28" alt=""> | [**Microsoft Office**](extensions/asup.office-com/README.md) | Word, Excel, PowerPoint and Outlook driven by agents (Windows) | < 1 MB |

## FAQ

**Is aSup free?**
Yes, for personal use, and for organizations of fewer than 500 employees where fewer than 100
people use it. Other organizations need the author's written authorization. See [License](#license).

**Do I need an API key?**
No. aSup drives Claude Code and Codex: sign in with your Claude plan (Pro, Max, Team or Enterprise)
or your ChatGPT plan, or use an API key if you prefer. aSup does not resell AI and takes no cut.

**Is my code sent to aSup?**
No. aSup has no server and no telemetry. Your agents talk to their providers (Anthropic, OpenAI)
exactly as they do in a terminal.

**Is it a Claude Code GUI? A Cursor or VS Code alternative?**
It is a desktop GUI for Claude Code and Codex, and much more around them. For agent-driven work it
replaces an IDE for many tasks; for deep editing sessions, keep your editor next to it.

**Can I keep using my conversations from the terminal or VS Code?**
Yes. With the default profile, aSup reads the agents' own folders (`~/.claude`, `~/.codex`): a
conversation started elsewhere shows up in aSup, and the other way round.

**macOS?**
Not yet. aSup runs on Linux and Windows (x86_64), with an Android app.

**Is the source code available?**
No. aSup is closed source and its binaries are free. Every download is listed with its size and
SHA-256 in a signed catalog.

**How do updates work?**
aSup reads the signed catalog once a day (or never, if you choose) and offers the update in the
status bar. Nothing installs without a click.

**Which languages?**
The interface speaks English, French, Spanish and Italian.

## License

aSup is free to use **for personal use**, and **within an organization of fewer than 500 employees
where fewer than 100 people use it**. Other organizations (500 employees or more, or 100 users or
more) need the author's written authorization: ask for it at the
[license contact](LICENSE.md#12-contact). Each legal entity counts on its own: a parent company and
its subsidiaries are counted separately. Full terms: [LICENSE.md](LICENSE.md). Third-party
components keep their own licenses.

## Feedback

Found a bug, have a question or an idea, or a cell of the comparison is out of date? [Start a discussion](https://github.com/gagni/asup-releases/discussions):
[how to report](CONTRIBUTING.md). Security issues: see the [security policy](SECURITY.md).
If aSup saves you time, a ⭐ on this repository helps other people find it.
