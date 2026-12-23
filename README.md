<p align="center">
  <a href="https://shao.fun/voxpool">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/images/voxpool-dark.svg">
      <img src="docs/images/voxpool.svg" width="180" alt="VOXPOOL">
    </picture>
  </a>
</p>

<h1 align="center">Poolrooms for Shadertoy</h1>

<p align="center">
  <strong><a href="https://www.shadertoy.com/view/7fjcW3">Shadertoy ↗</a></strong>
  · <a href="#run-in-shadertoy">Import GLSL</a>
  · <a href="#build-in-voxpool">Build in VOXPOOL</a>
  · <a href="README.zh-CN.md">简体中文</a>
</p>

[![Sunlight falls between white columns and ripples across the tiled pool in Shadertoy](docs/images/colonnade.webp)](https://www.shadertoy.com/view/7fjcW3)

This WebGL 2 port brings VOXPOOL’s Poolrooms map to Shadertoy. Follow the camera past the stained glass, through a submerged passage and into the sunlit colonnade. Turn on sound to hear Erik Satie’s *Gymnopédie No. 1* on a music box.

## Controls

Once the lighting is ready, the camera follows a 57-second loop. Click, move or look around to take over. Press `R` to restart the tour.

| Action | Input |
| --- | --- |
| Move | `WASD` or arrow keys |
| Look | Drag with the left mouse button or use `IJKL` |
| Sprint | Hold `Shift` |
| Crouch or dive | Hold `Q`, `C` or `Ctrl` |
| Jump | Hold `Space` or `E` to charge, then release |
| Swim up | Hold `Space` or `E`, then move toward the edge to climb out |

<p align="center">
  <img src="docs/images/stained-glass.webp" width="49%" alt="Stained glass casts bands of color across the shallow pool">
  <img src="docs/images/underwater.webp" width="49%" alt="A blue mosaic tunnel opens into a sunlit underwater passage">
</p>

## Build in VOXPOOL

**[Open the web editor ↗](https://voxpool.shao.fun/)** · [Bilibili Toy (alternative)](https://www.bilibili.com/toy/voxpool/index.html)

In a browser with WebGPU support, choose **Enter World → New World → Creative**. Pick one of 12 built-in maps. Build a diving platform in the Poolrooms or take a flashlight into the lower halls of the Backrooms.

The web editor saves locally. Export a `.vpool` file to continue on another device.

<p align="center">
  <a href="https://shao.fun/voxpool/#maps">
    <img src="docs/images/maps/oculus.webp" width="23%" alt="Oculus">
    <img src="docs/images/maps/sunbreak.webp" width="23%" alt="Sunbreak">
    <img src="docs/images/maps/cascade.webp" width="23%" alt="Hanging Tide">
    <img src="docs/images/maps/abyss.webp" width="23%" alt="Abyss">
    <img src="docs/images/maps/ember.webp" width="23%" alt="Ember Court">
    <img src="docs/images/maps/aeropolis.webp" width="23%" alt="Aeropolis">
    <img src="docs/images/maps/hearth.webp" width="23%" alt="Christmas by the Fire">
    <img src="docs/images/maps/snowbell.webp" width="23%" alt="Christmas Meadow">
    <img src="docs/images/maps/bonbon.webp" width="23%" alt="Sugar Plum Pavilion">
    <img src="docs/images/maps/pool.webp" width="23%" alt="Poolrooms">
    <img src="docs/images/maps/cornell.webp" width="23%" alt="Cornell Box">
    <img src="docs/images/maps/backrooms.webp" width="23%" alt="Backrooms">
  </a>
</p>

[Build a diving platform](https://shao.fun/blog/voxpool/) · [How the lighting works](https://shao.fun/voxpool/whitepaper/) (both in Chinese)

## Run in Shadertoy

1. Create a [new shader](https://www.shadertoy.com/new). Add [Common](common.glsl) and Buffers A, B and C. For music, add [Sound](sound.glsl).
2. Paste each file into its tab. Assign inputs from left to right, starting at **iChannel0**.
3. Disable **VFlip**. Use **Nearest / Clamp** for Keyboard and **Linear / Clamp** for buffers. Compile and reset playback.

| Tab | Inputs in channel order |
| --- | --- |
| [Buffer A](buffer-a.glsl) | Buffer A, Keyboard, Buffer C, Buffer B |
| [Buffer B](buffer-b.glsl) | Buffer A, Buffer B |
| [Buffer C](buffer-c.glsl) | Buffer A, Buffer B, Buffer C |
| [Image](image.glsl) | Buffer C, Buffer B |

Common and Sound take no inputs. Keep all tabs on the same revision. Reset playback after updating them.

### Compatibility

The feedback buffers require WebGL 2 and `EXT_color_buffer_float`. If `OES_texture_float_linear` is unavailable, set all buffer inputs to **Nearest / Clamp** for shader-side interpolation.

Start at 640 × 360 on devices with limited GPU memory. If only the sky appears, enlarge the viewport so the voxel atlas fits.

[Rendering notes](docs/rendering.md) · [Contributing](CONTRIBUTING.md) · [Music score](music/README.md)

## License

[GPL-3.0-only](LICENSE). FastAtmosphere and GT7 tone mapping retain their MIT notices. The VOXPOOL map previews are CC BY-SA 4.0. See [credits and licenses](THIRD_PARTY_NOTICES.md).
