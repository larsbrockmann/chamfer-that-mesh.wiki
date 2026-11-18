# UI Tour & Navigation

**Chamfer That Mesh** is structured as a responsive 3D geometry studio tailored for both desktop workstations and mobile touch screens. This chapter covers the studio workspace, inspection lighting, turntable orbit navigation, Auto Clean-View, responsive panels, and display helpers.

---

## 1. Studio Layout Overview

![Desktop UI Overview](https://raw.githubusercontent.com/wiki/larsbrockmann/chamfer-that-mesh/images/ui-overview.png)

The workspace is divided into interactive zones:

1. **Interactive 3D Viewport (Right):** A full-height WebGL canvas featuring interactive edge & face picking overlays, translucent preview ribbons, floating action pill badges (`#edge-hover-badge`), and real-time mesh rendering.
2. **Settings & Operations Panel (Left):** A scrollable, resizable sidebar organizing File Import/Export, Edge Detection & Selection, Chamfer & Fillet Settings, Mesh Health Diagnostics, View & Orientation, and real-time mesh statistics (`Info`).
3. **Info Card & Mesh Health Banner:** Displays exact bounding box dimensions ($X \times Y \times Z\text{ mm}$), triangle count, vertex count, detected edge count, and live manifold health (`Watertight ✓` or issue breakdown).

### 14-Light CAD Inspection Array & Neutral Surface Shading
- Models render using a neutral machined-aluminum slate finish (`#8c96a8`, `flatShading: true`) so cyan, coral-orange, emerald-green, and dark graphite overlays remain legible from any angle without washing out.
- Illumination combines a studio `RoomEnvironment` reflection dome (`environmentIntensity: 0.42`), a hemisphere fill light, **8 world-space octant lights** covering all directions ($\pm X, \pm Y, \pm Z$), and **5 camera-attached inspection lights** (including an on-axis bore headlamp, key light, side/underside fills, and grazing bevel rim light) that remain scale- and orbit-invariant.

---

## 2. CAD Turntable Orbit Navigation

Navigation uses damped CAD turntable orbit controls with cursor-aware pivot tracking so models never flip awkwardly upside-down:

![3D Viewport Navigation & Multi-State Selection](https://raw.githubusercontent.com/wiki/larsbrockmann/chamfer-that-mesh/images/360-rotation-and-selection.png)

| Mouse / Gesture | Camera Action | Details |
|---|---|---|
| **Left-Click + Drag** | **Turntable Orbit** | Rotates smoothly around the active `orbitPivot` with inertial damping (`dampingFactor: 0.08`). |
| **Right-Click + Drag** | **Pan Viewplane** | Shifts the camera and target horizontally/vertically across the screen plane. |
| **Scroll Wheel / Pinch** | **Zoom To Cursor** | Exponential zoom centered precisely on the cursor point over the mesh or background. |
| **Pointer Down on Mesh** | **Dynamic Orbit Pivot** | Raycasts the visible mesh (or preview ribbon/edge) under the pointer and anchors rotation directly around that 3D surface point (`syncTargetDepthToPoint` on middle/right pan). |

> [!TIP]
> If a model moves off-center after panning or zooming closely, click **Center & Reset View** in the **View & Orientation** section to reframe the active bounding box cleanly.

---

## 3. Desktop Resizable Sidebar

On desktop displays ($\ge 768\text{ px}$ width), you can customize the settings panel width via the vertical divider handle (`#sidebar-resizer`):

- **Interactive Drag:** Hover between `#sidebar` and `#viewport` until `col-resize` appears, then drag to any width between **240 px** and **720 px** (capped at 60% of viewport width).
- **Double-Click Reset:** Double-click the divider handle to restore the default responsive CSS width (`--sidebar-width`).
- **Keyboard Stepping:** Focus the divider handle and press **`ArrowLeft`** or **`ArrowRight`** to adjust panel width in **16 px** increments.
- **Persistent Preference:** Your custom width persists in browser `localStorage` under `chamfer_sidebar_width`.

---

## 4. Mobile Bottom-Sheet Drawer

On mobile and tablet screens ($< 768\text{ px}$ width), the studio transitions into a bottom-sheet drawer layout (`#mobile-panel-toggle`):

| Expanded Controls Drawer | Full-Screen 3D Canvas (Drawer Collapsed) |
|:---:|:---:|
| ![Mobile Bottom Sheet Layout](https://raw.githubusercontent.com/wiki/larsbrockmann/chamfer-that-mesh/images/mobile-layout.png) | ![Mobile Collapsed Canvas View](https://raw.githubusercontent.com/wiki/larsbrockmann/chamfer-that-mesh/images/mobile-portrait-drawer.png) |

- **Full-Height Canvas (`100dvh`):** Prevents mobile address-bar resize jumping while inspecting models.
- **Collapsible Drawer:** Tap **▼ Hide Controls** (or the floating **`Controls`** pill when hidden) to slide the controls out of the way and inspect geometry edge-to-edge.
- **Touch Picking Tolerance:** Single-finger taps pick edges and faces using an expanded **28 px** hit radius (`tapThreshold = 14 px`) without blocking orbit gestures.

---

## 5. Auto Clean-View & Viewport Display Helpers

- **Auto Clean-View After Chamfering:** Immediately after **Apply Chamfer** completes, **Edge Highlight** switches off automatically so you can inspect the freshly beveled facets and specular highlights unobstructed. Pressing any selection shortcut (`A`, `I`, `H`, `V`, `T`), toggling **Edge Highlight** back on, enabling **Preview**, or running **Undo / Redo** automatically restores edge overlays.

| Control | Description |
|---|---|
| **Wireframe** | Overlays thin wireframe triangulation across the solid mesh (`#mesh.material.wireframe`), revealing CSG subdivision quality around chamfers and fillets. |
| **Grid** | Toggles a millimeter-scaled ground plane grid sized dynamically to the active model. |
| **Axes** | Displays origin coordinate axes (Red = $+X$, Green = $+Y$, Blue = $+Z$). |
| **Edge Highlight** | Toggles visibility of the thick `LineSegments2` feature edge overlays and active face hover highlight. |
| **Center & Reset View** | Fits the camera back onto the model's current bounding box. |
| **Rot X / Y / Z 90°** | Rotates the geometry $90^\circ$ around the selected axis, re-centers it at `(0, 0, 0)`, re-detects sharp edges, and pushes an entry onto the **Undo / Redo** stack. |
