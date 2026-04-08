# AI Georeferencer for QGIS

AI Georeferencer is a QGIS plugin for georeferencing engineering plan TIFFs and PDFs. It runs in two modes: a lightweight **Simple Mode** that places any image at the correct scale and position using only GDAL and the current QGIS viewport, and an **Advanced Mode** that adds OCR, OpenAI vision analysis, coordinate parsing, address-based seeding, and WMS matching.

The shipped configuration is centred on German planning documents and includes a built-in geopack for North Rhine-Westphalia (NRW). The geopack format is editable, so the plugin can be adapted to other regions.

## Operating Modes

### Simple Mode (default)

Simple Mode starts instantly with no external dependencies beyond GDAL. It is the default on first launch.

- No API key, Tesseract, or internet connection required.
- No AI processing.
- Renders the input PDF or TIFF, then writes a GeoTIFF centred on the current QGIS viewport at the scale you enter.
- The scale can be typed manually or left blank to auto-detect.
- Ideal for plans where the position and scale are already known.

### Advanced Mode

Advanced Mode loads the full AI pipeline on demand the first time you switch to it. A short loading progress is shown (typically a few seconds).

- OCR via Tesseract extracts text from the plan.
- OpenAI vision analysis infers scale, title-block fields, and location clues.
- Candidate generation builds map anchors from coordinates, addresses, parcel references, and prior reviewed results.
- Validation ranks and refines candidates against configured WMS map sources.
- Review and training tools record accepted results for future ranking improvements.

The mode toggle is at the top of the **Setup** tab. The selected mode is saved and restored between sessions.

## Architecture Overview

```mermaid
flowchart TD
    subgraph Simple Mode
        S1[Input TIFF / PDF] --> S2[Render to PNG]
        S2 --> S3[Canvas Centre + Scale]
        S3 --> S4[GDAL GeoTIFF Write]
    end

    subgraph Advanced Mode
        A1[Input TIFF / PDF] --> A2[Ingest + OCR + Vision]
        A2 --> A3[Hint Extraction]
        A3 --> A4[Candidate Generation]
        A4 --> A5[WMS Validation + Ranking]
        A5 --> A6[GDAL GeoTIFF Write]
    end

    S4 --> ADJ[Adjustment Tool]
    A6 --> ADJ

    ADJ --> OUT[Accepted GeoTIFF in QGIS]
    OUT --> REV[Review + Persistence]
    REV -. improves .-> A4
    REV -. improves .-> A5
```

### Advanced Mode pipeline stages

1. **Ingest** — renders PDFs or reads TIFF metadata into a working raster.
2. **Text extraction** — combines the PDF text layer with Tesseract OCR output.
3. **Vision analysis** — uses GPT-4o to infer scale, plan type, title-block fields, and location clues.
4. **Hint extraction** — converts raw text into structured signals: coordinates, addresses, road codes, parcel references.
5. **Candidate generation** — assembles geographic seeds from all signals plus prior reviewed cases.
6. **Validation and ranking** — evaluates candidates against WMS map services and selects the best placement.
7. **GeoTIFF output** — writes the georeferenced raster via GDAL and loads it into QGIS.

For engineering notes, module boundaries, and design tradeoffs, see [`ENGINEERING.md`](ENGINEERING.md).

## Requirements

### Always required

- QGIS 3.22 or newer (GDAL and NumPy come from QGIS — do not manage them separately)
- Python 3.9 or newer (shipped with QGIS 3.22+)

### Advanced Mode only

The Setup tab checks these and offers one-click pip installation for most:

- `Pillow`
- `pytesseract`
- `openai`
- `PyMuPDF` (PDF input support)
- `OpenCV` (optional, faster image matching)
- Tesseract OCR binary installed on the system
- `OPENAI_API_KEY` configured

> On Windows, the common Tesseract path is `C:\Program Files\Tesseract-OCR\tesseract.exe`. For German plans, install the `deu` language data during the Tesseract setup.

## Installation

1. Open QGIS.
2. Go to `Plugins > Manage and Install Plugins`.
3. Click `Install from ZIP`.
4. Select `AI_georef_plugin.zip`.
5. Enable `AI Georeferencer`.

## First-Time Setup

After enabling the plugin:

1. Open the **Auto Georeferencer** button from the QGIS toolbar or menu.
2. The plugin opens in **Simple Mode** — no further setup is needed to use it.
3. To use Advanced Mode, switch to the **Setup** tab and:
   - Install any missing Python packages.
   - Install and configure Tesseract OCR.
   - Enter and save your `OPENAI_API_KEY`.
   - Select the radio button **Advanced Mode (AI + OCR + WMS)**.

## How To Use

### Simple Mode workflow

