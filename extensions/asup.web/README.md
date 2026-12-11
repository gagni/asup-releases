<div align="center">

<img src="../../assets/icons/asup.web.svg" width="80" alt="">

# Web

**Chromium inside aSup: web tabs, HTML previews, and a real browser for your agents.**

`asup.web` · Linux and Windows (x86_64) · ≈ 160 MB (Linux), 190 MB (Windows) · an add-on of [aSup](../../README.md)

</div>

## What it adds

- **Web tabs** next to your conversations and files, with DevTools.
- **HTML files and previews** shown exactly as a browser shows them.
- **PDF exports** of Markdown files, conversations and dashboards.
- **Messages**: the Outlook, Teams and Slack web apps in tabs.
- **Webviews** of aSup extensions and VS Code extensions.

## For your agents

The `browser` and `web_tabs` MCP servers give Claude Code and Codex a real Chromium: open and read pages, click, type and fill forms, take screenshots and page snapshots, read the console and the network requests, record performance traces, run Lighthouse audits, emulate devices and record screencasts. The agent's browser can be shown in an aSup tab at any time, so you can watch it and take over.

## Install

The aSup installer adds it with every other add-on. Otherwise, open the **Extensions** view in aSup
and click **Install** on it. It is installed once for the whole PC, and each profile turns it on or
off.

## Good to know

- Without it, aSup hides or greys these features and opens links in your system browser.
- About 370 MB once unpacked: this is why it is an add-on and not part of aSup itself.
- Built on the Chromium Embedded Framework (CEF, BSD license).
