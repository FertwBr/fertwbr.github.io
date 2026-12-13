# Privacy Policy for Pixel Measure

**Last Updated:** December 25, 2026

At **fertwbr**, we believe that what you measure in your personal space belongs only to you. This Privacy Policy explains how **fertwbr** ("we," "us," or "our") handles information when you use the **Pixel Measure** mobile application (the "Service").

Pixel Measure is **100% ad-free** and built on a strict privacy-first, on-device architecture. This Privacy Policy reflects compliance with Brazilian privacy and digital protection laws, including the **Lei Geral de Proteção de Dados (LGPD)** and **Lei nº 15.211/2025 ("ECA Digital")**.

## 1. Core Privacy Principle: On-Device AR Processing

Pixel Measure requires access to your device's camera to power Augmented Reality (AR) spatial measurements. **Your camera feed, surface point clouds, and 3D measurement coordinates never leave your device.**

- **No Video or Photo Recording:** Camera frames are processed locally in real-time memory by **Google ARCore** to detect planes, feature points, and anchors, and are discarded immediately. Cloud Anchors are not used.
- **No Location Tracking:** Pixel Measure does **not** request GPS or Wi-Fi location permissions. Regional measurement units (Metric vs. Imperial and decimal separators) are inferred strictly locally from your device's standard locale/network country code.

## 2. Information We Process

### a) Camera & Motion Sensor Data (Local Only)

**Purpose:** Enables ARCore plane detection, surface dot-cloud visualization, magnetic point snapping, orthogonal angle locking, and 3D volume extrusion.

**Processing:** Processed **100% locally on your device**. Never recorded, uploaded, or transmitted to external servers.

### b) Backend Infrastructure, Anonymous Authentication & App Integrity

**Purpose:** Internet access is used solely to validate In-App Purchases, verify app authenticity, fetch legal policy metadata, and deliver voluntary user feedback.

**Technologies Used:**

- **Firebase Cloud Functions:** Securely proxies purchase validation and voluntary feedback requests.
- **Firebase Anonymous Authentication:** Automatically generates a random, anonymous User ID (UID) per installation without requiring an account, name, or email address. Used strictly to authenticate Cloud Function requests and enforce rate limits.
- **Google Play Integrity API & Firebase App Check:** Verifies that Pixel Measure is an official, unmodified installation running in a trusted environment.
- **System Clock Check:** When a security or TLS certificate error occurs, the app may check the local Android `AUTO_TIME` system setting solely to display troubleshooting guidance if your device date or time is out of sync.

### c) In-App Purchases & Offline Entitlements (Pixel Measure+)

**Purpose:** Manages access to **Pixel Measure+** (Lifetime Purchase and/or Subscription).

- **Google Play Billing:** All payment details and transactional in-app messages are processed exclusively by Google Play. We never see or store your credit card or banking details.
- **Server-Side Purchase Verification (Cloud Firestore):** Purchase tokens are verified against the Google Play Developer API via Firebase Cloud Functions. Minimal non-personal entitlement records (`isPlus`, expiration/validity timestamps) are stored in **Cloud Firestore** linked solely to your anonymous Firebase UID.
- **Offline Cryptographic Token:** Following verification, the backend issues a cryptographically signed (RS256) JSON Web Token (JWT) cached locally in Jetpack DataStore so Pixel Measure+ continues working **100% offline**.

### d) Optional Feedback, Diagnostic Logs & Attachments

Pixel Measure provides a **voluntary** in-app and website feedback system for bug reports, refund inquiries, and feature suggestions.

When submitting feedback, you may choose to include:

- Your contact email address (used to send an automated confirmation and reply to your ticket)
- Written description and feedback category
- Optional screenshots or file attachments
- Optional operational debug log (`app_debug_log.txt`, stored locally on-device with strict size limits)
- Optional non-sensitive technical diagnostics (device model, Android version, app version, and locale)

Example diagnostic information:

> Device: Google Pixel  
> Android Version: 16 (API 36)  
> App Version: 1.0.0  
> Locale: en_US

