# Upstream Report & Fix Summary — RedMagic 10 Pro / 10S Pro (`NX789J`) OrangeFox `16.0`

- **Fork Repository:** `https://github.com/HammadY2346/rm10pro-orangefox-recovery`
- **Upstream Base:** [`plompomg/rm10pro-orangefox-recovery`](https://github.com/plompomg/rm10pro-orangefox-recovery) (`3e4a640`)
- **Patch File:** [`docs/upstream-fixes.patch`](upstream-fixes.patch)
- **Tested Hardware & Build:** Nubia RedMagic 10S Pro (`NX789J`, SM8750 `sun`), Android 16 system (`RedMagicOS11.0.9MR`) on Android 15 vendor (`20260120.183837`), OrangeFox `fox_16.0` (CI Run [`47539698857`](https://github.com/HammadY2346/rm10pro-orangefox-recovery/actions/runs/47539698857), verified flashed on `recovery_a` & `recovery_b`).

---

## Summary of Problems Found & Fixes

| Issue | Root Cause Found On-Device | Fix Applied | Status |
|---|---|---|---|
| **Splash hang / `keystore2` crash (`fox_16.0`)** | Stale A15 prebuilts in `prebuilt/system/`, missing `/system/etc/vintf/manifest.xml`, `vendor_init` SELinux denials on `/vendor/etc/init/*.rc`, missing ELF shared libs, duplicate `recovery.fstab` options | Removed `prebuilt/system/`, added `qcom_decrypt` / `qcom_decrypt_fbe`, added missing ELF libs to `BoardConfig.mk`, restored framework VINTF manifest & consolidated vendor VINTF manifests, moved crypto triggers to `init.recovery.qcom.rc`, bind-mounted `/persist` -> `/mnt/vendor/persist`, ran KeyMint/Gatekeeper as `user system`, waited for `by-name/ssd` and `vendor.sys.listeners.registered=true`, removed fake `sys.boot_completed=1` | ✅ Fixed |
| **Battery showing `-1%`** | `/sys/kernel/boot_adsp/ssr` does not exist on this kernel, leaving `3000000.remoteproc-adsp` `offline` so `/sys/class/power_supply/battery` never registered; `BoardConfig.mk` also referenced nonexistent `/sys/class/power_supply/zte_battery` and set `TW_NO_BATT_PERCENT := true` | Added [`load_adsp.sh`](../recovery/root/system/bin/load_adsp.sh) + `vendor.load_adsp` service triggered on `twrp.modules.loaded=true` (stages `/firmware/image/adsp*` into `/vendor/firmware/` and writes `start` to the ADSP `remoteproc` node), pointed `TW_CUSTOM_BATTERY_PATH` / `TW_CUSTOM_BATTERY_CAPACITY` to `/sys/class/power_supply/battery`, removed `TW_NO_BATT_PERCENT := true` | ✅ Fixed (reads `80%` live) |
| **Touch not working (`ztethp` / `odm_tsc`)** | `ztethp` (`user system`) started at `on post-fs-data` before `/data` mounted while ramdisk `/data/vendor/touchscreen/fw/*` had `root:root` permissions, failing with `open /data/vendor/touchscreen/fw/thp_cfg_9916.bin errno` (`hal is not prepared,skip irq`) | Set `system:system` (`0775`/`0666`) ownership/permissions on `/data/vendor/touchscreen/fw/*` before starting `ztethp` in `touchscreen_zte.rc`, and added `on property:orangefox.postinit.status=1 -> restart ztethp` | ✅ Fixed |
| **UI freezes, 85–96% CPU spin & overheating** | Broken AIDL vibrator haptics and health HAL polling caused multi-second UI stalls; `TW_FRAMERATE := 120` + `TW_NO_SCREEN_TIMEOUT := true` kept `gui.cpp` `loopTimer(0)` spinning ~16k `ppoll`/s | Set `TW_NO_HAPTICS := true`, `TW_USE_LEGACY_BATTERY_SERVICES := true`, `TW_FRAMERATE := 60`, and removed `TW_NO_SCREEN_TIMEOUT := true` | ✅ Fixed (~44% idle CPU, screen timeout works) |
| **GitHub Actions CI build failures** | `envsetup.sh`/`lunch` exited non-zero under `set -e`, and 16 GB runners OOM'd at `1h 09m` | Defaulted `SYNC_BRANCH=16.0` (`bp2a`), wrapped `envsetup.sh`/`lunch` in `set +e`/`set -e`, added 16 GB swap + `-j2` concurrency cap, removed duplicate `build.yml` | ✅ Fixed (`1h 02m` build) |

---

## Remaining Known Notes

1. **Lockscreen PIN FBE (`KeymasterUtils: IKMHal_sendCmd failed with rsp_header->status: -30`):**
   - **Metadata + passwordless FBE works cleanly** on OrangeFox `16.0` when no lockscreen PIN/password/pattern is set.
   - When a lockscreen PIN is set, `android.hardware.gatekeeper-service-qti` returns `-30` (`KM_ERROR_VERIFICATION_FAILED`). Exhaustive on-device diagnostics ruled out `services.jar` / `Decrypt.cpp` mismatch, stock `vendor_b` blobs, `time_daemon`, `hlosminkdaemon`, `/mnt/vendor/spunvm`, `/mnt/vendor/persist`, RPMB permissions, `ro.boot.vbmeta.digest`, and `user system` (`UID 1000`); the `-30` rejection originates inside Qualcomm/Nubia's TrustZone firmware (`keymaster64` TA) under recovery boot parameters (`kmparam.mode=recovery`).
   - *(Also note: OrangeFox `fox_16.0` `system/vold/Decrypt.cpp` does not check `result.isOk()` on the AIDL `verify()` call, so `rsp.statusCode` stays `0` and logs a misleading `GateKeeper status ok` before `unwrapSyntheticPasswordBlob` fails.)*
2. **`TW_INPUT_BLACKLIST` minor quirk:** `vendor/twrp/build/soong/Android.bp` wraps `-DTW_INPUT_BLACKLIST="%s"`, so `\\x0a` passes Soong JSON parsing cleanly but compiles as literal quotes/escape text inside `libminuitwrp.so`, leaving `goodix_fp` and SAR sensors open (harmless; touch works normally).
3. **`OF_MAINTAINER` in `BoardConfig.mk`:** `docs/upstream-fixes.patch` updates `OF_MAINTAINER := HammadY2346` — revert that single line to `Gnorpy` if applying to upstream.

---

## How to Apply Upstream

Since `docs/upstream-fixes.patch` covers text files cleanly without multi-MB binary diffs for removed prebuilts:

```bash
git rm -r prebuilt/system
git apply docs/upstream-fixes.patch
```

Or pull / cherry-pick directly from:
`https://github.com/HammadY2346/rm10pro-orangefox-recovery` (`fix/a16-lockscreen-decryption` / `main`)
