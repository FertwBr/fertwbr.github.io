# Project Overview {: data-toc-key="top" }

Welcome to the technical overview of **Pixel Pulse**. Built with a modern Kotlin-first, multi-module architecture, Pixel Pulse delivers real-time decibel metering, WHO / ITU-T H.870 acoustic health analytics, encrypted `.ppbk` backups, and cross-device Wear OS synchronization while keeping audio and measurement data strictly on-device.

## 🛠️ Tech Stack & Architecture {: data-toc-key="tech-stack" }

| Category | Technologies & Approach |
| :--- | :--- |
| **Language** | **100% Kotlin**, using Coroutines, `StateFlow`, `SharedFlow`, and type-safe `kotlin.time.Duration` APIs. |
| **Architecture** | Clean multi-module MVVM with domain orchestrators and engines (`:app`, `:wear`, `:shared`, `:uicommon`, `:baselineprofile`, `:wear-baselineprofile`). |
| **UI Toolkit** | **Jetpack Compose** (Mobile) and **Compose for Wear OS (Material 3)** with adaptive tablet/foldable layouts, custom `graphicsLayer` wave visualizers (`Fluid Wave`, `Dynamic Wave`), and `shimmerEffect`. |
| **Wear OS Surfaces** | Standalone Wear OS app with **Wear OS 7+ Glance Widgets** (WebP previews), **Tiles (ProtoLayout)**, **Live Complications**, off-body detection, and 3D flippable license card. |
| **Dependency Injection** | **Dagger Hilt** across activities, ViewModels, foreground services, `HiltWorkerFactory` workers, and Wear OS components. |
| **Persistence & Caching** | **Jetpack Room (SQLite)** with schema migrations, unique timestamp constraints, and SQL-paginated Recycle Bin; domain-scoped **Jetpack DataStore** repositories with corruption recovery; **Moshi**; 8 MB bounded **Coil** disk cache; and 512 KB capped thread-safe `FileLogger`. |
| **Native Encryption & Backup** | Native C++ (`c++_static`) `.ppbk` backup engine supporting V1 (AES-256-GCM) import migration and V2 streaming JSON backups with native C++ AES-256-CBC encryption, plus `PlusSettingsBackupManager` (30-day local Plus settings backup). |
| **Background & Sync** | Persistent **Foreground Services** (`ContinuousMonitoringService`, live recording services) with `ServiceHealthWorker` (30-min checks) and `BootReceiver`, paired with **V2 Inventory Handshake** and buffered `ChannelClient` streams over the **Wearable Data Layer**. |
| **Audio & Health Engine** | **Android `AudioRecord`** + custom FFT (Hann window compensation, Acoustic Engine v2.1), `dBA`/`dBC`/`dBZ` weighting, `AcousticAnalysisEngine` (90-day rolling cache + Midnight Shifter), logarithmic averaging, TWA, WHO / **ITU-T H.870** dose tracking, and auto-expiring alerts (`1h` / `2h` / `8h` / `16h`). |
| **Cloud Backend & Security** | **Firebase Cloud Functions v2** (purchase verification & **Resend** feedback with up to 7 MB attachments), **Firebase Anonymous Auth**, build-variant isolated **Firebase App Check**, **Google Play Integrity**, `AppVerificationStateHolder` (`CLOCK_SKEW` detection), and **RS256 JWT** offline validation (`JwtOfflineValidator`). |
| **Billing & Performance** | **Google Play Billing Library v8** (one-time Lifetime purchase + Play In-App Messaging), **Baseline & Startup Profiles**, strict R8/ProGuard consumer rules, and **Android SDK 37 / Gradle 9 / AGP 9 / KSP 2**. |

## 📐 Technical Deep Dive {: data-toc-key="deep-dive" }

### Hybrid Foreground Service & Resilient Microphone Recovery
- **Continuous & Live Metering:** Foreground services run active `AudioRecord` + FFT measurement loops with dynamic dB-colored notifications and Samsung **Now Bar** support, while pausing microphone sampling when paused or in standby to save battery.
- **Preemption & Reboot Recovery:** `AudioRecorderManager` tracks competing recording sessions cleanly without getting stuck in `BLOCKED_BY_OTHER_APP`, `ContinuousMonitoringService` probes microphone availability with bounded exponential backoff (`15s`, `30s`, `60s`) and supports watch emergency takeover, and `BootReceiver` + `ServiceHealthWorker` (`30m`) recover or prompt reactivation after reboots or process kills.

### Acoustic Analysis Engine & WHO / ITU-T H.870 Modeling
- **90-Day Pre-Aggregated Analytics:** `AcousticAnalysisEngine` centralizes metric calculation, 90-day historical windows, and midnight boundary shifts (`Midnight Shifter`) so dashboards and detail charts stay responsive without UI frame drops.
- **Logarithmic & Time-Weighted Precision:** Uses true acoustic energy averaging and interval-weighted TWA with a 70% daily data confidence gate, evaluating weekly dose against **ITU-T H.870** and **WHO** guidelines alongside user-defined Sleep and Work windows.

### V2 Wearable Sync, `.ppbk` Backups & Security
- **V2 Inventory Sync:** Compares timestamp boundaries between Phone and Watch over the Wearable Data Layer to stream missing sessions and exposure records with deduplication and soft-delete (`isDeleted`) awareness.
- **`.ppbk` V1/V2 & 30-Day Local Plus Backup:** Supports importing legacy V1 archives while writing V2 streaming backups encrypted natively in C++, alongside a strictly local 30-day restoration window when Plus status is reactivated.
- **App Verification & Offline RS256 JWT:** `CloudFunctionsManager` guarantees anonymous auth before dispatch and coordinates with `PlayIntegrityManager` via `AppVerificationStateHolder` (never locking out legitimate offline users and surfacing `CLOCK_SKEW` when device time is out of sync), while `JwtOfflineValidator` validates cached RS256 tokens locally across Phone and Wear OS.