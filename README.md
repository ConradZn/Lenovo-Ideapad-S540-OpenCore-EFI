![Lenovo IdeaPad S540-14IWL OpenCore EFI](./banner.jpg)

# Lenovo IdeaPad S540-14IWL (81ND) — OpenCore EFI

**[Project Page](https://conradzn.github.io/Lenovo-Ideapad-S540-OpenCore-EFI/)** · [v5.2 Release (`v5.2` · OC `1.0.9`)](https://github.com/ConradZn/Lenovo-Ideapad-S540-OpenCore-EFI/releases/latest) · **[Skalea 1:1 Scaler](https://conradzn.github.io/Skalea/)**

Unified **v5.2** OpenCore `1.0.9` (`e1340b5`) EFI builds for **macOS 26 Tahoe** *(with **[Skalea](https://conradzn.github.io/Skalea/)** `v1.0.54` native 1:1 non-Retina scaler built-in by default — zero app required)* and **macOS 15 Sequoia** on the Lenovo IdeaPad S540-14IWL (`81ND`).  
No OCLP root patching, verified on real hardware.

> **New in v5.2 — [Skalea](https://conradzn.github.io/Skalea/) `v1.0.54` (Zero App Required) + Combo-Jack Mic Fix**  
> Built-in **`Skalea.kext v1.0.54`** unlocks Apple's **native 5-tile System Settings → Displays picker** (*Larger Text · — · Default · — · More Space*) right out of the box with no companion app required, crisp SwiftUI / System Settings text, smooth resolution transitions without black wallpaper strips, and fixed intermittent Finder / Liquid Glass clipping.  
> Also includes `AppleALC layout-id = 21` (separate Internal Mic & combo-jack Line In) and an updated **macOS 15 Sequoia** build — pair Sequoia with **[Glyph](https://conradzn.github.io/Glyph/)** to apply **macOS 27 icons** in one click.

- **v5.2 (`v5.2` · OC `1.0.9`):** [Tahoe EFI (Skalea `v1.0.54` Default)](https://github.com/ConradZn/Lenovo-Ideapad-S540-OpenCore-EFI/releases/download/v5.2/OpenCore-1.0.9-S540-Tahoe.zip) · [Sequoia EFI](https://github.com/ConradZn/Lenovo-Ideapad-S540-OpenCore-EFI/releases/download/v5.2/OpenCore-1.0.9-S540-Sequoia.zip)

---

## What's new in v5.2

- **Official stable OpenCore `1.0.9`:** Upgraded from `1.0.9-dev` to the official `1.0.9` release (`RebuildAppleMemoryMap`, `SyncRuntimePermissions`, `AppleRtcRam`, and `OpenCanopy` fixes; `ocvalidate` 0 issues on both builds).
- **`VoodooI2C` (`dc1d2df`) sleep/wakeup fix:** Includes upstream PR #606 (*recover from a wakeup missed before transfer sleeps*), preventing unresponsive I2C touchpad after sleep/wake.
- **`SimpleHDA 1.0.3` (Tahoe):** Updated from `1.0.2` to `1.0.3` (adds embedded AppleALC/VoodooHDA backends while keeping full external `AppleALC` `layout-id = 21` compatibility).

- **Skalea updated to `v1.0.54` (Tahoe, zero app required):** Unlocks macOS's native 5-tile Retina scaling picker right inside **System Settings → Displays** (`1440×810 @ 1.33×` centered as *Default*), crisp SwiftUI / System Settings text (`CGDrawingLayer` & `RBDrawingLayer`), smooth resolution transitions without black wallpaper strips (`CoreDisplay` fade-in settle), Safari 1px seam fix, Apple Music `1.125×` crash fix, Save overwrite dialog fix, and fixed intermittent Finder / Liquid Glass window clipping.
- **Combo-jack microphone fix (`layout-id = 21`):** Switched Synaptics CX8070 `AppleALC` layout-id from `15` to `21` in both Tahoe and Sequoia builds for separate Internal Mic and combo-jack Line In.
- **Clean OpenCore bootpicker:** Both builds ship with `HideAuxiliary = True` (bootpicker shows only macOS; press `Spacebar` for Recovery and Reset NVRAM), `PollAppleHotKeys = True`, and `5s` picker `Timeout`.
- **Unified OpenCore `1.0.9` (`e1340b5`) & latest kexts:** `VoodooI2C 2.9.1 (dc1d2df)`, `Lilu 1.7.3`, `VirtualSMC 1.3.9`, `WhateverGreen 1.7.2`, `AppleALC 1.9.9`, `CPUFriend 1.3.1`, `RestrictEvents 1.1.7`, `NVMeFix 1.1.4`, `BrcmPatchRAM 2.7.3`, `VoodooPS2 2.3.8`, `ECEnabler 1.0.6`, and `BrightnessKeys 1.0.4`.
- **iServices (iMessage/FaceTime) & warm-reboot fixes (Tahoe):** `NullEthernet.kext` + `SSDT-RMNE.aml` (`en0` built-in Ethernet), `UpdateSMBIOSMode = Create` (`CustomSMBIOSGuid = False`) + `AdviseFeatures = True`, `FadtEnableReset = True`, and 2 `AirportItlwm 2.4.0` kernel patches eliminating `ItlIwx::intrFilter` warm-reboot panics.
- **Intel UHD 620 GuC + RPS tuning:** Apple GuC (`igfxfw = 02000000`) + hardware GPU clock scaling (`rps-control = 01000000`) in `DeviceProperties` with clean `boot-args`.

---

## Builds

Both builds share the same OpenCore `1.0.9` core (`Lilu`, `VirtualSMC`, `LenSMC`, `WhateverGreen`, `CPUFriend`, `VoodooI2C`, `VoodooPS2`, overnight S3 sleep & RTC patches). Pick the one that matches your macOS version:

| | `OpenCore-1.0.9-S540-Tahoe.zip` | `OpenCore-1.0.9-S540-Sequoia.zip` |
| :--- | :--- | :--- |
| **macOS** | **macOS 26 Tahoe (`25.x`) — Native 1:1 Skalea scaling** | **macOS 15 Sequoia (`24.x`) — Lightning Fast** |
| **SMBIOS** | `MacBookPro16,2` | `MacBookPro15,2` |
| **boot-args** | `-ibtcompatbeta itlwm_he=1` | `-ibtcompatbeta itlwm_he=1 -btleadv` |
| **Display Scaler** | **[Skalea](https://conradzn.github.io/Skalea/) `v1.0.54` (`MinKernel 25.0.0`, default ON)** | Standard macOS display modes |
| **Wi-Fi** | `AirportItlwm` (`v2.4.0` WCL, `en1`, warm-reboot kernel patches) + `NullEthernet` (`en0` built-in) | [ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm) (`v0.7.0-beta.3`, native AWDL AirDrop) |
| **Bluetooth** | `IntelBluetoothFirmware` + `BlueToolFixup` + `IntelBTPatcher` | `IntelBluetoothFirmware` + `BlueToolFixup` + `BTLEAdvFixup` (`-btleadv`) |
| **Audio** | `AppleALC` + `SimpleHDA` (`MinKernel 25.0.0`) | Native `AppleHDA` + `AppleALC` (`layout-id = 21`) |
| **USB Map** | `USBMap-Tahoe.kext` (9 ports, `25.x+`) | `USBMap-Sequoia.kext` (9 ports, `24.x`) |
| **Bootpicker** | `HideAuxiliary = True` · `Timeout = 5s` (`Space` = Recovery/NVRAM) | `HideAuxiliary = True` · `Timeout = 5s` (`Space` = Recovery/NVRAM) |

> Need to temporarily disable `Skalea.kext` at boot? Add `-skaleaoff` to `boot-args`. Verified on macOS Tahoe 26.7.4 (`25G429`) and 26.7.5 (`25G450`).

> When running a Sequoia point update (e.g. `15.6.1 → 15.8.x`), temporarily remove `-btleadv` from `boot-args` or disable `BTLEAdvFixup.kext`, then turn it back on after the update finishes.

---

## What works

- **Graphics:** Intel UHD 620, full Metal acceleration, Apple GuC (`igfxfw=2`) + hardware RPS (`rps-control=1`), `2048 MB` VRAM, brightness control (clean `boot-args`)
- **Display scaling:** True 1:1 native fractional HiDPI (`1707×960` down to `1024×576`, e.g. `1440×810 @ 1.33×` or `1280×720 @ 1.50×`) on Tahoe via **[Skalea](https://conradzn.github.io/Skalea/)** — zero 2× upscaling overhead!
- **CPU & power:** Improved `CPUFriend` + `CPUFriendDataProvider` tuning for i3-8145U (`800 MHz` idle to `3.9 GHz` turbo, `EPP 0x20`), accurate battery status
- **Lenovo EC:** [LenSMC](https://conradzn.github.io/LenSMC/) (`Fn+Q` thermal profiles, 60% battery conservation, Rapid Charge, FnLock, sensors)
- **Wireless:** Intel AX210 Wi-Fi and Bluetooth (no OCLP required; after deep S3 sleep, BT takes ~15s to reload firmware)
- **Audio:** Speakers, mic, and headphone jack (`layout-id = 21` — separate Internal Mic & combo-jack Line In)
- **Input:** I2C precision trackpad with gestures, internal keyboard, brightness and Fn keys
- **Sleep & USB:** Overnight S3 sleep (`SSDT-GPRW` + RTC wake patch), 9-port USB map, webcam

**Not supported:** Fingerprint reader, built-in BayHubTech SD card reader.

---

## Install

### 1. BIOS (`F2`)

- **SATA Controller Mode:** `AHCI` (macOS will not see the SSD in RAID/RST mode)
- **Secure Boot:** `Disabled`
- **Fast Boot:** `Disabled`
- **Intel PTT / SGX** *(if present)*: `Disabled`

### 2. USB & Serial Numbers

1. Create a macOS installer USB using `macrecovery.py` (Wi-Fi works inside Recovery) or `createinstallmedia`.
2. Download the **Tahoe** or **Sequoia** ZIP from [Releases (`v5.2`)](https://github.com/ConradZn/Lenovo-Ideapad-S540-OpenCore-EFI/releases/latest) and copy the `EFI` folder to your USB's EFI partition.
3. Open `EFI/OC/config.plist` in [OCAuxiliaryTools](https://github.com/ic005k/OCAuxiliaryTools) or GenSMBIOS, go to `PlatformInfo → Generic`, keep **`MacBookPro16,2`** *(Tahoe)* or **`MacBookPro15,2`** *(Sequoia)*, and generate your own `SystemSerialNumber`, `MLB`, `SystemUUID`, and `ROM`.

### 3. Boot

Press `F12` on startup, boot from USB, press `Spacebar` → **Reset NVRAM** once, then install macOS onto an APFS / GUID partition. After installation, copy the same `EFI` folder to the internal SSD's EFI partition.

*(Both v5.2 builds ship with `HideAuxiliary = true` and `Timeout = 5s` — only macOS is shown by default; press `Spacebar` at the OpenCore picker to reveal Recovery and Reset NVRAM.)*

---

## Post-install

### 1. Overnight S3 sleep

```bash
sudo pmset -a hibernatemode 0 womp 0 standby 0 autopoweroff 0 powernap 0 proximitywake 0 tcpkeepalive 0
```

### 2. Native 1:1 Fractional Scaling with Skalea *(Default on Tahoe)*

`Skalea.kext v1.0.54` is already installed and enabled by default in the Tahoe `v5.2` EFI — **no app required**:

1. Open **System Settings → Displays** and choose from Apple's native 5-tile Retina picker (*Larger Text · — · Default (`1440×810` @ `1.33×`) · — · More Space*).
2. Recommended text clarity setting on non-Retina 1080p panels:
   ```bash
   defaults -currentHost write -g AppleFontSmoothing -int 1
   ```
3. Optional: if you want 1-click Diagnostics export or a one-click sRGB ColorSync fix, grab `Skalea.app` from [conradzn.github.io/Skalea](https://conradzn.github.io/Skalea/).

### 3. macOS 26/27 look on Sequoia *(Optional)*

Want a touch of the macOS 26/27 visual style while keeping Sequoia's speed? Download **[Glyph](https://conradzn.github.io/Glyph/)** and apply **macOS 27 icons from GitHub** (works out of the box with Sequoia's SSV configuration, or via SIP-safe mode).

### 4. Bluetooth stability on 8 GB RAM *(Tahoe)*

<details>
<summary>Optional LaunchAgent to prevent <code>bluetoothd</code> disconnects on 8 GB RAM</summary>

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

</details>

### 5. PrintScreen (`PrtSc`) for screenshots *(Optional)*

<details>
<summary>Bind the <code>PrtSc</code> key (<code>F13</code> via VoodooPS2Keyboard) to native macOS screenshots</summary>

- **`PrtSc`** — select area & save to file (`Cmd+Shift+4`; press `Space` for window capture)
- **`Ctrl + PrtSc`** — select area & copy to clipboard (`Cmd+Ctrl+Shift+4`)
- **`Shift + PrtSc`** — open Screenshot & recording toolbar (`Cmd+Shift+5`)

```bash
defaults write com.apple.symbolichotkeys AppleSymbolicHotKeys -dict-add 30 '<dict><key>enabled</key><true/><key>value</key><dict><key>parameters</key><array><integer>65535</integer><integer>105</integer><integer>8388608</integer></array><key>type</key><string>standard</string></dict></dict>'
defaults write com.apple.symbolichotkeys AppleSymbolicHotKeys -dict-add 31 '<dict><key>enabled</key><true/><key>value</key><dict><key>parameters</key><array><integer>65535</integer><integer>105</integer><integer>8650752</integer></array><key>type</key><string>standard</string></dict></dict>'
defaults write com.apple.symbolichotkeys AppleSymbolicHotKeys -dict-add 184 '<dict><key>enabled</key><true/><key>value</key><dict><key>parameters</key><array><integer>65535</integer><integer>105</integer><integer>8519680</integer></array><key>type</key><string>standard</string></dict></dict>'
/System/Library/PrivateFrameworks/SystemAdministration.framework/Resources/activateSettings -u
```

</details>

---

## Companion apps

Built specifically for this setup and other macOS machines:

- **[Skalea](https://conradzn.github.io/Skalea/)** — first-ever native 1:1 non-Retina fractional HiDPI scaler for macOS (zero 2× upscaling, native 5-tile System Settings → Displays picker, zero app required)
- **[Glyph](https://conradzn.github.io/Glyph/)** — switch your Sequoia icons to macOS 27 style (SIP-safe & 1-click SSV bulk icon packs)
- **[LenSMC](https://conradzn.github.io/LenSMC/)** — Lenovo thermal profiles (`Fn+Q`), 60% battery cap, sensors & Fn HUD
- **[Aera](https://conradzn.github.io/Aera/)** — 0 ms trackpad double-tap drag release
- **[Moshi](https://conradzn.github.io/Moshi/)** — lightweight floating app launcher
- **[Veil](https://conradzn.github.io/Veil/)** — checkbox menu bar icon hider & transparent menu bar

---

## Hardware & EFI contents

<details>
<summary>Tested hardware, SSDTs, drivers &amp; kexts</summary>

### Hardware
| Component | Spec |
| :--- | :--- |
| **Model / BIOS** | Lenovo IdeaPad S540-14IWL (`81ND`, `LNVNB161216`, `AHCN28WW V2.05`) |
| **CPU** | Intel Core i3-8145U (Whiskey Lake-U, 2C/4T, `800 MHz`–`3.9 GHz`) |
| **iGPU** | Intel UHD Graphics 620 (`8086:3EA0`, 1920×1080 @ 60 Hz, `00009B3E`) |
| **Audio** | Intel Cannon Point-LP (`8086:9DC8`) + Synaptics CX8070 (`layout-id = 21`) |
| **Wi-Fi / BT** | Intel AX210 (`8086:2725`) + Intel Bluetooth (`8087:0032` on `HS10`) |
| **Storage** | SK Hynix NVMe SSD (`AHCI`) |
| **Input / Cam** | I2C HID Precision Touchpad (`MSFT0001`), PS/2 keyboard, USB webcam (`HS06`) |
| **SMBIOS / SIP** | `MacBookPro16,2` (Tahoe) / `MacBookPro15,2` (Sequoia) · `csr-active-config = 00000000` (Tahoe) / `03080000` (Sequoia) |

### ACPI SSDTs
`SSDT-PLUG.aml`, `SSDT-AWAC.aml`, `SSDT-EC-USBX.aml`, `SSDT-PNLF.aml`, `SSDT-XOSI.aml`, `SSDT-SBUS-MCHC.aml`, `SSDT-GPRW.aml`

### Drivers
`OpenRuntime.efi`, `OpenCanopy.efi` (`Flavours-OSX26`), `HfsPlus.efi`, `ResetNvramEntry.efi`

### Kexts
- `Lilu` (`1.7.3`), `VirtualSMC` (`1.3.9`), `SMCProcessor`, `SMCBatteryManager`
- `LenSMC` (`1.1.0`), `WhateverGreen` (`1.7.2`), **`Skalea` (`1.0.54`, Tahoe default)**
- `AppleALC` (`1.9.9`) + `SimpleHDA` (`1.0.3`, Tahoe only)
- Tahoe wireless: `AirportItlwm` (`2.4.0` WCL), `IntelBluetoothFirmware` (`2.5.0`), `IntelBTPatcher` (`2.5.0`), `BlueToolFixup` (`2.7.3`)
- Sequoia wireless: `ForbiddenItlwm` (`0.7.0-beta.3`), `BTLEAdvFixup` (`0.9.12`), `IntelBluetoothFirmware` (`2.5.0`), `BlueToolFixup` (`2.7.3`)
- `CPUFriend` (`1.3.1`) + `CPUFriendDataProvider` (`1.0.2`), `USBMap-Tahoe` / `USBMap-Sequoia`, `NVMeFix` (`1.1.4`), `BrightnessKeys` (`1.0.4`), `VoodooPS2Controller` (`2.3.8`), `VoodooI2C` (`2.9.1`) + `VoodooI2CHID`

</details>

---

## Credits

Huge thanks to the open-source Hackintosh community and maintainers whose projects make this EFI possible:

- **[Apple](https://www.apple.com)** for macOS
- **[Acidanthera](https://github.com/acidanthera)** for [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg), [Lilu](https://github.com/acidanthera/Lilu), [VirtualSMC](https://github.com/acidanthera/VirtualSMC), [WhateverGreen](https://github.com/acidanthera/WhateverGreen), [AppleALC](https://github.com/acidanthera/AppleALC), [CPUFriend](https://github.com/acidanthera/CPUFriend), [NVMeFix](https://github.com/acidanthera/NVMeFix), [BrightnessKeys](https://github.com/acidanthera/BrightnessKeys), [BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM) (`BlueToolFixup`), [RestrictEvents](https://github.com/acidanthera/RestrictEvents), and [VoodooPS2](https://github.com/acidanthera/VoodooPS2)
- **[OpenIntelWireless](https://github.com/OpenIntelWireless)** for [itlwm / AirportItlwm](https://github.com/OpenIntelWireless/itlwm) and [IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware)
- **[retropineaple](https://github.com/retropineaple/ForbiddenItlwm)** for `ForbiddenItlwm` & `BTLEAdvFixup` (native AWDL AirDrop on Sequoia)
- **[laobamac](https://github.com/laobamac)** for `SimpleHDA` and `AirportItlwm` Tahoe WCL support
- **[VoodooI2C](https://github.com/VoodooI2C/VoodooI2C)** for I2C precision trackpad drivers (`VoodooI2C` & `VoodooI2CHID`)
- **[1Revenger1](https://github.com/1Revenger1/ECEnabler)** for `ECEnabler`
- **[zhen-zen](https://github.com/zhen-zen/YogaSMC)** for `YogaSMC` (upstream base for [LenSMC](https://github.com/ConradZn/LenSMC))
- **[corpnewt](https://github.com/corpnewt)** for [USBMap](https://github.com/corpnewt/USBMap), [CPUFriendFriend](https://github.com/corpnewt/CPUFriendFriend), and [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS)
- **[Dortania](https://dortania.github.io/OpenCore-Install-Guide/)** for the OpenCore Install Guide and nightly builds
- **[ic005k](https://github.com/ic005k/OCAuxiliaryTools)** for `OCAuxiliaryTools`
