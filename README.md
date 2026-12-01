# All in One Desktop — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-3-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **All in One Desktop** (Desktop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **ASUS Vivo AIO 22 V222UA** | - | - | macOS | [Download 7z](https://github.com/ocboot/All-in-One-Desktop-Hackintosh-EFI/releases/download/latest/ASUS-Vivo-AIO-22-V222UA-EFI.7z) · [Details](https://ocboot.com/asus-vivo-aio-22-v222ua-efi/) |
| **Lenovo ideacentre AIO 520C-24IWL** | - | - | macOS | [Download 7z](https://github.com/ocboot/All-in-One-Desktop-Hackintosh-EFI/releases/download/latest/Lenovo-ideacentre-AIO-520C-24IWL-EFI.7z) · [Details](https://ocboot.com/lenovo-ideacentre-aio-520c-24iwl-efi/) |
| **Lenovo Yangtian S5250-31** | - | - | macOS | [Download 7z](https://github.com/ocboot/All-in-One-Desktop-Hackintosh-EFI/releases/download/latest/Lenovo-Yangtian-S5250-31-EFI.7z) · [Details](https://ocboot.com/lenovo-yangtian-s5250-31-efi/) |

## Model Notes & BIOS Settings

### ASUS Vivo AIO 22 V222UA

ASUS Vivo AIO 22 V222UA All-in-One + i5-8250U + UHD 620 Hackintosh, verified on Monterey 12.1.

How to disable CFG Lock: press Space at the OpenCore picker, select modGRUBShell, enter setup_var_3 0x563 0x0 and press Enter, then enter reboot to restart (the bootloader is configured for CFG Lock disabled).

If there is no sound, shut down macOS and boot directly back into macOS; built-in speakers work, microphone works, and headphone output may not work.

Bluetooth works (may not pair/connect with all devices). Brightness control does not work.

The 22-inch Vivo AIO V222UA and V241IC-R both use the i5-8250U (Kaby Lake-R) processor and share the same bootloader.

Audio works, internal display works normally, and external display is untested.

Brightness control works.

### Lenovo ideacentre AIO 520C-24IWL

Lenovo ideacentre AIO 520C-24IWL All-in-One + i5-10210U + UHD 630 Hackintosh.

This is an All-in-One PC.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/All-in-One-Desktop-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
