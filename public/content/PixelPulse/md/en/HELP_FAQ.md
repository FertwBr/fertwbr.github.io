# Pixel Pulse — Help & Frequently Asked Questions {: data-toc-key="top" }

Welcome to the official **Pixel Pulse** Help & FAQ guide! Whether you are measuring real-time decibels, tracking 24-hour acoustic exposure, or monitoring your hearing budget across your Android phone and **Wear OS** smartwatch, this guide covers every feature, backup format, and troubleshooting step.

## Getting Started {: data-toc-key="getting-started" }

### 1. Understanding the Main Meter Screen {: data-toc-key="main-screen" }

- **Expressive Decibel Gauge:** Powered by **Acoustic Engine v2.1** (`AudioRecord` + custom FFT with Hann window compensation), the gauge dynamically shifts color and typography weight across 7 intensity zones (**Faint**, **Quiet**, **Normal**, **Loud**, **Very Loud**, **Harmful**, **Painful**).
- **Live Session Stats:** Displays real-time **MIN**, **AVG**, and **MAX** decibel readouts alongside a live scrolling waveform and elapsed timer.
- **Recording State Controls:** Uses a clean state machine (**Start**, **Pause / Resume**, **Stop**, **Restart**) that immediately releases the microphone whenever paused to save battery.
- **True Background Recording:** Enable **Background Recording** under **Settings > Meter** (or **Notifications**) to keep recording even when you minimize the app. A live, dB-colored foreground notification lets you **Save** or **Stop** right from your notification tray (with native expanded layouts on Samsung devices). You can also enable **Auto-Start Recording** to begin measuring the instant the app opens.
- **Customizable Action Bar & Visualizers:** Free users can switch between **Legacy** and **Fluid Wave** backgrounds, while **Pixel Pulse+** unlocks **Dynamic Wave** physics, **9+ color themes**, **Pure Black AMOLED**, and the drag-and-drop **Meter Toolbar Editor**.

### 2. How does Microphone Calibration work? {: data-toc-key="calibration" }

Every smartphone and smartwatch microphone has slight hardware sensitivity and automatic gain differences. The free **Calibration** tool lets you align Pixel Pulse with a reference sound level meter:

- **Wide ±50 dB Range:** Adjust the offset smoothly with the slider or fine-tune in exact **1.0 dB** steps using the **`-`** and **`+`** buttons.
- **Extreme Offset Guard:** If you apply an offset of **±25 dB or more**, Pixel Pulse displays an adaptive warning banner reminding you that extreme offsets can clip or distort maximum readings.
- **Engine v2.1 Note:** If you calibrated Pixel Pulse prior to version **1.25.0**, a quick recalibration is recommended due to the upgraded Acoustic Engine v2.1 physics baseline.

## Session History, Exports & Recycle Bin {: data-toc-key="session-history" }

### 1. How do I save, filter, and replay sessions? {: data-toc-key="manage-sessions" }

- **Saving & Playback:** Pause or stop a recording and tap **Save** (or tap **Save** directly from the background recording notification). Open any session to inspect its interactive waveform—engineered with peak-preserving downsampling for smooth 60fps scrolling even on multi-hour recordings—and replay it with **Auto Speed** (automatically scales playback to ~15 seconds) or manual speeds.
- **Search, Multi-Filters & Metadata:** Search recordings by name, sort by date or title, and combine filters (**Phone Source**, **Watch Source**, **Live Monitoring**, **Favorites**) in the filter sheet. Tap **Metadata** on any session to inspect the recording device, calibration offset, frequency weighting, and update speed used.
- **Bulk Selection:** Long-press any session to multi-select, favorite, or delete recordings (with **Select All** spanning your entire filtered database).

### 2. How do I export my data? {: data-toc-key="exporting" }

Open any saved session and tap **Export**:

- **Copy as Plain Text (Free):** Copies a clean text summary with duration and Min/Avg/Max statistics to your clipboard.
- **Shareable Image Exports `[Plus+]`:** Generate high-resolution visual summaries (**Image with Stats** or **Chart Only**) with an instant preview dialog to save to your gallery or share directly.
- **Export as CSV `[Plus+]`:** Exports the complete, timestamped decibel history to a `.csv` spreadsheet for Excel, Google Sheets, or academic/engineering analysis.

### 3. Recycle Bin & Delete by Period {: data-toc-key="recycle-bin" }

Pixel Pulse uses **soft deletion** across both Phone and Wear OS so accidental deletions can always be recovered:

