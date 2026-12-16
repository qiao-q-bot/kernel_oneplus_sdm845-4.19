# OnePlus 6/6T LOS24 Kernel — SUSFS v2.4.0 + ReSukiSU 35308

**这是 LineageOS 24 (Android 17) 底子的内核分支（cip137 世代）。**

| 项目 | 内容 |
| --- | --- |
| 设备 | OnePlus 6 (enchilada) / OnePlus 6T (fajita) |
| 内核版本 | Linux 4.19.325-cip137-st21 |
| 底子 | EdwinMoq `lineage-24.0` @ `b42fca1` |
| SUSFS | v2.4.0（手工回移植到 4.19） |
| ReSukiSU | 35308 @ `ee6f4c6`（子模块，见下方说明） |

## 适用范围

- ✅ **适用**：uwu 等 cip137 世代的 ROM。已在 uwu (Android 17) 上实测：内部存储挂载正常、相机录像正常，未发现 bug。
- ❌ **不适用 DerpFest**：DerpFest 是 cip136 世代，此内核刷入后内部存储无法挂载。DerpFest 请用 `susfs240-resukisu` 分支的 35306 包。

## 构建要点

- defconfig：`vendor/sdm845-perf_defconfig` + `vendor/enchilada.config` + `vendor/susfs.config`（susfs.config 必须加，否则会落到不适用于 4.19 的 tracepoint hook）。
- 打包：`./ak3/build-zip.sh` 生成 AnyKernel3 刷机包（`IS_SLOT_DEVICE=auto`，只刷当前槽位；系统与内核须同槽位，先刷系统进系统，再刷内核包）。
- 管理器与驱动版本须一致（35308）。

## ReSukiSU 子模块说明

本分支的 `ReSukiSU/` 为子模块（见 `.gitmodules`），固定在 `ee6f4c6`（35308），`drivers/kernelsu` 为指向 `../ReSukiSU/kernel` 的符号链接。

> 注：本次推送经 GitHub MCP 快照通道完成，该通道不支持子模块 gitlink 与符号链接，因此这两项需手动补齐：
>
> ```bash
> git submodule add https://github.com/ReSukiSU/ReSukiSU.git ReSukiSU
> cd ReSukiSU && git checkout ee6f4c6 && cd ..
> ln -s ../ReSukiSU/kernel drivers/kernelsu
> ```
