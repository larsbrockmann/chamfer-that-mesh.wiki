# Bevel Profiles & Engine

**Chamfer That Mesh** executes exact WebAssembly Constructive Solid Geometry (CSG) booleans on STL and 3MF triangle meshes. This guide covers the three bevel profiles, dimensional controls, translucent preview ribbons, and the **Manifold-3D** beveling pipeline.

---

## 1. The Three Bevel Profiles

```
    1. Flat Chamfer               2. Radial Fillet                 3. Hybrid Bevel
      ┌─────────┐                   ┌─────────┐                     ┌─────────┐
      │         │                   │         │                     │         │
      │         │                   │       ╭─┘                     │       /─┘ (blended arc/flat)
      │       /─┘ (flat 45°)        │      (    (circular arc)      │      /    (smooth flat-arc blend)
      │      /                      │     │                         │    ╭─┘
      └─────┘                       └─────┘                         └────┘
```

### 1. Chamfer (Planar Break-Edge)
- **Geometry:** A flat $45^\circ$ planar cut along each selected dihedral edge with clean 3-way corner miters.
- **Segments:** Fixed at `1` segment.
- **Best For:** 3D printing build-plate elephant-foot relief, 45° overhang-free bottom edges, mechanical deburring, and crisp CAD parts.
- **Performance:** Fastest CSG boolean cut with minimal triangle overhead.

![Applied Chamfer Closeup](https://raw.githubusercontent.com/wiki/larsbrockmann/chamfer-that-mesh/images/chamfer-applied.png)

---

### 2. Fillet (Radial Circular Arc)
- **Geometry:** A circular cylindrical arc tangent to both adjacent surfaces (`Math.cos(ang)` / `Math.sin(ang)` cross-section).
- **Segments:** Configurable from **2** to **12** segments (defaults to **6** when selected). Higher segment counts produce smoother specular shading.
- **Best For:** Ergonomic enclosures, stress-concentration relief, molded housings, and smooth industrial surfaces.

![Applied Fillet Closeup](https://raw.githubusercontent.com/wiki/larsbrockmann/chamfer-that-mesh/images/fillet-applied.png)

---

### 3. Hybrid (Chamfer-Fillet Blend)
- **Geometry:** A 50/50 geometric blend (`lerpVectors(linearChamfer, circularArc, 0.5)`) combining a pronounced beveled flat center with curved shoulder transitions at both surface borders.
- **Segments:** Configurable from **3** to **12** segments (defaults to **5** when selected).
- **Best For:** Softening sharp 45° chamfer border creases while keeping strong light-catching bevel lines.

| Hex Nut Hybrid Wireframe | 12-Tooth Gear Hybrid Wireframe |
|:---:|:---:|
| ![Hex Nut Hybrid Bevel Wireframe](https://raw.githubusercontent.com/wiki/larsbrockmann/chamfer-that-mesh/images/hybrid-bevel-wireframe.png) | ![Spur Gear Hybrid Bevel Wireframe](https://raw.githubusercontent.com/wiki/larsbrockmann/chamfer-that-mesh/images/spur-gear-hybrid-wireframe.png) |
| *Uniformly tessellated hybrid bevels across flat perimeter & cylindrical bore* | *Multi-segment watertight hybrid transitions around 12 involute gear teeth* |

---

## 2. Dimensional Controls & Dynamic Slider Scaling

- **Width (mm):** Supports widths from **$0.01\text{ mm}$ to $100\text{ mm}$**.
  - Smart initial defaults: **$0.2\text{ mm}$** for compact models ($< 25\text{ mm}$ max dimension) and **$0.5\text{ mm}$** for larger models.
- **Dynamic Range Auto-Expansion:** The slider initializes to `0.1 – 1.0 mm` for fine control. Typing a smaller or larger value into the numeric box automatically expands `slider.min` / `slider.max` and adjusts stepping precision (`0.1` / `0.01` / `any`).
- **Segments (`1 – 12`):** Enabled automatically for **Fillet** and **Hybrid** profiles; locked to `1` for **Chamfer**.

---

## 3. Live 3D Preview Ribbons

Toggle **Preview** on before committing any boolean operation to inspect exact cutting bounds:

![Chamfer Preview Ribbon Closeup](https://raw.githubusercontent.com/wiki/larsbrockmann/chamfer-that-mesh/images/chamfer-preview-ribbon.png)

- **Translucent Emerald Overlay:** Generates semi-transparent green cutter ribbons (`buildVertexChamferFrames`) along every currently selected edge or loop, layered in the transparent pass (`renderOrder: 3/4`, `depthWrite: false`) cleanly above **`Mesh`** base wireframe/crease lines (`1–2`) and below sharp-edge highlights (`10`).
- **Instant Interactive Feedback:** Adjusting **Width**, switching profiles (**Chamfer** / **Fillet** / **Hybrid**), changing **Segments**, or toggling individual edges/faces updates the ribbon live without touching mesh triangles or Undo history. Press **`O`** at any time to temporarily hide overlays alongside edges.

---

## 4. Manifold-3D WebAssembly CSG Pipeline

When you click **Apply Chamfer**, `applyChamferAsync` runs a guaranteed-manifold boolean pipeline:

1. **Vertex Frames & Smooth Miter Scaling (`buildVertexChamferFrames`):** Computes face normals and surface inset directions along every edge, aligning smooth neighbors and scaling miter corners cleanly (`scale <= 1.414`).
2. **Head-to-Tail Loop Orientation (`orderChainHeadToTail`):** Raw STL/3MF edges often meet head-to-head with arbitrary vertex ordering. Chains and closed polygon loops (such as the outer hexagonal perimeter of a hex nut) are walked and oriented strictly head-to-tail, sorting insets transversely ($\vec{d} \times \vec{n}_{\text{corner}}$) so cutter prisms connect cleanly without twist or duplicate half-edges.
3. **Conflict-Free Multi-Pass Scheduling (`scheduleNonOverlappingPasses`):** Non-overlapping chains are packed into conflict-free passes via bounding box and shared-corner tests.
4. **Concave Additive Filleting & Wall Trimming (`trimSectionToWalls`):** When **Convex Edges Only** is disabled, concave edges build additive cutter volumes (`UNION`) trimmed flush against adjacent outer walls instead of poking through exterior faces.
5. **Manifold-3D WebAssembly CSG (`applyChamferWithManifold`):**
   - Evaluates exact booleans (`Manifold.difference` for convex cuts, `Manifold.union` for concave fillets) in C++ WebAssembly, guaranteeing **watertight 2-manifold output** (`0` open edges, `0` non-manifold edges).
   - Runs `curManifold.simplify(1e-4)` and `curManifold.decompose()` to strip severed micro-slivers ($\le 1\%$ of total model volume).
   - If the input mesh is non-manifold and cannot initialize `Manifold`, the engine automatically falls back to **`three-bvh-csg`**.
6. **Post-Chamfer Re-Detection & Abort Support:** Pressing **`Esc`** or clicking **⏹ Stop Operation** cancels cleanly via `AbortController` and rolls back safely. Upon completion, `Preview` turns off, the **`Mesh`** base lines rebuild, and sharp edges re-detect across all newly beveled seams (keeping **Overlays** visible so you can verify or select new bevel edges right away; press **`O`** anytime to toggle overlays off and inspect the raw bevel faces with subtle mesh lines).
