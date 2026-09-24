# Security Model

What this project fixes, what it doesn't, and how to use the phone accordingly.

## What gets replaced, what stays stock

| Layer | After install | Trust |
|---|---|---|
| `/system` (framework, runtime, system apps) | **LineageOS**, built from source, current patches | ✅ trusted |
| `/product` | deleted | – |
| `vendor` (HALs, blobs) | stock, MediaTek Q BSP (2020) | ⚠️ no indicators found, unpatched |
| Kernel (`boot`) | stock 4.14.141, **no source** | ⚠️ unpatched, unauditable |
| Bootloader (preloader, LK), TEE, GenieZone | stock | ⚠️ |
| Modem firmware (`md1img`) | stock | ⚠️ |
| Wi-Fi/BT firmware (CONNSYS) | stock, patch 2020-06 | ⚠️ |

The backdoor, the IMEI tools and the FOTA client all lived in `/system` and are gone. Everything marked ⚠️ was checked where possible (string scan of `vendor`) but can't be proven clean, and **won't receive security updates**. The kernel in particular carries years of unpatched vulnerabilities.

## Physical access = full access

- The **BootROM is unprotected** (SBC/SLA/DAA off): anyone with the phone and a USB cable can read or write the entire flash, bypassing the lock screen.
- The bootloader is **unlocked** (orange state), so the boot chain isn't verified.
- `userdebug` builds give **root over ADB** when USB debugging is on.

Consequences: if the phone is lost or stolen, assume everything on it is readable, including SSH private keys. File-based encryption helps only if the key can't be recovered, and on an open-BROM device you shouldn't count on that.

## Recommendations

**Don't** use this phone for:

- your main Google account
- banking, payment or government apps
- 2FA / authenticator for important accounts
- anything whose compromise would hurt more than losing the phone

**For SSH use** (the Termux edition's purpose):

1. **Dedicated key.** Generate a key on the phone just for it (`ssh-keygen -t ed25519 -C s26mini`) with a **passphrase**. Never copy your main key onto it.
2. **Restrict it on the server** in `authorized_keys`:
   ```
   from="100.64.0.0/10",no-agent-forwarding,no-X11-forwarding,no-port-forwarding ssh-ed25519 AAAA... s26mini
   ```
   Add `command="..."` if the phone only needs one task. Use a low-privilege user where possible.
3. **Never use agent forwarding** (`ssh -A`) from this phone.
4. **Network isolation.** Put it on a separate VLAN/guest network, or reach servers through a mesh VPN (e.g. Tailscale/WireGuard) with ACLs that allow only port 22 to the specific hosts.
5. **Primitive FTPd** (Termux edition): run it only while transferring, prefer **SFTP with key auth** over plain FTP, and don't leave it running on untrusted networks.
6. **Turn USB debugging off** when you're not flashing or debugging.
7. **Revocable by design.** If the phone goes missing, delete its key from every `authorized_keys` and its node from the VPN. Keep that list somewhere you can reach quickly.
8. **Screen lock** with a PIN, knowing it doesn't stop a BROM-level attacker.

## Supply-chain notes for this repo

- Scripts don't download system images: you fetch the GSI yourself from its maintainer.
- Apps come from F-Droid's official repo, pinned by SHA-256 and cross-checked against F-Droid's index.
- The vbmeta image is generated locally by a ~30-line script you can read.
- No binaries from the stock phone (preloader, samples) are distributed.
