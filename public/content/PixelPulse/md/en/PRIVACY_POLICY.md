# Privacy Policy for Pixel Pulse

**Last Updated:** December 25, 2026

Welcome to **Pixel Pulse**! This Privacy Policy explains how **fertwbr** ("we," "us," or "our") handles information when you use the Pixel Pulse application on Android mobile devices (phones, tablets, and foldables) and **Wear OS** smartwatches (collectively, the "Service").

Pixel Pulse is **100% ad-free** and engineered around a strict local-first architecture: all audio analysis, session recordings, and acoustic health metrics stay on your personal devices.

This Privacy Policy reflects compliance with Brazilian privacy and digital protection laws, including the **Lei Geral de Proteção de Dados (LGPD)** and **Lei nº 15.211/2025 ("ECA Digital")**.

## 1. Information We Process

### a) Audio Data (Microphone Access — Local Only)

**Purpose:** Measures ambient sound pressure levels (decibels) and applies frequency weighting (`dBA`, `dBC`, `dBZ`) using on-device Fast Fourier Transform (FFT) processing.

**Processing:** Audio buffers are analyzed **100% locally in real-time memory** and immediately discarded once the decibel level is computed. **Pixel Pulse never records, stores, or transmits raw audio, voices, or conversations.**

**Collection Trigger:** The microphone is accessed only when you actively use the meter, run **Background Recording**, enable **Background Exposure Monitoring** or **Live Sessions**, or trigger a measurement on your paired **Wear OS** watch. A persistent Android notification is always shown whenever background microphone monitoring is active.

### b) Session History, Exposure Data, Routines & Recycle Bin (Local Only)

**Purpose:** Powers interactive session playback, Daily/Weekly/Monthly reports, **WHO / ITU-T H.870** Noise Budget tracking, Sleep Quality, Ear Recovery, Habit Heatmaps, 90-day Long-Term Trends, and Smart Health Alerts.

**Data Stored Locally:**

- Timestamps, durations, and calculated decibel statistics (Min, Avg, Max, Peak, Time-Weighted Averages, and alert history)
- Optional custom daily routines (Sleep and Work/Study schedules)
- Soft-deleted sessions and exposure entries held in the local **Recycle Bin** until restored or automatically purged according to your retention period

**Storage:** Stored strictly in a private local **Room (SQLite)** database on your device. This data is **never** uploaded to fertwbr servers.

### c) Wear OS Device-to-Device Synchronization

When paired with a Wear OS smartwatch, Pixel Pulse synchronizes calculated exposure entries, saved sessions, monitoring configurations, daily routines, off-body/fallback states, and your offline Plus license token directly between your personal devices using the **Android Wearable Data Layer API** (Bluetooth, Wi-Fi, or system-encrypted Wear relay). **Raw audio is never transferred between devices.**

### d) Encrypted Backups (`.ppbk` Manual & Automated)

You can export manual encrypted backups or schedule automated local backups (`.ppbk` files) protected with native C++ AES-256 encryption. These files remain under your exclusive control on your device storage (or your personal Android/Google Drive backup if enabled in your system settings) and are never sent to fertwbr servers.

### e) Backend Infrastructure, Anonymous Authentication & App Integrity

**Purpose:** While all audio and acoustic history stays 100% local, internet access is used strictly to validate Google Play purchases, verify app authenticity, check legal policy updates, load lightweight remote changelog/banner assets, and deliver voluntary user feedback.

**Technologies Used:**

- **Firebase Cloud Functions:** Securely proxies purchase validation and voluntary feedback delivery.
- **Firebase Anonymous Authentication:** Automatically generates a random, anonymous User ID (UID) per installation without requiring an account, name, or email address. Used strictly to authenticate Cloud Function requests and enforce rate limits.
- **Google Play Integrity API & Firebase App Check:** Verifies that Pixel Pulse is an official, unmodified installation running in a trusted environment.
- **System Clock Check:** When a security or TLS certificate error occurs, the app may inspect the local Android `AUTO_TIME` system setting solely to display troubleshooting guidance if your device date or time is out of sync.

### f) In-App Purchases & Offline Entitlements (Pixel Pulse+)

**Purpose:** Manages access to **Pixel Pulse+** (one-time Lifetime purchase) across your phone and paired Wear OS watch.

- **Google Play Billing:** All payment details and transactional in-app messages are handled exclusively by Google Play. We never access or store your credit card or banking information.
- **Server-Side Purchase Verification (Cloud Firestore):** Purchase tokens are verified against the Google Play Developer API via Firebase Cloud Functions. Minimal non-personal entitlement records (`isPlus`, validity timestamps) are stored in **Cloud Firestore** linked solely to your anonymous Firebase UID.
- **Offline Cryptographic Token:** Following verification, the backend issues a cryptographically signed (RS256) JSON Web Token (JWT) cached locally in Jetpack DataStore and synced to Wear OS so Pixel Pulse+ continues working **100% offline** on both phone and watch.

### g) Optional Feedback, Diagnostic Logs & Attachments

Pixel Pulse provides a **voluntary** feedback system inside the app and on our website for bug reports, crashes, refund inquiries, and feature ideas.

When submitting feedback, you may choose to include:

