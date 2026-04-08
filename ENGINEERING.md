# Engineering Overview

This document describes the runtime structure, module responsibilities, and main design tradeoffs of AI Georeferencer. It complements the user-facing guidance in `README.md`.

## Two operating modes

The plugin exposes two distinct execution paths selected by a radio button at the top of the Setup tab.

### Simple Mode

Simple Mode is the default on first launch. It has no dependency on `auto_georeference.py` or `georef_core` and requires only GDAL, PyMuPDF (optional for PDF), and the QGIS canvas API.

Execution path:

1. If input is PDF, render page 0 to a PNG using `fitz.Pixmap` (PyMuPDF). PNG is used as the intermediate format because PyMuPDF's `save()` does not support TIFF output.
2. Open the rendered PNG with GDAL to read pixel dimensions and DPI.
3. Read the canvas centre from `iface.mapCanvas()` and transform it to the output CRS via `QgsCoordinateTransform`.
4. Compute metres-per-pixel: `mpp = scale_denominator × 0.0254 / dpi`.
5. Build a 6-element GDAL geotransform: `origin_e = centre_e − mpp × (W / 2)`.
6. Write the output GeoTIFF via `gdal.GetDriverByName("GTiff").CreateCopy()`.
7. Load the result into QGIS as a raster layer.

Simple Mode runs in a `_SimpleWorker` background thread that captures `print()` output to `run.log` so the log poll timer can display it in the UI.

### Advanced Mode

Advanced Mode loads `auto_georeference` and `georef_core` lazily — only when the user switches to Advanced Mode for the first time in a session. A three-step loading progress is shown in the UI during import.

In Advanced Mode, `dialog._run()` dispatches to `ag.run_georef()` using the existing `_Worker` background thread, identical to the pre-Simple-Mode behaviour.

## Module layout

```
AI_georef_plugin/
├── plugin.py               QGIS plugin entry point
├── dialog.py               Main QDialog — UI, mode switching, run dispatch, adjustment tool host
├── adjustment_tool.py      QgsMapTool for interactive placement refinement
├── auto_georeference.py    Advanced Mode orchestration and run_georef() entry point
└── georef_core/            Reusable pipeline modules (Advanced Mode only)
    ├── pipeline.py         End-to-end modular pipeline assembly
    ├── ingest.py           Source preparation (PDF render, TIFF metadata)
    ├── extract_text.py     PDF text layer + OCR merge
    ├── extract_vision.py   OpenAI vision analysis
    ├── text_parsing.py     Scale extraction, coordinate parsing, OCR normalization
    ├── location_hints.py   Structured hint extraction (addresses, parcels, road codes)
    ├── candidate_generation.py  Geographic seed assembly and scoring
    ├── ranker.py           Candidate re-ranking (learned model or heuristic)
    ├── ranker_training.py  Model training from reviewed examples
    ├── library.py          Verified placement library for seed reuse
    ├── review.py           Review state management
    ├── persistence.py      Case bundle read/write
    └── map_sources.py      WMS / map source configuration
```

## dialog.py structure

`dialog.py` contains the full UI and is the central coordinator for both modes.

### Startup

`_startup_init()` runs on a short timer after the dialog opens. It is intentionally lightweight:

- Sets the output directory from `QSettings`.
- Populates the CRS combo by reading `*.geopack.json` files directly with `json.load()` — no `georef_core` import needed.
- Checks for an existing result in the output folder.

The heavy AI pipeline import is deferred to `_load_advanced_modules()`, which is called only when the user selects Advanced Mode.

### Mode switching

`_on_mode_changed(btn)` handles the radio button toggle:

- Switching to Simple Mode saves the preference and updates the info label. No imports.
- Switching to Advanced Mode calls `_load_advanced_modules()`, which shows a 1/3 → 2/3 → 3/3 progress display with `QApplication.processEvents()` between steps.

The selected mode is persisted in `QSettings` under `run/simple_mode`.

### Run dispatch

`_run()` checks `self._radio_simple.isChecked()`:

- **Simple Mode** — calls `_SimpleWorker(self._run_simple_mode_inline)`. The worker runs the callable in a `QThread`, captures stdout to `run.log`, emits `finished` when done.
- **Advanced Mode** — calls `_Worker(ag.run_georef, ...)`. Identical thread pattern used before Simple Mode was added.

### Training and review guards

All methods that touch `georef_core` persistence, training, or review are guarded at entry:

```python
if self._radio_simple.isChecked():
    return
```

This applies to `_save_review`, `_log_library_accuracy`, `_export_training_dataset`, and `_retrain_ranker`. In Simple Mode none of these produce dialogs or errors.

## adjustment_tool.py structure

`adjustment_tool.py` contains two main classes plus helpers.

### _CollapsibleSection

A `QWidget` with a flat checkable `QPushButton` header showing ▶ (collapsed) or ▼ (expanded) and a title. Clicking the header toggles the visibility of a content `QWidget`. Used for the North Arrow and GCP Correction sections in `_AdjustmentPanel`.

### _AdjustmentPanel layout (top to bottom)

The panel is embedded in the scrollable area of the Adjustment tab. The action buttons (Reset / Cancel / Accept) are **not** in the panel — they live in a fixed footer below the scroll area in `dialog.py` so they are always visible.

Panel layout order:

