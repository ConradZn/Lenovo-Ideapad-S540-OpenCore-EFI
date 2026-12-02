# Lenovo IdeaPad S540-14IWL (`81ND`) OpenCore EFI — macOS Tahoe 26.x

<img width="1344" height="756" alt="Snímek obrazovky 2026-11-22 v 20 23 33" src="https://github.com/user-attachments/assets/d8b4a400-fd95-406d-af3e-b06e6e1a40bb" />

![macOS](https://img.shields.io/badge/macOS-Tahoe%2026.x-black?style=for-the-badge&logo=apple)
![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue?style=for-the-badge)
![Release](https://img.shields.io/badge/Release-v1.0--Reborn-purple?style=for-the-badge)
![SMBIOS](https://img.shields.io/badge/SMBIOS-MacBookPro16%2C2-informational?style=for-the-badge)
![Status](https://img.shields.io/badge/ocvalidate-0%20Errors-brightgreen?style=for-the-badge)

Completely rebuilt **OpenCore 1.0.8** EFI tailored specifically for the **Lenovo IdeaPad S540-14IWL (`81ND`, Intel Core i3-8145U Whiskey Lake-U, Intel UHD Graphics 620, Intel Wi-Fi 6E AX210, Synaptics CX8070 Audio)** running **macOS Tahoe 26.x**. Every ACPI SSDT was compiled directly from this laptop's dumped DSDT (`LENOVO CB-01`) and both included configurations pass `ocvalidate` with **0 errors**.

---

## 📋 Changelog — `v1.0-Reborn`

> **Complete Ground-Up Rebuild:** All previous legacy releases (`v1.0` – `v3.1-experimental`) were retired and replaced with a clean, hardware-exact OpenCore 1.0.8 build generated from scratch for this exact Lenovo IdeaPad S540-14IWL (`81ND`).

- **Rebuilt Completely From Scratch on OpenCore `1.0.8`:** Clean `config.plist` generated directly from OpenCore 1.0.8 `Sample.plist`, verified with `ocvalidate` (**0 errors, 0 missing files**).
- **Custom DSDT-Matched ACPI SSDTs (6× `.aml`, 0 compiler errors/warnings):**
  - `SSDT-PLUG.aml` targeting the exact `\_SB.PR00` processor scope for native XCPM power management.
  - `SSDT-AWAC.aml` setting `STAS = 1` to disable `AWAC` and enable native `RTC`.
  - `SSDT-EC-USBX.aml` adding a laptop-safe dummy `EC` under `\_SB.PCI0.LPCB` (keeping real `EC0` intact for battery/keyboard) + USB power properties (`USBX`).
  - `SSDT-PNLF.aml` (`_UID = 0x13`) under `\_SB.PCI0.GFX0` for native Coffee/Whiskey Lake backlight control.
  - `SSDT-XOSI.aml` + `_OSI → XOSI` patch for Windows 2015 ACPI mode (`I2C0.TPAD` + `GPI0 INT34BB`).
  - `SSDT-SBUS-MCHC.aml` adding `MCHC` and `SBUS.BUS0`.
- **Dual Intel Wi-Fi 6E AX210 (`8086:2725`) Support for macOS Tahoe:**
  - **`config.plist` (Default):** Uses native macOS Tahoe WCL **`AirportItlwm-Tahoe.kext` (`v2.4.0`)** + `itlwm_he=1` (802.11ax / Wi-Fi 6) + `AMFIPass.kext` (`v1.4.1`) — works out of the box including in Installer/Recovery without root patches.
  - **`config-IOSkywalk.plist` (Ready-to-Swap Alternative):** Pre-configured with the full OCLP **`IOSkywalkFamily.kext` (`v1.2.0`) + `IO80211FamilyLegacy.kext` (`v1.0.0`) + `AirportItlwm-Ventura.kext` (`v2.3.0`) + `AMFIPass.kext` + `Kernel → Block com.apple.iokit.IOSkywalkFamily`** stack (just rename to `config.plist` if you prefer OCLP-Mod Modern Wireless root patching).
- **Intel AX210 Bluetooth (`8087:0032` on `HS10`):** Updated to `IntelBluetoothFirmware` (`v2.4.0`), `IntelBTPatcher`, and `BlueToolFixup` (`v2.7.2`) with `-ibtcompatbeta` and NVRAM BT initialization keys.
- **macOS 26 Tahoe Analog Audio Fix (`SimpleHDA` + `AppleALC`):** Added **`SimpleHDA.kext` (`v1.0.2`)** + `DisableLinkeditJettison = true` alongside **`AppleALC.kext` (`v1.9.8`)** with `layout-id = 15` (`0F000000`) for the **Synaptics/Conexant CX8070** (`14F1:1F86`) codec — restores onboard audio removed in macOS Tahoe without breaking SSV.
- **Custom 9-Port USB Map (`USBToolBox 1.2.0` + `UTBMap.kext`):** Built directly from this laptop's DSDT (`0x9ded8086`) — maps `2× USB-A` (`HS01/SS01`, `HS02/SS02`), `1× USB-C` (`HS03/SS03`), and `3× Internal (255)` (`HS06` Camera, `HS07` Fingerprint, `HS10` Intel Bluetooth — fixing Lenovo's BIOS `_UPC` mislabeling that breaks BT on sleep/boot).
- **Exact Whiskey Lake iGPU & Laptop Hardware Tuning:** Configured `Intel UHD Graphics 620` (`8086:3EA0` → spoof `3EA5`, `AAPL,ig-platform-id = 0900A53E`, `stolenmem = 19 MB`, `fbmem = 9 MB`), `VoodooI2C 2.9.1` + `VoodooI2CHID` (without duplicate `VoodooInput`), `ECEnabler 1.0.6` + `SMCBatteryManager`, `BrightnessKeys 1.0.3`, and `NVMeFix 1.1.3`.

---

## 💻 Exact Hardware Specifications

| Component | Exact Hardware (`Lenovo IdeaPad S540-14IWL / 81ND`) | Status |
| :--- | :--- | :--- |
| **Model / Board** | Lenovo IdeaPad S540-14IWL (`81ND`, `LNVNB161216`, BIOS `AHCN28WW(V2.05)`) | ✅ Supported |
| **CPU** | Intel Core i3-8145U (Whiskey Lake-U, 2C/4T, `0x806EB`) | ✅ Native XCPM (`SSDT-PLUG` on `\_SB.PR00`) |
| **iGPU** | Intel UHD Graphics 620 (`VEN_8086&DEV_3EA0`, 1920×1080 @ 60 Hz) | ✅ Full Metal (`0900A53E`, spoof `3EA5`) |
| **Audio** | Intel Cannon Point-LP (`8086:9DC8`) + Synaptics/Conexant **CX8070** (`14F1:1F86`) | ✅ Working (`AppleALC` `layout-id=15` + `SimpleHDA`) |
| **Wi-Fi** | Intel Wi-Fi 6E **AX210** 160MHz (`VEN_8086&DEV_2725`) | ✅ Working (`AirportItlwm-Tahoe` + `IOSkywalk` alt) |
| **Bluetooth** | Intel Wireless Bluetooth (`USB\VID_8087&PID_0032`, port `HS10`) | ✅ Working (`IntelBluetoothFirmware` + `BlueToolFixup`, `HS10 = Internal 255`) |
| **USB Ports** | Intel Cannon Point-LP xHCI (`8086:9DED`, 9-port `UTBMap.kext`) | ✅ Fully Mapped (`2× USB-A`, `1× USB-C`, `3× Internal`) |
| **NVMe SSD** | SK Hynix `HFM128GDHTNG-831` (128 GB) | ✅ Working (`NVMeFix`, **BIOS must be AHCI**) |
| **Trackpad** | I2C HID Precision Touchpad (`ACPI\MSFT0001` on `\_SB.PCI0.I2C0.TPAD`, `GPI0 INT34BB`) | ✅ Native MT2 Gestures (`VoodooI2C` + `VoodooI2CHID`) |
| **Keyboard** | Internal PS/2 Keyboard (`\_SB.PCI0.LPCB.PS2K`) | ✅ Working (`VoodooPS2Controller` + `BrightnessKeys`) |
| **Camera** | Integrated USB Camera (`VID_13D3&PID_56B2`, port `HS06`) | ✅ Working |
| **Battery / EC** | `\_SB.PCI0.LPCB.EC0` (`ACPI\PNP0C09`) | ✅ Working (`SMCBatteryManager` + `ECEnabler`) |
| **SMBIOS** | `MacBookPro16,2` | ✅ Natively Supported on macOS 26 Tahoe |
| **Fingerprint** | Synaptics UWP WBDI SGX (`VID_06CB&PID_00BE`, port `HS07`) | ❌ Unsupported on macOS |
| **SD Card Reader** | BayHubTech Integrated MMC/SD (`VEN_1217&DEV_8621`) | ❌ Unsupported on macOS |

---

## 📂 EFI Structure (`ACPI`, `Drivers` & `Kexts`)

### ACPI (`EFI/OC/ACPI/`)
- `SSDT-PLUG.aml` — CPU XCPM power management (`\_SB.PR00`)
- `SSDT-AWAC.aml` — Disables `AWAC` and enables native `RTC` (`STAS = 1`)
- `SSDT-EC-USBX.aml` — Dummy `EC` under `\_SB.PCI0.LPCB` + `USBX` power properties
- `SSDT-PNLF.aml` — Native backlight control (`_UID = 0x13` on `\_SB.PCI0.GFX0`)
- `SSDT-XOSI.aml` — Windows 2015 `_OSI` spoofing (paired with `_OSI → XOSI` ACPI patch)
- `SSDT-SBUS-MCHC.aml` — `MCHC` and `SBUS.BUS0` devices

### UEFI Drivers (`EFI/OC/Drivers/`)
- `OpenRuntime.efi` — OpenCore runtime services
- `HfsPlus.efi` — HFS+ filesystem driver
- `ResetNvramEntry.efi` — Reset NVRAM option in OpenCore picker

### Kexts (`EFI/OC/Kexts/`)
- `Lilu.kext` (`v1.7.2`) — Core patching engine
- `VirtualSMC.kext` (`v1.3.8`) + `SMCProcessor.kext`, `SMCBatteryManager.kext` — SMC emulation & battery/CPU sensors
- `ECEnabler.kext` (`v1.0.6`) — Allows `SMCBatteryManager` to read >8-bit EC battery fields without DSDT battery patches
- `WhateverGreen.kext` (`v1.7.1`) — Intel UHD 620 framebuffer & Metal patches
- `AppleALC.kext` (`v1.9.8`) + `SimpleHDA.kext` (`v1.0.2`) — Synaptics CX8070 audio (`layout-id = 15`) with Tahoe `AppleHDA` restoration
- `NVMeFix.kext` (`v1.1.3`) — NVMe SSD power management
- `BrightnessKeys.kext` (`v1.0.3`) — Native ACPI brightness hotkeys
- `RestrictEvents.kext` (`v1.1.6`) — System event & update compatibility
- `AMFIPass.kext` (`v1.4.1`) — AMFI compatibility for Tahoe wireless/legacy kexts
- `VoodooPS2Controller.kext` (`v2.3.7`, keyboard plugin only) — Internal PS/2 keyboard
- `VoodooI2C.kext` (`v2.9.1`) + `VoodooI2CHID.kext` — I2C0 HID precision trackpad & multitouch gestures
- `USBToolBox.kext` (`v1.2.0`) + `UTBMap.kext` — Custom 9-port USB map (`0x9ded8086`, `HS06`/`HS07`/`HS10` = Internal `255`)
- **Bluetooth Stack:** `IntelBluetoothFirmware.kext` (`v2.4.0`), `IntelBTPatcher.kext`, `BlueToolFixup.kext` (`v2.7.2`)
- **Wi-Fi Stack (both included):**
  - Default (`config.plist`): `AirportItlwm-Tahoe.kext` (`v2.4.0` native Tahoe WCL)
  - Alternative (`config-IOSkywalk.plist`): `IOSkywalkFamily.kext` (`v1.2.0`, + `Kernel → Block`), `IO80211FamilyLegacy.kext` (`v1.0.0`), `AirportItlwm-Ventura.kext` (`v2.3.0`)

---

## ⚙️ Required BIOS Settings

- **Storage / SATA Controller Mode:** **`AHCI`** *(CRITICAL — Windows ships with Intel RST/RAID `8086:282A`; macOS will not see the SK Hynix NVMe SSD until switched to AHCI!)*
- **Secure Boot:** `Disabled`
- **Fast Boot:** `Disabled`
- **Intel PTT / SGX:** `Disabled` (recommended)

---

## 🚀 USB Creation & Installation Guide (Windows)

1. Flash your macOS Tahoe installer image (e.g. **Olarila Vanilla Tahoe RAW** via **balenaEtcher**) or create a Recovery USB with `macrecovery.py`.
2. Mount the USB **EFI** partition (e.g. via **MiniTool Partition Wizard** + **Explorer++** as Administrator) and copy the **`EFI`** folder from the **`v1.0-Reborn`** Release into the root of the EFI partition.
3. Generate your own unique **`MacBookPro16,2`** serials (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM`) in `EFI/OC/config.plist` under `PlatformInfo → Generic` using **GenSMBIOS** / **OCAT** before signing into iCloud/iServices.
4. On first boot in OpenCore, select **Reset NVRAM** before booting the macOS Tahoe installer.
5. *(Optional — switching to classic `IOSkywalkFamily` Wi-Fi stack):* If you prefer using OCLP-Mod's Modern Wireless root patch instead of native `AirportItlwm-Tahoe.kext`, rename `EFI/OC/config-IOSkywalk.plist` to `config.plist` and run OCLP-Mod after installing macOS.

---

## 🛠️ Post-Install Tweaks

### 1. Stabilize S3 Sleep (`pmset`)
```bash
sudo pmset -a standby 0 autopoweroff 0 powernap 0 proximitywake 0 tcpkeepalive 0
```

### 2. Smoother UI on UHD 620
Enable **System Settings → Accessibility → Display → Reduce transparency** to reduce Liquid Glass blur overhead on Intel UHD 620.

---

## 🆘 Recovery Troubleshooting

1. Reboot into OpenCore and run **Reset NVRAM**.
2. If an OCLP-Mod root patch causes a boot loop, boot into **macOS Recovery → Utilities → Terminal** and revert to the last sealed APFS snapshot:

```bash
mount -uw "/Volumes/Macintosh HD"
bless --mount "/Volumes/Macintosh HD" --bootefi --last-sealed-snapshot
reboot
```
