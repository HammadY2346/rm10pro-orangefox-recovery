# Chat & Engineering Backup — RedMagic 10 Pro / 10S Pro (`NX789J`) OrangeFox `16.0`

**Last Updated:** 2026-12-05  
**Fork Repository:** `https://github.com/HammadY2346/rm10pro-orangefox-recovery`  
**Upstream Repository:** `https://github.com/plompomg/rm10pro-orangefox-recovery` (`main` / tag `OFR-14.1-37`)  
**Active Branches:** `fix/a16-lockscreen-decryption`, `main`

---

## 1. Device & Software Baseline (Verified On-Device)

- **Device:** Nubia RedMagic 10 Pro / 10S Pro (`NX789J`)
- **SoC / Platform:** Qualcomm Snapdragon 8 Elite (`sun` / SM8750)
- **Active Slot:** `_b` (`system_b`, `vendor_b`, `odm_b`)
- **Stock System ROM:** Android 16 (`RedMagicOS11.0.9MR`, security patch `2025-12-01`)
- **Stock Vendor / Bootimage:** Android 15 (`nubia/NX789J/NX789J:15/AQ3A.240812.002/20260120.183837:user/release-keys`, `vendor.gatekeeper.is_security_level_spu=0`)
- **Stock VINTF Crypto HALs:**
  - `android.hardware.security.keymint.IKeyMintDevice/default` (v3)
  - `android.hardware.security.keymint.IRemotelyProvisionedComponent/default` (v3)
  - `android.hardware.security.secureclock.ISecureClock/default`
  - `android.hardware.security.sharedsecret.ISharedSecret/default`
  - `android.hardware.gatekeeper.IGatekeeper/default` (v1)
  - No Weaver and no StrongBox declared in stock VINTF; User 0 uses `.secdis` + `.pwd` + `.spblob` backed by TEE Gatekeeper (`keymaster64` TA).

---

## 2. Commit & Build Chronology

| Commit | Summary | Outcome |
|---|---|---|
| `2e00d39` | `NX789J: fix Android 16 lockscreen FBE decryption and target fox_16.0` | Removed stale A15 prebuilts (`keystore2`, `libbinder_ndk.so`, etc.), added `qcom_decrypt` / `qcom_decrypt_fbe`, bundled missing ELF deps in `BoardConfig.mk`, enabled TEE gatekeeper fallback in `system.prop`, consolidated VINTF manifests, updated workflow default to `SYNC_BRANCH=16.0` (`bp2a`). |
| `3d6fba3` | `ci: disable errexit around envsetup.sh and lunch` | Fixed CI abort in `envsetup.sh` / `lunch` when `vendorsetup.sh` exited non-zero under `bash -e -o pipefail`. |
| `a950aea` | `ci: add 16G swap and cap build jobs to -j2 to prevent runner OOM` | Fixed GitHub Actions 16 GB RAM OOM; Run `47344930457` succeeded in `1h 49m 15s` (`OrangeFox-16.0-NX789J-20261204.img`). |
| `8762021` | `NX789J: restore framework VINTF manifest and move crypto triggers to init.recovery.qcom.rc` | Fixed splash-screen hang caused by missing `/system/etc/vintf/manifest.xml` (`keystore2` crash) and `vendor_init` SELinux denials on `/vendor/etc/init/*.rc` triggers. Verified live via ADB: metadata + DE keys decrypted and OrangeFox loaded the PIN prompt. |
| `045a04f` | `NX789J: disable broken AIDL haptics/health polling to fix UI lag and bind-mount persist` | Fixed 5s UI tap freezes (`TW_NO_HAPTICS := true`, `TW_USE_LEGACY_BATTERY_SERVICES := true`) and shared `/persist` -> `/mnt/vendor/persist` via bind mount. Run `47375191273` succeeded in `1h 3m 7s`. |
| `6fbfdfd` | `NX789J: run Gatekeeper/KeyMint as system, wait for ssd/listeners, drop fake boot_completed` | Changed `vendor.gatekeeper_default` & `vendor.keymint-qti` to `user system` / `group system drmrpc`, waited for `by-name/ssd` and `vendor.sys.listeners.registered=true`, and removed `setprop sys.boot_completed 1` so `keystore2` won't trigger key GC in recovery. Run `47505072783` **passed** (`51m 52s`, `OrangeFox-16.0-NX789J-20261205.img`, `51,726,728` bytes). |
| `cf25d16` | `docs: refresh README, add sanitized chat backup, maintenance rule, and gitignore` | Refreshed `README.md`, added sanitized `docs/CHAT_BACKUP.md`, `.agents/rules/project-maintenance.md`, and tightened `.gitignore`. |