- **Recycle Bin:** Deleted sessions and exposure records move to **Settings > Data Management > Recycle Bin** (separated into **Sessions** and **Exposure** tabs with SQL-backed infinite scroll). Restore items individually or in bulk, or permanently erase them anytime.
- **Auto-Delete Retention:** Configure automatic trash cleanup (**7, 14, 30, 45 days**, or **Never**) under Recycle Bin settings—synced automatically between Phone and Watch.
- **Delete by Period:** Surgically soft-delete exposure records for a **Single Day** (including specific hour ranges) or a custom **Date Range**. Pixel Pulse previews the estimated record count and storage impact before requiring a **slide-to-confirm** safeguard.

## Wear OS Companion {: data-toc-key="wear-os" }

The **Pixel Pulse** Wear OS app is a standalone smartwatch experience that works independently on your wrist and syncs seamlessly with your phone.

### 1. Standalone Recording & Meter {: data-toc-key="wear-recording" }

Record manual sessions or run 24-hour background monitoring directly on your watch even when your phone is out of range. Choose between **Legacy**, **Fluid Wave**, and **Dynamic Wave** `[Plus+]` circular OLED backgrounds.

### 2. Gapless V2 Synchronization {: data-toc-key="wear-sync" }

When your watch reconnects to your phone, Pixel Pulse runs a **V2 Inventory Handshake** over the **Android Wearable Data Layer (`ChannelClient`)** to compare database timestamps and stream only missing sessions or exposure deltas—eliminating duplicates and keeping both devices aligned. You can also trigger a full **Resync All Data** from Settings anytime.

### 3. Navigation Basics {: data-toc-key="wear-nav" }

Swipe horizontally across the watch app to move between **Main Meter**, **Session History**, **Exposure Dashboard** `[Plus+]`, and **Settings**. Swipe up from the meter to view the **Info Screen** (quick status chips, calibration offset, and smart toggles).

### 4. Using the Main Meter on Wear OS {: data-toc-key="wear-meter" }

- **Morphing Controls:** Tap **Start**, **Pause / Resume**, or **Stop** with expressive morphing buttons and an animated paused timer indicator.
- **Immersive Mode:** While recording, tap the center display to hide controls and enlarge the live decibel readout and Min/Avg/Max stats.

### 5. Exposure Analytics, Tiles, Complications & Wear OS 7+ Glance Widgets {: data-toc-key="wear-history" }

- **On-Wrist Exposure & History:** Browse saved sessions (with on-watch playback, rename, favorite, delete, and manual sync), inspect full **Acoustic Health Detail Screens** (Sleep Quality, Acoustic Fatigue, Habit Patterns, 90-Day Trends), and manage the **On-Wrist Recycle Bin** and **Delete by Period** directly from your watch.
- **Wear OS 7+ Glance Widgets:** On Wear OS 7+, pin modern Material 3 Glance Widgets for **Current dB**, **Last 24h**, and **Weekly Noise Budget**.
- **Tiles & Live Complications:** Add **Current dB** (with an instant **Quick Check** trigger), **Last 24h**, and **Noise Budget** Tiles, plus **dB Level** and **Noise Budget** watch face Complications.
- **Off-Body Intelligence & Emergency Mic Takeover:** Uses the watch's low-latency off-body sensor to enter **Standby Mode** automatically when you take your watch off, and can seamlessly take over continuous monitoring if your phone's microphone is blocked by a call.

### 6. Pixel Pulse+ & Settings on Wear OS {: data-toc-key="wear-settings" }

Your one-time **Pixel Pulse+** purchase on your phone automatically unlocks Wear OS at no extra cost via a cryptographically signed offline JWT. Open **Settings > User Experience** on your watch to flip the **3D License Card**, manually trigger a Plus sync, or restore a 30-day local Plus settings backup directly on your wrist.

## Pixel Pulse+: Acoustic Health, Monitoring & Alerts {: data-toc-key="plus-features" }

The **Exposure** tab transforms Pixel Pulse into a proactive, **WHO** and **ITU-T H.870** aligned hearing health coach across Phone and Wear OS.

### 1. Acoustic Health Engine & Exposure Analysis {: data-toc-key="exposure-analysis" }

All averages use true **logarithmic acoustic averaging** and **Time-Weighted Averages (TWA)** weighted by your monitoring interval, requiring a minimum **70% daily data confidence** before issuing recovery or fatigue alerts so paused periods never create false alarms.

