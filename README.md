![RestlessOS Moto banner for the Moto G 2025](restlessosbanner.webp)

<h1 align="center">RestlessOS 16 on the Moto G 2025</h1>

<p align="center"><strong>BLACKARCH OPS | Research &amp; Investigation</strong></p>

<p align="center">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-101015?style=for-the-badge&amp;logo=linux&amp;logoColor=E82127">
  <img alt="Android 16" src="https://img.shields.io/badge/Android_16-101015?style=for-the-badge&amp;logo=android&amp;logoColor=E82127">
  <img alt="ADB" src="https://img.shields.io/badge/ADB-101015?style=for-the-badge&amp;logo=android&amp;logoColor=E82127">
  <img alt="Motorola" src="https://img.shields.io/badge/Motorola-101015?style=for-the-badge&amp;logo=motorola&amp;logoColor=E82127">
  <img alt="GSI" src="https://img.shields.io/badge/GSI-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cmVjdCB4PSIzIiB5PSI1IiB3aWR0aD0iMTgiIGhlaWdodD0iMTQiIHJ4PSIzIi8%2BPHBhdGggZD0iTTMgMTNoMThtLTEzIDNoMW0zIDBoMSIvPjwvc3ZnPg%3D%3D">
</p>

Device-specific installation and recovery notes for the Motorola Moto G 2025 (XT2513-1, `kansas`). The record covers the initial boot loop, the successful Android 16 GSI installation on slot A, local image hashes, and post-boot checks. Voice calls worked with the previous carrier according to the owner. Testing on the new carrier is pending the network unlock.

## Device and research profile

| **BLACKARCH OPS / DEVICE RECORD** | **VERIFIED OR DOCUMENTED DETAILS** |
|:---|:---|
| **Device** | Motorola Moto G 2025, XT2513-1 (`kansas`) |
| **Architecture** | ARM64; Android Treble, virtual A/B and dynamic partitions |
| **Recorded system** | RestlessOS / TrebleDroid Android 16, build `2026062300` |
| **Observed configuration** | API 36; vendor API 33; active slot A |
| **Historical result** | Android 16 GSI booted after a failed first attempt |
| **Latest documented check** | November 27, 2026: six read-only ADB properties matched the recorded checkpoint |
| **Open limitations** | Complete stock restore and new-carrier calling remain unverified |

## Research and verification phases

| **PHASE** | **DOCUMENTED ACTIVITY** | **REFERENCE** |
|:---:|:---|:---|
| **01** | Identify the device, partition layout and image hashes | [Installation record](docs/en/restlessos.md#image-identification) |
| **02** | Record the first flash attempt and boot loop | [Installation record](docs/en/restlessos.md#installation-record) |
| **03** | Document the successful device-specific retry | [Installation record](docs/en/restlessos.md#installation-record) |
| **04** | Audit the running Android 16 system | [Read-only checks](docs/en/restlessos.md#read-only-checks-on-an-already-booted-phone) |
| **05** | Compare six properties with the historical checkpoint | [Verifier](scripts/verify-restlessos.sh) |

> **SAFETY / DEVICE-SPECIFIC RECORD:** The documented retry involved destructive partition operations and a data wipe. It is **not** a universal flashing procedure. The table summarizes historical evidence and does not authorize repeating those steps on another device.

- [English installation and recovery record](docs/en/restlessos.md)
- [Registro de instalación y recuperación en español](docs/es/restlessos.md)
- [Read-only ADB verifier](scripts/verify-restlessos.sh)

On November 27, 2026, the owner ran the verifier against the booted Moto G 2025. All six properties matched the historical checkpoint.

From the repository root, with the booted Moto selected in ADB:

```sh
sh scripts/verify-restlessos.sh
```

The script reads six Android properties without root. This repository contains documentation and a verifier. The historical partition operations were specific to the recorded handset, and a complete stock restore remains unverified.

For the native Linux chroot, encrypted SD-card launchers and Termux:X11 desktop, see [BlackArch Android](https://github.com/Sylviomanuel-netizen/BlackArch-Android).


## BLACKARCH OPS portfolio

[Main profile](https://github.com/Sylviomanuel-netizen) · [BlackArch-Android](https://github.com/Sylviomanuel-netizen/BlackArch-Android) · [BlackArch-OPS-Dotfiles](https://github.com/Sylviomanuel-netizen/BlackArch-OPS-Dotfiles) · [GrapheneOS-Installation-Guide](https://github.com/Sylviomanuel-netizen/GrapheneOS-Installation-Guide) · [GrapheneOS-Privacy-Guide](https://github.com/Sylviomanuel-netizen/GrapheneOS-Privacy-Guide.) · [Whonix-Installation-Guide](https://github.com/Sylviomanuel-netizen/Whonix-Installation-Guide) · [BlackArch-Installation-Guide](https://github.com/Sylviomanuel-netizen/BlackArch-Installation-Guide) · [BlackArch-LUKS-Encryption](https://github.com/Sylviomanuel-netizen/BlackArch-LUKS-Encryption)
