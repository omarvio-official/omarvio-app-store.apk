# OMARVIO App Store — Official Releases & Public Documentation

Official signed Android release and public documentation channel for **OMARVIO App Store** (`app.omarvio.appstore`), synchronized live with **[https://omarvio-app.pages.dev](https://omarvio-app.pages.dev)**.

> **Privacy & Security Notice:** This public repository publishes verified compiled `.apk` releases and public documentation (`README.md`, `PRIVACY.md`, `TERMS.md`, `SECURITY.md`) **only**. Application source code, server infrastructure, developer dossiers, and administrative portals remain strictly private.

- **Latest Signed APK:** [Download Latest Release](https://github.com/omarvio-official/omarvio-app-store.apk/releases/latest)
- **Official Web Store:** [https://omarvio-app.pages.dev](https://omarvio-app.pages.dev)
- **Documentation Index:** [Privacy Policy](./PRIVACY.md) · [Terms & Conditions](./TERMS.md) · [Security Policy](./SECURITY.md)
- **Package ID:** `app.omarvio.appstore`
- **Target Platform:** Android 15 (API 35) · Supports Android 7.0+ (API 24+)
- **Permanent Signing Certificate (SHA-256):** `CC:1B:E2:D7:4E:C8:20:82:E0:D0:6D:28:EE:47:85:E2:4A:8E:2D:2E:61:F9:17:6B:16:59:A2:9E:69:FB:BA:41`

---

## Supported Platforms & Catalog Parity

OMARVIO unifies **68,000+ verified apps & games** across multi-OS delivery formats:

| Platform | Supported Formats | Delivery & Verification |
| --- | --- | --- |
| **Android** | `.apk` (arm64-v8a / armeabi-v7a / universal) | Direct verified F-Droid, GitHub Releases & official upstream APK links with SHA-256 checks |
| **Windows** | `.exe`, `.msi`, `.zip` | Official project installers, Microsoft Store & verified desktop CDNs |
| **Linux** | `.AppImage`, `.deb`, `.rpm`, `.flatpakref` | Official Flathub, GitHub Releases & verified Linux desktop builds |
| **Web (PWA)** | Instant Web / Progressive Web Apps | Zero-install browser-sandboxed web apps with instant launch |

---

## User Installation & Verification Guideline

### 1. Installing on Android Phones
1. Open the [Latest Release](https://github.com/omarvio-official/omarvio-app-store.apk/releases/latest) and download **`omarvio-app-store.apk`**.
2. Tap the downloaded `.apk` file from your browser or Android **Files / Downloads** app.
3. When Android asks for permission, tap **Settings** and enable **Allow from this source** (`Install unknown apps`).
4. **If Google Play Protect shows *"Harmful app blocked"* or *"Unrecognized app"*:**
   - Google Play Protect automatically warns on independently signed direct-download APKs distributed outside the Google Play Store.
   - Tap **More details** -> **Install anyway** to install safely.
   - Verify authenticity anytime using our permanent RSA-4096 SHA-256 fingerprint listed above.

### 2. Verifying APK Checksum & Signature
You can independently confirm that your downloaded `omarvio-app-store.apk` has not been altered:
```bash
# 1. Compare file hash with the SHA-256 printed in the GitHub Release notes
sha256sum omarvio-app-store.apk

# 2. Verify signing certificate matches OMARVIO's permanent RSA-4096 key
apksigner verify --print-certs omarvio-app-store.apk
```
The `Certificate #0 SHA-256 digest` must match `cc1be2d74ec82082e0d06d28ee4785e24a8e2d2e61f9176b1659a29e69fbba41`.

### 3. Live Website Sync & Automatic Update Notifications
- **100% Live Catalog Parity:** Catalog, poster, and security updates deployed to `omarvio-app.pages.dev` sync automatically inside the Android app on startup or pull-to-refresh.
- **Smart APK Update Alerts:** The Android app compares your installed native `versionCode` against the latest GitHub Release. An update prompt appears **strictly only** when a newer APK build exists and disappears immediately after updating.
- **In-Place Upgrades:** All future releases use the exact same permanent RSA-4096 signing key, so updates install cleanly without uninstalling or losing bookmarks/settings.

---

## Legal & Support Links
- **Privacy Policy:** [PRIVACY.md](./PRIVACY.md)
- **Terms & Conditions:** [TERMS.md](./TERMS.md)
- **Security & Vulnerability Disclosure:** [SECURITY.md](./SECURITY.md)
- **Official Support & Privacy Contact:** `omarvio.official@gmail.com`
