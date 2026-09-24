# Installation Guide

> ⚠️ **This erases everything on the phone** and unlocks the bootloader. It's only tested on board `d39g_4m_bml_s26ultra_mini_pt`. You do this at your own risk.

## 0. Before you start

**Check the board.** Enable USB debugging (step 1 below) and run:

```bash
adb shell getprop ro.product.vendor.device
```

It must print `d39g_4m_bml_s26ultra_mini_pt`. If it doesn't, stop and open an issue with the output of:

```bash
adb shell getprop | grep -E 'ro.product.vendor.device|ro.board.platform|ro.build.display.id|ro.vndk.version|ro.boot.dynamic_partitions'
```

**You need:**

| | |
|---|---|
| Computer | Linux or macOS with `adb`, `fastboot`, `python3`, `curl` |
| Cable | USB-A → USB-C. **C-to-C doesn't work** (see [Hardware → USB-C port quirk](Hardware#usb-c-port-quirk)). On USB-C-only computers, use a single C-to-A adapter, not a hub |
| Battery | above 50% |
| Repo | `git clone https://github.com/oauramos/s26mini-lineageos && cd s26mini-lineageos` |

Installing the tools: macOS `brew install android-platform-tools`, Debian/Ubuntu `sudo apt install adb fastboot`.

## 1. Enable developer options

1. Settings → About phone → tap **Build number** 7 times.
2. Settings → System → Developer options:
   - **OEM unlocking**: on
   - **USB debugging**: on
3. Plug in the phone and accept **"Allow USB debugging?"** (tick "Always allow").

Check: `adb devices` lists the phone as `device`.

## 2. Download the GSI

**Recommended:** LineageOS 21 td by AndyYan, file **`lineage-21.0-<date>-UNOFFICIAL-arm64_bvN.img.gz`**:
<https://sourceforge.net/projects/andyyan-gsi/files/lineage-21-pre-qpr2-td/>

If SourceForge crawls (one mirror served 264 bytes/s during testing), force a mirror by adding `?use_mirror=cfhcable` or `?use_mirror=gigenet` to the download URL.

Don't use `vndklite`, `a64`, EROFS builds, or GSIs that require Android 11+ vendors.

Decompress it:

```bash
gunzip lineage-21.0-*-arm64_bvN.img.gz
```

## 3. Flash

```bash
scripts/flash-gsi.sh path/to/lineage-21.0-...-arm64_bvN.img
```

When the phone shows the unlock warning, press **Volume Up** to confirm.

What the script does, and how long each step takes:

| Step | Command | Time |
|---|---|---|
| Board + OEM-unlock check | `getprop` | – |
| Reboot to bootloader | `adb reboot bootloader` | ~15 s |
| Unlock (**wipes**) | `fastboot flashing unlock`, confirm on phone | up to ~3 min |
| Disable AVB | flash flags=3 vbmeta to `vbmeta`, `vbmeta_system`, `vbmeta_vendor` | <1 s |
| Userspace fastboot | `fastboot reboot fastboot` | ~20 s |
| Remove stock product | `fastboot delete-logical-partition product` | <1 s |
| Flash system | `fastboot flash system <img>` (resizes automatically) | ~3 min |
| Wipe data | `fastboot -w` | <1 s |
| Reboot | | first boot 2–5 min |

The message `Erase successful, but not automatically formatting` is normal: Android formats userdata on first boot.

The phone shows an **orange-state** warning on every boot. That's expected with an unlocked bootloader.

## 4. First boot

Go through the LineageOS setup. Then enable developer options and USB debugging again (they reset with the wipe).

## 5. Choose an edition

See [[Editions and Apps]] for the full comparison.

**Full:**

```bash
scripts/post-install.sh
scripts/install-apps.sh
```

**Termux edition:**

```bash
scripts/post-install.sh
scripts/profile-termux.sh
```

`post-install.sh` is required for both: it fixes the Bluetooth crash loop.

## 6. After installing

1. **Back up your calibration partitions and preloader** while root is still available: [[Recovery and Backups]].
2. Open **F-Droid** once so it refreshes the repo and offers updates.
3. **Turn USB debugging off.** These are `userdebug` builds, so ADB gives root.

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `adb devices` empty | C-to-C cable or hub. Use A-to-C, directly or through a single adapter |
| `adb devices` shows `unauthorized` | Accept the prompt on the phone. If it never appears, toggle USB debugging and use "Revoke USB debugging authorizations" |
| USB debugging "on" but still MTP only | Toggle it off/on, replug, set USB mode to "File transfer" |
| `fastboot flashing unlock` hangs | Waiting for the on-screen confirmation: press **Volume Up** |
| Script says OEM unlocking not allowed | Enable Developer options → OEM unlocking (needs internet on some units) |
| Bluetooth turns itself off | Run `scripts/post-install.sh` |
| Bootloop after flashing | Flash another GSI (TrebleDroid Android 13 `ci-20230905` is a known-good fallback), see [[Recovery and Backups]] |
| ADB drops randomly | USB hub. Use a single adapter or a USB-A port |
| `wm density`, animations reset | They survive reboots, not a factory reset. Re-run `scripts/optimize.sh` |
