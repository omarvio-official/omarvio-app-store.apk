# OMARVIO App Store — Cryptographic Signing & Security Verification Policy

## Locked Permanent Cross-Platform Release Signing
OMARVIO GLOBAL LTD. locks cryptographic release keys across **every version increment and all native platforms** to guarantee authentic in-place upgrades and tamper resistance:
- **Android (`.apk`, Package ID `app.omarvio.appstore`):** Signed strictly with our permanent 50-year RSA-4096 certificate (**SHA-256:** `CC:1B:E2:D7:4E:C8:20:82:E0:D0:6D:28:EE:47:85:E2:4A:8E:2D:2E:61:F9:17:6B:16:59:A2:9E:69:FB:BA:41`). Release pipelines abort automatically if the locked keystore cannot be decrypted—keys are never rotated silently.
- **Windows (`.exe` / `.msi`):** Signed with OMARVIO GLOBAL LTD.'s locked Authenticode certificate and bound to fixed MSI `UpgradeCode` (`app.omarvio.appstore`).
- **Windows & Linux Cryptographic Release Manifest:** Every release ships with `SHA256SUMS.txt` signed by our permanent locked RSA-4096 manifest key into `SHA256SUMS.txt.sig`, verified against `OMARVIO-SIGNING-PUBLIC-KEY.pem` (**SHA-256:** `d076b6c73b5767cf906e0bcb80633746a83c28043b84c572b85d0439b6a948cd`).

## How to Verify Downloaded Releases
```bash
# 1. Verify signed checksum manifest (Linux / macOS / Git Bash)
openssl dgst -sha256 -verify OMARVIO-SIGNING-PUBLIC-KEY.pem -signature SHA256SUMS.txt.sig SHA256SUMS.txt

# 2. Verify Windows / Linux / Android file SHA-256 digests
sha256sum -c SHA256SUMS.txt --ignore-missing

# 3. Verify Android APK locked signing certificate
apksigner verify --print-certs omarvio-app-store.apk
```
Reject any binary claiming to be OMARVIO whose hash, signature, or Android fingerprint mismatches official release assets.

## Platform Sandbox & Source Isolation
1. **Desktop Sandbox (Windows & Linux):** WebView2/WebKitGTK containers isolate storage, pin origins strictly to `https://omarvio-app.pages.dev`, validate external downloads/links as HTTPS-only, and disable administrative modules.
2. **Verified Upstream Catalog:** Store packages resolve solely from vetted HTTPS origins (F-Droid, GitHub Releases, Flathub, IzzyOnDroid, official vendor CDNs).
3. **Zero Source/Secret Exposure:** Public release repositories contain zero application source code, zero API credentials, and zero user/developer records.

## Security Disclosure
Report suspected package tampering, broken upstream verification, or security vulnerabilities privately to **`omarvio.official@gmail.com`**.
