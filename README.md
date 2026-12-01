# Lenovo YOGA AMD — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-AMD-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-2-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Lenovo YOGA AMD** (Laptop, AMD).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Lenovo Yoga 14s 2021 ACH ARH Ryzen** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-YOGA-AMD-Hackintosh-EFI/releases/download/latest/Lenovo-Yoga-14s-2021-ACH-ARH-Ryzen-EFI.7z) · [Details](https://ocboot.com/lenovo-yoga-14s-2021-ach-arh-efi/) |
| **Lenovo Yoga 16s ACH 2022 P** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-YOGA-AMD-Hackintosh-EFI/releases/download/latest/Lenovo-Yoga-16s-ACH-2022-P-EFI.7z) · [Details](https://ocboot.com/lenovo-yoga-16s-ach-2022-p-efi/) |

## Model Notes & BIOS Settings

### Lenovo Yoga 14s 2021 ACH ARH Ryzen

In theory, Yoga 14s models with an 8-core CPU (such as the 5800HS) can all use this EFI.

The trackpad currently works.

Previously, the USB controller had to be disabled, which is no longer necessary.

Overall post-install compatibility is quite good.

Disable Secure Boot in the BIOS.

This EFI also supports macOS Sonoma and Sequoia.

### Lenovo Yoga 16s ACH 2022 P

If you are using an OOB Broadcom Wi-Fi card on macOS 14.6, be sure to run OpenCore Legacy Patcher (OCLP); otherwise, Wi-Fi will not work. macOS Ventura 13 is recommended.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Lenovo-YOGA-AMD-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
