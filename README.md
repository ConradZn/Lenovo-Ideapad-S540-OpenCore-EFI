<div align="center">

![Lenovo IdeaPad S540-14IWL — macOS Sequoia 15 & Tahoe 26](./banner.jpg)

# Lenovo IdeaPad S540-14IWL (`81ND`) — macOS Sequoia 15 & Tahoe 26 OpenCore EFI

[![macOS](https://img.shields.io/badge/macOS-Sequoia%2015%20%7C%20Tahoe%2026-000000?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/ConradZn/Lenovo-Ideapad-S540-OpenCore-EFI/releases/latest)
[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-0071E3?style=for-the-badge)](https://github.com/acidanthera/OpenCorePkg)
[![Release](https://img.shields.io/badge/Latest-v3.4--Sequoia--Tahoe-7C3AED?style=for-the-badge)](https://github.com/ConradZn/Lenovo-Ideapad-S540-OpenCore-EFI/releases/latest)
[![Status](https://img.shields.io/badge/Status-Fully%20Working-22C55E?style=for-the-badge)](#-what-works)
[![SIP](https://img.shields.io/badge/SIP-Enabled%20(No%20OCLP)-10B981?style=for-the-badge)](#-why-this-build)

**Complete, plug-and-play OpenCore `1.0.8` EFI builds for running macOS 15 Sequoia or macOS 26 Tahoe on the Lenovo IdeaPad S540-14IWL (`81ND`).**  
No OCLP-Mod root patching needed • Full SIP enabled • True overnight S3 Sleep • Wi-Fi, Bluetooth, Audio, iGPU, Trackpad & CPU Turbo all working out of the box.

</div>

---

## 📦 Two Ready-to-Boot Builds (Sequoia vs Tahoe)

Every Release ships **both** dedicated OpenCore `1.0.8` EFI packages side-by-side — pick the one matching your macOS version:

| Component | `OpenCore-1.0.8-S540-Sequoia.zip` *(macOS 15.x)* | `OpenCore-1.0.8-S540-Tahoe.zip` *(macOS 26.x)* |
| :--- | :--- | :--- |
| **Target macOS** | **macOS 15 Sequoia** (`Darwin 24.x`) — fastest UI/scrolling on Intel UHD 620 (no Liquid Glass blur) | **macOS 26 Tahoe** (`Darwin 25.x`) — latest macOS with Liquid Glass UI |
| **Wi-Fi & AirDrop** | **[`ForbiddenItlwm.kext`](https://github.com/retropineaple/ForbiddenItlwm)** (`v0.7.0-beta.3-Sequoia`) — Intel Wi-Fi + native AWDL AirDrop | `AirportItlwm.kext` (`v2.4.0` Tahoe WCL) — native Tahoe Wi-Fi (`en0`) |
| **Bluetooth** | `IntelBluetoothFirmware` + `BlueToolFixup` + **`BTLEAdvFixup.kext`** (`v0.9.12-Sequoia`, `-btleadv`, replaces `IntelBTPatcher`) | `IntelBluetoothFirmware` + `IntelBTPatcher` + `BlueToolFixup` |
| **Audio** | **Native `AppleHDA` + `AppleALC.kext`** (`layout-id = 15`) — no `SimpleHDA` needed | `AppleALC.kext` + **`SimpleHDA.kext`** (`MinKernel = 25.0.0`, restores Tahoe audio) |
| **USB Port Map** | **`USBMap-Sequoia.kext`** (native codeless `AppleUSBHostMergeProperties`, 9 ports, `24.0.0–24.99.99`) | **`USBMap-Tahoe.kext`** (native codeless `AppleUSBHostMergeProperties`, 9 ports, `25.0.0+`) |
| **`SharpScaler.kext`** | Included in `Kexts/` (**disabled by default** — enable in `config.plist` if needed) | **Enabled by default** (`ssfilter=2` — hardware `PS_1A Edge Enhance`) |
| **Shared Core** | OpenCore `1.0.8`, `Lilu`, `VirtualSMC`, **`LenSMC.kext` (`v1.1.0`)**, `WhateverGreen` (`-igfxblt igfxrpsc=1`), `CPUFriend`, `VoodooI2C`, `VoodooPS2`, Full SIP (`00000000`), overnight S3 Sleep & RTC fixes | Same shared core |

> **Updating macOS Sequoia with `ForbiddenItlwm`:** Before running a macOS Sequoia point update (e.g., `15.6.1 → 15.8.x`), temporarily remove `-btleadv` from `boot-args` (or disable `BTLEAdvFixup.kext`), finish the update, then re-enable it.

---

> [!IMPORTANT]
> **PLEASE READ AFTER INSTALLING!**  
> As soon as macOS Tahoe finishes installing and boots to your desktop, **go straight to the [Post-Install Steps](#-post-install-steps-do-this-right-after-first-boot)**!  
> Those 3 quick copy-paste commands take less than 2 minutes and give you:
> - Sharp **Native `HW PIPE 2×` Retina HiDPI (`1280×720` recommended for UHD 620)** + hardware `SharpScaler` sharpening tailored for this 14" 1080p screen
> - **Rock-solid overnight S3 sleep & wake**
> - **Crash-free Bluetooth headphones & audio**

---

## ✅ What Works

Everything you need for daily use works natively on **macOS 15 Sequoia** and **macOS 26 Tahoe**:

| Feature | Status | Notes |
| :--- | :---: | :--- |
| **Intel UHD 620 Graphics** | ✅ Works | Full Metal acceleration, RPS clock fix (`igfxrpsc=1`, flicker-free fullscreen QuickTime/video), `2048 MB` VRAM, brightness slider & hotkeys |
| **Display Scaling & Sharpness** | ✅ Works | Built-in **[SharpScaler](https://github.com/ConradZn/SharpScaler)** (`SharpScaler.kext` v1.1.0 + `SharpScaler.app` v2.2.0) — Native `HW PIPE 2×` Retina HiDPI (`1280×720` recommended, `1344×756`, `1440×810`) + hardware `PS_1A Edge Enhance` (active on Tahoe, optional toggle on Sequoia) |
| **CPU Power & Max Turbo** | ✅ Works | Custom `CPUFriend` tuned for i3-8145U (`800 MHz` cool idle → `3.9 GHz` Max Turbo, `EPP 0x40`) |
| **Lenovo Thermal & EC Controls** | ✅ Works | Native **[LenSMC](https://github.com/ConradZn/LenSMC)** (`LenSMC.kext` + `LenSMC.app`) — DYTC thermal profiles (`Fn+Q`), Conservation Mode, Rapid Charge, FnLock, localized HUD & sensors |
| **Wi-Fi (Intel AX210)** | ✅ Works | **Sequoia:** `ForbiddenItlwm` (Wi-Fi + native AWDL AirDrop) · **Tahoe:** `AirportItlwm` WCL (`built-in` `en0`) — **no OCLP-Mod required** |
| **Bluetooth (Intel AX210)** | ✅ Works | Properly mapped as Internal (`255`) — `BTLEAdvFixup` on Sequoia / `IntelBTPatcher` on Tahoe |
| **Speakers, Mic & Headphone Jack** | ✅ Works | **Sequoia:** Native `AppleHDA` + `AppleALC` (`layout-id = 15`) · **Tahoe:** `SimpleHDA` + `AppleALC` — **no OCLP-Mod required** |
| **Precision Touchpad** | ✅ Works | Full native macOS multitouch gestures (+ optional **[Aera](https://github.com/ConradZn/Aera)** `0 ms` double-tap drag) |
| **Keyboard & Hotkeys** | ✅ Works | Internal keyboard + brightness keys + Lenovo Fn hotkeys |
| **Sleep & Wake (Overnight S3)** | ✅ Works | Fixed instant wake (`SSDT-GPRW`) & 5-min overnight RTC DarkWake crashes |
| **USB Ports & Webcam** | ✅ Works | Native codeless 9-port `AppleUSBHostMergeProperties` map (`USBMap-Sequoia.kext` / `USBMap-Tahoe.kext`) |
| **Battery Percentage** | ✅ Works | Accurate battery readout & power management |
| **Graphical Boot Menu** | ✅ Works | Clean OpenCanopy GUI (`Flavours-OSX26`) with FAT32 USB Recovery support out of the box |
| **Fingerprint Reader** | ❌ No | Not supported on macOS (hardware limitation) |
| **Built-in SD Card Reader** | ❌ No | BayHubTech reader is not supported on macOS |

---

## 🌟 Why This Build?

- **Zero OCLP Root Patching:** Unlike older guides, this EFI does **not** disable SIP or modify macOS system files. Your system stays clean and sealed (`csr-active-config = 00000000`).
- **Built & Tested on Real Hardware:** Verified end-to-end on a real **Lenovo IdeaPad S540-14IWL (`81ND`, Intel Core i3-8145U, UHD 620, Intel AX210)** with `ocvalidate` (**0 errors**).
- *(Need the older OCLP-Mod fallback? It's still available in [Releases → `v1.0-Reborn`](https://github.com/ConradZn/Lenovo-Ideapad-S540-OpenCore-EFI/releases/tag/v1.0-Reborn).)*

---

## 🚀 Step-by-Step Installation Guide (Beginner Friendly)

### Step 1: Change 3 BIOS Settings
Before booting macOS, turn on your laptop, press **`F2`** (or the Novo pinhole button) to enter BIOS, and set:

| BIOS Setting | Set To | Why? |
| :--- | :--- | :--- |
| **SATA / Storage Controller Mode** | **`AHCI`** | Windows uses RAID/RST — macOS **will not see your SSD** unless this is set to `AHCI`! |
| **Secure Boot** | **`Disabled`** | Required to boot OpenCore |
| **Fast Boot** | **`Disabled`** | Prevents USB/sleep glitches |
| **Intel PTT / SGX** *(if shown)* | **`Disabled`** | Recommended for stability |

Save & Exit (`F10`).

---

### Step 2: Create the macOS Tahoe USB Installer
Because this build includes **native Intel AX210 Wi-Fi (`AirportItlwm`)**, **both Online Recovery and Offline installers work out of the box** (no Ethernet adapter needed):

- **Option A — Online Recovery USB (Recommended, Small Download):**  
  Follow the standard [Dortania OpenCore USB guide](https://dortania.github.io/OpenCore-Install-Guide/installer-guide/) using **`macrecovery.py`** (`com.apple.recovery.boot`) on Windows, Linux, or macOS — Wi-Fi works directly inside macOS Tahoe Recovery so it can download macOS over Wi-Fi.
- **Option B — Full Offline Installer USB:**  
  Flash a full offline macOS Tahoe `.raw` image onto a **16 GB+ USB flash drive** with **[balenaEtcher](https://etcher.balena.io/)** on Windows, or create a full USB installer with `createinstallmedia` on an existing Mac.

Then download the **`EFI`** ZIP from the **[Latest Release](https://github.com/ConradZn/Lenovo-Ideapad-S540-OpenCore-EFI/releases/latest)** and extract it.

---

### Step 3: Copy the EFI & Generate Your Own Serial Numbers
1. Mount the small **EFI** partition on your USB drive:
   - **On Windows:** Use **MiniTool Partition Wizard** to assign a drive letter (e.g., `F:`) to the USB's EFI partition, then open `F:\` using **Explorer++** (*Run as Administrator*).
   - **On macOS:** Mount the USB EFI partition with Disk Utility / OpenCore Configurator / `diskutil mount`.
2. Delete any old `EFI` folder on the USB's EFI partition and copy the new **`EFI`** folder there.
3. **Generate unique Apple serial numbers** *(required so Apple ID / iCloud / iMessage work safely)*:
   - Open `EFI/OC/config.plist` in **[OCAuxiliaryTools (OCAT)](https://github.com/ic005k/OCAuxiliaryTools)** or **ProperTree + GenSMBIOS**.
   - Go to **`PlatformInfo → Generic`**, make sure model is **`MacBookPro16,2`**, and click **Generate** to create your own `SystemSerialNumber`, `MLB`, `SystemUUID`, and `ROM`.
   - Save `config.plist`.

---

### Step 4: Boot & Install macOS Tahoe
1. Plug the USB into your Lenovo S540, turn it on, press **`F12`** for the Boot Menu, and pick your USB drive.
2. When the OpenCore menu appears:
   - Press **`Spacebar`** once, select **Reset NVRAM**, and let it reboot back to the menu.
   - Select **Install macOS Tahoe** and install macOS onto your internal SSD (format the disk as **APFS / GUID Partition Map** in Disk Utility).
3. Your laptop will restart a few times automatically — always let **macOS Installer** continue until you reach the macOS setup screen.
4. Once macOS is installed, copy the exact same **`EFI`** folder from your USB drive onto your **internal SSD's EFI partition** so you can boot without the USB!

---

## 🛠️ Post-Install Steps (Do This Right After First Boot!)

### 1. Sharp Display Scaling & Native `HW PIPE 2×` Retina HiDPI (`SharpScaler`)

Fixes the `Unknown Display` color profile on the internal LG `LP140WFA-SPD1` (`30e4:05ec`) 14" 1080p panel and unlocks native **Apple Retina `2×` HiDPI** (`1280×720`, `1344×756`, `1440×810`) downscaled directly by the **Intel Hardware Pipe Scaler (`PS_1A`) with 0% extra GPU shader downscale**, paired with **`SharpScaler.kext` (`Edge Enhance` `0x81000000`)** already built into this EFI.

> **Recommended for Intel UHD 620:** Pick **`1280×720` (`HW PIPE 2×` — `2560×1440` → `1920×1080`)**. At only `3.69 Mpx` with hardware `PS_1A` downscaling, it gives you crisp 2× Retina text and comfortable UI sizing across macOS while keeping scrolling and full Tahoe Liquid Glass animations smooth (`1344×756` and `1440×810` are also included if you prefer more desktop space).

#### Option A — 1-Click Setup with `SharpScaler.app` *(Recommended)*
1. Download **`SharpScaler-2.2.0-App.zip`** from the [Latest Release](https://github.com/ConradZn/Lenovo-Ideapad-S540-OpenCore-EFI/releases/latest) (or [SharpScaler Releases](https://github.com/ConradZn/SharpScaler/releases/latest)) and move **`SharpScaler.app`** to `/Applications`.
2. Open **`SharpScaler.app`**, click **`Install HiDPI`**, and reboot once.
3. After reboot, click **`1280×720`** (tagged green **`HW PIPE 2×`**) and set the Intel Pipe Scaler filter to **`Edge Enhance`** (`0x81000000`).

#### Option B — Manual Terminal Override & Cache Reset
If you prefer installing the native Apple Retina override manually in Terminal:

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
sudo rm -f /Library/ColorSync/Profiles/Displays/Unknown*
sudo rm -f /Library/ColorSync/Profiles/Displays/Virtual*
rm -f ~/Library/ColorSync/Profiles/Displays/Virtual*
sudo rm -f /Library/Preferences/com.apple.ColorSync.Devices.plist
sudo rm -f /Library/Preferences/com.apple.windowserver.displays.plist
```
Reboot once, then select **`1280×720` (`HW PIPE 2×`)** (recommended for Intel UHD 620) — or `1344×756` / `1440×810` — in `SharpScaler.app` or **System Settings → Displays**. *(Tip: boot-arg `-ssoff` completely disables `SharpScaler.kext` if you ever want to test stock `PS_1A` behavior.)*
---

### 2. Stabilize Overnight S3 Sleep
Run this one-liner in Terminal (enter your Mac password when asked) to turn off macOS hibernation/Power Nap features that break Hackintosh sleep:
```bash
sudo pmset -a hibernatemode 0 womp 0 standby 0 autopoweroff 0 powernap 0 proximitywake 0 tcpkeepalive 0
```
Combined with `SSDT-GPRW.aml` and the `AppleRTC` patch already built into this EFI, your laptop will sleep cleanly all night and wake right up!

---

### 3. Keep Bluetooth Headphones Rock-Solid (Fixes `bluetoothd` Disconnects on 8 GB RAM)
On 8 GB RAM systems running macOS Tahoe with full SIP enabled, macOS can occasionally crash `bluetoothd` when connecting Bluetooth headphones after boot or sleep. This tiny background helper prevents that permanently (uses 0% CPU):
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

---

### ✨ Optional Nice-to-Have Tweaks
- **Install the [SharpScaler](https://github.com/ConradZn/SharpScaler) companion app (`v2.2.0`):** Included in the [Latest Release](https://github.com/ConradZn/Lenovo-Ideapad-S540-OpenCore-EFI/releases/latest) (`SharpScaler-2.2.0-App.zip`) for 1-click native `HW PIPE 2×` HiDPI setup (`1280×720` recommended for UHD 620), live Intel `PS_1A` filter/geometry switching, live `iGPU %` telemetry, and `0%` idle Menu Bar control.
- **Install the [LenSMC](https://github.com/ConradZn/LenSMC) companion app (`v1.0`):** Download `LenSMC-v1.0.dmg` from the [Latest Release](https://github.com/ConradZn/Lenovo-Ideapad-S540-OpenCore-EFI/releases/latest) (or [LenSMC Releases](https://github.com/ConradZn/LenSMC/releases/latest)) and drag `LenSMC.app` into `/Applications` for 1-click DYTC thermal profiles (*Quiet / Balance / Performance* + working hardware `Fn+Q` cycling), Battery Conservation Mode, Rapid Charge, FnLock, localized 6-language HUD, and live sensors. *(If upgrading from older `YogaSMC` / `ReYogaSMC`, remove `/Library/PreferencePanes/YogaSMCPane.prefPane` or the old companion app.)*
- **Optional — Zero-delay double-tap-to-drag on Trackpad:** Pair this EFI with **[Aera](https://github.com/ConradZn/Aera)** for Windows Precision-style `0 ms` double-tap dragging on `VoodooI2CHID`.
- **Show ONLY macOS in the OpenCore boot picker (after installing to your internal SSD):** The public Release ZIP uses `ScanPolicy = 0` and `HideAuxiliary = false` so FAT32 Online Recovery USBs and `Reset NVRAM` appear out of the box. Once macOS is running from your internal SSD, set `Misc → Boot → HideAuxiliary = true` and `Misc → Security → ScanPolicy = 257` (APFS-only) in `config.plist` to show **only macOS** (press **Spacebar** in the boot picker anytime to reveal Recovery / Reset NVRAM).
- **Even smoother animations on Intel UHD 620:** Go to **System Settings → Accessibility → Display** and turn on **Reduce transparency** (cuts Liquid Glass blur overhead).
- **Wait ~15 seconds for Bluetooth after deep sleep:** When waking from deep S3 sleep, Lenovo cuts power to the AX210 card while asleep, so Bluetooth takes ~15 seconds to reload its firmware automatically. That's completely normal!
- **Dual-booting Windows later?** Leave `ScanPolicy = 0` (the default in this Release) or use `1793` (`APFS + HFS+ + ESP`) so Windows Boot Manager shows up alongside macOS.
- **Verify CPUFriend Max-Turbo is active:**
  ```bash
  ioreg -r -c X86PlatformPlugin -d 1 | grep -E "CPUFloor|Frequencies"
  ```
  You should see `"CPUFloor"=800` and `"3900"=0` in the output.

---

## 🔧 Technical Specs & Full EFI Contents

<details>
<summary><b>Click to expand exact hardware, ACPI SSDTs, Drivers & Kexts</b></summary>

### Exact Tested Hardware (`Lenovo IdeaPad S540-14IWL / 81ND`)
| Component | Hardware |
| :--- | :--- |
| **Model / Board** | Lenovo IdeaPad S540-14IWL (`81ND`, `LNVNB161216`, BIOS `AHCN28WW(V2.05)`) |
| **CPU** | Intel Core i3-8145U (Whiskey Lake-U, 2C/4T, `0x806EB`, `800 MHz`–`3.9 GHz`) |
| **iGPU** | Intel UHD Graphics 620 (`8086:3EA0`, 1920×1080 @ 60 Hz, `00009B3E`, `1536 MB`, `-igfxblt igfxrpsc=1`) |
| **Audio** | Intel Cannon Point-LP (`8086:9DC8`) + Synaptics CX8070 (`14F1:1F86`, `layout-id = 15`) |
| **Wi-Fi / BT** | Intel Wi-Fi 6E AX210 (`8086:2725`) + Intel Wireless Bluetooth (`8087:0032` on `HS10`) |
| **USB Controller** | Intel Cannon Point-LP xHCI (`8086:9DED`, native 9-port Tahoe map) |
| **NVMe SSD** | SK Hynix `HFM128GDHTNG-831` (128 GB, AHCI mode) |
| **Trackpad / KB** | I2C HID Precision Touchpad (`MSFT0001` on `I2C0.TPAD`) + Internal PS/2 Keyboard |
| **Camera** | Integrated USB Camera (`13D3:56B2` on `HS06`) |
| **SMBIOS / SIP** | `MacBookPro16,2` / `csr-active-config = 00000000` (Full SIP Enabled) |

### ACPI SSDTs (`EFI/OC/ACPI/`)
- `SSDT-PLUG.aml` — Native XCPM CPU power management (`\_SB.PR00`)
- `SSDT-AWAC.aml` — Disables `AWAC` and enables native `RTC` (`STAS = 1`)
- `SSDT-EC-USBX.aml` — Dummy `EC` + `USBX` USB power properties
- `SSDT-PNLF.aml` — Backlight control (`_UID = 0x13` on `GFX0`)
- `SSDT-XOSI.aml` — Windows 2015 `_OSI` spoof (paired with `_OSI → XOSI` patch)
- `SSDT-SBUS-MCHC.aml` — `MCHC` and `SBUS.BUS0` devices
- `SSDT-GPRW.aml` — Fixes Whiskey Lake `0x6D`/`0x0D` instant wake (paired with `GPRW → XPRW` patch)

### Key Kernel Patches & Quirks
- `Disable RTC wake scheduling` (`com.apple.driver.AppleRTC` → `__ZN8AppleRTC18setupDateTimeAlarmEPK11RTCDateTime`) + `DisableRtcChecksum = true` — stops overnight 5-min `GaugingMitigationActions` RTC DarkWake loops (`0x002A001F`).
- `ScanPolicy = 0` & `HideAuxiliary = false` in the public Release ZIP — ensures FAT32 `macrecovery.py` Recovery USBs and `Reset NVRAM` are immediately visible during installation *(set `HideAuxiliary = true` and `ScanPolicy = 257` on your internal SSD for a macOS-only boot picker)*.
- `AppleXcpmCfgLock = true` in the public Release ZIP for stock-BIOS safety *(can be set to `false` if you have unlocked BIOS and disabled CFG Lock)*.

### UEFI Drivers (`EFI/OC/Drivers/`)
- `OpenRuntime.efi`, `OpenCanopy.efi` (`chris1111\Flavours-OSX26`), `HfsPlus.efi`, `ResetNvramEntry.efi`

### Kexts (`EFI/OC/Kexts/`)
- `Lilu.kext` (`v1.7.3`)
- `VirtualSMC.kext` (`v1.3.9`) + `SMCProcessor.kext`, `SMCBatteryManager.kext`
- [`LenSMC.kext`](https://github.com/ConradZn/LenSMC) (`v1.1.0`) — Lenovo `VPC2004` EC / DYTC thermal profiles (`Fn+Q`), battery conservation, rapid charge, sensors & hotkeys
- `WhateverGreen.kext` (`v1.7.2`)
- [`SharpScaler.kext`](https://github.com/ConradZn/SharpScaler) (`v1.1.0`, `MinKernel = 22.0.0`) — Intel Pipe Scaler control (enabled in Tahoe build with `ssfilter=2`; bundled disabled in Sequoia build)
- **Audio:** `AppleALC.kext` (`v1.9.9`, `layout-id = 15`) on Sequoia *(uses native `AppleHDA`)*; `AppleALC.kext` + `SimpleHDA.kext` (`v1.0.2`, `MinKernel = 25.0.0`) on Tahoe
- **Wi-Fi & Bluetooth:**
  - *Sequoia build:* [`ForbiddenItlwm.kext`](https://github.com/retropineaple/ForbiddenItlwm) (`v0.7.0-beta.3-Sequoia`) + `BTLEAdvFixup.kext` (`v0.9.12-Sequoia`, `-btleadv`) + `IntelBluetoothFirmware.kext` (`v2.5.0`) + `BlueToolFixup.kext` (`v2.7.3`)
  - *Tahoe build:* `AirportItlwm.kext` (`v2.4.0` Tahoe WCL) + `IntelBluetoothFirmware.kext` (`v2.5.0`) + `IntelBTPatcher.kext` (`v2.5.0`) + `BlueToolFixup.kext` (`v2.7.3`)
- `CPUFriend.kext` (`v1.3.0`) + `CPUFriendDataProvider.kext` (`v1.0.2`) — Balanced-Perf Turbo for i3-8145U (`800 MHz` → `3.9 GHz`)
- **USB Map:** `USBMap-Sequoia.kext` (`24.0.0–24.99.99`, Sequoia build) / `USBMap-Tahoe.kext` (`25.0.0+`, Tahoe build) — native codeless `AppleUSBHostMergeProperties` 9-port map (`HS06`/`HS07`/`HS10` = Internal `255`)
- `NVMeFix.kext` (`v1.1.4`), `BrightnessKeys.kext` (`v1.0.4`)
- `VoodooPS2Controller.kext` (`v2.3.8`), `VoodooI2C.kext` (`v2.9.1`) + `VoodooI2CHID.kext`

</details>

---

<p align="center">
  <a href="https://buymeacoffee.com/ieu8wenfjg"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support%20ConradZn-9E3CE8?style=for-the-badge&logo=buy-me-a-coffee&logoColor=white" alt="Buy Me a Coffee" /></a>
</p>
