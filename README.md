# Linux 6.1 LTS for Redmi Note 9 Pro (joyeuse)

A port of **Linux 6.1.155 LTS** to the Xiaomi Redmi Note 9 Pro
(joyeuse / miatoll, Snapdragon 720G — Atoll / SM7125).

The phone shipped with a vendor 4.14 downstream kernel. That stack is old,
proprietary and effectively frozen. This project brings the device up on a
modern, mainline-aligned 6.1 LTS base instead — current networking, eBPF,
modern packet filtering, and a kernel that auditing distributions like
Kali NetHunter can actually work with.

**Status: early bring-up, simulation only.** The kernel builds and boots
in an AnyLinux/QEMU simulation, reaching userspace with a standalone
initramfs. It has **not** been tested on real hardware yet — that's the
next step, and it needs volunteers (see below). It does **not** boot stock
MIUI / HyperOS — the vendor HAL daemons expect the 4.14 kernel and crash
on anything else. Read the testing section before flashing anything.

## Volunteers wanted

I need people with a joyeuse / curtana / gram / excalibur who are willing
to test this on real hardware. The safe route is `fastboot boot` — the
kernel loads into RAM, nothing is written to flash, and a reboot restores
the phone exactly as it was. If you try it, what I need back is simple:
does it boot, what shows on screen, and the persistent log if it doesn't
(`cat /sys/fs/pstore/console-ramoops`). Open an issue with the result —
success or failure, both are useful.

## What had to change

Moving from CAF 4.14 device trees to 6.1 is not a copy-paste job. Vendor
macros, implicit address spaces and proprietary properties don't exist
upstream. The main pieces of work:

- **Root address space** — explicit `#address-cells = <2>` and
  `#size-cells = <2>` so 64-bit physical addresses parse correctly.
- **Reserved memory** — the firmware regions (`hyp_region`, `xbl_aop_mem`,
  `sec_apps_region`, `smem`, `modem_region`, `camera_region`,
  `cdsp_regions`, `pil_adsp_region`) rebuilt with `no-map`, so the kernel
  never allocates over TrustZone or modem firmware.
- **Clocks and regulators** — camera (`atoll-camera.dtsi`: CSIPHY0-3, CCI,
  IFE, IPE, BPS, JPEG) and display (`atoll-sde.dtsi`, `atoll-sde-pll.dtsi`)
  clock indices and voltage tables translated directly from the vendor
  values.
- **NFC** — I2C QUPv3 (`qupv3_se9`) wired up for the onboard NXP
  PN553 / NQ330.

## Building

Standard AArch64 GNU toolchain (`aarch64-linux-gnu-gcc` 16.2.0):

```bash
# Kernel image
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- O=out -j$(nproc) Image

# Device tree blob
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- O=out qcom/sm7125-xiaomi-joyeuse.dtb
```

Artifacts: `Image` (~38 MB), `sm7125-xiaomi-joyeuse.dtb` (~250 KB),
`vmlinux` with full DWARF symbols (~140 MB).

Build screenshots, stage by stage: toolchain check, core compile, driver
and techpack integration, `arch/arm64` assembly, final `vmlinux` link,
strip to `Image` — see `docs/assets/`.

## Verification

So far the build has only run in simulation — AnyLinux/QEMU (AArch64)
under GDB multiarch. Real hardware is untested:

- `head.S` brings up the MMU and switches to EL1 virtual addressing
  (`__primary_switched`).
- `early_init_dt_scan` parses `sm7125-xiaomi-joyeuse.dtb`, identifies the
  board and isolates the reserved regions without faults.
- GICv3 timer interrupts, scheduler, VFS and drivers initialize cleanly.
- The kernel unpacks a standalone initramfs and hands over to PID 1.

Excerpt from the verified boot log:

```text
Booting Linux on physical CPU 0x0000000000 [0x414fd0b1]
Linux version 6.1.155-g498f91c17b08-dirty (deliriumxs@The-Puppeteer)

Machine model: Xiaomi Redmi Note 9 Pro (Joyeuse) - Mainline OffSec Edition

Reserved memory: created CMA memory pool at 0x00000000ff400000, size 8 MiB
OF: reserved mem: initialized node adsp_region
OF: reserved mem: initialized node linux,cma
OF: reserved mem: initialized node qseecom_ta_region
OF: reserved mem: initialized node secure_display_region
OF: reserved mem: initialized node nomap non-reusable hyp_region@80000000
OF: reserved mem: initialized node nomap non-reusable xbl_aop_mem@80700000
OF: reserved mem: initialized node nomap non-reusable sec_apps_region@808ff000
OF: reserved mem: initialized node nomap non-reusable smem@80900000
OF: reserved mem: initialized node nomap non-reusable modem_region@86000000
OF: reserved mem: initialized node nomap non-reusable camera_region@8e400000
...
Freeing unused kernel memory: 7616K
Run /init as init process
```

## Testing on a real device

Test package (AnyKernel3): `Kernel-6.1.155-Joyeuse-Mainline-OffSec-TEST1.zip`
(~16 MB), SHA-256
`338c4b393386e10fd6d67e7767013aec95ff279164f206cf894ecdc9c46217c9`.
Target family: joyeuse, curtana, gram, excalibur (SM7125).

### Option A — boot from RAM (recommended)

This is the safe route for bring-up. Nothing is written to flash; a reboot
restores the phone exactly as it was.

```bash
adb reboot bootloader
fastboot boot boot.img
```

`boot.img` carries the kernel, DTB and the standalone `init` test harness.

### Option B — flash it

Only if you're already on a mainline-friendly / custom AOSP setup. Flash
the zip or `boot.img` to the **boot** partition with SmartPack Kernel
Manager (recovery zip flashing is deprecated). If it misbehaves, pull the
persistent log:

```bash
cat /sys/fs/pstore/console-ramoops > /sdcard/pstore_log.txt
```

---

Ported and shared with the community — The Puppeteer