1. Open **Auto Georeferencer** (starts in Simple Mode by default).
2. In the **Run** tab, browse to your input TIFF or PDF.
3. Choose an output folder.
4. Enter the plan scale (e.g. `500` for 1:500) or leave blank to auto-detect.
5. Confirm the projection (defaults to the current QGIS project CRS).
6. Pan the QGIS canvas to the approximate location where the plan should be placed.
7. Click **Run**.
8. The georeferenced TIFF is written and loaded into QGIS, centred on the current viewport.
9. Use the **Adjustment** tab to fine-tune position, rotation, and scale.

### Advanced Mode workflow

1. Switch to Advanced Mode from the **Setup** tab.
2. Fill in the input file, output folder, scale, project address, and projection.
3. Click **Run** and watch the live log and progress bar.
4. The pipeline runs OCR, vision analysis, candidate generation, and WMS validation.
5. The best result is loaded into QGIS and the **Adjustment** tab opens automatically.
6. Refine placement if needed and click **✓ Accept** in the Adjustment tab footer.

### Input types

- TIFF and TIF are supported directly.
- PDF is supported when `PyMuPDF` is installed. The plugin renders the PDF to a raster and supplements it with OCR.

## Adjustment Tab

The Adjustment tab opens automatically after a run. It contains:

- A scrollable panel with numeric inputs for Center E/N, Rotation, Uniform Scale, Scale X/Y, and opacity/display controls.
- A **North Arrow** collapsible section — click TAIL then HEAD on the plan thumbnail to measure a bearing and apply it to the rotation field.
- A **GCP Correction** collapsible section — pick ground control points directly on the canvas to correct position, rotation, or distortion.

Fixed at the bottom of the Adjustment tab (always visible, never scrolls away):

| Button | Action |
|--------|--------|
| **↺ Reset** | Restore original placement from the last run |
| **✕ Cancel** | Close the adjustment tool without saving |
| **✓ Accept** | Write the corrected geotransform back to the GeoTIFF |

Both the North Arrow and GCP Correction sections are collapsed by default and expand on click.

## Projection and Geopacks

The plugin ships with a built-in NRW geopack:

- `EPSG:25832 — Germany/NRW (ETRS89 / UTM Zone 32N)`
- NRW DOP orthophotos
- NRW DTK topographic WMS
- NRW ALKIS cadastral/vector WMS
- NRW parcel API

Use the **Geopacks...** button to install additional `.geopack.json` files for other regions. No Python import is needed — geopacks are plain JSON files.

## ML Training Tools (Advanced Mode only)

The **Setup** tab contains an **ML Training Tools** section. These tools are only active in Advanced Mode:

1. Run multiple plans and accept or adjust the results.
2. Click **Export Dataset** to write `training_dataset.jsonl`, `candidate_labels.jsonl`, and `transform_labels.jsonl` from your reviewed cases.
3. Click **Retrain Ranker** to train a new `candidate_ranker_model.json` from the exported data (requires at least 5 reviewed cases).

Retraining improves candidate ranking for similar plans from the same region or organisation.

## Output Files

Default output location:

```
%USERPROFILE%\AutoGeoref\output
```

Typical outputs:

| File | Purpose |
|------|---------|
| `*_georef.tif` | Final georeferenced raster (main deliverable) |
| `run.log` | Full run log |
| `last_result.json` | Metadata for the most recent result |
| `project_address.json` | Persisted project address seed |
| `manual_seed.json` | Manually placed seed for future runs |
| `map_sources.json` | Custom map source configuration |
| `training_dataset.jsonl` | Exported training data (Advanced Mode) |
| `candidate_ranker_model.json` | Trained ranking model (Advanced Mode) |
| `_work/` | Intermediate working files |

## Known Scope and Limitations

- Simple Mode places the image at the current QGIS viewport centre — pan to the correct location before running.
- Advanced Mode requires a valid OpenAI API key and network access for vision calls.
- The shipped configuration is strongest in Germany, especially NRW. Other regions require a matching geopack.
- OCR quality depends on scan quality and Tesseract language data.
- WMS refinement depends on reachable external map services.
- The plugin is primarily Windows-oriented, though path handling includes Linux fallbacks.

## Uninstall

1. In QGIS, open `Plugins > Manage and Install Plugins` and remove `AI Georeferencer`.
2. Optionally use the **Cleanup & Uninstall** section in the Setup tab to remove installed Python packages, the saved API key, work files, and generated data.

## Repository Contents

- [`AI_georef_plugin/`](AI_georef_plugin/) — plugin source
- [`ENGINEERING.md`](ENGINEERING.md) — architecture and design notes
- [`LICENSE`](LICENSE)
