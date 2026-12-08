# Security Policy

## Supported Versions

Only the latest release on the **Official Releases** (`Stable`) and **Beta Pre-releases** (`Beta`) channels receive security updates.

## Security & Integrity Architecture

- **Release Verification**: All Windows release files include a `SHA256SUMS.txt` manifest (`SHA-256`, FIPS 180-4) and are downloaded strictly over HTTPS.
- **License Cryptography**: Holda Pro and Bridge Add-On keys use asymmetric `ECDSA P-256` with `SHA-256` signatures. Private signing keys are never present in customer builds.
- **Local Secret Protection**: Sensitive local data (stored license keys, activation receipts, and saved clipboard history) is encrypted at rest per Windows user account using Windows DPAPI (`CryptProtectData`).
- **Zero Telemetry**: Holda does not collect analytics, file contents, or hardware fingerprints.

## Reporting a Vulnerability or Pirated Key Leak

If you discover a security issue in Holda, a tampered installer mirror, or a leaked license key, please email **support@hvmps.com** directly rather than posting exploit details publicly.

Please include:
1. A brief description of the issue and steps to reproduce.
2. Your installed Holda version (visible in **Holda Settings -> Updates**).
3. Any relevant diagnostic summary or hash mismatch details.