### GitHub Actions Build Runs
- `47284068595` — Failed at `envsetup.sh` (fixed in `3d6fba3`).
- `47333460545` — Runner OOM at `1h 09m` (fixed in `a950aea`).
- `47344930457` — **Passed** (`1h 49m 15s`), first `OrangeFox-16.0-NX789J-20261204.img`.
- `47375191273` — **Passed** (`1h 03m 07s`), splash & UI-lag fixes (`045a04f`).
- `47505072783` — **Passed** (`51m 52s`, `6fbfdfd`), produced `OrangeFox-16.0-NX789J-20261205.img` (`51,726,728` bytes, ready to flash & test UID `system` Gatekeeper fix): `https://github.com/HammadY2346/rm10pro-orangefox-recovery/actions/runs/47505072783`

---

## 3. Live On-Device Diagnostics (Gatekeeper `-30` Investigation)

When testing `fox decrypt <PIN>` on-device, metadata decryption and DE key unlock succeed cleanly, `/data/system_de/0/spblob/` is found with password type `PIN`, and OrangeFox invokes `android.hardware.gatekeeper.IGatekeeper/default::verify(...)`. However, `android.hardware.gatekeeper-service-qti` returns:

```text
KeymasterUtils: IKMHal_sendCmd failed with rsp_header->status: -30
keystore2: No suitable auth token for sids [...] type Some(3) received in last 15s found.
keystore2: Error::Km(r#KEY_USER_NOT_AUTHENTICATED)
```

*(Note: OrangeFox `fox_16.0` `system/vold/Decrypt.cpp` does not check `result.isOk()` on the AIDL `verify()` call, so `rsp.statusCode` stays `0` (`STATUS_OK`), printing a misleading `GateKeeper status ok` before failing `unwrapSyntheticPasswordBlob`.)*

### Ruled Out via Live Device & Binary Checks
1. **Stock ROM Lockscreen Customization:** Inspected `services.jar` (`SyntheticPasswordManager`, `SyntheticPasswordCrypto`, `ZteLockSettingsServiceImpl`), `framework.jar` (`LockscreenCredential`), and `gatekeeperd` directly from `system_b` — User 0 PIN stretching (`scrypt` + `SHA-512` `user-gk-authentication` + `fakeUid(0) = 100000`) matches AOSP and `fox_16.0` `Decrypt.cpp` / `HashPassword.cpp` identically.
2. **Mismatched Vendor Blobs:** Replaced the 6 mismatched crypto files in RAM recovery (`qseecomd`, `ssgtzd`, `android.hardware.gatekeeper-service-qti`, `android.hardware.security.keymint-service-qti`, `libminkdescriptor.so`, `libminksocket_vendor.so`) directly from stock `vendor_b`. All 4 linked (`LINK_OK`) and ran cleanly, yet still returned `-30`.
3. **Missing QTEE / Time Daemons & Partitions:** Compared normal Android against recovery and launched stock `time_daemon` (synced QTEE wall clock), `hlosminkdaemon`, `minkipcbinder`, and mounted `/mnt/vendor/spunvm` (`/dev/block/sde81`) alongside `/mnt/vendor/persist` and `/dev/0:0:0:49476` (RPMB `system:system`). `-30` still persisted.
4. **AVB Digest:** Verified `ro.boot.vbmeta.digest` is identical in normal Android and recovery.
5. **`user system` (UID `1000`) & Auto-Boot Verification (`OrangeFox-16.0-NX789J-20261205.img`, flashed to `recovery_a`/`recovery_b`):**
   - Booted automatically with **zero manual ADB steps**: `qseecomd` (`system`), `ssgtzd` (`root`), `vendor.keymint-qti` (`system`), `vendor.gatekeeper_default` (`system`), and `keystore2` (`root`) all auto-started cleanly.
   - OrangeFox exited splash cleanly onto `decrypt_pin` with no haptics/health polling lag.
   - `keystore2` confirmed `skip GC as boot not completed` (key safety fix verified).
   - `fox decrypt <PIN>` still returned `KeymasterUtils: IKMHal_sendCmd failed with rsp_header->status: -30` (`KM_ERROR_VERIFICATION_FAILED`), ruling out UID `0` vs `1000`.

### Conclusion on `-30`
With all userland layers (`services.jar`, `Decrypt.cpp`, stock `vendor_b` blobs, `time_daemon`, `hlosminkdaemon`, `spunvm`, `persist`, RPMB permissions, `vbmeta.digest`, and `user system`) ruled out, `rsp_header->status: -30` originates inside Qualcomm/Nubia's TrustZone firmware (`keymaster64` TA) under recovery boot parameters (`kmparam.mode=recovery`, `ro.boot.verifiedbootstate=orange`). Metadata + passwordless FBE decryption (when no lockscreen PIN/password/pattern is set) works out-of-the-box without calling Gatekeeper.

---

## 4. Safe Flashing Notes

This device does **not** support `fastboot boot` or `fastboot flash recovery`. Flash from a working recovery or rooted Android shell:

```bash
adb push OrangeFox-16.0-NX789J-YYYYMMDD.img /sdcard/recovery.img
adb shell dd if=/sdcard/recovery.img of=/dev/block/bootdevice/by-name/recovery_a
adb shell dd if=/sdcard/recovery.img of=/dev/block/bootdevice/by-name/recovery_b
adb reboot recovery
```

Always keep a stock `recovery.img` backup before flashing.
