# Source notes

## Imported base

- Source archive: `DZE_VPP_Terrain_Unified_UI_v2.zip`
- Main HTML entry: `DZE_VPP_Terrain_Unified_UI_v2.html`
- Original archive README: describes a focused UI and map-rendering pass, including improved map brightness, terrain overlay behaviour, and initial terrain centering.
- Archive payload: one standalone HTML document plus its README.

## Packaging changes

- Renamed the entry point to `DZE-2-VPP.html`.
- Updated document title, favicon, and visible workbench identity to DZE-2-VPP.
- Added repository documentation and retained the original archive as a release artifact.
- No parser or conversion algorithm was intentionally rewritten as part of this packaging pass.

## Validation performed

- HTML was extracted and scanned for inline script blocks.
- JavaScript script content was checked with `node --check` where the local runtime was available.
- This does not replace end-to-end tests using real placement archives from each supported tool/version.