- Your contact email address (used to send an automated confirmation and reply to your ticket)
- Written description and feedback category
- Optional screenshots or file attachments (up to 7 MB total)
- Optional operational debug log (`app_debug_log.txt`, stored locally and strictly capped at 512 KB)
- Optional non-sensitive technical diagnostics (device model, Android version, app version, and locale)

Example diagnostic information:

> Device: Google Pixel  
> Android Version: 16 (API 36)  
> App Version: 1.26.0  
> Locale: en_US

Feedback submissions are routed via Firebase Cloud Functions and dispatched using **Resend** exclusively to deliver your report to our support inbox and send you an automated confirmation email. You can review or remove any attachment or diagnostic data before submitting.

## 2. Permissions

- **Microphone (Required):** Measures ambient sound pressure levels locally (raw audio is never recorded).
- **Internet (Required for Online Verification & Support):** Used for purchase validation, Play Integrity / App Check, policy update checks, and voluntary feedback. Core metering and exposure analysis run completely offline.
- **Foreground Service:** Keeps live recordings, continuous background monitoring, and background backup workers reliable while the screen is off.
- **Notifications (Optional):** Displays foreground recording/monitoring status, high-noise alerts, and auto-expiring Smart Health Alerts.
- **Boot Completed:** Allows Pixel Pulse to reschedule service health checks and prompt you to resume monitoring after a device reboot.

## 3. Third-Party Service Providers & Disclosure

We **do not** sell, rent, or trade your personal information, and we do **not** include any advertising SDKs or behavioral trackers.

Specific technical data is shared only with the following infrastructure providers to operate the Service:

- **Google Cloud & Firebase (Functions, Anonymous Auth, Firestore, App Check):** Secure backend proxying, anonymous session authentication, anonymous entitlement storage, and anti-abuse verification.
- **Google Play Services (Billing, Play Integrity, Wearable Data Layer):** Processes payments, verifies app integrity, and synchronizes data and entitlement tokens between your phone and Wear OS watch.
- **Resend:** Delivers voluntary support/feedback emails and automated ticket replies.
- **Legal Requirements:** We may disclose information if required to comply with applicable law or valid governmental requests.

## 4. Data Security, Retention, and Deletion

**Security:**

All network requests use **HTTPS/TLS encryption**, protected by Firebase App Check and Play Integrity. Raw audio is discarded immediately in memory, and `.ppbk` backup files are protected with native C++ AES-256 encryption.

**Local Storage & Retention:**

- **Sessions & Exposure History:** Retained locally on your device for as long as you choose. Soft-deleted items stay in the Recycle Bin until you restore them or until your chosen auto-delete retention period expires (7, 14, 30, 45 days, or Never).
- **Caches & Logs:** Remote preview images are bounded to an 8 MB local disk cache, and local debug logs are capped at 512 KB.
- **Local Backup of Plus Settings (30-Day Window):** If Pixel Pulse+ access is interrupted, the app may save a local backup of your Plus preferences on your device. Upon regaining Plus access, this backup remains available for restoration for **30 days** before automatically expiring. It is never uploaded to our servers and is deleted if you uninstall the app or clear storage.
- **Android System Backups:** Depending on your device settings, Android's built-in backup service (Google Backup / Drive) may include local app files under your personal Google account. Pixel Pulse does not access or manage your Google account backups.

**Deletion:**

- **In-App Controls:** Delete individual sessions, erase exposure records by date/time range (**Delete by Period**), or empty the **Recycle Bin** anytime.
- **On-Device Data:** Uninstalling Pixel Pulse or clearing app storage in Android Settings immediately deletes all local databases, preferences, caches, logs, and resets your anonymous Firebase UID.
- **Server-Side Data:** Because Pixel Pulse does not use personal user accounts, server-side entitlement flags in Cloud Firestore are tied exclusively to random anonymous UIDs and cannot be linked to your personal identity. To delete voluntary support emails you previously sent, contact **support@fertwbr.com**.
- **Restoring Purchases:** After reinstalling or clearing storage, tap **Restore Purchases** in **Settings > Pixel Pulse+** to re-validate your license with Google Play.

## 5. Medical Disclaimer

Pixel Pulse is **not a medical device**. Acoustic health metrics, WHO / ITU-T H.870 budgets, and smart alerts are informational estimates and must not replace professional hearing protection or medical evaluation.

## 6. Children's Privacy & No Behavioral Tracking

The Service is not directed to children under the age of **13**. Where accessible to teenage users aged **13–17**, Pixel Pulse strictly follows **data minimization and privacy-by-design** principles in compliance with the **LGPD** and **ECA Digital (Lei nº 15.211/2025)**:

- Contains **zero advertisements** and uses no advertising identifiers.
- Performs no behavioral profiling, cross-app tracking, or engagement manipulation.
- Never records audio or requires personal accounts.

If you are a parent or guardian and believe a minor has voluntarily submitted personal information through our support channels, contact us at **support@fertwbr.com** so we can delete it promptly.

## 7. Changes to This Privacy Policy

We may update this Privacy Policy from time to time. Significant changes will be communicated by updating the "Last Updated" date at the top of this document and displaying an in-app policy update notice.

## 8. Contact Us

If you have any questions or privacy requests regarding Pixel Pulse, please contact us via:

- **Email:** [support@fertwbr.com](mailto:support@fertwbr.com)
- **In-App Feedback:** **Settings > About & Help > Send Feedback**
- **Website:** [https://apps.fertwbr.com](https://apps.fertwbr.com)