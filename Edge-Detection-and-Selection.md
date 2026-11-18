# Edge Detection & Selection

**Chamfer That Mesh** analyzes raw STL and 3MF triangle meshes that lack CAD boundary representation (B-Rep) curves. It reconstructs topological edges, clusters connected faces, and provides interactive 3D picking tools directly in the viewport.

---

## 1. Sharp Edge Detection Pipeline

1. **Vertex Welding & Topology Mapping:** Coincident vertices across unindexed triangle soups are welded via spatial hashing ($\epsilon = 10^{-6}\text{ mm}$) to build manifold half-edge adjacency.
2. **Dihedral Angle Calculation:** For each interior edge shared by two triangles with unit normals $\mathbf{n}_1$ and $\mathbf{n}_2$:
   $$\theta = \arccos(\mathbf{n}_1 \cdot \mathbf{n}_2)$$
3. **Threshold Filtering:** Edges sharper than **Angle Threshold** ($\theta > \theta_{\text{threshold}}$) are extracted as feature edges.
4. **Convexity Classification:** Compares adjacent face orientation to separate exterior convex ridges from interior concave corners.
5. **Logical Surface Clustering (`buildSurfaces`):** Triangles separated by dihedral angles $\le \theta_{\text{threshold}}$ are grouped via breadth-first search into logical planar or smoothly curved surfaces, mapping every face to all bordering sharp edges.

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
2. `autoDetectAngleThreshold` inspects the dihedral angle distribution across all interior edges and locates the widest separation gap between smooth surface facets and sharp mechanical corners.
3. The slider updates immediately, edges and logical surfaces regenerate cleanly, and a confirmation badge displays the selected angle.

---

## 3. Selection Tools, Face Picking & Click Modes

![Interactive Face Selection and Multi-State Highlighting](https://raw.githubusercontent.com/wiki/larsbrockmann/chamfer-that-mesh/images/360-rotation-and-selection.png)

### One-Click Selection Buttons & Hotkeys

| Action | Hotkey | Description |
|---|---|---|
| **Select All** | `A` / `Ctrl+A` | Marks all detected sharp edges as active for chamfering. |
| **Clear** | `C` | Deselects every edge (`0 / N`). |
| **Invert** | `I` | Toggles selection state across all detected edges. |
| **Horizontal** | `H` | Selects edges nearly parallel to the horizontal ground plane ($|\Delta y / L| \le 0.30$). |
| **Vertical** | `V` | Selects vertical wall edges perpendicular to the ground plane ($|\Delta y / L| \ge 0.93$). |
| **Top / Bottom** | `T` | Selects perimeter edges lying along the topmost and bottommost height bands. |

### Viewport Click Modes (`Chain Loop` | `Single Edge` | `Face`)

- **Chain Loop (`L`, Default):** Clicking any edge follows tangent-continuous neighbors of matching convexity across the surface to toggle the entire continuous loop or contour at once.
- **Single Edge (`S`):** Toggles only the individual edge segment under the pointer.
- **Face (`F`):** Hover and click any logical surface patch (planar hexagon face, inner cylindrical bore, stepped ledge, etc.) to toggle **all** sharp edges bordering that face in a single click:
  - If **every** adjacent edge on the face is currently selected, clicking deselects all of them.
  - If **none** or **some** adjacent edges are selected, clicking selects all adjacent edges on that face.
- **Hybrid Face Picking & Back-Face Occlusion Filtering:** Even while in **Chain Loop (`L`)** or **Single Edge (`S`)** mode, moving the cursor into the interior of a front-facing surface away from sharp edges automatically targets that face (`maxFrontDist` raycast filtering blocks hidden back-side edges from stealing focus).

| Hover Selected Face (Click to Deselect `−`) | Hover Unselected Face (Click to Select `+`) |
|:---:|:---:|
| ![Warm Coral-Orange Face Hover to Deselect](https://raw.githubusercontent.com/wiki/larsbrockmann/chamfer-that-mesh/images/face-selection-hover-deselect.png) | ![Bright Emerald-Mint Face Hover to Select](https://raw.githubusercontent.com/wiki/larsbrockmann/chamfer-that-mesh/images/face-selection-hover-select.png) |
| *Warm Coral-Orange overlay previews edges about to be removed (`114 / 114`)* | *Bright Emerald-Mint overlay previews edges about to be added (`110 / 114`)* |

---

## 4. 4-State Semantic Palette & Post-Click Confirmation

Edges (`LineSegments2`), translucent face overlays, and the floating top badge follow a unified 4-state semantic color scheme against the neutral machined-aluminum mesh (`#8c96a8`):

| State | Color | Meaning & Behavior |
|---|---|---|
| **Selected** | **Electric Cyan** (`#00d4ff`) | Active edges queued for chamfer/fillet cutting. |
| **Hover (Deselect `−`)** | **Warm Coral-Orange** (`#ff6b38`) | Hovering currently selected edges or a fully selected face (`Click to deselect (−)`). High contrast against surrounding cyan edges confirms what will be removed. |
| **Unselected** | **Dark Muted Graphite** (`#333b4d`) | Inactive edges currently excluded from chamfering. |
| **Hover (Select `+`)** | **Bright Emerald-Mint Green** (`#1ff08f`) | Hovering unselected or partially selected edges/faces (`Click to select (+)`). Signals what will be added on click. |

### Immediate Post-Click Confirmation
Immediately after clicking an edge or face, the active hover overlay clears (`postClickOrigin` suppresses hover preview until the pointer moves at least `4 px`). This reveals the true resulting **Dark Muted Graphite** (deselected) or **Electric Cyan** (selected) color right at the moment of click instead of flashing the opposite hover tint underneath a stationary cursor.
