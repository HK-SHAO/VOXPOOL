# Rendering Poolrooms

The Shadertoy port renders one fixed voxel scene in WebGL 2. The camera travels from the [entrance](images/corridor.webp) past [stained glass](images/stained-glass.webp), through the [underwater passage](images/underwater.webp) and the [colonnade](images/colonnade.webp) to the [deep pool](images/pool.webp).

## Passes

[Channel setup](../README.md#run-in-shadertoy) · [Shared GLSL](../common.glsl)

| Pass | Work |
| --- | --- |
| [Buffer A](../buffer-a.glsl) | Builds voxel, lighting and material atlases. Updates keyboard state, waves, photon data and exposure samples. |
| [Buffer B](../buffer-b.glsl) | Builds the cloud atlas, advances the camera, gathers caustics and reduces exposure samples. |
| [Buffer C](../buffer-c.glsl) | Traces rays and reprojects radiance and soft shadows. |
| [Image](../image.glsl) | Reconstructs underwater views, adds a water film on surfacing and applies exposure, white balance, GT7 tone mapping and sRGB encoding. |
| [Sound](../sound.glsl) | Synthesizes a [90-second stereo loop](../music/README.md) independently of the camera. |

## Startup

The sun stays fixed at an altitude of 24.8°. Buffer A packs solid and water occupancy into voxel columns, indexes 5,050 exposed faces and computes ambient occlusion. It samples direct light once. For interior faces, the diffuse solver runs 192 iterations with 32 rays per face per iteration. Rays account for absorption through stained glass.

The camera waits at the entrance while the light atlas, material mipmaps and cloud atlas fill. After four warm-up frames, the loading overlay fades. Both feedback copies retain the baked data. Resizing the viewport restarts the bake.

## Water and history

At the first water or glass boundary, a ray splits into reflected and transmitted paths. At later water boundaries, it follows transmission or total internal reflection. In the colonnade, reflected caustic rays test the repeating columns, lowered ceiling and end wall analytically. Other surfaces and ambiguous hits use voxel traversal.

Buffer C stores linear radiance in RGB and surface and shadow history in alpha. Reprojection rejects mismatched history when the camera crosses the waterline. At 1.5 million pixels and above, underwater views use checkerboard sampling. Image reconstructs the missing pixels.

## Memory and timing

Each of the three feedback buffers holds two RGBA32F textures. At 96 bytes per pixel, they use about 190 MiB at 1920 × 1080 and 759 MiB at 3840 × 2160, before browser and display overhead.

These Chromium WebGL 2 measurements cover steady GPU time across matched views after loading. They exclude presentation, shader compilation and the startup bake.

| GPU | ANGLE backend | Resolution | GPU time per frame |
| --- | --- | --- | --- |
| Intel Iris Xe | D3D11 | 1180 × 664 | 28.02–31.01 ms |
| NVIDIA RTX 4070 Laptop | Vulkan | 1920 × 1080 | 4.56–9.33 ms |

On the Iris Xe, compiling and linking the shaders in parallel took about 49 seconds on a cold start. At 60 Hz, the tour began about four seconds after the first rendered frame.

## Portability

- Column masks use shifts and complements to avoid sign extension in [HLSL literals](https://github.com/microsoft/hlsl-specs/blob/main/proposals/0017-conforming-literals.md).
- Ray traversal constructs signed steps explicitly to avoid ambiguous [HLSL sign overloads](https://learn.microsoft.com/en-us/windows/win32/direct3dhlsl/dx-graphics-hlsl-sign).
- The window-photon pass addresses its two receiver planes directly to avoid dynamic indexing of a structure array on D3D11.
- If float textures lack linear filtering, the shader interpolates four texel fetches. Test both sampling modes when changing atlas coordinates.
