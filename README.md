<p align="center">
  <img src="assets/maya-to-blender-banner.png" alt="Maya to Blender v1.0.0 Banner" width="100%">
</p>

<h1 align="center">Maya to Blender v1.0.0</h1>

<p align="center">
  <strong>Two-way live bridge between Autodesk Maya (2022–2027) and Blender (4.2 LTS – 5.3+) over Alembic &amp; USD</strong>
</p>

<p align="center">
  <a href="https://pkrisppy.gumroad.com/l/laapgu">
    <img src="https://img.shields.io/badge/Get%20it%20on%20Gumroad-%245-b1e202?style=for-the-badge&logo=gumroad&logoColor=03080a" alt="Get it on Gumroad ($5)">
  </a>
  <img src="https://img.shields.io/badge/Blender-4.2%20LTS%E2%80%935.3%2B-40b6e0?style=for-the-badge&logo=blender&logoColor=white" alt="Blender 4.2-5.3+">
  <img src="https://img.shields.io/badge/Maya-2022%E2%80%932027-40b6e0?style=for-the-badge" alt="Maya 2022-2027">
</p>

> **Showcase Repository:** This repository hosts documentation previews, screenshots, release notes, and issue tracking for **Maya to Blender**. The installable **Blender Extension**, **Maya Module**, **PDF User Manual**, **Workflow Cheat Sheet**, **Slide Deck**, and **5-Page Comic** are available exclusively on **[Gumroad ($5)](https://pkrisppy.gumroad.com/l/laapgu)**.

---

## Interface Preview

<p align="center">
  <img src="assets/maya-to-blender-ui-banner.png" alt="Maya to Blender v1.0.0 — Live Two-Way UI Bridge" width="100%">
</p>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/maya2blender_blender.png" alt="Maya to Blender — Blender Cinema Slate Panel"><br>
      <sub><strong>Blender</strong> — On-demand Cinema Slate Card &amp; Classic N-Panel fallback</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/maya2blender_maya.png" alt="Maya to Blender — Maya Bridge Dialog"><br>
      <sub><strong>Maya</strong> — Dark Cinema Slate Qt Dialog (PySide6 &amp; PySide2)</sub>
    </td>
  </tr>
</table>

---

## Key Features (v1.0.0)

- **Two-Way Localhost TCP Sync:** Blender listens on `127.0.0.1:19899`; Maya listens on `127.0.0.1:19900` (collision-free with KP Labs Rhino, C4D, and Houdini bridges).
- **Alembic (`.abc`) & USD (`.usdc`):** Send static frames or full animated playback ranges with UVs, normals, face sets, and visibility.
- **Symmetrical 1:1 Native Scale:** Clean round-trip scale in both directions with optional custom scale override.
- **In-Place Alembic Reload & Material Preservation:** Updates `CacheFile` paths inside `Maya_Import` without losing Blender shaders, modifiers, or overrides. Includes full **Re-import (Keep Mats)** base-name rematching.
- **Auto-Frame on Import (Maya):** Groups imported objects under `Blender_Import`, selects them, and runs `viewFit` so every asset snaps into view.
- **Timeline FPS & Frame Range Sync:** Optionally synchronizes FPS and frame range on both sides.
- **Zero External Dependencies:** Pure Python standard library + built-in DCC APIs (`bpy`, `maya.cmds`, Qt).
- **Silent Update Checker:** Optional GitHub Releases update check from Blender Preferences (links to Gumroad for updates).

---

## Quick-Start Workflow Cheat Sheet

<p align="center">
  <img src="assets/Maya_to_Blender_Workflow_Cheat_Sheet.png" alt="Maya to Blender v1.0.0 Quick-Start Workflow Cheat Sheet" width="100%">
</p>

---

## Compatibility

| Component | Supported Versions |
| :--- | :--- |
| **Blender** | 4.2 LTS – 5.3+ (Extension format `.zip`) |
| **Autodesk Maya** | 2022 – 2027 (`PySide2` / `PySide6`) |
| **Maya Built-in Plugins** | `AbcExport`, `AbcImport`, `mayaUsdPlugin` (auto-loaded on demand) |
| **OS** | Windows (live-verified on Maya 2027 + Blender 5.2 LTS / 5.3) |

---

## What's Included on Gumroad ($5)

- `maya-to-blender_BLENDER-addon-v1.0.0.zip` — Blender Extension
- `maya-to-blender_MAYA-module-v1.0.0.zip` — Maya Module (`MayaToBlender.mod` + `maya_bridge_maya/`)
- `Maya_to_Blender_v1.0.0_User_Manual.pdf` — Branded PDF User Manual
- `Maya_to_Blender_Workflow_Cheat_Sheet.png` — 1-Page Quick-Start Cheat Sheet
- `Maya_to_Blender_Overview_Slides.pdf` — Illustrated Overview Slide Deck
- `Maya_to_Blender_Comic_Syncing_Maya_and_Blender_Without_Losing_the_Look.pdf` — 5-Page Launch Comic

---

## Support & Bug Reports

Found an issue or have a feature request? Please open a report in **[GitHub Issues](https://github.com/krisppy/maya-to-blender/issues)** with your Blender version, Maya version, and reproduction steps.

---

<p align="center">
  <sub>Built by <strong>Kris Pruekvimolphan (KP Labs)</strong> · Keeping Blender as your home base.</sub>
</p>
