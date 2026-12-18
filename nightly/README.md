# Nightly / Dev EFI Builds

Bleeding-edge Dortania nightly/dev EFI builds for **Lenovo IdeaPad S540-14IWL (`81ND`)**, kept intentionally outside stable GitHub Releases.

## Current Nightly (`2026-12-18`)

- **OpenCore:** `1.0.9-dev` (`f2b0aba`, Dortania Release build + full `1.0.9` schema, `ocvalidate 1.0.9`: 0 issues)
- **Latest Nightly Kexts:** `Lilu 1.7.3` (`05001c3`), `VirtualSMC 1.3.9` (`ebea726`), `WhateverGreen 1.7.2` (`17a7874`), `AppleALC 1.9.9` (`ff01db2`), `CPUFriend 1.3.1` (`30c7733`), `RestrictEvents 1.1.7` (`9265e78`), `NVMeFix 1.1.4` (`de71dd7`), `BrcmPatchRAM 2.7.3` (`eea2846`), `VoodooI2C 2.9.1` (`f8371ef`), `VoodooPS2 2.3.8`, `ECEnabler 1.0.6`, `BrightnessKeys 1.0.4`
- **GPU & Boot Tuning:** Apple GuC (`igfxfw = 02000000`) + full RPS scaling (`rps-control = 01000000`) in `DeviceProperties`, `PollAppleHotKeys = True`, `Timeout = 3`, clean `boot-args`, `SharpScaler.kext` in safe read-only mode, sanitized SMBIOS placeholders.

| Build | Target macOS | Download |
| :--- | :--- | :--- |
| **`OpenCore-1.0.9-dev-S540-Sequoia.zip`** *(Recommended)* | macOS 15 Sequoia (`24.x`) | [Download](https://github.com/ConradZn/Lenovo-Ideapad-S540-OpenCore-EFI/raw/main/nightly/OpenCore-1.0.9-dev-S540-Sequoia.zip) |
| **`OpenCore-1.0.9-dev-S540-Tahoe.zip`** | macOS 26 Tahoe (`25.x`) | [Download](https://github.com/ConradZn/Lenovo-Ideapad-S540-OpenCore-EFI/raw/main/nightly/OpenCore-1.0.9-dev-S540-Tahoe.zip) |

> Remember to generate your own `MacBookPro15,2` *(Sequoia)* or `MacBookPro16,2` *(Tahoe)* `SystemSerialNumber`, `MLB`, `SystemUUID`, and `ROM` in `EFI/OC/config.plist` before booting.
