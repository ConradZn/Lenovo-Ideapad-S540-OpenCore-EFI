<div align="center">

![Lenovo IdeaPad S540-14IWL — macOS Tahoe 26](./banner.jpg)

# Lenovo IdeaPad S540-14IWL (`81ND`) — OpenCore EFI

[![macOS](https://img.shields.io/badge/macOS-Tahoe%2026.x-000000?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/ConradZn/Lenovo-Ideapad-S540-OpenCore-EFI/releases/latest)
[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-0071E3?style=for-the-badge)](https://github.com/acidanthera/OpenCorePkg)
[![Release](https://img.shields.io/badge/Release-v1.0--Reborn-7C3AED?style=for-the-badge)](https://github.com/ConradZn/Lenovo-Ideapad-S540-OpenCore-EFI/releases/tag/v1.0-Reborn)
[![SMBIOS](https://img.shields.io/badge/SMBIOS-MacBookPro16%2C2-0EA5E9?style=for-the-badge)](#hardware-specifications)
[![ocvalidate](https://img.shields.io/badge/ocvalidate-0%20Errors-22C55E?style=for-the-badge)](#highlights-v10-reborn)

**Clean, ground-up OpenCore 1.0.8 EFI built directly from the Lenovo IdeaPad S540-14IWL (`81ND`) ACPI DSDT for macOS Tahoe 26.x** — featuring silent Apple-logo boot, **OpenCanopy GUI** (`chris1111\Flavours-OSX26`), proven **OCLP-Mod `IOSkywalkFamily`** Intel Wi-Fi 6E AX210 & Audio support, Intel Bluetooth, and a custom **9-port USB map** with Bluetooth fixed.

</div>

---

## ✨ Highlights (`v1.0-Reborn`)

- **Rebuilt Completely From Scratch:** All legacy releases (`v1.0` – `v3.1-experimental`) were retired and replaced with a clean OpenCore `1.0.8` build validated with `ocvalidate` (**0 errors, 0 missing files**).
- **OpenCanopy Graphical Boot Picker:** Pre-configured with `OpenCanopy.efi` (`PickerMode = External`, `PickerAttributes = 145`, `HideAuxiliary = true`) and the **`chris1111\Flavours-OSX26`** theme + clean silent Apple-logo boot (no `-v`).
- **Proven Whiskey Lake iGPU & Booter Quirks:** Uses `AAPL,ig-platform-id = 00009B3E`, `device-id = 9B3E0000`, `framebuffer-unifiedmem = 2048 MB` (no `stolenmem`/`fbmem` overrides, preventing pixel/color corruption), `enable-backlight-registers-fix`, `-igfxblt`, and Lenovo S540-14IWL `Booter → Quirks` (`EnableWriteUnprotector = true`, `RebuildAppleMemoryMap = false`, `SyncRuntimePermissions = false`) for full Metal acceleration without blackscreens.
- **6× Custom DSDT-Compiled ACPI SSDTs (0 errors/warnings):** Tailored directly to this laptop's `LENOVO CB-01` DSDT (`\_SB.PR00`, `STAS = 1`, laptop-safe dummy `EC` + `USBX`, `PNLF`, `XOSI`, `SBUS-MCHC`).
- **Proven OCLP-Mod `IOSkywalkFamily` Wireless & Audio Stack:** Pre-configured with `IOSkywalkFamily.kext` (`v1.2.0`), `IO80211FamilyLegacy.kext` (`v1.0.0`), `AirportItlwm-Ventura.kext` (`v2.3.0`), `AMFIPass.kext` (`v1.4.1`), `Kernel → Block com.apple.iokit.IOSkywalkFamily`, `AppleALC.kext` (`layout-id = 15`), `SecureBootModel = Disabled`, and `csr-active-config = 030A0000`.
  > **Note:** Experimental `AirportItlwm-Tahoe` (`v2.4.0-alpha`) and `SimpleHDA` are intentionally **not used** — they cause installer / Apple-logo freezes on this hardware on macOS Tahoe 26.x. Use **OCLP-Mod** post-install patches for Intel Wi-Fi & Audio instead.
- **Intel Bluetooth (`8087:0032`) + Custom 9-Port USB Map (`USBToolBox 1.2.0` + `UTBMap.kext`):** Built directly from DSDT (`0x9ded8086`) with `HS10` (Intel BT) and `HS06` (Camera) forced to **`Internal (255)`**, fixing Lenovo's BIOS `_UPC` bug that previously broke Bluetooth on boot/sleep.

---

## 💻 Hardware Specifications

| Component | Exact Hardware (`Lenovo IdeaPad S540-14IWL / 81ND`) | Status |
| :--- | :--- | :--- |
| **Model / Board** | Lenovo IdeaPad S540-14IWL (`81ND`, `LNVNB161216`, BIOS `AHCN28WW(V2.05)`) | ✅ Supported |
| **CPU** | Intel Core i3-8145U (Whiskey Lake-U, 2C/4T, `0x806EB`) | ✅ Native XCPM (`\_SB.PR00`) |
| **iGPU** | Intel UHD Graphics 620 (`VEN_8086&DEV_3EA0`, 1920×1080 @ 60 Hz) | ✅ Full Metal (`00009B3E`, `2048 MB`, `igfxonln=1`) |
| **Audio** | Intel Cannon Point-LP (`8086:9DC8`) + Synaptics **CX8070** (`14F1:1F86`) | ✅ Working (`AppleALC` `15` + OCLP-Mod Sound Fix) |
| **Wi-Fi** | Intel Wi-Fi 6E **AX210** 160MHz (`VEN_8086&DEV_2725`) | ✅ Working (`IOSkywalkFamily` + `AirportItlwm` + OCLP-Mod) |
| **Bluetooth** | Intel Wireless Bluetooth (`USB\VID_8087&PID_0032`, port `HS10`) | ✅ Working (`HS10 = Internal 255`, `-ibtcompatbeta`) |
| **USB Ports** | Intel Cannon Point-LP xHCI (`8086:9DED`, 9-port `UTBMap.kext`) | ✅ Mapped (`2× USB-A`, `1× USB-C`, `3× Internal`) |
| **NVMe SSD** | SK Hynix `HFM128GDHTNG-831` (128 GB) | ✅ Working (`NVMeFix`, **BIOS must be AHCI**) |
| **Trackpad** | I2C HID Precision Touchpad (`ACPI\MSFT0001` on `I2C0.TPAD`, `GPI0 INT34BB`) | ✅ Native MT2 Gestures (`VoodooI2C` + `HID`) |
| **Keyboard** | Internal PS/2 Keyboard (`\_SB.PCI0.LPCB.PS2K`) | ✅ Working (`VoodooPS2` + `BrightnessKeys`) |
| **Camera** | Integrated USB Camera (`VID_13D3&PID_56B2`, port `HS06`) | ✅ Working (`HS06 = Internal 255`) |
| **Battery / EC** | `\_SB.PCI0.LPCB.EC0` (`ACPI\PNP0C09`) | ✅ Working (`SMCBatteryManager` + `ECEnabler`) |
| **Boot Picker** | OpenCanopy GUI (`chris1111\Flavours-OSX26`) | ✅ Working (clean boot, no `-v`) |
| **SMBIOS** | `MacBookPro16,2` | ✅ Native macOS 26 Tahoe Support |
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

### UEFI Drivers (`EFI/OC/Drivers/`)
- `OpenRuntime.efi` — OpenCore runtime services
- `OpenCanopy.efi` — Graphical boot picker (`chris1111\Flavours-OSX26`, `PickerAttributes = 145`)
- `HfsPlus.efi` — HFS+ filesystem driver
- `ResetNvramEntry.efi` — Reset NVRAM entry in boot picker

### Kexts (`EFI/OC/Kexts/`)
- `Lilu.kext` (`v1.7.2`) — Core patching engine
- `VirtualSMC.kext` (`v1.3.8`) + `SMCProcessor.kext`, `SMCBatteryManager.kext` — SMC emulation & battery/CPU sensors
- `ECEnabler.kext` (`v1.0.6`) — Reads >8-bit EC battery fields natively without DSDT patches
- `WhateverGreen.kext` (`v1.7.1`) — Intel UHD 620 framebuffer (`00009B3E`) & Metal acceleration
- `AppleALC.kext` (`v1.9.8`) — Synaptics CX8070 audio (`layout-id = 15`, pair with OCLP-Mod Sound Fix)
- `NVMeFix.kext` (`v1.1.3`) — SK Hynix NVMe power management
- `BrightnessKeys.kext` (`v1.0.3`) — Native ACPI brightness hotkeys
- `RestrictEvents.kext` (`v1.1.6`) — System event & OTA compatibility
- `VoodooPS2Controller.kext` (`v2.3.7`, keyboard plugin only) — Internal PS/2 keyboard
- `VoodooI2C.kext` (`v2.9.1`) + `VoodooI2CHID.kext` — I2C0 HID precision trackpad & multitouch gestures
- `USBToolBox.kext` (`v1.2.0`) + `UTBMap.kext` — Custom 9-port USB map (`0x9ded8086`, `HS06`/`HS07`/`HS10` = Internal `255`)
- **Bluetooth Stack:** `IntelBluetoothFirmware.kext` (`v2.4.0`), `IntelBTPatcher.kext`, `BlueToolFixup.kext` (`v2.7.2`)
- **OCLP-Mod Wireless Stack:** `AMFIPass.kext` (`v1.4.1`), `IOSkywalkFamily.kext` (`v1.2.0`, + `Kernel → Block`), `IO80211FamilyLegacy.kext` (`v1.0.0`), `AirportItlwm.kext` (`v2.3.0`)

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

---

## 🚀 USB Creation & Offline Installation Guide (Windows)

> **Important — Offline Installer Required (No Ethernet / No Wi-Fi in Recovery):**  
> Because the IdeaPad S540-14IWL has no built-in Ethernet port and Intel Wi-Fi on macOS Tahoe requires **OCLP-Mod** post-install root patching, **standard online macOS Recovery (`macrecovery.py`) will NOT work unless you have a supported USB Ethernet adapter**. You must use a **full offline macOS Tahoe installer image** (e.g., **Olarila Vanilla macOS Tahoe RAW**).

### 1. Download & Flash Full macOS Tahoe RAW Image
1. Download the full offline **Olarila Vanilla macOS Tahoe `.raw` image** (complete macOS Tahoe installer, not online recovery).
2. Open **balenaEtcher**, select the downloaded `.raw` image, choose your USB flash drive, and click **Flash!**.

### 2. Mount USB EFI & Copy Custom EFI (MiniTool Partition Wizard + Explorer++)
1. Open **MiniTool Partition Wizard** on Windows and locate your flashed USB drive.
2. Right-click the small **EFI** partition on the USB drive, choose **Change Letter**, and assign it a drive letter (e.g., **`F:`**).
3. *(Recommended)* Create an **exFAT / NTFS** partition on the remaining unallocated USB space, click **Apply**, and copy the **OCLP-Mod** app/installer onto it so you have it ready offline after macOS installs.
4. Download **Explorer++**, run it **as Administrator**, open your mounted EFI partition (**`F:\`**), delete any existing `EFI` folder, and copy the **`EFI`** folder from the **[Latest Release](https://github.com/ConradZn/Lenovo-Ideapad-S540-OpenCore-EFI/releases/latest)** into **`F:\`**.
5. Open `F:\EFI\OC\config.plist` in **ProperTree** or **OCAT (OpenCore 1.0.8 database)** and generate unique **`MacBookPro16,2`** serials under `PlatformInfo → Generic` (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM`) before signing into iServices.

### 3. Boot & Post-Install Patching
1. On first boot in OpenCore, press **`Spacebar`** (if hidden), select **Reset NVRAM**, and then boot **Install macOS Tahoe**.
2. **After installing macOS Tahoe:** Copy **OCLP-Mod** from your USB drive to `/Applications`, run **Post-Install Root Patch**, apply the **Intel Wi-Fi** patch → **reboot** → connect to Wi-Fi → apply the **Sound Fix** patch → **reboot**.

---

## 🛠️ Post-Install Tweaks

### 1. Stabilize S3 Sleep (`pmset`)
```bash
sudo pmset -a standby 0 autopoweroff 0 powernap 0 proximitywake 0 tcpkeepalive 0
```

### 2. Smoother Liquid Glass UI on Intel UHD 620
Enable **System Settings → Accessibility → Display → Reduce transparency** to minimize blur overhead on UHD 620.

### 3. Recovery Rollback (if an OCLP-Mod root patch ever causes a boot loop)
Boot into **macOS Recovery → Utilities → Terminal** and revert to the last sealed APFS snapshot:
```bash
mount -uw "/Volumes/Macintosh HD"
bless --mount "/Volumes/Macintosh HD" --bootefi --last-sealed-snapshot
reboot
```
