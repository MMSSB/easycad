<div align="center">

# EasyCAD Studio Pro

**Effortless 2D CAD Drafting & DXF/DWG Viewer/Editor in Pure HTML, CSS & Vanilla JavaScript**

[![License: MIT](https://img.shields.io/badge/License-MIT-38bdf8.svg)](https://opensource.org/licenses/MIT)
[![Dependencies](https://img.shields.io/badge/Dependencies-Zero-10b981.svg)](#architecture--tech-stack)
[![Format Support](https://img.shields.io/badge/Formats-DXF%20%7C%20DWG%20%7C%20SVG%20%7C%20PNG%20%7C%20JSON-818cf8.svg)](#file-formats--export-studio)
[![Languages](https://img.shields.io/badge/UI%20Languages-10%20(inc.%20RTL%20Arabic)-f59e0b.svg)](#multi-language--rtl-support)

[Live Demo](#quick-start) · [Features](#complete-feature-overview) · [Lego CAD Blocks](#lego-style-parametric-cad-blocks) · [Shortcuts](#keyboard-shortcuts--command-line-aliases) · [Architecture](#architecture--tech-stack)

</div>

---

## Overview

**EasyCAD Studio Pro** is a browser-based **2D CAD studio and DXF/DWG viewer & editor** built with **pure HTML5 Canvas, CSS3, and Vanilla JavaScript**—with no external CSS frameworks, build tools, or third-party dependencies.

It bridges the gap between complex engineering CAD software and everyday usability. Homeowners, makers, students, and designers can snap pre-built "Lego-style" architectural and mechanical blocks together with direct drag-and-drop ease, while experienced drafters retain full AutoCAD command aliases, 256-color ACI layer management, magnetic OSNAP tracking, and precision modification tools.

---

## Complete Feature Overview

### 1. Approachable "Lego Block" & Direct Manipulation Workflow
- **Click-and-Drag Moving**: Select any entity or group and drag directly on the canvas without needing base-point prompts.
- **Visual Rotation Wheel**: Grab the overhead green circular handle on any selected object to rotate smoothly, with automatic 15° angle snapping.
- **Interactive Corner & Endpoint Grips**: Drag blue control grips to resize boxes, stretch line endpoints, or adjust circle radii in real time.
- **Floating Contextual Selection Pill**: Selecting objects reveals an on-canvas action bar for one-click **Move**, **Duplicate**, **Multi-Copy**, **Rotate 45° / 90°**, **Mirror**, **Offset**, **Fillet**, and **Delete**.
- **Window & Crossing Selection**:
  - Drag **left-to-right** (Solid Blue Window) to select shapes completely enclosed.
  - Drag **right-to-left** (Dashed Green Crossing) to select shapes touched by the box.
- **Hover-Glow Feedback**: Hovering over any entity highlights it with a soft cyan glow so you always know what you are about to select or move.

### 2. Full 2D Drafting & Precision Drawing Tools
- **Core Geometry**: `Line (L)`, `Polyline (PL)`, `Rectangle / Box (REC)`, `Circle (C)`, `Arc (A)`, `Polygon (POL)`, `Spline (SPL)`, and `Revision Cloud (REVCLOUD)`.
- **Annotation & Measurement**:
  - Editable **Text Labels** (double-click any text on canvas to edit inline).
  - **Linear & Radial Dimensions** with automatic unit formatting.
  - Live **Distance (`DI`)** and **Area (`AREA`)** measurement tools.
- **Floating Numeric Precision Input**: While drawing lines, boxes, or circles, type exact lengths or radii directly into the floating input box.
- **Magnetic Snaps & Tracking**:
  - **OSNAP (`F3`)**: Endpoint, Midpoint, Center, Quadrant, and Intersection markers.
  - **Grid Snap (`F9`)**: Configurable grid spacing and subdivision snapping.
  - **Ortho Mode (`F8`)**: Locks cursor movement to strict 0°, 90°, 180°, and 270° axes.
  - **Polar Tracking (`F10`)**: Dynamic angular alignment guides at 15°, 30°, 45°, and 90° increments.

### 3. Smart Modification Tools
- **Hover-Preview Trim (`TR`)**: Hovering over intersecting lines highlights the exact cuttable segment in bright red before you click.
- **Extend (`EX`)**: Extend line endpoints cleanly to meet boundary edges.
- **Offset (`O`)**: Generate parallel walls, double lines, and concentric shapes at any custom offset distance.
- **Fillet (`F`)**: Round sharp corners between intersecting lines with a configurable radius.
- **Rectangular & Polar Array (`AR`)**: Duplicate objects in customizable rows/columns or circular patterns.
- **Mirror (`MI`), Scale (`SC`), Move (`M`), Copy (`CO`), Rotate (`RO`)**: Full suite of classic CAD transforms.

### 4. True AutoCAD Layer & Color System (ACI 1–255)
- **Official AutoCAD Color Index (ACI 1–255)**: Full 256-color palette picker plus TrueColor support and `BYLAYER` color inheritance.
- **Adaptive ACI 7**: Automatically renders white on dark backgrounds and crisp black on light/paper themes.
- **Top Menu `Layers & Colors ▾` & Layer Manager**:
  - Switch global display modes instantaneously: **Show Layer Colors**, **Monochrome (B&W)**, **Grayscale CAD**, and **Blueprint Cyan**.
  - Per-layer **Visibility (`👁`)**, **Color/Mono override (`🎨`)**, **Lock/Unlock (`🔒`)**, **Isolate Active Layer**, and **Invert Visibility**.

### 5. Super Dynamic Mouse Zoom & Navigation
- **Cursor-Anchored Velocity Zoom**: Smooth exponential wheel zooming from **0.01% to 10,000,000%**, centered directly under your pointer.
- **Modifier Zoom Speeds**: Hold `Shift` + Scroll for hyper-zoom or `Ctrl` + Scroll for micro-precision zoom.
- **Navigation Commands**:
  - **Zoom Extents (`Z`)** or **Double-Click** empty canvas space / middle mouse button to fit all geometry.
  - **Zoom Window (`ZW`)**: Drag a box to zoom into a specific detail.
  - **Zoom Selection (`ZS`)**: Frame currently selected entities.
  - **Zoom Previous (`ZP`)**: Step back through your view history.

### 6. Live Save & Export Studio Modal (`Ctrl + S`)
- **Real-Time Visual Preview**: Inspect an exact live snapshot of your drawing before downloading.
- **Customizable Export Options**:
  - **Background**: Match Canvas Theme, Clean White Paper, Pure Black CAD, or Transparent PNG.
  - **Color Output**: Current View Colors, Force Full Layer Colors, or Black & White Print Mode.
  - **Resolution**: Export crisp raster images at `1x HD`, `2x Ultra`, or `3x 4K`.
  - **Grid Toggle**: Include or hide reference grid lines in exported images.
- **Supported Formats**: `.DXF`, `.DWG`, `.PNG`, `.SVG`, and `.JSON` project files.

### 7. Themes, Accessibility & Multi-Language UI
- **5 Real-Time Themes**:
  1. **System Default** (automatically follows OS light/dark preference)
  2. **Pure Black (OLED)**
  3. **Midnight Slate**
  4. **Daylight Studio**
  5. **Classic AutoCAD**
- **10 Languages with RTL Support**: English, Arabic (`العربية` with full Right-to-Left layout flipping), Spanish, French, German, Portuguese, Russian, Chinese, Japanese, and Hindi.
- **Responsive Across Devices**: Fluid `ResizeObserver` canvas with `devicePixelRatio` sharpness and slide-over panels for desktop, tablet, and mobile viewports.

---

## Lego-Style Parametric CAD Blocks

Stamp ready-made architectural, interior, electrical, and mechanical blocks with live **Scale** and **Rotation Angle** sliders:

| Category | Built-in Parametric Blocks |
| :--- | :--- |
| **Architecture** | Swing Door, Double Door, Sliding Door, Standard Window, Bay Window, Spiral Staircase, Straight Stairs, Structural Column |
| **Living & Bedroom** | Double Bed, Single Bed, 3-Seat Sofa, Corner Sectional, Armchair, Coffee Table, TV Console, Wardrobe |
| **Kitchen & Dining** | Round Dining Set, Rectangular Dining Table, Kitchen Sink, 4-Burner Stove, Refrigerator, Kitchen Island |
| **Bathroom & Utility** | Toilet (WC), Wash Basin, Bathtub, Corner Shower, Washing Machine |
| **Landscape & Symbols** | Garden Tree, Bush/Shrub, North Arrow, Elevation Marker, Section Callout |
| **Mechanical & Fasteners** | Involute Cog Gear, Hex Bolt, Hex Nut, Ball Bearing, Compression Spring, 5-Point Star |

---

## Keyboard Shortcuts & Command Line Aliases

Type commands directly into the bottom AutoCAD-style command bar (with live autocomplete) or use single-key shortcuts:

| Alias / Shortcut | Command | Description |
| :--- | :--- | :--- |
| `L` | `LINE` | Draw straight line segments |
| `PL` | `PLINE` | Draw connected multi-segment polylines |
| `REC` | `RECTANG` | Draw rectangles / boxes |
| `C` | `CIRCLE` | Draw circles by center and radius |
| `A` | `ARC` | Draw 3-point arcs |
| `POL` | `POLYGON` | Draw regular N-sided polygons |
| `SPL` | `SPLINE` | Draw smooth curved splines |
| `T` / `DT` | `TEXT` | Place editable text annotations |
| `DIM` | `DIMENSION` | Add linear measurement dimensions |
| `TR` | `TRIM` | Trim lines at intersections with hover preview |
| `EX` | `EXTEND` | Extend lines to boundary edges |
| `O` | `OFFSET` | Create parallel offset geometry |
| `F` | `FILLET` | Round corners between two lines |
| `M` | `MOVE` | Move selected objects |
| `CO` / `CP` | `COPY` | Duplicate selected objects |
| `RO` | `ROTATE` | Rotate selected objects |
| `SC` | `SCALE` | Scale selected objects |
| `MI` | `MIRROR` | Mirror objects across an axis |
| `AR` | `ARRAY` | Create rectangular or polar arrays |
| `E` / `Delete` | `ERASE` | Delete selected objects |
| `DI` | `DIST` | Measure distance and angle between two points |
| `AREA` | `AREA` | Calculate enclosed area and perimeter |
| `LC` | `LAYERCOLOR` | Toggle Layer Colors ON / OFF (Monochrome) |
| `Z` | `ZOOM` | Zoom Extents (fit entire drawing) |
| `ZW` | `ZOOMWIN` | Zoom to a dragged window box |
| `ZS` | `ZOOMSEL` | Zoom to selected objects |
| `ZP` | `ZOOMPREV` | Return to previous zoom view |
| `F3` | `OSNAP` | Toggle magnetic Object Snaps |
| `F8` | `ORTHO` | Toggle 90° Orthogonal cursor lock |
| `F9` | `SNAP` | Toggle Grid Snap |
| `F10` | `POLAR` | Toggle Polar Angle Tracking |
| `Ctrl + S` | `EXPORT` | Open Live Save & Export Studio modal |
| `Ctrl + Z` | `UNDO` | Undo last action |
| `Ctrl + Y` | `REDO` | Redo undone action |
| `Ctrl + A` | `SELECTALL` | Select all visible entities |
| `Esc` | `CANCEL` | Close any modal/dropdown, cancel active tool, or deselect |

---

## Project Structure

```text
easycad-studio/
├── index.html       # Modern product landing page with interactive blueprint preview & launch CTA
├── easycad.html     # Complete standalone EasyCAD Studio Pro application (HTML + CSS + Vanilla JS)
└── README.md        # Full documentation, shortcuts, and setup instructions
