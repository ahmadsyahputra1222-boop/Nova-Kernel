<p align="center">
  <img src="assets/banner.jpg" alt="Flow 2.0 Aphelion — MIATOLL KERNEL" width="100%">
</p>

# Flow 2.0 Aphelion — Custom Linux Kernel for Xiaomi `miatoll` (SM7125)

Precision-tuned Linux `4.14.357` kernel (`5.15.207` UTS) for Xiaomi Snapdragon 720G (`miatoll`: `curtana`, `curtana_in_rf`, `joyeuse`, `excalibur`, `gram`), engineered for **sustained responsiveness, thermal stability, kernel security hardening, and daily battery efficiency**.

[![Releases](https://img.shields.io/github/v/release/bagaasadit/Flow-Kernel?label=Latest%20Release&style=flat-square)](https://github.com/bagaasadit/Flow-Kernel/releases)
[![Build Status](https://img.shields.io/github/actions/workflow/status/bagaasadit/Flow-Kernel/build-kernel.yml?branch=main&label=CI%20Build&style=flat-square)](https://github.com/bagaasadit/Flow-Kernel/actions/workflows/build-kernel.yml)

---

## Supported Devices & Compatibility

| Item | Details |
|---|---|
| **Platform** | Qualcomm SM7125 (`atoll` / Snapdragon 720G) |
| **Devices** | `curtana`, `curtana_in_rf`, `joyeuse`, `excalibur`, `gram` (`miatoll`) |
| **Android Versions** | Android 11 – Android 17 (AOSP Linux 4.14 OSS Vendor; not for MIUI/HyperOS) |
| **Kernel Base** | Linux `4.14.357` (`5.15.207-Flow-2.0-Aphelion` UTS) |
| **Root & Flavors** | **`BakaSU`** (`KernelSU` + `SUSFS` + `NoMount`) or **`Vanilla`** (Non-KSU / Magisk OK) |

* **BakaSU Manager APK:** [`BakaSU_v4.2.0-rc3_35252-arm64-v8a-release.apk`](https://github.com/bagaasadit/Flow-Kernel/releases/download/v2.0/BakaSU_v4.2.0-rc3_35252-arm64-v8a-release.apk)
* **Companion Module (Optional):** [Flow Engine (`v2.5.7`)](https://github.com/bagaasadit/Flow-Engine) — [`Flow-Engine-v2.5.7.zip`](https://github.com/bagaasadit/Flow-Engine/releases/download/v2.5.7/Flow-Engine-v2.5.7.zip)

---

## Architecture & Engineering Highlights (`Flow 2.0 Aphelion`)

1. **ARMv8.2 LSE Atomics & Hardened Runtime Integrity**
   * `CONFIG_ARM64_LSE_ATOMICS=y` with ThinLTO-safe `DISABLE_LTO` on `atomic_ll_sc.o` and guard-paged `CONFIG_VMAP_STACK=y` eliminating contiguous `order-2` unmovable kernel stack fragmentation on thread forks.
   * Retains full upstream security and audit hardening (`AUDITSYSCALL=y`, `HARDEN_BRANCH_PREDICTOR=y`, `SLAB_FREELIST_HARDENED=y`, `SLAB_FREELIST_RANDOM=y`, `HARDENED_USERCOPY=y`, `BUG_ON_DATA_CORRUPTION=y`, `DEBUG_KERNEL=y`) alongside `AUDIT=y`, `FTRACE=y`, and `BPF_EVENTS=y`.
2. **A/B-Validated EAS PELT Scheduler Defaults & Uclamp Fix**
   * Defaults to `sched_bore = 0` (`BORE 5.1.0` with `PF_KSWAPD` exemption stays compiled in with `unlikely(sched_bore)` branch hints and runtime toggle via `/proc/sys/kernel/sched_bore`), `sched_autogroup_enabled = 0`, EAS PELT (8 ms halflife) up/down-migration thresholds of **`55% / 45%`** (`sched_util_clamp_min_rt_default = 384`), and Silver (`policy0`) `schedutil/down_rate_limit_us = 8000` µs (`Gold = 30000` µs).
   * Fixed `alloc_uclamp_sched_group()` so newly created child cgroups initialize effective `UCLAMP_MIN` from `min(uclamp_req, parent)` instead of inheriting `1024`.
3. **Harmony Memory & Multitasking Architecture**
   * Pure-kernel `5 GiB` LZ4 `zram0` floor on `>= 5 GiB` RAM devices (`4 GiB` devices left untouched) with bounded `zs_shrinker_scan()` (`__zs_compact_pool`), `CONFIG_ZRAM_WRITEBACK=y`, and `CONFIG_CRYPTO_ZSTD=y`.
   * Unlocked MGLRU (`vm_swappiness = 100`, tunable `0..200`, `lru_gen/min_ttl_ms = 2000`) and calibrated `kswapd` hysteresis (`watermark_scale_factor = 200`, `~112 MiB` band with lean `WMARK_LOW`).
   * `pageblock_order` (`order-3` / `32 KiB`) budgeted proactive compaction (`COMPACT_PROACTIVE_BASE_MS = 2000ms`, scan budgets `4096 / 16384`, `proactiveness = 25`) with cursor persistence across budgeted passes, `WMARK_HIGH` yield gating, preserved backoff, and `vfs_cache_pressure = 60`.
4. **Adreno 618 GPU Power Collapse & On-Demand `DDR 2133 MHz`**
   * Fixes the `msm-adreno-tz` `MIN_BUSY` idle-latch bug (`>=50 ms` `<2%` load steps cleanly back down to `267 MHz`) and preserves stock Qualcomm GMU `qcom,no-nap;` (`force_no_nap = 1`, hardware IFPC inter-frame collapse) for immediate `kgsl_pwrscale_update()`.
   * Sets `750 MHz` default bus vote to `11` (`DDR 1804 MHz`) while keeping `bus-max = 12` (`DDR 2133 MHz`, `8137 MiB/s`) unlocked on demand for heavy gaming loads.
   * Persistent read-only RPMh voltage-level telemetry exposed at `/sys/class/kgsl/kgsl-3d0/flowx_arc`.
5. **Deep Sleep `s2idle` Guards (`smp2p_sleepstate` & `smb1398`)**
   * Restores `AWAKE_BIT` AP-sleep notification to ADSP/SEE in `pm_suspend()` (suppressing non-wakeup ADSP sensor streams during `s2idle` while preserving wakeup sensors like `pickup` and proximity).
   * Guards `smb1398_resume()` and `charge_pump_master` uevent emissions when USB/switcher is inactive, preventing spurious wake storms after unplugging fast chargers.
6. **Thermal Deadband Calibration & UI Smoothness Under Load (`quiet-therm-step`)**
   * Eliminates the `45–47°C` hysteresis trap in `atoll-thermal.dtsi` (`1000` mC hysteresis on `skin_gold_trip0/1` and `skin_gpu_trip0`) and raises `skin_silver_trip` to `48°C / 1°C` so UI rendering stays responsive while keeping emergency `50°C`/`54°C` and charging safeguards intact.

---

## Runtime Controls

| Node | Values | Description |
|---|---|---|
| `/proc/sys/kernel/sched_bore` | `0` / `1` *(default: `0`)* | Toggle BORE 5.1.0 burst-oriented scheduling at runtime. |
| `/proc/sys/kernel/sched_bore_exempt_kswapd` | `0` / `1` *(default: `1`)* | Toggle `PF_KSWAPD` (`kswapd0`) burst-penalty exemption. |
| `/sys/class/kgsl/kgsl-3d0/flowx_arc` | Read-only | Inspect RPMh `gfx.lvl`, `cx.lvl`, and `mx.lvl` VLVL tables. |

---

## Official Companion Module — Flow Engine

**[Flow Engine](https://github.com/bagaasadit/Flow-Engine)** (`Magisk` / `KernelSU` / `BakaSU` / `APatch`) is officially synced with **Flow 2.0 Aphelion**: when installed on Flow Kernel, it automatically leaves the kernel's validated scheduler, zRAM, MGLRU, GPU, and thermal defaults untouched (`flow_default` profile) while adding:

* **Zero-Root Companion App & 6 Quick Settings Tiles** (loopback IPC only; zero storage permissions; Root Manager WebUI also supported).
* **Power & 1 Hz Live Telemetry:** Automatic Charging / Discharging chart switch on USB plug/unplug, Adaptive Hardware Bypass Charging, Charge Limit, Thermal Cooldown, Battery Saver, and Scheduled Auto-Sleep.
* **Storage Explorer & Smart Cleaner:** Multi-volume browsing (Internal + SD Card), Recycle Bin toggle, proportional size analyzer, per-app storage management, and 5-engine Smart Cleaner.
* **System Guard (`OFF` by default):** 1-Tap System Adblock (`hosts`), Per-App Firewall (`iptables`, zero VPN slot), and App Control (boot auto-start blocker, `AppOps`, safe Debloater).
* **Device Tuning & OTA Updates:** Optional KCAL color presets, AOSP Scroll/Touch RRO overlays, Game Booster, Hibernator, and built-in root-manager OTA updates.

Download: [`Flow-Engine-v2.5.7.zip`](https://github.com/bagaasadit/Flow-Engine/releases/download/v2.5.7/Flow-Engine-v2.5.7.zip)

---

## Forensic Data-Driven Engineering & Testing

**Flow 2.0 Aphelion** is built strictly from **forensic telemetry data** — never from guesswork, subjective impressions, or placebo tweaks. Every subsystem change is isolated and validated through controlled same-boot A/B and balanced ABBA testing paired with continuous hardware-level profiling (`FlowMonitor` / `FlowBench`):

* **UI, Scheduler & Frequency Forensics:** Per-app frame-pacing and jank latency (`>34 ms` / `>50 ms`), `SurfaceFlinger` / `SystemUI` / Launcher smoothness, and per-cluster `cpufreq` residency.
* **Memory, Storage & Multitasking Forensics:** `/proc/vmstat` reclaim/compaction counters, `zRAM` pressure, `lmkd` kill reasons, hot-resume app retention, and UFS `PSI_IO` latency.
* **Thermal, Power & Deep Sleep Forensics:** Fanless sustained CPU throttling traces, `quiet-therm-step` trip/cooling-device state logs, battery/PCB thermals, `s2idle` Deep Sleep residency, wakeup/IRQ storm audits, and multi-cycle full drain + `dmesg` error checks.

Any tweak that fails to show a measurable benefit in raw forensic data — or introduces thermal, reclaim, or stability regressions — is rejected or reverted.

---

## Installation & Module Compatibility

1. Reboot to Recovery (OrangeFox / TWRP).
2. *(Recommended)* Create manual backups of `boot` and `dtbo` — AnyKernel3 also attempts an automatic pre-flash backup of `boot` to `/sdcard/backup_boot_pre_flow.img` when `/data` is mounted (ROM `dtbo` is preserved untouched).
3. Flash `Flow-2.0-Aphelion-miatoll-BakaSU.zip` (or `-Vanilla.zip` for Magisk / unrooted ROMs; ROM `dtbo` is preserved untouched) and reboot.

> **Module Compatibility Notice:**
> **[Flow Engine](https://github.com/bagaasadit/Flow-Engine) is the only officially synced companion module** for Flow Kernel. **Do NOT stack third-party kernel or system tuning modules** (scheduler, CPU/GPU, memory, or sleep tweak scripts and all-in-one tweak packs) on top of Flow Kernel. Overriding validated scheduler, memory, or thermal parameters frequently causes lockscreen freezes, excessive heat, or battery drain.

---

## Disclaimer (DWYOR — Do With Your Own Risk)

> **DWYOR — Do With Your Own Risk.**  
> Custom kernels modify low-level hardware scheduling, thermal, power, and memory behavior. Although **Flow 2.0 Aphelion** is validated through extensive forensic telemetry and multi-cycle testing on `Redmi Note 9 Pro (joyeuse, 6 GB / 64 GB)` running `Project Infinity-X 4.1 Vanilla (Android 17)`, device silicon variance and ROM differences always exist. Always verify compatibility with your ROM/setup and keep verified Recovery backups of your `boot`, `dtbo`, and important data before flashing. The maintainer assumes no liability for bootloops, data loss, hardware damage, or Play Integrity / banking changes.

---

## Credits & License

* **Upstream Kernel Lineage:** **Sixfaced** ([`NothingNormal`](https://github.com/NothingNormal) / `rkmandilwar-rgb`) & **BlackHole** (`kim_chi_96` / `arshad-jamil33`) — full git commit history preserved
* **Kernel & Platform Base:** Linux Kernel contributors & Qualcomm CAF / LineageOS `msm-4.14` (`atoll` / `miatoll`)
* **Root & Hiding:** [Baka-SU / BakaSU](https://github.com/Baka-SU/BakaSU) & SUSFS contributors
* **Toolchain, Packaging & Subsystems:** Neutron Toolchains, `osm0sis` (`AnyKernel3`), Masahito Suzuki (`firelzrd` — BORE Scheduler), and upstream MGLRU / BBRv3 / `BLK_WBT` authors
* **AI Engineering Partner:** **Google Gemini** (Antigravity) — telemetry analysis, A/B validation, kernel/subsystem debugging, and documentation
* **License:** GNU General Public License v2.0 (**GPLv2**) — see [COPYING](COPYING).
