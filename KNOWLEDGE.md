# Z890M Hackintosh: Knowledge Base

Everything learned while building and running macOS Tahoe on this machine, from September to November 2026. It covers what works, what doesn't, why, and the traps.

Last updated: 2026-11-30. Serial number, MLB, UUID, ROM and MAC addresses are left out on purpose.

---

## 1. Hardware and current status

| Part | Details | macOS status |
| --- | --- | --- |
| CPU | Intel Core Ultra 7 265K (Arrow Lake-S, 20C/20T) | Works (CpuTopologyRebuild) |
| Board | Gigabyte Z890M AORUS ELITE WIFI7 ICE (PCI subsystem `0x1458`) | — |
| dGPU | **NVIDIA RTX 5070 Ti 16 GB** (`10de:2c05`), installed late Nov 2026 | Works: NullMoth 3.0, Metal 4 |
| Previous dGPUs | RX 6600 XT (to 10-26), RTX 4070 Super (10-26 to Nov) | see §4 |
| iGPU | Intel Arrow Lake Xe (`8086:7D67`) | Does not work (see §5) |
| Monitor | LG ULTRAGEAR 4K, 180 Hz panel | 5120x2880 HiDPI ("looks like 2560x1440") @ 144 Hz |
| Wi-Fi | Onboard Realtek RTL8922AE Wi-Fi 7 (`10ec:8922`, RP01) | Works: AirPort_RTW89 0.7.1, no root patch |
| Bluetooth | Onboard RTL8922AE (USB `0bda:8922`, port HS10) | Works since 11-30 with a patched BroadTek (see §7) |
| Ethernet | Realtek RTL8125 2.5GbE | Works: LucyRTL8125Ethernet |
| Audio | Realtek ALC897 (HDA `8086:7f50`) | Works: AppleALC `alcid=11` + SimpleHDA |
| Storage | Samsung 9100 Pro 1 TB NVMe (+ HighPoint RAID kexts in /L/E) | Works |
| RAM | 2 × 16 GB DDR5-4800 | — |
| SMBIOS | MacPro7,1 (iMac20,2 earlier) | — |
| macOS | 26.7.1 (25G241) | — |
| OpenCore | 1.0.6 | — |

### Kexts loaded right now (third-party)

From the EFI: Lilu 1.7.2, NVWebKitFixup 0.2.0, RestrictEvents 1.1.6, AppleALC 1.9.7, SimpleHDA 1.0.0, BlueToolFixup 2.7.2, AMFIPass 1.4.1, CpuTopologyRebuild 2.0.2, VirtualSMC / SMCProcessor / SMCSuperIO 1.3.7, USBToolBox 1.2.0, LucyRTL8125Ethernet 1.2.3, AirPort_RTW89 + AirPortRTW89Front 0.7.1, OwlyAirLinkBridge 0.1.0, BroadTek 0.3.0 (patched, see §7), RealtekBluetoothFirmware 1.0.2. The old Wi-Fi stack is also active: IOSkywalkFamily + IO80211FamilyLegacy.

From /Library/Extensions (AuxKC): NullMoth NVRM / NVRMFB / NVAccel / NVRMAGDC 3.0, NMXAudio 1.0.0, HighPoint RR/IOP. NMXGPU / NMXAccel are on disk but don't load usefully (see §5).

### Current boot-args

```
alcid=11 keepsyms=1 -lilubetaall -ibtcompatbeta darkwake=0 -v -amfipassbeta
nvfb=1 nvaccel=1 nvfbheads=4 -nvkmsnosmooth amfi_get_out_of_my_way=0x1 amfi=0x80
ipc_control_port_options=0 nvfbhidpi=1 nmxintel=1
```

`nmxintel=1` is left over from the Intel test driver and does nothing now.

---

## 2. Secure Boot and SecureBootModel (read this first)

BIOS UEFI Secure Boot stays **on** because Windows anti-cheat needs it. All OpenCore `.efi` files (BOOTx64, OpenCore, drivers, tools) are hash-enrolled through Gigabyte's "Enroll Efi Image".

