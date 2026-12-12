# DZE-2-VPP

**Unified DayZ placement and terrain workbench** for inspecting, converting, repairing, and visualizing DZE, VPP, and JSON placement data.

<p align="center">
  <img src="assets/DZE-2-VPP.svg" width="256" alt="DZE-2-VPP"/>
</p>

## What it is

DZE-2-VPP is a browser-based, single-file workbench. The main application is distributed as `DZE-2-VPP.html`; it runs locally in a Chromium-based browser and does not require a build step.

## Included capabilities

- Import and inspect DZE, VPP, and JSON placement files.
- Explore objects, classnames, transforms, parameters, and deletions.
- Convert DZE/VPP placement data to JSON and export VPP JSON V2.
- Preview and apply supported DZE repair operations, with repaired `.dze` export.
- Inspect scenes through class and object diagnostics, reports, CSV/JSON export, and a 2D scene map.
- Load terrain sample files (`.xyz` / `.asc`) and inspect terrain data.
- Use the live terrain/map asset workflow when network access is available, including Nasdara (16,384 m world size).
- Drag and drop supported placement and terrain files into the workbench.

## Quick start

1. Download or clone this repository.
2. Open `DZE-2-VPP.html` in a modern Chromium-based browser (Chrome, Edge, Opera).
3. Import one or more `.dze`, `.vpp`, or `.json` placement files, or drag them into the app.
4. Use **LOAD XYZ** to inspect compatible terrain samples.
5. Export converted or repaired data from the relevant workbench view.

No server or package installation is required for the local file workflow. Live map catalogue/terrain asset retrieval requires an internet connection. Nasdara uses the dated DZHosts 8064 px terrain image (`https://maps.dzhosts.com/20261020/nasdara_8064.png`) and loads independently of the GitHub map catalogue.

## Repository layout

```text
DZE-2-VPP/
├── DZE-2-VPP.html             # Standalone application
├── assets/
│   └── DZE-2-VPP.svg           # Application icon and favicon
├── docs/
│   └── SOURCE-NOTES.md        # Provenance and validation notes
├── .gitattributes
├── LICENSE-NOTICE.md
└── README.md
```

## Compatibility and limitations

- The application is a client-side HTML tool. It does not upload source placement files to a server as part of the normal local workflow.
- Terrain/map assets fetched from remote repositories require network access and may be subject to upstream availability or changes.
- Parsing and repair behaviour is limited to the formats and structures implemented in the application. A successful import should not be treated as proof that every proprietary or malformed file variant is fully understood.
- Always keep an untouched copy of source files before applying repairs or converting data.

## Validation

The submitted HTML was retained as the functional base. The repository update was checked for the expected Nasdara integration points and balanced inline style/script tags. A full browser regression test with real DZE/VPP files and live remote map assets is still pending.

## Credits and provenance

The application implementation is based on the user-supplied `DZE_VPP_Terrain_Unified_UI_v2.zip`. The repository identity icon is based on the user-supplied `outDir_AppIcon.svg`. Existing parser, conversion, repair, map and terrain code was preserved rather than rewritten during repository packaging.

## License

See [`LICENSE-NOTICE.md`](LICENSE-NOTICE.md). No third-party licensing terms are asserted on behalf of upstream projects or contributors.
