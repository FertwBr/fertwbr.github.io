# Project Overview

Welcome to the technical overview of **Pixel Compass**. Engineered with a strict Kotlin-first, multi-module architecture, Pixel Compass delivers a unified, high-performance navigation, leveling, and meteorology experience across Android phones, tablets, foldables, and **Wear OS** smartwatches.

## 🛠️ Tech Stack & Architecture

| Category | Technologies & Approach |
| :--- | :--- |
| **Language** | **100% Kotlin**, using native `kotlin.math` functions and the type-safe `kotlin.time.Duration` API across all modules. |
| **Architecture** | Clean multi-module MVVM with domain orchestrators and handlers (`:app`, `:wear`, `:shared`, `:uicommon`, `:baselineprofile`, `:wear-baselineprofile`). |
| **UI Toolkit** | **Jetpack Compose** with **Material 3 Expressive**, variable **Roboto Flex** typography, Android 13+ **AGSL `RuntimeShader`** liquid physics, and **Haze** real-time frosted glass blur. |
| **Home & Watch Surfaces** | **Jetpack Glance** for Android Home Screen Widgets (Classic, Clock, and At a Glance) and **Wear OS 7+ Glance Widgets**, alongside **Tiles (ProtoLayout)** and **Live Complications**. |
| **Wear OS** | **Compose for Wear OS (Material 3)**, `ScalingLazyColumn`, `EdgeButton`, `RemoteInput`, and direct GPU `graphicsLayer` compass rendering. |
| **Dependency Injection** | **Dagger Hilt** across activities, ViewModels, services, and WorkManager (`HiltWorkerFactory`). |
| **Asynchronicity** | **Kotlin Coroutines**, `StateFlow`, `SharedFlow`, and compile-time type-safe preference streaming (`WearPreferencesStateProvider`). |
| **Cloud Backend** | **Firebase Cloud Functions v2 (TypeScript/Node.js)** with Secret Manager proxying **Google Weather API**, **Google Maps Elevation API**, **OpenWeatherMap One Call 3.0**, **Google Play Developer API**, and **Resend**. |
| **Security & Integrity** | **Firebase Anonymous Auth**, build-variant isolated **Firebase App Check** (Play Integrity in release / Debug provider in debug), **Google Play Integrity API**, `AppVerificationStateHolder` (offline-safe with `CLOCK_SKEW` detection), and asymmetric **RS256 JWT** offline validation (`JwtOfflineValidator`). |
| **Persistence & Caching** | Modular domain-scoped **Jetpack DataStore** repositories with corruption recovery, Mutex-protected file-backed weather JSON caching (`WeatherCacheDataSource`), reflection-free **Moshi (KSP)** codegen, 8 MB bounded **Coil** disk cache, and 512 KB capped thread-safe `FileLogger`. |
| **Billing & Sync** | **Google Play Billing Library v8** (Subscriptions, Lifetime, Legacy, Play In-App Messaging), Cloud Firestore anonymous entitlement records, and **Wearable Data Layer** JWT synchronization. |
| **Sensors & Location** | Unified `SensorDataManager`, `DeviceSensorOrchestrator`, `WearCompassSensorOrchestrator`, Fused Location Provider, Accelerometer + GPS speed fusion, and dedicated `TYPE_GRAVITY` level filtering. |
| **Build & Performance** | **Android SDK 37**, **Gradle 9 / AGP 9**, **KSP 2**, **Baseline & Startup Profiles** for Phone and Wear, strict R8 + resource shrinking, WebP assets, and automated startup storage hygiene. |

## 📐 Technical Deep Dive {: data-toc-key="deep-dive" }

### Modularization Strategy
To guarantee behavioral parity and minimize duplicated code across mobile and wearable targets, the codebase is split into six focused modules:

- **`:shared`**: Houses core business logic, domain models, modular DataStore repositories, file-backed weather caching, Firebase Cloud Functions and Auth managers, `AppVerificationStateHolder`, `JwtOfflineValidator`, `CoreWeatherHandler`, `EnvironmentSyncOrchestrator`, `InsightEngine`, `TimeManager`, `PowerModeManager`, and `SensorDataManager`.
- **`:uicommon`**: Provides platform-agnostic rendering primitives, including the universal compass canvas (`drawUniversalCompassRose`), custom vector shapes (`CoreCompassShapeMetrics`), `FigureEightCalibrationAnimation`, weather icon mapping, and `DrawableToBitmapConverter`.
- **`:app` & `:wear`**: Platform entry points implementing Jetpack Compose / Wear Compose UI, foldable and circular viewport adapters, billing/sync bridges, Glance widgets, Tiles, and Complications.
- **`:baselineprofile` & `:wear-baselineprofile`**: Automated AOT compilation profile generators optimizing cold startup and frame stability on both phones and watches.

### Cloud Proxy, App Integrity & Offline JWT Architecture
All third-party API secrets stay strictly off the client device:

