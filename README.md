<div align="center">

![Lenovo IdeaPad S540-14IWL — macOS Tahoe 26](./banner.jpg)

# Lenovo IdeaPad S540-14IWL (`81ND`) — OpenCore EFI

[![macOS](https://img.shields.io/badge/macOS-Tahoe%2026.x-000000?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/ConradZn/Lenovo-Ideapad-S540-OpenCore-EFI/releases/latest)
[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-0071E3?style=for-the-badge)](https://github.com/acidanthera/OpenCorePkg)
[![Release](https://img.shields.io/badge/Release-v2.0.1--Native--Tahoe-7C3AED?style=for-the-badge)](https://github.com/ConradZn/Lenovo-Ideapad-S540-OpenCore-EFI/releases/tag/v2.0.1-Native-Tahoe)
[![SMBIOS](https://img.shields.io/badge/SMBIOS-MacBookPro16%2C2-0EA5E9?style=for-the-badge)](#hardware-specifications)
[![SIP](https://img.shields.io/badge/SIP-Enabled%20(No%20OCLP)-10B981?style=for-the-badge)](#highlights-v201-native-tahoe)
[![ocvalidate](https://img.shields.io/badge/ocvalidate-0%20Errors-22C55E?style=for-the-badge)](#highlights-v201-native-tahoe)

**Verified, 100% Native OpenCore 1.0.8 EFI built directly from the Lenovo IdeaPad S540-14IWL (`81ND`) ACPI DSDT for macOS Tahoe 26.x (tested on `26.7.1`)** — featuring **zero OCLP-Mod root patches** (full SIP enabled), native Tahoe **Intel AX210 Wi-Fi 6E** (`AirportItlwm` WCL) & **Synaptics CX8070 Audio** (`SimpleHDA` + `AppleALC`), custom **`CPUFriend` Max-Turbo** tuning for **i3-8145U**, clean **OpenCanopy GUI** (`chris1111\Flavours-OSX26`, `EFI` hidden via `ScanPolicy = 769`), Intel Bluetooth, and a custom **9-port USB map**.

</div>

---

## ✨ Highlights (`v2.0.1-Native-Tahoe`)

- **100% Native macOS 26 Tahoe Stack (No OCLP Root Patches & Full SIP Enabled):** Runs on a completely sealed system volume (`csr-active-config = 00000000`) with native `AirportItlwm.kext` (`v2.4.0` Tahoe WCL + `itlwm_he=1`) for Intel AX210 Wi-Fi 6E and `SimpleHDA.kext` (`v1.0.2`) + `AppleALC.kext` (`v1.9.9`, `layout-id = 15`, `DisableLinkeditJettison = true`) for analog audio — no `IOSkywalkFamily` downgrade or OCLP-Mod patching required.
  > **Note:** Need the legacy OCLP-Mod `IOSkywalkFamily` build instead? It remains available under [Releases (`v1.0-Reborn`)](https://github.com/ConradZn/Lenovo-Ideapad-S540-OpenCore-EFI/releases/tag/v1.0-Reborn).
- **Custom `CPUFriend` Max-Turbo Power Management (`i3-8145U`):** Ships with `CPUFriend.kext` (`v1.3.0`) + custom `CPUFriendDataProvider.kext` built from macOS 26 Tahoe's `Mac-5F9802EFE386AA28.plist` and tuned specifically for **Intel Core i3-8145U (Whiskey Lake-U)** — **`LFM = 800 MHz` (`0x08`)**, **`CPUFloor = 800`**, **`EPP = 0x00`** (Maximum Performance), **`perf-bias = 0x00`**, **`HWP = on`**, and explicit **`3900 MHz`** Turbo mapping for instant 3.9 GHz Turbo ramp-up while idling coolly at 800 MHz.
- **Clean OpenCanopy Boot Picker (`ScanPolicy = 769`):** Pre-configured with `OpenCanopy.efi` (`PickerMode = External`, `PickerAttributes = 145`, `HideAuxiliary = true`) using the **`chris1111\Flavours-OSX26`** theme, silent Apple-logo boot (no `-v`), and **`ScanPolicy = 769`** (`APFS + HFS+`) so `EFI` partitions never clutter the boot picker while macOS volumes and USB installers remain visible.
- **Proven Whiskey Lake iGPU & Booter Quirks:** Uses `AAPL,ig-platform-id = 00009B3E`, `device-id = 9B3E0000`, `framebuffer-unifiedmem = 2048 MB` (no `stolenmem`/`fbmem` overrides, preventing pixel/color corruption), LSPCON `con2`, `enable-backlight-registers-fix`, `-igfxblt`, and Lenovo S540-14IWL `Booter → Quirks` (`EnableWriteUnprotector = true`, `RebuildAppleMemoryMap = false`, `SyncRuntimePermissions = false`) for full Metal acceleration without blackscreens.
- **7× Custom DSDT-Compiled ACPI SSDTs + Overnight S3 Sleep Hardening:** Tailored directly to this laptop's `LENOVO CB-01` DSDT (`\_SB.PR00`, `STAS = 1`, laptop-safe dummy `EC` + `USBX`, `PNLF`, `XOSI`, `SBUS-MCHC`, plus **`SSDT-GPRW.aml`** + `GPRW → XPRW` patch fixing Whiskey Lake `0x6D` `XDCI/CNVW/XHC` instant wake), paired with OpenCore's **`Disable RTC wake scheduling`** (`AppleRTC`) kernel patch and **`DisableRtcChecksum = true`** to stop 5-minute overnight `GaugingMitigationActions` RTC DarkWake loops (`0x002A001F` EFI sleep freeze).
- **Native macOS 26 Tahoe 9-Port USB Map (`USBMap-Tahoe.kext`) + Intel Bluetooth Sleep Fix:** Replaces `USBToolBox` on Darwin 25+ with a native codeless **`AppleUSBHostMergeProperties`** injector (`IOParentMatch = 0x9ded8086`, Tahoe `usb-port-number` / `usb-port-type` keys, `MinKernel = 25.0.0`) so `HS10` (Intel BT `8087:0032`), `HS06` (Camera), and `HS07` (Fingerprint) actually apply as **`Internal (255)`**, eliminating false `externaldevice` assertions and fixing Bluetooth turning off after sleep. *(Legacy `USBToolBox` + `UTBMap` remain included for macOS 15 Sequoia & older via `MaxKernel = 24.99.99`.)*

---

## 💻 Hardware Specifications

| Component | Exact Hardware (`Lenovo IdeaPad S540-14IWL / 81ND`) | Status |
| :--- | :--- | :--- |
| **Model / Board** | Lenovo IdeaPad S540-14IWL (`81ND`, `LNVNB161216`, BIOS `AHCN28WW(V2.05)`) | ✅ Supported |
| **CPU** | Intel Core i3-8145U (Whiskey Lake-U, 2C/4T, `0x806EB`) | ✅ Native XCPM + `CPUFriend` Max Turbo (`800 MHz`–`3.9 GHz`) |
| **iGPU** | Intel UHD Graphics 620 (`VEN_8086&DEV_3EA0`, 1920×1080 @ 60 Hz) | ✅ Full Metal (`00009B3E`, `2048 MB`, `-igfxblt`) |
| **Audio** | Intel Cannon Point-LP (`8086:9DC8`) + Synaptics **CX8070** (`14F1:1F86`) | ✅ Native (`AppleALC 15` + `SimpleHDA`, No OCLP) |
| **Wi-Fi** | Intel Wi-Fi 6E **AX210** 160MHz (`VEN_8086&DEV_2725`) | ✅ Native (`AirportItlwm 2.4.0` Tahoe WCL + `itlwm_he=1`, No OCLP) |
| **Bluetooth** | Intel Wireless Bluetooth (`USB\VID_8087&PID_0032`, port `HS10`) | ✅ Working (`HS10 = Internal 255`, `-ibtcompatbeta`) |
| **USB Ports** | Intel Cannon Point-LP xHCI (`8086:9DED`, native 9-port `USBMap-Tahoe.kext`) | ✅ Mapped (`2× USB-A`, `1× USB-C`, `3× Internal 255`) |
| **NVMe SSD** | SK Hynix `HFM128GDHTNG-831` (128 GB) | ✅ Working (`NVMeFix`, **BIOS must be AHCI**) |
| **Trackpad** | I2C HID Precision Touchpad (`ACPI\MSFT0001` on `I2C0.TPAD`, `GPI0 INT34BB`) | ✅ Native MT2 Gestures (`VoodooI2C` + `HID`) |
| **Keyboard** | Internal PS/2 Keyboard (`\_SB.PCI0.LPCB.PS2K`) | ✅ Working (`VoodooPS2` + `BrightnessKeys`) |
| **Camera** | Integrated USB Camera (`VID_13D3&PID_56B2`, port `HS06`) | ✅ Working (`HS06 = Internal 255`) |
| **Battery / EC** | `\_SB.PCI0.LPCB.EC0` (`ACPI\PNP0C09`) | ✅ Working (`SMCBatteryManager`) |
| **Boot Picker** | OpenCanopy GUI (`chris1111\Flavours-OSX26`) | ✅ Clean Boot (`ScanPolicy = 769`, `EFI` hidden, no `-v`) |
| **SMBIOS / SIP** | `MacBookPro16,2` / `csr-active-config = 00000000` | ✅ Native macOS 26 Tahoe Support (Full SIP Enabled) |
| **Fingerprint** | Synaptics UWP WBDI SGX (`VID_06CB&PID_00BE`, port `HS07`) | ❌ Unsupported on macOS |
| **SD Card Reader** | BayHubTech Integrated MMC/SD (`VEN_1217&DEV_8621`) | ❌ Unsupported on macOS |

---

## 📂 EFI Contents

<details>
<summary><b>Click to expand full ACPI, Drivers & Kexts list</b></summary>

### ACPI (`EFI/OC/ACPI/`)
- `SSDT-PLUG.aml` — Native XCPM CPU power management (`\_SB.PR00`)
- `SSDT-AWAC.aml` — Disables `AWAC` and enables native `RTC` (`STAS = 1`)
- `SSDT-EC-USBX.aml` — Dummy `EC` under `\_SB.PCI0.LPCB` + `USBX` power properties
- `SSDT-PNLF.aml` — Coffee/Whiskey Lake backlight control (`_UID = 0x13` on `\_SB.PCI0.GFX0`)
- `SSDT-XOSI.aml` — Windows 2015 `_OSI` spoof (paired with `_OSI → XOSI` ACPI patch)
- `SSDT-SBUS-MCHC.aml` — `MCHC` and `SBUS.BUS0` devices
- `SSDT-GPRW.aml` — Fixes Whiskey Lake instant wake (`GPRW` `0x6D`/`0x0D` for `XHC`/`XDCI`/`CNVW`/`HDAS`, paired with `GPRW → XPRW` ACPI patch)

### UEFI Drivers (`EFI/OC/Drivers/`)
- `OpenRuntime.efi` — OpenCore runtime services
- `OpenCanopy.efi` — Graphical boot picker (`chris1111\Flavours-OSX26`, `PickerAttributes = 145`, `ScanPolicy = 769`)
- `HfsPlus.efi` — HFS+ filesystem driver
- `ResetNvramEntry.efi` — Reset NVRAM entry in boot picker (hidden behind `Spacebar`)

### Kexts (`EFI/OC/Kexts/`)
- `Lilu.kext` (`v1.7.3`) — Core patching engine
- `VirtualSMC.kext` (`v1.3.9`) + `SMCProcessor.kext`, `SMCBatteryManager.kext` — SMC emulation & battery/CPU sensors
- `WhateverGreen.kext` (`v1.7.2`) — Intel UHD 620 framebuffer (`00009B3E` + LSPCON) & Metal acceleration
- `AppleALC.kext` (`v1.9.9`) + `SimpleHDA.kext` (`v1.0.2`) — Native Synaptics CX8070 audio (`layout-id = 15`, no OCLP needed)
- `NVMeFix.kext` (`v1.1.4`) — SK Hynix NVMe power management
- `CPUFriend.kext` (`v1.3.0`) + `CPUFriendDataProvider.kext` (`v1.0.1`) — Custom i3-8145U Max Turbo power profile (`LFM 800 MHz`, `CPUFloor 800`, `EPP 0x00`, `perf-bias 0x00`, `3.9 GHz`)
- `BrightnessKeys.kext` (`v1.0.4`) — Native ACPI brightness hotkeys
- `VoodooPS2Controller.kext` (`v2.3.8`, keyboard plugin only) — Internal PS/2 keyboard
- `VoodooI2C.kext` (`v2.9.1`) + `VoodooI2CHID.kext` — I2C0 HID precision trackpad & multitouch gestures
- `USBMap-Tahoe.kext` (`v1.0.0`, `MinKernel = 25.0.0`) — Native macOS 26 Tahoe 9-port USB map via `AppleUSBHostMergeProperties` (`0x9ded8086`, `HS06`/`HS07`/`HS10` = Internal `255`)
- `USBToolBox.kext` (`v1.2.0`) + `UTBMap.kext` (`v1.1`, `MaxKernel = 24.99.99`) — Fallback USB map for macOS 15 Sequoia & older
- **Bluetooth Stack:** `IntelBluetoothFirmware.kext` (`v2.5.0`), `IntelBTPatcher.kext` (`v2.5.0`), `BlueToolFixup.kext` (`v2.7.3`)
- **Native Tahoe Wireless Stack:** `AirportItlwm.kext` (`v2.4.0` Tahoe WCL + `itlwm_he=1`, no OCLP needed)

</details>

---

## ⚙️ Required BIOS Settings

> **Important:** Windows ships with **Intel RST / RAID (`8086:282A`)**. macOS will **not** see the SK Hynix NVMe SSD until you switch Storage Mode to **AHCI**!

| BIOS Setting | Required Value |
| :--- | :--- |
| **Storage / SATA Controller Mode** | **`AHCI`** |
| **Secure Boot** | **`Disabled`** |
| **Fast Boot** | **`Disabled`** |
| **Intel PTT / SGX** | **`Disabled`** *(recommended)* |

*(Optional)* If you unlocked Lenovo's Hidden BIOS on `AHCN28WW`, enabling Turbo Boost / Performance Mode pairs cleanly with this release's `CPUFriend` Max-Turbo profile.

---

## 🚀 USB Creation & Installation Guide

### 1. Prepare macOS Tahoe Installer USB
- Flash a full offline **macOS Tahoe `.raw` image** (e.g., Olarila Vanilla macOS Tahoe RAW) using **balenaEtcher** on Windows, or create a standard `createinstallmedia` USB on macOS.

### 2. Copy Custom EFI & Generate Unique SMBIOS
1. Mount the USB drive's **EFI** partition (on Windows: assign a drive letter with **MiniTool Partition Wizard** and open it with **Explorer++** as Administrator; on macOS: mount with `diskutil mount`).
2. Delete any existing `EFI` folder on the USB EFI partition and copy the **`EFI`** folder from the **[Latest Release](https://github.com/ConradZn/Lenovo-Ideapad-S540-OpenCore-EFI/releases/latest)**.
3. Open `EFI/OC/config.plist` in **ProperTree** or **OCAT (OpenCore 1.0.8 database)** and generate unique **`MacBookPro16,2`** serials under `PlatformInfo → Generic` (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM`) before signing into Apple ID / iServices.

### 3. Boot & Install
1. On first boot in OpenCore, press **`Spacebar`** to reveal auxiliary entries, select **Reset NVRAM**, and then boot **Install macOS Tahoe**.
2. **Everything works out of the box** — Wi-Fi, Bluetooth, Audio, iGPU acceleration, Trackpad gestures, Brightness keys, and CPU Turbo Power Management all run natively with **full SIP enabled** and **zero OCLP-Mod root patching**.

---

## 🛠️ Post-Install Tweaks

### 1. Enable HiDPI Scaling (`1440×810 HiDPI` Recommended for 14" Display)
For crisp Retina-like text and icons on the built-in 14" 1920×1080 panel, enable HiDPI with `one-key-hidpi`:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/xzhih/one-key-hidpi/master/hidpi.sh)"
```
Reboot and select **`1440×810 (HiDPI)`** in **System Settings → Displays** — it offers the best compromise between sharpness and comfortable macOS UI element sizing on a 14" screen.

### 2. Stabilize S3 Sleep (`pmset`)
```bash
sudo pmset -a hibernatemode 0 womp 0 standby 0 autopoweroff 0 powernap 0 proximitywake 0 tcpkeepalive 0
```

### 3. Prevent `bluetoothd` `SIGBUS` Disconnects on 8 GB RAM (`BlueToolFixup` + APFS `decmpfs`)
On macOS 26 Tahoe with full SIP enabled, `BlueToolFixup`'s in-memory patches to compressed `/usr/sbin/bluetoothd` can occasionally trigger `decmpfs_pagein_compressed` (`error 94` / `SIGBUS`) when connecting Bluetooth audio devices after boot or S3 wake. Pre-warming `/usr/sbin/bluetoothd` via a tiny background `LaunchAgent` prevents this permanently:
```bash
cat << 'EOF' > ~/Library/LaunchAgents/com.local.warmbluetoothd.plist
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>Label</key>
	<string>com.local.warmbluetoothd</string>
	<key>ProgramArguments</key>
	<array>
		<string>/bin/sh</string>
		<string>-c</string>
		<string>/bin/cat /usr/sbin/bluetoothd &gt; /dev/null</string>
	</array>
	<key>RunAtLoad</key>
	<true/>
	<key>StartInterval</key>
	<integer>120</integer>
	<key>ProcessType</key>
	<string>Background</string>
	<key>LowPriorityIO</key>
	<true/>
</dict>
</plist>
EOF
launchctl bootstrap "gui/$(id -u)" ~/Library/LaunchAgents/com.local.warmbluetoothd.plist
```

### 4. Verify CPUFriend Max-Turbo Profile
```bash
ioreg -r -c X86PlatformPlugin -d 1 | grep -E "CPUFloor|Frequencies"
```
Expected output includes `"CPUFloor"=800` and `"3900"=0`.

### 5. Smoother Liquid Glass UI on Intel UHD 620
Enable **System Settings → Accessibility → Display → Reduce transparency** to minimize blur overhead on UHD 620.

### 6. Dual-Booting Windows Later?
`ScanPolicy` is set to `769` (`APFS + HFS+`) to hide stray `EFI` partitions from the boot picker. If you add Windows on a shared/second drive, change `Misc → Security → ScanPolicy` to **`1793`** (`769 + 1024` for ESP).
