# OMARVIO App Store — Multi-Platform Privacy Policy & Desktop Privacy Shield

**Effective Date:** December 2026
**Publisher:** OMARVIO GLOBAL LTD.
**Official Web Store:** [https://omarvio-app.pages.dev](https://omarvio-app.pages.dev)
**Package / App ID:** `app.omarvio.appstore`
**Contact:** `omarvio.official@gmail.com`

OMARVIO App Store is built around a verifiable **Zero-Telemetry, Zero-Ad-Tracking, Privacy-First** guarantee across **Android**, **Windows**, **Linux**, and **Web (PWA)**.

---

## 1. Zero Information Collection Commitment
- **Zero Advertising IDs or Ad SDKs:** No advertising networks, cross-app behavioral trackers, third-party analytics beacons, or device fingerprinting scripts exist in any OMARVIO client or web build.
- **Zero Personal Surveillance:** We never collect, read, harvest, sell, or share Contacts, SMS, Call Logs, precise GPS location, Camera feeds, Microphone audio, or desktop user files.
- **Anonymous Public Access:** Browsing, searching `68,000+` verified apps, inspecting SHA-256 hashes, and downloading installers require no user account.

## 2. Windows & Linux Desktop Privacy Shield (`.exe` / `.msi` / `.AppImage` / `.deb`)
Our Windows (`WebView2`) and Linux (`WebKitGTK`) native desktop clients enforce strict local isolation:
- **Origin-Pinned CSP Sandbox:** Native desktop containers enforce `default-src 'self'` and allow network requests exclusively to `https://omarvio-app.pages.dev`.
- **Zero Background Services:** No background updaters, startup telemetry agents, tray listeners, or scheduled tasks run when the application is closed.
- **Zero Registry & Filesystem Scanning:** The app never enumerates installed programs, browser profiles, Windows Registry hives, or personal user directories (`Documents`, `Pictures`, `Desktop`). File writes are restricted to installers you explicitly download to your Downloads folder.
- **Disabled DevTools & Admin Gateways in Production:** Store administration panels and private infrastructure routes remain strictly blocked inside consumer desktop binaries.

## 3. Minimal Android Permissions (`.apk`)
- Uses solely **`INTERNET`**, **`ACCESS_NETWORK_STATE`**, user-initiated **`REQUEST_INSTALL_PACKAGES`**, and optional **`POST_NOTIFICATIONS`** for download progress.
- Never requests Contacts, SMS, Phone/Call Logs, Precise Location, Camera, Microphone, Bluetooth scanning, or Accessibility Services.

## 4. On-Device Data Storage & Instant Erasure
- Language, Light/Dark theme, saved bookmarks, search history, and local download vault records are stored strictly on your device (`localStorage` / sandboxed app storage).
- Users can permanently wipe local history, cache, and downloaded installers anytime from **Settings -> Clear Cache / Local File Manager**.

## 5. Edge Abuse & DDoS Protection
- Requests routed through `omarvio-app.pages.dev` undergo transient Cloudflare edge rate-limiting and automated bot-shield checks strictly to block DDoS attacks, credential brute-forcing, and automated scrapers.

## 6. Third-Party Upstream Packages
- Indexed third-party packages link directly to verified upstream origins (F-Droid, GitHub Releases, Flathub, official vendor CDNs). Once installed, third-party apps are governed by their respective upstream developers' privacy policies.

## 7. Contact & Data Requests
For privacy questions, compliance inquiries, or data removal requests, email **`omarvio.official@gmail.com`**.
