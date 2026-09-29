# Device Fixes and Known Issues

## Hardware status (LineageOS 21 td `20260918`)

| Feature | Status | Notes |
|---|---|---|
| Boot | ✅ | orange-state warning on every boot (unlocked bootloader) |
| Display / touch | ✅ | |
| Brightness | ✅ | backlight follows the slider (`/sys/class/leds/lcd-backlight`) |
| Wi-Fi 2.4 GHz | ✅ | |
| Wi-Fi 5 GHz | ✅ | 5 GHz APs visible in scan (e.g. 5220 MHz) |
| Bluetooth: radio, pairing, accessory-initiated connections | ✅ | needs `post-install.sh` |
| Bluetooth: phone-initiated connections to audio devices | ⚠️ | workaround, see below |
| Mobile data / calls / SMS | ✅ | |
| Audio: loudspeaker, earpiece, headset | ✅ | the loudspeaker sits in the upper body, see [Hardware → Audio](Hardware#audio) |
| Cameras (back + front) | ✅ | |
| GPS | ✅ | no Google A-GPS, so the first fix can take a few minutes |
| Sensors (accelerometer, light, proximity) | ✅ | the phone has no gyro or compass |
| Battery / charging | ✅ | USB-A sources only |
| USB data (ADB/MTP) | ✅ | USB-A → C only |
| Fingerprint | – | no sensor in hardware |

## Fix: Bluetooth crash loop

**Symptom.** Bluetooth turns itself back off. Logcat:

```
E bluetooth: hci_layer.cc: Received UNEXPECTED command status:UNKNOWN_HCI_COMMAND opcode:0xc5a (READ_DEFAULT_ERRONEOUS_DATA_REPORTING)
F bt_shim_hci: assertion 'was_validated_' failed
F libc    : Fatal signal 6 (SIGABRT) ... (bt_stack_manage), pid ... (droid.bluetooth)
```

**Cause.** The MT6739 controller lists `READ_DEFAULT_ERRONEOUS_DATA_REPORTING` (octet 18, bit 2) as supported but rejects it. Android 14's stack aborts instead of ignoring the error.

**Fix.** Mask the command out of the supported-commands bitmap with TrebleDroid's property, using the index format `octet × 10 + bit` = **182**:

```bash
adb shell setprop persist.sys.bt.unsupported.commands 182
```

**Make it stick.** TrebleApp (`me.phh.treble.app`) rewrites `persist.sys.bt.unsupported.*` on every boot from its own *Misc → Bluetooth workarounds* setting (default `none` = empty), racing the Bluetooth start. In testing, one boot saw 4 crashes before Bluetooth gave up. Set that option to **Mediatek**. Its source (`Misc.kt`) writes exactly `182`:

```kotlin
"mediatek" -> {
    // 182 - READ_DEFAULT_ERRONEOUS_DATA_REPORTING
    SystemProperties.set("persist.sys.bt.unsupported.commands", "182")
```

`scripts/post-install.sh` sets both the property and TrebleApp's preference (`key_misc_bluetooth=mediatek` in `/data/data/me.phh.treble.app/shared_prefs/me.phh.treble.app_preferences.xml`). You can also do it by hand in **Phh Treble Settings → Misc → Bluetooth workarounds → Mediatek**. Verified over three consecutive reboots with zero crashes.

On a **fresh install** TrebleApp hasn't created its preferences file yet, so the scripts and the installer create it (owned by `system`, mode 660, SELinux label restored with `restorecon`). Verified: after a reboot the property is still `182` and Bluetooth has zero crashes.

## Fix: front camera covers the top of the screen

The selfie camera sits inside the panel, ~7.2 mm (~71 px) from the top, and hides whatever is drawn behind it. The GSI doesn't know it's there, so the status bar is too short and apps draw under the lens.

The fix is a tiny static overlay ([`overlay/`](https://github.com/oauramos/s26mini-lineageos/tree/main/overlay) in the repo) that declares a **60×72 px** rounded notch, centred (in the cutout path `x=0` is the screen centre). The status bar grows to 72 px with the clock and icons on either side, apps start below it, and the notch is filled black. The size was tuned on the device a few pixels at a time.

`post-install.sh` and the installer copy it to `/system/product/overlay/` and reboot. What it took to get there:

- **Runtime overlays don't last.** `cmd overlay fabricate` works instantly, but these GSIs drop fabricated overlays on every reboot.
- **Only the `vndklite` images have a writable `/system`.** The plain `bvN`/`bgN-signed` ext4 uses `shared_blocks` (ro_compat `0x4000`), which the kernel mounts read-only, and `adb remount` only gets a temporary overlay here.
- **ext4's runtime reserve.** The image has ~1–2 MB free, less than `/sys/fs/ext4/dm-0/reserved_clusters` (4096 clusters = 16 MB), so writes fail with `ENOSPC`. The scripts set it to 0 for the copy and put it back.
- `/vendor/overlay` would survive reinstalls, but the stock vendor is full (109 MB of it is a preinstalled TikTok that LineageOS never loads).

Undo: `adb root`, `adb shell "mount -o rw,remount / && rm /system/product/overlay/S26miniCutout.apk"`, reboot.

## Known issue: phone-initiated Bluetooth audio connections

**Symptom.** Pairing works, but the phone-started connection (the first one after pairing, or tapping "Connect") sits in "Connecting" and times out after 30 s. The accessory may stay in pairing mode.

**Workaround.** **Power-cycle the accessory once** after pairing. Connections started by the accessory work, and it reconnects by itself from then on.

**Cause.** An Android 14 stack bug with this controller: the outgoing ACL link is never registered in the legacy ACL table, so AVDTP's secured L2CAP channel is never opened. Full analysis with HCI traces: [[Bluetooth Deep Dive]].

## Known issue: USB-C ↔ USB-C

Doesn't work for data or charging: the board has no Type-C CC logic. Use USB-A → C. See [Hardware → USB-C port quirk](Hardware#usb-c-port-quirk).

## Not an issue: load average ~18

`uptime` shows a load average around 18 on a 4-core CPU, yet `top` shows ~92% idle. About 17 MediaTek kernel threads (`battery_thread`, `charger_thread`, `wdtk-0..3`, `ccci_*`, `disp_check`, `hang_detect`, gauge threads...) sleep in uninterruptible state (D), and Linux counts D-state tasks in the load average. It's cosmetic.

## Not an issue: audio seems to come from the earpiece

It's the loudspeaker. An A/B test switching mixer paths (`Speaker_Amp_Switch` vs `Voice_Amp_Switch`) confirmed two separate transducers, both working. See [Hardware → Audio](Hardware#audio).

## Not an issue: Google Maps and Google apps fail

Vanilla builds have no Google Play Services. Use Organic Maps or OsmAnd (F-Droid), Aurora Store, or the `bgN-vndklite-signed` (GApps) image. See [Editions and Apps → Google Play](Editions-and-Apps#google-play-optional).

## Other tweaks

| Tweak | How |
|---|---|
| Screen density | `adb shell wm density 160` (reset: `wm density reset`) |
| Faster UI | animations at 0.5× (see [[Editions and Apps]]) |
| MediaTek-specific toggles | **Phh Treble Settings** app (brightness, audio, IMS, etc.) |

## Tested GSIs

| GSI | Android | Patch | Result |
|---|---|---|---|
| **LineageOS 21 td `20260918`** (AndyYan, `arm64_bvN-vndklite`) | 14 | 2026-09-01 | ✅ recommended, writable `/system`; used by the installer |
| LineageOS 21 td `20260918` (AndyYan, `arm64_bgN-vndklite-signed`, GApps) | 14 | 2026-09-01 | ✅ with Google Play; userdebug, ADB on at first boot |
| LineageOS 21 td `20260918` (AndyYan, `arm64_bvN` / `arm64_bgN-signed`) | 14 | 2026-09-01 | ✅ boots, but read-only `/system`: no camera fix |
| TrebleDroid `ci-20240226` (`arm64-ab` vanilla) | 14 | 2024-02-05 | ✅ boots; heavy first minutes, one spontaneous reboot seen |
| TrebleDroid `ci-20230905` | 13 | 2023 | untested fallback |