- **`SecureBootModel = Disabled` + BIOS Secure Boot on → `OCB: LoadImage failed - Access Denied`.** Tahoe's `boot.efi` has a malformed 8-byte security directory stub, so the firmware rejects it before it ever checks `db`. Enrolling the hash can't help, and there's no Authenticode certificate to enroll.
- **`SecureBootModel = Default` works with BIOS Secure Boot on.** OpenCore loads `boot.efi` through its own Apple Secure Boot path, so the firmware check is bypassed. Verified with NullMoth loaded (11-01). NullMoth's docs say "Disabled required", but that isn't true here.
- To use `Disabled` (for example for root patching) with BIOS Secure Boot on, set `UEFI > Quirks > DisableSecurityPolicy = true`. Verified working 09-27. **Then boot Windows from the F12 menu (Windows Boot Manager), never through OpenCore**, so anti-cheat sees genuine Secure Boot.
- **The 1401 app resets SBM to `Disabled` on every driver update** (confirmed 11-06). With DSP false that gives Access Denied. Fix: run `sudo ./sbm.sh default`. Check SBM after every 1401 update.
- `csr-active-config` must be in NVRAM > Delete, or OpenCore never overwrites the stored value. Before 10-04 it wasn't, so 0x803 stuck even on USB boots.
- Current target: SBM Default, DSP false, csr `0x0A43` (from 1401).

Helper scripts (project folder, not in the repo): `sbm.sh default|disabled`, `win-via-oc.sh acpi|smbios|dsp|status|undo`, `4070S-efi.sh a|b|revert`.

### Booting Windows through OpenCore (11-01 cleanup)

Leftovers from OpCore-Simplify: 6 ACPI patches applied to all tables without their SSDTs (`_OSI→XOSI` without SSDT-XOSI, HPET `_STA`/`_CRS`, IPIC/RTC/TIMR IRQ). These got disabled. `UpdateSMBIOSMode` changed from `Create` to `Custom` + `CustomSMBIOSGuid` so Windows doesn't see MacPro7,1.

---

## 3. Wi-Fi

### Works: onboard RTL8922AE with FranciumOS AirPort_RTW89

On the internal EFI since 2026-10-31.

