# Chamfer That Mesh — Documentation Wiki

Welcome to the **Chamfer That Mesh** documentation wiki. This guide covers every feature of the studio, from importing STL/3MF meshes to edge & face selection, subtle mesh-base rendering, watertight WebAssembly CSG beveling, C++ PMP mesh repair, and desktop/mobile workflows.

![Chamfer That Mesh Studio](https://raw.githubusercontent.com/wiki/larsbrockmann/chamfer-that-mesh/images/ui-overview.png)

---

## Wiki Chapters

1. **[UI Tour & Navigation](UI-Tour-and-Navigation)**  
   Studio layout, origin-locked 360° pole-crossing orbit navigation, `Rotation Center` 3D gimbal visualizer, 14-light inspection array, `Shading` modes (**Solid** / **Mesh** / **Wire**), **Overlays (`O`)**, floating shortcuts pill & cheatsheet (`?`), desktop resizable sidebar, and mobile bottom-sheet drawer.

2. **[Edge Detection & Selection](Edge-Detection-and-Selection)**  
   Dihedral angle detection with one-click ✨ Auto threshold, degenerate-triangle filtering & post-chamfer bevel edge detection, convex-only filtering, Filter Tiny Edges (`Combine`, `Ignore`, `Both`), streamlined **Smart** and **Single Edge** click modes (`M`), and the 4-state hover/selection palette.

3. **[Bevel Profiles & Engine](Bevel-Profiles-and-Engine)**  
   Detailed guide to **Chamfer**, **Fillet**, and **Hybrid** bevel profiles, dynamic slider range expansion, translucent preview ribbons layered cleanly above base mesh lines, and the **Manifold-3D WebAssembly CSG** subtraction/union kernel.

4. **[Mesh Repair & Diagnostics](Mesh-Repair-and-Diagnostics)**  
   Mesh health metrics, the dual **C++ PMP WebAssembly (`meshfix-wasm`)** + topological stitcher repair pipeline, Watertight Passthrough protection, Boolean-Difference verification, **Clean Parts**, 20-level Undo/Redo history, and the automated 36-model CLI test suite (`npm test`).

5. **[File Formats & Sample Library](File-Formats-and-Sample-Library)**  
   Importing and exporting binary/ASCII STL and OPC-compliant 3MF archives at exact 1:1 millimeter scale, the **3 built-in demo shapes** (**Pyramid**, **Hex Nut**, **Tooth Gear**), and the **33-model real-world Test Library** (**36 models total**).

---

## Quick Reference & Workflow

```
[1. Import Model] ──▶ [2. Edge Detection] ──▶ [3. Pick Edges/Faces] ──▶ [4. Set Bevel] ──▶ [5. Apply CSG] ──▶ [6. Export]
  STL or 3MF             ✨ Auto Threshold      Smart / Single Edge (M)   Chamfer / Fillet /    Manifold-3D WASM   Binary STL
  1:1 mm scale           Filter Tiny Edges      + 4-State Hover Palette   Hybrid (Width & Segs) Watertight (0 err) OPC 3MF
```

### Essential Keyboard & Mouse Shortcuts

A live **Keyboard & Mouse Shortcuts** summary sits in the sidebar and in the floating bottom-right viewport bar (`#viewport-shortcuts-bar`, click or press **`?`** to expand the cheatsheet popover).

| Shortcut | Action |
|---|---|
| `M` | Toggle Viewport Click Mode: **Smart** (edges/loops + faces) / **Single Edge** |
| `O` | Toggle Viewport Overlays (sharp edges, face hover highlight, chamfer preview) |
| `A` / `Ctrl+A` | Select all detected edges (also turns Overlays on) |
| `C` | Clear / deselect all edges |
| `I` | Invert edge selection state (also turns Overlays on) |
| `Ctrl+Z` / `Cmd+Z` | Undo last bevel, repair, cleanup, or 90° model rotation (up to 20 levels) |
| `Ctrl+Y` / `Ctrl+Shift+Z` | Redo previously undone action |
| `Esc` | Stop and abort an in-progress CSG bevel or MeshFixer operation, or close Shortcuts popover |
| `?` | Toggle expandable keyboard & mouse shortcuts cheatsheet popover |
| `Left-Click Drag` | Smooth 360° origin-locked turntable orbit (crosses north/south poles seamlessly) |
| `Right-Click Drag` | Pan camera across view plane |
| `Scroll Wheel` | Zoom camera in and out |
| `ArrowLeft` / `ArrowRight` | Resize desktop settings panel in 16 px increments (when divider handle is focused) |
| `Double-Click Resizer` | Reset desktop settings panel width to responsive default |

---

## Technology Stack

- **[Manifold-3D (`manifold-3d`)](https://github.com/elalish/manifold):** Primary C++ WebAssembly CSG boolean kernel generating guaranteed 2-manifold, watertight solid geometry with zero open edges.
- **[MeshFix WASM (`meshfix-wasm`)](https://github.com/larsbrockmann/meshfix-wasm):** C++ Polygon Mesh Processing (PMP) WebAssembly repair core for healing broken user-imported STL/3MF meshes.
- **[Three.js (r170+)](https://threejs.org/):** WebGL rendering engine, origin-locked 360° pole-crossing `OrbitControls`, two-tier subtle `WireframeGeometry` + `EdgesGeometry` mesh-base overlay, transparent-pass `LineSegments2` thick edges, `STLLoader`, `ThreeMFLoader`, and `RoomEnvironment` PBR reflection lighting.
- **[three-bvh-csg](https://github.com/gkjohnson/three-bvh-csg):** Fallback BVH-accelerated CSG evaluator and boolean-difference verifier (`verifyMeshFixWithBoolDiff`).
- **[fflate](https://github.com/101arrowz/fflate):** Fast client-side ZIP decompression/compression for reading and writing compliant `.3mf` OPC packages.
- **[Vite 6](https://vitejs.dev/):** Static bundler and local development studio; everything executes 100% locally in your browser with zero server uploads.
