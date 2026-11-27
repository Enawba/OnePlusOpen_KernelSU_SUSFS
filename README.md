<div align="center">

# OnePlus Open KernelSU + SUSFS

[![Device](https://img.shields.io/badge/Device-OnePlus%20Open%20(SM8550)-red)](https://github.com/Enawba/OnePlusOpen_KernelSU_SUSFS)
[![KernelSU-Next](https://img.shields.io/badge/KernelSU_Next-Supported-green)](https://kernelsu-next.github.io/webpage/)
[![KernelSU](https://img.shields.io/badge/KernelSU-Supported-green)](https://kernelsu.org/)
[![SUSFS](https://img.shields.io/badge/SUSFS-Integrated-orange?logo=gitlab)](https://gitlab.com/simonpunk/susfs4ksu)
[![Releases](https://img.shields.io/github/v/release/Enawba/OnePlusOpen_KernelSU_SUSFS?label=Latest%20Release)](https://github.com/Enawba/OnePlusOpen_KernelSU_SUSFS/releases)

</div>

---

## ⚠️ Disclaimer

Flashing a custom kernel carries a risk of bootloops or data loss. Please make sure to:
- 💾 Back up your data and your stock `boot.img` / `init_boot.img` before flashing
- 🧠 Understand how to restore stock boot images via `fastboot` if needed
- By flashing this kernel, **YOU** are choosing to make these modifications and assume full responsibility.

<div align="center">

# **🚨 Proceed at your own risk!**

</div>

---

## 📱 Device Information & Compatibility

This repository builds **OnePlus Open** GKI AnyKernel3 packages (**OPEN-SUSFS Kernel** by [Enawba](https://github.com/Enawba)) based on OnePlus Official Sources (`OnePlusOSS`), with the ColorOS 17 kernel tree maintained at [Enawba/android_kernel_common_oneplus_sm8550](https://github.com/Enawba/android_kernel_common_oneplus_sm8550).

| Property | Value |
|---|---|
| **Device** | OnePlus Open |
| **Supported Models** | `CPH2551` |
| **SoC / Platform** | Qualcomm Snapdragon 8 Gen 2 (`SM8550` / `kalama`) |
| **Kernel KMI** | `android13-5.15` |
| **Supported ROMs** | Stock ColorOS 17 (5.15.197), ColorOS / OxygenOS 16 (5.15.180) |
| **Kernel `uname`** | `<kernel>-android13-OPEN-SUSFS` |

### Supported Kernel Versions

> **Note:** OnePlus has discontinued OxygenOS. From version 17 onward the stock firmware is **ColorOS 17**, and all builds here target ColorOS 17 going forward.

| Build target | ROM | Kernel Version | Source Tree |
|---|---|---|---|
| `OPEN-COS17-5.15.197` (default) | ColorOS 17 | `android13-5.15.197` | [Enawba/android_kernel_common_oneplus_sm8550](https://github.com/Enawba/android_kernel_common_oneplus_sm8550/tree/oneplus/sm8550_c_17.0.0_oneplus_open) *(5.15.180 → 5.15.197 merge from the OnePlus 11 / 12R `android13-5.15-2026-03` tree)* |
| `OPEN-COS16-5.15.180` | ColorOS / OxygenOS 16 | `android13-5.15.180` | `OnePlusOSS/android_kernel_common_oneplus_sm8550` (`oneplus/sm8550_b_16.0.0_oneplus_open`) |

> **Note:** Always verify your running kernel (`uname -r`) matches the target ZIP version before flashing. Do not flash an older kernel sublevel than your installed firmware.

> **First run:** enable `mirror_toolchains` on the first workflow run in this repo so the `toolchain-cache` release gets populated.

---

## 🔗 Additional Resources

- 🏠 [Project Repository](https://github.com/Enawba/OnePlusOpen_KernelSU_SUSFS)
- 📝 [Changelog](CHANGELOG.md)
- 📦 [Releases (AnyKernel3 ZIPs)](https://github.com/Enawba/OnePlusOpen_KernelSU_SUSFS/releases)
- 🐺 [WildKernels OnePlus_KernelSU_SUSFS (original project)](https://github.com/WildKernels/OnePlus_KernelSU_SUSFS) · [WildKernels Kernel Patches](https://github.com/WildKernels/kernel_patches)
- 🌿 [COS 17 Kernel Source (5.15.197)](https://github.com/Enawba/android_kernel_common_oneplus_sm8550/tree/oneplus/sm8550_c_17.0.0_oneplus_open)
- ⚡ [Kernel Flasher](https://github.com/fatalcoder524/KernelFlasher)
- 🔧 [KernelSU-Next Manager](https://github.com/KernelSU-Next/KernelSU-Next/releases) / [KernelSU Manager](https://github.com/tiann/KernelSU/releases)
- 🥷 [SUSFS Userspace Module](https://github.com/sidex15/ksu_module_susfs/releases)

---

## ✨ Features

- 🔐 **KernelSU / KernelSU-Next**: Kernel-mode root solution for Android GKI devices
- 🥷 **SUSFS**: Integrated `susfs4ksu` kernel patches for mount, path, kstat, uname, cmdline, and memory-map hiding, plus ADB JDWP socket hiding
- 🛡️ **BBG (Baseband Guard)**: LSM-based security protecting critical device partitions
- 🖧 **BBRv1 & BBRv3**: Improved TCP congestion control
- 🚦 **CAKE & PIE qdisc Support**: Better network schedulers
- ✅ **Thin LTO**: Link Time Optimization enabled
- ✅ **MLGO**: Machine Learning-Guided Optimization (`-mllvm -regalloc-enable-advisor=release`), applied only when the toolchain's Clang supports it (the stock OnePlus Open Clang `r450784e` may not)
- 🚀 **Optimisation Patches**: Memory, I/O, CPU scheduler, and network tunings
- 🌐 **TTL Target Support**: Network packet TTL/HL modification
- 🧱 **IP Set & IPv6 NAT Support**: Advanced firewall and IPv6 NAT capabilities
- ⚡️ **TMPFS XATTR / POSIX ACL**: Extended tmpfs support for meta-modules and Mountify
- </> **Unicode Bypass Fix**: Mitigates path traversal detections using non-printable Unicode codepoints
- 🖥️ **Droidspaces Support**: Portable Linux container support
- 🔃 **NTSync**: Low-latency Windows NT synchronization primitives
- 🔌 **Faster SDP charging**: Allow 900 mA instead of 500 mA on USB data (SDP) ports when the host port supports 900 mA (USB 3.0)

---

## 📋 Installation Instructions

### Prerequisites
- Unlocked bootloader on your **OnePlus Open**
- Stock `boot.img` / `init_boot.img` backed up for your exact current ColorOS build
- Existing root access (Magisk / KernelSU / APatch) to flash via Kernel Flasher

### Steps (via Kernel Flasher)
1. Download the matching `AK3_OP-OPEN_*.zip` for your Android & kernel version from [Releases](https://github.com/Enawba/OnePlusOpen_KernelSU_SUSFS/releases).
2. If migrating from another root method:
   - **Magisk:** Perform a complete Magisk uninstall **after** flashing the AnyKernel3 ZIP.
   - **KernelSU LKM (`init_boot`/`boot` patched):** Restore stock `init_boot.img` / `boot.img` first so LKM does not conflict with GKI KernelSU.
   - **APatch:** Clean up `/data/adb` leftovers **after** flashing the AnyKernel3 ZIP.
3. Flash the AnyKernel3 ZIP to your active slot using [Kernel Flasher](https://github.com/fatalcoder524/KernelFlasher/releases).
4. Install the matching [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next/releases) (or [KernelSU](https://github.com/tiann/KernelSU/releases)) Manager APK and flash [sidex15/ksu_module_susfs](https://github.com/sidex15/ksu_module_susfs/releases) inside the manager.
5. Reboot and verify `uname -r` and root status.

---

## 🌟 Credits

**OPEN-SUSFS Kernel** is built and maintained by **[Enawba](https://github.com/Enawba)** — [Enawba/OnePlusOpen_KernelSU_SUSFS](https://github.com/Enawba/OnePlusOpen_KernelSU_SUSFS).

This project is based on **[WildKernels/OnePlus_KernelSU_SUSFS](https://github.com/WildKernels/OnePlus_KernelSU_SUSFS)** by **fatalcoder524 and the WildKernels contributors**. The build framework, CI workflows, compatibility layer, kernel patches ([WildKernels/kernel_patches](https://github.com/WildKernels/kernel_patches)) and the AnyKernel3 installer ([WildKernels/AnyKernel3](https://github.com/WildKernels/AnyKernel3)) all come from their work. Huge thanks to them.

<div align="center">

| 🔧 **Project** | 👨‍💻 **Developer / Maintainer** | 🔗 **Link** |
|:---------------:|:----------------:|:-----------:|
| **OPEN-SUSFS Kernel** | Enawba | [![GitHub](https://img.shields.io/badge/GitHub-Enawba-blue?style=flat-square&logo=github)](https://github.com/Enawba/OnePlusOpen_KernelSU_SUSFS) |
| **COS 17 Kernel Source** | Enawba | [![GitHub](https://img.shields.io/badge/GitHub-sm8550__kernel-blue?style=flat-square&logo=github)](https://github.com/Enawba/android_kernel_common_oneplus_sm8550) |
| **WildKernels (original project)** | fatalcoder524 & contributors | [![GitHub](https://img.shields.io/badge/GitHub-WildKernels-blue?style=flat-square&logo=github)](https://github.com/WildKernels/OnePlus_KernelSU_SUSFS) |
| **Kernel Patches** | WildKernels | [![GitHub](https://img.shields.io/badge/GitHub-kernel__patches-blue?style=flat-square&logo=github)](https://github.com/WildKernels/kernel_patches) |
| **AnyKernel3 (fork)** | WildKernels | [![GitHub](https://img.shields.io/badge/GitHub-AnyKernel3-blue?style=flat-square&logo=github)](https://github.com/WildKernels/AnyKernel3) |
| **KernelSU** | tiann | [![GitHub](https://img.shields.io/badge/GitHub-tiann-blue?style=flat-square&logo=github)](https://github.com/tiann/KernelSU) |
| **KernelSU-Next** | rifsxd | [![GitHub](https://img.shields.io/badge/GitHub-rifsxd-blue?style=flat-square&logo=github)](https://github.com/KernelSU-Next/KernelSU-Next) |
| **Magic-KSU** | 5ec1cff | [![GitHub](https://img.shields.io/badge/GitHub-5ec1cff-blue?style=flat-square&logo=github)](https://github.com/5ec1cff/KernelSU) |
| **SUSFS** | simonpunk | [![GitLab](https://img.shields.io/badge/GitLab-simonpunk-orange?style=flat-square&logo=gitlab)](https://gitlab.com/simonpunk/susfs4ksu.git) |
| **SUSFS Module** | sidex15 | [![GitHub](https://img.shields.io/badge/GitHub-sidex15-blue?style=flat-square&logo=github)](https://github.com/sidex15/ksu_module_susfs) |
| **AnyKernel3** | osm0sis | [![GitHub](https://img.shields.io/badge/GitHub-osm0sis-blue?style=flat-square&logo=github)](https://github.com/osm0sis/AnyKernel3) |
| **Baseband Guard** | vc-teahouse | [![GitHub](https://img.shields.io/badge/GitHub-vc--teahouse-blue?style=flat-square&logo=github)](https://github.com/vc-teahouse/Baseband-guard.git) |
| **Droidspaces** | ravindu644 | [![GitHub](https://img.shields.io/badge/GitHub-ravindu644-blue?style=flat-square&logo=github)](https://github.com/ravindu644/Droidspaces-OSS.git) |
| **OnePlus Kernel Source** | OnePlusOSS | [![GitHub](https://img.shields.io/badge/GitHub-OnePlusOSS-blue?style=flat-square&logo=github)](https://github.com/OnePlusOSS) |

</div>

---

## 💬 Support

If you encounter any issues specific to these OnePlus Open builds, open an issue in [Enawba/OnePlusOpen_KernelSU_SUSFS](https://github.com/Enawba/OnePlusOpen_KernelSU_SUSFS/issues).
