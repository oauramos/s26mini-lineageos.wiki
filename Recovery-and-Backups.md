# Recovery and Backups

## Back up first (5 minutes, do it once)

With a `userdebug` GSI installed, ADB can get root. Dump what you'd need to recover:

```bash
adb root
mkdir -p s26-backup && cd s26-backup

# calibration: IMEI, Wi-Fi/BT MAC, RF calibration. NEVER share these files
for p in nvram nvdata nvcfg proinfo; do
  adb exec-out "dd if=/dev/block/by-name/$p bs=1M" > "$p.img"
done

# preloader: needed for mtkclient DRAM init
adb exec-out "dd if=/dev/block/mmcblk0boot0 bs=1M" > preloader_boot0.img

# boot chain and modem (optional but useful)
for p in lk lk2 boot recovery dtbo tee1 tee2 md1img md1dsp spmfw mcupmfw logo; do
  adb exec-out "dd if=/dev/block/by-name/$p bs=1M" > "$p.img"
done
adb exec-out "dd if=/dev/block/mapper/vendor bs=1M" > vendor.img

shasum -a 256 *.img > SHA256SUMS
```

The whole set is ~870 MB. Keep it offline and private: `nvram`/`nvdata`/`proinfo` contain your IMEI.

Partition paths exist both as `/dev/block/by-name/` and `/dev/block/platform/bootdevice/by-name/`.

## Level 1: the GSI bootloops

The bootloader stays unlocked, so fastboot still works.

1. Hold **Power ~15 s** to force it off.
2. Get to fastboot. With USB connected, `adb reboot bootloader` works if Android gets far enough. Otherwise try the hardware key combo from power-off (commonly **Volume Up + Power** for a boot menu on MediaTek devices, then select Fastboot; the combo **was not verified** on this unit).
3. Flash another GSI: `scripts/flash-gsi.sh other.img`. Known-good fallback: TrebleDroid `ci-20230905` (Android 13).

## Level 2: nothing boots, no fastboot (BROM)

The MT6739 BootROM on this board is **unprotected** (SBC/SLA/DAA disabled), so [mtkclient](https://github.com/bkerler/mtkclient) can read and write the whole flash over USB regardless of what's on it.

**Enter BROM:** phone off → hold **Volume Up + Volume Down** → plug the USB cable (USB-A → C, directly, no hub) → keep holding ~5 s. The screen stays **black**. This was verified on the test unit.

On connection, mtkclient should report:

```
CPU:        MT6739/MT6731/MT8765()
HW code:    0x699
SBC enabled: False
SLA enabled: False
DAA enabled: False
Device is unprotected.
```

### The DRAM / stage-2 problem

mtkclient's download agent needs DRAM initialised, which uses the EMI settings inside a preloader.

| Attempt | Result |
|---|---|
| No preloader | `Stage was't executed. Maybe dram issue ?` |
| Another board's preloader (`preloader_rlk6739_66_c_n1.bin`, bundled with mtkclient) | `DRAM setup passed`, but still `Stage was't executed` |
| This board's own preloader (`mmcblk0boot0` dump) | **expected** to work, **not verified yet**. Please report |

```bash
python mtk.py printgpt --preloader preloader_boot0.img
python mtk.py rl full_backup/ --preloader preloader_boot0.img        # read all partitions
python mtk.py w system system.img --preloader preloader_boot0.img    # write one
```

**Preloader mode** (phone off, no buttons, plug in) never enumerated long enough on the test unit. Use BROM.

### mtkclient on macOS

- Recent mtkclient hard-fails without macFUSE: `OSError: Unable to find libfuse`. `mfusepy` raises `OSError`, not `ImportError`. If you don't need the `fs` mount feature, change the two `except ImportError:` around the `mfusepy` imports to `except (ImportError, OSError):`, in `mtkclient/Library/Filesystem/mtkdafs.py` and `mtkclient/Library/DA/mtk_da_handler.py`.
- pyusb needs libusb: `export DYLD_FALLBACK_LIBRARY_PATH=$(brew --prefix libusb)/lib` (or a Nix `libusb1` path).

## Restoring calibration

If mobile data or Wi-Fi stops working after an experiment (IMEI shows as `0` or invalid, MAC resets), write back **your own** backup:

Write them while Android is **not** running, because `nvdata` is mounted at `/mnt/vendor/nvdata` during normal use and writing a mounted partition can corrupt it:

```bash
adb reboot bootloader
fastboot flash nvdata nvdata.img
fastboot flash nvram nvram.img        # same for nvcfg / proinfo if needed
fastboot reboot
```

If the bootloader refuses these partitions, use mtkclient in BROM (`python mtk.py w nvdata nvdata.img --preloader preloader_boot0.img`). Neither path was exercised on the test unit, because calibration never broke.

Only ever restore the files dumped from the same phone. Writing another phone's calibration clones its IMEI, which is illegal.

## Going back to stock

Not supported. No clean stock system image exists (the stock `/system` carries the backdoor), and there's no reason to go back to it.
