# Privacy Policy for Pixel Compass

**Last Updated:** December 25, 2026

Welcome to Pixel Compass! This Privacy Policy explains how **fertwbr** ("we," "us," or "our") handles information when you use the Pixel Compass application on Android mobile devices (phones, tablets, and foldables) and **Wear OS** smartwatches (collectively, the "Service").

Our commitment is to your privacy. Pixel Compass is **100% ad-free** and designed as a technical utility tool: we process sensor and personal context data locally on your device whenever possible and minimize external data transmission.

This Privacy Policy reflects compliance with Brazilian privacy and digital protection laws, including the **Lei Geral de Proteção de Dados (LGPD)** and **Lei nº 15.211/2025 ("ECA Digital")**, which establishes additional protections for minors in digital environments.

## 1. Information We Process

To provide accurate navigation, weather forecasts, smart alerts, and home screen widgets, the Service processes the following categories of information:

### a) Location Data (Precise)

**Purpose:** Core features rely on your device's precise coordinates (latitude and longitude) to:

- Display your geographical coordinates and reverse-geocoded location name.
- Calculate **True North** (magnetic declination), **Sun/Moon** positions, **Qibla** bearing, and **GPS Waypoint** bearings locally on your device.
- Fetch local weather conditions, forecasts, and topographical elevation data.
- Anchor manual altitude calibrations locally for the **Altitude Auto-Healing** engine.
- Power **Home Screen Widgets**, **Wear OS Tiles/Complications**, and **Smart Weather Alerts** in the background (when enabled).

**Processing & Sharing:**

- **Local Processing:** Magnetic declination (`GeomagneticField`), celestial paths, Qibla, GPS Waypoints, and Altitude Auto-Healing anchors are calculated entirely on your device.
- **External Weather & Elevation APIs:** Your coordinates are transmitted securely via our **Firebase Cloud Functions** proxy to **Google Weather API** and **Google Maps Elevation API**—or to **OpenWeatherMap** as an automatic fallback in regions not covered by Google Weather—strictly to return environmental data to your device.

**Collection Trigger:**

Location is accessed while the app is open in the foreground, or periodically via background workers only when you have active widgets, Wear OS tiles/complications, or Smart Weather Alerts enabled. Elevation API calls are strictly restricted to foreground usage. **We never track, log, or store your location history on external servers.**

### b) Sensor Data (Local Only)

**Types:** Magnetometer (Compass), Accelerometer, Linear Accelerometer, Gravity Sensor, Rotation Vector, and Barometer (Atmospheric Pressure).

**Purpose:** Required to calculate Azimuth, Pitch, Roll, Speed sensor fusion, Level inclination, magnetic interference detection, and barometric altitude.

**Processing:** Processed **100% locally in device memory**. Raw sensor streams are never recorded, stored on external servers, or transmitted to us.

### c) Smart Insights & System Integrations (Local Only)

**Purpose:** To power the **At a Glance** widget and contextual insights, the app may request optional access to system features:

- **Calendar:** Displays your next upcoming event within 24 hours.
- **Notification Listener:** Reads active countdowns for running timers and upcoming alarms from supported clock apps.
- **Bluetooth:** Detects connected peripherals (earbuds, speakers) and displays their battery levels.
- **Battery State:** Displays charging time estimates, low battery warnings, and Battery Saver status.
- **Camera (Flashlight):** Detects whether your flashlight is active (for the At a Glance widget) and pulses the camera LED during the optional **Flip-to-Align** level mode.

**Processing:** All Smart Insights data is processed **strictly locally on your device** and discarded from memory immediately after display. We never store, record, or transmit your calendar events, notifications, or Bluetooth device names to external servers. The Camera permission is used exclusively to control or check the LED flashlight—**no photos or videos are ever captured**.

### d) Backend Infrastructure, Anonymous Authentication & App Integrity

**Purpose:** Internet access is used to proxy API requests securely, verify purchases, fetch dynamic widget wallpaper previews and legal policy metadata, and protect the Service from unauthorized tampering.

