# Contributing

[Report a bug](https://github.com/HK-SHAO/VOXPOOL/issues/new?template=bug_report.yml) with the revision, browser, GPU, graphics backend, viewport size and camera position or tour time.

## Validation

With [Node.js](https://nodejs.org/) and [glslang](https://github.com/KhronosGroup/glslang) installed, run the same checks as [CI](.github/workflows/validate.yml).

```sh
node tools/validate-shaders.mjs
node tools/pack-sound.mjs --check
```

The validator links all five passes as GLSL ES 3.00. If glslang is outside your PATH, pass its executable path as the first argument.

1. [Import the tabs](README.md#run-in-shadertoy) and reset playback. Check the loading fade, camera takeover and tour restart.
2. Inspect the pool from above and below the waterline. Compare captures at the same camera position, time, resolution and filter mode.
3. For ray traversal or packing changes, test an odd viewport size and both buffer filters. Include ANGLE D3D11 when available.
4. For [music changes](music/README.md), regenerate the tables and listen across the loop point.

## Pull requests

Keep each pull request focused. Include test results and matched captures for visual changes. Report cold compile time separately from steady frame time. Contributions follow the [repository license](LICENSE). Add third-party notices to [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Releases

After CI passes and a fresh Shadertoy import works, move the [Unreleased entries](CHANGELOG.md#unreleased) under the new version and tag the release.
