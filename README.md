# RetinaSight RX — Retinal Imaging & Measurement Workstation

A single-file, offline-capable dark-room fundus image viewer, measurement suite, and local patient test organizer — rebuilt as a high-efficiency clinical workstation, inspired by Canon's Retinal Imaging Control Software (RICS / RX Viewer) workflow.

> **Disclaimer: Educational & Research Prototype — Not for Clinical Diagnosis.**

## The 3 Screens

### 1. Patient Management
- Compact search & registration bar: Patient ID, Name (Last, First), Birth Date, Sex, Disease tag, Clinical Notes — with Add and Clear, live filtering as you type
- High-density sortable Patient List table: Patient ID, Patient Name, Birth Date, Sex, Disease, Notes, Latest Exam Date
- Examination List panel for the selected patient, grouped by Exam Date, with OD/OS fundus photo thumbnails, capture time, eye side, and V-CDR tags
- Import / Refresh buttons

### 2. Retinal Report & Comparison Viewer
- Persistent Patient Banner: Patient ID, Name, DOB/Sex, Disease tag, Patient Comment, Baseline → Current V-CDR trend
- Examination List (By Date / By Mode) with OD/OS thumbnails
- Thumbnail Strip with 1-col / 2-col toggle
- View modes: Single, Both Eyes, Comparison, Progression — with layouts 1x1 / 2x1 / 2x2, Colour / RGB selector, and Sync Zoom & Pan
- Pure black edge-to-edge canvas with a top-left metadata overlay, including V-CDR, +0.08 Progression badge, and ISNT Rule status on the Current panel
- Right-edge floating vertical toolbar: Magnifier Loupe, Hand Pan, Brightness/Contrast, Zoom In/Out, Fit, 100% / Full Screen, Enlarged Analysis
- Bottom Examination Comments bar, plus Print PDF / Export PNG / Save Clinical Report

### 3. Enlarged Analysis, Filters & C/D Measurement
- Pure black full-height canvas with an enlarged fundus photograph and disc/cup overlays
- Mouse Mode & Orientation: Pointer, Loupe (2.8x), Hand Pan, Brightness/Contrast — plus Zoom In/Out, Fit, 100%, Rotate 90°, Flip H/V
- Tabbed Clinical Inspector:
  - **Filters:** Colour Channels (Red, Green, Blue), Digital Red-Free, Digital Cobalt, Invert, Emboss +/−, Brightness / Contrast / Gamma sliders
  - **Annotations:** Arrow, Line, Circle, Marker, Text
  - **C/D Ratio:** Area Ratio and Vertical Line Ratio tools, with a results card showing Vertical / Horizontal / Area C/D, V-DISC / V-CUP, Disc / Cup / Rim Area, trend vs baseline, Rim Loss, and a live ISNT Rule Violation alert
- Bottom action row: Save Copy, Undo, Reset, Close

## Demo Patient (synthetic data only)

**Vance, Harold R. — P-20844 — DOB 1956-08-22 — 68y, M**
- Disease: POAG Suspect · Asymmetric CDR
- Clinical Impression: High Suspicion of POAG
- Baseline 2023-10-15: OD V-CDR 0.65, OS 0.44
- Interim 2024-11-08: OD V-CDR 0.69, OS 0.44
- Current 2025-05-14: OD V-CDR 0.73, OS 0.45
- Trend: Baseline V-CDR 0.65 → Current 0.73 (**+0.08 Progression**), Rim Loss **-0.19 mm²**, ISNT Rule Violation (inferior rim thinnest)
- Current OD: Vertical C/D 0.73 (BORDERLINE), Horizontal 0.68, Area 0.54, V-DISC 1.84 mm, V-CUP 1.34 mm, Disc Area 2.54 / Cup Area 1.37 / Rim Area 1.17 mm²

All fundus images are generated synthetically in the browser. No real patient photos or real patient names are used anywhere in this project.

## Measurements

- **Measure bar (8 tools):** Move/Pan (V), Line/Ruler (L), Circle (C), Optic Disc — amber ellipse (D), Optic Cup — blue ellipse (U), Area/Outline (A), Angle (G), Calibrate (K)
- **Guided "Measure disc & cup":** draw the disc first, then the cup automatically — the results panel updates when the ratios land
- Outlining the disc and cup automatically calculates vertical, horizontal, and area cup-to-disc ratios, plus disc/cup width, height, area, and remaining rim width (S/I/N/T)
- Results in pixels, disc-diameters (DD), and millimetres — mm estimated from an assumed 1.8 mm disc unless calibrated
- Live size readout while drawing, draggable shape adjustment, Shift snaps lines and ellipses, click a shape or table row to highlight it, Delete to remove it, Ctrl+Z to undo, Enter to finish, Esc to cancel
- Measurements table with per-item delete, Undo, Clear all, Copy CSV

## Image Tools

- Drag and drop 1–2 sample fundus photos, or use Import Photos
- Mouse-wheel zoom toward the pointer, drag to pan, Sync Zoom & Pan in Comparison mode
- Brightness / Contrast / Gamma sliders + Reset
- One-click Digital Red-Free (Green Channel), plus Cobalt, Invert, Emboss, and individual Red / Green / Blue channels
- 2.8x Magnifier Loupe

## Privacy & Local Storage

- Everything stays 100% local in the browser (IndexedDB). Nothing is uploaded.
- Only de-identified / synthetic demo data. Never upload real patient photos or real names to a public repo.
- Backup / Restore via JSON export/import in Settings.

## How to Run

Open `index.html` in any modern web browser. No installation, no server, no internet connection needed after the page loads.
