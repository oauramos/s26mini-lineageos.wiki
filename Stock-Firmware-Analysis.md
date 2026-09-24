# Stock Firmware Analysis

Unit analysed: sealed, brand-new "S26 ULTRA Mini" bought in Brazil (September 2026), powered on straight out of the box, with no user app ever installed. Every unit running the same firmware build is expected to carry the same code.

Build: `VK-D39G-4M-XJ9RQ0C4-3+16-BML-S26 ULTRA Mini-PT-20260227`

## Summary

| Finding | Severity |
|---|---|
| Hidden DEX loader in `libandroid_runtime.so`, which runs inside every app | **Critical** |
| System-privileged IMEI-rewriting apps | High (and illegal to use in Brazil) |
| Persistent Chinese FOTA client running as system uid | High |
| Faked security patch level and copied build fingerprint | High (the phone lies about its own security) |
| Faked device identity ("Samsung S26 ULTRA Mini") | Consumer fraud |
| Unexplained TLS connections from the system uid | Unknown |

## 1. The backdoor loader

`/system/lib/libandroid_runtime.so` and `/system/lib64/libandroid_runtime.so` are loaded by **Zygote**, the process every Android app is forked from. Code in this library runs inside **every app process**: banking, messaging, browser, everything.

The stock copies contain strings that have no business in AOSP's runtime library:

```
dalvik/system/DexClassLoader
classOfDexClassLoader
dexClassLoaderInitArgRtnT
/data/local/tmp/.SystemConfig
/data/local/tmp/.SystemData
/sdcard/.SystemConfig
/sdcard/.SystemData
/sdcard/Android/media/JpgConfig
/sdcard/Android/media/JpgData
```

Put together: native code in the runtime can build a `DexClassLoader` and load Java code from **hidden files** (dot-files, or files disguised as JPEG config in `Android/media`) into whatever process it's running in. That's the architecture of the factory-firmware backdoors publicly documented as **Triada** and **Keenadu**. We didn't reverse the loader far enough to attribute it to a specific family, so this project says "Triada/Keenadu-style".

On the unit analysed, **none of the payload files existed yet**. The loader was installed and armed, waiting for a payload. The pre-installed FOTA service (below) runs as system and can write files, which makes it a plausible delivery channel.

A clean AOSP `libandroid_runtime.so` never references `DexClassLoader` or shared-storage paths.

## 2. Pre-installed privileged apps

| Package | Path | Runs as | Behaviour |
|---|---|---|---|
| `com.example.artificialswitch` | `/system/app/ArtificialSwitchQmx` | system (uid 1000) | Broadcast receivers `android.intent.action.CHANGEDIMEI`, `CHANGESIMEI`, `LYSCHANGESYSTEMPRO`: rewrites IMEIs and system properties. This is how the phone fakes its model and specs |
| `com.lys.writeimei` | `/system/app/WriteIMEI` | system | IMEI writer |
| `com.abfota.systemUpdate` (Rsota, v7.4.1) | `/system/app/Rsota` | system, `PERSISTENT` | FOTA client. Holds location (incl. background), camera, call, download-manager, package-management and many other privileged permissions |
| `com.andromeda.androbench2` | `/system/app/Androbench` | normal app | Storage benchmark. Odd thing to preinstall on a phone that fakes its storage specs |
| `com.yunji.agingtest`, `org.chivin.factorymode`, `ma.android.com.mafactory` | priv-app / app | system / phone uid | Factory test tools left in the production image |
| `cn.heils.faceunlock` | `/system/priv-app/HeilsFaceUnlock` | system | Third-party face unlock |

The package name `com.example.*` is Android Studio's default placeholder: the IMEI tool never even got a real package name.

## 3. The phone lies about itself

| What it claims | Reality |
|---|---|
| Samsung S26 ULTRA Mini | `alps` generic board `d39g_4m_bml_s26ultra_mini_pt` |
| Security patch **2026-01-05** | Vendor patch **2020-08-05**, kernel 4.14.141, MediaTek Q BSP |
| Android 10 | Android 10 **Go** (low-RAM edition, GMS Go `10_202102.go`) |
| Its own build fingerprint | Copied: `alps/full_f202_f22_p10/f202_f22_p10:10.0/MRA58K/...`. `MRA58K` is an **Android 6.0** build ID |
| Flagship specs | 1.7 MP back camera, 2 MP front, 384×854 display, MT6739 (2018 entry-level SoC) |

A faked patch level means security apps and users are told the phone is patched against 5+ years of vulnerabilities it isn't patched against.

## 4. Network activity

At first inspection (Wi-Fi on, no apps opened), the **system uid (1000)** had 4 established TLS connections (port 443) to `104.21.77.91`, a Cloudflare-fronted address with no reverse DNS. That's not a Google address. Google traffic from Play Store (uid 10107) went to `172.217.x.x` as expected. Without root on the stock image, the connections couldn't be tied to a specific process. Many system-uid packages share uid 1000, Rsota included.

## 5. What else was checked

- **SELinux:** enforcing. **Verified boot:** green, bootloader locked with the manufacturer's keys.
- **Device admins, accessibility services:** none enabled. **Notification listener:** only the launcher.
- **User-installed apps:** none (clean box).
- **Vendor partition** (later, with root on the GSI): string scan for the loader paths, `abfota` and `adups` came back clean. The only `adups` hit was a false positive: `__builtin_ia32_loadups*` symbols in the PowerVR OpenCL library.

## Indicators of compromise

SHA-256 of the stock files (build above):

```
f3eed959fab6b12cba0505567d81d3d6f16ce62202cd73ca53118c93aa423feb  /system/lib64/libandroid_runtime.so
aaf6f3fa95fccb888b320feed1479f0e552c80834577f816c40f03e281c74f1e  /system/lib/libandroid_runtime.so
3f65d528ce42e939ab46d1a7a8d2cab18e91ee34b742f5201f440e14112ec978  /system/framework/framework.jar
2d55940e2933ef9fe0b6ffaa2ede9ab96a754f7aa342845201bf0eb94fa39fb6  /system/framework/services.jar
5e1f993880c812c86de20a2f937b78cde847e486437af45c7903e2f70909fdd6  /system/app/ArtificialSwitchQmx/ArtificialSwitchQmx.apk
1137bcbd37e87500771d190178ff2e852a459886cc14f44f7a7f67c7bef08de9  /system/app/WriteIMEI/WriteIMEI.apk
dd37f33677d268e26bcffd0bcd886cb9d46ead87d7c8f90c49961007353bde52  /system/app/Rsota/Rsota.apk
```

- **Packages:** `com.example.artificialswitch`, `com.lys.writeimei`, `com.abfota.systemUpdate`
- **Files:** `/sdcard/.SystemConfig`, `/sdcard/.SystemData`, `/data/local/tmp/.SystemConfig`, `/data/local/tmp/.SystemData`, `/sdcard/Android/media/JpgConfig`, `/sdcard/Android/media/JpgData`
- **Network:** `104.21.77.91:443` from uid 1000 (observed, not attributed)

Samples are **not** distributed in this repository.

## Check a phone yourself (no root)

```bash
adb shell getprop ro.product.vendor.device          # d39g_4m_bml_s26ultra_mini_pt ?
adb shell getprop ro.vendor.build.security_patch    # 2020-08-05 = the real patch level
adb shell pm list packages | grep -E 'artificialswitch|writeimei|abfota'
adb pull /system/lib64/libandroid_runtime.so && strings libandroid_runtime.so | grep -E 'DexClassLoader|SystemConfig|JpgConfig'
```

Any hit on the last two means the phone carries this firmware.
