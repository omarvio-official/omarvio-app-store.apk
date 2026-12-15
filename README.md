<p align="center">
  <img src="./assets/omarvio-poster.png" alt="OMARVIO App Store — Official Multi-Platform App Store (OMARVIO GLOBAL LTD.)" width="100%" />
</p>

# OMARVIO App Store — Official Multi-Platform Releases & Manuals

**OMARVIO App Store** by **OMARVIO GLOBAL LTD.** (`app.omarvio.appstore`) is now **officially downloadable as a native app across EVERY major platform** — **Android**, **Windows**, **Linux**, and **Web (PWA)** — delivering a unified `68,000+` app & game catalog synchronized live with **[https://omarvio-app.pages.dev](https://omarvio-app.pages.dev)**.

> **Source Isolation & Privacy Guarantee:** This public release repository hosts **compiled consumer installers** (`.apk`, `.exe`, `.msi`, `.AppImage`, `.deb`), cryptographic verification files (`SHA256SUMS.txt`, `SHA256SUMS.txt.sig`, `OMARVIO-SIGNING-PUBLIC-KEY.pem`), brand media (`assets/omarvio-poster.png`), and public user/legal manuals **only**. Application source code, server backends, developer records, and administrative portals remain `100%` private.

- **Download Latest Unified Release:** [Latest Multi-Platform Release (Android, Windows & Linux)](https://github.com/omarvio-official/omarvio-app-store.apk/releases/latest)
- **Official Web Store & PWA:** [https://omarvio-app.pages.dev](https://omarvio-app.pages.dev)
- **Policy & Legal Index:** [Privacy Policy & Desktop Privacy Shield](./PRIVACY.md) · [Terms & Conditions](./TERMS.md) · [Security & Verification](./SECURITY.md)

---

## Download OMARVIO App Store for Your Platform

| OS Platform | Native Installer Package | Direct Latest Download | Supported Store Formats (`68,000+` Apps) |
| --- | --- | --- | --- |
| **Android (7.0+ / API 24–35)** | `omarvio-app-store.apk` | [Download APK](https://github.com/omarvio-official/omarvio-app-store.apk/releases/latest/download/omarvio-app-store.apk) | `.apk` (`arm64-v8a`, `armeabi-v7a`, `universal`) |
| **Windows (10 / 11 x64 — Setup)** | `omarvio-app-store-windows-x64-setup.exe` | [Download .EXE](https://github.com/omarvio-official/omarvio-app-store.apk/releases/latest/download/omarvio-app-store-windows-x64-setup.exe) | `.exe`, `.msi`, `.msix`, `.zip` |
| **Windows (10 / 11 x64 — Enterprise)** | `omarvio-app-store-windows-x64.msi` | [Download .MSI](https://github.com/omarvio-official/omarvio-app-store.apk/releases/latest/download/omarvio-app-store-windows-x64.msi) | Managed Windows MSI deployment |
| **Linux (x86_64 — Portable)** | `omarvio-app-store-linux-x86_64.AppImage` | [Download .AppImage](https://github.com/omarvio-official/omarvio-app-store.apk/releases/latest/download/omarvio-app-store-linux-x86_64.AppImage) | `.AppImage`, `.deb`, `.rpm`, `.flatpakref` |
| **Linux (Debian / Ubuntu amd64)** | `omarvio-app-store-linux-amd64.deb` | [Download .DEB](https://github.com/omarvio-official/omarvio-app-store.apk/releases/latest/download/omarvio-app-store-linux-amd64.deb) | Native `apt` / `dpkg` package |
| **Web (All Browsers & iOS/macOS)** | Instant Web PWA | [Open Web App](https://omarvio-app.pages.dev) | Zero-install Progressive Web App |

---

## Windows & Linux Desktop Privacy Shield

OMARVIO desktop builds are engineered with a strict **Desktop Privacy Shield** so Windows and Linux users enjoy full web-parity without system telemetry or invasive background permissions:
1. **Strict Origin-Locked Sandbox:** Both Windows (`WebView2`) and Linux (`WebKitGTK`) runtimes restrict in-app web origin strictly to `https://omarvio-app.pages.dev` (`default-src 'self'`).
2. **Zero Background Daemons or Auto-Runners:** Closing the OMARVIO window exits cleanly—no hidden tray trackers, background updaters, Windows Registry monitors, or scheduled telemetry tasks.
3. **Downloads-Only Disk Access:** The desktop shell cannot scan local folders, read documents, inspect browser history, or access clipboards without explicit OS file actions. Disk writes occur solely for packages you explicitly choose to download.
4. **Locked Cryptographic Release Integrity:** Every Windows and Linux release ships with signed `SHA256SUMS.txt.sig` verified against our permanently locked [`OMARVIO-SIGNING-PUBLIC-KEY.pem`](./OMARVIO-SIGNING-PUBLIC-KEY.pem), locked Windows Authenticode certificate, and fixed MSI `UpgradeCode` (`app.omarvio.appstore`).

---

## Permanently Locked Release Signing Across All Platforms

| Platform | Signing & Continuity Lock Mechanism | Public Verification Fingerprint |
| --- | --- | --- |
| **Android (`.apk`)** | Permanent 50-year RSA-4096 PKCS12 Keystore (build aborts if locked secret ever fails) | `CC:1B:E2:D7:4E:C8:20:82:E0:D0:6D:28:EE:47:85:E2:4A:8E:2D:2E:61:F9:17:6B:16:59:A2:9E:69:FB:BA:41` |
| **Windows (`.exe` / `.msi`)** | Permanent 50-year RSA-4096 Authenticode Key + Fixed MSI `UpgradeCode` (`app.omarvio.appstore`) | Signed PE/MSI Authenticode + `SHA256SUMS.txt.sig` |
| **Linux & Unified Checksums** | Permanent RSA-4096 Release Manifest Signing Key | `OMARVIO-SIGNING-PUBLIC-KEY.pem` SHA-256: `d076b6c73b5767cf906e0bcb80633746a83c28043b84c572b85d0439b6a948cd` |

---

## Complete User Manuals (Android, Windows & Linux)

### 1. Android User Manual (`.apk`)
1. Download **`omarvio-app-store.apk`** from the [Latest Release](https://github.com/omarvio-official/omarvio-app-store.apk/releases/latest) or `https://omarvio-app.pages.dev`.
2. Tap the `.apk` file and enable **Settings -> Allow from this source** (*Install unknown apps*) if prompted once.
3. If **Google Play Protect** displays *"Unrecognized app"* or *"Harmful app blocked"* simply because OMARVIO is published directly outside Google Play, tap **More details -> Install anyway**.
4. Because every version is locked to the same RSA-4096 keystore, future updates install directly over the previous version without losing your saved bookmarks or download vault.

### 2. Windows User Manual (`.exe` / `.msi`)
1. Choose **`omarvio-app-store-windows-x64-setup.exe`** (personal NSIS installer) or **`omarvio-app-store-windows-x64.msi`** (enterprise/silent MSI installer).
2. *(Optional Verification)* Download `SHA256SUMS.txt` and verify in PowerShell:
   ```powershell
   Get-FileHash .\omarvio-app-store-windows-x64-setup.exe -Algorithm SHA256
   ```
3. Run the installer. If **Microsoft Defender SmartScreen** warns on first run (common for independent open-distribution installers before SmartScreen reputation matures), click **More info -> Run anyway**.
4. Future `.exe`/`.msi` releases upgrade seamlessly in-place under the locked `app.omarvio.appstore` identifier.

### 3. Linux User Manual (`.AppImage` / `.deb`)
- **Ubuntu / Debian / Linux Mint (`.deb`):**
  ```bash
  sudo apt install ./omarvio-app-store-linux-amd64.deb
  omarvio-app-store
  ```
- **Fedora / Arch / Any Distro (`.AppImage`):**
  ```bash
  chmod +x omarvio-app-store-linux-x86_64.AppImage
  ./omarvio-app-store-linux-x86_64.AppImage
  ```
- **Cryptographic Signature & Checksum Verification:**
  ```bash
  openssl dgst -sha256 -verify OMARVIO-SIGNING-PUBLIC-KEY.pem -signature SHA256SUMS.txt.sig SHA256SUMS.txt
  sha256sum -c SHA256SUMS.txt --ignore-missing
  apksigner verify --print-certs omarvio-app-store.apk
  ```

### 4. Live Store Sync & Smart Update Notifications
- **100% Unified Storefront:** Android, Windows, Linux, and Web PWA load the identical verified catalog, search engine, and privacy controls from `omarvio-app.pages.dev`.
- **Smart Native Back Navigation:** System back actions (Android hardware/gesture back and desktop navigation) step cleanly through search, modals, and app details before confirming app exit.

---

## Legal, Privacy & Contact
- **Privacy Policy & Desktop Shield:** [PRIVACY.md](./PRIVACY.md)
- **Terms & Conditions:** [TERMS.md](./TERMS.md)
- **Security, Verification & DMCA:** [SECURITY.md](./SECURITY.md)
- **Official Company & Support:** **OMARVIO GLOBAL LTD.** · `omarvio.official@gmail.com`
