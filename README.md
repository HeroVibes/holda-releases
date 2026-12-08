# HVMPS Holda - Official Releases

**HVMPS Holda** is a lightweight, dark-minimalist quick-access shelf, local encrypted clipboard vault, and creative workflow bridge for Windows 11, built by **HVMPS (HV Media Production Studios)**.

This repository hosts compiled Windows installers, release metadata, and cryptographic `SHA-256` verification manifests for Holda's in-app updater. Source code, private signing keys, and licensing infrastructure are maintained privately.

- **Website**: [hvmps.com](https://hvmps.com)
- **Holda Pro**: [hvmps.store/products/holda-pro](https://hvmps.store/products/holda-pro)
- **DaVinci Resolve Bridge Add-On**: [hvmps.store/products/holda-bridge-bridge](https://hvmps.store/products/holda-bridge-bridge)
- **Support**: [support@hvmps.com](mailto:support@hvmps.com)

---

## Download & Update Channels

1. **Official Releases (`Latest` badge)**
   - Recommended for everyday use. Delivered automatically to users on Holda's **Official Releases** update channel.
   - Download `Holda-win-stable-Setup.exe` from the latest stable release on the **Releases** page.
2. **Beta Pre-releases (`Pre-release` badge)**
   - Early previews for testing upcoming features and fixes. Delivered automatically when **Beta Versions** is selected in **Holda Settings -> Updates**.
   - Download `Holda-win-beta-Setup.exe` from the latest pre-release if installing manually.

Holda checks this repository over HTTPS and applies verified updates in the background via Velopack.

---

## File Integrity & Hash Verification

Every release in this repository includes a **`SHA256SUMS.txt`** manifest generated automatically during the build process.

- **Hash Algorithm**: `SHA-256` (256-bit Secure Hash Algorithm, FIPS 180-4).
- **Cryptographic License Verification**: All Holda Pro and Bridge Add-On keys are signed using `ECDSA P-256` with `SHA-256`.
- **Update Package Verification**: Release packages (`.nupkg`) include cryptographic hashes verified by Velopack prior to installation over TLS/HTTPS.

### How to Verify a Downloaded Installer on Windows

Run the following command in PowerShell in the folder where you downloaded the installer, and confirm the output matches the corresponding hash inside `SHA256SUMS.txt` on the same GitHub Release:

```powershell
Get-FileHash .\Holda-win-stable-Setup.exe -Algorithm SHA256
```

If a downloaded file's hash does not match `SHA256SUMS.txt` on the official `HVMPS` release page, delete the file immediately and contact [support@hvmps.com](mailto:support@hvmps.com).

---

## License

Copyright (c) 2026 HeroVibes Ltd. / HVMPS (HV Media Production Studios). All rights reserved.
See [LICENSE](LICENSE) for full end-user terms.
