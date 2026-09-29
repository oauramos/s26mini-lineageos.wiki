# Design Decisions

Why the project looks the way it does. Each entry lists the options considered, the choice made and the reason for it.

## 1. Replace the phone's software, don't return the phone

The obvious consumer advice is "return it". This project exists for people who keep the phone anyway: it's cheap, it's everywhere in Brazil, and returning it doesn't help the next buyer. Documenting the backdoor and giving people a way out helps everyone who owns one.

## 2. GSI, not a custom LineageOS device port

| Option | Effort | Gain |
|---|---|---|
| **Treble GSI** (chosen) | hours | clean `/system` with a current Android, reusing the vendor HALs |
| Full LineageOS device tree | weeks | device-specific tuning, smaller image |

A full port would still run on **the same stock vendor, kernel and modem**: the kernel source was never published, so there's no way to rebuild or fix it. A port would end up as "LineageOS system + stock vendor", which is exactly what a GSI already is. The phone supports Treble (`ro.treble.enabled=true`, VNDK 29, dynamic partitions), so a GSI is the pragmatic choice. Device-specific problems are fixed with properties and scripts on top of it.

## 3. LineageOS 21 td (Android 14), not Android 15/16

| Candidate | Android | Built | Verdict |
|---|---|---|---|
| **LineageOS 21 td** (AndyYan) | 14 | 2026-09-18, patch **2026-09-01** | ✅ chosen |
| TrebleDroid `ci-20240226` | 14 | 2024-02 | boots, but old patch level |
| LineageOS 22.2 "light" (AndyYan) | 15 | 2025-06 | "light" variants carry few fixes for old vendors |
| LineageOS 23.2 (MisterZtr) | 16 | 2026-05 | author states Android 11+ vendors only; EROFS needs kernel 5.4+ (we have 4.14) |
| TrebleDroid `ci-20250617` | 16 | 2025-06 | "just be happy if it boots" |

The phone has an **Android 10 vendor and a 4.14 kernel**. The "td" (TrebleDroid-based) builds carry the widest set of workarounds for old vendors, including the Bluetooth property this phone needs. A current patch level on Android 14 beats a stale Android 15/16 on a phone meant to hold SSH keys.

## 4. Vanilla (no Google), `arm64_bvN`

- `arm64`: 64-bit userspace and kernel (`ro.product.cpu.abi=arm64-v8a`). `a64` builds (32-bit userspace with 64-bit binder) are for other devices.
- `b`: A/B-style system-as-root image, the correct format for Android-10-launched dynamic-partition devices, even though this phone has no A/B slots.
- `v`: vanilla, no Google apps. Less RAM used, less telemetry, and no Google account tied to a semi-trusted phone. The `bgN` variant exists for people who need Google apps.
- `N`: no built-in superuser. Root over ADB still works because these are `userdebug` builds.
- `vndklite`: plain ext4 instead of deduplicated `shared_blocks`, so `/system` can be written once to add the front-camera overlay. Despite the name it still ships the VNDK 29 APEX this vendor needs.

## 5. Unlock with fastboot, not mtkclient

The BROM is open, so mtkclient could unlock via `seccfg`. But:

- `Developer options → OEM unlocking` + `fastboot flashing unlock` works on this phone, is the documented Android path and asks the user to confirm on screen.
- On macOS, mtkclient needed a code patch (libfuse), and its DA stage 2 failed without this board's own preloader.

mtkclient stays documented as the **recovery** tool, not the install path.

## 6. A handmade vbmeta instead of `avbtool`

Disabling AVB needs an empty vbmeta image with flags = 3 (verity and verification disabled). `avbtool` means checking out AOSP tooling. The header is a documented 256-byte struct, so `tools/make_vbmeta_disabled.py` writes it directly, byte-for-byte identical to `avbtool make_vbmeta_image --flags 3`. It's flashed to `vbmeta`, `vbmeta_system` and `vbmeta_vendor` so no chained partition can enforce verification.

