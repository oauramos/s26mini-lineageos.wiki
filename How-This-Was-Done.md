# How This Was Done

A chronological log of the investigation and the tools used, so the work can be reproduced or extended. Everything ran from a macOS host over USB.

## Tools

| Tool | Used for |
|---|---|
| `adb`, `fastboot` | everything on the phone: props, packages, file pulls, logcat, flashing |
| `ioreg`, `system_profiler` (macOS) | identifying the phone on USB (VID/PID, exposed interfaces) before ADB worked |
| `strings`, `shasum`, `unzip`, `keytool` | static inspection of pulled binaries and APKs |
| [mtkclient](https://github.com/bkerler/mtkclient) | BROM access, security-state readout |
| Python (stdlib only) | btsnoop/L2CAP/SDP decoder, vbmeta generator, F-Droid index lookups |
| `tinymix` (on device) | audio path A/B tests |
| `gh` | repo, release and upstream-source lookups (TrebleDroid) |

## Timeline

### 1. Identification (stock phone, no root)

- USB descriptors showed `S26 ULTRA Mini` from vendor `alps` with VID `0x0E8D` (MediaTek): a clone, before ADB even worked.
- ADB first failed: the phone exposed a single MTP/PTP interface (class 255/255 or 6/1) and no ADB interface (255/66/1), even with "USB debugging" on. After toggling the setting and replugging, the ADB interface appeared (PID `0x201D`).

### 2. Stock firmware triage

- `getprop`: fake patch level (2026-01 vs vendor 2020-08), copied fingerprint (`MRA58K`), Android 10 Go, MT6739.
- `pm list packages -f -s`: 180 system packages. Filtered out AOSP/Google/MediaTek core and inspected the rest, which surfaced `artificialswitch`, `writeimei` and `Rsota`.
- `dumpsys package`: shared uid 1000 (system), `PERSISTENT` flag, receivers (`CHANGEDIMEI`...).
- Pulled `framework.jar`, `services.jar`, `libandroid_runtime.so` and the suspicious APKs. `strings` on `libandroid_runtime.so` revealed `DexClassLoader` plus the hidden payload paths.
- `/proc/net/tcp6` + `pm list packages -U`: system-uid TLS connections to a Cloudflare IP.

### 3. Recovery groundwork

- mtkclient in BROM: SBC/SLA/DAA all disabled. DA stage 2 failed for lack of a matching preloader (see [[Recovery and Backups]]). A bundled preloader from another MT6739 board got DRAM through, but stage 2 still failed.
- Preloader mode never enumerated long enough on macOS.
- Decision: unlock via the official fastboot path instead ([[Design Decisions]] #5).

### 4. Unlock and first GSI

- `fastboot getvar all`: `super` 4 GiB, A-only, `unlocked: no`, `secure: yes`.
- `fastboot flashing unlock`, then a handmade flags=3 vbmeta on the three vbmeta partitions, then fastbootd, deleting `product`, flashing TrebleDroid A14.
- Booted first try. Verified that `libandroid_runtime.so` no longer contains the loader and the suspicious packages are gone.

### 5. Hardware inventory (root via userdebug)

- `adb root`, then dmesg, `/proc/hw_camera_info`, `/proc/hw_lcm_info`, `/proc/hw_tp_info`, the I2C bus names, camera HAL static info, sensor service, eMMC CID (not published), `/proc/partitions`.
- Firmware backup by `dd` from `/dev/block/by-name/*`, `mmcblk0boot0` (real preloader) and `/dev/block/mapper/vendor`.

### 6. LineageOS

- Researched current GSIs against this vendor (VNDK 29, kernel 4.14): [[Design Decisions]] #3.
- Installed LineageOS 21 td **using `scripts/flash-gsi.sh`**, which validated the script end-to-end.

### 7. Hardware testing and fixes

- Wi-Fi scan (5 GHz found), brightness sysfs readback, sensors, camera HAL, GPS with GPSTest (F-Droid), user tests for audio, calls and camera.
- Bluetooth crash: backtrace → `READ_DEFAULT_ERRONEOUS_DATA_REPORTING` → TrebleDroid's `unsupported.commands` property → `182`, confirmed against TrebleDroid's source.
- Bluetooth connect bug: logcat plus HCI snoop, two wrong hypotheses, then the root cause ([[Bluetooth Deep Dive]]).
- Audio "only from the earpiece": `tinymix` A/B test proved two working transducers.
- USB-C: no `/sys/class/typec`, no driver on the `mtk-usb` I2C device, VBUS-only detection, so no CC Rd.
- "Load average 18": D-state kernel threads, CPU idle.
- USB drops: correlated with a multi-port hub.

### 8. Persistence bug

- After a reboot the Bluetooth fix was gone. `persistent_properties` held the key with an empty value, and logcat showed `PHH: Setting bluetooth workaround to none`. TrebleApp was resetting it. Setting TrebleApp's preference to `mediatek` fixed it. One reboot reproduced the race (4 crashes), and three later reboots had zero.

### 9. Editions and app bundle

- Measured RAM, disabled unused apps, 160 dpi, 0.5× animations, `bg-dexopt`.
- Picked apps, looked up versions in F-Droid's API, downloaded, checked ABIs (`lib/` dirs) and signatures, and cross-checked every SHA-256 against `index-v2.json` before pinning.

## Privacy hygiene for published material

Before anything was pushed, the repo and its full history were grepped for the unit's serial number, eMMC CID, Wi-Fi MAC, chip IDs (ME_ID/SOC_ID), local paths and the author's email. Bluetooth addresses in logs were masked. Commits use a GitHub noreply address.
