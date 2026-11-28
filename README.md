![RestlessOS Moto banner for the Moto G 2025](restlessosbanner.webp)

# RestlessOS 16 on the Moto G 2025

**BLACKARCH OPS — Research & Investigation**

Device-specific installation and recovery notes for the Motorola Moto G 2025 (XT2513-1, `kansas`). The record covers the initial boot loop, the successful Android 16 GSI installation on slot A, local image hashes, and post-boot checks. Voice calls worked with the previous carrier according to the owner. Testing on the new carrier is pending the network unlock.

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
