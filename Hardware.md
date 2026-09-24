# Hardware

Everything here was read from a running unit (dmesg, `/proc/hw_*_info`, the I2C bus, camera HAL, sensor service, fastboot variables and BROM). Batches sold under the same name may use different panels, sensors or boards. Check yours before trusting this page.

## Identity

| | |
|---|---|
| Marketed as | Samsung "S26 ULTRA Mini" (**no such Samsung model exists**) |
| `ro.product.brand` / `manufacturer` | `alps` (MediaTek's reference-design name) |
| Board / device | `d39g_4m_bml_s26ultra_mini_pt` |
| Stock build | `VK-D39G-4M-XJ9RQ0C4-3+16-BML-S26 ULTRA Mini-PT-20260227` |
| MediaTek BSP | `alps-mp-q0.mp1-V9.122.1` (Android 10 / Q) |
| Build fingerprint (stock) | `alps/full_f202_f22_p10/f202_f22_p10:10.0/MRA58K/...`, copied from another device (`MRA58K` is an Android 6 build ID) |
| USB IDs | VID `0x0E8D` (MediaTek). PID `0x2008` MTP, `0x200B` PTP, `0x201C/0x201D` with ADB, `0x0003` BROM |

## Platform

| | |
|---|---|
| SoC | MediaTek **MT6739WA**, BROM hw code `0x699`, hw subcode `0x8a00`, hw ver `0xca00` |
| CPU | 4 × Cortex-A53, arm64 (`arm64-v8a`, plus 32-bit `armeabi-v7a`) |
| GPU | Imagination **PowerVR Rogue GE8100**, OpenGL ES 3.2 |
| RAM | ~3 GB (2,990,228 kB) |
| Storage | eMMC, 14.9 GB raw, manufacture date **05/2019** (older than the phone, likely reused) |
| Kernel | Linux **4.14.141**, clang 9.0.3, built 2026-02-26. **No source released** (GPL violation) |
| PMIC | MT635x family (kernel IRQ names it `mt6358`, auxadc `mt635x-auxadc`) |

## Display and input

| | |
|---|---|
| Panel | `axs15260_384x854_dsi_vdo_truly_ips_incell`: **384 × 854**, IPS, in-cell touch, MIPI DSI video mode, 60 Hz |
| Density | 190 dpi reported by stock/GSI. **160 dpi** recommended (see [[Editions and Apps]]) |
| Touch controller | `axs_ts` (AXS15260, I2C `0-003b`) |
| LCD bias | I2C `0-003e` |
| Keys | `mtk-kpd` (power, volume up/down) |

## Cameras

| Position | Sensor | Pixel array | Notes |
|---|---|---|---|
| Back (main) | OmniVision **OV9760** MIPI RAW | 1496 × 1126 (**~1.7 MP**), active 1470 × 1100, physical 5.28 × 3.92 mm | VCM autofocus (I2C `2-0072`), LED flash (`strobe_main`, I2C `1-0063`) |
| Front (sub) | GalaxyCore **GC2355** MIPI RAW | 1600 × 1200 (**2 MP**) | the front camera has a higher resolution than the back one |

## Connectivity

| | |
|---|---|
| Wi-Fi / BT / GPS / FM | MT6739 integrated **CONNSYS** (WMT stack), chipid `0x6739`, patch `20200629194517a`, FM `mt6627` |
| Wi-Fi bands | **2.4 GHz and 5 GHz** (5 GHz confirmed by scan) |
| Bluetooth | MediaTek controller via `/dev/stpbt`, HAL `android.hardware.bluetooth@1.0` (mtk). See [[Bluetooth Deep Dive]] |
| GPS | MediaTek `agpsd`, works without Google A-GPS (first fix is slower) |
| Modem | `MOLY.LR12A.R3.MP.V123.8`, LTE, dual SIM, MediaTek RIL (`ccmni*` interfaces) |
| NFC | none |
| Fingerprint | a HAL (`IBiometricsFingerprint@2.1`) is registered, but **no sensor device node exists**. Probably no real sensor |

## Sensors (I2C map)

| Bus-address | Name | What it is |
|---|---|---|
| `0-003b` | cap_touch | AXS15260 touch |
| `0-003e` | i2c_lcd_bias | display bias supply |
| `1-0018` | gsensor | accelerometer |
| `1-0026` | gsensor_stk | accelerometer (Sensortek alternate part) |
| `1-0051` | alsps | ambient light + proximity |
| `1-0063` | strobe_main | camera flash driver |
| `2-0010` | camera_main | OV9760 |
| `2-0036` | camera_sub | GC2355 |
| `2-0060` | mtk-usb | USB/switch device, **no driver bound** (see USB-C below) |
| `2-0072` | camera_main_af | autofocus VCM |
| `3-006b` | psc2965 | charger IC |

Android exposes three sensors: **accelerometer, light, proximity**. There's **no gyroscope and no compass**, so screen rotation works but compass/AR apps don't.

## Audio

- MediaTek integrated codec, ALSA card `mt-snd-card`, ACCDET headset detection.
- **Two transducers**: a loudspeaker driven by an external amp (`Ext_Speaker_Amp`, GPIO-controlled) and an earpiece (`Voice_Amp`).
- The loudspeaker sits inside the upper body, so media audio seems to come from near the earpiece. Routing is correct (`AUDIO_DEVICE_OUT_SPEAKER`, speaker amp on). It's just where the part is. The lower grille is decorative.
- Mixer controls of note: `Speaker_Amp_Switch`, `Ext_Speaker_Amp_Switch`, `Voice_Amp_Switch`, `Receiver_Speaker_Switch`, `Headset_Speaker_Amp_Switch`.

## Power

| | |
|---|---|
| Battery | Li-ion, reports **2946 mAh** full charge |
| Charging | ~1.5 A setting, **USB-A sources only** (see below) |

## USB-C port quirk

The connector is USB-C, but the board has **no Type-C controller** (no `/sys/class/typec`, and the `mtk-usb` I2C device has no driver) and apparently no 5.1 kΩ **Rd** pull-downs on CC1/CC2. The phone only reacts to VBUS (`usb_cable_connected vbus_exist=1`).

| Setup | Data | Charging |
|---|---|---|
| USB-A port → A-to-C cable | ✅ | ✅ |
| USB-C port → **C-to-C** cable | ❌ | ❌ (confirmed) |
| USB-C port → C(male)-to-A(female) adapter → A-to-C cable | ✅ | ✅ |

A USB-C host or charger only turns on VBUS after it detects Rd on CC. This phone never presents it. A USB-A port always supplies VBUS, and an A-to-C cable carries the needed resistor. **Hardware fix:** solder 5.1 kΩ resistors from CC1 and CC2 to GND at the connector.

Cheap USB hubs made the ADB link drop on the test unit. A single adapter was more stable.

## Partition map

eMMC, 14.9 GB. Sizes from `/proc/partitions` and fastboot.

| Partition | Size | Notes |
|---|---|---|
| preloader (eMMC `boot0`) | 4 MB | MT6739 Q preloader. Needed for mtkclient DRAM init, see [[Recovery and Backups]] |
| boot_para, para | <1 MB | |
| recovery | 24 MB | stock recovery |
| vbmeta, vbmeta_system, vbmeta_vendor | 8 MB each | AVB. Replaced with flags=3 (disabled) images by the installer |
| frp | 1 MB | factory-reset protection |
| expdb | 20 MB | crash dumps |
| **nvcfg / nvdata / nvram / proinfo** | 8 / 32 / 5 / 3 MB | **IMEI, Wi-Fi/BT MAC, RF calibration. Back up, never share** |
| md_udc | 22 MB | |
| metadata | 32 MB | encryption metadata |
| protect1 / protect2 | 8 / 10 MB | modem protected data |
| seccfg | 8 MB | lock state |
| sec1 | 2 MB | |
| md1img / md1dsp | 64 / 16 MB | modem firmware |
| spmfw, mcupmfw | 1 MB each | power management firmware |
| gz1 / gz2 | 16 MB each | GenieZone hypervisor |
| lk / lk2 | 1 MB each | little kernel (bootloader) |
| loader_ext1/2 | 64 KB each | |
| boot | 24 MB | kernel + ramdisk |
| logo | 8 MB | boot logo |
| dtbo | 8 MB | device tree overlays |
| tee1 / tee2 | 5 / 12 MB | trusted execution environment |
| **super** | **4096 MB** | dynamic: `system` (stock 2.09 GB), `vendor` (473 MB), `product` (stock 743 MB, **deleted by the installer**) |
| cache | 432 MB | |
| flashinfo | 16 MB | |
| userdata | ~9990 MB | |

Treble facts relevant to GSIs: `ro.treble.enabled=true`, `ro.vndk.version=29`, `ro.boot.dynamic_partitions=true`, A-only (no slots), GSI format **arm64 A/B-style (system-as-root)**, `ro.oem_unlock_supported=1`.

## BootROM security

From mtkclient in BROM mode:

| | |
|---|---|
| SBC (secure boot) | **disabled** |
| SLA (serial link auth) | **disabled** |
| DAA (download agent auth) | **disabled** |
| Root cert required | no |
| Mem read/write auth | no |

The BROM is fully open, so anyone with USB access can read and write the whole flash. That's great for recovery and bad for physical security (see [[Security Model]]).
