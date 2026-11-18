# UI Tour & Navigation

**Chamfer That Mesh** is structured as a responsive 3D geometry studio tailored for both desktop workstations and mobile touch screens. This chapter covers the studio workspace, CAD inspection lighting, origin-locked 360° orbit navigation, `Shading` modes, `Overlays (O)`, responsive panels, and display helpers.

---

## 1. Studio Layout Overview

![Desktop UI Overview](https://raw.githubusercontent.com/wiki/larsbrockmann/chamfer-that-mesh/images/ui-overview.png)

The workspace is divided into interactive zones:

1. **Interactive 3D Viewport (Right):** A full-height WebGL canvas featuring subtle CAD mesh-base rendering (`WireframeGeometry` + `EdgesGeometry`), transparent-pass sharp edge & face picking overlays, translucent preview ribbons, floating action pill badges (`#edge-hover-badge`), and a floating bottom-right shortcut pill (`#viewport-shortcuts-bar`).
2. **Settings & Operations Panel (Left):** A scrollable, resizable sidebar organizing File Import/Export, Edge Detection & Selection, Chamfer & Fillet Settings, Mesh Health Diagnostics, View & Orientation, real-time Info metrics, and Keyboard & Mouse Shortcuts.
3. **Info Card & Mesh Health Banner:** Displays exact bounding box dimensions ($X \times Y \times Z\text{ mm}$), triangle count, vertex count, detected edge count, and live manifold health (`Watertight ✓` or issue breakdown).
4. **Shortcuts Pill & Cheatsheet Popover (`?`):** Click the compact bottom-right viewport shortcut bar or press **`?`** to toggle the expandable `#viewport-shortcuts-popover` cheatsheet (press **`Esc`** or **`?`** to dismiss).

### 14-Light CAD Inspection Array & Neutral Surface Shading
- Models render using a neutral machined-aluminum slate finish (`#8f99ac`, `metalness: 0.24`, `roughness: 0.38`, `flatShading: true`) with subtle depth `polygonOffset` (`factor: 1`, `units: 1`) so surface wireframe/crease lines and high-contrast overlays remain crisp from any angle without z-fighting.
- Illumination combines a studio `RoomEnvironment` reflection dome (`environmentIntensity: 0.42`), a hemisphere fill light, **8 world-space octant lights** covering all directions ($\pm X, \pm Y, \pm Z$), and **5 camera-attached inspection lights** (on-axis bore headlamp, key light, side/underside fills, and grazing bevel rim light) that remain scale- and orbit-invariant.
- **Layered Transparent Render Order:** All overlays execute in Three.js's transparent render pass with `depthWrite: false` and explicit non-overlapping `renderOrder` layers so interactive overlays always render cleanly on top of the mesh base while remaining occluded behind solid front faces:
  `meshBaseWire` (`1`) < `meshCreaseLines` (`2`) < `chamferPreview` fill/edges (`3` / `4`) < `faceHighlight` (`5`) < `loosePartsPreview` fill/wire/box (`7` / `8` / `9`) < `sharpEdges` (`10`).

---

## 2. Origin-Locked 360° Turntable Orbit Navigation

Navigation uses damped CAD turntable orbit controls locked around the object center at the origin `(0, 0, 0)` with continuous 360° vertical pole-crossing:

![3D Viewport Navigation & Multi-State Selection](https://raw.githubusercontent.com/wiki/larsbrockmann/chamfer-that-mesh/images/360-rotation-and-selection.png)

| Mouse / Gesture | Camera Action | Details |
|---|---|---|
| **Left-Click + Drag** | **Origin-Locked 360° Orbit** | Rotates smoothly around `orbitPivot` `(0, 0, 0)` with inertial damping (`dampingFactor: 0.08`) and seamless north/south pole crossing (`camera.up.y` flips cleanly when crossing $\pm 90^\circ$ elevation so models never lock up at the poles). |
| **Right-Click + Drag** | **Pan Viewplane** | Shifts the camera view laterally across the viewport plane while keeping the orbit center anchored at the model origin. |
| **Scroll Wheel / Pinch** | **Center Zoom** | Zooms camera distance smoothly (`zoomToCursor: false`) while preserving origin framing. |
| **Rotation Center Toggle** | **3D Origin Gimbal** | Toggle **Rotation Center** in **View & Orientation** to display an always-on-top orange pivot sphere, RGB XYZ crosshair, and 3 orthogonal gimbal rings (`renderOrder: 998/999`, scaled dynamically to camera distance) confirming the active origin pivot. |

> [!TIP]
> If a model moves off-center after panning, click **Center & Reset View** in **View & Orientation** to reframe the active bounding box around the origin.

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

| Expanded Controls Drawer (`View & Orientation`) | Full-Screen 3D Canvas (Drawer Collapsed) |
|:---:|:---:|
| ![Mobile Bottom Sheet Layout](https://raw.githubusercontent.com/wiki/larsbrockmann/chamfer-that-mesh/images/mobile-layout.png) | ![Mobile Collapsed Canvas View](https://raw.githubusercontent.com/wiki/larsbrockmann/chamfer-that-mesh/images/mobile-portrait-drawer.png) |

- **Full-Height Canvas (`100dvh`):** Prevents mobile address-bar resize jumping while inspecting models.
- **Collapsible Drawer:** Tap **▼ Hide Controls** (or the floating **`⚙ Controls`** pill when hidden) to slide the controls out of the way and inspect geometry edge-to-edge.
- **Touch Picking Tolerance:** Single-finger taps pick edges and faces using an expanded **28 px** hit radius (`tapThreshold = 14 px`) without blocking orbit gestures.

---

## 5. Shading Modes, Overlays (`O`) & View Helpers

![View & Orientation Panel and Mesh Base Rendering](https://raw.githubusercontent.com/wiki/larsbrockmann/chamfer-that-mesh/images/view-orientation-mesh-base.png)

| Control | Description |
|---|---|
| **Shading** (`Solid` \| `Mesh` \| `Wire`) | Switches base surface rendering (persists when loading sample models):<br>• **`Mesh` *(Default)*:** Shaded solid overlaid with two-tier CAD base lines — faint triangle topology (`WireframeGeometry`, adaptive opacity `0.11` for $\le 4{,}000$ tris, ramping down `0.11 → 0.06 → 0.03` and skipped above `75{,}000` tris) plus crisp `14°` geometric crease lines (`EdgesGeometry`, opacity `0.42`) so chamfer bevels and concave corners stay clear even with overlays off.<br>• **`Solid`:** Clean shaded solid without base triangle or crease lines.<br>• **`Wire`:** Full wireframe mesh view (`material.wireframe = true`). |
| **Rotation Center** | Toggles the 3D orange origin sphere, RGB XYZ axis crosshair, and gimbal rings marking the active orbit pivot at `(0, 0, 0)`. |
| **Overlays (`O`)** | Shortcut **`O`**. Toggles interactive viewport overlays (thick `LineSegments2` sharp-edge highlights, hovered face tint, and chamfer preview ribbons) on or off without hiding the subtle **`Mesh`** base wireframe/crease lines. |
| **Center & Reset View** | Fits the camera back onto the model's current bounding box with origin pivot preserved. |
| **Rot X / Y / Z 90°** | Rotates the geometry $90^\circ$ around the selected axis, re-centers it at `(0, 0, 0)`, rebuilds mesh base lines, re-detects sharp edges, and pushes an entry onto the **Undo / Redo** stack. |