- **Zero Client API Keys:** Weather (`fetchGoogleWeather`, `fetchWeatherFallback`), elevation (`fetchGoogleElevation`), purchase validation (`verifyPurchase`), and voluntary feedback (`sendFeedback`) execute through authenticated **Firebase Cloud Functions v2** backed by Google Cloud Secret Manager.
- **Layered Verification Without Offline Lockouts:** `CloudFunctionsManager` guarantees an active anonymous Firebase Auth session before dispatch and coordinates with `PlayIntegrityManager` through the shared `AppVerificationStateHolder`. Transient offline or network errors never lock out legitimate users, while TLS certificate failures or disabled automatic time settings are classified explicitly as `CLOCK_SKEW` with direct Date & Time recovery guidance.
- **Asymmetric RS256 Offline Entitlements:** When Google Play Billing verifies a purchase via `verifyPurchase`, the backend signs a sliding-window **RS256 JWT** verified locally by `JwtOfflineValidator` using an embedded RSA public key. The signed token syncs to Wear OS via the Wearable Data Layer and is attached as an optional fallback on Wear weather/elevation calls so smartwatches with independent anonymous UIDs receive Plus-tier API routing without breaking older clients.

### Modular Persistence & Storage Hygiene
- **Decomposed Preferences Facade:** `UserPreferencesRepository` delegates to domain-scoped repositories (`App`, `Weather`, `Compass`, `Insights`, `Subscription`, and `Wear`), backed by centralized `DataStoreExtensions` corruption-recovery helpers.
- **File-Backed Weather Cache:** Large current and forecast JSON payloads live in dedicated files managed by `WeatherCacheDataSource` using `Mutex` locks and atomic temporary-file writes rather than bloating DataStore preferences.
- **Bounded Footprint:** Coil's disk cache is capped at 8 MB, `FileLogger` trims at 512 KB, and startup maintenance automatically prunes finished WorkManager history and orphaned temporary cache files.

### Unified Sensor, Altitude & Celestial Engine
- **16-Point Tilt-Compensated Compass & Trackers:** Fuses Rotation Vector / Magnetometer readings with `GeomagneticField` True North declination, magnetic interference detection (`> 85 µT`), Accelerometer + GPS speed fusion, and `CompassTrackersHandler` (Sun, Moon, Qibla, Wind, and Great-Circle GPS Waypoints with peripheral collision clustering).
- **Barometric Auto-Healing & Hardware Fallbacks:** Computes altitude using Sea Level Pressure (`P0`) calibration baselines, tracks barometric drift confidence, silently auto-heals drift within 50 meters of manual calibration anchors, and seamlessly switches to a GPS-offset hybrid model on barometer-less hardware.
- **Precision Level Physics:** Hooks directly into `TYPE_GRAVITY` with low-pass smoothing, AGSL liquid shaders, and the `LevelFeedbackOrchestrator` driving stereo PCM audio synthesis, haptics, and LED pulses for Flip-to-Align.

### Insight Engine 7.0 & Pure Domain Analyzers
Environmental analysis is cleanly isolated from UI rendering:

- **Pure Domain Analyzers:** `SevereWeatherAnalyzer`, `ThermalComfortAnalyzer`, `SolarAnalyzer`, `PrecipitationAnalyzer`, `WindAnalyzer`, `PressureAnalyzer`, `VisibilityAnalyzer`, and `AstronomyAnalyzer` evaluate multi-day forecasts (up to 120 hours) for conditions such as Wet-Bulb heat stress, black ice, rapid pressure regression, and Beaufort wind scales.
- **Surface-Aware Deduplication:** `InsightEngine` budgets categories and deduplicates by `rootCause`, emitting tailored short/long copy for widgets, dynamic cards, and Wear OS.
- **Self-Destructing Smart Alerts:** `WeatherAlertEvaluator` enforces per-category cooldowns and sets notification expiration timestamps so time-sensitive warnings dismiss themselves when the weather event begins.

### Adaptive UI, Masonry Grid & Multi-Surface Widgets
- **2D Masonry & Foldable Layouts:** The mobile Weather screen uses a coordinate-based `WeatherGridSpanResolver` supporting 5 block footprints (`SMALL` through `EXTRA_LARGE`), drag-and-drop resizing, and posture-aware **Tabletop** and **Book** modes via `FoldableLayoutResolver`.
- **Stateless Mappers & Interactive Charts:** All 15 weather blocks and touch-scrubbable charts rely on isolated UI state mappers, `LabelCollisionManager`, hemisphere-aware celestial path direction, and `TimeManager` IANA timezone formatting.
- **Multi-Platform Glance & Wear Surfaces:** Android widgets use Jetpack Glance with wallpaper luminance contrast detection and cross-OEM `TimerNotificationListenerService` integration, while Wear OS pairs Wear OS 7+ Glance Widgets with ProtoLayout Tiles and visibility-aware `SystemStateMonitor` complications.