1. **Display row** (compact, single line) — Opacity slider + percentage label | Fast / Full TIFF radio buttons.
2. **Delta label** (single line) — `ΔE: +0.0 m   ΔN: +0.0 m   Δrot: +0.000°   Rot: +0.000°`. Updated by `update_delta()` on every pose change.
3. **Mode hint** — short grey text describing canvas interactions.
4. **Position & Rotation** `QGroupBox` — Center E/N spinboxes, Rotation spinbox, Uniform Scale spinbox, Scale X/Y spinboxes.
5. **North Arrow** `_CollapsibleSection` (collapsed by default) — thumbnail picker + measured angle label + Apply to Rotation button.
6. **GCP Correction** `_CollapsibleSection` (collapsed by default) — GCP table, pick/stop/remove/clear buttons, warp combo, Apply GCP Correction button.

### Adjustment tab footer (dialog.py)

The Adjustment tab layout in `dialog.py` is structured as:

```
adjust_layout (QVBoxLayout on _tab_adjust)
├── _adjust_scroll  ← scrollable, contains _AdjustmentPanel
├── separator line
└── adj_footer_row  ← fixed, never scrolls
    [↺ Reset]  [✕ Cancel]  ——stretch——  [✓ Accept]
```

The footer buttons are disabled when no adjustment session is active and re-enabled (with fresh signal connections) each time `_show_adjustment_tab()` is called. They proxy to `panel.btn_reset.click`, `panel.btn_cancel.click`, and `panel.btn_accept.click`.

### Run tab footer (dialog.py)

Similarly, the Run tab places its action buttons in a fixed non-scrolling footer below the log area:

```
run_outer_layout (QVBoxLayout on _tab_run)
├── _run_scroll  ← scrollable, contains setup form + log
├── separator line
└── row_btn  ← fixed, never scrolls
    [▶ Run]  [⏹ Stop]  [Clear Log]  ——stretch——  [Open Output Folder]  [Close]
```

## Advanced Mode pipeline

```mermaid
flowchart TD
    A[Input Plan<br/>TIFF or PDF] --> B[Ingest]
    B --> C[Text Extraction<br/>PDF text + OCR]
    B --> D[Vision Analysis<br/>title block, scale, plan type, location clues]

    C --> E[Structured Hint Extraction]
    D --> E

    E --> F[Candidate Generation]
    F --> F1[Coordinates]
    F --> F2[Addresses / Geocoding]
    F --> F3[Parcels / Road refs]
    F --> F4[Prior reviewed cases]
    F --> F5[Heuristic fallbacks]

    F1 --> G[Validation and Ranking]
    F2 --> G
    F3 --> G
    F4 --> G
    F5 --> G

    G --> H[Georeferencing Engine<br/>GDAL transform]
    H --> I[GeoTIFF Output]

    I --> J[Adjustment Tool]
    J --> K[Accept / Adjust]
    K --> L[Persistence / Review Library]
    L -. improves .-> F
    L -. improves .-> G
```

The QGIS plugin invokes the pipeline through `auto_georeference.run_georef()`. The modular pipeline implementation is in `georef_core/pipeline.py`.

## Key design decisions

### Simple Mode uses PNG as intermediate format

PyMuPDF's `fitz.Pixmap.save()` supports PNG, JPEG, and PSD but not TIFF. The intermediate render is therefore saved as PNG, which GDAL reads without issue for the subsequent `CreateCopy()` call. Attempting to save a `.tif` from fitz raises a runtime error.

### Lazy import of advanced modules

All `georef_core` and `auto_georeference` imports are deferred to `_load_advanced_modules()`. This keeps startup fast for Simple Mode users and avoids the `OPENAI_API_KEY` warning that the old code emitted at import time.

The CRS combo is populated by reading `*.geopack.json` files directly with `json.load()` so that Simple Mode can offer the full CRS list without touching `georef_core`.

### Training and review only in Advanced Mode

Simple Mode does not produce case bundles, so all persistence, review, and training code is gated by `self._radio_simple.isChecked()` returning `False`. This avoids confusing error dialogs about missing `georef_core` modules when the user never intended to use the AI pipeline.

### Hybrid AI and deterministic GIS

The Advanced Mode pipeline uses AI (GPT-4o vision) for tasks that are difficult to solve with fixed parsing — especially title-block interpretation and ambiguous visual context. Geospatial transforms, reprojection, candidate evaluation, and final raster output are deterministic GDAL operations. This makes the output inspectable and debuggable even when the AI step infers an unexpected result.

### Multiple weak signals

Plans do not always contain clean coordinate grids. The candidate generation stage keeps several hypotheses from coordinates, addresses, parcel references, and prior reviewed cases alive until WMS validation can distinguish them. This improves coverage across input types at the cost of more complex ranking logic.

### Regional configuration through geopacks

CRS bounds, WMS sources, and lookup data are stored in `.geopack.json` files rather than hard-coded. This keeps regional behaviour configurable without code changes. The shipped experience is strongest in NRW; other regions need a matching geopack.

## Threading model

Both Simple and Advanced Mode run their georeferencing work in a `QThread`-based worker to keep the QGIS UI responsive.

- `_SimpleWorker` — generic: takes a callable, runs it in a thread, captures `print()` to `run.log`, emits `finished(success, message)`.
- `_Worker` — Advanced Mode specific: wraps `ag.run_georef()`, handles the existing signal protocol used by the original pipeline.

Both workers connect to the same `_on_finished()` slot in the dialog, which re-enables the Run button, fires the post-run adjustment launch, and calls `_set_review_buttons_enabled()` (a no-op stub in the current build).

## Test coverage

Lightweight unit tests live in `tests/test_text_parsing.py` and cover the pure parsing logic in `georef_core`:

- Scale extraction from noisy text
- OCR and PDF text merging
- Coordinate parsing
- Site and office address separation
- Road code extraction and normalization

These do not replace end-to-end validation inside QGIS but provide regression coverage for the parsing and hint-extraction modules.
