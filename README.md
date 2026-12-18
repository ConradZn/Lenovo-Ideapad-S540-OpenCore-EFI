![Lenovo IdeaPad S540-14IWL OpenCore EFI](./banner.jpg)

# Lenovo IdeaPad S540-14IWL (81ND) — OpenCore EFI

**[Project Page](https://conradzn.github.io/Lenovo-Ideapad-S540-OpenCore-EFI/)** · [4.1 Final Release (`v4.1-Final` · OC `1.0.9-dev`)](https://github.com/ConradZn/Lenovo-Ideapad-S540-OpenCore-EFI/releases/latest) · [Nightly / Dev (`OC 1.0.9-dev`)](./nightly/)

Unified **4.1 Final** OpenCore `1.0.9-dev` (`f2b0aba`) + latest Dortania nightly kext builds for **macOS 15 Sequoia** *(Recommended)* and **macOS 26 Tahoe** on the Lenovo IdeaPad S540-14IWL (`81ND`).  
No OCLP root patching, validated with `ocvalidate 1.0.9` (0 issues) on real hardware.

> **Recommended: macOS 15 Sequoia Build (`4.0 Final`)**  
> This laptop is **Lightning Fast** on the **Sequoia** build — you can even enable native 2× **HiDPI** scaling (via [SharpScaler](https://github.com/ConradZn/SharpScaler)) and the laptop stays just as fast and responsive.  
> **macOS 26 Tahoe** is unfortunately noticeably slower on Intel UHD 620, though the Tahoe build is still included if you want to try it.  
> Want a touch of the **macOS 26/27 UI** while keeping Sequoia's speed? Download **[Glyph](https://github.com/ConradZn/Glyph)** and apply **macOS 27 icons from GitHub**!

> **Maintenance Status — 4.0 Final**  
> This EFI has reached its **Final** stage (`4.0 Final`). Going forward, it will only be updated for new kext releases and new OpenCore bootloader versions.

- **4.1 Final (`v4.1-Final` · OC `1.0.9-dev` + latest nightly kexts):** [Sequoia EFI — Recommended](https://github.com/ConradZn/Lenovo-Ideapad-S540-OpenCore-EFI/releases/download/v4.1-Final/OpenCore-1.0.9-dev-S540-Sequoia.zip) · [Tahoe EFI](https://github.com/ConradZn/Lenovo-Ideapad-S540-OpenCore-EFI/releases/download/v4.1-Final/OpenCore-1.0.9-dev-S540-Tahoe.zip)
- **Direct mirror (`nightly/`):** [Sequoia](https://github.com/ConradZn/Lenovo-Ideapad-S540-OpenCore-EFI/raw/main/nightly/OpenCore-1.0.9-dev-S540-Sequoia.zip) · [Tahoe](https://github.com/ConradZn/Lenovo-Ideapad-S540-OpenCore-EFI/raw/main/nightly/OpenCore-1.0.9-dev-S540-Tahoe.zip)

---

## What's new in 4.1 Final

- **Unified latest OpenCore & Nightly Kexts (`2026-12-18`):** Updated both Sequoia and Tahoe builds to **OpenCore `1.0.9-dev` (`f2b0aba`)**, `VoodooI2C 2.9.1` (`f8371ef`), `Lilu 1.7.3`, `VirtualSMC 1.3.9`, `WhateverGreen 1.7.2`, `AppleALC 1.9.9`, `CPUFriend 1.3.1`, `RestrictEvents 1.1.7`, `NVMeFix 1.1.4`, `BrcmPatchRAM 2.7.3`, `VoodooPS2 2.3.8`, `ECEnabler 1.0.6`, and `BrightnessKeys 1.0.4` (`ocvalidate 1.0.9`: 0 issues).
- **Intel UHD 620 GuC + RPS tuning:** Added Apple GuC (`igfxfw = 02000000`) and full hardware GPU clock scaling (`rps-control = 01000000`) in `DeviceProperties` while keeping `boot-args` completely clean.
- **Faster & cleaner boot:** Enabled `PollAppleHotKeys = True` (native Mac boot shortcuts) and shortened picker `Timeout` to `3s`.
- **Glyph SSV ready:** Sequoia build ships with `csr-active-config = 03080000` so you can customize system & Finder icons with macOS 27 icon packs right away via [Glyph](https://github.com/ConradZn/Glyph) *(set `csr-active-config = 00000000` in `config.plist` if you prefer Full SIP enabled)*.

---

## Builds

Both builds share the same OpenCore `1.0.8` core (`Lilu`, `VirtualSMC`, `LenSMC`, `WhateverGreen`, `CPUFriend`, `VoodooI2C`, `VoodooPS2`, overnight S3 sleep & RTC patches). Pick the one that matches your macOS version:

| | `OpenCore-1.0.8-S540-Sequoia.zip` *(Recommended)* | `OpenCore-1.0.8-S540-Tahoe.zip` *(Optional)* |
| :--- | :--- | :--- |
| **macOS** | **macOS 15 Sequoia (`24.x`) — Lightning Fast + full-speed HiDPI** | macOS 26 Tahoe (`25.x`) — slower UI on UHD 620 |
| **SMBIOS** | `MacBookPro15,2` | `MacBookPro16,2` |
| **boot-args** | `-ibtcompatbeta itlwm_he=1 -btleadv` | `-ibtcompatbeta itlwm_he=1` |
| **Wi-Fi** | [ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm) (`v0.7.0-beta.3`, native AWDL AirDrop) | `AirportItlwm` (`v2.4.0` WCL, `en0`) |
| **Bluetooth** | `IntelBluetoothFirmware` + `BlueToolFixup` + `BTLEAdvFixup` (`-btleadv`) | `IntelBluetoothFirmware` + `BlueToolFixup` + `IntelBTPatcher` |
| **Audio** | Native `AppleHDA` + `AppleALC` (`layout-id = 15`) | `AppleALC` + `SimpleHDA` (`MinKernel 25.0.0`) |
| **USB Map** | `USBMap-Sequoia.kext` (9 ports, `24.x`) | `USBMap-Tahoe.kext` (9 ports, `25.x+`) |
| **SharpScaler** | Enabled (read-only; `ssfilter` optional) | Enabled (read-only; `ssfilter` optional) |

> `SharpScaler.kext` loads in safe read-only mode by default (`ssfilter` is optional — toggle filters live in **SharpScaler.app** or add `ssfilter=2` to `boot-args` to apply edge-enhance at boot).

> When running a Sequoia point update (e.g. `15.6.1 → 15.8.x`), temporarily remove `-btleadv` from `boot-args` or disable `BTLEAdvFixup.kext`, then turn it back on after the update finishes.

---

## What works

- **Graphics:** Intel UHD 620, full Metal acceleration, Apple GuC (`igfxfw=2`) + hardware RPS (`rps-control=1`), `2048 MB` VRAM, brightness control (clean `boot-args`)
- **Display scaling:** Native 2× HiDPI (`1280×720` / `1344×756` / `1440×810`) via [SharpScaler](https://github.com/ConradZn/SharpScaler) — stays Lightning Fast on Sequoia!
- **CPU & power:** Improved `CPUFriend` + `CPUFriendDataProvider` tuning for i3-8145U (`800 MHz` idle to `3.9 GHz` turbo, `EPP 0x40`), accurate battery status
- **Lenovo EC:** [LenSMC](https://github.com/ConradZn/LenSMC) (`Fn+Q` thermal profiles, 60% battery conservation, Rapid Charge, FnLock, sensors)
- **Wireless:** Intel AX210 Wi-Fi and Bluetooth (no OCLP required; after deep S3 sleep, BT takes ~15s to reload firmware)
- **Audio:** Speakers, mic, and headphone jack (`layout-id = 15`)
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
2. Download the **Sequoia** *(Recommended)* or Tahoe ZIP from [Releases](https://github.com/ConradZn/Lenovo-Ideapad-S540-OpenCore-EFI/releases/latest) and copy the `EFI` folder to your USB's EFI partition.
3. Open `EFI/OC/config.plist` in [OCAuxiliaryTools](https://github.com/ic005k/OCAuxiliaryTools) or GenSMBIOS, go to `PlatformInfo → Generic`, keep **`MacBookPro15,2`** *(Sequoia)* or **`MacBookPro16,2`** *(Tahoe)*, and generate your own `SystemSerialNumber`, `MLB`, `SystemUUID`, and `ROM`.

### 3. Boot

Press `F12` on startup, boot from USB, press `Spacebar` → **Reset NVRAM** once, then install macOS onto an APFS / GUID partition. After installation, copy the same `EFI` folder to the internal SSD's EFI partition.

*(Sequoia 4.0 Final ships with `HideAuxiliary = true` and `ScanPolicy = 17760515`. Press `Spacebar` at the OpenCore picker to reveal Reset NVRAM or Recovery, and set `ScanPolicy = 0` if you dual-boot other OSes on unusual filesystems.)*

---

## Post-install

### 1. Overnight S3 sleep

```bash
sudo pmset -a hibernatemode 0 womp 0 standby 0 autopoweroff 0 powernap 0 proximitywake 0 tcpkeepalive 0
```

### 2. Native HiDPI scaling *(Stays Lightning Fast on Sequoia)*

Download `SharpScaler-2.2.0-App.zip` from [Releases](https://github.com/ConradZn/Lenovo-Ideapad-S540-OpenCore-EFI/releases/latest), open **SharpScaler**, click **Install HiDPI**, reboot once, and pick **`1280×720`** or **`1344×756` (`HW PIPE 2×`)** (or `1440×810`).

<details>
<summary>Manual display override (without SharpScaler.app)</summary>

```bash
sudo mkdir -p /Library/Displays/Contents/Resources/Overrides/DisplayVendorID-30e4
sudo tee /Library/Displays/Contents/Resources/Overrides/DisplayVendorID-30e4/DisplayProductID-5ec > /dev/null << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>DisplayProductID</key>
	<integer>1516</integer>
	<key>DisplayProductName</key>
	<string>Color LCD</string>
	<key>DisplayVendorID</key>
	<integer>12516</integer>
	<key>IOGFlags</key>
	<integer>4</integer>
	<key>scale-resolutions</key>
	<array>
		<data>AAAFAAAAAtAAAAAB</data>
		<data>AAAFQAAAAvQAAAAB</data>
		<data>AAAFoAAAAyoAAAAB</data>
		<data>AAAGAAAAA2AAAAAB</data>
		<data>AAAGQAAAA4QAAAAB</data>
		<data>AAAHgAAABDgAAAAB</data>
		<data>AAAKAAAABaAAAAAJAKAAAA==</data>
		<data>AAAKgAAABegAAAAJAKAAAA==</data>
		<data>AAALQAAABlQAAAAJAKAAAA==</data>
		<data>AAAMAAAABsAAAAAJAKAAAA==</data>
		<data>AAAMgAAABwgAAAAJAKAAAA==</data>
		<data>AAAHgAAABDgAAAAJACAAAA==</data>
	</array>
</dict>
</plist>
EOF

sudo defaults write /Library/Preferences/com.apple.windowserver DisplayResolutionEnabled -bool true
sudo rm -f /Library/ColorSync/Profiles/Displays/Unknown* /Library/ColorSync/Profiles/Displays/Virtual* ~/Library/ColorSync/Profiles/Displays/Virtual*
sudo rm -f /Library/Preferences/com.apple.ColorSync.Devices.plist /Library/Preferences/com.apple.windowserver.displays.plist
```

Reboot once, then pick your HiDPI resolution in **System Settings → Displays**.

</details>

### 3. macOS 26/27 look on Sequoia *(Optional)*

Want a touch of the macOS 26/27 visual style without sacrificing Sequoia's speed? Download **[Glyph](https://github.com/ConradZn/Glyph/releases/latest)** and apply **macOS 27 icons from GitHub** (works out of the box with Sequoia 4.0 Final's SSV configuration, or via SIP-safe mode!).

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

---

## Companion apps

Built specifically for this setup and other macOS machines:

- **[Glyph](https://conradzn.github.io/Glyph/)** — switch your Sequoia icons to macOS 27 style (SIP-safe & 1-click SSV bulk icon packs)
- **[SharpScaler](https://conradzn.github.io/SharpScaler/)** — native HiDPI installer & live Intel Pipe Scaler filters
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
| **Audio** | Intel Cannon Point-LP (`8086:9DC8`) + Synaptics CX8070 (`layout-id = 15`) |
| **Wi-Fi / BT** | Intel AX210 (`8086:2725`) + Intel Bluetooth (`8087:0032` on `HS10`) |
| **Storage** | SK Hynix NVMe SSD (`AHCI`) |
| **Input / Cam** | I2C HID Precision Touchpad (`MSFT0001`), PS/2 keyboard, USB webcam (`HS06`) |
| **SMBIOS / SIP** | `MacBookPro15,2` (Sequoia) / `MacBookPro16,2` (Tahoe) · `csr-active-config = 03080000` (Sequoia) / `00000000` (Tahoe) |

### ACPI SSDTs
`SSDT-PLUG.aml`, `SSDT-AWAC.aml`, `SSDT-EC-USBX.aml`, `SSDT-PNLF.aml`, `SSDT-XOSI.aml`, `SSDT-SBUS-MCHC.aml`, `SSDT-GPRW.aml`

### Drivers
`OpenRuntime.efi`, `OpenCanopy.efi` (`Flavours-OSX26`), `HfsPlus.efi`, `ResetNvramEntry.efi`

### Kexts
- `Lilu` (`1.7.3`), `VirtualSMC` (`1.3.9`), `SMCProcessor`, `SMCBatteryManager`
- `LenSMC` (`1.1.0`), `WhateverGreen` (`1.7.2`), `SharpScaler` (`1.1.0`)
- `AppleALC` (`1.9.9`) + `SimpleHDA` (`1.0.2`, Tahoe only)
- Sequoia wireless: `ForbiddenItlwm` (`0.7.0-beta.3`), `BTLEAdvFixup` (`0.9.12`), `IntelBluetoothFirmware` (`2.5.0`), `BlueToolFixup` (`2.7.3`)
- Tahoe wireless: `AirportItlwm` (`2.4.0` WCL), `IntelBluetoothFirmware` (`2.5.0`), `IntelBTPatcher` (`2.5.0`), `BlueToolFixup` (`2.7.3`)
- `CPUFriend` (`1.3.0`) + `CPUFriendDataProvider` (`1.0.2`), `USBMap-Sequoia` / `USBMap-Tahoe`, `NVMeFix` (`1.1.4`), `BrightnessKeys` (`1.0.4`), `VoodooPS2Controller` (`2.3.8`), `VoodooI2C` (`2.9.1`) + `VoodooI2CHID`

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
