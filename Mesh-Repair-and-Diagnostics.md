# Mesh Repair & Diagnostics

Raw STL/3MF meshes exported from 3D scans, game rips, or boolean CAD operations frequently arrive with open boundaries, unstitched seams, non-manifold edges, or stray floating shells that cause slicers and CSG engines to fail. **Chamfer That Mesh** bundles real-time topology diagnostics alongside a dual **C++ WebAssembly + JavaScript** repair pipeline.

---

## 1. Live Mesh Health Diagnostics

Every model load, bevel, repair, or rotation triggers `analyzeMesh(geometry)`, surfacing diagnostics in both the **Health Banner** (`#mesh-health-banner`) and the bottom **Info** card:

```
┌───────────────────────────────────────────────────────────┐
│ Dimensions:  85.0 × 70.0 × 6.8 mm                         │
│ Triangles:   11,976   Vertices: 5,982   Edges: 5,231      │
│ Mesh Health: Watertight ✓                                 │
└───────────────────────────────────────────────────────────┘
```

### Monitored Topological Conditions
- **Watertight Manifoldness (`✓ Watertight manifold mesh (0 issues)`):** Every edge is shared by exactly two consistently wound triangles with no open seams or detached components.
- **Open Edges & Hole Loops:** Single-owner boundary edges stitched into traced closed loops (`holeLoops`) that would prevent slicers (PrusaSlicer, OrcaSlicer, Bambu Studio, Cura) from recognizing solid volume.
- **Non-Manifold Edges:** Edges shared by 3 or more triangles (T-junctions, internal fins, or pinch vertices).
- **Degenerate Triangles & Disconnected Parts:** Zero-area facets and isolated floating components (`findLooseParts`).

---

## 2. Dual-Engine MeshFixer & Safeguards

> [!NOTE]
> **Pre-Flight vs. Post-Chamfer Roles:** Because the primary **Manifold-3D WebAssembly** engine produces guaranteed 2-manifold watertight geometry (`0` open edges, `0` non-manifold edges), post-chamfer **Auto-Fix** is skipped whenever `postStats.isWatertight` is already `true`. **MeshFixer** remains essential at **import time** for repairing defective STL/3MF models so Manifold can process them cleanly.

### Watertight Passthrough Guard
Clicking **`🔧 Run MeshFixer`** (`#mesh-fixer-btn`) on an already watertight mesh triggers an upfront check (`analyzeMesh`): if `openEdges === 0`, `nonManifoldEdges === 0`, and no loose parts need removal, MeshFixer immediately displays **`✓ Mesh is already 100% watertight — no repair needed`** and leaves the mesh completely untouched—avoiding any destructive pruning on valid CSG micro-slivers.

### Automated & Manual Controls
- **Auto-Fix Holes & Issues (`Off` by default):** Automatically runs `fixMeshAsync` after a bevel operation **only if** `!postStats.isWatertight` (for example, when falling back to `three-bvh-csg` on a non-manifold base mesh).
- **Remove Unconnected Parts *(Experimental, `Off` by default)*:** Strips detached small islands during beveling and repair. Keep off on multi-body assemblies with thin inner shells.
- **`🔧 Run MeshFixer` (`#mesh-fixer-btn`):** Executes the full repair sequence on non-watertight meshes (abortable via **`Esc`** and undoable with **`Ctrl+Z`**):

1. **Stage 1 — C++ PMP WebAssembly Core (`meshfix-wasm`):** Compiles Polygon Mesh Processing (PMP) routines in WASM for high-speed vertex welding, degenerate removal, non-manifold edge splitting, hole filling, and consistent normal orientation.
2. **Stage 2 — JS Topological Stitcher Fallback:** If WASM produces unexpected volume expansion (`verifyMeshFixWithBoolDiff`) or is unavailable, falls back to spatial vertex welding ($\epsilon = 10^{-4}\text{ mm}$), non-manifold fin pruning, T-junction snapping, ear-clipping hole triangulation, and winding unification.
3. **Stage 3 — CSG Boolean-Difference Verification & Anti-Regression Rollback:**
   - Computes `Fixed \ Original` via `verifyMeshFixWithBoolDiff` (`three-bvh-csg`) to detect and reject unwanted floating sheets or bridges spanning across extrusions (for example, between cylindrical bosses).
   - Rejects any repair candidate that increases `issueCount`, introduces new open edges, or breaks watertightness.

---

## 3. Non-Destructive Loose Parts Cleanup & 3D Preview

Complex CSG imports often contain tiny stray triangle shards invisible in solid shading:

```
       ┌────────────────────────┐
       │                        │      . <── Stray fragment (<5% area)
       │    Main Body Solid     │            [Highlighted & Removed]
       │   (Preserved >95%)     │
       │                        │      ┌─────┐
       └────────────────────────┘      │     │ <── Sub-assembly (>5% area)
                                       └─────┘     [Preserved]
```

### Preview Loose Parts (`👁` button, `#preview-parts-btn`)
The split button beside `🧹 Clean Parts` runs a non-destructive connectivity analysis (`findLooseParts`) before deleting anything:
- Highlights all removable loose fragments directly in the viewport with **glowing crimson fill (`renderOrder: 7`), white wireframe outlines (`renderOrder: 8`), and bright yellow bounding boxes (`renderOrder: 9`)** rendered cleanly above base mesh lines with `depthWrite: false`.
- If no loose debris exists, immediately shows: `✓ No loose or unconnected parts detected (1 solid body)`.

### Clean Parts (`🧹 Clean Parts`, `#clean-parts-btn`)
1. Decomposes the mesh into vertex-connected components.
2. Removes a component **only** when its surface area is **$ < 5\%$** of total mesh area and its bounding diagonal is **$ < 50\%$** of overall model size (protecting intentional multi-part assemblies and hollow internal chambers).
3. Fully tracked in the **Undo / Redo** stack.

---

## 4. 20-Level Undo / Redo & Original Reset

Every destructive geometry modification—chamfers, fillets, hybrid bevels, MeshFixer repairs, Clean Parts runs, and 90° axial rotations—is stored on a **20-level** history stack:

| Action | Shortcut | Behavior |
|---|---|---|
| **Undo** | `Ctrl+Z` / `Cmd+Z` | Restores previous geometry buffer, rebuilds `Mesh` base lines, restores Overlays (`O`), and re-runs edge detection. |
| **Redo** | `Ctrl+Y` / `Ctrl+Shift+Z` | Re-applies the undone geometry modification, rebuilds `Mesh` base lines, and re-runs edge detection. |
| **Reset to Original** | `↺ Reset to Original` | Restores the exact initially imported geometry in one click (also pushed to Undo history so Reset itself can be undone). |

---

## 5. Automated 36-Model Validation Suite (`npm test`)

The repository includes an end-to-end headless Node verification harness (`tests/validate_test_library.mjs`) executed via **`npm test`**:

- Loads all **36** built-in and test-library STL/3MF meshes (including `get3MFUnitScale` unit parsing).
- Runs `autoDetectAngleThreshold`, `detectEdges`, and `applyChamferAsync` (`width = 0.25 mm`, `segments = 1`, `profile = chamfer`).
- Verifies every output mesh with `analyzeMesh` and post-chamfer `detectEdges` (`36/36 models passed`: `isWatertight === true`, `openEdges === 0`, `nonManifoldEdges === 0`, `issueCount === 0`, plus non-zero post-chamfer sharp edges and surfaces).
