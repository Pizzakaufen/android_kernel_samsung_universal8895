# android_kernel_samsung_universal8895

Linux kernel 4.4.302 for Samsung Exynos 8895 devices, prepared for the unofficial Evolution X 12.5 / Android 17 bring-up of the Galaxy S8 (`dreamlte`).

The kernel remains GPL-2.0. See `COPYING`.

## Defconfig

Galaxy S8:

```text
exynos8895-dreamlte_defconfig
```

The tree also still contains defconfigs for related Exynos 8895 devices. This project currently targets `dreamlte` only.

## Upstream sources

| Item | Source |
| --- | --- |
| Kernel tree | [codeberg.org/universal8895/kernel_samsung_universal8895](https://codeberg.org/universal8895/kernel_samsung_universal8895) |
| Imported branch | `lineage-24.0` |
| Imported HEAD observed during analysis | `1eade0cb5e8f26a3c08c097a4d96c59426c8de87` |
| Version | Linux 4.4.302 |

The original Codeberg description mentions KernelSU and eBPF backports. This publication does **not** enable KernelSU.

## Local changes for the Android 17 build host

These changes were required to compile the imported 4.4 tree in the current Evolution X environment. They are not hardware-feature claims.

- `drivers/Kconfig`: KernelSU Kconfig include disabled because the `backslashxx/KernelSU` submodule pin is unavailable and `KernelSU/kernel` is empty
- `.gitmodules` is retained so the upstream KernelSU path remains documented. The submodule is not populated in this publication.
- `exynos8895-dreamlte_defconfig`: `CONFIG_KSU` and related hooks disabled
- `kernel/fork.c`: `seq_put_decimal_ull()` call adapted to the 4.4 API
- `drivers/video/fbdev/exynos/panel/panel_drv.c`: `panel_doze()` call matched to the function signature in this tree

The common device BoardConfig builds this kernel with:

- ARM GNU Toolchain 15.2 (`aarch64-none-linux-gnu-`)
- host tools via Clang/LLD from the Android prebuilts
- `TARGET_KERNEL_CLANG_COMPILE := false`

A standalone GCC build previously produced `arch/arm64/boot/Image`. That is a compile result only. Boot, display, and driver function are untested.

## Integration

The kernel is consumed by:

- `device/samsung/universal8895-common` (`TARGET_KERNEL_SOURCE`)
- `device/samsung/dreamlte` (`TARGET_KERNEL_CONFIG`)

BoardConfig uses separated DT and `dtbhtoolExynos`. DT packaging still has to be validated as part of a full image build.

## Known limitations

- Android 17 and LineageOS 24 expect newer kernel interfaces, especially eBPF. This device remains on 4.4.302 with vendor backports from the imported tree.
- Official LineageOS no longer accepts 4.4/4.9 kernels for current official builds. This is an unofficial legacy port.
- KernelSU is disabled and is not part of an official Evolution X build.
- Thermal drivers from the imported defconfig are retained. No overclocking changes are included.

## License

Linux kernel sources are licensed under GPL-2.0. See `COPYING`, `CREDITS`, and the SPDX/license headers in individual files. Redistribution of this kernel tree must preserve those notices.
