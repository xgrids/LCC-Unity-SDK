# LCC Unity SDK

[English](#) | [中文](./README_zh.md)

[![Discord](https://img.shields.io/badge/Discord-Join%20Community-5865F2?logo=discord&logoColor=white)](https://discord.gg/b99H8wjRaH)
[![Forum](https://img.shields.io/badge/Forum-Developer%20Community-orange)](https://developer.xgrids.com/#/forum)
[![Website](https://img.shields.io/badge/Website-xgrids.com-blue)](https://xgrids.com/)


**[Download](https://www.xgrids.com/intl/support/download/lcc-for-unity?version=6.x)** ·  **[Docs](https://docs.xgrids.com/en-us/07-plugin-sdk/02-unity/latest/01-introduction.html)** · **[FAQ](https://docs.xgrids.com/en-us/07-plugin-sdk/02-unity/latest/98-faq.html)** · **[Changelog](https://docs.xgrids.com/en-us/07-plugin-sdk/02-unity/latest/500-changelog/95-v2-3-0.html)**

## What is this?


LCC Unity SDK is an industrial-grade development kit for 3D Gaussian Splatting (3DGS) officially provided by XGRIDS (Shenzhen Qiyu Innovation Technology). It supports high-performance rendering of object-level to city-level 3DGS data scenes, supports data formats such as LCC2, PLY, SPLAT, SPZ, SOG and KSPLAT, can be deployed to Windows, Ubuntu, macOS, iOS, Android, VR (Quest3、Pico4 Ultra、Pico Space Pro、Apple Vision Pro、OpenXR supported device) platforms, and covers single-scene and multi-scene real-time mixed rendering, with industrial- and game-grade features such as collision, highlighting, clipping, re-lighting, shadows, projected decals and video stream fusion.

The SDK currently provides more than 90 APIs, and its features keep improving with each version.

## Features

| Feature | Description | Notes |
|------|------|------|
| Basic rendering | Supports full LOD0 rendering<br>Supports dynamic LOD chunked rendering for large scenes<br>Supports rendering with / without spherical harmonics<br>Supports separate rendering control of subject data and environment data | Automatically distinguishes full vs. chunked rendering<br>Supports object-level to city-level 3DGS data scenes |
| Multi-graphics-API support | Supports DX12, DX11, Vulkan and Metal graphics APIs | Adapts to various hardware platforms |
| OpenXR | Supports the OpenXR standard for VR devices | Adapts to various hardware platforms |
| 3DGS / Point Cloud rendering | Supports both 3DGS and Point Cloud rendering modes | |
| Single-scene / multi-scene mixed rendering | Supports single LCC scene rendering<br>Supports mixed rendering of multiple LCC scenes (up to 255 LCC scenes)<br>Supports mixed rendering of SOG / SPZ format files | Unified CPU memory / GPU video memory management to completely eliminate memory / video memory leaks and explosions |
| Dynamic lighting | Supports real-time dynamic lighting with point lights and spot lights | Does not rely on a Proxy Mesh, more flexible to use |
| Real-time shadows | Supports Meshes casting real-time shadows onto 3DGS surfaces | Does not rely on a Proxy Mesh, low overhead and high performance |
| Corner snapping | Supports corner snapping on 3DGS surfaces, snap cursor display and snap raycasting | |
| Multi-camera rendering | Full rendering mode supports full-featured multi-camera rendering<br>Chunked rendering mode supports multi-camera rendering at the same position and orientation | Allows multiple camera positions |
| Projected decals | Supports texture and dynamic video projected decals<br>Supports projected decal depth occlusion | |
| Orthographic / perspective rendering | Supports dynamic switching between orthographic and perspective rendering | |
| HD video recording | Supports video recording at various resolutions (1080P, 2K, 4K, 8K) | Allows HD video recording at various sizes<br>Not affected by monitor resolution |
| Real-time highlighting | Supports real-time selection highlighting (2D, 3D, Mix) | |
| Real-time clipping | Supports real-time selection clipping (2D, 3D, Mix) | |
| Real-time plane sectioning | Supports real-time horizontal and vertical plane sectioning | |
| Real-time color adjustment | Supports real-time selection color adjustment (brightness, saturation, contrast) | |
| Semantic coloring | Supports coloring by semantics of semantic data | Requires 3DGS primitives to carry semantic information |
| AI Box rendering | Supports visualization of lcb files recognized by AI | Mainly used for rendering AI detection boxes in the energy industry |
| Loading effects | Supports diffusion effects during data loading | |
| Raycasting | Supports raycasting without a Mesh<br>Supports raycasting with a Mesh<br>Supports sphere collision detection with a Mesh<br>Supports capsule collision detection with a Mesh | Built-in high-performance collision detection system |
| Dynamic FOV setting | Supports dynamic FOV setting of the rendering camera at runtime | Mainly used when the rendering host and display device are separate, such as wearing stereoscopic glasses |
| Alpha adjustment | Supports real-time adjustment of the global 3DGS opacity<br>Supports independent opacity adjustment for each scene in multi-LCC-scene rendering | |
| Data sources | Supports local disk data sources<br>Supports network server data sources | |
| Frame rate lock | Supports dynamic switching between locked and unlocked frame rate | Locked by default to optimize performance |
| Depth write | Supports real-time depth write | **Limitation:** the write granularity is coarse and may produce ellipsoid shapes |
| Real-time Mip / Non-Mip switching | Supports real-time switching between Mip and Non-Mip rendering | |
| PCVR streaming | Supports Single Pass Instanced and Multi Pass PCVR streaming | |
| Retrieving scene Mesh | Supports retrieving scene Mesh data either all at once or partially on demand | |
| Small-point culling | Supports runtime dynamic adjustment of small-point culling to optimize performance | |
| Render parameter settings | Exposes various render parameter settings, including total render buffer, on-screen render count, StartLOD, SSE factor and other APIs | Allows runtime dynamic adjustment of rendering performance and quality |

**Note:**

- Some features are limited to the PC platform (including Windows, Mac and Ubuntu);
- Some features that depend on Render Features have differences in support across Built-in, URP and HDRP.

## Supported Platforms

| Platform | Support Level | Status |
|------|---------|------|
| Windows 10 / 11 | Full support for all features | ✅ Supported |
| macOS 12 and later | Full support for all features | ✅ Supported |
| Ubuntu 20.04 and later | Full support for all features | ✅ Supported |
| Android 10 and later | Rendering, point cloud switching, raycasting, etc. | ✅ Supported |
| iOS 15 and later | Rendering, point cloud switching, raycasting, etc. | ✅ Supported |
| Pico 4 Ultra | Rendering, point cloud switching, raycasting, etc. | ✅ Supported (PCVR streaming & on-device rendering) |
| Quest 3 | Rendering, point cloud switching, raycasting, etc. | ✅ Supported (PCVR streaming & on-device rendering) |
| Pico Space Pro | Rendering, point cloud switching, raycasting, etc. | ✅ Supported | Supports both PCVR streaming and on-device rendering |
| Apple Vision Pro | Rendering, point cloud switching, raycasting, etc. | [x] Not yet supported | Coming soon |
| OpenXR supported device | Rendering, point cloud switching, raycasting, etc. | ✅ Supported | Supports both PCVR streaming and on-device rendering |

## Supported Unity Versions

| Unity Version | Supported Render Pipelines | Status |
|-----------|--------------|------|
| Unity 2022.3 LTS | Built-in, URP | ✅ Supported |
| Unity 6000.0 / 6000.1 / 6000.2 / 6000.3 / 6000.4 | URP | ✅ Supported |
| Unity 6000.5 / 6000.6 / 6000.7 LTS | URP | ✅ Supported |

## Resources

- **Download**: [xgrids.com download page](https://www.xgrids.com/intl/support/download/lcc-for-unity?version=6.x)
- **Documentation**: [LCC Unity SDK Documentation](https://docs.xgrids.com/en-us/07-plugin-sdk/02-unity/latest/01-introduction.html)
- **API Reference**: [LCC Unity SDK API Reference](https://docs.xgrids.com/en-us/07-plugin-sdk/02-unity/latest/400-api-reference/01-lccmanager.html)
- **Community & Support**
  - Discord: [Join the developer community](https://discord.gg/b99H8wjRaH)
  - GitHub: [xgrids/LCC-Unity-SDK](https://github.com/xgrids/LCC-Unity-SDK)
  - Developer Platform: [developer.xgrids.com](https://developer.xgrids.com)
  - Support email: sdk@xgrids.com
  - Changelog: [LCC Unity SDK Changelog](https://docs.xgrids.com/en-us/07-plugin-sdk/02-unity/latest/500-changelog/95-v2-3-0.html)
 
## About XGRIDS

XGRIDS is building the world's leading spatial intelligence platform, bridging the physical and digital worlds to provide the foundational infrastructure for AI to operate in real-world environments.

100+ invention patents power the AI-driven spatial-intelligence engine, multi-sensor SLAM, and 3D Gaussian Splatting workflows. 2000+ clients across surveying, construction, heritage preservation, and digital entertainment.

## Contact

- Email: enterprise@xgrids.com
- Website: [xgrids.com](https://xgrids.com/)
- Discord: [discord.gg/b99H8wjRaH](https://discord.gg/b99H8wjRaH)

---

**Keywords:** 3D Gaussian Splatting, 3DGS, Gaussian Splat, Unity SDK, 3DGS, point cloud rendering, radiance field, NeRF Unreal Engine, photogrammetry Unreal, virtual production, digital twin, real-time rendering, VR visualization, nDisplay, Gaussian Splat viewer, large-scale point cloud, billion-point rendering, XGRIDS, LCC, spatial computing
