# Edge Detection & Selection

**Chamfer That Mesh** analyzes raw STL and 3MF triangle meshes that lack CAD boundary representation (B-Rep) curves. It reconstructs topological edges, clusters connected faces, and provides interactive 3D picking tools directly in the viewport.

---

## 1. Sharp Edge Detection Pipeline

1. **Vertex Welding & Topology Mapping:** Coincident vertices across unindexed triangle soups are welded via spatial hashing ($\epsilon = 10^{-6}\text{ mm}$) to build manifold half-edge adjacency.
2. **Degenerate Triangle Filtering:** Zero-area or degenerate triangles (duplicate vertex indices or valid normal length squared $< 0.5$) are skipped before building edge adjacency (`detectEdges`, `autoDetectAngleThreshold`) and clustering surfaces (`buildSurfaces`), preventing microscopic CSG slivers from breaking sharp edge detection or face floods.
3. **Dihedral Angle Calculation:** For each interior edge shared by two valid triangles with unit normals $\mathbf{n}_1$ and $\mathbf{n}_2$:
   $$\theta = \arccos(\mathbf{n}_1 \cdot \mathbf{n}_2)$$
4. **Threshold Filtering with Floating-Point Margin:** Edges sharper than **Angle Threshold** ($\theta > \theta_{\text{threshold}} - 10^{-5}\text{ rad}$) are extracted as feature edges, ensuring post-chamfer bevel boundaries (such as exact $45^\circ$ bevel edges on a hex nut) reliably re-detect and highlight after beveling.
5. **Convexity Classification:** Compares adjacent face orientation to separate exterior convex ridges from interior concave corners.
6. **Logical Surface Clustering (`buildSurfaces`):** Triangles separated by dihedral angles $\le \theta_{\text{threshold}}$ are grouped via breadth-first search into logical planar or smoothly curved surfaces, mapping every face to all bordering sharp edges.

```
                  Exterior Ridge
                   (Convex Edge)
                       /\
                      /  \
     Normal n1 <───  /    \  ───> Normal n2
                    /  θ   \
                   /────────\
```

---

## 2. Detection Parameters, Auto Angle & Filter Tiny Edges

