<div align="center">

<img src="assets/asup.svg" alt="aSup logo" width="112">

# aSup

**The native desktop for AI coding agents.**

Run **Claude Code**, **Codex**, **Gemini CLI**, **Copilot CLI** and a dozen other coding agents side by
side, across all your projects, servers and your phone, from one fast window written in Rust.

[![Latest release](https://img.shields.io/github/v/release/gagni/asup-releases?label=release&color=6d5ce8)](https://github.com/gagni/asup-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/gagni/asup-releases/total?color=6d5ce8)](https://github.com/gagni/asup-releases/releases)
[![Platforms](https://img.shields.io/badge/platforms-Linux%20%7C%20Windows%20%7C%20Android-6d5ce8)](#install)
[![License](https://img.shields.io/badge/free-personal%20use%20and%20small%20organizations-6d5ce8)](LICENSE.md)

[**Download**](https://github.com/gagni/asup-releases/releases/latest) · [Agents](#works-with-your-agents) · [Install](#install) · [Features](#features) · [Comparison](#how-asup-compares) · [Add-ons](#add-ons) · [FAQ](#faq)

<img src="assets/asup-demo.webp" alt="aSup: picking among a dozen agents, a right click on a server process that asks an agent, which reaches the server, PostgreSQL, dashboards and tickets through MCP, charts, a diagram and a map drawn in an answer, a thread closed with a summary, and the cost shown before an expired context is sent" width="900">

<sub>The full tour (2 min 44 s, silent with captions): agents, an agent asked from a right click, figures, threads and context savings. [MP4 version](https://github.com/gagni/asup-releases/raw/main/assets/asup-demo.mp4) to pause or seek.</sub>

</div>

---

aSup is a desktop app built around AI agents, not around a text editor. It drives the official
agents (**Claude Code**, **Codex**, Gemini CLI, Copilot CLI, Cursor, OpenCode and more) with your own
accounts, runs dozens of conversations at once, and gives them everything they need: files,
terminals, Git, servers, databases, documents, a browser, and a phone app to follow them from
anywhere. Its chat is made for agent work: one card per turn with its proof, Slack-like threads on
any answer, and a context that stays small and cheap.

It is written in Rust with [GPUI](https://www.gpui.rs), the GPU-accelerated UI framework of the Zed
editor. No Electron and no web view for the interface: the window is built to stay around
**100 MB of RAM** and close to **0% CPU when idle**, even with many agents at work.

<p align="center"><img src="assets/screenshots/agents.webp" alt="aSup: a Claude Code conversation with its tests and a latency chart, next to the projects, Git and servers" width="900"></p>

## Why aSup

| | |
|---|---|
| ⚡ **Light and fast** | Native code drawn by the GPU. Nothing redraws or polls while nothing changes, and the interface never waits for the disk or the network. |
| 🤖 **Every agent, your accounts** | Claude Code and Codex with your Claude or ChatGPT plan, 11 more agents through ACP (Gemini CLI, Copilot CLI, Cursor, OpenCode...), or any model behind them (Kimi, GLM, DeepSeek, Ollama...). Switch agent in the middle of a conversation. |
| 💬 **A chat made for agents** | One card per turn with what was done, what is left and the proof (tests, builds, CI, diffs). The agent's work folds away; charts and diagrams are drawn in the answer. |
| 🧵 **Threads, as in Slack** | Reply in a thread on any answer: a side discussion with its own agent, brought back as a summary when you close it. The main context stays clean. |
| 🗂️ **Dozens of conversations at once** | Tabs, split grid, workspaces, unread badges, and a notification when an agent finishes or needs you. |
| 🧰 **Everything built in** | 40+ MCP servers ready for your agents: terminal, servers, Kubernetes, databases, Git forges, tickets, mail, documents, browser. |
| 🖱️ **Ask about anything** | Right-click a process, a container, a table row, a ticket, a stored file or a commit: an agent opens with what is under the pointer attached, and reaches it through aSup's MCP servers. Dashboards have the same button. |
| 🌍 **Work anywhere** | Agents on SSH hosts, WSL and containers, a headless server mode, and an Android app with end-to-end encryption. |
| 💸 **Fewer tokens spent** | The prompt cache of long conversations kept warm, the cost shown before an expired context is sent again, summaries that cite their sources, compact answers, and several Claude accounts rotated at the usage limit. |
| 🔒 **Private** | No telemetry, no aSup account, no aSup cloud. Signed updates. |

```mermaid
flowchart LR
    phone["📱 aSup mobile<br/>(Android)"]
    subgraph pc["Your PC"]
        app["aSup"]
        cc["Claude Code"]
        cx["Codex"]
        acp["Gemini CLI · Copilot CLI<br/>Cursor · OpenCode · ...<br/>(ACP)"]
        mcp["40+ built-in<br/>MCP servers"]
        app --> cc
        app --> cx
        app --> acp
        cc --> mcp
        cx --> mcp
        acp --> mcp
    end
    remote["SSH hosts · WSL · containers"]
    phone -.->|end-to-end encrypted, peer-to-peer| app
    app -->|SSH| remote
```

## Works with your agents

aSup runs each agent's own program, signed in with your own account: no proxy, no reseller, no
extra subscription. Pick the agent per conversation, and switch in the middle of one: aSup carries
the context over (all of it, a summary, or nothing) with the cost shown before you confirm.

| Agent | How aSup runs it | Sign in with |
|---|---|---|
| **Claude Code** | Built-in connector: approvals, plans, questions, sub-agents, usage gauges, several accounts rotated at the limit | Your Claude plan (Pro, Max, Team, Enterprise) or an API key |
| **Codex** | Built-in connector: approvals, plans, sub-agents, usage gauges | Your ChatGPT plan or an API key |
| **Gemini CLI, GitHub Copilot CLI, Cursor, OpenCode, Cline, Kilo, Goose, Qwen Code, Kimi Code, Mistral Vibe, Grok Build** | [Agent Client Protocol](https://agentclientprotocol.com) (ACP), installed in one click from Settings › Agents | Each agent's own account or key |
| **Kimi, GLM, DeepSeek, MiniMax, OpenRouter, Ollama** | Claude Code pointed at another provider | An API key, or local models |
| **OpenAI API, OpenRouter, Groq, xAI, Ollama, LM Studio** | Codex pointed at another provider | An API key, or local models |

Whatever the agent, it gets aSup's 40+ MCP servers, its approvals as cards, tabs, notifications
and the phone app. Claude Code and Codex conversations started in a terminal or in VS Code show up
in aSup, and the other way round.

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

**Android**: install the `asup-mobile-*.apk` file listed on the [latest release](https://github.com/gagni/asup-releases/releases/latest),
then pair the phone by scanning the QR code shown by aSup.

Each release holds only the files that changed; its « Every file of this version » table links the
current file of aSup, of every add-on and of the Android app, wherever it was released.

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

- **Every agent in the same window**: Claude Code, Codex and the ACP agents (Gemini CLI, Copilot
  CLI, Cursor, OpenCode...), each with its model, mode and reasoning effort. Switch the agent or the
  model in the middle of a conversation, with the cost shown before you confirm.
- **Several Claude accounts**: 5-hour and 7-day usage gauges, one-click switch, and automatic
  rotation when an account reaches its limit.
- **Tabs, split grid and workspaces**, saved layouts, closed-tab history, unread badges and desktop
  notifications when an agent finishes or waits for an approval.
- **Command rules** that block a command (`git push`, `rm -rf`) or ask for approval, even in auto
  mode, wherever it hides in the line (`&&`, `$(…)`, `bash -c`, `sudo`).
- **Search every conversation**, Claude and Codex alike, by words or by meaning.
- **Supervisor**: an agent that drives aSup itself, by text or voice. It reads the screen and opens
  views, tabs, files, servers and pages for you.
- **Tasks and workflows**: a prompt run every N minutes or on a cron schedule until a condition is
  met, and pipelines of agents.
- **Voice**: local dictation, reading aloud and translation of any message.
- **Ask from anywhere**: every right-click menu has « Ask Agent / Sup. ». A quick question opens
  with the place, the item under the pointer and a capture attached, and the agent gets the MCP
  server that reaches it: machine history, containers, PostgreSQL, tickets, dashboards, storage.
  « Copy aSup reference » turns any of them into a link an agent can open.
- **Skills, MCP servers and shared instructions**, for one workspace or for every agent.

### 💬 A chat made for agent work

- **One card per turn**: when the agent is done, a single card says what it did, what it decided,
  what is left, and shows the proof: builds, tests, Git, CI pipelines and deployments as live
  widgets, screenshots, and the changed files with their diffs.
- **The work folds away**: tool calls, reasoning and steps fold under « Answer after N actions »
  once the turn ends. You read the answer; the details stay one click away, with their times.
- **Figures in the answer**: charts, Mermaid diagrams, formulas, maps, 3D views, SVG and HTML,
  drawn natively and interactive, instead of ASCII art.
- **Questions, plans and approvals as cards**, with the recommended choice first and one-click
  answers, from the PC or the phone.
- **Live band of sub-agents and background commands** above the input, messages queued while the
  agent works, drafts kept per conversation, Ctrl+F in the thread and a jump to any date.

<p align="center"><img src="assets/screenshots/figures.webp" alt="An answer with a 3D latency surface, a request flow diagram and a map of readers, drawn natively in the conversation" width="900"></p>

### 🧵 Threads, as in Slack

- **Reply in a thread** on any answer: a side panel with its own agent, which starts from the
  conversation's context. The main conversation goes on working meanwhile.
- **Close it your way**: with a summary, the whole thread, its last answer, or nothing. What comes
  back joins your next message: no extra turn, and no side discussion piling up in the main context.
- Threads of threads, unread dots, links (`asup://chat/thread/…`), search, and the phone app.
- **Fork** a conversation at any answer, with a tree of its copies and favorites.

<p align="center"><img src="assets/screenshots/threads.webp" alt="A thread open beside the conversation, with its menu: close with a summary, the whole thread, the last answer or nothing" width="900"></p>

```mermaid
flowchart LR
    a["Conversation<br/>(main context)"] -->|"Reply in a thread"| t["Thread<br/>(own agent, side panel)"]
    t -->|"Close with a summary,<br/>the whole thread,<br/>the last answer or nothing"| n["Your next message<br/>in the conversation"]
    a --> n
```

### 💸 Context and tokens

- **The prompt cache kept warm**: long Claude conversations you have not read yet, and the ones
  whose thread is working, are read again before their one-hour cache expires. Reading a cache costs
  about a twentieth of writing it again.
- **No silent cache rewrite**: before a message goes to a conversation whose cache has expired,
  aSup shows what it will cost and offers to go on from a summary in a fresh context.
- **Summaries that cite their sources**: written by a fast model, or locally without any model.
  The conversation's requests are numbered, and the next agent reads back any detail on demand
  instead of carrying the whole history.
- **Compact answers**: answers and cards written short, about a third fewer output tokens in our tests.
- **Optimized mode**: on-demand MCP servers folded behind one tool each, so every request carries less.
- **Gauges**: the context of each conversation, the prompt cache countdown, and each account's usage.

<p align="center"><img src="assets/screenshots/context.webp" alt="Cache expired band: summarize first for about 5 thousand tokens, send as is for 420 thousand, or start from scratch" width="900"></p>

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
- **Images**, **Video** (editing), **Boards** (UX/UI design) and **Dashboards** as add-ons;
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
| Gemini CLI, Copilot CLI, OpenCode and other ACP agents | ✅ 11 agents, installed in one click | 🧩 Extensions | 🧩 Extensions | ✅ Through ACP | ❌ |
| Several Claude accounts, switched at the usage limit | ✅ | ❌ | ❌ | ❌ | ❌ |
| Phone app for agents running on your own machines | ✅ Claude and Codex | ⚠️ Browser, through Remote Tunnels | ⚠️ Cloud agents only | ❌ | ✅ Remote Control |
| Agents on remote machines | ✅ SSH, WSL, containers | 🧩 SSH, WSL, containers | 🧩 SSH, WSL, containers | ✅ SSH, WSL | ✅ SSH |
| Built-in agent tools for servers, databases, clusters, tickets and office files | ✅ 40+ MCP servers | 🧩 Third-party servers | 🧩 Third-party servers | 🧩 Third-party servers | 🧩 Third-party servers |
| Servers, Kubernetes, databases, brokers and HTTP client in the window | ✅ | 🧩 Extensions | 🧩 Extensions | ❌ | ❌ |
| Word, Excel, PowerPoint, PDF, image and video editors | ✅ Free add-ons | 🧩 Some viewers | 🧩 Some viewers | ❌ | ❌ |
| VS Code extensions | ✅ VS Code Marketplace or Open VSX, except notebooks and comment threads | ✅ | ✅ Open VSX | ❌ | ❌ |
| Code editor | ✅ Language intelligence, debugger, merge editor, search and replace | ✅ Full IDE | ✅ Full IDE | ✅ Full editor | ⚠️ Built-in editor |
| Platforms | Linux, Windows, Android companion | Windows, macOS, Linux | Windows, macOS, Linux | macOS, Linux, Windows | macOS, Windows, Linux (beta) |
| Price | Free for personal use, and for organizations under 100 employees, each company of a group on its own | Free, AI through Copilot plans | Free tier, Pro from $20/month | Free, paid AI plans | Included in Claude plans |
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
| <img src="assets/icons/asup.video.svg" width="28" alt=""> | [**Video**](extensions/asup.video/README.md) | The Video editor and conversions (MP4, WebM, ProRes, GIF, MP3...) | ≈ 35 MB |
| <img src="assets/icons/asup.boards.svg" width="28" alt=""> | [**Boards**](extensions/asup.boards/README.md) | UX/UI design boards that agents draw and edit | ≈ 10 MB |
| <img src="assets/icons/asup.drawer3d.svg" width="28" alt=""> | [**drawer3d**](extensions/asup.drawer3d/README.md) | A 3D modeler for agents: parts, scenes and textures by code, checked and exported | ≈ 4 MB |
| <img src="assets/icons/asup.dashboards.svg" width="28" alt=""> | [**Dashboards**](extensions/asup.dashboards/README.md) | Dashboards with alerts and probes | ≈ 22 to 32 MB |
| <img src="assets/icons/asup.vision-engine.svg" width="28" alt=""> | [**Vision**](extensions/asup.vision-engine/README.md) | The architecture map of your projects | ≈ 10 MB |
| <img src="assets/icons/asup.ctranslate2.svg" width="28" alt=""> | [**Local models**](extensions/asup.ctranslate2/README.md) | Offline translation and commit messages | ≈ 3 to 12 MB |
| <img src="assets/icons/asup.tinyasr.svg" width="28" alt=""> | [**TinyASR**](extensions/asup.tinyasr/README.md) | The lightest offline dictation, 35 MB per model | < 1 MB |
| <img src="assets/icons/asup.pdf-conversion.svg" width="28" alt=""> | [**PDF conversion**](extensions/asup.pdf-conversion/README.md) | Word and PowerPoint previews, Markdown to PDF | ≈ 24 MB |
| <img src="assets/icons/asup.messaging.svg" width="28" alt=""> | [**Messaging**](extensions/asup.messaging/README.md) | Rooms and messages between members of your organizations | ≈ 3 MB |
| <img src="assets/icons/asup.call-message.svg" width="28" alt=""> | [**Calls**](extensions/asup.call-message/README.md) | Peer-to-peer audio and video calls, screen sharing | ≈ 7 MB |
| <img src="assets/icons/asup.office-com.svg" width="28" alt=""> | [**Microsoft Office**](extensions/asup.office-com/README.md) | Word, Excel, PowerPoint and Outlook driven by agents (Windows) | < 1 MB |

## FAQ

**Is aSup free?**
Yes, for personal use, and for organizations of fewer than 100 employees. Each company of a group
counts on its own, whatever the size of the group. Other organizations need the author's written
authorization. See [License](#license).

**Which agents does aSup support?**
Claude Code and Codex through built-in connectors; Gemini CLI, GitHub Copilot CLI, Cursor, OpenCode,
Cline, Kilo, Goose, Qwen Code, Kimi Code, Mistral Vibe and Grok Build through the Agent Client
Protocol; and other models (Kimi, GLM, DeepSeek, OpenRouter, Groq, xAI, Ollama, LM Studio...) behind
Claude Code or Codex. See [Works with your agents](#works-with-your-agents).

**Do I need an API key?**
No. aSup drives each agent's own program: sign in with your Claude plan (Pro, Max, Team or
Enterprise), your ChatGPT plan or the agent's own account, or use an API key if you prefer. aSup
does not resell AI and takes no cut.

**Is my code sent to aSup?**
No. aSup has no server and no telemetry. Your agents talk to their providers (Anthropic, OpenAI)
exactly as they do in a terminal.

**Is it a Claude Code GUI? A Cursor or VS Code alternative?**
It is a desktop GUI for Claude Code, Codex and the other coding agents, and much more around them.
For agent-driven work it replaces an IDE for many tasks; for deep editing sessions, keep your editor
next to it.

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

aSup is free to use **for personal use**, and **within an organization of fewer than 100
employees**. Other organizations (100 employees or more) need the author's written authorization:
ask for it at the [license contact](LICENSE.md#12-contact). Each legal entity counts on its own: a
parent company and its subsidiaries are counted separately, whatever the size of the group. Full
terms: [LICENSE.md](LICENSE.md). Third-party components keep their own licenses.

## Feedback

Found a bug, have a question or an idea, or a cell of the comparison is out of date? [Start a discussion](https://github.com/gagni/asup-releases/discussions):
[how to report](CONTRIBUTING.md). Security issues: see the [security policy](SECURITY.md).
If aSup saves you time, a ⭐ on this repository helps other people find it.
