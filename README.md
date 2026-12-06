# DZE//VPP Workbench

**DayZ Placement Inspector · Converter · Terrain Workbench**

DZE//VPP Workbench is a browser-based toolkit for inspecting, converting, editing and visualizing DayZ Editor and VPP placement data.

It combines binary inspection, JSON parsing, placement editing, spatial visualization and terrain data inspection in a unified interface.

Built for DayZ server administrators, map builders and modders who need a practical way to understand and work with placement files without switching between multiple tools.

## Features

### File inspection
- Import supported DZE binary files.
- Inspect object classnames, positions, rotations, scales and metadata.
- Browse parsed objects and filter by classname.
- Inspect raw object data.
- Review parser diagnostics, warnings and file structure.

### Format conversion
- DZE binary to JSON.
- Compatible VPP binary to Building Set JSON V2.
- Import supported JSON placement formats.
- Inspect Expansion placement JSON.
- Export parsed placement data.

### Placement editing
- Select objects from the Explorer or spatial viewport.
- Edit classnames.
- Modify position coordinates (X, Y, Z).
- Modify rotation (Yaw, Pitch, Roll).
- Adjust object scale.
- Remove objects.
- Inspect the selected object's raw JSON data.

### Spatial viewport
- Interactive 2D placement visualization.
- Object markers and rotation vectors.
- Tactical grid.
- Map selection.
- Pan and zoom controls.
- Object selection and repositioning.
- Terrain data overlay.

### Terrain tools
- Load compatible XYZ / ASC terrain data.
- Inspect terrain samples.
- Visualize terrain information alongside placements.
- Access remote DayZ map assets through the integrated map catalogue.

## Supported formats

| Format | Support |
|---|---|
| DZE binary V1–V3 | Structured parser |
| DZE binary V4+ | Sample-derived parser |
| DZE binary V8 | Heuristic recovery mode when structured parsing fails |
| VPP Building Set JSON V2 | Supported |
| Custom VPP binary V3 | Supported by custom parser |
| VPP Legacy binary V1 | Not currently decoded |
| Expansion placement JSON | Supported |
| General placement JSON | Supported when recognized structure is present |
| XYZ / ASC terrain data | Terrain loading and inspection |

**Compatibility notes**

- DZE V4+ parsing uses a sample-derived layout and is not officially schema-verified.
- DZE V8 heuristic recovery is intended for inspection and does not enable lossless binary rebuilding.
- Custom VPP V3 is not the same format as the official VPP Legacy V1 serializer.
- JSON exports may omit format-specific metadata that does not map to the destination schema.
- Compatibility should be evaluated against real files from the corresponding tool versions.

## Getting started

1. Download `DZE_VPP_Terrain_Unified_UI_v2.html`.
2. Open the file in a modern Chromium-based browser.
3. Import a supported DZE, VPP or JSON placement file.
4. Browse objects in the Explorer.
5. Select an object to inspect or edit its properties.
6. Use the spatial viewport to visualize placements.
7. Load compatible terrain data when needed.
8. Export the desired output format.

No application installation or build process is required for the standalone HTML version.

**Note:** The remote map catalogue requires an internet connection. Local file inspection and the available editing features run through the browser interface.

## Interface

The workbench is organized into three main areas:

- **Explorer:** object browsing, search, filters and visualization layers.
- **Spatial Viewport:** map visualization, placement markers and terrain overlays.
- **Inspector:** object properties, editing controls and raw data.

## Technical details

- Standalone HTML application.
- JavaScript-based binary and JSON parsing.
- HTML Canvas-based spatial visualization.
- Responsive desktop and mobile interface.
- No backend server required for the standalone workflow.

## Limitations

This project is actively evolving. Not every binary format or serializer version has been independently verified.

In particular:

- VPP Legacy V1 binary decoding is not implemented.
- VPP custom V3 parsing must not be confused with official VPP serialization.
- V4+ DZE parsing is based on observed samples.
- Heuristically recovered DZE files cannot be treated as fully parsed or safely rebuilt.
- Terrain data availability depends on compatible source files.
- Remote map assets depend on external hosting and network availability.

Always keep backups of original placement files before editing or converting them.

## Project status

**Development build · UI v2**

The current release focuses on consolidating placement inspection, conversion and terrain visualization into one workbench.

Parser coverage, format validation and compatibility testing remain ongoing.

## License

Add your chosen license before distributing or accepting contributions. Do not assume third-party logos, map assets or external resources are covered by the project's license.

---

**DZE//VPP Workbench**  
*Inspect. Convert. Edit. Visualize.*
