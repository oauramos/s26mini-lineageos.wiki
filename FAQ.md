# FAQ

### Is my phone infected?

If it's this model with the stock firmware, it carries the **loader**. On the unit analysed the payload files weren't there yet, but the code that would run them was. See [Check a phone yourself](Stock-Firmware-Analysis#check-a-phone-yourself-no-root) for a quick check.

### Will a factory reset remove it?

**No.** It lives in `/system`, which a factory reset doesn't touch. Only replacing the system (this project) removes it.

### Is it really a Samsung?

No. Samsung has no "S26 Ultra Mini". It's a generic MediaTek MT6739 board (`alps`) that fakes its model, specs and patch level.

### Does this work on other clones?

Only tested on board `d39g_4m_bml_s26ultra_mini_pt`. Other MT6739/Treble phones may work with the same GSI, but the scripts refuse other boards unless you confirm. Please open an issue with your `getprop` output.

### Why not Android 15 or 16?

Newer GSIs either don't support Android 10 vendors / kernel 4.14 or are stale builds. LineageOS 21 has **September 2026** security patches. See [Design Decisions → why LineageOS 21](Design-Decisions#3-lineageos-21-td-android-14-not-android-1516).

### Can I have Google apps (Play Store, Maps, WhatsApp backups...)?

Pick **With Google Play** in the installer (it flashes the `bgN-vndklite-signed` image), or install Aurora Store for Play Store apps without a Google account. See [Editions and Apps → Google Play](Editions-and-Apps#google-play-optional). Given [[Security Model]], a main Google account on this phone isn't recommended.

### Will I get updates?

LineageOS: flash a newer GSI build from the same maintainer. Read the maintainer's notes first: AndyYan's folders warn against dirty-flashing across build lines, so when in doubt, back up and do a clean flash. Apps: F-Droid updates them. Vendor, kernel and modem: **never**, since the manufacturer publishes nothing.

### Why does USB-C to USB-C not work?

The board is missing the USB-C CC resistors. Use a USB-A to USB-C cable or a USB-A charger. [Hardware → USB-C port quirk](Hardware#usb-c-port-quirk)

### My Bluetooth headphones pair but won't connect.

Turn the headphones off and on once after pairing. [[Bluetooth Deep Dive]]

### Can I change or "fix" the IMEI?

No, and this project won't help with it: altering an IMEI is a crime in Brazil. The clean system removes the IMEI tools the phone shipped with. If your calibration breaks, restore **your own** backup ([[Recovery and Backups]]).

### Can I go back to the stock firmware?

Not supported, and not recommended: the stock system carries the backdoor.

### The phone says "orange state" at every boot.

Expected: the bootloader is unlocked. It's a warning, not an error.

### How much of the 16 GB can I use?

About 10 GB (`userdata`). The rest is system, vendor, modem and firmware partitions.

### Where do I report problems?

GitHub issues on the repo. Include your board name and GSI build, and **never** your IMEI, serial number or `nvram`/`nvdata` dumps.
