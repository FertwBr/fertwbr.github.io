# Project Overview {: data-toc-key="top" }

Welcome to the technical overview of **Pixel Measure**. Engineered from the ground up in Kotlin with a clean multi-module architecture, Pixel Measure combines **Google ARCore** spatial tracking with custom 3D-to-2D projection mathematics rendered directly on **Jetpack Compose Canvas**—delivering fluid 60–120fps AR measurements with zero cloud uploads and minimal memory overhead.

## 🛠️ Tech Stack & Architecture {: data-toc-key="tech-stack" }

| Category | Technologies & Approach |
| :--- | :--- |
| **Language** | **100% Kotlin**, using Coroutines, `StateFlow`, `SharedFlow`, and type-safe `kotlin.time.Duration` APIs. |
| **Architecture** | Clean multi-module MVVM (`:app`, `:shared`, `:baselineprofile`) separating AR session processing, spatial graph math, and Compose UI rendering. |
| **UI Toolkit** | **Jetpack Compose** with **Material 3 Expressive** (morphing `AnimatedShapeButton`, floating pill navigation bar, adaptive layouts, and dynamic Material You palettes). |
| **Spatial Engine** | **Google ARCore** implementing Hit Testing, horizontal & vertical Plane Detection, Depth API support, Anchors, and persistent 50,000-point surface dot clouds. |
| **3D-to-2D Rendering** | Custom projection math (`ARProjectionUtils`) and direct **Jetpack Compose Canvas** rendering (`MeasurementGeometryRenderer`, `SurfaceDotsRenderer`)—eliminating heavy third-party 3D engine overhead. |
| **Geometry & Interaction** | Isolated AR processors (`MeasureARProcessors`), DFS polygon cycle detection, 3D Push/Pull ray-plane extrusion, magnetic point welding (5 cm), orthogonal angle snapping (0°/90°/180°), and snapshot-based Undo (`MeasureSnapshot`). |
| **Persistence & Caching** | Domain-scoped **Jetpack DataStore** (`UserPreferencesRepository`) with **Moshi**, 8 MB bounded **Coil** disk cache, and size-capped thread-safe `FileLogger`. |
| **Dependency Injection** | **Dagger Hilt** across activities, ViewModels, repositories, and AR/billing coordinators. |
| **Cloud Backend & Security** | **Firebase Cloud Functions v2** (TypeScript/Node.js) for purchase verification and voluntary **Resend** feedback delivery; **Firebase Anonymous Auth**; build-variant isolated **Firebase App Check**; **Google Play Integrity**; `AppVerificationStateHolder` (`CLOCK_SKEW` detection); and asymmetric **RS256 JWT** offline validation (`JwtOfflineValidator`). |
| **Billing & Platform** | **Google Play Billing Library v8** (Lifetime & Subscription support + Play In-App Messaging), `PlusSettingsBackupManager` (30-day local backup), **Play Core** In-App Updates & Reviews, Quick Settings Tile, and App Shortcuts. |
| **Performance** | **Baseline Profiles**, strict R8/ProGuard consumer rules, zero-allocation draw loops (`Path` reuse, hoisted matrix arrays, `ThreadLocal` projection caches), and automatic 45-second `PowerSavingOverlay`. |

## 📐 Technical Deep Dive {: data-toc-key="deep-dive" }

### Custom 3D-to-2D Projection & Zero-Churn Canvas Pipeline
Instead of embedding a heavyweight 3D game engine, Pixel Measure projects ARCore 3D world coordinates directly onto the Jetpack Compose Canvas at 60–120fps:

- **Near-Frustum Z-Clipping:** `ARProjectionUtils` mathematically clips 3D segments against the camera's near frustum (`-0.05f`) prior to screen-space projection, eliminating infinite line stretching and 2D coordinate overflow when endpoints sit behind the viewport.
- **Zero-Allocation Frame Rendering:** Canvas `Path` instances, transformation matrix arrays, and `ThreadLocal` projection buffers are reused across frames to prevent Garbage Collection (GC) churn, frame drops, and thermal throttling.
- **Persistent Voxel Dot Cloud:** Feature points are organized into a deterministic Material 3 surface grid with a proximity "flashlight" highlight, caching up to 50,000 points with a 15–30 second TTL for stable spatial continuity.

### Spatial Graph, Snapping & 3D Extrusion
- **Spatial Hysteresis Snapping:** Uses asymmetric acquisition (`60f`) and break-away (`150f`) thresholds so the reticle snaps cleanly to existing anchors without rubber-banding, while automatically welding points placed within **5 cm**.
- **Orthogonal Smart Angle Snap:** Projects alignment guide lines and a visual protractor at `0°`, `90°`, and `180°` relative to adjacent segments, paired with waveform feedback from `HapticFeedbackManager`.
- **3D Push/Pull Volume Extrusion:** Runs a Depth-First Search (DFS) cycle detector across the spatial graph to identify closed horizontal and vertical polygons, enabling ray-plane intersection extrusion into 3D volumes and XZ plane translation.
- **Snapshot-Based Undo:** Captures immutable `MeasureSnapshot` frames of the spatial graph and active anchors so undo operations detach orphaned ARCore anchors safely without corrupting connected shapes.

### Privacy-First, Offline-Capable Security Architecture
- **100% Local AR Processing:** ARCore runs exclusively on-device with Cloud Anchors disabled. Camera frames remain transient in memory and are never recorded or transmitted.
- **Guaranteed Auth & Clock Skew Diagnostics:** `CloudFunctionsManager` ensures an active anonymous Firebase Auth session before invoking Cloud Functions (preventing race conditions with deferred cold-start auth) and coordinates with `PlayIntegrityManager` through `AppVerificationStateHolder`. Transient offline errors never block legitimate users, while TLS certificate errors or disabled automatic time settings surface a dedicated `CLOCK_SKEW` screen with a shortcut to Android Date & Time Settings.
- **RS256 Offline Entitlements:** Verified Google Play purchases issue a locally cached, backend-signed RS256 JWT validated by `JwtOfflineValidator`, guaranteeing uninterrupted offline access to Pixel Measure+.