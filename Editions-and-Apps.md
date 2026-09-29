# Editions and Apps

The **installer** asks two things: the image (**without Google** or **with Google Play**) and whether to add the **app bundle** (and, without Google, **Aurora Store**). It never disables apps. The two *editions* below belong to the manual scripts.

## Google Play (optional)

The recommended image has no Google services. If you need apps from the Play Store, there are two ways:

| | **Aurora Store** | **Google image (`bgN`)** |
|---|---|---|
| How | installer option, or `--aurora` on `install-apps.sh` / `profile-termux.sh` | installer option, or flash `...-arm64_bgN-vndklite-signed.img` instead of `bvN-vndklite` (wipes the phone) |
| What you get | anonymous Play Store client from F-Droid, APK pinned by SHA-256 | the real Play Store and Play Services |
| Google account | not needed | needed |
| Apps that rely on Play Services (push notifications, Google sign-in, Maps) | limited | work |
| Banking, streaming DRM (Play Integrity) | no | no, this GSI isn't certified |
| RAM | unchanged | Play Services stays resident; ~1.4 GB available after setup (tested) |

Aurora covers most "I need app X that isn't on F-Droid" cases. Pick the Google image only if you need Play Services. microG isn't an option: these builds have no signature spoofing.

With the Google image, Google blocks the Play Store on uncertified devices until you register the phone. The installer prints the GSF ID at the end; by hand: `adb root`, then `adb shell "sqlite3 /data/data/com.google.android.gsf/databases/gservices.db \"select value from main where name='android_id';\""`. Register it at <https://www.google.com/android/uncertified>, wait a few minutes and clear the Play Store's data. See [[Security Model]]: use a secondary Google account, not your main one.

## Editions (manual scripts)

After the first boot you pick one of two editions. Both need `scripts/post-install.sh` first (the Bluetooth fix).

| | **Full** | **Termux edition** |
|---|---|---|
| Goal | a regular phone, LineageOS as it ships | a dedicated SSH/terminal device |
| Commands | `post-install.sh` + `install-apps.sh` | `post-install.sh` + `profile-termux.sh` |
| LineageOS apps | all | essentials only (others **disabled**, reversible) |
| Optimisations | none | animations 0.5×, 160 dpi, setup wizard off, `bg-dexopt` |
| App bundle | ✅ | ✅ + Firefox (default browser) + Primitive FTPd |
| Free RAM (tested) | ~1.3 GB¹ | **~1.9 GB** after boot |

¹ Measured before optimising, with a few apps open (browser, F-Droid, settings), not on a clean boot. A clean-boot figure for the Full edition would be somewhat higher.

## App bundle (both editions)

Installed by `scripts/install-apps.sh` from the official F-Droid repository (`https://f-droid.org/repo/`). Each APK is pinned by SHA-256, cross-checked against F-Droid's `index-v2.json`, and any mismatch aborts the install.