**Technologies Used:**

- **Firebase Cloud Functions:** Proxies weather, elevation, purchase verification, and voluntary feedback requests so third-party API keys are protected.
- **Firebase Anonymous Authentication:** Automatically generates a random, anonymous User ID (UID) per installation without requiring an account, name, or email address. This anonymous UID is used strictly to authenticate Cloud Function requests and enforce rate limits.
- **Google Play Integrity API & Firebase App Check:** Verifies that the application is an official, unmodified installation running in a trusted environment.
- **System Clock Check:** When a security or TLS certificate error occurs, the app may check the local Android `AUTO_TIME` system setting solely to display a helpful troubleshooting message if your device date or time is out of sync.

### e) In-App Purchases, Entitlements & Wear OS Sync

**Purpose:** Manages access to **Pixel Compass+** (Monthly Subscription, Lifetime Purchase, or Legacy License) across your phone and paired Wear OS watch.

- **Google Play Billing:** All payment details and transactional in-app messages are processed exclusively by Google Play. We never see or store your credit card or banking information.
- **Server-Side Purchase Verification (Cloud Firestore):** To prevent fraud, purchase tokens are verified against the Google Play Developer API via Firebase Cloud Functions. Minimal non-personal entitlement records (`isPlus`, expiration/validity timestamps) are stored in **Cloud Firestore** linked solely to your anonymous Firebase UID.
- **Offline Token & Wear OS Sync:** Following verification, the backend issues a cryptographically signed (RS256) JSON Web Token (JWT) cached locally in Jetpack DataStore. This token enables offline Plus access and is synchronized to your paired Wear OS watch via the **Google Play Services Wearable Data Layer** (and optionally sent with Wear OS weather/elevation requests so your watch receives Plus-tier API routing).

### f) Optional Feedback, Diagnostic Logs & Attachments

Pixel Compass provides a **voluntary** feedback system inside the app and on our website for bug reports, refund inquiries, and feature suggestions.

When submitting feedback, you may choose to include:

- Your contact email address (used to send an automated confirmation and reply to your ticket)
- Written description and feedback category
- Optional screenshots or file attachments (up to 7 MB total)
- Optional operational debug log (`app_debug_log.txt`, stored locally and strictly capped at 512 KB)
- Optional non-sensitive technical diagnostics (device model, Android version, app version, and locale)

Example diagnostic information:

> Device: Google Pixel  
> Android Version: 16 (API 36)  
> App Version: 2.0.0  
> Locale: en_US

Feedback submissions are routed via Firebase Cloud Functions and dispatched using **Resend** exclusively to deliver your report to our support inbox and send you an automated confirmation email. You can review or remove any attachment or diagnostic data before submitting.

## 2. Permissions

Some permissions are required for core operation, while others are completely optional:

- **Precise Location:** Required for True North, celestial/Qibla/Waypoint bearings, Weather, and Elevation.
- **Background Location (Optional):** Used only if you enable background updates for Home Screen Widgets or Smart Weather Alerts.
- **Internet:** Required for Weather, Elevation, Purchase Verification, App Integrity, and Feedback.
- **Foreground Service:** Keeps live compass/level sensors and active background updates reliable while running.
- **Notifications (Optional):** Displays foreground service status and Smart Weather Alerts.
- **Calendar (Optional):** Displays upcoming events on the At a Glance widget.
- **Notification Access (Optional):** Displays live timer and alarm countdowns on the At a Glance widget.
- **Bluetooth Connect (Optional):** Displays connected peripheral battery status on the At a Glance widget.
- **Camera (Optional):** Used exclusively to read or toggle the LED flashlight (never captures images or video).

## 3. Third-Party Service Providers & Disclosure

We **do not** sell, rent, or trade your personal information, and we do **not** include any advertising SDKs or third-party ad networks.

Specific technical data is shared only with the following infrastructure providers to operate the Service:

