# RetinaSight RX — Retinal Imaging & Measurement Workstation

A single-file, offline-capable dark-room fundus image viewer, measurement suite, and local patient test organizer inspired by Canon's **Retinal Imaging Control Software (RICS / RX Capture)** workflow.

> **Disclaimer:** Educational & Research Prototype — Not for Clinical Diagnosis.

## Key Features

### 1. People & Folders (Patient Registry)
- Create color-coded **Folders** (e.g., *Glaucoma Follow-Up*, *Diabetic Screening*, *General Baseline*).
- Add and edit **People** profiles with smart Month/Day/Year Date of Birth entry, live age calculation, inline folder creation, and optional baseline photo attachment.
- Track dated **Test / Visit** history with OD/OS thumbnails, saved C/D badges, and one-click **Compare Old vs. Latest**.
- Stored 100% locally and privately in the browser via **IndexedDB**, with full **JSON Backup / Restore**.

### 2. Eyes Viewer (Dark-Room Comparison Stage)
- **Comparison Layouts:** Side-by-Side (with Sync Zoom & Pan), Single, **Split Wipe** (draggable vertical curtain with aligned annotations), and **Flicker** (auto-blink or `Space` swap).
- **Canon RICS / RX Spectral & Topography Filters:** Full Color (RGB), **Red-Free** (green channel), **Emboss Positive** (optic disc relief), **Emboss Negative** (blood vessels), **Color Inversion**, **Opacity Suppression (COS)**, Choroidal (Red), and RNFL (Blue).
- Collapsible **Adjustments** popover for Brightness, Contrast, Gamma, Saved Marks, and Clinical HUD + dynamic scale bar.

### 3. Measurements (Canon-Referenced Analysis Workspace)
- **Calibration:** Canon camera FoV presets (`CR-2 AF 45°`, `CR-2 Plus AF 45°`, `CX-1 45° / 30°`) and manual **Optic Disc Calibration** (`1.50 mm = 1 DD`), with live switching between `µm / mm`, `DD`, and `px`.
- **Tools:**
  - **C/D Area (`C`)** — Optic Disc & Cup contour ellipses computing V-CDR, H-CDR, and Area Ratio
  - **C/D Line (`L`)** — Disc & Cup linear diameter ratio
  - **Linear Ruler (`R`)**, **Lesion Area (`E`)**, **3-Point Angle (`A`)**, and **Landmark Pins (`M`)**
  - **ETDRS Macular Grid** (`1 / 3 / 6 mm` draggable rings) & **2.6× Precision Loupe**
  - **Right-Click Canvas Menu** for quick boundary filters (`Emboss +`, `Emboss −`, `Inversion`), Fit, Undo, and Delete
  - **Visit Delta** comparison panel tracking C/D, Lesion Area, and Distance changes across visits
  - **CSV** measurement copy/export and **Annotated PNG** export

## Quick Start

1. Open `index.html` in Chrome, Edge, or via GitHub Pages.
2. Click **Demo Clinic** in the top-right corner to load sample folders, patients, and multi-visit 2025 vs. 2026 exams.
3. Use tabs (or keyboard shortcuts `1`, `2`, `3`) to switch between **People**, **Eyes**, and **Measurements**.
