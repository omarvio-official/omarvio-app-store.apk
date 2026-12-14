# OMARVIO App Store — Security & Integrity Verification Policy

## Official Signing Certificate
Every official build of `omarvio-app-store.apk` (`app.omarvio.appstore`) is signed with our permanent 50-year RSA-4096 certificate:
- **SHA-256 Fingerprint:** `CC:1B:E2:D7:4E:C8:20:82:E0:D0:6D:28:EE:47:85:E2:4A:8E:2D:2E:61:F9:17:6B:16:59:A2:9E:69:FB:BA:41`
- Always reject any third-party APK claiming to be OMARVIO if its signing certificate fingerprint differs from the hash above.

## Supply-Chain Safeguards
1. **Verified Upstream Origins:** Packages resolve strictly from vetted HTTPS domains (GitHub Releases, F-Droid, IzzyOnDroid, Flathub, and official vendor release servers).
2. **Checksum & Signature Auditing:** Available SHA-256 digests and Android APK permission manifests are audited and surfaced transparently on every app detail page.
3. **Hardened Edge & Transport Security:** All live store endpoints enforce TLS 1.3 / HTTPS, strict Content-Security-Policy (CSP), HSTS, and automated malware URL screening.
4. **Architecture Isolation:** Public documentation repositories contain zero backend source code, zero API credentials, and zero user/developer records.

## Reporting a Vulnerability
If you discover a security issue, tampered upstream link, or suspicious package listing, please report it privately to **`omarvio.official@gmail.com`** with reproduction details.
