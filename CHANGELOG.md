# Changelog

## Unreleased

### Added

- First standalone release under GPL-3.0-only, with English and Simplified Chinese documentation.
- A 57-second camera tour with manual camera control.
- A music-box arrangement of Satie’s _Gymnopédie No. 1_ in the Sound pass.
- Support for ANGLE D3D11, including fixes for its voxel masks and signed ray steps.
- GLSL ES 3.00 validation of all five passes in CI.

### Changed

- Updated the English and Chinese guides with WebGL captures, VOXPOOL map previews and direct editor links.
- Moved the indirect lighting bake to startup. The camera tour starts once the static atlases are ready.
- Specialized sunlight, reflected caustics, and indirect-light sampling for the poolroom geometry.
- Reduced cold shader compilation work with the existing three-buffer input layout.
