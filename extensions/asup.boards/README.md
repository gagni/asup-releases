<div align="center">

<img src="../../assets/icons/asup.boards.svg" width="80" alt="">

# Boards

**UX/UI design boards that your agents draw, edit and check, right in aSup.**

`asup.boards` · Linux and Windows (x86_64) · ≈ 10 MB · an add-on of [aSup](../../README.md)

</div>

<p align="center"><img src="../../assets/screenshots/asup.boards.webp" alt="Boards: three mobile screens and the inspector of a selected button" width="900"></p>

## What it adds

- **Boards view**: screens made of vector layers, components, shared styles, pictures and prototype links, with comments, versions, variants and other widths.
- **Screens from code**: HTML laid out in pure Rust, React components, or your running app as aSup's browser shows it.
- **Design system**: shared styles exported as an MUI theme, and Lucide icons.
- **Design against reality**: your running app checked against the board.
- **Figma import.**

## For your agents

The `asup_boards` server holds 26 tools, such as `board_open`, `screen_html`, `screen_react`, `screen_url`, `screen_variants`, `screen_responsive`, `board_review`, `board_compare`, `board_prototype` and `board_export`. Any agent can use them: Claude Code, Codex, or a local model behind them.

## Install

The aSup installer adds it with every other add-on. Otherwise, open the **Extensions** view in aSup
and click **Install** on it. It is installed once for the whole PC, and each profile turns it on or
off.

## Good to know

- A board is a `.asupb` folder in your project: your agents read it and Git versions it with your code.
