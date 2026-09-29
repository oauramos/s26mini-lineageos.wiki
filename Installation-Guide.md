# Installation Guide

> ⚠️ **This erases everything on the phone** and unlocks the bootloader. It's only tested on board `d39g_4m_bml_s26ultra_mini_pt`. You do this at your own risk.

There are two ways: the **installer** (one program, recommended) and the **manual way** with the shell scripts (to see and control each step).

## The easy way: the installer

A single program for macOS, Windows and Linux. It needs nothing installed: it downloads `adb`/`fastboot` from Google itself.

| System | Download | Status |
|---|---|---|
| macOS (Intel + Apple Silicon) | [s26mini-installer-macos.zip](https://github.com/oauramos/s26mini-lineageos/releases/latest/download/s26mini-installer-macos.zip) | tested end to end |
| Windows | [s26mini-installer-windows.exe](https://github.com/oauramos/s26mini-lineageos/releases/latest/download/s26mini-installer-windows.exe) | experimental |
| Linux x86_64 / arm64 | [amd64](https://github.com/oauramos/s26mini-lineageos/releases/latest/download/s26mini-installer-linux-amd64.tar.gz) · [arm64](https://github.com/oauramos/s26mini-lineageos/releases/latest/download/s26mini-installer-linux-arm64.tar.gz) | experimental |

**What you do:**

1. On the phone: Settings → About phone → tap **Build number** 7×, then Developer options → **OEM unlocking** and **USB debugging** on.
2. Plug it in with a **USB-A → USB-C** cable and run the installer.
3. Answer: language, version (**without Google** or **with Google Play**), app bundle, Aurora Store.
4. Tap **Allow** on the phone's USB debugging prompt, type `APAGAR`/`ERASE` to confirm, and press **Volume Up** if the bootloader is still locked.

**What it does by itself:** downloads the LineageOS image, the tools and the apps, checks every file against a pinned SHA-256 (the images also match SourceForge's MD5s), checks the board, unlocks, disables AVB, flashes, waits for the first boot (the `userdebug` GSIs start with ADB on, so you don't touch the phone again), applies the device fixes (Bluetooth, front-camera cutout), **backs up** the preloader and `nvram`/`nvdata`/`nvcfg`/`proinfo` to `~/S26mini-backup-<serial>`, installs the chosen apps and turns USB debugging off. About 15 minutes plus downloads (~1.2–1.4 GB).

**Opening it:**

- **macOS:** unzip, then right-click `S26mini-Installer` → **Open** → **Open** (or System Settings → Privacy & Security → **Open Anyway**). The binary isn't notarized yet.
- **Windows:** SmartScreen → **More info** → **Run anyway**. If the phone isn't seen in fastboot mode, Windows is missing a USB driver: install [Google's USB driver](https://developer.android.com/studio/run/win-usb) and point the "Android" device to it in Device Manager.
- **Linux:** `tar xzf s26mini-installer-linux-*.tar.gz && ./s26mini-installer`. If the phone shows as "no permissions", install udev rules (`sudo apt install android-sdk-platform-tools-common` on Debian/Ubuntu, `android-udev` on Arch) and replug.

**Advanced options:** `-lang pt|en`, `-image <file.img>` (flash your own GSI), `-skip-flash` (only fixes, backup and apps on a phone already running LineageOS), `-keep-adb` (leave USB debugging on).

## The manual way (scripts)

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

**Recommended:** LineageOS 21 td by AndyYan, file **`lineage-21.0-<date>-UNOFFICIAL-arm64_bvN-vndklite.img.gz`** (with Google Play: `...-arm64_bgN-vndklite-signed.img.gz`):
<https://sourceforge.net/projects/andyyan-gsi/files/lineage-21-pre-qpr2-td/>

If SourceForge crawls (one mirror served 264 bytes/s during testing), force a mirror by adding `?use_mirror=cfhcable` or `?use_mirror=gigenet` to the download URL.

Take the **`vndklite`** variant: it's the only one with a writable `/system`, which the front-camera fix needs (the plain `bvN` boots fine but its ext4 uses `shared_blocks` and can't be written). It still ships the VNDK 29 APEX this vendor needs; audio, camera, radio, GNSS, Wi-Fi and Bluetooth were checked on it. Don't use `a64`, EROFS builds, or GSIs that require Android 11+ vendors.

Decompress it:

```bash
gunzip lineage-21.0-*-arm64_bvN-vndklite.img.gz
```

## 3. Flash

```bash
scripts/flash-gsi.sh path/to/lineage-21.0-...-arm64_bvN-vndklite.img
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
