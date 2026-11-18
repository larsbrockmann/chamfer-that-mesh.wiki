# File Formats & Sample Library

**Chamfer That Mesh** is built for direct interoperability with 3D printing slicers, CNC workflows, and CAD suites. This guide explains supported mesh formats, unit-scale conversion, the **3 built-in demo shapes**, and the **33-model real-world Test Library** (**36 models total**).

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

## 2. Built-in Demo Shapes (3 Quick Samples)

Select any demo shape or test-library model directly from the **Sample Models** dropdown in the sidebar (with **Hex Nut** loaded automatically on startup):

| Sample Model | Dimensions (`X × Y × Z`) | Input Tris / Raw Verts | Detected Convex Edges (`30°`) | Highlighted Capabilities |
|---|---|---|---|---|
| **Pyramid (Stepped)** (`stepped_pyramid.stl`) | `30.0 × 18.0 × 30.0 mm` | `172` tris / `516` verts | `68` edges | Concentric stepped ledges, **Horizontal** button loops, and clean 3-way corner miters. |
| **Hex Nut** *(Default)* (`hex_nut.stl`) | `30.0 × 10.0 × 26.0 mm` | `216` tris / `648` verts | `114` edges | Outer hexagonal polygon perimeter, inner through-bore cylinder, and 9 logical face patches in **Smart** selection mode (`M`). |
| **Tooth Gear** (`spur_gear.stl`) | `29.8 × 8.0 × 29.8 mm` | `384` tris / `1,152` verts | `216` edges | 12 involute gear teeth + shaft bore testing continuous perimeter chains, tight tooth roots, and hybrid bevels. |

| Hex Nut Mesh Base & Sharp Edges | Chamfered 12-Tooth Spur Gear | Watertight Metabo Base (Complex 3MF) |
|:---:|:---:|:---:|
| ![Hex Nut Wireframe Topology](https://raw.githubusercontent.com/wiki/larsbrockmann/chamfer-that-mesh/images/hex-nut-wireframe.png) | ![Spur Gear Watertight Chamfer](https://raw.githubusercontent.com/wiki/larsbrockmann/chamfer-that-mesh/images/spur-gear-chamfered.png) | ![Metabo Base Chamfered Counterbores](https://raw.githubusercontent.com/wiki/larsbrockmann/chamfer-that-mesh/images/metabo-base-chamfered-closeup.png) |
| *Head-to-tail closed hex perimeter + bore loops* | *Clean watertight bevels across 12 gear teeth* | *`1.0 mm` chamfer (`11,976` tris, `0` manifold issues)* |

---

## 3. Real-World Test Library (33 Models · 36 Total)

All 33 models in the **Test Library** `<optgroup>` of the Sample Models dropdown are selectable live in the studio and validated on every build change with **`npm test`** (`tests/validate_test_library.mjs`, **`36/36 models passed`**):

- **Complex 3MF Mechanical Assembly (`metabo_base.3mf`):** `85.0 × 70.0 × 6.8 mm` (`4,360` tris, auto angle `40°`, `1,710` detected convex edges, `26` surfaces) — real-world 3MF bracket featuring counterbored mounting holes, smooth curved perimeter arcs, and isolated rear cylindrical bosses. Chamfers cleanly (`11,674` tris at `0.25 mm` / `11,976` tris at `1.0 mm`, `0` issues).
- **32 Permissive Functional Mechanical STLs:** Bracketry, electronics mounts, Gridfinity storage modules, workshop jigs, clips, spacers, and DIN/extrusion hardware (sourced under CC BY, CC BY-SA, CC0 Public Domain, and GPLv3 licenses):
  - **Mounts & Enclosures:** `pcb_mount.stl`, `microfit_panel_mount.stl`, `klipper_expander_2020_mount.stl`, `iec320_c14_panel_insert.stl`, `remote_wall_mount.stl`, `melzi_adapter_plate.stl`, `lcd2004_desk_stand.stl`, `mini_floor_stand.stl`
  - **Brackets, Clamps & Hardware:** `l_bracket_extension.stl`, `french_cleat_clamp.stl`, `din_rail_35mm.stl`, `box_clip_clamp.stl`, `rod_clamp_m3.stl`, `box_lid_clamp.stl`, `snap_clamp_connector.stl`, `skadis_t_nut_m3.stl`, `riser_stand_foot.stl`, `parametric_washer_spacer.stl`, `jointmaster_spacer.stl`, `s_hook.stl`
  - **Cable Management & Organization:** `parametric_cable_clip.stl`, `nail_cable_clip.stl`, `desk_cable_clip.stl`, `corner_cable_clip.stl`, `hsw_box_holder_frame.stl`, `gridfinity_ruler_holder.stl`, `gridfinity_open_bin_1x1.stl`, `proto_board_corner_connector.stl`
  - **Tools & Workshop Jigs:** `spanner_wrench_rail.stl`, `parametric_wrench.stl`, `dowel_drill_jig.stl`, `router_slot_jig.stl`

> [!TIP]
> Full per-model metadata, licenses, triangle counts, and source Printables links are maintained in [public/models/test-library/ATTRIBUTION.md](https://github.com/larsbrockmann/chamfer-that-mesh/blob/main/public/models/test-library/ATTRIBUTION.md).
