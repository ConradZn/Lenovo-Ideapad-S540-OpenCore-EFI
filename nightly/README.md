# Nightly / Dev EFI Builds

Bleeding-edge Dortania nightly/dev EFI builds for **Lenovo IdeaPad S540-14IWL (`81ND`)**, kept intentionally outside stable GitHub Releases.

## Current Nightly (`2026-12-15`)

- **OpenCore:** `1.0.9-dev` (`85cfe71`, Dortania Release build + full `1.0.9` schema, `ocvalidate 1.0.9`: 0 errors)
- **Updated Kexts:** `CPUFriend.kext` `1.3.1` (`30c7733`), `RestrictEvents.kext` `1.1.7` (`9265e78`)
- **Defaults:** Clean `boot-args` (removed legacy `-igfxblt` & `igfxrpsc=1`), `SharpScaler.kext` in safe read-only mode (`ssfilter` optional), sanitized SMBIOS placeholders (`W00000000001` / `M0000000000000001` / `112233445566`).

| Build | Target macOS | Download |
| :--- | :--- | :--- |
| **`OpenCore-1.0.9-dev-S540-Sequoia.zip`** *(Recommended)* | macOS 15 Sequoia (`24.x`) | [Download](https://github.com/ConradZn/Lenovo-Ideapad-S540-OpenCore-EFI/raw/main/nightly/OpenCore-1.0.9-dev-S540-Sequoia.zip) |
| **`OpenCore-1.0.9-dev-S540-Tahoe.zip`** | macOS 26 Tahoe (`25.x`) | [Download](https://github.com/ConradZn/Lenovo-Ideapad-S540-OpenCore-EFI/raw/main/nightly/OpenCore-1.0.9-dev-S540-Tahoe.zip) |

> Remember to generate your own `MacBookPro15,2` *(Sequoia)* or `MacBookPro16,2` *(Tahoe)* `SystemSerialNumber`, `MLB`, `SystemUUID`, and `ROM` in `EFI/OC/config.plist` before booting.
