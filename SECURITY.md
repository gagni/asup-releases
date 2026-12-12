# Security policy

## Supported versions

Only the latest release of aSup receives security fixes. aSup checks the signed catalog for
updates once a day and offers them in the status bar; you can also update by running the install
command of the [README](README.md#install) again.

## Reporting a vulnerability

Please **do not** open a public discussion for a security issue.

Report it privately on GitHub: **Security** tab of this repository, then
[**Report a vulnerability**](https://github.com/gagni/asup-releases/security/advisories/new).
Include the aSup version (`asup --version`, or the **Updates** window), your operating system, the steps to reproduce
and what an attacker could gain.

Once a fix is released, the advisory is published and can credit you, unless you prefer to stay
anonymous.

## Scope

- The aSup desktop app, its add-ons and the Android app downloaded from this repository.
- The update channel: `catalog.json`, its signature and the release assets.
- The one-command installers (`install.sh`, `install.ps1`, `install.bat`).

Claude Code, Codex and the AI providers are out of scope: report their issues to Anthropic or
OpenAI.

## How downloads are protected

Every file aSup installs is listed with its size and SHA-256 in `catalog.json`, signed with an
Ed25519 key whose public half is compiled into aSup. A file that does not match the signed catalog
is never installed.
