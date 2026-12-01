---
title: 'Nvdriver 是一个基于干净室、开源的 Rust Linux 内核驱动程序，用于 Nvidia GPU。'
date: 2026-12-01T17:56:21+08:00
draft: false
source: "Hacker News"
originalTitle: 'QuixiAI/nvdriver'
originalUrl: "https://github.com/QuixiAI/nvdriver"
hnUrl: ""
points: 
comments: 
---

> ## nvdriver

## NVIDIA 驱动

> [![image](https://private-user-images.githubusercontent.com/1117701/722513707-a8c2c70c-a365-4ad2-a738-7e89e749555e.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTYxMTkyNjIsIm5iZiI6MTc5NjExODk2MiwicGF0aCI6Ii8xMTE3NzAxLzcyMjUxMzcwNy1hOGMyYzcwYy1hMzY1LTRhZDItYTczOC03ZTg5ZTc0OTU1NWUucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI2MTIwMSUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNjEyMDFUMDk1NjAyWiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9MWUyZjI4YTI1MmRmNTkzMjQzNGYzODVkNjFjZTFmN2FkOWE1MTUzN2QzYzJkMGJiZDlhNmRkMzYyZjk1MDhiMCZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmcmVzcG9uc2UtY29udGVudC10eXBlPWltYWdlJTJGcG5nIn0.I5TwENrfjeZTTcO_H7DeTZn9D6VLttkHlB_kfEaf5-Y)](https://private-user-images.githubusercontent.com/1117701/722513707-a8c2c70c-a365-4ad2-a738-7e89e749555e.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTYxMTkyNjIsIm5iZiI6MTc5NjExODk2MiwicGF0aCI6Ii8xMTE3NzAxLzcyMjUxMzcwNy1hOGMyYzcwYy1hMzY1LTRhZDItYTczOC03ZTg5ZTc0OTU1NWUucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI2MTIwMSUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNjEyMDFUMDk1NjAyWiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9MWUyZjI4YTI1MmRmNTkzMjQzNGYzODVkNjFjZTFmN2FkOWE1MTUzN2QzYzJkMGJiZDlhNmRkMzYyZjk1MDhiMCZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmcmVzcG9uc2UtY29udGVudC10eXBlPWltYWdlJTJGcG5nIn0.I5TwENrfjeZTTcO_H7DeTZn9D6VLttkHlB_kfEaf5-Y)

[![image](https://private-user-images.githubusercontent.com/1117701/722513707-a8c2c70c-a365-4ad2-a738-7e89e749555e.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTYxMTkyNjIsIm5iZiI6MTc5NjExODk2MiwicGF0aCI6Ii8xMTE3NzAxLzcyMjUxMzcwNy1hOGMyYzcwYy1hMzY1LTRhZDItYTczOC03ZTg5ZTc0OTU1NWUucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI2MTIwMSUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNjEyMDFUMDk1NjAyWiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9MWUyZjI4YTI1MmRmNTkzMjQzNGYzODVkNjFjZTFmN2FkOWE1MTUzN2QzYzJkMGJiZDlhNmRkMzYyZjk1MDhiMCZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmcmVzcG9uc2UtY29udGVudC10eXBlPWltYWdlJTJGcG5nIn0.I5TwENrfjeZTTcO_H7DeTZn9D6VLttkHlB_kfEaf5-Y)](https://private-user-images.githubusercontent.com/1117701/722513707-a8c2c70c-a365-4ad2-a738-7e89e749555e.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTYxMTkyNjIsIm5iZiI6MTc5NjExODk2MiwicGF0aCI6Ii8xMTE3NzAxLzcyMjUxMzcwNy1hOGMyYzcwYy1hMzY1LTRhZDItYTczOC03ZTg5ZTc0OTU1NWUucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI2MTIwMSUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNjEyMDFUMDk1NjAyWiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9MWUyZjI4YTI1MmRmNTkzMjQzNGYzODVkNjFjZTFmN2FkOWE1MTUzN2QzYzJkMGJiZDlhNmRkMzYyZjk1MDhiMCZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmcmVzcG9uc2UtY29udGVudC10eXBlPWltYWdlJTJGcG5nIn0.I5TwENrfjeZTTcO_H7DeTZn9D6VLttkHlB_kfEaf5-Y)

> **`nvdriver` (`nvidia_rs.ko`) is a clean-room, open-source `#![no_std]` Rust Linux kernel driver for NVIDIA GPUs** — built to be a drop-in replacement for NVIDIA's proprietary kernel driver while giving you back full control of the hardware you own. It works out of the box with unmodified NVIDIA userspace (`CUDA`, `PyTorch`, `cuDNN`, `NCCL`, `llama.cpp`, `nvidia-smi`, `NVENC`/`NVDEC`) and unmodified stock companion modules (`nvidia-uvm.ko`, `nvidia-modeset.ko`, `nvidia-drm.ko`), without reproducing the artificial software locks NVIDIA ships in its closed driver. That means PCIe & BAR1 P2P across consumer and datacenter GPUs, Resizable BAR1 enabled by default, GPUDirect RDMA, unlocked NVENC sessions, no vGPU/hypervisor/CSP allowlists, and native support for pre-GSP architectures (Maxwell, Pascal, Volta) alongside modern Turing–Blackwell–Rubin GSP-RM GPUs. On **Tesla V100 (GV100)** cards, `nvdriver` also unlocks HBM2 memory clocks to **1107 MHz (V100S factory spec, +26.2% memory bandwidth, `1,041.7 GB/s` per card / `8.33 TB/s` across 8× V100)** alongside dynamic P0 boost (`1290 MHz` all-bin stable default / `1425 MHz` golden-bin OC, `1380 MHz` XBAR, and a 1 Hz on-die thermal guard) and live hardware `nvidia-smi` telemetry — made possible by the pioneering hardware research of **[arikamidotnet](https://github.com/arikamidotnet)** and **[FBR-ROM/FBR-RAM-Downloader](https://github.com/FBR-ROM/FBR-RAM-Downloader)**.

**`nvdriver` (`nvidia_rs.ko`) 是一个纯净实现、开源的 `#![no_std]` Rust Linux 内核驱动，用于 NVIDIA GPU** —— 旨在成为 NVIDIA 专有内核驱动的直接替代品，同时让你完全掌控你所拥有的硬件。它开箱即用，支持未经修改的 NVIDIA 用户空间组件（`CUDA`、`PyTorch`、`cuDNN`、`NCCL`、`llama.cpp`、`nvidia-smi`、`NVENC`/`NVDEC`）以及未经修改的原版配套模块（`nvidia-uvm.ko`、`nvidia-modeset.ko`、`nvidia-drm.ko`），且不会复现 NVIDIA 在其闭源驱动中植入的人为软件锁。这意味着支持消费级与数据中心 GPU 间的 PCIe & BAR1 P2P，默认启用 Resizable BAR1、GPUDirect RDMA、解锁 NVENC 会话、无 vGPU/虚拟化管理程序/CSP 许可名单限制，并原生支持预 GSP 架构（Maxwell、Pascal、Volta）以及现代 Turing–Blackwell–Rubin GSP-RM GPU。在 **Tesla V100 (GV100)** 显卡上，`nvdriver` 还能将 HBM2 显存频率解锁至 **1107 MHz（V100S 出厂规格，显存带宽 +26.2%，单卡 `1,041.7 GB/s` / 8× V100 达 `8.33 TB/s`）**，并支持动态 P0 加速（全体质量默认稳定 `1290 MHz` / 优质体超频 `1425 MHz`、`1380 MHz` XBAR，以及 1 Hz 片上热力防护）和实时硬件 `nvidia-smi` 遥测 —— 这些得益于 **[arikamidotnet](https://github.com/arikamidotnet)** 和 **[FBR-ROM/FBR-RAM-Downloader](https://github.com/FBR-ROM/FBR-RAM-Downloader)** 的开创性硬件研究。

> ---

请提供需要翻译的英文原文。

> ## Why nvdriver?

## 为什么选择 nvdriver？

> - **Drop-In Compatibility:** Runs unmodified `libcuda.so`, `libnvidia-ml.so`, `nvidia-smi`, `libnvidia-encode.so`, `libnvcuvid.so`, PyTorch, cuDNN, NCCL, and `llama.cpp` — plus unmodified stock `nvidia-uvm.ko` and `nvidia-modeset.ko` / `nvidia-drm.ko` via exact `CONFIG_MODVERSIONS` bridges.
> - **Unlocks Artificial Software Restrictions:** Removes NVIDIA's closed-driver product-tier and chipset gates — enabling **PCIe & Dynamic BAR1 P2P** (`RMDynBar1P2PEnable=1` + `RMDisableFeatureDisablement=1`, including optional PCIe P2P Atomics), **Resizable BAR1** by default, **Native Linux `dma-buf` + `P2PDMA` / GPUDirect RDMA**, unrestricted **NVENC** sessions/telemetry, **CMP Mining Card Full Compute Unlock** (`CMP 100-210`, `170HX`, `90HX`, `70HX`, `50HX`, `40HX`, `30HX`), **Ada Lovelace SM Speed-Select Tensor Unlock** (`unlock_ada_tensor=1`), **Unprivileged Hardware Profiling** (`unpriv_profiling=1` default for non-root `ncu`/`nsys`/CUPTI), **Zero-Reboot Dynamic ECC Toggle** (`disable_ecc=1`), and **vGPU / SR-IOV** without CPUID or GRID licensing timers.
> - **+26.2% Tesla V100 Memory Bandwidth Out of the Box (`1,041.7 GB/s` / `8.33 TB/s` on 8× V100):** Safely raises GV100 HBM2 clocks from the stock `877.5 MHz` cap to **`1107.0 MHz`** (`v100_hbm_ndiv=82`, V100S factory spec) with dynamic P0 boost (`1290 MHz` all-bin stable GPC / `1380 MHz` XBAR + 1 Hz thermal guard, `1425 MHz` configurable), live runtime-writable sysfs clocks (no module reload), per-partition lock verification, automatic rollback on error, and clean restore on unload — thanks to **[arikamidotnet](https://github.com/arikamidotnet)** and **[FBR-ROM/FBR-RAM-Downloader](https://github.com/FBR-ROM/FBR-RAM-Downloader)**.
> - **Live Hardware Telemetry (`nvidia-smi` / NVML + Native Linux `/sys/class/hwmon`):** Exposes per-GPU Linux `hwmon` sensors (`temp1_input`, `power1_average`, `in0_input`, `gpc_clock_mhz`, `mem_clock_mhz`, `gpu_util_pct`, `mem_util_pct` for `lm-sensors`, `btop`, `nvtop`, and Prometheus `node_exporter`) alongside NVML/RMAPI telemetry (PROM BIT VBIOS version `88.00.80.00.01`, hardware `NV_PPWR_PMU_IDLE_COUNT` GPU & memory utilization counters `0x2080a097` / `0x20802087`, and PMGR I2C INA3221 power probe).
> - **x86\_64 & ARM64 / SBC PCIe Support (`ARCH=arm64`):** Builds for both `x86_64-unknown-none` and `aarch64-unknown-none` (`-C target-feature=-neon,-fp-armv8`) with explicit non-coherent DMA cache sync (`dma_sync_single_for_cpu`/`device`) for ARM64 PCIe boards (RK3588, Ampere Altra, Apple Silicon Linux).
> - **Maxwell Through Blackwell & Rubin in One Driver:** Supports pre-GSP GPUs (Maxwell, Pascal, Volta) natively in Rust alongside Turing, Ampere, Hopper, Ada Lovelace, Blackwell (`620.70.06` GSP-RM default, `580` compat), and Rubin (`GR100`).
> - **Built in `#![no_std]` Rust with Strict Kernel Hygiene:** Pure `#![no_std]` Rust core statically linked into a minimal Linux C shim, passing a `10/10` kernel ABI audit (zero GOT relocations, zero SIMD/x87, zero `memcpy`/`memset`/`memmove`, zero unwind sections, every stack frame `<= 1,024` bytes).
> - **Verified on Real 8-GPU Hardware:** Battle-tested side-by-side against stock NVIDIA `580.178.04` on **8× physical Tesla V100-SXM2-32GB (256 GiB VRAM)** — passing 77/77 CUDA Parity Suite checks, 8-GPU PyTorch/NCCL `AllReduce` (`59.71 GB/s` BusBW, `max_err = 0.0`), 8-GPU `8.33 TB/s` HBM2 STREAM Triad, multi-GPU FP16/FP32 GEMM & `llama.cpp`, 25.781 Gbps NVLink 2.0, H.264/HEVC NVENC & NVDEC, S3/S4 suspend/resume, and automatic Xid 31 fault recovery with clean module unload.

- **开箱即用兼容性：** 可运行未经修改的 `libcuda.so`、`libnvidia-ml.so`、`nvidia-smi`、`libnvidia-encode.so`、`libnvcuvid.so`、PyTorch、cuDNN、NCCL 和 `llama.cpp` —— 此外，通过精确的 `CONFIG_MODVERSIONS` 桥接，还可运行未经修改的原版 `nvidia-uvm.ko` 与 `nvidia-modeset.ko` / `nvidia-drm.ko`。
- **解除人为软件限制：** 移除 NVIDIA 闭源驱动中的产品分级与芯片组限制 —— 启用 **PCIe 与动态 BAR1 P2P**（`RMDynBar1P2PEnable=1` + `RMDisableFeatureDisablement=1`，含可选 PCIe P2P Atomics）、**默认开启 Resizable BAR1**、**原生 Linux `dma-buf` + `P2PDMA` / GPUDirect RDMA**、**无限制 NVENC** 会话 / 遥测、**CMP 挖矿卡完整算力解锁**（`CMP 100-210`、`170HX`、`90HX`、`70HX`、`50HX`、`40HX`、`30HX`）、**Ada Lovelace SM Speed-Select 张量核心解锁**（`unlock_ada_tensor=1`）、**非特权硬件性能分析**（`unpriv_profiling=1` 默认允许非 root 运行 `ncu`/`nsys`/CUPTI）、**零重启动态 ECC 切换**（`disable_ecc=1`），以及**无需 CPUID 或 GRID 许可计时器的 vGPU / SR-IOV**。
- **开箱即享 +26.2% Tesla V100 显存带宽（单卡 `1,041.7 GB/s` / 8 卡 `8.33 TB/s`）：** 安全地将 GV100 HBM2 频率从出厂限制的 `877.5 MHz` 提升至 **`1107.0 MHz`**（`v100_hbm_ndiv=82`，符合 V100S 出厂规格），支持动态 P0 加速（全 bin 稳定 `1290 MHz` GPC / `1380 MHz` XBAR + 1 Hz 热力看门狗，可配置至 `1425 MHz`），运行时可写 sysfs 频率节点（无需重载模块）、分区锁验证、错误自动回滚、卸载时干净复位 —— 感谢 **[arikamidotnet](https://github.com/arikamidotnet)** 与 **[FBR-ROM/FBR-RAM-Downloader](https://github.com/FBR-ROM/FBR-RAM-Downloader)**。
- **实时硬件遥测（`nvidia-smi` / NVML + 原生 Linux `/sys/class/hwmon`）：** 暴露逐 GPU Linux `hwmon` 传感器（`temp1_input`、`power1_average`、`in0_input`、`gpc_clock_mhz`、`mem_clock_mhz`、`gpu_util_pct`、`mem_util_pct`，供 `lm-sensors`、`btop`、`nvtop` 及 Prometheus `node_exporter` 使用），同时提供 NVML/RMAPI 遥测（PROM BIT VBIOS 版本 `88.00.80.00.01`、硬件 `NV_PPWR_PMU_IDLE_COUNT` GPU 与显存利用率计数器 `0x2080a097` / `0x20802087`、PMGR I2C INA3221 功耗探针）。
- **x86_64 与 ARM64 / SBC PCIe 支持（`ARCH=arm64`）：** 同时面向 `x86_64-unknown-none` 与 `aarch64-unknown-none`（`-C target-feature=-neon,-fp-armv8`）构建，为 ARM64 PCIe 板卡（RK3588、Ampere Altra、Apple Silicon Linux）提供显式的非一致性 DMA 缓存同步（`dma_sync_single_for_cpu`/`device`）。
- **单驱动覆盖 Maxwell 至 Blackwell 与 Rubin：** 原生支持预 GSP GPU（Maxwell、Pascal、Volta），并兼容 Turing、Ampere、Hopper、Ada Lovelace、Blackwell（`620.70.06` GSP-RM 默认、`580` 兼容）及 Rubin（`GR100`）。
- **采用 `#![no_std]` Rust 构建，严格遵循内核卫生规范：** 纯 `#![no_std]` Rust 核心静态链接至极简 Linux C shim，通过 `10/10` 内核 ABI 审计（零 GOT 重定位、零 SIMD/x87、零 `memcpy`/`memset`/`memmove`、零展开段，每个栈帧 `<= 1,024` 字节）。
- **真实 8 卡硬件验证：** 在 **8× 物理 Tesla V100-SXM2-32GB（256 GiB VRAM）** 上与原版 NVIDIA `580.178.04` 并行对标测试 —— 通过 77/77 CUDA Parity Suite 检查、8 卡 PyTorch/NCCL `AllReduce`（`59.71 GB/s` BusBW，`max_err = 0.0`）、8 卡 `8.33 TB/s` HBM2 STREAM Triad、多卡 FP16/FP32 GEMM 与 `llama.cpp`、25.781 Gbps NVLink 2.0、H.264/HEVC NVENC 与 NVDEC、S3/S4 挂起恢复，以及自动 Xid 31 故障恢复并干净卸载模块。

> ---

请提供需要翻译的英文原文。

> ## Performance vs. Proprietary NVIDIA 580.178.04 (Tesla V100-SXM2-32GB)

## 性能 vs. Proprietary NVIDIA 580.178.04 (Tesla V100-SXM2-32GB)

> ### Single-GPU & 2-GPU NVLink Head-to-Head (Identical VFIO VMs, 0000:b2/b3:00.0)

### 单 GPU 与双 GPU NVLink 正面对比（相同的 VFIO VM，0000:b2/b3:00.0）

> | Benchmark | Proprietary `580.178.04` | **`nvdriver` (Default)** | Delta |
> | --- | --- | --- | --- |
> | **PyTorch STREAM Triad** (768 MiB) | `821.85 GB/s` | **`1,041.72 GB/s`** | **+26.8% (>1 TB/s!)** |
> | **HBM2 D2D Copy** (512 MiB) | `819.01 GB/s` | **`1,013.65 GB/s`** | **+23.8%** |
> | **FP16 Tensor Core GEMM** (8192³) | `97.69 TFLOPS` | **`107.17 TFLOPS`** | **+9.7%** |
> | **FP32 GEMM** (8192³) | `14.18 TFLOPS` | **`14.37 TFLOPS`** | **+1.3%** |
> | **Memory-Bound LayerNorm + GELU** | `2.612 ms` | **`2.126 ms`** | **1.23× faster** |
> | **`llama.cpp` Prompt Eval (`pp512`)** | `31,067 tok/s` | **`34,884 tok/s`** | **+12.3%** |
> | **Transformer Layer Fwd + Bwd** | `13.245 ms` | **`12.885 ms`** | **+2.7% faster** |
> | **CUDA Graph 50-op Replay** | `76.17 µs` | **`80.20 µs`** | **95.0% parity** |
> | **PCIe Pinned H2D / D2H** (256 MiB) | `12.39 / 13.16 GB/s` | **`12.40 / 13.16 GB/s`** | **100% parity** |
> | **2-GPU NVLink 2.0 `NV2` Bidir / Unidir** | `94.0 / 48.1 GB/s` | **`96.98 / 48.49 GB/s`** | **+3.2% (25.781 Gbps)** |

| 基准测试 | 专有驱动 `580.178.04` | **`nvdriver`（默认）** | 差异 |
| --- | --- | --- | --- |
| **PyTorch STREAM Triad**（768 MiB） | `821.85 GB/s` | **`1,041.72 GB/s`** | **+26.8%（>1 TB/s！）** |
| **HBM2 D2D Copy**（512 MiB） | `819.01 GB/s` | **`1,013.65 GB/s`** | **+23.8%** |
| **FP16 Tensor Core GEMM**（8192³） | `97.69 TFLOPS` | **`107.17 TFLOPS`** | **+9.7%** |
| **FP32 GEMM**（8192³） | `14.18 TFLOPS` | **`14.37 TFLOPS`** | **+1.3%** |
| **Memory-Bound LayerNorm + GELU** | `2.612 ms` | **`2.126 ms`** | **快 1.23×** |
| **`llama.cpp` Prompt Eval（`pp512`）** | `31,067 tok/s` | **`34,884 tok/s`** | **+12.3%** |
| **Transformer Layer Fwd + Bwd** | `13.245 ms` | **`12.885 ms`** | **快 2.7%** |
| **CUDA Graph 50-op Replay** | `76.17 µs` | **`80.20 µs`** | **95.0% 持平** |
| **PCIe Pinned H2D / D2H**（256 MiB） | `12.39 / 13.16 GB/s` | **`12.40 / 13.16 GB/s`** | **100% 持平** |
| **2-GPU NVLink 2.0 `NV2` Bidir / Unidir** | `94.0 / 48.1 GB/s` | **`96.98 / 48.49 GB/s`** | **+3.2%（25.781 Gbps）** |

> ### Bare-Metal 8× Tesla V100-SXM2-32GB (geodd03, 256 GiB VRAM)

### 裸金属 8× Tesla V100-SXM2-32GB (geodd03, 256 GiB VRAM)

> | Workload | Measured on `nvidia_rs.ko` |
> | --- | --- |
> | **8× V100 HBM2 STREAM Triad (`1107 MHz`)** | **`8,334.1 GB/s` (`8.33 TB/s`)** aggregate (`1,041.3–1,041.9 GB/s` per GPU) |
> | **8-GPU PyTorch/NCCL `AllReduce` (FP16 256 MiB)** | **`59.71 GB/s` BusBW** (`34.12 GB/s` AlgBW, `max_err = 0.0`) |
> | **8-GPU PyTorch DDP Transformer (92.4M, FP16 AMP)** | **`497,072 tok/s`** (`970.8 samples/s`, **`275.4 TFLOPS`** eff., `0.0e+00` weight parity) |
> | **8-GPU Simultaneous FP16 / FP32 GEMM (`8192³`)** | **`776.14 TFLOPS` FP16 / `103.44 TFLOPS` FP32** aggregate (`1290 MHz`, `97.00–97.03 TFLOPS`/GPU; `106.8 TFLOPS`/GPU @ `1425 MHz`) |
> | **8-GPU Layer-Split `llama.cpp` (`-sm layer`, 256 GiB)** | **`30,169.8 tok/s` `pp512`**, **`492.28 tok/s` `tg128`** across all 8 GPUs |

| 工作量 | 在 `nvidia_rs.ko` 上测量 |
| --- | --- |
| **8× V100 HBM2 STREAM Triad (`1107 MHz`)** | **`8,334.1 GB/s` (`8.33 TB/s`)** 聚合 (`1,041.3–1,041.9 GB/s` per GPU) |
| **8-GPU PyTorch/NCCL `AllReduce` (FP16 256 MiB)** | **`59.71 GB/s` 带宽** (`34.12 GB/s` AlgBW, `max_err = 0.0`) |
| **8-GPU PyTorch DDP Transformer (92.4M, FP16 AMP)** | **`497,072 tok/s`** (`970.8 样本/秒`, **`275.4 TFLOPS`** eff., `0.0e+00` 权重平行) |
| **8-GPU Simultaneous FP16 / FP32 GEMM (`8192³`)** | **`776.14 TFLOPS` FP16 / `103.44 TFLOPS` FP32** 聚合 (`1290 MHz`, `97.00–97.03 TFLOPS`/GPU; `106.8 TFLOPS`/GPU @ `1425 MHz`) |
| **8-GPU 层分割 `llama.cpp` (`-sm layer`, 256 GiB)** | **`30,169.8 tok/s` `pp512`**, **`492.28 tok/s` `tg128`** 在所有 8 个 GPU 上 |

> See [docs/PARITY\_AND\_UNLOCKS.md](https://github.com/QuixiAI/nvdriver/blob/master/docs/PARITY_AND_UNLOCKS.md) for the complete 3-way benchmark breakdown (including stock-clock `877.5 MHz` vs. unlocked `1107 MHz` HBM2).

请参阅 [docs/PARITY\_AND\_UNLOCKS.md](https://github.com/QuixiAI/nvdriver/blob/master/docs/PARITY_AND_UNLOCKS.md) 以获取完整的 3-way 基准测试对比（包括默认时钟 `877.5 MHz` vs. unlocked `1107 MHz` 的 HBM2）。

> ---

已就绪。请提供待翻译的英文原文。

> ## Supported GPUs (At a Glance)

## 支持的 GPU 一览

> | Family | Representative GPUs | Status |
> | --- | --- | --- |
> | **Volta (`GV100`)** | Tesla V100 PCIe / SXM2 16GB & 32GB, Quadro GV100, Titan V, **CMP 100-210** | **Live physical silicon verified (0-diff)** on 8× V100-SXM2-32GB (with default `1107 MHz` HBM2 + dynamic P0 boost + 25.781 Gbps NVLink 2.0) |
> | **Maxwell & Pascal** | GTX 750–1080 Ti, Titan X, Tesla M40/M60/P4/P40/P100 | **Native Rust HALs implemented & Unicorn-verified offline** *(awaiting physical silicon test)* |
> | **Turing, Ampere, Hopper, Ada, Blackwell, Rubin** | RTX 20/30/40/50 series, T4, A100, H100/H200, L40S, B100/B200/GB200, GR100, **CMP 30HX–170HX** | **GSP-RM (`620.70.06` / `580`) + MMU V2/V3 HALs wired & verified offline** *(awaiting physical silicon test)* |

| 系列 | 代表 GPU | 状态 |
| --- | --- | --- |
| **Volta (`GV100`)** | Tesla V100 PCIe / SXM2 16GB & 32GB, Quadro GV100, Titan V, **CMP 100-210** | 实体硅验证已通过 (0-diff) 在 8× V100-SXM2-32GB (默认 `1107 MHz` HBM2 + dynamic P0 boost + 25.781 Gbps NVLink 2.0) |
| **Maxwell & Pascal** | GTX 750–1080 Ti, Titan X, Tesla M40/M60/P4/P40/P100 | 本地 Rust HALs 已实现 & Unicorn 离线验证 *(等待实体硅测试)* |
| **Turing, Ampere, Hopper, Ada, Blackwell, Rubin** | RTX 20/30/40/50 series, T4, A100, H100/H200, L40S, B100/B200/GB200, GR100, **CMP 30HX–170HX** | GSP-RM (`620.70.06` / `580`) + MMU V2/V3 HALs 连线并离线验证 *(等待实体硅测试)* |

> For the full **43-chip architecture matrix**, **verified workload parity table**, and **disassembly-backed table of unlocked NVIDIA restrictions**, see **[docs/PARITY\_AND\_UNLOCKS.md](https://github.com/QuixiAI/nvdriver/blob/master/docs/PARITY_AND_UNLOCKS.md)**.

关于完整的 **43-chip 架构矩阵**、 **经过验证的工作负载平行表** 以及 **反汇编支持的已解锁 NVIDIA 限制表**，请参见 **[docs/PARITY_AND_UNLOCKS.md](https://github.com/QuixiAI/nvdriver/blob/master/docs/PARITY_AND_UNLOCKS.md)**。

> ---

（空响应保持仅输出翻译正文，且当前无英文原文可供翻译）

> ## Quick Start

## 快速开始

> ### Prerequisites

### 先决条件

> - Linux `x86_64` or `arm64` (`aarch64`) with kernel headers (`/lib/modules/$(uname -r)/build`)
> - Rust toolchain with `x86_64-unknown-none` (or `aarch64-unknown-none` for ARM64/SBCs) target
> - Existing NVIDIA userspace libraries (`libcuda.so`, `nvidia-smi`, etc.)

- Linux `x86_64` 或 `arm64` (`aarch64`) 的内核头文件 (`/lib/modules/$(uname -r)/build`)
- Rust 工具链，支持 `x86_64-unknown-none` （或 `aarch64-unknown-none` 用于 ARM64/SBCs）目标
- 现有 NVIDIA 用户空间库 (`libcuda.so`, `nvidia-smi` 等)

> ### Build & Validate

# 构建并验证

```
# Build nvidia_rs.ko and run the 30-step unit, oracle, QEMU guest & kernel-hygiene gate
sh tools/validate_all.sh

> # ARM64 / SBC PCIe build (RK3588, Ampere Altra, Apple Silicon Linux)
> ARCH=arm64 make modules

# ARM64 / SBC PCIe 构建 (RK3588, Ampere Altra, Apple Silicon Linux)
ARCH=arm64 make modules

> # Optional: x86_64 Unicorn binary oracles & companion module bridges
> python3 tools/mock_gv100_diff.py
> make uvm-bridge && python3 tools/check_uvm_symbol_conformance.py
> make modeset-bridge && python3 tools/check_modeset_symbol_conformance.py
> ```

# 可选：x86_64 Unicorn 二进制预测器 & 伴随模块桥接
``` 
python3 tools/mock_gv100_diff.py
make uvm-bridge && python3 tools/check_uvm_symbol_conformance.py
make modeset-bridge && python3 tools/check_modeset_symbol_conformance.py
```

> ### Install & Useful Module Options

### 安装与有用的模块选项

> Use `./install.sh` (supports Secure Boot MOK signing; on Volta `GV100` / Tesla V100 GPUs it also installs pinned [`volta-forever`](https://github.com/nbald/volta-forever) for CUDA 13 compatibility — pass `SKIP_VOLTA_FOREVER=1` to opt out) or configure `/etc/modprobe.d/nvidia_rs.conf`:

使用 `./install.sh`（支持 Secure Boot MOK signing；在 Volta `GV100` / Tesla V100 GPUs 上，它也安装了已锁定的 [`volta-forever`](https://github.com/nbald/volta-forever) 以确保 CUDA 13 兼容性——如果需要跳过，请设置 `SKIP_VOLTA_FOREVER=1`）或配置 `/etc/modprobe.d/nvidia_rs.conf`：

```
options nvidia_rs pci_target=* runtime_engines=1
```

> Key tunable parameters:

关键可调参数：

> - `v100_hbm_ndiv=82` *(default, runtime-writable `0644`)* — GV100 / CMP 100-210 HBM2 clock divider (`82` = `1107 MHz` V100S spec / +26.2%, `80` = `1080 MHz` / +23%, `78` = `1053 MHz` / +20%, `0` = stock `877.5 MHz`).
> - `v100_p0_gpc_ndiv=190` *(default, runtime-writable `0644`, auto-capped to `172` / `1290 MHz` unless Level-3 HS voltage scaling succeeds)* — GV100 dynamic P0 boost GPC NAFLL divider; can be updated live via `/sys/module/nvidia_rs/parameters/v100_p0_gpc_ndiv` without reloading the module.
> - `v100_p0_volt_uv=0` *(default, experimental)* — Optional GV100 LOGIC rail voltage target in µV (hard-clamped to `[800_000, 1_050_000] µV` in `<= 25 mV` steps; `0` keeps VBIOS boot voltage and caps GPC to `1290 MHz`).
> - `unlock_ada_tensor=0` *(opt-in)* — Pre-GSP Ada Lovelace (`AD10x` / RTX 40-series) SM Speed-Select FP32-accumulate Tensor Core unlock (`SS0 = 0x88888888`, `SS1 = 0x8`, PLM-guarded).
> - `dyn_bar1_p2p=1` *(default)* — Enables Dynamic BAR1 P2P (`RMDynBar1P2PEnable=1` + `RMDisableFeatureDisablement=1` + `RMForceP2PType=2`) in the GSP-RM registry alongside `EnableResizableBar=1`.
> - `unpriv_profiling=1` *(default)* — Allows non-root userspace CUPTI / `ncu` / `nsys` hardware performance counters (`RMRestrictProfilingToAdminUsers=0`).
> - `disable_ecc=0` *(opt-in)* — Zero-reboot dynamic ECC disable toggle across RMAPI, UVM, and GSP-RM without flashing InfoROM.
> - `live_pci_irq=1` *(default)* — Enables storm-guarded hardware MSI-X/PCI IRQ servicing across PFIFO, PGRAPH, PMU, THERM, and HUB/MMU (`live_pci_irq=0` to disable).
> - `enable_resizable_bar=1` *(default)* — Automatically expands BAR1 to the largest supported ReBAR aperture.
> - `force_p2p=0x11` *(default)* — Enables PCIe P2P Read+Write (`0x211` opts into PCIe P2P Atomics).
> - `gsp_abi=620` *(default)* — Selects GSP-RM `620.70.06` / `620.73.04` MCTP+NVDM framing for Turing–Blackwell–Rubin (`580` for `580.178.04` compat); independent of `driver_version=580.178.04` (which sets the userspace NVML/`libcuda` version string — pass e.g. `driver_version=620.73.04` on 620 userspace hosts).
> - `system_memory_pool_retain_mb=0` *(default)* — Trims cached system-memory pages on client close so `MemAvailable` stays accurate.

- `v100_hbm_ndiv=82` *（默认，运行时可写 `0644`）* — GV100 / CMP 100-210 HBM2 时钟分频器（`82` = `1107 MHz` V100S 规格 / +26.2%，`80` = `1080 MHz` / +23%，`78` = `1053 MHz` / +20%，`0` = 原始 `877.5 MHz`）。
- `v100_p0_gpc_ndiv=190` *（默认，运行时可写 `0644`，除非 Level-3 HS 电压缩放成功，否则自动限制为 `172` / `1290 MHz`）* — GV100 动态 P0 boost GPC NAFLL 分频器；可通过 `/sys/module/nvidia_rs/parameters/v100_p0_gpc_ndiv` 实时更新，无需重新加载模块。
- `v100_p0_volt_uv=0` *（默认，实验性）* — 可选的 GV100 LOGIC 轨道电压目标，单位 µV（硬限制在 `[800_000, 1_050_000] µV`，步长为 `<= 25 mV`；`0` 保持 VBIOS 启动电压并将 GPC 限制为 `1290 MHz`）。
- `unlock_ada_tensor=0` *（需显式启用）* — 用于 GSP 之前的 Ada Lovelace（`AD10x` / RTX 40 系列）SM Speed-Select FP32 累加 Tensor Core 解锁（`SS0 = 0x88888888`，`SS1 = 0x8`，受 PLM 保护）。
- `dyn_bar1_p2p=1` *（默认）* — 在 GSP-RM 注册表中启用 Dynamic BAR1 P2P（`RMDynBar1P2PEnable=1` + `RMDisableFeatureDisablement=1` + `RMForceP2PType=2`），同时设置 `EnableResizableBar=1`。
- `unpriv_profiling=1` *（默认）* — 允许非 root 用户空间的 CUPTI / `ncu` / `nsys` 硬件性能计数器（`RMRestrictProfilingToAdminUsers=0`）。
- `disable_ecc=0` *（需显式启用）* — 跨 RMAPI、UVM 和 GSP-RM 的零重启动态 ECC 禁用切换，无需刷写 InfoROM。
- `live_pci_irq=1` *（默认）* — 为 PFIFO、PGRAPH、PMU、THERM 和 HUB/MMU 启用带风暴防护的硬件 MSI-X/PCI IRQ 服务（`live_pci_irq=0` 可禁用）。
- `enable_resizable_bar=1` *（默认）* — 自动将 BAR1 扩展到支持的最大 ReBAR 窗口。
- `force_p2p=0x11` *（默认）* — 启用 PCIe P2P Read+Write（`0x211` 可选择启用 PCIe P2P Atomics）。
- `gsp_abi=620` *（默认）* — 为 Turing–Blackwell–Rubin 选择 GSP-RM `620.70.06` / `620.73.04` MCTP+NVDM 帧格式（`580` 用于 `580.178.04` 兼容）；与 `driver_version=580.178.04` 无关（后者设置用户空间 NVML/`libcuda` 版本字符串 —— 在 620 用户空间主机上传入例如 `driver_version=620.73.04`）。
- `system_memory_pool_retain_mb=0` *（默认）* — 在客户端关闭时裁剪缓存的系统内存页面，使 `MemAvailable` 保持准确。

> ### Live /sys/class/hwmon Telemetry & Runtime Clock Tuning

### 实时 /sys/class/hwmon 遥测与运行时时钟调优

> Every GPU exposes a native Linux `hwmon` sensor node (`name = nvdriver`) readable by `lm-sensors`, `btop`, `nvtop`, and Prometheus `node_exporter`, and GV100 clocks can be adjusted live without reloading `nvidia_rs.ko`:

每张 GPU 暴露了原生 Linux `hwmon` 传感器节点 (`name = nvdriver`)，可被 `lm-sensors`、`btop`、`nvtop` 以及 Prometheus `node_exporter` 读取，GV100 时钟可以实时调整，无需重新加载 `nvidia_rs.ko`：

```
# Read live per-GPU sensors directly from sysfs (no libnvidia-ml.so required)
for h in /sys/class/hwmon/hwmon*; do
  [ "$(cat "$h/name" 2>/dev/null)" = "nvdriver" ] && \
    echo "$h: $(( $(cat $h/temp1_input)/1000 ))C $(( $(cat $h/power1_average)/1000000 ))W gpc=$(cat $h/gpc_clock_mhz)MHz mem=$(cat $h/mem_clock_mhz)MHz util=$(cat $h/gpu_util_pct)%"
done

> # Dynamically tune GV100 GPC NAFLL clock live (takes effect within 1 s, no reload)
> echo 160 | sudo tee /sys/module/nvidia_rs/parameters/v100_p0_gpc_ndiv   # 1200 MHz
> echo 172 | sudo tee /sys/module/nvidia_rs/parameters/v100_p0_gpc_ndiv   # 1290 MHz
> ```

```bash
# 实时动态调校 GV100 GPC NAFLL 时钟（1 s 内生效，无需重载）
echo 160 | sudo tee /sys/module/nvidia_rs/parameters/v100_p0_gpc_ndiv   # 1200 MHz
echo 172 | sudo tee /sys/module/nvidia_rs/parameters/v100_p0_gpc_ndiv   # 1290 MHz
```

> ### Safe Live Testing in a Disposable VFIO VM

### 在一次性 VFIO VM 中进行安全实时测试

```
# Single-GPU CUDA Parity Suite v19 on a VFIO-bound Tesla V100
sudo python3 tools/vm/run_vfio_guest.py --bdf 0000:b3:00.0 --driver rust
```

> ---

你没有提供需要翻译的英文原文，请把内容发给我。

> ## 580.178.04 Subsystem Parity & Kernel Module Suite

## 580.178.04 子系统对称性与内核模块套件

> `nvdriver` ships **4 standalone Linux kernel modules** (`nvidia_rs.ko` with integrated UVM, `nvidia_rs_modeset.ko`, `nvidia_rs_drm.ko`, and `nvidia_rs_peermem.ko`) with **100% Linux UVM ioctl parity (`73/73`)**, **2,096/2,096 RM controls dispatched**, and **899 passing Rust unit/oracle tests**:

` `nvdriver` 提供 **4 独立的 Linux kernel modules** ( `nvidia_rs.ko` 其中集成 UVM, `nvidia_rs_modeset.ko`, `nvidia_rs_drm.ko`, 和 `nvidia_rs_peermem.ko` ) 与 **100% Linux UVM ioctl parity (`73/73`)**， **2,096/2,096 RM controls 已分发**，**899 通过 Rust unit/oracle tests**:

> | Domain | Ported Subsystems (`src/nvidia/src/` & `kernel-open/`) |
> | --- | --- |
> | **Compute, Scheduling & Sync** | `CILP` / `GFXP` preemption (`cilp_preempt.rs`), Persisting L2 `EVICT_LAST` (`l2_cache.rs`), Explicit Sync `dma_fence` timelines `0x00da` (`sync_timeline.rs`), NVIDIA MPS (`UVM_REGISTER_MPS_*`), Async CE VRAM/ECC Scrubber (`mem_scrub.rs`) |
> | **Memory, UVM & P2P** | 100% Linux UVM ioctls (`73/73`), Linux HMM / SVA-ATS (`uvm/hmm.rs`), Thrashing/Prefetch heuristics (`uvm/perf_heuristics.rs`), Access Counter Notify Buffer `0xc365`, Native `dma-buf` P2PDMA (`NV_ESC_EXPORT_TO_DMABUF_FD`), `nvidia_rs_peermem.ko` |
> | **Telemetry, Debug & Reliability** | HWPM (`0x90cc`/`0xb0cc`/`0xb1cc`/`0xb2cc`) & `cuda-gdb` (`0x83de`/`0x83df`) + 13 `UVM_TOOLS_*` ioctls, SPI/PROM InfoROM (`inforom_spi.rs`), ECC Poison Xid 94/95 containment (`ecc_poison.rs`), RC Watchdog (`rc_watchdog.rs`), FECS Ctxsw Timeout Dump (`ctxsw_dump.rs`), GSP CrashCat decoder (`crashcat.rs`), stock `NVRM: Xid` logs, full `/proc/driver/nvidia/` tree |
> | **Power, Thermals & Interconnect** | Full PMU task stack `VFE→THERM→VOLT→CLK→PMGR→PERF` (`pmu_task_stack.rs`), LPWR `GR-PG`/`MSCG`/`ELPG` (`lpwr_pg.rs`), RTD3 & S3 VRAM preservation (`rtd3_pm.rs`), Fan 2.0/3.0 PWM (`fan_cooler.rs`), PCIe Gen1–5 & ASPM (`pcie_bif.rs`), NVLink 2.0 telemetry (`nvlink_telemetry.rs`), NVLink-C2C (`nvlink_c2c.rs`), NVSwitch/NVLS Multicast `0x00fd` (`nvls_multicast.rs`) |
> | **Display, Media & Datacenter** | `nvidia_rs_drm.ko` (GEM/PRIME/KMS `/dev/dri/renderD*`), `nvidia_rs_modeset.ko` (`/dev/nvidia-rs-modeset`), EDID/vblank (`display_kms.rs`), DP AUX/DPCD (`dp_aux.rs`), VRR/G-Sync (`vrr_gsync.rs`), HDCP 1.x/2.2 (`hdcp.rs`), ACPI NBCI mux (`acpi_nbci.rs`), Video Falcons `NVDEC`/`NVENC`/`SEC2` (`video_falcon.rs`), `OFA`/`NVJPG` (`ofa_nvjpg.rs`), MIG `0xc637`/`0xc638` & IMEX (`mig_fabric.rs`), SR-IOV/vGPU `0xa080`–`0xa084` (`sriov_vgpu.rs`), Live GSP-RM queue/LIBOS/CC (`gsp_live.rs`) |

| 领域 | 移植的子系统 (`src/nvidia/src/` & `kernel-open/`) |
| --- | --- |
| **计算、调度与同步** | `CILP` / `GFXP` 抢占 (`cilp_preempt.rs`), 持久化 L2 `EVICT_LAST` (`l2_cache.rs`), 显式同步 `dma_fence` 时间线 `0x00da` (`sync_timeline.rs`), NVIDIA MPS (`UVM_REGISTER_MPS_*`), 异步 CE VRAM/ECC 清除器 (`mem_scrub.rs`) |
| **内存、UVM 与 P2P** | 100% Linux UVM ioctls (`73/73`), Linux HMM / SVA-ATS (`uvm/hmm.rs`), 抖动/预取启发式 (`uvm/perf_heuristics.rs`), 访问计数器通知缓冲区 `0xc365`, 原生 `dma-buf` P2PDMA (`NV_ESC_EXPORT_TO_DMABUF_FD`), `nvidia_rs_peermem.ko` |
| **遥测、调试与可靠性** | HWPM (`0x90cc`/`0xb0cc`/`0xb1cc`/`0xb2cc`) & `cuda-gdb` (`0x83de`/`0x83df`) + 13 `UVM_TOOLS_*` ioctls, SPI/PROM InfoROM (`inforom_spi.rs`), ECC 毒性 Xid 94/95 限制 (`ecc_poison.rs`), RC 看门狗 (`rc_watchdog.rs`), FECS Ctxsw 超时转储 (`ctxsw_dump.rs`), GSP CrashCat 解码器 (`crashcat.rs`), 原生 `NVRM: Xid` 日志, 完整 `/proc/driver/nvidia/` 树 |
| **电源、热管理与互连** | 完整 PMU 任务栈 `VFE→THERM→VOLT→CLK→PMGR→PERF` (`pmu_task_stack.rs`), LPWR `GR-PG`/`MSCG`/`ELPG` (`lpwr_pg.rs`), RTD3 & S3 VRAM 保留 (`rtd3_pm.rs`), 风扇 2.0/3.0 PWM (`fan_cooler.rs`), PCIe Gen1–5 & ASPM (`pcie_bif.rs`), NVLink 2.0 遥测 (`nvlink_telemetry.rs`), NVLink-C2C (`nvlink_c2c.rs`), NVSwitch/NVLS 组播 `0x00fd` (`nvls_multicast.rs`) |
| **显示、媒体与数据中心** | `nvidia_rs_drm.ko` (GEM/PRIME/KMS `/dev/dri/renderD*`), `nvidia_rs_modeset.ko` (`/dev/nvidia-rs-modeset`), EDID/vblank (`display_kms.rs`), DP AUX/DPCD (`dp_aux.rs`), VRR/G-Sync (`vrr_gsync.rs`), HDCP 1.x/2.2 (`hdcp.rs`), ACPI NBCI 复用器 (`acpi_nbci.rs`), 视频 Falcons `NVDEC`/`NVENC`/`SEC2` (`video_falcon.rs`), `OFA`/`NVJPG` (`ofa_nvjpg.rs`), MIG `0xc637`/`0xc638` & IMEX (`mig_fabric.rs`), SR-IOV/vGPU `0xa080`–`0xa084` (`sriov_vgpu.rs`), 实时 GSP-RM 队列/LIBOS/CC (`gsp_live.rs`) |

> ---

请提供需要翻译的英文技术文档内容。

> ## Documentation & Deep Dives

## 文档与深度解析

> - **[docs/PARITY\_AND\_UNLOCKS.md](https://github.com/QuixiAI/nvdriver/blob/master/docs/PARITY_AND_UNLOCKS.md)** — Full 43-GPU architecture matrix, verified workload & digest parity table, and complete NVIDIA artificial-restrictions unlock reference.
> - **[docs/blog-nvidia-artificial-restrictions.md](https://github.com/QuixiAI/nvdriver/blob/master/docs/blog-nvidia-artificial-restrictions.md)** — Deep-dive write-up on the software locks discovered in NVIDIA's closed driver.
> - **[reports/nvidia-580-artificial-restrictions-rea.md](https://github.com/QuixiAI/nvdriver/blob/master/reports/nvidia-580-artificial-restrictions-rea.md)** — Full reverse-engineering notes, disassembly, `.rodata` tables, and struct offsets.
> - **[HANDOFF.md](https://github.com/QuixiAI/nvdriver/blob/master/HANDOFF.md)** — Detailed engineering log and verified artifact digests.

- **[docs/PARITY_AND_UNLOCKS.md](https://github.com/QuixiAI/nvdriver/blob/master/docs/PARITY_AND_UNLOCKS.md)** — 完整 43 GPU 架构矩阵，经过验证的工作负载与摘要校验对照表，以及完整的 NVIDIA 人为限制解锁参考。
- **[docs/blog-nvidia-artificial-restrictions.md](https://github.com/QuixiAI/nvdriver/blob/master/docs/blog-nvidia-artificial-restrictions.md)** — 对 NVIDIA 闭源驱动程序中发现的软件锁的深度分析文章。
- **[reports/nvidia-580-artificial-restrictions-rea.md](https://github.com/QuixiAI/nvdriver/blob/master/reports/nvidia-580-artificial-restrictions-rea.md)** — 完整的逆向工程笔记、反汇编、`.rodata` 表格和结构体偏移量。
- **[HANDOFF.md](https://github.com/QuixiAI/nvdriver/blob/master/HANDOFF.md)** — 详细的工程日志和经过验证的工件摘要。

> ---

请提供需要翻译的英文原文。

> ## Repository Layout

## 仓库结构

```
.
├── src/nvidia/
│   ├── abi/                  # Stable C/Rust ABI definitions (nv_rs_abi)
│   ├── src/                  # Core #![no_std] Rust driver (nv_rs_core): gpu, mmu, fifo, rmapi, uvm
│   └── kernel/               # Linux kernel FFI & live GV100/GSP bring-up (nv_rs_kernel)
├── kernel-open/
│   ├── nvidia/               # Minimal Linux PCI/chardev/DMA/hwmon/dmabuf C shim -> nvidia_rs.ko
│   ├── nvidia-modeset/       # Standalone /dev/nvidia-rs-modeset module -> nvidia_rs_modeset.ko
│   ├── nvidia-drm/           # Standalone Linux DRM GEM/PRIME/KMS module -> nvidia_rs_drm.ko
│   ├── nvidia-peermem/       # Standalone GPUDirect RDMA peermem bridge -> nvidia_rs_peermem.ko
│   ├── uvm_bridge/           # 76-symbol CONFIG_MODVERSIONS bridge -> nvidia_rs_uvm_bridge.ko
│   └── modeset_bridge/       # nvidia_get_rm_ops bridge -> nvidia_rs_modeset_bridge.ko
├── docs/                     # Parity/unlock tables & technical write-ups
├── tools/                    # Validation gate, Unicorn binary oracles, VFIO VM harness & parity suites
├── dkms.conf                 # DKMS packaging for automatic rebuilds across kernel upgrades
└── install.sh                # Installer with Secure Boot MOK signing support
```

> ---

（无内容可翻译，已按规则仅输出本应有的正文部分，实为空）

> ## Known Limitations & Roadmap

## 已知限制与路线图

> - **GV100 Dynamic V/F Above 1290 MHz:** Raising `NV_THERM_VID0_PWM_1` (`0x20344`, Priv Level 3) above VBIOS boot voltage (`~0.72 V`) for `1425–1530 MHz` across all silicon bins requires full PMU `VFE` + `THERM` + `CLK` + `VOLT` prerequisite bring-up. Until complete, `nvidia_rs.ko` safely caps GPC to `1290 MHz` by default whenever voltage scaling is inactive.
> - **Non-Volta & Display-Attached Silicon:** Maxwell, Pascal, and Turing–Blackwell–Rubin GSP-RM/Display HALs are implemented and verified offline (`119/119` `mock_gv100_diff.py` + `19/19` `oracle_gsp_620.py`), but have not yet been validated on physical non-Volta or display-attached GPUs.
> - **Discrete PCIe GPUs Only (x86\_64 & ARM64):** Tegra integrated SoCs (Jetson Orin / Thor) are not supported.

- **1290 MHz 以上动态 V/F：** 对于所有硅片分档，在 `1425–1530 MHz` 下将 `NV_THERM_VID0_PWM_1`（`0x20344`，Priv Level 3）提升至 VBIOS 启动电压（`~0.72 V`）以上，需要完成完整的 PMU `VFE` + `THERM` + `CLK` + `VOLT` 前置 bring-up。在完成之前，只要电压调节未激活，`nvidia_rs.ko` 默认会将 GPC 安全限制在 `1290 MHz`。
- **非 Volta 与连接显示器的芯片：** Maxwell、Pascal 以及 Turing–Blackwell–Rubin 的 GSP-RM/Display HAL 已实现并完成离线验证（`119/119` `mock_gv100_diff.py` + `19/19` `oracle_gsp_620.py`），但尚未在物理非 Volta 或连接显示器的 GPU 上验证。
- **仅限独立 PCIe GPU（x86\_64 与 ARM64）：** 不支持 Tegra 集成 SoC（Jetson Orin / Thor）。

> ---

（未提供需要翻译的英文原文，请补充）

> ## Credits & Acknowledgments

## 贡献与致谢

> - **[arikamidotnet](https://github.com/arikamidotnet)** & **[FBR-ROM/FBR-RAM-Downloader](https://github.com/FBR-ROM/FBR-RAM-Downloader)** (MIT): Live GV100 / Tesla V100 HBM2 memory-clock unlock (`0x98BC98` multicast HBMPLL coefficient programming, `PMC_BOOT_0` canary, PRI-ring write-only safety window, 16-partition lock + readback verification, and 36-bit hardware DRAM cycle-counter metering), along with the upstream research it credits (`cmpunlocker`, `170tune`, `CMP100-210`).
> - **[Zagitta/gpu-unlock](https://github.com/Zagitta/gpu-unlock)** & **[JustAResearcher/gpu-unlock-ada](https://github.com/JustAResearcher/gpu-unlock-ada)**: Ada Lovelace (`AD10x`) pre-GSP SM Speed-Select (`SS0`/`SS1`) FP32-accumulate Tensor Core unlock research.
> - **[Cinderella-Man/geforce-dynbar1-p2p](https://github.com/Cinderella-Man/geforce-dynbar1-p2p)** & **[tinygrad/open-gpu-kernel-modules](https://github.com/tinygrad/open-gpu-kernel-modules)**: Consumer GeForce Dynamic BAR1 P2P (`RMDynBar1P2PEnable`) & P2P unlock research.
> - **[us4us/nvidia-open-gpu-kernel-modules](https://github.com/us4us/nvidia-open-gpu-kernel-modules)** & **[scottjg/nvidia-armsbc](https://github.com/scottjg/nvidia-armsbc)**: Mainline Linux `dma-buf` / P2PDMA export and non-coherent ARM64 SBC PCIe support inspiration.

- **[arikamidotnet](https://github.com/arikamidotnet)** & **[FBR-ROM/FBR-RAM-Downloader](https://github.com/FBR-ROM/FBR-RAM-Downloader)** (MIT): Live GV100 / Tesla V100 HBM2 memory-clock 解锁 (`0x98BC98` 多播 HBMPLL 系数编程, `PMC_BOOT_0` canary, PRI-ring 只写安全窗口, 16 分区锁 + 读取验证, and 36 位硬件 DRAM 循环计数器计数), 此外还包括它引用的上游研究 (`cmpunlocker`, `170tune`, `CMP100-210`)。

- **[Zagitta/gpu-unlock](https://github.com/Zagitta/gpu-unlock)** & **[JustAResearcher/gpu-unlock-ada](https://github.com/JustAResearcher/gpu-unlock-ada)**: Ada Lovelace (`AD10x`) pre-GSP SM Speed-Select (`SS0`/`SS1`) FP32-accumulate Tensor Core 解锁研究。

- **[Cinderella-Man/geforce-dynbar1-p2p](https://github.com/Cinderella-Man/geforce-dynbar1-p2p)** & **[tinygrad/open-gpu-kernel-modules](https://github.com/tinygrad/open-gpu-kernel-modules)**: Consumer GeForce Dynamic BAR1 P2P (`RMDynBar1P2PEnable`) 与 P2P 解锁研究。

- **[us4us/nvidia-open-gpu-kernel-modules](https://github.com/us4us/nvidia-open-gpu-kernel-modules)** & **[scottjg/nvidia-armsbc](https://github.com/scottjg/nvidia-armsbc)**: 主线 Linux `dma-buf` / P2PDMA 导出以及非同步 ARM64 SBC PCIe 支持的灵感。

> ---

（无内容可翻译）

> [

您提供的消息似乎不完整，只包含一个左方括号 `[`，没有可翻译的正文内容。请提供完整的英文原文，我会直接为您翻译。

![Star History Chart](https://camo.githubusercontent.com/f69673e0de898060fd2c4cf2e4ba62b2aeccf038ac02c2a1719b9c9dcb13db8f/68747470733a2f2f6170692e737461722d686973746f72792e636f6d2f7376673f7265706f733d517569786941492f6e7664726976657226747970653d44617465)

> ](https://www.star-history.com/#QuixiAI/nvdriver&Date)

](https://www.star-history.com/#QuixiAI/nvdriver&Date)