## 7. Delete the stock `product` partition

The stock `product` (743 MB) holds Android 10 apps and overlays: MediaTek Settings, SystemUI and launcher variants, Play Store Go. A newer GSI mounts `/product` if the partition exists, and mixing Android 10 priv-apps with an Android 14 framework is a classic bootloop cause. Deleting it also frees space in `super` for the larger GSI (the LineageOS image is 2.55 GB).

## 8. No stock backup of `/system`

The first flash happened before a full backup was possible: mtkclient failed on macOS, and the stock system has no root. A stock `/system` backup would only restore a backdoored OS, so it wasn't pursued. What **was** backed up, once root was available on the GSI, is everything that matters for recovery: preloader, boot chain, modem, `vendor` and the calibration partitions.

## 9. The preloader is not in the repository

The board's preloader would fix mtkclient's DRAM init for everyone. It's left out because:

- it's a proprietary MediaTek binary, and
- batches sold under the same name may use different boards and DRAM, and flashing or using the wrong preloader can hard-brick a phone.

Instead, [[Recovery and Backups]] shows each owner how to dump **their own** preloader.

## 10. Two editions

People buy this phone for different reasons. The **Full** edition keeps LineageOS as it ships. The **Termux** edition targets the use case that motivated this project: a cheap, dedicated SSH terminal. Disabling (not uninstalling) apps keeps everything reversible with `pm enable`.

## 11. The app bundle is pinned by SHA-256

| Option | Problem |
|---|---|
| "Latest from F-Droid" | whatever the server returns gets installed |
| Pin the signing certificate | LocalSend is v2/v3-signed only; `keytool` can't read that, and `apksigner` isn't on most machines |
| **Pin the exact APK SHA-256** (chosen) | none; each hash was cross-checked against F-Droid's official `index-v2.json` |

Any byte difference aborts the install. Pinned versions age, but F-Droid (installed first) updates them afterwards through its own signed index. The script falls back to `/archive/` when F-Droid retires a version.

## 12. App choices for the Termux edition

| Need | Choice | Why |
|---|---|---|
| App store | **F-Droid** | open source, signed index, keeps the rest updated |
| Terminal / SSH | **Termux** (F-Droid build) | the Play Store build is stale and no longer receives package updates |
| Moving files to/from computers | **LocalSend** | works offline on the LAN, cross-platform, no account |
| SFTP with a GUI | **Material Files** | modern, maintained, built-in SFTP/SMB/FTP/WebDAV client, also the file manager. Termux covers `sftp`/`scp` on the command line |
| Reaching the phone's files from a computer | **Primitive FTPd** | FTP/SFTP server with key auth, starts on demand, small (~11 MB) |
| Browser | **Firefox (Fennec F-Droid)** | Firefox built from Mozilla's source by F-Droid, no telemetry. Replaces LineageOS's Jelly, which is disabled |

## 13. The Bluetooth fix goes through TrebleApp

Setting `persist.sys.bt.unsupported.commands=182` works, but TrebleApp **rewrites** the `persist.sys.bt.unsupported.*` properties on every boot from its own setting (default `none` = empty), in a race with the Bluetooth start. The durable fix is setting TrebleApp's own option to **Mediatek**. TrebleApp's source confirms that option writes exactly `182`. See [[Bluetooth Deep Dive]].

## 14. Accept the Bluetooth connect workaround

Phone-initiated audio connections fail because of an Android 14 stack bug with this controller. Fixing it needs a patched Bluetooth APEX. Downgrading to an Android 13 GSI might avoid it but costs security patches. Power-cycling the accessory once after pairing is a 5-second workaround, so it was accepted and documented.

## 15. Documentation in English, summary in Portuguese

English reaches the LineageOS/XDA/security communities that can fix upstream bugs. The phone is sold in Brazil, so the README has a full Portuguese version and the wiki Home a Portuguese summary.
