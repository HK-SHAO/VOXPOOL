<p align="center">
  <a href="https://voxpool.shao.fun/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/images/voxpool-dark.svg">
      <img src="docs/images/voxpool.svg" width="180" alt="体素池核 VOXPOOL">
    </picture>
  </a>
</p>

<h1 align="center">Shadertoy 泳池</h1>

<p align="center">
  <strong><a href="https://www.shadertoy.com/view/7fjcW3">Shadertoy ↗</a></strong>
  · <a href="#导入-shadertoy">导入源码</a>
  · <a href="#用体素池核创作">开始创作</a>
  · <a href="README.md">English</a>
</p>

[![Shadertoy 实景，阳光穿过白瓷柱廊，水纹映在池底](docs/images/colonnade.webp)](https://www.shadertoy.com/view/7fjcW3)

这是体素池核「泳池」地图的 WebGL 2 移植版。跟着镜头游过彩窗下的浅池，潜入水下通道，再从白瓷柱廊间浮出水面。打开声音，可以听到音乐盒演奏萨蒂的《吉诺佩蒂第一号》。

## 操作

光照计算完成后，镜头开始自动游览，每圈约 57 秒。点击画面、移动或转向即可接管镜头。按 `R` 重新游览。

| 操作 | 按键 |
| --- | --- |
| 移动 | `WASD` 或方向键 |
| 转向 | 按住鼠标左键拖动，或用 `IJKL` |
| 加速 | 按住 `Shift` |
| 下蹲或下潜 | 按住 `Q`、`C` 或 `Ctrl` |
| 跳跃 | 按住空格或 `E` 蓄力，松开起跳 |
| 上浮 | 按住空格或 `E`，靠近池沿后向前游即可上岸 |

<p align="center">
  <img src="docs/images/stained-glass.webp" width="49%" alt="阳光穿过彩窗，在浅池里投下彩色光带">
  <img src="docs/images/underwater.webp" width="49%" alt="蓝色马赛克隧道尽头，水纹照亮了水下通道">
</p>

## 用体素池核创作

**[打开网页版 ↗](https://voxpool.shao.fun/)** · [B 站 Toy 版（备选）](https://www.bilibili.com/toy/voxpool/index.html)

在支持 WebGPU 的浏览器里，依次选「进入世界」「新建世界」。切到「创造」模式，从 12 张内置地图中选一张。可以在泳池里搭跳台，或到后室用手电筒照亮下层走廊。

网页版会在本地自动保存。换设备前，导出 `.vpool` 文件，在新设备上导入即可。

<p align="center">
  <a href="https://shao.fun/voxpool/#maps">
    <img src="docs/images/maps/oculus.webp" width="23%" alt="天光水院">
    <img src="docs/images/maps/sunbreak.webp" width="23%" alt="日隙">
    <img src="docs/images/maps/cascade.webp" width="23%" alt="悬潮">
    <img src="docs/images/maps/abyss.webp" width="23%" alt="湛渊">
    <img src="docs/images/maps/ember.webp" width="23%" alt="赤陶庭院">
    <img src="docs/images/maps/aeropolis.webp" width="23%" alt="天空水城">
    <img src="docs/images/maps/hearth.webp" width="23%" alt="圣诞炉边">
    <img src="docs/images/maps/snowbell.webp" width="23%" alt="圣诞草甸">
    <img src="docs/images/maps/bonbon.webp" width="23%" alt="糖梅舞池">
    <img src="docs/images/maps/pool.webp" width="23%" alt="泳池">
    <img src="docs/images/maps/cornell.webp" width="23%" alt="康奈尔盒">
    <img src="docs/images/maps/backrooms.webp" width="23%" alt="后室">
  </a>
</p>

[搭一座跳台](https://shao.fun/blog/voxpool/) · [泳池里的光](https://shao.fun/voxpool/whitepaper/)

## 导入 Shadertoy

1. 在 Shadertoy [新建着色器](https://www.shadertoy.com/new)，添加 [Common](common.glsl) 和 Buffer A、B、C。需要配乐时，再添加 [Sound](sound.glsl)。
2. 将每个文件的内容粘贴到对应页签。从 **iChannel0** 开始，按下表顺序设置输入。
3. 关闭所有输入的 **VFlip**。Keyboard 选 **Nearest / Clamp**，各缓冲区选 **Linear / Clamp**。编译后重置播放。

| 页签 | 输入顺序 |
| --- | --- |
| [Buffer A](buffer-a.glsl) | Buffer A、Keyboard、Buffer C、Buffer B |
| [Buffer B](buffer-b.glsl) | Buffer A、Buffer B |
| [Buffer C](buffer-c.glsl) | Buffer A、Buffer B、Buffer C |
| [Image](image.glsl) | Buffer C、Buffer B |

Common 和 Sound 无需输入。更新时请使用同一版本的全部页签，然后重置播放。

### 兼容性

反馈缓冲区需要 WebGL 2 和 `EXT_color_buffer_float`。如果浏览器不支持 `OES_texture_float_linear`，把各缓冲区输入改为 **Nearest / Clamp**，着色器会自行插值。

显存有限时，可以先用 640 × 360 的视口。如果画面中只有天空，请放大视口以容纳体素图集。

[渲染说明](docs/rendering.md) · [贡献指南](CONTRIBUTING.md) · [配乐与乐谱](music/README.md)

## 许可

本仓库采用 [GPL-3.0-only](LICENSE)。FastAtmosphere 和 GT7 色调映射保留 MIT 许可。体素池核的地图预览图采用 CC BY-SA 4.0。详见[署名与许可](THIRD_PARTY_NOTICES.md)。
