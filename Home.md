# Chamfer That Mesh — Documentation Wiki

Welcome to the **Chamfer That Mesh** documentation wiki. This guide covers every feature of the studio, from importing STL/3MF meshes to edge & face selection, watertight WebAssembly CSG beveling, C++ PMP mesh repair, and desktop/mobile workflows.

![Chamfer That Mesh Studio](https://raw.githubusercontent.com/wiki/larsbrockmann/chamfer-that-mesh/images/ui-overview.png)

---

## Wiki Chapters

1. **[UI Tour & Navigation](UI-Tour-and-Navigation)**  
   Studio layout, CAD turntable orbit camera navigation, 14-light inspection lighting array, Auto Clean-View, desktop resizable sidebar, mobile bottom-sheet drawer, and viewport display helpers.

2. **[Edge Detection & Selection](Edge-Detection-and-Selection)**  
   Dihedral angle detection with one-click ✨ Auto threshold, convex-only filtering, Filter Tiny Edges (`Combine`, `Ignore`, `Both`), interactive **Chain Loop**, **Single Edge**, and **Face** selection, and the 4-state hover/selection palette.

3. **[Bevel Profiles & Engine](Bevel-Profiles-and-Engine)**  
   Detailed guide to **Chamfer**, **Fillet**, and **Hybrid** bevel profiles, dynamic slider range expansion, live translucent preview ribbons, and the **Manifold-3D WebAssembly CSG** subtraction/union kernel.

4. **[Mesh Repair & Diagnostics](Mesh-Repair-and-Diagnostics)**  
   Mesh health metrics, the dual **C++ PMP WebAssembly (`meshfix-wasm`)** + topological stitcher repair pipeline, Watertight Passthrough protection, Boolean-Difference verification, **Clean Parts**, and 20-level Undo/Redo history.

5. **[File Formats & Sample Library](File-Formats-and-Sample-Library)**  
   Importing and exporting binary/ASCII STL and OPC-compliant 3MF archives at exact 1:1 millimeter scale, plus detailed benchmarks of the **4 built-in demo shapes** (**Pyramid**, **Hex Nut**, **Tooth Gear**, and **Metabo Base (Complex 3MF)**).

---

## Quick Reference & Workflow

```
[1. Import Model] ──▶ [2. Edge Detection] ──▶ [3. Pick Edges/Faces] ──▶ [4. Set Bevel] ──▶ [5. Apply CSG] ──▶ [6. Export]
  STL or 3MF             ✨ Auto Threshold      Chain Loop / Single /     Chamfer / Fillet /    Manifold-3D WASM   Binary STL
  1:1 mm scale           Filter Tiny Edges      Face + 4-State Hover      Hybrid (Width & Segs) Watertight (0 err) OPC 3MF
```

### Essential Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+Z` / `Cmd+Z` | Undo last bevel, repair, cleanup, or 90° model rotation (up to 20 levels) |
| `Ctrl+Y` / `Ctrl+Shift+Z` | Redo previously undone action |
| `Esc` | Stop and abort an in-progress CSG bevel or MeshFixer operation |
| `A` / `Ctrl+A` | Select all detected edges (also re-enables Edge Highlight) |
| `C` | Clear / deselect all edges |
| `I` | Invert edge selection state |
| `H` | Select only horizontal edges (parallel to ground) |
| `V` | Select only vertical edges (perpendicular to ground) |
| `T` | Select topmost and bottommost perimeter edges |
| `L` | Switch Viewport Click Mode to **Chain Loop** |
| `S` | Switch Viewport Click Mode to **Single Edge** |
| `F` | Switch Viewport Click Mode to **Face** (select/deselect all adjacent edges of a face) |
| `Left-Click Drag` | Smooth turntable orbit around clicked surface point |
| `Right-Click Drag` | Pan camera across view plane |
| `Scroll Wheel` | Zoom in and out toward cursor |
| `ArrowLeft` / `ArrowRight` | Resize desktop settings panel in 16px increments (when divider handle is focused) |
| `Double-Click Resizer` | Reset desktop settings panel width to responsive default |

---

## Technology Stack

- **[Manifold-3D (`manifold-3d`)](https://github.com/elalish/manifold):** Primary C++ WebAssembly CSG boolean kernel generating guaranteed 2-manifold, watertight solid geometry with zero open edges.
- **[MeshFix WASM (`meshfix-wasm`)](https://github.com/larsbrockmann/meshfix-wasm):** C++ Polygon Mesh Processing (PMP) WebAssembly repair core for healing broken user-imported STL/3MF meshes.
- **[Three.js (r170+)](https://threejs.org/):** WebGL rendering engine, damped cursor-zoom OrbitControls, `LineSegments2` screen-space thick edges, `STLLoader`, `ThreeMFLoader`, and `RoomEnvironment` PBR reflection lighting.
- **[three-bvh-csg](https://github.com/gkjohnson/three-bvh-csg):** Fallback BVH-accelerated CSG evaluator and boolean-difference verifier (`verifyMeshFixWithBoolDiff`).
- **[fflate](https://github.com/101arrowz/fflate):** Fast client-side ZIP decompression/compression for reading and writing compliant `.3mf` OPC packages.
- **[Vite 6](https://vitejs.dev/):** Static bundler and local development studio; everything executes 100% locally in your browser with zero server uploads.
