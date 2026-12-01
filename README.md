# Hackintosh-Z890M
Hackintosh file for my Intel Arrow Lake build.

> This branch is the current build with an **NVIDIA RTX 4070 Super**. The previous RX 6600 XT build (Sequoia and Tahoe EFIs) is on the [`AMD-6600XT`](../../tree/AMD-6600XT) branch.

## Device Information

| Parts       | Variant                        |
| ----------- | ------------------------------ |
| CPU         | Intel Core Ultra 265K 20 Core 20 Threads          |
| iGPU        | (Disabled) 4 Core Intel Xe     |
| dGPU        | NVIDIA GeForce RTX 4070 Super 12 GB ([NullMoth](https://github.com/nullmoth/nvidia-macos-driver) driver, Metal 3) |
| MotherBoard | [Z890M AORUS ELITE WIFI7 ICE](https://www.gigabyte.com/Motherboard/Z890M-AORUS-ELITE-WIFI7-ICE/sp) |
| WiFi        | Realtek® Wi-Fi 7 RTL8922AE (onboard), working with [AirPort_RTW89](https://github.com/FranciumOS-org/Airport_RTW89) |
| Bluetooth   | Realtek RTL8922AE (onboard, USB `0bda:8922`), with a patched [BroadTek](https://github.com/FranciumOS-org/BroadTek) |
| Ethernet    | Realtek RTL8125 2.5GbE (LucyRTL8125Ethernet) |
| Nvme        | Samsung 9100 Pro 1TB           |
| RAM         | 4800Mhz DDR5 16G x 2           |
| SMBIOS      | MacPro7,1                      |
| MacOS       | 26.7.1 (25G241)                |
| OpenCore    | 1.0.6                          |

The EFI is in [`EFI-Tahoe`](EFI-Tahoe). Serial number, MLB, UUID and ROM in `config.plist` are redacted (`XXXXX`). Generate your own with [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) before booting.

## Notable Changes

### Graphics: RTX 4070 Super
- Driver: NullMoth nvidia-macos-driver 2.6.5, installed with its 1401 Mac app. The kexts live in `/Library/Extensions`, not in the EFI.
- The app sets the boot-args `nvfb=1 nvaccel=1 nvfbheads=4 -nvkmsnosmooth amfi_get_out_of_my_way=0x1 amfi=0x80 ipc_control_port_options=0`, Kernel -> Block `com.apple.iokit.IONDRVSupport`, and the `NullMothSafe.efi` tools (start once without the NVIDIA driver, or remove it).
- WhateverGreen and `agdpmod=pikera` are off (AMD only).

### Secure Boot
- Needs `SecureBootModel = Disabled`. BIOS UEFI Secure Boot stays **on** here (Windows anti-cheat), which only boots with `UEFI -> Quirks -> DisableSecurityPolicy = true`.
- With that quirk on, boot Windows from the F12 menu (Windows Boot Manager), not through OpenCore.
- `csr-active-config` = `0x0A43`, plus AMFIPass with `-amfipassbeta`.

### Wi-Fi: onboard RTL8922AE
- [AirPort_RTW89](https://github.com/FranciumOS-org/Airport_RTW89) 0.7.1-BETA (driver + its `AirPortRTW89Front` plugin, both in Kernel -> Add) on the old Wi-Fi stack: Ventura's `IOSkywalkFamily` + `IO80211FamilyLegacy` from OCLP, with Kernel -> Block for the native `com.apple.iokit.IOSkywalkFamily`.
- **No root patch needed.** The system volume stays sealed.
- Also block `com.apple.driver.AppleEthernetRL`. Apple's RTL8125 driver links against the native Skywalk and stops the boot once Skywalk is swapped. LucyRTL8125Ethernet takes over wired Ethernet.
- 0.7.1, not 0.7.0: 0.7.0 cannot join networks on the RTL8922AE ([#9](https://github.com/FranciumOS-org/AirPort_RTW89/issues/9)).
- From 0.7 the driver does AirDrop (AWDL). It needs `OwlyAirLinkBridge.kext` (from the driver's PlugIns) and `BroadTek.kext`, both in Kernel -> Add right after Lilu, and the boot-arg `-broadtekp2poff`.
- Tested: 802.11ac, 5 GHz, 80 MHz, WPA2/WPA3 Personal. AirDrop / Handoff not tested yet.

### Bluetooth: onboard RTL8922AE
- `RealtekBluetoothFirmware.kext` 1.0.2 (loads the firmware; its original repo is gone) + `BlueToolFixup.kext` + `BroadTek.kext`.
- Stock macOS cannot start this controller: the RTL8922A uses Set Event Mask Page 2 but leaves it out of its supported-commands list, so `bluetoothd` fails the init by itself (`SetEventMaskPage2 returned STATUS 46`) and then crash-loops.
- The `BroadTek.kext` here is BroadTek 0.3.0 plus [a small patch](scripts/patches/broadtek-0.3.0-setevtmaskpage2.patch): it sets that command's bit (octet 22, bit 2) in the controller's reply to Read Local Supported Commands. The chip then accepts the command and the init completes. `-broadtekem2off` turns the patch off; `ioreg -l | grep broadtek-evtmask2` shows whether it fired.
- NVRAM (7C436110-AB2A-4BBB-A880-FE41995C9F82): `bluetoothHostControllerSwitchBehavior = always`, `bluetoothExternalDongleFailed = 00`, `bluetoothInternalControllerInfo = 0000...`. All three are also in NVRAM -> Delete, so they are rewritten at every boot. macOS sets `bluetoothExternalDongleFailed` to `01` after one failed start and then ignores the controller.

### Audio
AppleALC with `alcid=11`, plus SimpleHDA.

### USB
Need to manually place OpenCore USB to the first in boot order, so installation can complete.

Have to disable ~2/5 of all the backpanel USB ports to keep the 15 port limit. [`scripts/usb-port-check.py`](scripts/usb-port-check.py) shows which mapped port a newly plugged device lands on, or that a socket is not mapped (`--list` shows all mapped ports).
