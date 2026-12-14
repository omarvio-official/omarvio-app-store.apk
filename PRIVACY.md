# OMARVIO App Store — Privacy Policy

**Effective Date:** December 2026
**Official Web Store:** [https://omarvio-app.pages.dev](https://omarvio-app.pages.dev)
**Package ID:** `app.omarvio.appstore`
**Contact:** `omarvio.official@gmail.com`

OMARVIO App Store is engineered around a strict **Zero-Telemetry, Zero-Ad-Tracking, Privacy-First** architecture across Android, Windows, Linux, and Web (PWA).

---

## 1. Information We Do NOT Collect
- **No Advertising IDs or Ad SDKs:** Neither the web storefront nor the Android APK embeds third-party advertising networks, fingerprinting scripts, or cross-app tracking SDKs.
- **No Personal Surveillance:** We do not collect, harvest, sell, rent, or trade your contacts, SMS messages, call logs, precise GPS location, photos, camera feed, microphone audio, or private browsing history.
- **No Mandatory Account Required:** Visitors can browse, search, verify checksums, and download apps freely without creating a personal account.

## 2. Minimal Android Device Permissions
The official OMARVIO Android APK (`app.omarvio.appstore`) requests **only** the minimal permissions strictly required for an app store to function:
- `INTERNET` & `ACCESS_NETWORK_STATE` — fetch live catalog listings and download user-requested packages.
- `REQUEST_INSTALL_PACKAGES` — hand off a downloaded `.apk` to Android's native Package Installer strictly when you tap **Install**.
- `POST_NOTIFICATIONS` *(optional, Android 13+)* — show native download progress and completion notifications.
- **Never Requested:** Contacts, SMS, Call Logs, Location, Camera, Microphone, Storage-wide background scanning, or Accessibility Services.

## 3. On-Device Storage & User Control
- Theme preference (Light/Dark), interface language, search history, bookmarked apps, and downloaded package vault metadata are stored **locally on your device**.
- You can erase your local search history, temporary cache, and saved files anytime from **Settings -> Clear Cache / Local File Manager**.

## 4. Network & Edge Security Processing
- When you browse `omarvio-app.pages.dev` or request a package download, standard transient HTTP connection metadata (such as IP address, country/edge node, and User-Agent) is inspected momentarily at the Cloudflare edge strictly to block automated DDoS floods, exploit scanners, and abuse bots.
- Optional user actions (such as posting an app review or registering a guest profile) store only the non-sensitive fields you explicitly submit.

## 5. Third-Party Upstream Downloads
- Packages indexed in OMARVIO link directly to verified official origins (such as F-Droid, GitHub Releases, Flathub, IzzyOnDroid, or official vendor CDNs). Once you open an external web app or install an upstream third-party package, that individual developer's own privacy policy governs their software.

## 6. Strict Consumer / Admin Isolation
- Store administration tools and developer review portals are strictly disabled inside the public consumer APK and exist solely behind authenticated web security controls.

## 7. Contact for Privacy Inquiries
For any privacy question, data removal request, or verification inquiry, contact **`omarvio.official@gmail.com`**.
