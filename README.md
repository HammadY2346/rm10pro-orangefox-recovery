# OrangeFox Recovery — Nubia RedMagic 10 Pro / 10S Pro (`NX789J`)

> OrangeFox `fox_16.0` (Android 16) device tree forked from [`plompomg/rm10pro-orangefox-recovery`](https://github.com/plompomg/rm10pro-orangefox-recovery) with Android 16 FBE crypto, splash/VINTF, UI responsiveness, and CI fixes.

![OrangeFox](https://img.shields.io/badge/OrangeFox-16.0-orange?style=flat-square)
![Device](https://img.shields.io/badge/Device-RedMagic%2010%20Pro%20%2F%2010S%20Pro%20(NX789J)-red?style=flat-square)
![SoC](https://img.shields.io/badge/SoC-Snapdragon%208%20Elite%20(SM8750)-blue?style=flat-square)

---

## Device Specifications

| Feature            | Details                               |
| ------------------ | ------------------------------------- |
| Device             | Nubia RedMagic 10 Pro / 10S Pro       |
| Codename           | `NX789J`                              |
| SoC                | Qualcomm Snapdragon 8 Elite (`sun`)   |
| Architecture       | `arm64`                               |
| A/B Partitions     | Yes (`recovery_a` / `recovery_b`)     |
| Dynamic Partitions | Yes (`nubia_dynamic_partitions`)      |
| Encryption         | Metadata + FBE v2 (`fscrypt` policy 2)|

---

## Current Status

| Feature                        | Status                                                                 |
| ------------------------------ | ---------------------------------------------------------------------- |
| Boot & OrangeFox UI            | ✅ Working (`TW_FRAMERATE := 60`, screen timeout & haptics/health fixes) |
| Touch & Display                | ✅ Working (verified on-device; Goodix THP ramdisk perms + `ztethp` restart on `orangefox.postinit.status=1`) |
| Battery Telemetry              | ✅ Working (verified on-device; ADSP `3000000.remoteproc-adsp` booted via `load_adsp.sh`, sysfs `/sys/class/power_supply/battery`) |
| ADB & Fastbootd                | ✅ Working                                                             |
| Metadata + Passwordless FBE    | ✅ Working (verified on-device)                                        |
| Lockscreen PIN FBE Decryption  | ❌ Blocked in TZ (`-30`) — `OrangeFox-16.0-NX789J-20261205.img` boots cleanly (`user system` HALs), but TrustZone `keymaster64` rejects Gatekeeper `verify()` in recovery (`kmparam.mode=recovery`) |
| Flashing ZIPs & USB OTG        | ✅ Working                                                             |

See [`docs/CHAT_BACKUP.md`](docs/CHAT_BACKUP.md) for the full diagnostic log, live device findings, and commit history, and [`docs/UPSTREAM_REPORT.md`](docs/UPSTREAM_REPORT.md) + [`docs/upstream-fixes.patch`](docs/upstream-fixes.patch) for the upstream author summary and patch.

---

## Key Fixes in This Fork

- **Android 16 (`fox_16.0`) Compatibility:** Replaced stale Android 15 prebuilt `keystore2`/binder binaries with native `fox_16.0` sources and `device/qcom/twrp-common` (`qcom_decrypt` / `qcom_decrypt_fbe` / `prepdecrypt.sh`).
- **Missing ELF Dependencies:** Added `libgatekeeper`, `libjsoncpp`, `libxml2`, `android.hardware.keymaster@4.0`/`@4.1`, and `android.hardware.boot-V1-ndk`/`@1.1` to `BoardConfig.mk`.
- **VINTF & `vendor_init` Fixes:** Restored `/system/etc/vintf/manifest.xml`, consolidated security HAL declarations in `vendor/etc/vintf/manifest.xml`, updated stale `version="8.0"` manifests, and moved crypto service triggers into `init.recovery.qcom.rc`.
- **Crypto Service Order & Safety:** Waits for `by-name/ssd` before starting `vendor.qseecomd`, waits for `vendor.sys.listeners.registered=true` before starting KeyMint/Gatekeeper as `user system`, bind-mounts `/persist` to `/mnt/vendor/persist`, and avoids faking `sys.boot_completed=1`.
- **UI Lag & CPU Heat Reduction:** Set `TW_FRAMERATE := 60` (drops idle `recovery` CPU usage from ~85–96% to ~44%), re-enabled screen timeout, and disabled broken AIDL vibrator haptics (`TW_NO_HAPTICS := true`) / health HAL polling (`TW_USE_LEGACY_BATTERY_SERVICES := true`).
- **Goodix THP Touch Init:** Set `system:system` ownership and `0775`/`0666` permissions on `/data/vendor/touchscreen/fw/*` before starting `ztethp`, and restarts `ztethp` on `orangefox.postinit.status=1` after `/data` mounts so `odm_tsc` loads `goodix_firmware.bin` and `thp_cfg_9916_bak.bin` without `EACCES`.
- **Battery `-1%` / ADSP Remoteproc Fix:** Replaced the non-existent `/sys/kernel/boot_adsp/ssr` sysfs trigger with `/system/bin/load_adsp.sh`, which stages `/firmware/image/adsp*` into `/vendor/firmware/` and starts `/sys/class/remoteproc/remoteproc*` (`3000000.remoteproc-adsp`), exposing `/sys/class/power_supply/battery`. Removed `TW_NO_BATT_PERCENT` and corrected `TW_CUSTOM_BATTERY_PATH` from `zte_battery` to `battery`.
- **GitHub Actions CI:** Defaults to `SYNC_BRANCH=16.0` (`bp2a`), wraps `envsetup.sh`/`lunch` cleanly, configures 16 GB swap + `-j2` concurrency limits to prevent runner OOM.

---

## Repository Structure

```text
.
├── .agents/rules/          # Workspace maintenance & safety rules
├── .github/workflows/      # GitHub Actions OrangeFox build workflow
├── docs/                   # Session & diagnostic backup (CHAT_BACKUP.md)
├── prebuilt/               # Prebuilt kernel, dtbo, and vendor binaries/libs
├── recovery/root/          # Recovery ramdisk overlay (init rc, vintf, touch/vendor blobs)
├── security/               # Signing key metadata
├── Android.bp / Android.mk / AndroidProducts.mk
├── BoardConfig.mk
├── device.mk
├── orangefox_NX789J.mk
├── recovery.fstab
└── system.prop
```

---

## Building

### Option A: GitHub Actions (Recommended)

Run **Actions -> Build OrangeFox Recovery -> Run workflow** with:
- `SYNC_BRANCH`: `16.0` (or `14.1`)
- `BUILD_TYPE`: `eng` (or `userdebug`)

### Option B: Local Ubuntu 22.04+ Build

Requires >= 16 GB RAM (+ swap recommended), >= 150 GB free disk space, and OpenJDK 11.

```bash
git clone https://gitlab.com/OrangeFox/sync.git ~/OrangeFox_sync
cd ~/OrangeFox_sync
./orangefox_sync.sh --branch 16.0 --path ~/fox_16.0

mkdir -p ~/fox_16.0/device/nubia
git clone https://github.com/HammadY2346/rm10pro-orangefox-recovery -b fix/a16-lockscreen-decryption ~/fox_16.0/device/nubia/NX789J

cd ~/fox_16.0
export ALLOW_MISSING_DEPENDENCIES=true
export FOX_BUILD_DEVICE="NX789J"
source build/envsetup.sh
lunch orangefox_NX789J-bp2a-eng
mka adbd recoveryimage
```

Output: `out/target/product/NX789J/recovery.img`

---

## Flashing

> ⚠️ **This device does not support `fastboot boot` or `fastboot flash recovery`.** Always keep a backup of stock `recovery.img`.
> ⚠️ **Verified Boot / Metadata Key Note:** Flashing a full stock ROM, `boot`, or `vbmeta` that changes `ro.boot.vbmeta.digest` causes Qualcomm KeyMint to return `-33` (`KM_ERROR_INVALID_KEY_BLOB` -> `fs_mgr_mount_all` in Android / unmountable `/data` in OrangeFox) until the matching `boot`/`vbmeta` state is restored or `/data` is formatted.

**From a running recovery (TWRP / OrangeFox):**

```bash
adb push recovery.img /sdcard/recovery.img
adb shell dd if=/sdcard/recovery.img of=/dev/block/bootdevice/by-name/recovery_a
adb shell dd if=/sdcard/recovery.img of=/dev/block/bootdevice/by-name/recovery_b
adb reboot recovery
```

**From rooted Android:**

```bash
adb push recovery.img /sdcard/recovery.img
adb shell su -c "dd if=/sdcard/recovery.img of=/dev/block/bootdevice/by-name/recovery_a"
adb shell su -c "dd if=/sdcard/recovery.img of=/dev/block/bootdevice/by-name/recovery_b"
adb reboot recovery
```

---

## Credits

- [OrangeFox Recovery Project](https://orangefox.download)
- [TeamWin Recovery Project (TWRP)](https://twrp.me)
- [`plompomg/rm10pro-orangefox-recovery`](https://github.com/plompomg/rm10pro-orangefox-recovery) — upstream OrangeFox NX789J repo
- [`reminon/twrp_device_nubia_nx789j`](https://github.com/reminon/twrp_device_nubia_nx789j) — original NX789J TWRP bring-up
- [`YuKongA/twrp_device_xiaomi_sm8750_thales`](https://github.com/YuKongA/twrp_device_xiaomi_sm8750_thales) — SM8750 KeyMint/`ssd`/`sys.boot_completed` reference fixes

---

## License

```text
Copyright (C) 2025 The Android Open Source Project

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0
```