| App | Package | Version (versionCode) | ABI | SHA-256 |
|---|---|---|---|---|
| [F-Droid](https://f-droid.org) | `org.fdroid.fdroid` | 1023052 | universal | `985f5181d48bb6bafd54083a048b391271e0ab28385881cc41294fb01a222762` |
| [Termux](https://termux.dev) | `com.termux` | 0.118.3 (1002) | universal | `e6265a57eb5ca363808488e3b01955958bed93bc0c8a0d281849b363b11027ec` |
| [LocalSend](https://localsend.org) | `org.localsend.localsend_app` | 1.18.2 (643) | arm64-v8a | `82ec3568fba2aa5295b9aae8b76f701d7a4703d86b9f8bad749472038fbaeab3` |
| [Material Files](https://github.com/zhanghai/MaterialFiles) | `me.zhanghai.android.files` | 1.7.5 (40) | universal | `2fe900bf43d725b655008d438f5ca46d0da0f301e3784403b5b96c3fc2df6e8a` |

**Termux edition only** (`install-apps.sh --termux-extras`):

| App | Package | Version (versionCode) | ABI | SHA-256 |
|---|---|---|---|---|
| [Firefox (Fennec F-Droid)](https://f-droid.org/packages/org.mozilla.fennec_fdroid/) | `org.mozilla.fennec_fdroid` | 156.0.0 (1560020) | arm64-v8a | `27f2951376ca1085e0933066c902fdfe4d260916d381e233475c5fd6964f5745` |
| [Primitive FTPd](https://f-droid.org/packages/org.primftpd/) | `org.primftpd` | 8.2 (71) | universal | `d36566e774e2d0446dcbb41438d22e62d198688aac2711ba7afaa6ea2fdd577d` |

What each one is for:

- **F-Droid**: open-source app store. Once installed it updates everything else in this list through its signed index.
- **Termux**: Linux terminal. `pkg install openssh` gives you `ssh`, `sftp`, `scp`. Use the F-Droid build: the Play Store build is abandoned.
- **LocalSend**: send files between phones and computers on the same network, no internet or account. Apps exist for Windows, macOS, Linux, iOS and Android.
- **Material Files**: file manager with built-in **SFTP**, SMB, FTP and WebDAV clients, for browsing a server's files with a GUI.
- **Primitive FTPd**: FTP and **SFTP server** on the phone, so a computer can browse and copy the phone's files (FileZilla, `sftp`, file managers). Material Files is the opposite direction. For SFTP it supports key-based login. Start the server only when you need it, and prefer SFTP over plain FTP.
- **Firefox (Fennec F-Droid)**: Firefox built from Mozilla's source by F-Droid, without telemetry. Third-party builds can't use the "Firefox" trademark. It's set as the **default browser**. It's the heaviest app here (~130 MB, a lot of RAM with many tabs).

## Termux edition: what's kept

| App | Package |
|---|---|
| Settings | `com.android.settings` |
| Launcher | `com.android.launcher3` (Trebuchet) |
| Camera | `org.lineageos.aperture` |
| Clock / alarms | `com.android.deskclock` |
| Calculator | `com.android.calculator2` |
| Files (system picker) | `com.android.documentsui` |
| Keyboard | `com.android.inputmethod.latin` |
| Phh Treble Settings | `me.phh.treble.app` (needed for the Bluetooth fix) |
| Telephony services, SIM toolkit | `com.android.phone`, `com.android.stk` (not user-facing, kept for mobile data) |

## Termux edition: what's disabled

All of these are `pm disable-user`, not uninstalled. Re-enable any with `adb shell pm enable <package>`.

| Group | App | Package | Why |
|---|---|---|---|
| Screensavers | Basic dreams | `com.android.dreams.basic` | unused |
| | Photo table | `com.android.dreams.phototable` | unused |
| Misc | Android easter egg | `com.android.egg` | unused |
| Printing | Built-in print service | `com.android.bips` | no printing |
| | Print spooler | `com.android.printspooler` | no printing |
| Wallpapers | Live wallpaper picker | `com.android.wallpaper.livepicker` | RAM, battery |
| Backup | Seedvault | `com.stevesoltys.seedvault` | not used on a dedicated device |
| Audio | AudioFX | `org.lineageos.audiofx` | unused |
| Media | Eleven (music) | `org.lineageos.eleven` | unused |
| | Glimpse (gallery) | `org.lineageos.glimpse` | Material Files covers browsing |
| | Recorder | `org.lineageos.recorder` | unused |
| Calendar | Etar | `org.lineageos.etar` | unused |
| Browser | Jelly | `org.lineageos.jelly` | **replaced by Firefox**. Jelly plus WebView used ~390 MB in testing |
| Phone | Dialer | `com.android.dialer` | edit `profile-termux.sh` if you need calls |
| | Contacts | `com.android.contacts` | " |
| | Messaging | `com.android.messaging` | " |
| Setup | LineageOS setup wizard | `org.lineageos.setupwizard` | setup is done, and it kept a ~45 MB process around |

> **Need calls/SMS in the Termux edition?** Remove the `com.android.dialer com.android.contacts com.android.messaging` line from `scripts/profile-termux.sh` before running it, or `pm enable` them afterwards.

## Termux edition: optimisations

| Tweak | Command | Undo |
|---|---|---|
| Animations 0.5× | `settings put global {window,transition}_animation_scale 0.5`, `animator_duration_scale 0.5` | set back to `1` |
| Density 160 dpi | `wm density 160` | `wm density reset` |
| Precompile apps | `cmd package bg-dexopt-job` | not needed |
| Setup wizard off | `pm disable-user org.lineageos.setupwizard` | `pm enable ...` |

Why 160 dpi: the panel is 384 × 854. At 190 dpi everything is oversized; 160 fits more rows and columns in Termux while staying readable. 140 dpi works but text gets small.

Measured on the test unit, free RAM (`MemAvailable`) after boot: **1.29 GB → 1.92–1.98 GB**.

## Suggested next steps for SSH use

```bash
# in Termux
pkg update && pkg install openssh
ssh-keygen -t ed25519 -C "s26mini"          # use a passphrase
cat ~/.ssh/id_ed25519.pub                   # add to the server, restricted (see Security Model)
```

See [[Security Model]] for how to limit what this phone's key can do.