- **Weekly Noise Budget (WHO & ITU-T H.870):** Tracks your cumulative weekly sound dose against the **ITU-T H.870** safe listening standard (80 dB for 40 hours/week) with a 48-hour dose depletion analyzer and 4-week budget history chart.
- **Interactive Detail Screens (90-Day History):** Tap any dashboard card to open full touch-scrubbable charts with haptic ticks:
    - **Daily, Weekly & Monthly Analysis:** Hourly 24h timeline, 7-day averages, **Weekly Peaks**, and 4-week progress.
    - **Sleep Quality:** Evaluates bedroom noise against the **30 dB WHO target**, tracking average levels, peaks, and sudden **Noise Interruptions**.
    - **Ear Recovery (Acoustic Fatigue):** Tracks your **"Ear Battery"** and quiet recovery hours over a 7-day Bézier chart.
    - **Habit Patterns:** Visualizes a touch-selectable **Daily Heatmap** (Morning, Afternoon, Night), **Weekday vs. Weekend** split, and a 0–100 **Consistency Score**.
    - **Noise Distribution & 90-Day Trend Calendar:** Donut breakdown of time spent in each noise zone plus a 90-day interactive calendar grid.
- **Personalized Daily Routines:** Configure your exact **Sleep Window**, **Work/Study Window**, and **Work Days** (synced between Phone and Watch) to unlock **Workplace Stress** and **Pre-Sleep Noise** insights.

### 2. Monitoring Modes, Intervals & Live Sessions {: data-toc-key="monitoring-modes" }

- **Multi-Device Monitoring Modes:** Choose **Automatic** (smartly delegates monitoring between Phone and Watch using off-body detection and a 5-minute stale-data fallback), **Phone Only**, **Watch Only**, or **Both**.
- **Custom Monitoring Intervals (5–60 min):** Tune how frequently background monitoring samples your environment (default 15 minutes) to balance precision and battery life.
- **Live Sessions:** Continuously monitor specific events (concerts, flights, work shifts) with selectable update rates (**Real-time 1s**, **Responsive 15s**, or **Balanced 1 min**), dynamic dB-colored live notifications (with Samsung **Now Bar** support), and a post-session summary chart.

### 3. Proactive Noise Alerts & Auto-Expiring Smart Health Alerts {: data-toc-key="noise-alerts" }

- **Proactive Noise Alerts:** Set a custom **Noise Limit** (dB) and **Alert Duration** (dynamically bounded to your monitoring interval to prevent impossible configurations). All triggered alerts are logged with full context.
- **Smart Health Alerts (Routine-Based):** Background workers (`RoutineInsightWorker`) evaluate your daily routines and dispatch contextual warnings with strict per-category cooldowns and deep links directly to the matching detail chart.
- **Auto-Expiring Notifications:** To keep your notification shade clutter-free, alerts automatically dismiss themselves once they are no longer timely—after **1 hour** for environmental exposure alerts, **2 hours** for danger alerts, **8 hours** for daily routine insights, and **16 hours** for long-term trend summaries.

### 4. Advanced `[Plus+]` Controls & 30-Day Local Plus Settings Backup {: data-toc-key="advanced-settings" }

- **Frequency Weighting (`dBC` / `dBZ`):** Switch from free **dBA** (human hearing) to **dBC** (low-frequency / bass-heavy noise) or **dBZ** (flat, unweighted response).
- **Adjustable Update Speed:** Unlock **Slow** and **Fast** meter refresh rates alongside standard **Normal**.
- **Ambient Haptics & Custom Intensity:** Feel real-time sound intensity through continuous vibration and customize haptic strength (**Light**, **Medium**, **Strong**).
- **Deep Customization:** Unlock the **Meter Toolbar Editor**, **9+ Color Themes**, **Pure Black AMOLED**, and the **Dynamic Wave** visualizer.
- **30-Day Local Settings Backup:** If Plus access is ever interrupted (such as after a refund or payment change), Pixel Pulse automatically saves a **strictly local backup** of your Plus preferences on your device. Upon regaining Plus access while the app remains installed, you have **30 days** to restore or discard those settings via the Settings banner or restore sheet (on both Phone and Wear OS).

## Manual & Automated Backups (`.ppbk` V1 vs. V2) {: data-toc-key="manual-backup" }

Pixel Pulse includes a privacy-first, encrypted backup system using the **`.ppbk` (Pixel Pulse Backup)** format so you can archive your history or migrate seamlessly to a new device.