Feedback submissions are routed via Firebase Cloud Functions and dispatched using **Resend** exclusively to deliver your report to our support inbox and send you an automated confirmation email. You can review or remove any attachment or diagnostic data before submitting.

## 3. Permissions We Request

- **Camera (Required):** Strictly required to enable Google ARCore for real-time spatial surface tracking and measurement placement. Never used to capture or upload photos or videos.
- **Internet (Required for Online Verification & Support):** Used for purchase verification, Play Integrity / App Check, policy update checks, and voluntary feedback submissions. Core AR measurement works completely offline.

## 4. Third-Party Service Providers & Disclosure

We **do not** sell, rent, or trade your personal information, and we do **not** include any advertising SDKs or third-party ad networks.

Specific technical data is shared only with the following infrastructure providers to operate the Service:

- **Google ARCore (Google Play Services for AR):** Performs local on-device spatial tracking. See the [Google Privacy Policy](https://policies.google.com/privacy) for details.
- **Google Cloud & Firebase (Functions, Anonymous Auth, Firestore, App Check):** Secure backend proxying, anonymous session authentication, anonymous entitlement storage, and anti-abuse verification.
- **Google Play Services (Billing & Play Integrity):** Processes payments, delivers transactional messages, and verifies app integrity.
- **Resend:** Delivers voluntary support/feedback emails and automated ticket replies.
- **Legal Requirements:** We may disclose information if required to comply with applicable law or valid governmental requests.

## 5. Data Security, Retention, and Deletion

**Security:**

All network communications use **HTTPS/TLS encryption**, protected by Firebase App Check and Play Integrity. AR camera frames and spatial coordinates remain exclusively in local device memory.

**Local Storage & Retention:**

- **Preferences & Tokens:** App settings (theme, units, haptic intensity, AR preferences) and your offline Plus JWT are stored locally via Jetpack DataStore.
- **Local Image Cache:** Remote preview images (such as release notes graphics) are bounded to an 8 MB local disk cache.
- **Local Backup of Plus Configuration (30-Day Window):** When a Plus entitlement expires, Pixel Measure may save a local backup of your Plus preferences on your device. Upon reactivating Plus, this backup remains available for restoration for **30 days** before automatically expiring. It is never uploaded to our servers and is permanently removed if you uninstall the app or clear storage.

**Deletion:**

- **On-Device Data:** Uninstalling Pixel Measure or clearing its app storage in Android Settings immediately deletes all local preferences, caches, logs, backups, and resets the device's anonymous Firebase UID.
- **Server-Side Data:** Because Pixel Measure does not use personal user accounts, server-side entitlement flags in Cloud Firestore are tied exclusively to random anonymous UIDs and cannot be linked back to your personal identity. If you have submitted voluntary support emails or feedback and wish to have that correspondence deleted, contact us at **support@fertwbr.com**.
- **Restoring Purchases:** Clearing app data deletes your local offline Plus token. To restore access after reinstalling, tap **Restore Purchases** in Settings to re-validate your license with Google Play.

## 6. Children's Privacy & No Behavioral Tracking

The Service is not directed to children under the age of **13**. Where accessible to teenage users aged **13–17**, Pixel Measure strictly follows **data minimization and privacy-by-design** principles in compliance with the **LGPD** and **ECA Digital (Lei nº 15.211/2025)**:

- Contains **zero advertisements** and uses no advertising identifiers.
- Performs no behavioral profiling, cross-app tracking, or engagement manipulation.
- Collects no location data, camera recordings, or personal accounts.

If you are a parent or guardian and believe a minor has voluntarily submitted personal information through our support channels, please contact us at **support@fertwbr.com** so we can delete it promptly.

## 7. Changes to This Privacy Policy

We may update this Privacy Policy from time to time. We will notify you of significant changes by updating the "Last Updated" date at the top of this document and displaying an in-app policy update notice.

## 8. Contact Us

If you have any questions or privacy requests regarding Pixel Measure, please contact us via:

- **Email:** [support@fertwbr.com](mailto:support@fertwbr.com)
- **In-App Feedback:** **Settings > About & Help > Send Feedback**
- **Website:** [https://apps.fertwbr.com](https://apps.fertwbr.com)