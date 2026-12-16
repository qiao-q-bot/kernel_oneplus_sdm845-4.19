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

## 从拉源码到编译

以下命令在 WSL / Linux 下执行。工具链路径按自己环境改：示例用 clang `~/clang-r563880` 和交叉编译器 `~/aarch64-linux-android`。

### 1. 拉源码

```bash
git clone -b los24-susfs240-resukisu https://github.com/qiao-q-bot/kernel_oneplus_sdm845-4.19.git
cd kernel_oneplus_sdm845-4.19
git submodule update --init
```

`ReSukiSU/` 为子模块（见 `.gitmodules`），固定在 `ee6f4c6`（35308），`drivers/kernelsu` 为指向 `../ReSukiSU/kernel` 的符号链接，上面第二条命令即可拉齐。

### 2. 准备环境变量

在内核根目录建 `env.sh`（工具链路径按自己环境改）：

```bash
cat > env.sh <<'EOS'
export PATH=$HOME/clang-r563880/bin:$HOME/aarch64-linux-android/bin:$PATH
export ARCH=arm64
export CROSS_COMPILE=aarch64-linux-android-
export CROSS_COMPILE_ARM32=arm-linux-gnueabi-
EOS
source env.sh
```

### 3. 生成配置

```bash
make O=out ARCH=arm64 CC=clang LD=ld.lld AR=llvm-ar NM=llvm-nm \
  OBJCOPY=llvm-objcopy OBJDUMP=llvm-objdump STRIP=llvm-strip \
  CROSS_COMPILE=aarch64-linux-android- \
  vendor/sdm845-perf_defconfig vendor/enchilada.config vendor/susfs.config
```

`vendor/susfs.config` 必须加，否则会落到不适用于 4.19 的 tracepoint hook。

### 4. 编译

```bash
make O=out ARCH=arm64 CC=clang LD=ld.lld AR=llvm-ar NM=llvm-nm \
  OBJCOPY=llvm-objcopy OBJDUMP=llvm-objdump STRIP=llvm-strip \
  CROSS_COMPILE=aarch64-linux-android- \
  -j$(nproc)
```

产物：`out/arch/arm64/boot/Image.gz-dtb`。

### 5. 打包刷机包

```bash
ZIP_NAME=OP6-SUSFS240-ReSukiSU-35308-$(date +%Y%m%d) ./ak3/build-zip.sh
```

`./ak3/build-zip.sh` 在内核根目录运行，支持 `OUT=<目录>`（默认 `./out`）和 `ZIP_NAME=<包名>`（不带 `.zip`）参数，产出 AnyKernel3 刷机包；包名请带上 ReSukiSU 版本号。

## 刷机

- 系统与内核须同槽位：先刷系统、进系统，再进 Recovery 刷内核 zip（`IS_SLOT_DEVICE=auto`，只刷当前槽位）。
- 管理器与驱动版本须一致（35308）。