### 1. What is inside a `.ppbk` file? {: data-toc-key="ppbk-format" }

Unlike plain text or CSV exports, a `.ppbk` archive preserves your complete acoustic record:

- **Recorded Sessions:** All saved sessions, timestamps, stats, favorites, and waveforms.
- **Exposure & Alert History:** Long-term background exposure logs and triggered alert records.
- **Metadata:** Source device (Phone or Watch), schema version, and integrity headers.

### 2. Backup Version 1 (Legacy) vs. Version 2 (Current) & Migration {: data-toc-key="backup-v1-v2" }

Pixel Pulse evolved its `.ppbk` engine to support multi-year histories reliably without memory limits:

- **Backup Format V1 (Legacy — v1.18.0 to v1.22.3):** Encrypted using **AES-256-GCM** and loaded data in memory for smaller session histories.
- **Backup Format V2 (Current — v1.22.4+):** Rebuilt around a **streaming JSON** architecture protected by **native C++ AES-256-CBC encryption** (`c++_static`). V2 runs inside memory-safe background workers with live Top Bar progress and ETA estimates, includes exposure alert history, handles years of data without Out-Of-Memory crashes, and produces a detailed completion summary (date range, file size, duration, skipped duplicates, and ignored corrupted items).
- **Automatic Migration & Backwards Compatibility:** You do **not** need to convert old backups manually. When you select a legacy **V1 `.ppbk`** file during Restore (or during initial onboarding), Pixel Pulse automatically detects its header, decrypts it, and migrates all sessions and exposure entries cleanly into the current database schema—applying unique timestamp deduplication and soft-delete flags automatically. All new manual and scheduled backups are always written in the modern **V2** format.

### 3. Smart Restore (Non-Destructive Merge) {: data-toc-key="smart-restore" }

Restoring a `.ppbk` file **never overwrites or deletes** existing data on your device:

- **Duplicate Detection:** Checks unique timestamps across sessions and exposure entries so already-present records are safely skipped.
- **Cross-Device Merging:** Safely combine backups from multiple phones or watches into one unified timeline without creating duplicates.

### 4. Security, Encryption & Automated Schedules {: data-toc-key="backup-security" }

- **Native C++ Encryption:** `.ppbk` files cannot be read in a text editor and include magic headers and integrity checks before decryption.
- **Automated Local Backups:** Schedule automatic **Daily**, **Weekly**, or **Monthly** backups under **Settings > Backup & Sync**. Automated backups are stored locally in a folder compatible with Android's built-in Google Backup / Drive under your own Google account—never on fertwbr servers.

### 5. How to Backup or Restore {: data-toc-key="using-backup" }

- **Manual Backup:** Go to **Settings > Backup & Sync > Backup Now** (runs in the background with Top Bar progress) and save the `.ppbk` file to your device, SD card, or Google Drive.
- **Restore Anytime:** Go to **Settings > Backup & Sync > Restore**, tap any `.ppbk` file directly in your file manager/email app, or use the dedicated **Restore Backup** step built into the initial onboarding flow on a new phone.

## Data Privacy & Handling {: data-toc-key="data-privacy" }

Pixel Pulse is **100% ad-free** and built so your acoustic life stays private:

### 1. Real-Time Metering & Saved Sessions {: data-toc-key="privacy-sessions" }

- **Zero Audio Recording:** Raw microphone buffers are converted into decibel numbers in real-time memory and immediately discarded. **No voice or audio is ever recorded or stored.**
- **100% Local Database:** Saved sessions, exposure logs, routines, and Recycle Bin items live strictly inside your device's private Room database.

### 2. Background Monitoring & Privacy Dashboard {: data-toc-key="privacy-exposure" }

When enabled, background monitoring periodically samples ambient sound for a few seconds at your chosen interval (5–60 min) and stores only a **timestamp** and a **decibel number**. You can verify microphone activity anytime in Android's **Privacy Dashboard**.

### 3. Wear OS Sync & Cloud Services Clarification {: data-toc-key="sync-data-privacy" }

- **Acoustic Data (Device-to-Device Only):** Sessions, exposure history, and routines sync strictly between your watch and phone via the **Android Wearable Data Layer API**—they are **never** uploaded to fertwbr servers.
- **Minimal Backend for Security & Support Only:** Pixel Pulse uses **Firebase Cloud Functions**, **Anonymous Auth**, **Cloud Firestore** (storing only an anonymous license flag tied to a random UID), **Play Integrity / App Check**, and **Resend** exclusively for purchase verification, anti-tampering protection, and voluntary user feedback.

