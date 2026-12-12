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
- The DZE/VPP parser and conversion pipeline were preserved.
- Restored the Nasdara map path from the existing `feature/nasdara-map-ui-refresh` implementation into the current DZE-2-VPP entry point.
- Added Nasdara to the live map selector and world-size registry (16,384 m). The primary terrain viewport now loads the dated DZHosts 8064 px source directly: `https://maps.dzhosts.com/20261020/nasdara_8064.png`, independently of the GitHub map catalogue. The secondary live scene map uses the same source constant.
- Added a dark neumorphic visual layer to the current DZE-2-VPP interface; this is a CSS-only presentation pass.

## Validation performed

- HTML was extracted and scanned for inline script blocks.
- Verified the committed HTML contains balanced style/script tags and the Nasdara selector, asset, world-size entry, and rendering branch.
- The update has not yet had a full browser regression pass with real DZE/VPP files and live remote map assets.