- Driver: [FranciumOS-org/Airport_RTW89](https://github.com/FranciumOS-org/Airport_RTW89) **0.7.1-BETA** (since 11-30; 0.7.0 can't join on the 8922AE), `AirPort_RTW89.kext` + plugin `AirPortRTW89Front.kext` (two Kernel > Add entries, MinKernel 23.0.0).
- Kernel > Add order, right after Lilu: BroadTek → OwlyAirLinkBridge → IOSkywalkFamily → IO80211FamilyLegacy → AMFIPass → AirPort_RTW89 → AirPortRTW89Front. Boot-arg `-broadtekp2poff`.
- Kernel > Block: `com.apple.iokit.IOSkywalkFamily` (Exclude) **and `com.apple.driver.AppleEthernetRL` (Exclude)**.
- **No root patch and no IO80211FamilyLegacy binary patch needed.** The system volume stays sealed.
- Result: 802.11ac, 5 GHz, 80 MHz, WPA2/WPA3 Personal, -63 dBm, link 216 Mb/s, about 94/27 Mb/s (limited by the ISP line).
- AWDL/AirDrop is on by default from 0.7 (`-owlyeb1off` turns it off). Not tested here yet.
- Alternative: achcyano/AirportRTW89 v1.0.0, the same lineage. It needs a 3-patch IO80211FamilyLegacy Kernel > Patch set and was only tested on Sequoia. Never booted here. Both drivers match `8922`, so enable only one.
- Caveats: there's a credit dispute (issues #1/#3), and #6 says the release binaries don't match the source.

### Why AppleEthernetRL must be blocked

Tahoe drives the onboard RTL8125 with Apple's `com.apple.driver.AppleEthernetRL`, which links against the native IOSkywalkFamily. Once Skywalk is swapped for the Ventura one, that kext breaks driver matching and the boot hangs right after `PCI configuration end` / AppleAHCI. With it blocked, LucyRTL8125Ethernet takes over `en0`.

### Failed: BCM94360NG (Apple card on an M.2 adapter, PCH RP05)

Tried 09-20 to 10-04 and then abandoned. The card is no longer detected (RP05 isn't active), and Wi-Fi moved to the onboard Realtek. Summary:

- Stack: IOSkywalkFamily 1.2.0 + IO80211FamilyLegacy 1.0.0 + AirPortBrcmNIC + AMFIPass + `-amfipassbeta` + AirportBrcmFixup 2.2.1 + both Blocks + SBM Disabled + DSP + csr 0x803, plus the RP-CORE 1.0.2 `--mode wifi` root patch.
- **Failure:** an intermittent hard freeze or panic during chip init. Only about 2 of ~30 boots succeeded. Symbolicated panic: `NMIPI for unresponsive processor: TLB flush timeout`, with the stuck CPU in `AirPort_BrcmNIC` `_ai_clear_backplane_to_per_core ← _read_bpt_reg ← _wlc_bmac_corereset ← _wlc_bmac_attach ← wlcStart`. A PCIe backplane register read never completes.
- Ruled out: `brcmfx-aspm` 0/255/258, `brcmfx-delay` 15000/30000/60000/120000 (the delay just moves the hang), AirportBrcmFixup on/off, DebugEnhancer, BIOS ASPM on/off, VT-d off, Package C-state limit, cold boot, NVRAM reset, W_DISABLE pins taped, root patch present/absent.
- **Windows froze at chip init too.** Only the first boot after installing the driver worked. So this is a platform/PCIe-path problem with the adapter + Arrow Lake RP05, not macOS.
- Other dead ends: DW1820A/BCM4350 via AppleBCMWLANCompanion (no WPA2/AWDL, broken on 26.3+), OCLP-Mod 3.1.9 (boot failure on 26.5), OCLP-CustoMac root patch (useless without the kernel side).
- Stale `usbserial.kext` (com.wch.usbserial) in /L/E blocked AuxKC rebuilds. Delete it from /L/E and /Library/StagedExtensions.

---

## 4. Graphics: NVIDIA with the NullMoth driver

### Driver basics

- [nullmoth/nvidia-macos-driver](https://github.com/nullmoth/nvidia-macos-driver), installed through the **1401** Mac app. The kexts go into /Library/Extensions (AuxKC), not the EFI.
- 1401 sets these: boot-args `nvfb=1 nvaccel=1 nvfbheads=4 -nvkmsnosmooth amfi_get_out_of_my_way=0x1 amfi=0x80 ipc_control_port_options=0`, csr `0x0A43`, **SBM Disabled (reset it to Default!)**, ResizeGpuBars 13, ResizeAppleGpuBars -1, Kernel > Block `com.apple.iokit.IONDRVSupport`, and Misc > Tools `NullMothSafe.efi`. It does **not** set DisableSecurityPolicy.
- WhateverGreen and `agdpmod=pikera` are off (AMD only). Otherwise you'd need `gfxrst=4`.
- Bootguard (`/Library/NullMoth/bootguard.log`) rolls back automatically if the new driver fails to bring up the display twice.
- Undo a fork install: `sudo ./uninstall.sh /Library/NullMoth/backup-<id>`.

### RTX 5070 Ti (current, Nov 2026)

Running NullMoth 3.0 + NMXAudio. Metal 4, 16 GB, 5K HiDPI @ 144 Hz on the LG. Booted fine on 11-30. Things not yet checked on this card: NVENC, display sleep/wake, Terminal launch, and whether the GPU swap reset SBM.

### History and issues from the RTX 4070 Super period (driver 2.6.x to 3.0)

- **HiDPI:** NullMoth only offers 4K and 1080p HiDPI by default. Fixed with the display override `DisplayProductID-5ce2` (backing sizes 5120x2880 / 4480x2520 / 3200x1800) + `nvfbhidpi=1`. The installer is `4070S-HiDPI/install.sh`.
- **Driver 2.9 crashed Terminal.app** (`CA::OGL::MetalContext::create_pipeline_state`, "Vulkan is not up in this process"). Workaround: `open -n -a Terminal --env NVMTL_NO_FBFETCH=1`. Fixed in 3.0.
- **The HighDelay fork (v2.9-nvk)** adds Zink GL, native DLSS and **NVWebKitFixup** (Safari WebGL, OC-injected right after Lilu). If you use the fork, don't take 1401 updates.
- **Black screen after a long display sleep** (2.9): every commit gets "NVKMS ioctl 14 refused ... pm running", and on wake WindowServer loops. Workaround: `sudo pmset -a displaysleep 0` (currently set).
- **NVENC on Ada (AD104) is broken** (nullmoth issue #550). The GPU exposes only NVENC1 (`0x1c`), not NVENC0 (`0x1b`), which the engdump tool confirmed. Every VideoToolbox HW encode fails with `-12912`. Per-process env `NVENCVT_ENGINE=1` makes H.264/HEVC encode, but every sample is flagged NotSync, the keyframe included. On 3.0 the `NVMTL_NO_NVENC` lines in `/Library/GPUBundles/nvmtl/nvrm610.conf` are ignored.
- **Consequences:** wired Sidecar fails at encoder *creation* (`Failed to create remote video encoder with usage 42, err = -18`). AirPlay screen mirroring sending is blocked. Receiving AirPlay and audio-only sending work. **Recheck all of this on the 5070 Ti (Blackwell).** It's a different chip, so the AD104 engine table problem may not apply.
- **3.0 first install failed** (no display; bootguard restored 2.9). The second attempt succeeded on 11-15.

---

## 5. Intel iGPU (Arrow Lake `8086:7D67`): not usable yet

Tested 11-16 while the RTX was out.

- **Plain GOP / IONDRVFramebuffer can't drive the Tahoe desktop.** It boots to verbose text, then WindowServer hits `CGXMappedDisplayStart: IOServiceOpen failed (0xe00002c7)` and falls back to an invisible virtual display.
- For an iGPU boot you must unblock IONDRVSupport, set ResizeGpuBars to -1, remove the `nv*` boot-args and disable WEG/NVWebKitFixup. `xegfx-usb.sh` builds such a USB EFI.
- **XeGfx 0.0.48** (watchthelight-labs/WTLIntelGfx): never matches at boot. You load it by hand and step through `debug.xegfx_stage` 1..7. A desktop needs XeGfxAccel/XeGfxIntelFB/AGDC + a Metal plugin built from source. Only eDP laptops have been reported working.
- **NullMoth's Intel test driver (NMXGPU, `nmxintel=1`):** i915 fails with `GT0: Enabling uc failed (-5)` → GPU wedged (GuC). Also, NMXGPU, NMXNPU and NMXAudio all define the class `NMXIrq`, so only the first one starts. That kills NVIDIA HDMI audio. `park-nmxnpu.sh` moves NMXNPU out. The NPU firmware fails too (`ivpu_boot -60`). Write-up: `nullmoth-intel-issues.md`.
- Recommendation: keep the 1401 "AMD/Intel GPU driver (test)" toggle **off**.

---

## 6. Audio

- **AppleALC 1.9.7 (`alcid=11`) + SimpleHDA 1.0.0** (laobamac). SimpleHDA restores AppleHDA, which Tahoe removed. Load order: Lilu → AppleALC → SimpleHDA. Onboard ALC897 and USB audio dongles all work.
- **Don't use VoodooHDA 3.6.9-alpha or 3.7.0-alpha from the EFI.** They embed IOAudioFamily classes, so system IOAudioFamily fails and AppleUSBAudio dies (no USB sound cards). Upstream issue: CloverHackyColor/VoodooHDA#29. If you need VoodooHDA, install 3.6.8 into /L/E instead.
- Device names showed up in Russian because the OC sample NVRAM had `prev-lang:kbd = ru-RU:252`. Set it to `en-US:252` and add the key to NVRAM > Delete.
- NVIDIA HDMI/DP audio comes from NullMoth's NMXAudio.

---

## 7. Bluetooth

- **Works (11-30): the onboard RTL8922AE** (USB `0bda:8922`, port HS10), with RealtekBluetoothFirmware 1.0.2 + BlueToolFixup + BroadTek 0.3.0 **patched** ([patch](scripts/patches/broadtek-0.3.0-setevtmaskpage2.patch)). Chipset shows `THIRD_PARTY_DONGLE`. Devices show up only while in pairing mode (normal). The UB400 is no longer used.
- Why stock fails: the RTL8922A reports Secure Connections/Ping in features page 2 but leaves Set Event Mask Page 2 (`0x0C63`) out of its supported-commands list (octet 22 = `00`). bluetoothd then fails the init itself (`SetEventMaskPage2 returned STATUS 46`) and crash-loops every ~17 s. The patch sets octet 22 bit 2 in the reply to Read Local Supported Commands (`0x1002`); the chip then accepts the command. Check with `ioreg -l | grep broadtek-evtmask2`, turn off with `-broadtekem2off`.
- **bluetoothd at ~25 % CPU (12-01), second patch** ([patch](scripts/patches/broadtek-0.3.0-advparams-v2.patch), apply after the first). With the init fixed, bluetoothd starts LE advertising and loops ~140×/s: `failed to start advertising instance 1 with status STATUS 718 . Abort ! Abort ! Abort !`, i.e. LE Set Extended Advertising Enable (`0x2039`) → `0x12`. The sets use a random own address, and bluetoothd never sends `0x2035`; BroadTek's `advaddr` injects it, but only learned the address type from `0x2036`. The RTL8922A lists Set Extended Advertising Parameters v2, so bluetoothd sends `0x207F` instead and nothing was injected (`broadtek-adv-injected = 0`, ~1100 HCI cmds/s). The patch treats `0x207F` like `0x2036` (own address type is at the same offset). Check: `broadtek-adv-injected` > 0, `broadtek-adv-status` without growing `2039` fails, bluetoothd near 0 % CPU. The previous kext is kept as `EFI/OC/Kexts/BroadTek.kext.pre-advv2` on the ESP.
- NVRAM (`7C436110-AB2A-4BBB-A880-FE41995C9F82`): `bluetoothHostControllerSwitchBehavior = always`, `bluetoothExternalDongleFailed = 00`, `bluetoothInternalControllerInfo = 00…`. All three are also in NVRAM > Delete so OC rewrites them every boot.
- macOS sets `bluetoothExternalDongleFailed = 01` after any failed start and then ignores the dongle. To reset it without a race:
  ```
  sudo sh -c 'pkill -STOP bluetoothd; nvram 7C436110-AB2A-4BBB-A880-FE41995C9F82:bluetoothExternalDongleFailed=%00; pkill -9 bluetoothd'
  ```
- Coex: Wi-Fi on 2.4 GHz shares the antenna with Bluetooth. `sudo rtw89ctl coex` (from the AirPort_RTW89 tools zip) on 11-30 showed `BT_FW_coex:8 (Mismatch, desired:9)`; pairing still works.

---

## 8. USB

- USBToolBox + UTBMap. The 15-port limit means about 2/5 of the back-panel ports are left unmapped.
- `scripts/usb-port-check.py` shows which mapped port a newly plugged device lands on (`--list` shows all of them). Unmapped sockets show nothing.
- During installation, put the OpenCore USB first in the boot order so the installer's reboots come back to it.

---

## 9. Messages / iCloud

Messages / SMS forwarding broke on 2026-11-06. **It wasn't the Hackintosh.** On the iPhone, Text Message Forwarding and Messages in iCloud were both off. Check those two first. Don't regenerate SMBIOS: Apple accepted the identifiers (registration KTStatus 0).

---

## 10. Operational gotchas

- **zsh `log` is a builtin.** Always run `/usr/bin/log show …`. Bare `log show` with `2>/dev/null` silently returns nothing, which looks like "no logs".
- **Disk numbers change between boots.** The internal ESP has been disk0s1, disk1s1, … Find the right one through `diskutil info /` → APFS Physical Store. Mounting the ESP needs sudo.
- OpenCore log filenames use UTC; the machine is on US Eastern time.
- Always back up `config.plist` before editing (`config-before-<change>-<timestamp>.plist` in the ESP root) and keep a bootable USB EFI as a fallback. Recovery for a broken root patch: boot USB → Recovery → `bless --mount /Volumes/<Vol> --last-sealed-snapshot`.
- PlistBuddy multi-field `Add` in shell loops can leave trailing spaces or wrong bools. Verify with `plutil -extract … json` and run `ocvalidate`.
- `-lilubetaall` already covers all Lilu plugins on an unsupported OS. `-brcmfxbeta` etc. aren't needed.
- Unrelated crash seen earlier: AMDRadeonX6000HWLibs heap-corruption panics with the old 6600 XT.

---

## 11. Repository layout and rules

- Branches: **`RTX-4070S`** (default: 4070 Super EFI), **`AMD-6600XT`** (old main: Sequoia `EFI/` + 6600 XT `EFI-Tahoe/`), **`RTX-5070Ti`** (this branch: the 4070S EFI as a base + this knowledge base).
- Before every push: redact SystemSerialNumber, MLB, SystemUUID and ROM (including the base64 ROM). Leave out `config.plist.bak*`, `config.plist.before-*`, `._*` and `.DS_Store`.
- Commit style: `[ update ] Title` with a bulleted body.

---

## 12. Open items

1. Test AirDrop and Handoff with the 8922AE (AirPort_RTW89 0.7.1 + BroadTek).
2. 5070 Ti: verify SBM after the swap, NVENC (Blackwell may differ from AD104), Sidecar/AirPlay, long display sleep, and Terminal.
3. The `EFI-Tahoe/` folder on this branch still reflects the 4070 Super EFI. Sync it from the live ESP once the 5070 Ti config has settled.
4. Get both BroadTek patches upstream (FranciumOS-org/BroadTek): Set Event Mask Page 2, and 0x207F in advaddr.
5. Report the NullMoth `NMXIrq` class clash and the Arrow Lake GuC failure upstream.
6. Test Ollama / llama.cpp GPU inference on the 5070 Ti under NullMoth Metal. Check whether Ollama's Intel-Mac build uses the GPU at all; if not, build llama.cpp with Metal and see whether ggml's Metal kernels survive the AIR → SPIR-V → NVK path. First target: a small model, then `qwen4:35b-a3b-q4_K_M` (37 GB, so 16 GB VRAM + 32 GB RAM is tight; keep `num_ctx` at 16–32K). The MLX/nvfp4 tags are Apple Silicon only.
