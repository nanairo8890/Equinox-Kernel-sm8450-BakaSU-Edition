<div align="center">

<img src="bakasu-edition-banner.webp" alt="Equinox BakaSU Edition by Nanairo8890" width="100%">

# Equinox BakaSU Edition by Nanairo8890

**POCO F5 Pro / Redmi K60** · `mondrian` · Snapdragon 8+ Gen 1 · **MistOS 5.1 Beta**

**Developer:** [LF52406](https://github.com/LF52406) · **[Download builds](../../releases)**

</div>

---

> [!NOTE]
> **This repository is the BakaSU edition of Equinox**, made by **Nanairo** with
> LF52406's permission. It is Equinox 5.10.269 as released, with these changes:
>
> - **[BakaSU](https://github.com/Baka-SU/BakaSU)** (formerly ReSukiSU, a fork of [KernelSU](https://github.com/tiann/KernelSU)) instead of KernelSU-Next, as the `KernelSU/` submodule at `5a0e8dd` (`v1.0.0`, version 35341), built into the kernel with BakaSU's SUSFS Inline Hook method. Use the **BakaSU manager** from the release (`BakaSU_v1.0.0_35341-arm64-v8a-release.apk`, package `com.resukisu.resukisu`, built by BakaSU's CI from the same commit) or a newer one: the kernel trusts the official BakaSU manager signature, which is built into BakaSU. BakaSU uses UAPI 6.
> - **SUSFS v2.4.0** from [simonpunk's](https://gitlab.com/simonpunk/susfs4ksu) `gki-android12-5.10` branch at `fecbf96`, through BakaSU's SUSFS support.
> - **BBR** as the default TCP congestion control.
> - **[NoMount](https://github.com/maxsteeel/nomount) v2.4.1** by maxsteeel built in (`fs/nomount`), which includes deref3046's fix. BakaSU has no built-in NoMount backend, so use it with the **official NoMount metamodule** (v2.4.1), which detects the built-in driver and does not load its own module. Processes that BakaSU/SUSFS umount modules for see the stock filesystem, and NoMount is hidden from `/sys/module` and `/proc/kallsyms`.
> - **Extra `/proc/kallsyms` hiding**: BakaSU exports many driver symbols whose names do not start with the usual KernelSU/SUSFS prefixes, so SUSFS's filter left them visible. The filter now also hides those, each prefix checked against a clean Equinox build and against the vendor modules of MistOS 20261025 and Infinity-X 4.1, so only the root driver's own symbols are hidden.
>
> Everything else, DroidSpaces included, is LF52406's work, described below. The official Equinox
> builds are at [LF52406/Equinox-Kernel-sm8450](https://github.com/LF52406/Equinox-Kernel-sm8450).
> The same kernel with FinaSU instead of BakaSU is the [Equinox FinaSU Edition](https://github.com/nanairo8890/Equinox-Kernel-sm8450-FinaSU-Edition).
> Report problems with this edition to Nanairo8890, not to LF52406 or the BakaSU developers.
>
> Build: `CLANG_DIR=/path/to/clang/bin scripts/equinox/build-bakasu.sh`, then `scripts/equinox/package-bakasu.sh` · Changes: [release notes](scripts/equinox/release-notes/5.10.269-bakasu-2.6.0.md) · Changelog: [English](CHANGELOG.en.txt) · [Español](CHANGELOG.es.txt) · [Português (Brasil)](CHANGELOG.pt-BR.txt) · [Русский](CHANGELOG.ru.txt)

---

## Current Build

| Component | Current |
|:--|:--|
| **Version** | `2.6.0` |
| **Linux** | `5.10.269-Nanairo-BakaSU` |
| **Compatibility** | MistOS and the AOSP ROMs listed in [Other AOSP ROMs](#other-aosp-roms); MistOS 5.2 Stable 20261129 checked by vendor module CRCs; 2.6.0, 2.5.9, 2.5.8 and 2.5.7 not booted on a phone yet |
| **BakaSU** | `v1.0.0` (35341), built in · SUSFS Inline hooks |
| **SUSFS** | `2.4.0` (`fecbf96`) |
| **NoMount** | `v2.4.1` built in · with the NoMount metamodule |
| **DroidSpaces** | Supported |
| **TCP** | BBR default · CUBIC available |
| **Toolchain** | AOSP Clang `23.0.1` (r614150) |
| **Build** | ThinLTO · Clang CFI · MODVERSIONS |
| **KMI** | Verified against clean Equinox 5.10.269 |

---

## Features

| Group | Included |
|:--|:--|
| **Root & hiding** | BakaSU integration · SUSFS · extra `/proc/kallsyms` hiding |
| **Containers** | DroidSpaces · PID namespaces · IPC / SYSVIPC |
| **Networking** | TCP BBR · runtime congestion-control switching |
| **Device** | mondrian production config · Goodix touch stability fixes |
| **Packaging** | Verified AnyKernel3 release package · vendor module check before flashing |

---

## Latest Changes

### 2.6.0

- NoMount updated from v2.4.0 to v2.4.1 (`76dd549`, driver version 24, count 900): reworked and faster directory listing, up-to-date sizes for virtual files, and fixes for overlay, tmpfs and per-UID rules; update the NoMount metamodule to v2.4.1 too
- SUSFS updated to the latest fixes of `gki-android12-5.10` (`fecbf96`, still v2.4.0): apps with root permission always see the hidden paths
- Same BakaSU v1.0.0 (35341), manager, BBR, DroidSpaces and installer

### 2.5.9

- BakaSU updated from `dca70aef` (v4.2.0-rc3, 35307) to v1.0.0 (`5a0e8dd`, version 35341), BakaSU's first release; use the BakaSU 35341 manager
- Flash the new kernel together with the new manager
- Same SUSFS (`cfa08c38`), NoMount v2.4.0, BBR, DroidSpaces and installer

### 2.5.8

- NoMount updated from v2.3.1 to v2.4.0 (`950d2ca`, driver version 24, count 875); update the NoMount metamodule to v2.4.0 too
- SUSFS updated from `6205b1e` to the latest v2.4.0 of `gki-android12-5.10` (`cfa08c38`); the edition's `/proc/kallsyms` hiding is kept
- Same BakaSU `dca70aef` (35307), manager, BBR, DroidSpaces and installer
- Not booted on a phone yet

### 2.5.7

- BakaSU updated from `ed3c9830` to `dca70aef` (v4.2.0-rc3, version 35307); use the 35307 manager
- The kernel part of BakaSU did not change: the new thing is in ksud
- ksud: busybox `unzip` fallback when flashing AnyKernel3 zips
- Not booted on a phone yet

### 2.5.6

- BakaSU updated from `44011d7b` to `ed3c9830` (v4.2.0-rc3, version 35306); use the 35306 manager
- Kernel: build fixes for the preinit runner, `strncpy()` no longer used, internal rename in the module blacklist
- Manager and ksud: fixes for the splash icon, shortcuts, WebUI insets, bug report export and the `ksu_susfs` link
- Not booted on a phone yet

### 2.5.5

- BakaSU updated from `de80463b` to `44011d7b` (35293) and SUSFS from `784ac9e6` to `6205b1e` (still v2.4.0); use the BakaSU 35293 manager from the release
- SELinux Hide on by default and the ROM's ADB-root types hidden from apps
- The `/proc/kallsyms` filter also hides the SUSFS init symbols
- Vendor module CRCs OK for MistOS 5.2 Stable 20261129; not booted on a phone yet
- Same NoMount v2.3.1, KMI, installer and ROM compatibility as 2.5.3

### 2.5.3

- BakaSU updated from `5d6d1843` to `de80463b` (`v4.2.0-rc3-113`, 35284) and SUSFS from `eb95da0` to `784ac9e6` (still v2.4.0); use the BakaSU 35284 manager from the release
- BakaSU kernel fixes (SELinux hide parsing, generation tracking, a sid regression, `logd` access, a detection point); BakaSU now hides its own SELinux types through its SUSFS selinux_hide, so the 2.0.1 build-time patch is gone
- SUSFS adds `sus_path_uid_filter`, makes `priority_uid_filter` its own feature and reworks selinux_hide
- Same NoMount v2.3.1, KMI, installer and ROM compatibility as 2.5.2

### 2.5.2

- NoMount updated from `v2.3.0` to `v2.3.1` (driver version 23, count 785): upstream kernel fixes (hot-path and lifetime pass, larger rule and UID hash tables, file handle export for redirected files); update the NoMount metamodule to v2.3.1 too
- Tested on the phone with `fastboot boot`: root, SELinux Enforcing, NoMount 23 (785) and SUSFS v2.4.0 work, and `/proc/kallsyms` shows no root-revealing names
- Same BakaSU `5d6d1843`, SUSFS v2.4.0, KMI, installer and ROM compatibility as 2.5.1

### 1.8

- First release of this edition: the kernel of the Equinox FinaSU Edition 1.8 with BakaSU instead of FinaSU as the root driver; everything else is the same
- BakaSU `main` at `516d3e87` (`v4.2.0-rc3-86`, 35257, UAPI 6); use the BakaSU manager 35257 from the release
- Hooks: BakaSU's SUSFS Inline Hook method, the one BakaSU uses on kernels patched with SUSFS
- SUSFS `eb95da0` (v2.3.0), NoMount `v2.2.0` built in (used through the NoMount metamodule), DroidSpaces, BBR, and the installer that checks the ROM's vendor modules before flashing, with its `checkonly` package
- `/proc/kallsyms` filter of the FinaSU edition, extended to BakaSU's own symbols
- Exports exactly the same symbol CRCs as the FinaSU edition 1.8, so the ROM compatibility below is the same; tested on the phone with MistOS 5.1 Beta 20261025 (`fastboot boot`, not flashed)

[View full release notes](../../releases)

---

## Downloads & Flashing

Builds are published through **GitHub Releases**, with the SHA256 of each file on the release page.

**Current package:** `Equinox-5.10.269-BakaSU-2.6.0-mondrian.zip`

Download the release asset and flash the AnyKernel3 ZIP using a compatible recovery or kernel flasher. The ZIP only replaces the kernel `Image`, after checking that the ROM's vendor modules accept it; if you update the ROM, flash it again afterwards. Install the BakaSU manager from the release to manage root, modules and SUSFS, and the NoMount metamodule to mount modules with NoMount.

Not sure whether your ROM is compatible? Flash `Equinox-5.10.269-BakaSU-2.6.0-mondrian-checkonly.zip` first: it runs the same check and flashes nothing.

> GitHub-generated `Source code` archives are not flashable kernel packages.

---

## Other AOSP ROMs

The ZIP keeps the ROM's vendor modules (`vendor_boot` and `vendor_dlkm`), and those only load on a kernel with the same symbol CRCs (KMI) as the kernel they were built with. A single `Image` therefore works on the ROMs whose kernel comes from the same source as Equinox, not on every ROM:

| ROM | ROM kernel | Status |
|:--|:--|:--|
| MistOS 5.2 Stable 20261129 | 5.10.269 | Compatible: the CRCs of all 337 `vendor_boot` and 390 `vendor_dlkm` modules match; not booted on a phone with 2.5.7 |
| MistOS 5.1 Beta (20261011 to 20261025) | 5.10.269 | Tested on 20261025 (`fastboot boot`); the CRCs of all 337 `vendor_boot` and 390 `vendor_dlkm` modules match (checked on 20261025; the FinaSU edition, with the same CRCs, was checked on all of them) |
| MistOS 5.0 Alpha 20260914 | `5.10.256-gki-gb48a614d5811` | Compatible: the CRCs of all 337 `vendor_boot` and 390 `vendor_dlkm` modules match |
| Latest builds from Keosh: crDroid 12.12 (20260928), Evolution X 11.11, Infinity-X 3.12 (VANILLA, GAPPS core and extra, 29.09.2026), Lunaris 3.12 (VANILLA and GMS), LineageOS 23.2 (20260929), Axion 2.8 (VANILLA and GMS) | `5.10.269-gki-g1598dc02ea84` | Compatible: the CRCs of all 337 `vendor_boot` and 390 `vendor_dlkm` modules match |
| Infinity-X 4.1 by LF5 (17.10.2026) | `5.10.269-gki-g283772ceb844` | Compatible: the CRCs of all 337 `vendor_boot` and 390 `vendor_dlkm` modules match |
| crDroid 12.12 by Taha Keles (20260930) | `5.10.260-Weil+` | Compatible: all 725 non-blocklisted modules match (`kmicheck`, run with the FinaSU edition, which exports the same CRCs as this kernel) |
| AOSPA calcite (a17-gms 20261012, a17-microg 20261013), PenguinOS celerity (20261011) | `5.10.269-beryl-7156c6f9fb`, their own | **Not compatible**: 376 + 279 `vendor_boot` / `vendor_dlkm` modules, almost all with other CRCs |
| LineageOS `lineage-24.0` (Android 17) and `lineage-23.2` (Android 16 QPR2), and ROMs built on them | 5.10.269 | Expected to work: same tree as Equinox |
| LineageOS `lineage-23.0` / `lineage-23.1` (Android 16) | 5.10.247 | Not verified |
| LineageOS `lineage-22.2` (Android 15) | 5.10.245 | Not verified |
| HyperOS / MIUI | | Not supported |

Packages made with `scripts/equinox/package-bakasu.sh` check this before flashing: `kmicheck` reads the ROM's modules from `vendor_boot` and `vendor_dlkm` and compares them with the kernel's own symbol table (`kmi.symvers`). If any module would be rejected (different CRC, a symbol this kernel does not export, a duplicate export or a different vermagic), the installer stops before writing anything and lists the modules. A ZIP with `nocheck` in its file name skips the check; one with `checkonly` runs the check and flashes nothing, to find out whether a ROM is compatible. Every released package of this edition includes this check.

---

## Reporting Issues

When reporting a problem to Nanairo8890, include the kernel version, a short reproduction description and relevant logs such as `dmesg`, `logcat`, `pstore / ramoops`, or watchdog / panic logs when available.

---

## Support Development

If you find **Equinox Kernel** useful and would like to support its continued development, donations are always appreciated but entirely optional.

<div align="center">

[![PayPal](https://img.shields.io/badge/PayPal-Support-003087?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.me/LF52406)
[![Patreon](https://img.shields.io/badge/Patreon-Support-FF424D?style=for-the-badge&logo=patreon&logoColor=white)](https://patreon.com/InfernalGT)
[![Boosty](https://img.shields.io/badge/Boosty-Support-F15F2C?style=for-the-badge&logo=boosty&logoColor=white)](https://boosty.to/infernalgt/donate)

</div>

---

## Support Nanairo

If this BakaSU edition is useful to you and you would like to support Nanairo8890's work on it (the BakaSU, SUSFS and NoMount integration, and the vendor module check), donations are welcome but entirely optional.

<div align="center">

[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white)](https://ko-fi.com/nanairo8890)

</div>

---

## Credits & Upstreams

- [**LF52406**](https://github.com/LF52406) — Equinox Kernel, the base of this edition
- [**LineageOS/android_kernel_xiaomi_sm8450**](https://github.com/LineageOS/android_kernel_xiaomi_sm8450) — primary kernel base used by Equinox
- [**LineageOS/android_kernel_qcom_sm8450**](https://github.com/LineageOS/android_kernel_qcom_sm8450) — Qualcomm common-kernel upstream used by Equinox
- [**Android Common Kernel**](https://android.googlesource.com/kernel/common) / [**Linux Kernel**](https://www.kernel.org/) — Android kernel infrastructure and upstream Linux
- [**BakaSU**](https://github.com/Baka-SU/BakaSU) (formerly ReSukiSU), based on [**KernelSU**](https://github.com/tiann/KernelSU) by **tiann** — kernel root implementation of this edition
- [**SUSFS**](https://gitlab.com/simonpunk/susfs4ksu) by **simonpunk** — SUSFS integration for Linux 5.10
- [**DroidSpaces**](https://github.com/ravindu644/Droidspaces-OSS) by **ravindu644** — container runtime and kernel requirements
- [**NoMount**](https://github.com/maxsteeel/nomount) by **maxsteeel**, with a fix by **deref3046** — VFS path redirection, built in and used through the NoMount metamodule
- [**AnyKernel3**](https://github.com/osm0sis/AnyKernel3) by **osm0sis** — flashable kernel packaging
- [**Nanairo8890**](https://github.com/nanairo8890) — BakaSU, SUSFS, BBR and NoMount integration of this edition

Thanks to Qualcomm, LineageOS contributors, Android Common Kernel contributors, and the broader Linux kernel community for the upstream kernel, platform, and driver work that Equinox builds upon.
