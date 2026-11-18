# File Formats & Sample Library

**Chamfer That Mesh** is built for direct interoperability with 3D printing slicers, CNC workflows, and CAD suites. This guide explains supported mesh formats, unit-scale conversion, drag-and-drop import, and the 4 built-in sample models.

---

## 1. Supported File Formats & 1:1 Millimeter Fidelity

```
               ┌───────────────────────────────┐
               │    Chamfer That Mesh Studio   │
               └───────┬───────────────┬───────┘
                       │               │
            Import / Export         Import / Export
                       ▼               ▼
                 Binary/ASCII STL    OPC 3MF Archive
```

### STL (`.stl` — Stereolithography)
- **Import:** Drag-and-drop onto the viewport or click **Import Model (STL / 3MF)** to load binary or ASCII `.stl` files. Geometry is centered at the origin `(0, 0, 0)` while preserving exact **1:1 millimeter** coordinates.
- **Export:** Writes clean standard binary little-endian `.stl` (`beveled_model.stl`) compatible with PrusaSlicer, Bambu Studio, OrcaSlicer, Cura, Fusion 360, FreeCAD, and Blender.

### 3MF (`.3mf` — 3D Manufacturing Format)
- **Import & Unit Normalization:** Unpacks the OPC ZIP archive lazily via `ThreeMFLoader` and `fflate`, merges multi-mesh hierarchies with their world transforms baked in, and inspects `<model unit="...">` (`get3MFUnitScale`) to automatically convert `micron`, `millimeter`, `centimeter`, `inch`, `foot`, or `meter` units into exact millimeters.
- **Export:** Packages a compliant OPC `.3mf` archive (`beveled_model.3mf`) containing `/3D/3dmodel.model` with explicit `unit="millimeter"` metadata.

---

## 2. Built-in Sample Models (4 Demo Shapes)

Select any sample model from the sidebar dropdown to explore edge detection, face selection, and bevel profiles immediately (with **Hex Nut** loaded automatically on startup):

| Sample Model | Dimensions (`X × Y × Z`) | Triangles / Vertices | Detected Convex Edges (`30°`) | Highlighted Capabilities |
|---|---|---|---|---|
| **Pyramid (Stepped)** (`stepped_pyramid.stl`) | `30.0 × 18.0 × 30.0 mm` | `172` tris / `516` raw verts | `68` edges | Concentric stepped ledges, horizontal tier loops (`H`), and clean 3-way corner miters. |
| **Hex Nut** *(Default)* (`hex_nut.stl`) | `30.0 × 10.0 × 26.0 mm` | `216` tris / `648` raw verts | `114` edges | Outer hexagonal polygon perimeter, inner through-bore cylinder, and 9 logical face clusters (`Face` selection mode). |
| **Tooth Gear** (`spur_gear.stl`) | `29.8 × 8.0 × 29.8 mm` | `384` tris / `1,152` raw verts | `216` edges | 12 involute gear teeth + shaft bore testing continuous perimeter chains, tight tooth roots, and hybrid bevels. |
| **Metabo Base (Complex 3MF)** (`metabo_base.3mf`) | `85.0 × 70.0 × 6.8 mm` | `4,360` tris / `13,080` raw verts | `1,710` edges | Real-world 3MF mechanical bracket with counterbored mounting holes, smooth curved perimeter arcs, and isolated rear cylindrical bosses. |

| Hex Nut Wireframe & Sharp Edges | Chamfered 12-Tooth Spur Gear | Watertight Metabo Base (Complex 3MF) |
|:---:|:---:|:---:|
| ![Hex Nut Wireframe Topology](https://raw.githubusercontent.com/wiki/larsbrockmann/chamfer-that-mesh/images/hex-nut-wireframe.png) | ![Spur Gear Watertight Chamfer](https://raw.githubusercontent.com/wiki/larsbrockmann/chamfer-that-mesh/images/spur-gear-chamfered.png) | ![Metabo Base Chamfered Counterbores](https://raw.githubusercontent.com/wiki/larsbrockmann/chamfer-that-mesh/images/metabo-base-chamfered-closeup.png) |
| *Head-to-tail closed hex perimeter + bore loops* | *Clean watertight bevels across 12 gear teeth* | *`1.0 mm` chamfer (`11,976` tris, `0` manifold issues)* |

> [!TIP]
> On **Metabo Base (Complex 3MF)**, applying a `1.0 mm` **Chamfer** runs via the **Manifold-3D WebAssembly** kernel and cleanly bevels all curved outer contours and counterbored mounting holes while leaving a strictly watertight `11,976`-triangle solid with `0` spurious bridges across rear bosses.