- **Google Cloud & Firebase (Functions, Anonymous Auth, Firestore, App Check):** Secure backend proxying, anonymous session authentication, anonymous entitlement storage, and anti-abuse verification.
- **Google Weather API & Google Maps Elevation API:** Receives coordinates solely to return weather and elevation data.
- **OpenWeatherMap:** Receives coordinates solely as an automatic fallback in regions unsupported by Google Weather.
- **Google Play Services (Billing, Play Integrity, Wearable Data Layer):** Processes payments, verifies app integrity, and syncs entitlement tokens between phone and Wear OS.
- **Resend:** Delivers voluntary support/feedback emails and automated ticket replies.
- **Legal Requirements:** We may disclose information if required to comply with applicable law or valid governmental requests.

## 4. Data Security, Retention, and Deletion

**Security:**

All network communications use **HTTPS/TLS encryption**, protected by Firebase App Check and Play Integrity. Sensor data and local Smart Insights are processed in memory and discarded immediately.

**Local Storage & Retention:**

- **Weather & Image Caches:** Weather responses are temporarily cached in dedicated local files (`weather_cache`), and remote preview images are bounded to an 8 MB local disk cache to minimize storage and network usage.
- **Preferences & Tokens:** Settings (themes, units, layouts, True North) and your offline Plus JWT are stored locally via Jetpack DataStore.
- **Local Backup of Plus Configuration (30-Day Window):** When a Plus subscription expires, Pixel Compass may save a local backup of your Plus preferences on your device. Upon reactivating Plus, this backup remains available for restoration for **30 days** before automatically expiring. It is never uploaded to our servers and is permanently removed if you uninstall the app or clear storage.

**Deletion:**

- **On-Device Data:** Uninstalling Pixel Compass or clearing its app storage in Android Settings immediately deletes all local preferences, caches, logs, backups, and resets the device's anonymous Firebase UID.
- **Server-Side Data:** Because Pixel Compass does not use personal user accounts, server-side entitlement flags in Cloud Firestore are tied exclusively to random anonymous UIDs and cannot be linked back to your personal identity. If you have submitted voluntary support emails or feedback and wish to have that correspondence deleted, contact us at **support@fertwbr.com**.
- **Restoring Purchases:** Clearing app data deletes your local offline Plus token. To restore access after reinstalling, tap **Restore Purchases** in Settings (and sync with your phone for Wear OS).

## 5. Navigation & Safety Disclaimer

Pixel Compass relies on consumer-grade sensors found in mobile and wearable devices.

- **Not for Critical Navigation:** Do not rely on this application for aviation, maritime, or safety-critical land navigation.
- **Magnetic Interference:** Always keep your device away from magnets, metal structures, and magnetic cases/straps when taking compass readings.

## 6. Children's Privacy

The Service is not directed to children under the age of **13**. Where accessible to teenage users aged **13–17**, Pixel Compass strictly follows **data minimization and privacy-by-design** principles in compliance with the **LGPD** and **ECA Digital (Lei nº 15.211/2025)**:

- Contains **zero advertisements** and uses no advertising identifiers.
- Performs no behavioral profiling or cross-app tracking.
- Collects no unnecessary personal data beyond what is technically required for core sensor and weather functionality.

If you are a parent or guardian and believe a minor has voluntarily submitted personal information through our support channels, please contact us at **support@fertwbr.com** so we can delete it promptly.

## 7. No Behavioral Tracking, Advertising, or Profiling

Pixel Compass is a **sensor-based technical utility** and does not include:

- Behavioral analytics profiling
- Targeted advertising or ad networks
- Cross-app or cross-service tracking
- Engagement manipulation systems

## 8. Changes to This Privacy Policy

We may update this Privacy Policy from time to time. We will notify you of significant changes by updating the "Last Updated" date at the top of this document and displaying an in-app policy update notice.

## 9. Contact Us

If you have any questions or privacy requests regarding Pixel Compass, please contact us via:

- **Email:** [support@fertwbr.com](mailto:support@fertwbr.com)
- **In-App Feedback:** **Settings > About & Help > Send Feedback**
- **Website:** [https://apps.fertwbr.com](https://apps.fertwbr.com)