![Edge Detection & Selection Sidebar Closeup](https://raw.githubusercontent.com/wiki/larsbrockmann/chamfer-that-mesh/images/edge-detection-panel-closeup.png)

| Parameter / Action | Default | Range / Options | Purpose |
|---|---|---|---|
| **Angle Threshold** | Auto-detected | `0°` to `180°` | Minimum dihedral angle between adjacent triangles required to register a sharp edge. |
| **✨ Auto Button** | One-Click | Action | Scans all dihedral angles on the mesh to automatically pick the cleanest threshold separating tessellation facets from true CAD edges. |
| **Convex Edges Only** | `On` | Toggle | Restricts detection to exterior ridges so bevel cutters do not cut interior corners; toggle off to also bevel concave inner fillets. |
| **Filter Tiny Edges** *(Experimental)* | `Off` | Toggle | Expands micro-segment simplification controls for noisy or over-tessellated scans. Keep off for clean CAD meshes to preserve continuous loops. |
| **Filter Action** | `Ignore` | `Combine` \| `Ignore` \| `Both` | `Combine` merges adjacent collinear coplanar segments; `Ignore` drops isolated micro-noise shorter than `Min Length` while preserving curved loops; `Both` merges collinear segments and discards remaining micro-noise. |
| **Min Length (mm)** | `0.20 mm` | `0.05` – `2.00 mm` | Minimum edge length threshold used by **Filter Tiny Edges**. When active, a `(-N)` badge appears next to **Detected edges**. |

### How Auto Angle Detection Works
1. Click **`✨ Auto`** next to the angle readout (this also runs automatically whenever a file or sample model loads).
2. `autoDetectAngleThreshold` inspects the dihedral angle distribution across all valid interior edges and locates the widest separation gap between smooth surface facets and sharp mechanical corners.
3. The slider updates immediately, edges and logical surfaces regenerate cleanly, and a confirmation badge displays the selected angle.

---

## 3. Selection Tools & Click Modes (`Smart` | `Single Edge`)

![Interactive Face Selection and Multi-State Highlighting](https://raw.githubusercontent.com/wiki/larsbrockmann/chamfer-that-mesh/images/360-rotation-and-selection.png)

### Quick Selection Buttons & Keyboard Shortcuts

| Action | Shortcut | Description |
|---|---|---|
| **Select All** | `A` / `Ctrl+A` | Marks all detected sharp edges as active for chamfering (automatically shows Overlays). |
| **Clear** | `C` | Deselects every edge (`0 / N`). |
| **Invert** | `I` | Toggles selection state across all detected edges (automatically shows Overlays). |
| **Horizontal** | Sidebar button | Selects edges nearly parallel to the horizontal ground plane ($|\Delta y / L| \le 0.30$). |
| **Vertical** | Sidebar button | Selects vertical wall edges perpendicular to the ground plane ($|\Delta y / L| \ge 0.93$). |
| **Top / Bottom** | Sidebar button | Selects perimeter edges lying along the topmost and bottommost height bands. |

### Streamlined Viewport Click Modes (`Smart` | `Single Edge`, Toggle via `M`)

Press **`M`** or click the segmented control in **Edge Detection & Selection** to switch between two intuitive picking modes:

- **Smart *(Default)*:** Combines continuous edge-loop and face-patch picking seamlessly based on what you point at:
  - **Point at an edge:** Follows tangent-continuous neighbors of matching convexity (`chainId`) to hover and toggle the entire loop or contour at once (`Loop (N segments)`).
  - **Point inside a face:** Targets the logical surface patch (`buildSurfaces`) and toggles **all** sharp edges bordering that face at once — if all adjacent edges are already selected, clicking deselects them; if none or some are selected, clicking selects them all.
  - **Front-Depth Occlusion Filtering:** `maxFrontDist` raycast filtering ensures hidden back-side edges never steal hover or click focus from front-facing geometry.
- **Single Edge *(Precision Mode)*:** Toggles only the individual edge segment directly under the cursor; face picking is disabled so tight adjacent edges can be edited one segment at a time.

| Hover Selected Face (Click to Deselect `−`) | Hover Unselected Face (Click to Select `+`) |
|:---:|:---:|
| ![Warm Coral-Orange Face Hover to Deselect](https://raw.githubusercontent.com/wiki/larsbrockmann/chamfer-that-mesh/images/face-selection-hover-deselect.png) | ![Bright Emerald-Mint Face Hover to Select](https://raw.githubusercontent.com/wiki/larsbrockmann/chamfer-that-mesh/images/face-selection-hover-select.png) |
| *Warm Coral-Orange overlay previews edges about to be removed (`114 / 114`)* | *Bright Emerald-Mint overlay previews edges about to be added (`110 / 114`)* |

---

## 4. 4-State Semantic Palette & Overlay Layering

Edges (`LineSegments2`, `renderOrder: 10`), translucent face overlays (`renderOrder: 5`), and the floating top pill badge follow a unified 4-state semantic color scheme rendered in Three.js's transparent pass strictly above the subtle `Mesh` base wireframe (`1`) and crease lines (`2`) against the machined-aluminum surface (`#8f99ac`):

| State | Color | Meaning & Behavior |
|---|---|---|
| **Selected** | **Electric Cyan** (`#00d4ff`) | Active edges queued for chamfer/fillet cutting. |
| **Hover (Deselect `−`)** | **Warm Coral-Orange** (`#ff6b38`) | Hovering currently selected edges or a fully selected face (`Click to deselect (−)`). High contrast against surrounding cyan edges confirms what will be removed. |
| **Unselected** | **Dark Muted Graphite** (`#333b4d`) | Inactive edges currently excluded from chamfering. |
| **Hover (Select `+`)** | **Bright Emerald-Mint Green** (`#1ff08f`) | Hovering unselected or partially selected edges/faces (`Click to select (+)`). Signals what will be added on click. |

### Immediate Post-Click Confirmation & Overlay Toggle (`O`)
- Immediately after clicking an edge or face, the active hover overlay clears (`postClickOrigin` suppresses hover preview until the pointer moves at least `4 px`), revealing the true resulting **Dark Muted Graphite** (deselected) or **Electric Cyan** (selected) color under a stationary cursor.
- Press **`O`** at any time to toggle all interactive overlays (**Selected/Unselected Edges**, **Face Hover**, and **Chamfer Preview**) on or off while keeping the underlying **`Mesh`** base wireframe and crease lines visible.
