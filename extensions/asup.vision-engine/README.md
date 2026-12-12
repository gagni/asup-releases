<div align="center">

<img src="../../assets/icons/asup.vision-engine.svg" width="80" alt="">

# Vision

**An up-to-date map of your projects' architecture.**

`asup.vision-engine` · Linux and Windows (x86_64) · ≈ 10 MB · an add-on of [aSup](../../README.md)

</div>

<p align="center"><img src="../../assets/screenshots/asup.vision-engine.webp" alt="Vision: the path of GET /books, from the request to the code of its handler" width="900"></p>

## What it adds

- **Vision view**: analyses the folders of your workspace, on this PC or on an SSH host, and maps them: front end, back end, data and external services.
- **Always current**: only changed files are analysed again, and each file's facts are cached.
- **Snapshots and exports** of the map.
- **Light**: the analysis runs in its own process, stopped after 5 minutes without use, which frees its memory.

## For your agents

The `asup_vision` server: your agents read the map of a project instead of exploring every file.

## Install

The aSup installer adds it with every other add-on. Otherwise, open the **Extensions** view in aSup
and click **Install** on it. It is installed once for the whole PC, and each profile turns it on or
off.

## Good to know

- Without it, the Vision view is hidden.
