## Maya to Blender v1.0.0 — Initial Release

**Two-way live bridge between Autodesk Maya (2022–2027) and Blender (4.2 LTS – 5.3+) over Alembic & USD.**

- **Download:** Available on **[Gumroad ($5)](https://pkrisppy.gumroad.com/l/laapgu)** (includes Blender Extension `.zip`, Maya Module `.zip`, PDF User Manual, Workflow Cheat Sheet, Overview Slide Deck, and 5-Page Comic).
- *Showcase release note only — no binary `.zip` assets are attached on GitHub.*

### Highlights
- Collision-free localhost TCP ports: `127.0.0.1:19899` (Blender) / `127.0.0.1:19900` (Maya)
- Symmetrical **1:1 native scale** in both directions (optional custom scale override)
- In-place Alembic `CacheFile` reload & material base-name rematching (`Maya_Import`)
- Auto-group (`Blender_Import`) & auto-frame (`viewFit`) on Maya GUI imports
- On-demand **Cinema Slate** floating card in Blender (no viewport gizmo interference) + dark Qt dialog in Maya (`PySide6`/`PySide2`, one-click `Maya2B` shelf button)
- Zero external Python dependencies
- Live-verified two-way on **Maya 2027** and **Blender 5.2 LTS / 5.3**
