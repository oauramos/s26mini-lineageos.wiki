# Bluetooth Deep Dive

Two separate Bluetooth problems showed up on LineageOS 21 (Android 14). This page records how each one was investigated, including the dead ends, so someone can pick it up upstream.

Test accessory: QCY H3 earbuds (A2DP sink + HFP). Tools: `logcat`, the HCI snoop log (`persist.bluetooth.btsnooplogmode=full`, pulled from `/data/misc/bluetooth/logs/btsnoop_hci.log`) and a small Python btsnoop/L2CAP/SDP decoder.

## Problem 1: the stack crashes on start ✅ fixed

```
E bluetooth: hci_layer.cc:162 on_command_status: Received UNEXPECTED command status:UNKNOWN_HCI_COMMAND opcode:0xc5a (READ_DEFAULT_ERRONEOUS_DATA_REPORTING)
F bt_shim_hci: assertion 'was_validated_' failed
```

Backtrace ends in `bluetooth::hci::Controller::impl::read_default_erroneous_data_reporting_handler` → `CommandCompleteView::GetCommandOpCode`.

- The controller's *Read Local Supported Commands* bitmap claims support for `READ_DEFAULT_ERRONEOUS_DATA_REPORTING` (spec: octet 18, bit 2).
- The controller then answers the command with `UNKNOWN_HCI_COMMAND`.
- GD's controller module asserts on the unexpected status, and the process aborts in a loop.

TrebleDroid patches `system/gd/hci/controller.cc` to read `persist.sys.bt.unsupported.commands` and clear bits from the local supported-commands bitmap:

```cpp
uint16_t byte_index = index / 10;
uint16_t bit_index  = index % 10;
local_commands[byte_index] &= ~(1 << bit_index);
```

Hence `182`. The log then shows `Ignoring local supported command 182` and the stack comes up. The value has to be persisted through TrebleApp, see [[Device Fixes and Known Issues]].

## Problem 2: phone-initiated audio connections time out ⚠️ workaround

### Symptom

- Pairing completes (`BOND_BONDED`).
- A2DP and HFP go to CONNECTING, then `CONNECT_TIMEOUT` after 30 s.
- Power-cycle the accessory, let it reconnect by itself, and everything works.

### First hypothesis: the accessory's SDP server hangs ❌ wrong

logcat showed overlapping SDP right after bonding (`SDP already active for peer`) and an A2DP SDP search that seemed to never finish (`A2DP_FindService ... SDP search started`, with no completion log). That suggested the earbuds' firmware choked on concurrent SDP. It was wrong, as the HCI trace showed.

### Second hypothesis: the ACL drops after bonding ❌ wrong

logcat printed `BTM_GetRole: Unable to find active acl` and `bta_av_link_role_ok: Unable to find link role` right before A2DP started. But the HCI snoop shows the **same ACL handle (`0x0032`) stays up** the whole time. No `Disconnection Complete` until the accessory gives up.

### What the HCI trace actually shows

Decoded SDP transactions around the failed attempt:

```
17:25:00.658 >> SDP SvcSearchAttrReq  uuid=1200 (PnP info)
17:25:00.724 >> SDP SvcSearchAttrReq  uuid=0100 (L2CAP, full browse)
17:25:00.738 << SDP SvcSearchAttrRsp  ... 110b 110c 110d 110e 111e ...   (A2DP sink, AVRCP, HFP present)
17:25:01.020 >> SDP SvcSearchAttrReq  uuid=110b (A2DP sink)
17:25:01.028 << SDP SvcSearchAttrRsp  54 bytes, contains 110b            <- valid answer in 8 ms
   ... 30 s of nothing: no L2CAP ConnReq for PSM 0x19 (AVDTP) ...
17:25:31.092 >> SDP (HFP)  then  L2CAP ConnReq psm=0x3 (RFCOMM)         <- only after the A2DP timeout
```

So the accessory answered correctly and quickly. The phone never sent the AVDTP channel request.

A phone-initiated reconnect (earbuds already bonded) makes it clearer:

```
17:29:07.750 >> CreateConnection
17:29:12.596 << ConnComplete status=0x00 handle=0x0033
17:29:12.632 >> L2CAP ConnReq psm=0x1 (SDP) ... ok
17:29:12.667    a2dp_sdp_cback: status: 0                           (logcat)
17:29:12.668    AVDT_ConnectReq ... result=0                        (logcat)
17:29:12.669    btm_sec_auth_timer_timeout: starting authentication (logcat)
17:29:12.670 >> AuthRequested / LinkKeyReply
17:29:12.733 << EncChange (encryption on)
17:29:12.737    btm_sec_encrypt_change: Link is authenticated & encrypted, ignoring this enc change event
   ... no L2CAP ConnReq psm=0x19 ...
17:29:34.871 << DisconnComplete reason=0x13 (remote user terminated)
17:29:34.875    btm_acl_iso_disconnected: ISO disconnection from GD, handle: 0x33
17:29:34.875    l2c_link_sec_comp2: L2CAP got sec_comp for unknown BD_ADDR
```

### Conclusion

- The outgoing ACL is created and tracked by the **GD** layer, but it's **never registered in the legacy ACL table**: `Unable to find active acl`, and on disconnect the legacy stack even takes the classic handle for an **ISO** (LE Audio) handle.
- SDP needs no security and works.
- AVDTP needs an authenticated, encrypted link. That goes through the legacy security manager and L2CAP, which can't find the link. The security-complete callback is dropped (`sec_comp for unknown BD_ADDR`), and the L2CAP `ConnReq` for PSM 0x19 is never sent.
- When the **accessory** initiates (after a power cycle), the connection takes the incoming path, which registers correctly, and everything works.

It's an Android 14 Bluetooth stack integration bug (GD/legacy ACL bookkeeping) with this MediaTek controller, not a problem with the accessory.

### Things tried that didn't help

| Change | Result |
|---|---|
| `bluetooth.gatt.over_bredr.enabled=false` | GATT-over-SDP discovery still ran during bonding. No change |
| `bluetooth.btm.sec.delay_auth_ms.value=1000` | auth started 1 s later as configured. AVDTP still never connected |
| Restarting the phone's Bluetooth after pairing, then connecting from the phone | still phone-initiated, same failure |

### Possible real fixes (not done)

- Patch the Bluetooth APEX (`com.android.btservices`) so outgoing GD connections are registered in the legacy ACL table. That means building the module from TrebleDroid's tree.
- An Android 13 GSI (the stack leans less on GD) might avoid it, at the cost of older security patches.
- Report upstream to TrebleDroid / AndyYan with these traces.

## Reproducing the analysis

```bash
adb root
adb shell setprop persist.bluetooth.btsnooplogmode full
adb shell cmd bluetooth_manager disable; adb shell cmd bluetooth_manager enable
# reproduce, then:
adb pull /data/misc/bluetooth/logs/btsnoop_hci.log
adb logcat -d -v time > bt.txt
```

`btsnoop_hci.log` opens in Wireshark. Turn snoop logging back off afterwards (`persist.bluetooth.btsnooplogmode disabled`): it records traffic content. Mask MAC addresses before sharing logs.