## Experimental Features {: data-toc-key="experimental-features" }

Power users and testers can unlock **Experimental Features** by opening **Settings > About & Help** and **long-pressing the app version**. This reveals early-stage UI/feature toggles and diagnostic tools before they graduate into standard releases. You can disable Experimental Features at any time without affecting your saved data.

## Troubleshooting & FAQ {: data-toc-key="troubleshooting" }

### Why does it say "Microphone in use by another app"? {: data-toc-key="mic-blocked" }

Android allows only one app to capture the microphone at a time (e.g., during phone calls, WhatsApp voice notes, or video recording):

- **Manual Recording:** Pixel Pulse displays a clear blocked state (rather than flatlined zero readings) and safely pauses your session without losing data.
- **Continuous & Live Monitoring (Auto-Resume & Watch Takeover):** Pixel Pulse passively watches for the competing app to finish, probes availability with bounded backoff (15s, 30s, 60s), and **automatically resumes** the moment the mic is free. In **Automatic** multi-device mode, your paired **Wear OS** watch can even intercept the blockage and take over monitoring until your phone's mic is available again.

### Background monitoring stops after a reboot or gets killed. {: data-toc-key="background-stop" }

- **Disable Battery Optimization:** Set Pixel Pulse to **Unrestricted** in Android Battery Settings (the app shows a banner if battery optimization is active).
- **Reboot & Health Watchdog:** After a device reboot or app update, Pixel Pulse immediately displays a one-tap notification to resume monitoring and runs 30-minute health checks to recover stalled services automatically.

### My readings seem inaccurate. {: data-toc-key="readings-inaccurate" }

Point your device's primary microphone toward the sound source, keep it uncovered by thick cases or fingers, and use **Microphone Calibration** (up to ±50 dB) against a reference meter. If you haven't recalibrated since version **1.25.0**, run a quick calibration to match Acoustic Engine v2.1.

### App Verification & Security Errors (`CLOCK_SKEW` / Unofficial Version) {: data-toc-key="verification-errors" }

- **"Incorrect Date & Time" (`CLOCK_SKEW`):** Secure HTTPS certificates and Firebase verification require an accurate clock. Tap **Date & Time Settings** on the error screen (or open Android/Wear **Settings > System > Date & time**), enable **Automatic date & time** and **Automatic time zone**, then reopen Pixel Pulse.
- **"Unofficial Version Detected" / Verification Failed:** Ensure Pixel Pulse was installed directly from the official **Google Play Store**, Google Play Services is up to date, and automatic date & time are enabled. Legitimate offline users are **never** locked out—verified Pixel Pulse+ licenses stay unlocked offline via signed RS256 JWT tokens.

### Restoring Pixel Pulse+ & Wear OS Plus Sync {: data-toc-key="restore-plus" }

- **On Phone:** Open **Settings > Pixel Pulse+** and tap **Restore Purchases** while signed into the Google account used for the purchase. The restore sheet displays specific diagnostics if a network or verification error occurs.
- **On Wear OS:** Ensure your watch is connected to your phone via Bluetooth or Wi-Fi, open Pixel Pulse on your phone, then open **Settings > User Experience** on your watch and tap the **Sync EdgeButton**.

## Support & Feedback {: data-toc-key="support" }

- **In-App Feedback (Recommended):** Open **Settings > About & Help > Send Feedback**. Supports automatic draft saving, expanded categories (Bug, Crash, Performance, Widgets & Wearables, Refund, Feature Request), up to **7 MB** of screenshots/attachments, and automatically attached operational diagnostic logs (capped at 512 KB). If verification blocks the cloud form, an email fallback button appears automatically.
- **Website Portal & Feedback:** [https://apps.fertwbr.com](https://apps.fertwbr.com)
- **Support Email:** [support@fertwbr.com](mailto:support@fertwbr.com)

## Legal & Privacy {: data-toc-key="privacy" }

Review our full legal policies anytime:

- **Privacy Policy:** [https://apps.fertwbr.com/pixelpulse/privacy](https://apps.fertwbr.com/pixelpulse/privacy)
- **Terms of Use:** [https://apps.fertwbr.com/pixelpulse/terms](https://apps.fertwbr.com/pixelpulse/terms)

Thank you for choosing **Pixel Pulse**!