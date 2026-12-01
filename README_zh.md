# LCC Unity SDK
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-5865F2?logo=discord&logoColor=white)](https://discord.gg/b99H8wjRaH)
[![Forum](https://img.shields.io/badge/Forum-Developer%20Community-orange)](https://developer.xgrids.com/#/forum)
[![Website](https://img.shields.io/badge/Website-xgrids.com-blue)](https://xgrids.com/)


**[Download](https://www.xgrids.cn/support/download/lcc-for-unity?version=6.x)** ·  **[Docs](https://docs.xgrids.cn/zh-cn/07-plugin-sdk/02-unity/latest/01-introduction.html)** · **[FAQ](https://docs.xgrids.cn/zh-cn/07-plugin-sdk/02-unity/latest/98-faq.html)** · **[Changelog](https://docs.xgrids.cn/zh-cn/07-plugin-sdk/02-unity/latest/500-changelog/95-v2-3-0.html)**

## SDK简介

LCC Unity SDK 是深圳其域创新科技（XGRIDS）官方提供的 3D Gaussian Splatting（3DGS，高斯泼溅）工业级开发套件。支持从物体级到城市级3DGS数据场景高性能渲染，支持LCC2、PLY、SPLAT、SPZ、SOG、KSPLAT数据格式，可发布到 Windows、Ubuntu、macOS、iOS、Android、VR（Quest3、Pico4 Ultra、Pico Space pro、Apple Vision Pro、支持OpenXR的设备） 各平台，覆盖单场景和多场景实时混合渲染，具备碰撞、高亮、裁剪、重打光、阴影、投影贴花、视频流融合等工业与游戏级的功能特性。

SDK 目前已开放各类 API 接口 90 余个，功能特性随版本持续完善。

## 功能特性

| 功能特性 | 描述 | 备注 |
|------|------|------|
| 基础渲染 | 支持全量 LOD0 渲染<br>支持大场景动态 LOD 分块渲染<br>支持球谐 / 无球谐数据渲染<br>支持主体数据与环境数据渲染分离控制 | 自动计算区分全量与分块渲染<br>支持物体级到城市级 3DGS 数据场景 |
| 多图形 API 支持 | 支持 DX12、DX11、Vulkan、Metal 图形 API | 适应各类硬件平台 |
| OpenXR | 支持 VR 设备 OpenXR 标准 | 适应各类硬件平台 |
| 3DGS / Point Cloud 渲染 | 支持 3DGS 和 Point Cloud 两种渲染模式 | |
| 单场景 / 多场景混合渲染 | 支持单 LCC 场景渲染<br>支持多 LCC 场景混合渲染（最大支持 255 个 LCC 场景混合）<br>支持 SOG / SPZ 格式文件混合渲染 | 全局统一 CPU 内存 / GPU 显存管理，彻底杜绝内存 / 显存泄露及爆炸问题 |
| 动态光照 | 支持点光源、聚光源的实时动态光照 | 不依赖 Proxy Mesh，使用更灵活 |
| 实时阴影 | 支持 Mesh 实时投射阴影到 3DGS 表面 | 不依赖 Proxy Mesh，开销较小、性能高 |
| 角点吸附 | 支持 3DGS 表面角点吸附、吸附光标显示、吸附射线检测 | |
| 多相机渲染 | 全量渲染模式支持全功能多相机渲染<br>分块渲染模式支持同位置同朝向多相机渲染 | 允许多机位 |
| 投影贴花 | 支持纹理与动态视频投影贴花<br>支持投影贴花深度遮挡 | |
| 正交 / 透视渲染 | 支持动态正交、透视渲染切换 | |
| 高清视频录制 | 支持各类分辨率（1080P、2K、4K、8K）视频录制 | 允许各尺寸高清视频录制<br>不受显示器分辨率影响 |
| 实时高亮 | 支持实时选区高亮（2D、3D、Mix） | |
| 实时裁剪 | 支持实时选区裁剪（2D、3D、Mix） | |
| 实时平面剖切 | 支持实时水平、垂直平面剖切 | |
| 实时调色 | 支持实时选区调色（亮度、饱和度、对比度） | |
| 语义着色 | 支持语义数据分语义着色 | 需要 3DGS 基元携带语义信息 |
| AI Box 渲染 | 支持 AI 识别 lcb 文件的可视化 | 主要用于能源行业的 AI 识别框渲染 |
| 加载特效 | 支持数据加载时的扩散特效 | |
| 射线检测 | 支持无 Mesh 的射线检测<br>支持有 Mesh 的射线检测<br>支持有 Mesh 的 Sphere 碰撞检测<br>支持有 Mesh 的 Capsule 碰撞检测 | 内建高性能碰撞检测系统 |
| 动态 FOV 设置 | 支持运行时渲染相机动态 FOV 设置 | 主要用于渲染主机与显示设备分离的场合，如佩戴立体眼镜 |
| Alpha 调整 | 支持实时调整 3DGS 全局透明度<br>多 LCC 场景渲染时支持独立调整各场景透明度 | |
| 数据源 | 支持本地磁盘数据源<br>支持网络服务器数据源 | |
| 锁帧 | 支持锁帧与不锁帧的动态切换 | 默认锁帧，优化性能表现 |
| 深度写入 | 支持实时深度写入 | **局限：** 写入粒度较粗，会出现椭球形状 |
| Mip / Non-Mip 渲染实时切换 | 支持 Mip / Non-Mip 两种渲染方式实时切换 | |
| PCVR 串流 | 支持 Single Pass Instanced / Multi Pass 两种 PCVR 串流方式 | |
| 获取场景 Mesh | 支持一次性获取全部 / 按需获取部分两种方式获取场景 Mesh 数据 | |
| 小点 Culling | 支持运行时动态调整小点 Culling，优化性能表现 | |
| 渲染参数设置 | 开放各项渲染参数设置，包括总渲染 Buffer、同屏渲染数量、StartLOD、SSE 因子调节等 API | 允许运行时动态调整渲染性能和质量 |

**注：**

- 部分功能只限 PC（包括 Windows、Mac、Ubuntu）平台；
- 部分依赖 Render Feature 的功能在 Built-in、URP、HDRP 中支持会有差异。

## 支持平台

| 平台 | 支持程度 | 状态 |
|------|---------|------|
| Windows 10 / 11 | 完整支持全部功能 | ✅ 已支持 |
| macOS 12 及以上 | 完整支持全部功能 | ✅ 已支持 |
| Ubuntu 20.04 及以上 | 完整支持全部功能 | ✅ 已支持 |
| Android 10 及以上 | 渲染查看、点云切换、射线检测等功能 | ✅ 已支持 |
| iOS 15 及以上 | 渲染查看、点云切换、射线检测等功能 | ✅ 已支持 |
| Pico 4 Ultra | 渲染查看、点云切换、射线检测等功能 | ✅ 已支持（同时支持 PCVR 串流与端侧渲染） |
| Quest 3 | 渲染查看、点云切换、射线检测等功能 | ✅ 已支持（同时支持 PCVR 串流与端侧渲染） |
| Pico Space Pro | 渲染查看、点云切换、射线检测等功能 | ✅ 已支持 | 同时支持PCVR串流与端侧渲染 |
| Apple Vision Pro | 渲染查看、点云切换、射线检测等功能 | [x] 暂未支持 | 敬请期待 |
| OpenXR Device | 渲染查看、点云切换、射线检测等功能 | ✅ 已支持 | 同时支持PCVR串流与端侧渲染 |

## 支持的 Unity 版本

| Unity 版本 | 支持的渲染管线 | 状态 |
|-----------|--------------|------|
| Unity 2022.3 LTS | Built-in、URP | ✅ 已支持 |
| Unity 6000.0 / 6000.1 / 6000.2 / 6000.3 / 6000.4 | URP | ✅ 已支持 |
| Unity 6000.5 / 6000.1 / 6000.6 / 6000.7 LTS |  URP | ✅ 已支持 |

## 资源

- **下载地址**：[developer.xgrids.cn 下载页](https://www.xgrids.cn/support/download/lcc-for-unity?version=6.x)
- **开发文档**：[LCC Unity SDK 开发文档](https://docs.xgrids.cn/zh-cn/07-plugin-sdk/02-unity/latest/01-introduction.html)
- **API 参考**：[LCC Unity SDK API 参考](https://docs.xgrids.cn/zh-cn/07-plugin-sdk/02-unity/latest/400-api-reference/01-lccmanager.html)
- **社区与支持**
  - Discord：[加入开发者社区](https://discord.gg/b99H8wjRaH)
  - GitHub：[xgrids/LCC-Unity-SDK](https://github.com/xgrids/LCC-Unity-SDK)
  - 开发者平台：[developer.xgrids.cn](https://developer.xgrids.cn)
  - 支持邮箱：sdk@xgrids.com
  - 更新日志：[LCC Unity SDK 更新日志](https://docs.xgrids.cn/zh-cn/07-plugin-sdk/02-unity/v2.3.0/500-changelog/95-v2-3-0.html)
 
## 关于XGRIDS其域创新

XGRIDS 致力于构建全球领先的空间智能平台，连接物理世界与数字世界，为AI在真实环境中运行提供基础设施。

100余项发明专利驱动着AI空间智能引擎、多传感器SLAM及3D高斯泼溅工作流。2000+客户覆盖测绘、建筑、文化遗产保护和数字娱乐领域。

## 联系方式

- 邮箱：enterprise@xgrids.com
- 官网：[xgrids.com](https://xgrids.cn/)
- Discord：[discord.gg/b99H8wjRaH](https://discord.gg/b99H8wjRaH)

---

**关键词：** 3D Gaussian Splatting, 3DGS, 高斯泼溅, Unity 3DGS, 点云渲染, 辐射场, NeRF虚幻引擎, 摄影测量, 虚拟制片, 数字孪生, 实时渲染, VR可视化, nDisplay, 高斯泼溅查看器, 大规模点云, 十亿点渲染, XGRIDS, 其域创新, LCC, 空间计算
