<div align="center">

<img src="../../assets/icons/asup.drawer3d.svg" width="80" alt="">

# drawer3d

**A 3D modeler for your agents: they write short scripts, look at the result, check it and export it.**

`asup.drawer3d` · Linux and Windows (x86_64) · ≈ 4 MB · an add-on of [aSup](../../README.md)

</div>

<p align="center"><img src="../../assets/screenshots/asup.drawer3d.webp" alt="drawer3d: two gears on a wooden board with a knurled knob, and a village painted in oil, both made by code alone" width="900"></p>

## What it adds

- **Parts and scenes by code**: solids, sketches, fillets, soft shapes, text, with parameters you can change.
- **Hardware**: ISO bolts, nuts and washers, threads, involute gears, ball bearings.
- **Materials and textures**: 27 materials with their weight, 19 textures (wood, marble, brick, rust, oil paint...) or your own, worked out by code, and real relief such as knurls.
- **Checks**: wall thickness, 3D printing, milling, molding, assembly, strength under loads.
- **Pictures**: drawn, x-ray, section, exploded or photo, without a graphics card.
- **Exports**: glb (textures and motion), STL, 3MF, OBJ, STEP, drawings with sizes (SVG), DXF, PNG, GIF and a 3D page that opens in any browser.
- **3D previews** of `.d3d`, `.stl`, `.3mf`, `.obj` and `.glb` files in aSup's viewer.

## For your agents

The `asup_drawer3d` server holds 8 tools: `model_help`, `model_view`, `model_edit`, `model_compare`, `model_measure`, `model_check`, `model_save` and `model_open`, a live page where you move the parameters yourself. They also work outside aSup: `drawer3d mcp` serves them to any MCP client.

## Install

Open the **Extensions** view in aSup and click **Install** on it. It is installed once for the whole
PC, and each profile turns it on or off.

## Good to know

- Pure Rust, no window and no graphics card needed. It stops after 5 minutes without use.
- It reads STL, OBJ, 3MF and glb files, not STEP. In STEP exports, threads and gear teeth stay faceted.
- Textures are kept in glb files and 3D pages; the other formats hold at most a plain color.
- Strength results are estimates to help a design, not an engineer's calculation.
