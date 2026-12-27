# Version History
Track the evolution of Pixel Pulse. Here you'll find a detailed log of new features, improvements, and fixes for each version.

## Version 1.27.0 Beta 1
*(Released January 1, 2027)*

Pixel Pulse 1.27.0 Beta 1 delivers a major cross-platform upgrade centered on session tagging, bidirectional Phone and Wear OS synchronization, and Material 3 Expressive UI refinements. Across the meter, history, exposure, and export surfaces, this release introduces a shared Room v9 tagging schema, expressive saving and sharing sheets, high-DPI poster rendering, and zero-allocation visualizer improvements.

Under the hood, this beta also modernizes core storage and animation infrastructure with adaptive SI unit formatting, O(log N) binary-search deletion impact checks, cached GPU wave shaders, and `DrawModifierNode`-backed shimmer skeletons.

#### 📱 Phone

- **New Additions**: Major session organization, tagging, and high-DPI export capabilities.
  - **Session Tags & Shared Catalog**: Added a shared `SessionPresetTag` catalog (Home, Work, Sleep, Commute, Concert, Outdoors) with `SessionTagSelectorComponents`, `EditSessionTagsDialog`, and `BatchEditSessionTagsDialog` supporting 3-state batch editing, custom tag management, and bidirectional Phone/Wear OS sync for tag, favorite, and rename mutations.
  - **Expressive Two-Step Session Export & Posters**: Replaced legacy export dialogs and image handlers with `ShareSessionBottomSheet` (`ShareSessionConfigureStep` and `ShareSessionPreviewStep`), introducing `SessionExportDispatcher` and a Canvas-based poster engine (`SessionPosterRenderer`, `PosterChartRenderer`, `PosterHeaderRenderer`) that renders 1440px posters across Editorial Summary, Studio Waveform, Acoustic Data, and Story Minimal styles with smooth Bezier curves, 85 dB safety thresholds, and zero-dependency `QrCodeEncoder` badges.
  - **Save Session Bottom Sheet**: Replaced `SaveSessionDialog` with `SaveSessionBottomSheet`, featuring a trimmed waveform preview, editable title, inline preset/custom tag management, dynamic footprint estimates, and an inverse `MeterSnackbarHost` confirmation.
  - **Fluid & Dynamic Wave Background Visualizers**: Enabled `FluidWaveVisualizer` and `DynamicWaveVisualizer` inside `MeterBackgroundVisualizer` with `BlendEffectBackground`, and restored the visualizer style `CarouselSelector` in `CustomizationSettingsContent`.
- **UI & UX Polish**: Expressive controls, redesigned history cards, and structural skeleton loading.
  - **Adaptive Meter Controls & Save Action**: Added `rememberExpressiveInteractionState` for latched press/squish morphing, surfaced a responsive Save action in `MeterButtons` (compact circle on narrow screens, pill on expanded/foldable layouts), and unlocked `MeterActionType.SAVE` for toolbar customization while updating default presets to include `THEME`.
  - **MeterToolbarEditor Redesign**: Extracted toolbar components to `ui.components.settings.toolbar`, added decoupled `ToolbarDragDropState` drag-and-drop with hysteresis and corner removal badges, and aligned `CarouselSelector` corner shapes.
  - **History Cards & Filtering**: Redesigned `SessionItem` with dynamic corner radii, sliding selection badges, tabular acoustic readouts, unboxed `MinimalWaveformChart` trimming, and single-line tag rows; upgraded `HistoryContextualAppBar` and `HistoryFilterBar` with 4 sort modes, quick filter + tag checkboxes, and removable tag chips.
  - **Shimmer Skeletons & Crossfades**: Added `HistoryLoadingState` and conditional `ExposureLoadingState` shimmer skeletons (gated on Plus and active monitoring), plus `AnimatedContent` crossfades for loading, empty, and content states.
  - **Session Player & Header Refinements**: Smoothed `ZoomableWaveform` with quadratic Bezier curves, converted playback metadata to tonal pills, added `navigationBarsPadding()`, and unified History top/status bar color transitions via a hoisted `LazyListState`.
- **Core & Architecture**: Non-destructive database migration, modularized screens, and SI storage accounting.
  - **Room v9 Migration & Repository Hardening**: Added non-destructive `MIGRATION_8_9` with `tags` column and list `TypeConverters`, DAO queries resetting `lastSyncedTimestamp` for peer propagation, and `CancellationException`-safe `executeIoSafely` in `SessionRepository`.
  - **SI Storage Formatters & Byte Tracking**: Added `CountingInputStream`/`CountingOutputStream` in `BackupCore` for encrypted backup sizes, `StorageFormatters.kt` (`formatStorageSize`) with rollover protection, and Room footprint estimators (`estimateSessionSizeBytes`, `estimateExposureEntriesSizeBytes`).
  - **History Modularization**: Split `HistoryListLayout.kt` into `HistoryExpandedLayout`, `HistoryGroupedList`, `HistoryListContent`, and `HistoryListScaffold`, extracted `HistoryFilterBottomSheet.kt`, and moved state models into `HistoryUiState.kt`.
  - **Off-Main-Thread Pipelines**: Moved `HistoryViewModel` section grouping, tag extraction, and contextual date formatting to `Dispatchers.Default`.
- **Improvements & Performance**: Zero-allocation rendering and exact impact calculations.
  - **Binary-Search Deletion Impact**: Exposed sorted `allTimestamps` in `ExposureDaysState.Success` and replaced duration math in `DeleteByPeriodScreen` with O(log N) binary search bounds (`findLowerBoundIndex`, `findUpperBoundIndex`).
  - **Shimmer & Wave Rendering**: Migrated `shimmerEffect` to a `DrawModifierNode` (`ShimmerModifierElement`/`ShimmerModifierNode`), added zero-allocation `FluidWaveBuffers` and `PhoneFluidBrushCache` for phone wave rendering, and updated storage strings for dynamic unit formatting.
- **Fixes & Stability**: Targeted bug fixes across dialogs, layouts, and resources.
  - **DeleteConfirmationDialog & Plurals**: Added `isPermanent` mode (recycle bin vs. irreversible delete), cumulative multi-session size estimates, and `pluralStringResource` localization.
  - **Saved List & Meter Labels**: Kept `SavedSearchBar` and `SavedFilterBar` mounted during loading to prevent layout jumps, added a dedicated `button_save` string, and fixed the duplicate `HearingHealthViewModel.kt.kt` filename.

#### ⌚ Wear OS

- **New Additions**: Watch-native tagging, batch editing, and automatic phone sync.
  - **Session Tagging & Sync**: Added `WearSessionTagsOverlay` combining shared `SessionPresetTag` presets with synced phone tags, exposed `allAvailableTags` and `toggleTag` on `WearSessionDetailViewModel`, and enabled automatic sync for tag, favorite, rename, and delete edits.
  - **Batch Tag Editing**: Added `toggleTagForSelected` and `selectedCommonTags` in `WearHistoryViewModel` with a batch Edit Tags action in `SelectionBottomPanel`.
  - **History Filtering**: Added `WearHistoryFilter` and multi-tag filtering off the main thread, plus `WearHistoryFilterOverlay` for Favorites, Watch, Phone, Live Monitoring, and synced tags.
- **UI & UX Polish**: Circular-display card redesigns and pinned edge actions.
  - **3-Row HistorySessionItem**: Redesigned cards with tabular numerals (`tnum`), dynamic `DecibelLevel.getInterpolatedColor()` accents, animated selection indicators, and inline primary tag pills with `+N` overflow badges.
  - **SaveSessionScreen & Filter Bar**: Pinned the primary Save action to a Wear Material 3 `EdgeButton` with scaffold clearance, grouped Resume/Tags/Discard into a 3-button row, and moved Filters into a scroll-aware bottom overlay panel alongside `BulkSyncButton`.
- **Core & Architecture**: Shared persistence and verification alignment.
  - **Room v9 Migration & Repository Hardening**: Added non-destructive `MIGRATION_8_9` with `tags` column and list `TypeConverters`, DAO queries resetting `lastSyncedTimestamp` for peer propagation, and `CancellationException`-safe `executeIoSafely` in `SessionRepository`.
  - **SI Storage Formatters & Byte Tracking**: Added `CountingInputStream`/`CountingOutputStream` in `BackupCore` for encrypted backup sizes, `StorageFormatters.kt` (`formatStorageSize`) with rollover protection, and Room footprint estimators (`estimateSessionSizeBytes`, `estimateExposureEntriesSizeBytes`).
  - **Verification Alignment**: Delegated `WearMainViewModel.isAppVerified` to `AppVerificationStateHolder` for offline APK SHA-256 signature validation with automatic debug bypass.
- **Improvements & Performance**: Smoother motion and cached shaders.
  - **DynamicWaveVisualizer Optimization**: Added `DynamicWaveBuffers` and `DynamicWaveBrushCache` to eliminate per-frame shader allocations and smooth history envelopes with quadratic Bezier splines while preserving Wear OS orbiting glow spheres.
- **Fixes & Stability**: Input responsiveness and localization fixes.
  - **Theme String Mismatch**: Fixed swapped `theme_name_amber` ("Amber") and `theme_name_red_light` ("Night Vision") values in `strings.xml`.
  - **Expressive Controls & Flicker**: Adopted `rememberExpressiveInteractionState` with `releaseDelayMillis = 0L` across `MeterControls`, `SessionPlayerScreen`, and `SaveSessionScreen`, preserved `lastPressDurationMillis` on releases, and kept `ActiveControls` mounted across `RECORDING` and `PAUSED` states.

## Version 1.26.3
*(Released December 26, 2026)*

Pixel Pulse 1.26.3 brings a fresh wave of personalization and Material 3 Expressive polish across both Phone and Wear OS, introducing the new **Amber** and **Night Vision** color themes, unlocking **Emerald** for all users, and refining companion app discovery and foldable layouts.

Under the hood, this update delivers major reliability upgrades—preventing false-positive monitoring alerts during Wear OS Deep Sleep, silencing repetitive restart notifications, and hardening Pixel Pulse+ billing and purchase restoration so your experience stays smooth and dependable every day.

#### 📱 Phone

- **New Additions**: Expanding your personalization palette and companion app discovery.
  - **New Amber & Night Vision Themes**: Introduces two new color themes to the selector—the warm, vibrant **Amber** palette and the dedicated **Night Vision** (red-light) theme engineered with strict red-channel dark surfaces to preserve night vision in dark environments.
  - **Expanded Free Theme Tier**: Both **System (Dynamic Color)** and **Emerald** are now permanently available on the free tier, preserved cleanly without being reset or overwritten during plan changes or settings backups.
  - **Companion App Discovery & Detail Sheets**: Adds full-bleed promotional banners and configurable modal detail sheets in Settings to explore companion apps like the Pixel Measure AR closed beta—complete with branding, feature highlights, screenshot previews, and smart installed-app detection so already-installed apps stay out of your way.

- **UI & UX Polish**: Expressive dialogs, smoother motion, and responsive layouts tailored for every screen size.
  - **Material 3 Expressive Restart Monitoring Dialog**: Redesigns the Restart Monitoring prompt with a modern rounded card layout, a circular icon badge, full-width expressive action buttons, and tactile haptic feedback on dismissal.
  - **Foldable & Landscape What's New Cards**: Introduces responsive feature cards in the What's New screen that adapt seamlessly between compact horizontal rows and two-column split layouts on foldables and landscape displays.
  - **Staggered Settings Animations**: Settings sections now glide into view with a subtle, sequential pop-in and fade entrance on initial load, backed by lifecycle-aware state collection and smarter ViewModel reuse for smoother performance.
  - **Uniform Highlight Banners**: Locks Settings highlight banner cards to a consistent height to eliminate visual jumps and layout shifts during auto-scrolling.

- **Core & Architecture**: Upgrading visual foundations and expanding global localization.
  - **Full Material 3 Color Scheme Engine**: Consolidates the app's color system into structured Material 3 color schemes with complete surface container elevation roles and centralized theme resolution, delivering sharper contrast and cohesive tonal depth across light and dark modes.
  - **Global Localization Expansion**: Adds translations across 29 locales for the new Amber and Night Vision themes, the Pixel Measure beta banner, order ID copy confirmations, and browser error messages.

- **Fixes & Stability**: Smarter background monitoring health checks, bulletproofing Pixel Pulse+ access, and smoother scrolling.
  - **Smarter Background Service Health Checks & Quieter Prompts**: Replaces the fixed 30-minute heartbeat threshold with a dynamic, interval- and device-aware threshold to prevent healthy continuous monitoring services from being falsely flagged as stopped during Wear OS Deep Sleep or longer intervals. Fresh heartbeats are now recorded at startup and while waiting for another foreground app to release the microphone, and active reactivation prompts no longer re-trigger vibrations or sound alerts during periodic checks.
  - **Resilient Pixel Pulse+ Entitlement Protection**: Hardens purchase verification so temporary Play Billing query failures or transient backend hiccups never revoke cached Pixel Pulse+ access or active authentication tokens, while resolving a rare deadlock during purchase acknowledgement and adding diagnostic logging.
  - **Clearer Purchase Restoration & Network Feedback**: Accurately detects wrapped connectivity failures and device clock skew during purchase restoration, displaying specific network or verification error messages instead of generic unknown errors.
  - **What's New Scroll Animation Fix**: Eliminates blank gaps when scrolling quickly through the What's New screen by dynamically calculating scroll-aware entrance delays so newly visible cards appear immediately.

#### ⌚ Wear OS

- **New Additions**: Bringing fresh visual customization directly to your smartwatch.
  - **New Amber & Night Vision Themes**: Introduces the warm **Amber** and low-light **Night Vision** color themes to Wear OS, crafted with high-contrast Material 3 palettes optimized for smartwatch displays.

- **UI & UX Polish**: Clearer reactivation guidance crafted with Wear Compose Material 3.
  - **Redesigned Service Reactivation Screen**: Rebuilds the service reactivation prompt using Wear Compose Material 3 layouts, featuring a circular restart icon badge, clearer sound exposure monitoring copy, improved vertical rhythm, and an explicit "Resume" edge button label for instant clarity.

- **Core & Architecture**: Modernizing the Wear OS theming engine across the app and watch widgets.
  - **Full Material 3 Color Scheme Engine**: Upgrades Wear OS theming to dedicated Material 3 color schemes with centralized resolution, deriving theme picker previews directly from the new schemes and optimizing list scrolling performance.
  - **Unified Widget & Tile Theming**: Migrates the Current dB, Last 24h, and Noise Budget watch widgets to the new `EmeraldWearColorScheme` with standardized dynamic color fallback handling and consistent surface container backgrounds.

- **Fixes & Stability**: Eliminating false-positive monitoring alerts during watch sleep states.
  - **Smarter Background Service Health Checks & Quieter Prompts**: Replaces the fixed 30-minute heartbeat threshold with a dynamic, interval- and device-aware threshold to prevent healthy continuous monitoring services from being falsely flagged as stopped during Wear OS Deep Sleep or longer intervals. Fresh heartbeats are now recorded at startup and while waiting for another foreground app to release the microphone, and active reactivation prompts no longer re-trigger vibrations or sound alerts during periodic checks.

## Version 1.26.2
*(Released December 16, 2026)*

Version 1.26.2 is a focused maintenance and polish update designed to refine the user interface and ensure every screen looks and behaves as intended. By resolving layout inconsistencies on permission prompts and correcting missing descriptive text in the backup settings, this release delivers a cleaner, more reliable day-to-day experience.

#### 📱 Phone

* **Fixes & Stability:** Targeted visual and resource fixes that eliminate interface clutter and ensure accurate descriptions across key screens.
  * **Clean Permission Screen Layout:** Eliminated a visual bug that caused a duplicate top bar to appear on the Permission Denied screen. By removing the redundant nested container and allowing the main meter screen to manage top bar layout and spacing directly, the permission prompt now renders cleanly with properly aligned padding.
  * **Export Backup Subtitle Restoration:** Corrected a string resource naming mismatch in Settings so the export backup option displays its intended descriptive subtitle, giving you clear guidance when backing up your data.

## Version 1.26.1
*(Released December 15, 2026)*

Version 1.26.1 focuses on rock-solid reliability, smoother visual performance, and a more resilient offline experience across both your phone and watch. By moving app verification to an instant, offline-first architecture, we have eliminated false lockouts caused by spotty connections or out-of-sync device clocks while keeping your app secure.

Alongside these under-the-hood security upgrades, this release brings refined Material 3 polish to Wear OS, smoother skeleton loading animations on mobile, and smarter startup navigation so you can get straight to your compass without interruption.

#### 📱 Phone

*   **Core & Architecture:** Smarter, offline-first verification and smoother rendering foundations.
    *   **Offline App Signature Verification:** Replaced cloud-dependent UI lockouts with instant, local APK signature verification on startup. Tampered installations are still blocked immediately, while legitimate users offline or on unstable networks are never falsely locked out of the app or their cached Plus features.
    *   **Clock Skew Detection & Recovery:** Unified verification state handling to gracefully detect device clock mismatches without wiping cached licenses, providing clear guidance and quick access to system date and time settings when a sync issue is detected.
    *   **Hardware-Efficient Shimmer Engine:** Rebuilt loading shimmer animations using draw-phase rendering with customizable easing curves and multi-color gradients. This eliminates unnecessary layout recompositions, making loading placeholders noticeably smoother across the features carousel, purchase footer, and license cards.

*   **UI & UX Polish:** Cleaner localization and smarter interactions for your plan details.
    *   **License Card Refinements:** Replaced remaining hardcoded labels on the Flippable License Card with fully localized text and disabled clipboard copy interactions when an order ID is unavailable to prevent empty copies.

#### ⌚ Wear OS

*   **Core & Architecture:** Smarter, offline-first verification and more predictable startup navigation.
    *   **Offline App Signature Verification:** Replaced cloud-dependent UI lockouts with instant, local APK signature verification on startup. Tampered installations are still blocked immediately, while legitimate users offline or on unstable networks are never falsely locked out of the app or their cached Plus features.
    *   **Clock Skew Detection & Recovery:** Unified verification state handling to gracefully detect device clock mismatches without wiping cached licenses, providing clear guidance and quick access to system date and time settings when a sync issue is detected.
    *   **Sequenced Startup Gates:** Coordinated app verification, runtime permissions, onboarding, and policy checks into a reliable startup sequence. Subscription and policy screens now wait for active gates to clear before navigating, preventing overlapping prompts.
    *   **Persistent Permission Preferences:** Permission rationale dismissals are now saved persistently across sessions so dismissed prompts do not repeatedly reappear, while keeping onboarding completion cleanly separated from legal policy checks.

*   **UI & UX Polish:** Modernized Wear Compose Material 3 visuals and bezel-safe typography.
    *   **Material 3 Policy Screen:** Migrated the Wear OS policy screen to Wear Compose Material 3, introducing expressive tonal buttons, updated typography, and stabilized list layouts for smoother scrolling on round displays.
    *   **Bezel-Safe Error Layouts:** Upgraded the verification error screen with circular safe-area insets and dynamic text scaling. The layout now adapts automatically across multiple tiers so text clears the top clock and bottom page indicator without clipping or truncating, even at maximum system font sizes.

## Version 1.26.0
*(Released December 10, 2026)*

Welcome to **Version 1.26.0**! This landmark release brings major upgrades to speed, storage, reliability, and the **Pixel Pulse+** experience across both Phone and Wear OS. The app is now **up to 40% smaller** and **up to 30% faster**, while introducing smart auto-expiring notifications and seamless Plus settings restoration.

Under the hood, we have completely modernized our security and background monitoring engines. Your Pixel Pulse+ features now stay reliably unlocked even when offline, 24-hour background monitoring recovers automatically after reboots or microphone interruptions, and Wear OS receives a brand-new Plus experience complete with an interactive 3D license card.

#### 📱 Phone
* **New Additions:** Thoughtful new tools for managing your Pixel Pulse+ settings, keeping notifications clutter-free, and sharing detailed feedback.
  * **Pixel Pulse+ Settings Backup & Restore:** Regaining Pixel Pulse+ access is now effortless. If your one-time Plus purchase is ever interrupted—such as after a refund, chargeback, or switching payment methods—and you return to Plus, you have a 30-day window to manually restore your previously saved Plus settings. A dismissible Settings banner and an interactive restore sheet clearly display your backup's creation date and remaining days, letting you restore or discard your saved setup with a single tap.
  * **Smart Auto-Expiring Notifications:** Keep your notification shade clean and strictly relevant. Proactive health insights and sound exposure alerts now automatically dismiss themselves once they are no longer timely—expiring after 1 hour for environmental exposure warnings, 2 hours for danger alerts, 8 hours for daily routine insights, and 16 hours for long-term trend summaries.
  * **Upgraded Multi-Attachment Feedback Engine:** Reporting an issue or sharing an idea is now faster and smarter. You can attach multiple screenshots or files at once (up to 7 MB total) with a horizontal preview strip, choose from expanded issue categories (including Crashes, Performance, Widgets & Wearables, and Refunds), and get proactive troubleshooting tips before submitting. Diagnostic logs are now streamlined and attached automatically to help resolve issues faster.
  * **Expanded Global Localization:** Added full translations across supported languages for backup restoration flows, purchase diagnostics, app verification prompts, and feedback categories, along with expanded support email localization for Afrikaans, Bengali, Marathi, Albanian, Tamil, Telugu, Urdu, and Indonesian.
* **Performance & Reliability:** Major speed, storage, and background monitoring upgrades for a noticeably snappier, longer-lasting experience.
  * **Up to 30% Faster Cold Starts & Smoother Navigation:** Built-in Baseline Profiles allow Android to pre-compile critical app paths during installation, delivering up to 30% faster launch times and smoother transitions across Meter, History, Exposure, and Settings right from the first run.
  * **Up to 40% Smaller App Footprint & Leaner Storage:** Deep build and resource optimizations shrink the app's download size by up to 40%, while automatic disk cache limits and background task cleanup prevent storage bloat over time.
  * **Seamless Offline Plus Access & Next-Gen Security:** Rebuilt purchase verification and app integrity on a modern, tamper-resistant security foundation with cryptographic offline validation and silent background checks. Your Pixel Pulse+ features—including widgets and background monitoring—stay reliably unlocked even offline, with zero unnecessary battery drain for free-tier users and automatic recovery if verification drops on an unstable connection.
  * **Smarter 24-Hour Background Monitoring & Instant Recovery:** Continuous monitoring is now far more resilient. Following a device reboot or app update, the app immediately prompts you to reactivate monitoring when needed, runs tighter 30-minute health checks to catch stalled services quickly, and automatically probes and resumes tracking as soon as another app releases the microphone.
* **UI & UX Polish:** Cleaner visual identity and clearer troubleshooting feedback across the interface.
  * **Unified App Branding & Adaptive Top Bar:** Introduced the colored Pixel Pulse brand icon across the Meter, History, and Exposure screens with fluid status transitions. On tablets and larger displays, the top bar automatically hides the icon when the navigation rail is visible to keep layouts clean and uncluttered.
  * **Clearer Purchase Restoration Diagnostics:** Replaced generic restoration errors with specific, actionable explanations for network, verification, or unexpected issues so you always know what happened and how to resolve it.
* **Fixes & Stability:** Critical fixes for background battery life, notification deep links, and data safety.
  * **Eliminated 1-Minute Background Microphone Polling:** Resolved an issue where microphone contention or standby states could trigger repeated 1-minute microphone checks in the Android Privacy Dashboard or leave 24-hour exposure tracking stuck in a blocked state. Monitoring now strictly respects your configured interval and recovers gracefully, delivering major battery improvements and uninterrupted coverage.
  * **Dose Limit Notification Deep Link Fix:** Fixed an issue where tapping a "Dose limit exceeded" smart alert opened a blank screen instead of taking you directly to your Noise Budget details.
  * **Plus Screen Animation Polish:** Fixed missing entrance animations on the Welcome Back and Purchase Expired screens for a smoother, more expressive visual flow.
  * **Hardened Data & Log Stability:** Added automatic corruption recovery for saved preferences and strict size caps on internal debug logs to prevent memory issues and ensure long-term stability.

#### ⌚ Wear OS
* **New Additions:** A complete, expressive Pixel Pulse+ experience on your wrist alongside smarter notifications and effortless settings restoration.
  * **On-Watch Pixel Pulse+ Experience:** Introduced dedicated Wear Material 3 welcome and status screens right on your watch—greeting new and returning Plus users with a curated showcase of watch-specific Plus capabilities (Real-Time Meter, Background Monitoring, Smart Insights, Noise Budget, and Ambient Haptics) and offering clear prompts to regain access on your phone if your Plus license is ever refunded or interrupted.
  * **Interactive 3D Flippable License Card:** Added a tactile, 3D-flippable license card to the User Experience screen featuring smooth rotation physics, haptic feedback, and a battery-conscious shimmer effect for Plus users. Flip the card to view your Plus purchase details at a glance.
  * **On-Watch Plus Settings Backup & Restore:** Restore your saved Pixel Pulse+ settings directly from your wrist within a 30-day window after regaining Plus access. A dedicated restore screen displays the backup creation date and remaining days with quick Restore and Discard actions.
  * **Smart Auto-Expiring Notifications:** Keep your notification shade clean and strictly relevant. Proactive health insights and sound exposure alerts now automatically dismiss themselves once they are no longer timely—expiring after 1 hour for environmental exposure warnings, 2 hours for danger alerts, 8 hours for daily routine insights, and 16 hours for long-term trend summaries.
* **Performance & Reliability:** Faster watch launches, optimized wearable storage, rock-solid offline Plus access, and resilient background monitoring.
  * **Up to 30% Faster Cold Starts & Smoother Navigation:** Built-in Baseline Profiles allow Wear OS to pre-compile critical app paths during installation, delivering up to 30% faster launch times and smoother transitions across Meter, History, Exposure, and Settings right from the first run.
  * **Up to 40% Smaller Watch Footprint & Optimized Previews:** Converted all Tile and Widget previews to lightweight WebP format, stripped unused resources, and added automatic background task cleanup to shrink the app by up to 40% and preserve smartwatch storage.
  * **Rock-Solid Offline Plus Access & Companion Sync:** Rebuilt watch entitlement validation with cryptographic offline security so your Pixel Pulse+ features, Tiles, and Complications remain reliably unlocked even when away from your phone. Manual companion syncing is now faster, more dependable, and provides clear localized feedback if your phone is unreachable.
  * **Smarter 24-Hour Background Monitoring & Instant Recovery:** Continuous monitoring is now far more resilient. Following a device reboot or app update, the app immediately prompts you to reactivate monitoring when needed, runs tighter 30-minute health checks to catch stalled services quickly, and automatically probes and resumes tracking as soon as another app releases the microphone.
  * **Latest Platform Compatibility:** Updated Wear OS to target Android SDK 37, keeping the watch app aligned with the latest wearable platform standards.
* **UI & UX Polish:** Expressive Wear Material 3 refinements tailored for circular displays.
  * **Modernized User Experience Screen:** Redesigned the watch's User Experience screen with a state-aware Wear Material 3 Edge Button and fluid status animations during manual Plus syncs.
* **Fixes & Stability:** Critical fixes for watch battery life, notification deep links, and long-term data reliability.
  * **Eliminated 1-Minute Background Microphone Polling:** Resolved an issue where microphone contention or standby states could trigger repeated 1-minute microphone checks in the Android Privacy Dashboard or leave 24-hour exposure tracking stuck in a blocked state. Monitoring now strictly respects your configured interval and recovers gracefully, delivering major battery improvements and uninterrupted coverage.
  * **Dose Limit Notification Deep Link Fix:** Fixed an issue where tapping a "Dose limit exceeded" smart alert opened a blank screen instead of taking you directly to your Noise Budget details.
  * **Hardened Data & Log Stability:** Added automatic corruption recovery for saved preferences and strict size caps on internal debug logs to prevent memory issues and ensure long-term stability.


## Version 1.26.0 Release Candidate 1
*(Released November 25, 2026)*

Welcome to **Version 1.26.0 Release Candidate 1**! This release candidate focuses heavily on under-the-hood performance engineering, resilient 24-hour background monitoring, and build architecture standardization across both mobile and Wear OS.

The highlight of this update is the introduction of **Baseline Profiles** and **Startup Benchmarks** to eliminate first-run jank and accelerate cold start times via Android Runtime (ART) pre-compilation. Alongside this performance boost, we have overhauled our background service health checks and resolved a critical microphone preemption deadlock to ensure uninterrupted exposure tracking after reboots, app updates, or competing audio sessions.

#### 📱 Phone
* **Core & Architecture:** Major build system, performance compilation, and codebase organization upgrades designed to streamline cold starts and standardize Gradle source sets.
  * **Baseline Profiles & Startup Benchmarks:** Introduced the `:baselineprofile` module equipped with `BaselineProfileGenerator` and `StartupBenchmarks` covering cold startup, permission/onboarding dismissal, and core navigation journeys (Meter, History, Exposure, and Settings). Configured `androidx.baselineprofile`, `androidx.profileinstaller`, Macrobenchmark, and UIAutomator in `gradle/libs.versions.toml`, along with `benchmarkRelease` and `nonMinifiedRelease` build variants across `:app`, `:shared`, and `:uicommon`. Generated `baseline-prof.txt` and `startup-prof.txt` profiles are now bundled in release source sets so ART pre-compiles critical code paths during installation, significantly improving cold start speed and reducing initial UI jank.
  * **Baseline Profile Manifest Configuration:** Added a dedicated `AndroidManifest.xml` to the `baselineProfile` module to establish proper configuration for automated baseline profile generation.
  * **Standardized Release Source Sets:** Relocated `AppCheckProvider.kt` from `app/release/java/` to `app/src/release/java/` to align with the standard Android Gradle source set directory layout for release builds.
  * **Settings Screen Refactor:** Renamed `AboutScreen.kt` to `AboutScreenContent.kt` within the `ui.settings.subscreencontent` package to maintain consistent naming conventions across settings sub-screens.
* **Improvements:** Smarter, faster background service supervision to keep continuous monitoring active with minimal downtime.
  * **Instant Reactivation on Boot & Update:** Updated `BootReceiver` to reschedule `ServiceHealthScheduler` and immediately dispatch the reactivation prompt upon `BOOT_COMPLETED` and `MY_PACKAGE_REPLACED` events whenever monitoring is enabled, eliminating long unmonitored gaps after device reboots or app updates.
  * **Tightened Service Health Checks:** Reduced `ServiceHealthScheduler`'s periodic check interval from 2 hours down to 30 minutes using `ExistingPeriodicWorkPolicy.UPDATE` for seamless in-place schedule updates. Updated `ServiceHealthWorker` to notify immediately whenever the monitoring service process is not running, reserving the 30-minute heartbeat staleness check strictly for stalled running instances.
* **Fixes & Stability:** Critical fixes targeting microphone resource contention and OS-level service lifecycle recovery.
  * **Microphone Preemption Deadlock Resolution:** Fixed a critical issue where `AudioRecorderManager` transitioned to `MicState.BLOCKED_BY_OTHER_APP` and stopped observing `AudioRecordingCallback` updates after a higher-priority app preempted the microphone, causing `ContinuousMonitoringService` to skip all subsequent cycles indefinitely. `AudioRecorderManager` now passively transitions `MicState` back to `IDLE` once competing recording sessions end, clears `activeClients` on preemption, and exposes `clearBlockedState()` for clean state resets.
  * **Automated 24h Coverage Recovery:** Enhanced `ContinuousMonitoringService` to probe microphone availability at the start of each cycle and run a bounded exponential backoff loop (15s, 30s, 60s), ensuring monitoring automatically resumes as soon as the microphone is released without leaving gaps in 24-hour exposure coverage.
  * **Safe `START_STICKY` Service Recreation:** Hardened `ContinuousMonitoringService` to safely handle null intents during OS-triggered `START_STICKY` recreations. The service now cancels stale restart prompts upon a successful start and proactively prompts the user if foreground service promotion is denied by the system.

#### ⌚ Wear OS
* **Core & Architecture:** Dedicated Wear OS performance profiling and Gradle source set standardization to ensure snappy launch times on wearable hardware.
  * **Baseline Profiles & Startup Benchmarks:** Introduced the `:wear-baselineprofile` module equipped with `BaselineProfileGenerator` and `StartupBenchmarks` covering cold startup, permission/onboarding dismissal, and core navigation journeys (Meter, History, Exposure, and Settings). Configured `androidx.baselineprofile`, `androidx.profileinstaller`, Macrobenchmark, and UIAutomator in `gradle/libs.versions.toml`, along with `benchmarkRelease` and `nonMinifiedRelease` build variants across `:wear`, `:shared`, and `:uicommon`. Generated `baseline-prof.txt` and `startup-prof.txt` profiles are now bundled in release source sets so ART pre-compiles critical code paths during installation, significantly improving cold start speed and reducing initial UI jank.
  * **Wear Baseline Profile Manifest Configuration:** Added a dedicated `AndroidManifest.xml` to the `wear-baselineprofile` module configuring the watch hardware feature, standalone metadata, the `android.test.runner` library, and a package query for `io.github.fertwbr.pixelpulse`.
  * **Standardized Release Source Sets:** Relocated `WearAppCheckProvider` from `wear/release/` to `wear/src/release/` to align with the standard Gradle Android source set directory structure.
* **Improvements:** Smarter, faster background service supervision to keep continuous monitoring active with minimal downtime on the watch.
  * **Instant Reactivation on Boot & Update:** Updated `BootReceiver` to reschedule `ServiceHealthScheduler` and immediately dispatch the reactivation prompt upon `BOOT_COMPLETED` and `MY_PACKAGE_REPLACED` events whenever monitoring is enabled, eliminating long unmonitored gaps after device reboots or app updates.
  * **Tightened Service Health Checks:** Reduced `ServiceHealthScheduler`'s periodic check interval from 2 hours down to 30 minutes using `ExistingPeriodicWorkPolicy.UPDATE` for seamless in-place schedule updates. Updated `ServiceHealthWorker` to notify immediately whenever the monitoring service process is not running, reserving the 30-minute heartbeat staleness check strictly for stalled running instances.
* **Fixes & Stability:** Critical fixes targeting microphone resource contention and OS-level service lifecycle recovery on Wear OS.
  * **Microphone Preemption Deadlock Resolution:** Fixed a critical issue where `AudioRecorderManager` transitioned to `MicState.BLOCKED_BY_OTHER_APP` and stopped observing `AudioRecordingCallback` updates after a higher-priority app preempted the microphone, causing `ContinuousMonitoringService` to skip all subsequent cycles indefinitely. `AudioRecorderManager` now passively transitions `MicState` back to `IDLE` once competing recording sessions end, clears `activeClients` on preemption, and exposes `clearBlockedState()` for clean state resets.
  * **Automated 24h Coverage Recovery:** Enhanced `ContinuousMonitoringService` to probe microphone availability at the start of each cycle and run a bounded exponential backoff loop (15s, 30s, 60s), ensuring monitoring automatically resumes as soon as the microphone is released without leaving gaps in 24-hour exposure coverage.
  * **Safe `START_STICKY` Service Recreation:** Hardened `ContinuousMonitoringService` to safely handle null intents during OS-triggered `START_STICKY` recreations. The service now cancels stale restart prompts upon a successful start and proactively prompts the user if foreground service promotion is denied by the system.

## Version 1.26.0 Beta 4
*(Released November 15, 2026)*

Version 1.26.0 Beta 4 is a deep under-the-hood engineering release focused on architectural modularity, aggressive APK size reduction, and runtime stability across both Phone and Wear OS. By decomposing the monolithic preferences layer into domain-scoped repositories, switching native C++ linking to static STL, and enforcing strict resource shrinking and cache caps, this update lays a leaner, faster, and more resilient foundation for the upcoming stable release.

#### 📱 Phone
* **Core & Architecture:** Major structural refactoring of the preferences and data layer to improve maintainability, type safety, and crash resilience.
  * **Domain-Scoped Preference Repositories:** Decomposed the monolithic `UserPreferencesRepository` into six focused, single-responsibility repositories: `AppPreferencesRepository`, `SubscriptionPreferencesRepository`, `MeterPreferencesRepository`, `MonitoringPreferencesRepository`, `SyncAndBackupPreferencesRepository`, and `WearPreferencesRepository`. `UserPreferencesRepository` now acts as a pure, backwards-compatible facade with zero breaking changes to existing callers or persisted keys.
  * **Centralized DataStore Safety & Serialization:** Centralized DataStore access in `DataStoreExtensions.kt` with a `ReplaceFileCorruptionHandler` and reusable helpers (`safeData`, `observeValue`, `observeNullableValue`, `observeEnum`, `setValue`). All preference flows now consistently handle `IOException` and safe enum deserialization, eliminating direct `dataStore.data` reads and unguarded `ThemeSetting.valueOf` calls. Cooldown map serialization logic was also extracted into `PreferencesSerializers.kt`.
  * **Package Reorganization & Domain Model Separation:** Relocated `UserPreferencesRepository` to `shared.data.preferences` and moved the `ThemeSetting` enum into its own dedicated file under `shared.domain.model` to cleanly separate domain models from data repository definitions. Updated all module imports and corrected KDoc references (`MeterActionType.Companion.DEFAULT_LAYOUT`).
* **Performance & Build Optimization:** Extensive build-pipeline, native library, and storage optimizations to shrink the APK footprint and prevent unbounded disk growth.
  * **Static Native STL Linking & Dependency Pruning:** Switched native library linking (`pixelpulse-shared`) from `c++_shared` to `c++_static` (`-static-libstdc++`), completely eliminating `libc++_shared.so` across all ABIs. Removed unused `commons-math3`, `coil-compose`, and `firebase-appcheck-debug` dependencies from the shared module so they are no longer transitively bundled.
  * **Centralized Scoped R8 Consumer Rules:** Added `consumer-rules.pro` to the shared module with targeted keep rules for Room database entities, backup models, Moshi JSON types, and shared enums, allowing release builds to inherit precise rules without broad package-wide keep directives.
  * **Resource Shrinking, Locale Filtering & Debug App Check Isolation:** Enabled `isShrinkResources` in release builds, configured `localeFilters` and safe packaging resource excludes in `app/build.gradle.kts`, moved `firebase-appcheck-debug` to `debugImplementation`, and isolated `DebugAppCheckProviderFactory` into the debug source set.
  * **ProGuard Cleanup & Release Log Stripping:** Removed duplicate ProGuard rules in favor of `shared/consumer-rules.pro`, added explicit protection for app enums and OSS Licenses, and configured R8 to strip Timber verbose and debug log calls in release builds.
  * **Coil Disk Cache Cap & WorkManager Pruning:** Implemented `ImageLoaderFactory` in `PixelPulseApplication` to cap Coil's disk cache at 8 MB, automatically trimming oversized caches on existing installs. Added startup pruning for completed WorkManager entries to prevent database bloat and restricted release WorkManager logs to errors only.
  * **Obsolete Asset Removal:** Deleted the unused `img_whats_new_generic.png` drawable resource from the app module.
* **UI & UX Polish:** Fine-tuned visual alignment in the top app bar.
  * **App Brand Icon Scaling:** Lowered `DEFAULT_APP_ICON_SCALE` in `AppBrandIcon` from `1.6f` to `1.25f` so the brand icon aligns cleanly within standard top bar icon bounds.
* **Fixes & Stability:** Hardened file logging to eliminate memory and concurrency risks.
  * **Thread-Safe `FileLogger` with Automatic Tail Trimming:** Enforced a strict 512 KB maximum size on `app_debug_log.txt` with automatic tail truncation down to 256 KB on startup and writes, safely cleaning up oversized logs from older versions without OOM risk. Synchronized all file I/O using a `Mutex` and a thread-safe `DateTimeFormatter`.

#### ⌚ Wear OS
* **Core & Architecture:** Major structural refactoring of the shared preferences and data layer to improve maintainability, type safety, and crash resilience on the watch.
  * **Domain-Scoped Preference Repositories:** Decomposed the monolithic `UserPreferencesRepository` into six focused, single-responsibility repositories: `AppPreferencesRepository`, `SubscriptionPreferencesRepository`, `MeterPreferencesRepository`, `MonitoringPreferencesRepository`, `SyncAndBackupPreferencesRepository`, and `WearPreferencesRepository`. `UserPreferencesRepository` now acts as a pure, backwards-compatible facade with zero breaking changes to existing callers or persisted keys.
  * **Centralized DataStore Safety & Serialization:** Centralized DataStore access in `DataStoreExtensions.kt` with a `ReplaceFileCorruptionHandler` and reusable helpers (`safeData`, `observeValue`, `observeNullableValue`, `observeEnum`, `setValue`). All preference flows now consistently handle `IOException` and safe enum deserialization, eliminating direct `dataStore.data` reads and unguarded `ThemeSetting.valueOf` calls. Cooldown map serialization logic was also extracted into `PreferencesSerializers.kt`.
  * **Package Reorganization & Domain Model Separation:** Relocated `UserPreferencesRepository` to `shared.data.preferences` and moved the `ThemeSetting` enum into its own dedicated file under `shared.domain.model` to cleanly separate domain models from data repository definitions. Updated all module imports and corrected KDoc references (`MeterActionType.Companion.DEFAULT_LAYOUT`).
* **Performance & Build Optimization:** Targeted Wear OS asset compression, build-pipeline tightening, and background database maintenance to minimize watch storage usage.
  * **Static Native STL Linking & Dependency Pruning:** Switched native library linking (`pixelpulse-shared`) from `c++_shared` to `c++_static` (`-static-libstdc++`), completely eliminating `libc++_shared.so` across all ABIs. Removed unused `commons-math3`, `coil-compose`, and `firebase-appcheck-debug` dependencies from the shared module so they are no longer transitively bundled.
  * **Centralized Scoped R8 Consumer Rules:** Added `consumer-rules.pro` to the shared module with targeted keep rules for Room database entities, backup models, Moshi JSON types, and shared enums, allowing release builds to inherit precise rules without broad package-wide keep directives.
  * **WebP Conversion for Tile & Widget Previews:** Migrated all Wear OS tile previews (`tile_preview_budget`, `tile_preview_current`, `tile_preview_history`) and large/small widget previews (current, last, and noise) from PNG to WebP format, significantly reducing APK size and optimizing watch resource storage.
  * **Resource Shrinking, Locale Filtering & Debug App Check Isolation:** Enabled `isShrinkResources` in Wear release builds, configured `localeFilters` and safe packaging resource excludes, moved `firebase-appcheck-debug` to `debugImplementation`, and isolated `DebugAppCheckProviderFactory` into the debug source set.
  * **Startup WorkManager Pruning & Tightened Logging:** Added asynchronous pruning of completed WorkManager entries on Wear OS startup to prevent database growth across updates, and restricted release WorkManager logs to errors only.
* **Fixes & Stability:** Resolved dependency injection, logging, and string resource issues.
  * **Thread-Safe `FileLogger` with Automatic Tail Trimming:** Enforced a strict 512 KB maximum size on `app_debug_log.txt` with automatic tail truncation down to 256 KB on startup and writes, safely cleaning up oversized logs from older versions without OOM risk. Synchronized all file I/O using a `Mutex` and a thread-safe `DateTimeFormatter`.
  * **Hilt Dependency Injection Cleanup:** Removed the stale manual `UserPreferencesRepository` provider in `WearAppModule`, allowing Hilt to construct it automatically via constructor injection with its new domain-scoped preference repositories instead of manually passing `Context`.
  * **Missing String Resource:** Added the `backup_found_label` string resource to Wear OS `strings.xml`.


## Version 1.26.0 Beta 3
*(Released November 10, 2026)*

Version 1.26.0 Beta 3 introduces a complete manual backup and restoration flow for Pixel Pulse+ settings across both Phone and Wear OS, complete with a 30-day post-reactivation retention window. Alongside this user-facing upgrade, we've unified our Plus entitlement architecture around a single cross-platform provider, resolved critical Wear OS JWT synchronization and R8 reflection issues, polished top-bar branding across adaptive layouts, and aligned the Wear OS target SDK with Android SDK 37.

#### 📱 Phone

* **New Additions: Pixel Pulse+ Settings Backup & Restore:** Full manual control over restoring your saved premium preferences when returning to Plus.
  * **30-Day Retention Window:** Added `PlusBackupInfo` and a reactive `backupInfoFlow` in `PlusSettingsBackupManager`, introducing a 30-day post-reactivation restore window, automatic expiration purging, and lifecycle hooks in `SubscriptionLifecycleManager` to trigger the Welcome Back flow whenever a valid backup exists.
  * **Restore Banner & Bottom Sheet:** Added a dismissible `RESTORE_PLUS_BACKUP` banner in Settings (which can be dismissed without deleting the underlying backup) alongside a dedicated restoration entry in `AccountManagementSection` across both compact and expanded `UserExperienceScreen` layouts.
  * **Interactive Restore UI:** Built `RestorePlusBackupBottomSheet`, displaying the backup creation date, remaining retention days, and clear Restore or Discard actions.
  * **Global Localization:** Added complete translations across all supported language locales for backup banners, restoration sheets, expiration countdowns, and action buttons.

* **UI & UX Polish: Unified Branding & Top Bar Architecture:** Cleaner visual identity and reduced UI boilerplate across primary screens.
  * **Adaptive `AppBrandIcon`:** Introduced a colored `AppBrandIcon` with shared sizing and adaptive launcher foreground scaling (`1.6f`) across the top bar and navigation rail. Added `LocalIsNavRailVisible` so `PixelPulseTopBar` automatically suppresses its leading brand icon when the navigation rail is visible on expanded screens, preventing icon duplication.
  * **Smooth Top Bar Transitions:** Refactored `PixelPulseTopBar` slots into dedicated composables with fluid transitions between `TopBarStatusIndicator`, `AppBrandIcon`, and empty leading states, enabling the brand icon across `MeterScreen`, `HistoryListScaffold`, and `ExposureScreen`.
  * **Centralized Status Handling:** Created `AppStatusTopBarGroup` to encapsulate `PixelPulseTopBar`, `rememberUniversalTopBarState`, `StatusModalSheet`, and `BackupProgressSheet`, eliminating duplicated top-bar state boilerplate across core screens.

* **Core & Architecture: Unified `PlusEntitlementProvider`:** Standardized entitlement validation as the single source of truth across the entire app.
  * **Cross-Module Entitlement Interface:** Introduced `PlusEntitlementProvider` in `:shared` exposing `isPlusUserFlow`. Implemented it in `PlusFeatureGuard` (combining online Play Billing with offline RS256 JWT validation) and bound it via Hilt in `AppModule`.
  * **Decoupled Preference Gating:** Removed legacy `IS_PLUS_USER_CACHED` and 30-day grace period checks from `UserPreferencesRepository.backgroundStyleFlow`, delegating premium style gating exclusively to `PlusFeatureGuard` and exposing `plusStatusLastSyncTimestampFlow` directly.
  * **Unified Worker & Sync Consumers:** Migrated `RoutineInsightWorker`, `BootReceiver`, `PlusStatusSyncManager`, `SubscriptionCheckWorker`, and `WearableDataListenerService` to evaluate entitlement state through `PlusEntitlementProvider`.

* **Fixes & Stability: Billing Persistence & JWT Revocation:**
  * **Sync Metadata Ordering:** Fixed an ordering issue in `BillingClientManager.queryPurchases()` so purchase dates, cached states, and JWT revocations are persisted *before* triggering `SubscriptionLifecycleManager`, ensuring Wear OS sync broadcasts always carry up-to-date metadata.
  * **Stale Offline Token Cleanup:** `BillingClientManager` now immediately clears stored JWT tokens when Google Play confirms no active purchase, preventing expired or refunded offline tokens from granting access. Initialized offline state transitions directly through `JwtOfflineValidator`.

#### ⌚ Wear OS

* **New Additions: On-Watch Plus Settings Backup & Restore:** Manage and restore your saved Plus preferences directly from your wrist.
  * **Manual Restore Screen (`RestorePlusBackupScreen`):** Created a dedicated Wear OS screen displaying the backup creation date, remaining retention days in the 30-day window, a primary restore `EdgeButton`, and a secondary discard action.
  * **User Experience Integration:** Registered `Screen.RestorePlusBackup` in `AppDestinations` and `AppNavHost`, injected `SubscriptionLifecycleManager` and `PlusSettingsBackupManager` into `WearSettingsViewModel`, and added a conditional tonal restore button to `UserExperienceScreen` whenever an unexpired backup is available.
  * **Global Localization:** Inherited all new multi-language translations for backup restoration screens, countdowns, and actions from the shared module.

* **Core & Architecture: Unified Entitlements & Uniform Verification:**
  * **Unified `PlusEntitlementProvider`:** Implemented `PlusEntitlementProvider` in `WearPlusFeatureGuard` (backed by offline RS256 JWT validation), bound it via Hilt in `WearAppModule`, and migrated `WearExposureViewModel`, `WearableDataListenerService`, `RoutineInsightWorker`, `BootReceiver`, `NoiseBudgetComplicationService`, `Last24hTileService`, and `NoiseBudgetTileService` to consume it.
  * **Reactive JWT Lifecycle Transitions:** Updated `WearMainViewModel` to observe `wearPlusFeatureGuard.isPlusUserFlow` and trigger `SubscriptionLifecycleManager.onPurchaseStatusChanged()` on Plus state transitions, while modernizing legacy `TimeUnit` delays to Kotlin's `Duration` API.
  * **Uniform Offline App Verification:** Removed debug build bypasses from `checkOfflineAppVerification()` in `WearMainViewModel` so offline installer integrity checks run consistently across all build configurations.

* **Fixes & Stability: Wear JWT Sync & R8 Safety:**
  * **UTF-8 JWT Message Decoding Fix:** Fixed `WearableDataListenerService.onMessageReceived()` to properly decode UTF-8 JWT replies instead of reading a legacy 1-byte boolean payload. Updated `handlePlusStatusUpdate()` to persist `DATA_KEY_SIGNED_TOKEN`, `DATA_KEY_PURCHASE_DATE`, and `plusStatusLastSyncTimestamp`, and cleanly clear them upon Plus revocation.
  * **Removed R8-Unsafe Reflection:** Replaced reflection in `WearSettingsViewModel.lastPlusSyncTimestamp` with the direct `userPreferencesRepository.plusStatusLastSyncTimestampFlow` stream.

* **Build & Dependencies:**
  * **Android SDK 37 Alignment:** Updated Wear OS `targetSdk` from `36` to `37` to align with the mobile module.

## Version 1.26.0 Beta 2
*(Released October 29, 2026)*

Version 1.26.0 Beta 2 focuses on intelligent notification lifecycle management and hardened startup security. This update introduces context-aware expiration timeouts for health and exposure alerts across both platforms, ensuring your notification shade remains clutter-free and strictly relevant by automatically dismissing stale warnings at the OS level based on their severity and category.

Additionally, on the phone side, we have fortified our integrity and security initialization pipeline. By synchronizing Firebase App Check registration during application creation and introducing lifecycle-aware Play Integrity recovery when returning to the foreground, the app now seamlessly recovers from transient verification drops without interrupting your experience.

#### 📱 Phone

* **New Additions**: Intelligent, context-aware lifecycle management for proactive notifications to prevent stale alarms and drawer clutter.
  * **Automatic Notification Expiration Timeouts**: Enhanced `PixelPulseNotificationManager` by updating `showExposureAlert` and `showHealthInsightAlert` to accept a `timeoutMs` parameter and apply Android's native `setTimeoutAfter()` builder configuration. High-priority exposure alerts now default to a 1-hour auto-dismissal window so outdated environmental warnings do not linger after you have left the area.
  * **Context-Aware Alert Evaluation**: Upgraded `HealthAlertEvaluator` with category- and risk-based timeout constants that dynamically calculate expiration durations upon alert dispatch. Danger alerts automatically expire after 2 hours, daily routine insights after 8 hours, and long-term trend summaries after 16 hours, keeping your notification tray timely and actionable.
* **Core & Architecture**: Hardened security token initialization and build configuration updates for the Beta 2 release track.
  * **Synchronous Firebase App Check Initialization**: Refactored `PixelPulseApplication` to execute `initializeFirebaseAppCheck()` synchronously during application creation. This guarantees that the security token provider is fully registered before any early network requests or billing interactions occur, preventing startup race conditions.
  * **Debug Notification Timeout Alignment**: Updated debug notification triggers inside `DebugViewModel` to explicitly pass a 1-hour timeout duration (`1.hours.inWholeMilliseconds`) when invoking test exposure alerts and mock notifications, aligning internal testing tools with the new notification expiration architecture.
* **Fixes & Stability**: Proactive lifecycle recovery mechanisms to resolve transient authentication and integrity check interruptions.
  * **Foreground Play Integrity Recovery**: Resolved an issue where transient network drops could leave the app in an unverified state. Added `retryVerification()` in `PlayIntegrityManager` to reset verification states and request fresh integrity tokens on demand, and injected `AppLifecycleManager` into `MainViewModel` to observe foreground transitions—automatically triggering verification retries and forced purchase queries whenever the app returns to the foreground unverified.

#### ⌚ Wear OS

* **New Additions**: Intelligent, context-aware lifecycle management for proactive notifications to prevent stale alarms and drawer clutter on your wrist.
  * **Automatic Notification Expiration Timeouts**: Enhanced `PixelPulseNotificationManager` by updating `showExposureAlert` and `showHealthInsightAlert` to accept a `timeoutMs` parameter and apply Android's native `setTimeoutAfter()` builder configuration. High-priority exposure alerts now default to a 1-hour auto-dismissal window so outdated environmental warnings do not linger after you have left the area.
  * **Context-Aware Alert Evaluation**: Upgraded `HealthAlertEvaluator` with category- and risk-based timeout constants that dynamically calculate expiration durations upon alert dispatch. Danger alerts automatically expire after 2 hours, daily routine insights after 8 hours, and long-term trend summaries after 16 hours, keeping your notification tray timely and actionable.
* **Fixes & Stability**: Diagnostic notification lifecycle fixes for Wear OS testing workflows.
  * **Wear Debug Notification Expiration Fix**: Fixed an issue in `WearDebugViewModel` where high-priority debug notifications persisted indefinitely on Wear OS devices by explicitly passing a 1-hour expiration timeout (`timeoutMs`) upon dispatch.

## Version 1.26.0 Beta 1
*(Released October 18, 2026)*

Version 1.26.0 Beta 1 introduces a foundational security and architectural overhaul across the entire ecosystem. This release transitions the backend infrastructure from traditional REST APIs to a serverless Firebase architecture protected by Google Play Integrity, Firebase App Check, and local RS256 cryptographic JWT validation. By introducing automated background verification workers and tamper-resistant offline token evaluation, the app now strictly protects premium entitlements and application integrity against unauthorized modifications—all while guaranteeing seamless offline continuity and zero unnecessary battery drain for free-tier users.

Alongside these deep under-the-hood security enhancements, this update brings a complete Pixel Pulse+ subscription lifecycle UI to Wear OS—featuring interactive 3D flippable license cards and dynamic welcome flows—as well as an upgraded, multi-attachment user feedback engine on mobile and critical background microphone polling fixes.

#### 📱 Phone

* **Security & Integrity Architecture**: A complete overhaul of application security, purchase verification, and anti-tampering defenses powered by cryptographic validation and background workers.
  * **Cryptographic Offline JWT Validation (`JwtOfflineValidator`)**: Implemented native RSA (RS256) signature verification using an embedded public key to evaluate backend-signed JSON Web Tokens locally. `PlusFeatureGuard` now bridges transient online billing states with persistent offline bounds via `isSecurelyPlusFlow`, checking the cached token's `validUntil` sliding window timestamp against system time. This physically prevents local state manipulation or piracy while ensuring uninterrupted offline access to premium features like background monitoring and widgets.
  * **Silent Background Token Renewal (`SubscriptionCheckWorker`)**: Introduced a periodic `WorkManager` background task via `SubscriptionCheckScheduler` that executes every 3 days to query Google Play and silently refresh the local JWT token, allowing Plus features to run indefinitely without requiring the user to open the main app. `PixelPulseApplication` reactively observes `isPlusUserFlow` to dynamically enqueue or cancel this worker as entitlements shift—immediately aborting and canceling the schedule if a free user is detected to eliminate unnecessary network and battery drain.
  * **Server-Side Purchase Verification**: Overhauled `BillingClientManager` and introduced `BillingValidationRepository` to replace local billing state trust with strict server-side verification via the `verifyPurchase` Firebase Cloud Function. The client now requires an explicit `isPlus` confirmation and a `signedToken` from the backend before granting entitlements, falling back to `JwtOfflineValidator` when offline. Added a `queryMutex`, a 30-minute `lastPurchaseQueryTimestamp` cache, and an `inMemoryValidatedToken` cache to prevent race conditions, DataStore read locks, and Google Play API rate limits.
  * **Play Integrity & App Verification Enforcement**: Centralized application verification state inside `PlayIntegrityManager` via an observable `isAppVerified` `StateFlow`, propagating it down through `MainViewModel`, `MainActivityUiState`, `AppNavigation`, and `AppNavHost`. Introduced a full-screen `AppVerificationErrorState` composable that intercepts core screens (`MeterScreen`, `ExposureScreen`, `HistoryScreen`) when Play Integrity or installer verification fails, blocking unauthorized access and offering direct actions to open the official Google Play Store, retry verification, or contact support.
  * **Firebase App Check & Anonymous Auth**: Integrated `firebase-appcheck-playintegrity` (and `firebase-appcheck-debug` for development) alongside a new `FirebaseAuthManager` that automatically establishes an anonymous authentication session (`signInAnonymouslyIfNeeded()`) during `PixelPulseApplication.onCreate()`, ensuring every backend request originates from an authenticated, untampered application instance.

* **New Additions**: Major upgrades to the user feedback system, purchase restoration diagnostics, and global localization.
  * **Multi-File Feedback Attachments**: Upgraded `FeedbackUiState`, `FeedbackRepository`, and `FeedbackViewModel` from single-screenshot support to multi-file selection (`List<Uri>`) using the `OpenMultipleDocuments` contract. Added a horizontal `AttachmentListPreview` (`LazyRow` with Coil `AsyncImage` thumbnails) for individual file removal and enforced a cumulative 7MB payload limit with safe toast dispatching via a new `FeedbackUiEvent` shared flow.
  * **Smart Categorized Feedback & Guidance Analysis**: Expanded `FeedbackType` with dedicated variants for `CRASH`, `PERFORMANCE`, `WIDGETS_AND_WEARABLES`, and `REFUND`. Extended `FeedbackUtils.analyzeInputForGuidance` with dynamic keyword triggers (such as detecting GPA order numbers for refund requests or checking attachment counts on crash reports) to display proactive, contextual troubleshooting tips before submission.
  * **Granular Purchase Restoration States**: Replaced the generic restoration error state in `SettingsViewModel` with specific `NETWORK_ERROR`, `VERIFICATION_ERROR`, and `UNKNOWN_ERROR` states mapped directly from `lastValidationErrorCode`. Modularized `RestorePurchasesBottomSheet` into dedicated state composables with distinct icons, tints, and troubleshooting messages.
  * **Expanded Global Localizations**: Added full translations across multiple languages for app verification alerts, purchase restoration errors, and feedback categories. Expanded automated HTML support email templates in `EmailTemplateBuilder` to support Afrikaans (`af`), Bengali (`bn`), Marathi (`mr`), Albanian (`sq`), Tamil (`ta`), Telugu (`te`), Urdu (`ur`), and legacy Indonesian (`in`) locale codes.

* **Core & Architecture**: Serverless backend migration, Wear OS token synchronization, and dependency injection centralization.
  * **Firebase Serverless Migration & CloudFunctionsManager**: Completely purged `Retrofit`, `Moshi`, and direct `ResendApiService` REST integrations in favor of `FirebaseFunctions`. Built a centralized `CloudFunctionsManager` gateway featuring thread-safe `ConcurrentHashMap` endpoint cooldowns (default 30s rate limiting via `RateLimitExceededException`), strict 15-second `withTimeout` bounds, and automatic mapping of `FAILED_PRECONDITION` and `UNAUTHENTICATED` codes to `AppVerificationFailedException`.
  * **Cloud Functions Feedback Dispatch**: Migrated `FeedbackRepository` to dispatch user reports and automated HTML replies through the server-side `sendFeedback` Cloud Function with a 15-second cooldown, removing client-side API keys (`RESEND_API_KEY`) and handling `VERIFICATION_ERROR` states gracefully with an external email client (`ACTION_SENDTO`) fallback.
  * **Cryptographic Wear OS Plus Synchronization**: Upgraded `PlusStatusSyncManager` and `PlusSyncRequestListenerService` from transmitting primitive 1-byte boolean flags to broadcasting full UTF-8 encoded RS256 signed JWT tokens (`DATA_KEY_SIGNED_TOKEN`) and purchase epoch timestamps (`DATA_KEY_PURCHASE_DATE`) over `Dispatchers.IO`. Introduced the `PlusSyncNotifier` domain interface and `SyncModule` to decouple cross-module wearable broadcasts.
  * **Shared Subscription Domain & Hilt Provisioning**: Migrated `SubscriptionLifecycleManager`, `LicenseTier`, and the platform-agnostic `handleSubscriptionNavigation` dispatcher to the `:shared` module, delegating routing in `SubscriptionStatusObserver`. Introduced a global Dagger Hilt `AppModule` to manage singleton instances of `FirebaseAuth`, `FirebaseFunctions`, `BillingClientManager`, and `PlusFeatureGuard`, while reducing the billing initialization fallback timeout from 3.0s to 1.2s for faster app startup.

* **UI & UX Polish**: Layout hierarchy refinements, streamlined debug logging, and modernized email templates.
  * **MeterScreen Scaffold Hoisting**: Hoisted the root `Scaffold` and `PixelPulseTopBar` from `MeterScreenContent` up to `MeterScreen`, collecting `isPlusUser` at the parent level and passing `innerPadding` cleanly down to `MeterLayoutDispatcher` and the permission-denied fallback view.
  * **Simplified Feedback Debug Logging**: Enabled `includeAdvancedLogs` by default in `FeedbackViewModel` and simplified `FeedbackDebugInfoSelector` by removing the hidden long-press toggle interaction (`onLongToggle`), ensuring critical diagnostic data is automatically attached to support tickets. Modularized `FeedbackBottomSheet` and relocated all feedback classes into a clean `ui.feedback` subpackage structure (`data`, `model`, `util`).
  * **Modernized Support Email Templates**: Refactored `EmailTemplateBuilder` with updated CSS typography, refined dark mode contrasts, updated `apps.fertwbr.com` subdomain routing, and new footer navigation links for Download, Beta, and Terms.

* **Fixes & Stability**: Critical fixes for background hardware polling, deep link navigation, and screen transition animations.
  * **Background Microphone 1-Minute Polling Fix**: Resolved a severe bug in the background monitoring service where an aggressive 10-second retry loop (`startFastRetryLoop`) triggered the Android Privacy Dashboard every minute. Fixed a state machine deadlock in `AudioRecorderManager.stopInternal()` where the microphone failed to reset to `IDLE` after a blocked cycle and remained stuck in `BLOCKED_BY_OTHER_APP` during Standby mode. Added an `endedInBlockage` flag to `finalizeMeasurementCycle` to trigger remote fallbacks strictly upon genuine hardware denial, ensuring the service respects user-defined monitoring intervals (e.g., 15 minutes) and dramatically improving battery life.
  * **Dose Exceeded Notification Blank Screen Fix**: Added missing state mapping for the `ITU_H870_SAFE_LISTENING` insight category inside `ExposureDetailViewModel`, resolving an issue where tapping the "Dose limit exceeded" smart alert notification opened a blank screen instead of hydrating the Noise Budget UI.
  * **Subscription Lifecycle Screen Animations**: Fixed entrance animations failing to trigger on `WelcomeBackPlusScreen` and `PurchaseExpiredScreen` by properly updating `animate = true` and `animateEntry = true` inside their respective `LaunchedEffect` blocks, and upgraded `PurchaseExpiredScreen` to use expressive `AnimatedShapeButton` components.

#### ⌚ Wear OS

* **Security & Integrity Architecture**: Offline cryptographic entitlement enforcement, installer verification, and synchronous backend protection tailored for Wear OS.
  * **Offline JWT Feature Guard (`WearPlusFeatureGuard`)**: Implemented a tamper-resistant, offline-first entitlement guard on Wear OS that locally evaluates synchronized RS256 JWT strings using `JwtOfflineValidator`. Replaced raw DataStore preference flows in `WearMainViewModel` and `WearSettingsViewModel` with guarded flows that mathematically verify sliding window constraints—automatically intercepting and downgrading restricted premium configurations on the fly (such as falling back from `DYNAMIC_WAVE` to `FLUID_WAVE` or disabling background monitoring) if a token expires or fails cryptographic validation, completely eliminating reliance on vulnerable real-time node messages.
  * **Watch App Verification & Sideload Protection**: Introduced offline installer package validation in `WearMainViewModel` (`checkOfflineAppVerification`) across all build types and created an adaptive `AppVerificationErrorState` UI with standard and compact watch layouts. Updated `WearMainPager` to intercept navigation and block access to core watch features (Meter, History, Exposure) if installation integrity fails.
  * **Synchronous Firebase App Check & Anonymous Auth**: Configured `WearPixelPulseApplication` to execute `initializeFirebaseAppCheck()` synchronously during `onCreate()` using `PlayIntegrityAppCheckProviderFactory` (and `DebugAppCheckProviderFactory` for debug builds) before any network calls occur, paired with automatic background anonymous session initialization via `FirebaseAuthManager`.

* **New Additions**: Full standalone subscription lifecycle management, interactive 3D license cards, and wearable plan showcases.
  * **Wear OS Subscription Lifecycle Screens**: Introduced dedicated Wear Material 3 screens (`WelcomeNewPlusScreen`, `WelcomeBackPlusScreen`, and `SubscriptionExpiredScreen`) alongside `WearSubscriptionStatusObserver` and new `AppDestinations` routes. The watch now automatically greets new or returning Plus subscribers with a curated showcase of unlocked watch capabilities and notifies users when access expires with quick actions to renew on the companion phone.
  * **Interactive 3D Flippable License Card (`WearFlippableLicenseCard`)**: Created an interactive, 3D-flippable license status card for `UserExperienceScreen` featuring smooth Y-axis rotation physics, camera distance scaling, long-press haptics, and dynamic face visibility checks to prevent text mirroring. The front face displays tier status with marquee text and a dynamic `shimmerEffect` for Plus users, while the back face reveals membership acquisition dates or free-tier summaries.
  * **Wearable Plan Benefit Engine (`WearPlanBenefit`)**: Built a dedicated data model and `getAllWearBenefits()` factory to dynamically structure and localize smartwatch-specific premium features—including Real-Time Meter, Background Monitoring, Smart Insights, Noise Budget, and Ambient Haptics—while filtering out phone-only utilities.

* **Core & Architecture**: Unified preference state streams, hardened companion synchronization, and shared serverless infrastructure.
  * **Consolidated Preference State (`WearPreferencesState`)**: Refactored the entire Wear OS presentation layer (`MainActivity`, `MeterScreen`, `InfoScreen`, `GeneralSettingsScreen`, `PlusLockedScreen`, etc.) and ViewModels (`WearMainViewModel`, `WearSettingsViewModel`) to replace fragmented individual `StateFlow` collectors with a single immutable `WearPreferencesState` stream combined via `combine()`, while exposing direct `lastSyncTimestampFlow` and `lastBackupTimestampFlow` streams for `SyncSettingsScreen`.
  * **Hardened Companion Plus Synchronization**: Overhauled `triggerPlusSync()` in `WearMainViewModel` with active companion node detection, strict 15-second `withTimeout` bounds, and a new `PlusSyncState` machine (`IDLE`, `SYNCING`, `SUCCESS`, error states) backed by `PlusSyncNodeException` to dispatch localized error toasts for unreachable devices, unavailable services, or timeouts.
  * **Firebase Serverless Migration & CloudFunctionsManager**: Completely purged `Retrofit` and `Moshi` in favor of `FirebaseFunctions` and `CloudFunctionsManager`, enforcing 30-second endpoint cooldowns, 15-second network timeouts, and domain-level exception mapping (`AppVerificationFailedException`, `NoConnectivityException`, `RateLimitExceededException`).
  * **Hilt Dependency Injection & Shared Domain**: Introduced `WearAppModule` in `SingletonComponent` to provide singleton instances of `FirebaseAuth`, `FirebaseFunctions`, and `UserPreferencesRepository`, alongside `WearPlusSyncNotifier` as a safe no-op implementation of `PlusSyncNotifier`. Relocated `WearOnboardingMigrator` to `domain.migration` to enforce clean architecture boundaries.

* **UI & UX Polish**: Expressive Wear Compose 3 components, battery-conscious shimmer modifiers, and complete localization.
  * **Modernized UserExperienceScreen & EdgeButton Sync**: Overhauled `UserExperienceScreen` by replacing legacy bottom action chips with a state-aware Wear Compose 3 `EdgeButton` and `SyncStateAnimatedContent`, providing fluid visual transitions between idle, syncing, success, and error states during manual entitlement syncs.
  * **Battery-Optimized Shimmer Modifier (`shimmerEffect`)**: Created a reusable `shimmerEffect` modifier utilizing `rememberInfiniteTransition` and `onGloballyPositioned` for accurate linear gradient scaling across watch components, complete with an `enabled` short-circuit parameter that bypasses animation calculations when inactive to preserve wearable battery life.
  * **Wear OS Subscription Localization**: Added comprehensive multi-language translations for all wearable subscription lifecycle prompts, sync error states, and premium feature descriptions, while removing obsolete string resources (`sync_status_failed`).

* **Fixes & Stability**: Critical fixes for background microphone hardware polling and watch notification deep links.
  * **Background Microphone 1-Minute Polling Fix**: Resolved a severe bug in the background monitoring service where an aggressive 10-second retry loop (`startFastRetryLoop`) triggered the Android Privacy Dashboard every minute. Fixed a state machine deadlock in `AudioRecorderManager.stopInternal()` where the microphone failed to reset to `IDLE` after a blocked cycle and remained stuck in `BLOCKED_BY_OTHER_APP` during Standby mode. Added an `endedInBlockage` flag to `finalizeMeasurementCycle` to trigger remote fallbacks strictly upon genuine hardware denial, ensuring the service respects user-defined monitoring intervals (e.g., 15 minutes) and dramatically improving battery life.
  * **Dose Exceeded Notification Blank Screen Fix**: Added missing state mapping for the `ITU_H870_SAFE_LISTENING` insight category inside `WearExposureDetailViewModel`, ensuring that tapping the safe listening smart alert notification on the watch properly hydrates and renders the noise budget and dose detail screen.

## Version 1.25.3
*(Released October 4, 2026)*

This minor patch resolves formatting issues for health notifications and fixes a visual synchronization bug on the Wear OS calibration screen.

#### 📱 Phone
* **Fixes & Stability: Health Notification Formatting:** Fixed a string formatting bug in the `PeriodicExposureAnalyzer`. High-risk daily exposure alerts now correctly include your peak decibel (`maxDb`) values in the notification text, providing you with exact data when warning you about dangerous sound levels.

#### ⌚ Wear OS
* **Fixes & Stability:**
  * Health Notification Formatting: Fixed a string formatting bug in the `PeriodicExposureAnalyzer`. High-risk daily exposure alerts now correctly include your peak decibel (`maxDb`) values in the notification text, providing you with exact data when warning you about dangerous sound levels.
  * Calibration Slider Synchronization:** Resolved a state-tracking bug on the smartwatch `CalibrationScreen`. The visual slider now properly updates and re-synchronizes its position if your calibration offset changes asynchronously or is reset, ensuring the UI always reflects your true hardware offset.

## Version 1.25.2
*(Released October 4, 2026)*

This hotfix focuses on making the app incredibly resilient against microphone interruptions. We've introduced a robust hardware polling system and entirely new visual states to keep you informed when other apps take control of your device's audio.

#### 📱 Phone
* **New: Smart Microphone Auto-Resume:** Added a highly intelligent background polling engine (`MicrophoneAvailabilityTester`). If an incoming phone call, voice note, or another app temporarily seizes the microphone during a live session, Pixel Pulse will now safely pause, wait patiently, and automatically resume recording the exact moment the hardware is freed—without losing your session data.
* **UI & UX Polish: Blocked Hardware States:** We've completely redesigned the UI for blocked microphone scenarios.
  * The main meter now renders a dynamic `MicBlockedState` empty screen with frosted glass overlays when the hardware is seized, completely suppressing flatlined charts and confusing "zero" readings.
  * Added a contextual "Learn More" troubleshooting link that dynamically routes you directly to the relevant help documentation.
  * Live foreground notifications will now dynamically shift to a neutral gray theme, substitute decibel readings with placeholders (`--`), and offer a manual "Resume" action button.
* **Fixes & Stability: Health Alert Throttling:** We've fine-tuned the `HealthAlertEvaluator` to prevent notification fatigue.
  * Implemented multi-tiered cooldowns: Insights are now governed by a strict 12-hour global cooldown and a 2-day specific category cooldown.
  * These preferences are now synchronized to the database in a single batched transaction for better performance.
* **Fixes & Stability: Deep Link Navigation:** Fixed a routing bug where tapping an exposure alert deep link would fail to parse the `contextTitle`, ensuring you are always dropped into the exact Insight Category you requested.

#### ⌚ Wear OS
* **Fixes & Stability: Microphone Conflict Handling:** The smartwatch now inherits the robust hardware management from the phone.
  * If another watch app (like an assistant or call) blocks the microphone, your recording session will safely pause automatically.
  * Live Wear OS notifications will seamlessly update their titles to reflect the paused state instead of showing frozen decibel data.
* **UI & UX Polish: Adaptive Watch UI:** Introduced the `MicBlockedWearState` composable tailored specifically for circular watch faces.
  * The blocked warning dynamically scales its typography and icons to perfectly fit micro-displays without clipping.
  * Added a new "Learn More" button using `RemoteInteractionHelper` that instantly opens the troubleshooting guide on your paired smartphone with a clean confirmation dialog on your wrist.
* **Under the Hood: Centralized Animation Specs:** Consolidated all Wear OS UI animations (padding, font scaling, entering/exiting readouts) into a unified `MeterAnimationSpecs` engine, ensuring buttery-smooth 60fps transitions during hardware state changes.

## Version 1.25.1
*(Released October 2, 2026)*

This minor hotfix refines the baseline audio calibration offset introduced in the recent update to ensure more accurate out-of-the-box decibel readings.

#### 📱 Phone
* **Fixes & Stability: Acoustic Engine Calibration:** Adjusted the default baseline hardware offset (from 40.0 dB down to 20.0 dB) used during digital-to-SPL (Sound Pressure Level) audio conversions. This fine-tunes the default microphone sensitivity across both mobile and wearable devices, providing a much more accurate baseline reading before any manual user calibration is applied.

#### ⌚ Wear OS
* **Fixes & Stability: Acoustic Engine Calibration:** Adjusted the default baseline hardware offset (from 40.0 dB down to 20.0 dB) used during digital-to-SPL (Sound Pressure Level) audio conversions. This fine-tunes the default microphone sensitivity across both mobile and wearable devices, providing a much more accurate baseline reading before any manual user calibration is applied.

## Version 1.25.0
*(Released October 1, 2026)*

Based on your incredible feedback, we are proud to introduce version 1.25.0—a massive evolution to our core acoustic engine and smart monitoring systems. This stable release focuses on eliminating false positives, accurately representing your real-world exposure, and introducing a brilliant distributed hardware fallback system between your devices. We have also massively improved navigation, allowing both widgets and notifications to seamlessly drop you directly into the data you need.

**Important Note on Recalibration:** Because we have completely overhauled our acoustic physics engine (now upgraded to Engine v2.1) and measurement logic to be more accurate, a quick recalibration of your app is highly recommended. For the most precise results, we suggest calibrating alongside a physical decibel meter if you have one available.

#### 📱 Phone
* **Core & Architecture**: **Proactive Acoustic Engine v2.1:** We have completely refactored the underlying acoustic physics calculation pipeline to ensure absolute precision.
  * **Advanced Calibration Logic**: Introduced a 2.0x Hann window compensation factor and base hardware offsets to map digital audio signals to real-world decibels with much higher fidelity. (Don't forget to recalibrate!)
* **New Additions**: **Distributed Microphone Fallback:** A brand-new hardware management architecture that elegantly handles audio interruptions without skipping a beat.
  * **Reactive Audio Focus**: If another app (like a phone call or voice note) takes priority over the microphone, our service will now gracefully pause, yield the hardware, and display a "Microphone Paused" notification. It will automatically resume monitoring the moment the microphone is free.
* **New Additions**: **Seamless Navigation & Widgets:** Notifications and Glance widgets are now deeply integrated and context-aware.
  * **Precision Routing**: Tapping an exposure alert or interacting with a home screen widget now instantly transports you to the exact exposure chart or session detail you need, completely bypassing the main launch screen.
* **Improvements**: **Smart Alert Configurations:** We've made the alert configuration system much smarter and dynamically responsive to your settings.
  * **Paradox Prevention**: The app now natively calculates valid alert duration limits based on your active monitoring interval, physically preventing you from setting up mathematically impossible alerts.
  * **Fluid UI Forms**: Upgraded the dynamic duration selection sheet with native vertical scrolling for a much smoother experience on all screen sizes.
* **UI & UX Polish**: **Semantic Chart Insights:** Your exposure charts and metrics are now much smarter at identifying true patterns rather than forcing isolated peaks.
  * **Accurate Trend Reporting**: When multiple days or weeks tie for the loudest/quietest periods, the app now semantically groups them using clear labels like "Stable" or "Multiple Periods", always prioritizing the most recent data.
  * **Responsive Typography**: Fixed abrupt text truncation on extreme metric cards, implementing a graceful ellipsis strategy and a scrolling marquee for long localized strings.
* **Fixes & Stability**: **Health Alert Accuracy & Reliability:** Deep under-the-hood fixes to ensure your health notifications are perfectly timed and never cry wolf.
  * **Eliminated False Positives**: Rebuilt the Acoustic Health Report Manager with strict confidence scoring. The app will no longer warn you about severe acoustic fatigue if the system temporarily paused background recording.
  * **Flexible Cooldowns**: Health alerts now respect natural shifts in your daily routine, utilizing intelligent cooldown margins (e.g., 4 hours for acute danger, 16 hours for daily patterns) and separating morning sleep summaries from evening fatigue reports.
  * **Network Stability**: Resolved a silent app freeze (ANR) caused by infinite network timeouts on poor or fluctuating internet connections.

#### ⌚ Wear OS
* **Core & Architecture**: **Proactive Acoustic Engine v2.1:** The smartwatch inherits the massive acoustic physics overhaul from the mobile app for superior measurement precision.
  * **Advanced Calibration Logic**: The new real-world decibel mapping logic and offset calculations are fully active on the Wear OS module.
* **New Additions**: **Distributed Microphone Fallback:** Your watch and phone now work together as a seamless, distributed safety net.
  * **Bidirectional Emergency Sync**: If your phone's microphone becomes blocked by another app, your smartwatch can instantly intercept the emergency state and seamlessly take over continuous monitoring duties to ensure you are never left unprotected.
* **New Additions**: **Seamless Navigation & Widgets:** Notifications and Glance widgets are now deeply integrated and context-aware directly on your wrist.
  * **Precision Routing**: Tapping a background sync notification or interacting with a Glance widget instantly launches the relevant history or exposure log on your smartwatch, processing background intents instantly to keep interactions fast and fluid.
* **Improvements**: **Smart Alert Configurations:** Alert parameters are now fully dynamic on the watch interface.
  * **Auto-Correcting Intervals**: When updating your background monitoring interval directly from your wrist, the watch actively guards against setting paradoxes and automatically adjusts the duration thresholds to remain mathematically viable.
* **UI & UX Polish**: **Semantic Chart Insights:** Complications and rows have been refined to prioritize readability on strict circular displays.
  * **Optimized Circular Displays**: Successfully implemented semantic plateaus. If your exposure patterns are stable, the UI completely bypasses cluttered text wrappers to cleanly display a neutral icon and "Stable" label.
* **Fixes & Stability**: **Health Alert Accuracy & Reliability:** Deep under-the-hood fixes to ensure your on-wrist health notifications are perfectly timed.
  * **Eliminated False Positives**: Benefiting from the shared health report manager, the watch no longer triggers false fatigue warnings during temporarily paused recording states.
  * **Flexible Cooldowns**: Watch alerts now respect natural shifts in your daily routine with the same intelligent cooldown margins applied to the companion device.
  * **Network Stability**: Resolved silent background timeouts that could occur during weak connections to the companion device.

## Version 1.24.0
*(Released September 16, 2026)*

Welcome, we've completely redesigned our audio visualizers from the ground up, introducing gorgeous, physics-driven fluid waves that react organically to your environment.

Under the hood, we've dramatically expanded our audio calibration boundaries to support a wider range of hardware microphones, and entirely re-engineered the synchronization engine between your phone and Wear OS watch to be faster, smarter, and completely frictionless.

#### 📱 Phone

* **New: Visualizer Styles:** Experience a complete visual overhaul with stunning, reactive audio visualizations.
  * Added "Fluid Wave" and "Dynamic Wave" background styles, driven by custom spring physics and Midpoint Quadratic Bézier curves for buttery-smooth, jitter-free rendering.
  * The waveform intelligently collapses to a flat baseline animation when the meter enters an idle or paused state.
  * Added a dedicated preview icon in settings that generates live, animated mock data to help you choose your favorite style.
* **Improvement: Advanced Audio Calibration:** Overhauled the calibration engine to support a wider array of hardware profiles.
  * Expanded the decibel offset range massively to ±50 dB, allowing you to easily compensate for aggressive auto-gain on certain devices.
  * Introduced precision fine-tuning buttons (`-` / `+`) for highly accurate 1.0 dB adjustments.
  * Added an adaptive visual warning banner that alerts you when extreme calibration offsets (±25 dB or higher) risk distorting your maximum readings.
* **Fixes & Stability: Unlocked Background Sync:** Rewrote the synchronization pipeline for flawless phone-to-watch communication.
  * Removed onboarding blockers, allowing the app to silently receive and process watch data in the background before the mobile setup is even finished.
  * Resolved subscription caching conflicts by decoupling Plus status checks from heavy exposure database syncs.
  * Safely migrated the core database to enforce strict unique timestamp indexes, ensuring absolute data integrity without duplicates.
* **UI & UX Polish: Refined Interface:** Structural layouts have been redesigned for a premium feel.
  * Background visualizers now utilize advanced blend modes and alpha gradient masks to seamlessly fade into the app's surface layouts.
  * **"What's New" Screen Overhaul:** The update release notes screen has been completely redesigned and modularized from the ground up.
    * **Adaptive Foldable Layouts:** Through the new `WhatsNewLayoutDispatcher`, the screen now intelligently adapts its layout and feature cards to look perfect on both compact phones and expanded foldable displays.
    * **Confetti Physics & Haptics:** Celebrate new updates with a brand-new `ConfettiExplosion` particle system featuring frame-based physics. This is perfectly synchronized with the `HapticFeedbackManager` to deliver satisfying tactile responses as you interact with the release notes.

#### ⌚ Wear OS

* **New: Visualizer Styles:** Experience a complete visual overhaul with stunning, reactive audio visualizations.
  * Custom-engineered the new visualizers for circular watch displays, featuring bottom-anchored fluid rendering and aggressive orbiting pulse animations.
  * Applied smart radial vignettes and pure black backgrounds to perfectly blend the animations with your OLED watch bezel.
* **Improvement: Advanced Audio Calibration:** Overhauled the calibration engine to support a wider array of hardware profiles.
  * Expanded the decibel offset range up to ±50 dB, allowing you to match your phone's configuration directly from your wrist.
  * Added an intelligent UI warning text in the calibration screen when extreme offsets (±25 dB) are detected.
* **Fixes & Stability: Unlocked Background Sync:** Rewrote the synchronization pipeline for flawless phone-to-watch communication.
  * Processes background configurations, session clears, and delta syncs immediately, regardless of the phone app's initial onboarding state.
  * The watch now correctly receives instant Plus subscription updates, bypassing aggressive Google Play Services caching issues.
  * Fixed a critical issue where the watch was accidentally triggering massive database operations on the phone just to check premium status.
* **UI & UX Polish: Streamlined Sync Settings:** A cleaner, more informative settings experience.
  * Redesigned the sync status screen with a compact, scrolling text summary of your latest sync and backup timestamps.
  * Added intelligent state feedback that temporarily displays success or error messages for exactly 4 seconds after a manual sync attempt, ensuring you never miss a status update.

## Version 1.23.3
*(Released September 8, 2026)*

This update focuses on making the app start significantly faster, dramatically improving the reliability of smartwatch syncing, and raising the bar for the accuracy of our health insights.

#### 📱 Phone
* **Core & Performance: Lightning-Fast Startup:** We deeply optimized the app's startup sequence. By deferring heavy background tasks (like Play Billing checks and update managers) by just a few milliseconds, we completely eliminated skipped frames and freezes, ensuring the app opens buttery-smooth every time.
* **Fixes & Stability: Stricter Health Insights:** We've tightened the rules for the Acoustic Engine. The system now requires significantly higher data confidence thresholds (e.g., more recorded hours) before generating fatigue warnings or daily summaries. This ensures your health reports are always based on solid, reliable data rather than incomplete fragments.
* **UI & UX Polish: Customization Menus:** Upgraded the customization and theme settings with a new fluid carousel selector. The menu now features smooth shape-morphing animations and tactile feedback when previewing and selecting different color palettes.
* **Under the Hood: Architecture & Error Tracking:** Deep architectural improvements transitioning to a fully injected, centralized error-handling system (`PixelPulseErrorHandler`). We also implemented a version-tracking mechanism that automatically invalidates and rebuilds your cached acoustic history whenever our analysis algorithms receive an update.

#### ⌚ Wear OS
* **Fixes & Stability: Instant Plus Sync:** Fixed a frustrating issue where manually syncing your "Plus" subscription status from the watch would sometimes be ignored. The app now forcefully bypasses internal caches and uses a direct, high-speed message to instantly unlock your premium features on the wrist.
* **UI & UX Polish: Theme Studio:** The theme selection screen on the watch has been completely overhauled. Theme icons now feature dynamic shape morphing (smoothly transitioning from circles to rounded squares as you interact with them) and clear checkmark overlays when selected.
* **Under the Hood: Decoupled State & Logging:** Improved navigation performance by internalizing permission states directly into the UI components, and migrated all background tasks to the new centralized error-logging architecture for better crash reporting.

## Version 1.23.2
*(Released August 25, 2026)*

This critical hotfix resolves a severe database memory leak causing app crashes during smartwatch synchronization. It also addresses an issue where the app could freeze on the splash screen when opened on unstable mobile networks, and adds visual polish to the main meter buttons.

#### 📱 Phone
* **Fixes & Stability: Database Out-Of-Memory (OOM) Crash:** Fixed a critical bug where repeated wearable synchronizations were infinitely duplicating exposure records, swelling the internal SQLite database (WAL file) to over 1GB and causing memory crashes.
  * **Auto-Healing:** We introduced a database migration that will automatically detect and safely purge hundreds of thousands of existing duplicates from older databases.
  * **Strict Constraints:** Added strict chronological uniqueness constraints to the database to permanently forbid duplicate entries from ever being saved again.
  * **Safe Cleanup:** Replaced an unsafe file-deletion cleanup mechanism with a graceful SQL checkpoint to prevent uncommitted data loss.
* **Fixes & Stability: Poor Network Startup Freezes:** Resolved a bug where opening the app outdoors on a weak cellular connection would cause it to freeze indefinitely on the splash screen while waiting for Google Play Billing to verify your subscription. The app now enforces a strict 3-second timeout and seamlessly falls back to your locally cached Plus status, allowing you to start measuring immediately.
* **UI & UX Polish: Fluid Meter Buttons:** Completely rewrote the animation logic for the main recording controls. When toggling between the idle and recording states, the secondary action buttons now slide and expand into view using a buttery-smooth, weight-based transition rather than a sudden, jerky snap.

#### ⌚ Wear OS
* **Fixes & Stability: Storage & Sync Reliability:** Applied the exact same robust database uniqueness constraints and auto-healing migration to the smartwatch engine. This prevents duplicate exposure entries from silently consuming your watch's internal storage capacity during background synchronization loops.

## Version 1.23.1
*(Released August 20, 2026)*

This minor update focuses on enhancing the backup summary experience, polishing button animations across the app, and improving the reliability of the live background monitoring service.

#### 📱 Phone
* **UI & UX Polish: Expressive Button Animations:** We've introduced a fluid, "squishy" animation system to our primary button groups (like the meter controls and audio player). When you press a button, it elegantly expands while its neighboring buttons subtly contract, providing a much more tactile and responsive feel.
* **UI & UX Polish: Detailed Backup Summaries:** The backup and restore completion screen has been completely redesigned. It now features a cleaner, vertical layout that prominently displays crucial metadata, including the exact date range of your data, the final file size, the operation duration, and specific counts for any skipped duplicates or corrupted items.
* **UI & UX Polish: Acoustic Fatigue Chart:** Upgraded the Acoustic Fatigue history chart to feature smooth, cubic Bézier curves instead of rigid lines, complete with a new gradient fill and a polished, pill-shaped selection highlight.
* **Fixes & Stability: Live Monitoring Optimization:** Refactored the `LiveExposureService` to capture decibel readings more efficiently. We replaced periodic polling with a continuous flow collector and added a secondary rate accumulator. This ensures your data is saved accurately according to your chosen update interval while drastically reducing unnecessary notification updates (capped at 1 per second) to save battery life.
* **Under the Hood: Database & Logging:** Implemented an emergency Write-Ahead Log (WAL) cleanup mechanism during database initialization to prevent uncontrolled file size growth, and integrated comprehensive `FileLogger` audit trails for all background backup operations.

#### ⌚ Wear OS
* **UI & UX Polish: Expressive Button Animations:** The smartwatch app inherits the same fluid button animations as the phone, applied directly to the recording and session playback controls for a more interactive wrist experience.
* **Fixes & Stability: Dedicated Policy Screen:** Migrated the privacy policy and terms acceptance flow from a brittle modal dialog to a robust, full-screen navigation destination utilizing modern Material 3 components.
* **Under the Hood: Error Handling & Theme Refinement:** Standardized error reporting across ViewModels by replacing silent failures with a centralized file logger, and optimized the AMOLED theme palette to use pure black backgrounds for improved battery efficiency.

## Version 1.23.0
*(Released August 16, 2026)*

Version 1.23.0 brings a massive architectural overhaul to Pixel Pulse, introducing the centralized `AcousticAnalysisEngine` for blazing-fast metric processing, fully customized meter background styles for Wear OS, and robust SQL-backed pagination across the Recycle Bin to completely eliminate memory crashes.

#### 📱 Phone
* **Core & Performance: Acoustic Analysis Engine:**
  * Introduced the centralized `AcousticAnalysisEngine` to handle heavy data processing, historical caching (up to 90 days), and metric aggregation in a global singleton state flow.
  * Migrated both the mobile and watch exposure view models to consume this unified state, completely eliminating redundant database queries and freezing during UI navigation between dashboards and detail screens.
  * Implemented a "Midnight Shifter" mechanism that reactively recalculates 24-hour and 90-day rolling boundaries precisely at midnight when the app stays open.
* **Core & Performance: SQL-Backed Recycle Bin & Infinite Scroll:**
  * Refactored the Recycle Bin management from memory-heavy processing to a two-step, SQL-driven pagination architecture (`getPagedTrashedExposureGroups`).
  * Added infinite scrolling pagination to safely handle massive datasets, preventing Out-Of-Memory (OOM) exceptions and UI frame drops when managing thousands of deleted entries.
  * Tied historical caching and UI state updates to a new reactive `historyInvalidationEvent` flow triggered by trash clearing, data restoration, and imports.
* **UI & UX Polish: Debug & Clipboard Upgrades:**
  * Modernized clipboard integration in the Debug settings using the new coroutine-based `LocalClipboard` API with structured `ClipData` summaries.
  * Included a brand-new promotional screenshot (`pixel_compass_screenshot_8.png`) into the `PixelCompassBannerSheet` preview collection.

#### ⌚ Wear OS
* **New: Selectable Meter Background Styles & Dedicated Screen:**
  * Introduced a brand-new paginated `BackgroundSelectionScreen` utilizing a `HorizontalPager` with real-time animated previews, smooth scaling, and opacity transitions.
  * Added support for three distinct, selectable meter background styles: `LEGACY`, `FLUID_WAVE` (flowing radial gradients), and `DYNAMIC_WAVE` (organic multi-layer sine wave animations).
  * Implemented dynamic animation speed control and theme integration using `MaterialTheme.colorScheme` across the new background renderers.
* **UI & UX Polish: Optimized Pagers & Smooth Transitions:**
  * Optimized scrolling performance on the background selection pager by deferring transformation calculations directly to the `graphicsLayer` drawing phase, eliminating unnecessary recompositions.
  * Replaced the complex animated entry with a clean 400ms `Crossfade` animation for loading states on exposure detail screens.
* **Fixes & Stability: Lifecycle & Surface Upgrades:**
  * Migrated wear settings and sync management out of the main view model into a specialized `WearSettingsViewModel`, ensuring precise state observation for premium background tier validation.
  * Modernized activity transitions (`finishWithoutAnimation`) to support Android 14+ API standards, preventing deprecation warnings.
  * Hardened background synchronization and quick measurement error handling using centralized error handlers and application-context bindings for tile/complication/widget update receivers.

## Version 1.22.6
*(Released August 10, 2026)*

This release brings massive architectural improvements to Pixel Pulse, introducing  Glance Widgets for Wear OS(7), critical fixes to acoustic recovery accuracy, and butter-smooth layout animations for foldable devices and tablets.

#### 📱 Phone
* **UI & UX Polish: Animated Navigation & Foldable Support:**
  * **Adaptive Rail:** The side navigation rail on large screens now dynamically adapts to your screen height, surfacing extra tools like the Recycle Bin and Help sections when space permits.
  * **Expressive Icons:** Added playful, high-quality "Tilting" and "Flipping" 3D animations to navigation icons for a more tactile interface.
  * **Responsive Detail Cards:** Detail and insight cards now intelligently adapt their layout, seamlessly switching between vertical stacks and horizontal rows to perfectly fit foldable screens and tablets.
* **Fixes & Stability: Acoustic Recovery Accuracy:**
  * Resolved a critical data bias where unmonitored time was falsely interpreted by the system as "perfectly quiet" recovery time.
  * The Acoustic Health engine now requires a minimum 70% daily data confidence score before evaluating your recovery, ensuring your health alerts are strictly based on real, tracked exposure.
  * Fully integrated the **ITU H.870 Safe Listening** standard into the noise budget dashboard.
* **Fixes & Stability: Cold Start ANR Prevention:** Fixed a severe application freeze (ANR) that occurred on fresh installations. Previously, if a paired watch flooded the phone with background noise data before the initial setup was complete, the app would crash. A new "Onboarding Gatekeeper" now safely queues this data until you're ready.
* **Core & Performance: Infinite Recycle Bin & SQLite Fixes:**
  * **Infinite Scroll:** The Recycle Bin now features infinite scrolling pagination, handling massive datasets smoothly without freezing the UI.
  * **Crash Prevention:** Resolved a deep database crash (`SQLiteException: too many SQL variables`) that triggered when attempting to restore or permanently delete thousands of exposure entries at once. Operations are now safely batched.
* **Under the Hood: God Class Dismantling:** We completely dismantled the massive `AcousticHealthAnalyzer` and `ExposureCalculator` engines into specialized, highly efficient processors. This heavily optimizes background charting and trend analysis.

#### ⌚ Wear OS
* **New: Native Glance Widgets (Wear OS 7+):** We've introduced modern, Glance-based widgets for your smartwatch! You can now pin responsive, Material 3 widgets to your watch face to track:
  * **Current DB:** Real-time decibel monitoring.
  * **Last 24h:** A sleek bar chart of your recent exposure history.
  * **Noise Budget:** Your weekly ITU/WHO safe listening progress.
* **Fixes & Stability: Infinite Trash & SQLite Protection:** Just like the phone, the smartwatch Recycle Bin now features infinite pagination and batched database operations to prevent out-of-memory crashes when managing large amounts of deleted data.
* **Fixes & Stability: Soft-Delete Parity:** Fixed a bug where tapping "Delete All" on the watch permanently wiped data, bypassing the recycle bin. Wear OS now respects the unified soft-delete architecture.

## Version 1.22.5
*(Released August 4, 2026)*

This update focuses on delivering a significantly improved account management experience, beautifully responsive layouts for tablets and foldable devices, and a ton of UI polish across the entire app.

#### 📱 Phone
* **New: Account Management & Plan Comparison:** We've introduced a dedicated Account Management section to easily check your license status and purchase history. Exploring premium features is now clearer than ever with a brand-new tabular Plan Comparison bottom sheet to contrast Free vs. Plus benefits.
* **UI & UX Polish: Responsive Layouts:** Deep optimizations for tablets, foldables, and landscape orientations. The Features and User Experience screens now utilize custom expanded layouts to beautifully fill larger screens, while the onboarding screens dynamically scale to look perfect on smaller devices.
* **UI & UX Polish: The License Card & Menus:** The interactive Premium License Card has been completely overhauled. It now features smoother flip animations, refined iconography, and a handy new tap-to-copy action for your Order ID. We've also added a collapsible top bar to the User Experience screen for a cleaner scrolling experience.
* **UI & UX Polish: Onboarding Flow:** We've streamlined the backup restoration process by cleaning up redundant buttons. The primary navigation button during onboarding now features a slick, animated transition that smoothly morphs from a forward arrow into a checkmark as you reach the final step.
* **Fixes & Stability: Billing & Localization:** Added a graceful error banner to handle situations where the Google Play Store is temporarily unavailable or product lists fail to load. We also rolled out a massive localization update, adding full translations for the new account management and billing screens across 20+ languages.
* **Under the Hood: Architecture & Cleanup:** A massive structural cleanup! We modularized the monolithic `FeaturesScreen` and `UserExperienceScreen` into lightweight, reusable components, optimized our window inset logic for better edge-to-edge drawing, and aggressively pruned old, unused translation strings to keep the app size optimized.

## Version 1.22.4
*(Released July 31, 2026)*

This hotfix update focuses on improving the reliability of the automatic monitoring mode, resolving a critical sensor bug, and giving you more manual control over device synchronization. We've also completely revamped the initial setup experience and significantly boosted backup performance.

#### 📱 Phone
* **New: Multi-Step Setup Wizard:** We've replaced the old activation menu with a comprehensive 4-step wizard. It gracefully guides you through configuring monitoring sources, smart alert thresholds, and daily routines, complete with native layout support for tablets and landscape orientation.
* **New: Sync Devices Action & Status:** We've introduced a secondary "Sync Devices" button directly on the persistent foreground notification. This acts as a quick escape hatch to manually ping connected devices if the state loop ever freezes (visible only in "Automatic" mode). The notification now also provides real-time visual feedback for synchronization states (Syncing, Success, Failure).
* **Fixes & Stability: Off-Body Sensor Accuracy:** Resolved a critical logic bug where the low-latency off-body sensor was returning inverted values. This issue previously caused the app to falsely believe you took the device off, accidentally triggering the automatic fallback mode even when it was still being worn.
* **UI & UX Polish: Backup Feedback:** The backup and restore screen now gracefully handles indeterminate progress states when the total item count is unknown, ensuring you're never stuck looking at a broken progress bar.
* **Core & Performance: Backups & Data Filtering:** Upgraded the backup engine to a new V2 schema using robust AES-CBC encryption. We also implemented ID-based pagination and binary search algorithms, drastically speeding up data filtering, chart generation, and large backup exports.
* **Core & Performance: Under the Hood:** Upgraded internal background timers and timeout checks to use the modern Kotlin Duration API for better precision and stability.

#### ⌚ Wear OS
* **New: Sync Devices Action:** We've introduced a secondary "Sync Devices" button directly on the persistent foreground notification. This button acts as a quick escape hatch to manually ping connected devices if the state loop ever freezes. It intelligently hides itself and only appears when your Monitoring Mode is set to "Automatic".
* **Fixes & Stability: Tiles & Complications:** Re-engineered how Watch Tiles and Complications fetch data. They now pull from an optimized, fast-access repository and update immediately and reliably right after a data sync with your phone.
* **Fixes & Stability: Off-Body Sensor Accuracy:** Resolved a critical logic bug where the low-latency off-body sensor was returning inverted values. This issue previously caused the app to falsely believe you took the device off, accidentally triggering the automatic fallback mode even when it was still being worn.
* **Core & Performance: Instant Settings UI:** The Wear OS settings screen now loads instantly by isolating the configuration state from heavy background exposure analysis.
* **Core & Performance: Connection & Under the Hood:** Added a smart "wake-up ping" to ensure the watch communicates properly during automatic fallback mode, increased the connection timeout window for better stability, and upgraded background timers to use the modern Kotlin Duration API.

## Version 1.22.3
*(Released July 28, 2026)*

This minor update focuses on polishing the initial onboarding experience, fixing logic bugs related to our legal policy prompts, and implementing structural improvements under the hood for a smoother overall experience.

#### 📱 Phone
* **Fixes & Stability: Policy Update Prompts:** We resolved a logic bug where brand-new users were immediately greeted with a "Policies Updated" dialog on their first launch. The app now correctly recognizes new installations and gracefully handles policy acceptance silently during the initial onboarding flow.
* **UI & UX Polish: Onboarding Transparency:** We've updated the footer on the initial onboarding screen to explicitly include a direct link to our Privacy Policy alongside the Terms of Use, ensuring full transparency from the moment you open the app. We also applied typography fixes to ensure spacing around these links looks perfect across all supported languages.
* **Under the Hood: Architecture:** Completely refactored the legal policy state engine. Policy management has been decoupled into a dedicated `LegalPolicyViewModel`, making the core app architecture cleaner and more efficient.

#### ⌚ Wear OS
* **Fixes & Stability: Shared Architecture Sync:** The smartwatch module has been updated to version 1.22.3 to maintain parity with the phone's new shared policy validation logic, ensuring a stable and crash-free experience across both devices.

## Version 1.22.2
*(Released July 25, 2026)*

This update focuses heavily on strengthening app security, streamlining the core navigation architecture, and delivering crucial stability fixes for the background recording services across both your phone and smartwatch.

#### 📱 Phone
* **Security: Google Play Integrity:** We've integrated the Google Play Integrity API deeply into the app's initialization and purchase flows. This ensures a secure, trusted environment for all active sessions and subscription validations.
* **Fixes & Stability: Recording Service:** Fortified the background recording engine with advanced error handling and strict API compatibility checks to prevent edge-case crashes when the service starts or stops.
* **UI & UX Polish: Snackbar Redesign:** In-app pop-up messages (snackbars) have been visually refreshed with softer rounded corners, modern Material 3 contrast colors, and adjusted padding to ensure they never overlap with your bottom navigation bar.
* **Under the Hood: Architecture & Routing:**
  * Completely refactored our core navigation code, extracting the `AppNavHost` and centralizing all bottom navigation and navigation rail items into a unified model.
  * Modularized `MainActivity`, delegating all complex deep link routing and intent handling to a dedicated `MainIntentHandler`.
  * Updated our internal build environment (Compile SDK 37) and migrated the Open Source Software (OSS) licenses screen to the modern v2 implementation.

#### ⌚ Wear OS
* **Fixes & Stability: Bulletproof Recording Transitions:** We've heavily hardened the Wear OS `RecordingService`. Foreground transitions are now wrapped in safe fallback logic, ensuring the service gracefully shuts down instead of crashing if a sudden lifecycle error occurs.
* **Fixes & Stability: Notification Permissions:** Resolved a potential crash on older smartwatches by ensuring the notification permission screen strictly targets supported devices (Android 13 / API 33+).
* **Fixes & Stability: Button Debouncing:** Added a smart 500ms "debounce" delay to all animated buttons, preventing accidental rapid double-taps when interacting with the watch.
* **UI & UX Polish: Fluid Pager Animations:** Rewrote the animation math for the `WearExpressivePagerIndicator` using native Compose state helpers. Transitions when swiping between pages are now noticeably smoother.
* **UI & UX Polish: Contextual Locale Formatting:** The `InfoScreen` and `BudgetBreakdownRow` now smartly read your active screen layout configuration, ensuring all hours, numbers, and calibration offsets format perfectly to your specific regional settings.
* **Localization:** Cleaned up specific pluralization strings and typography rules for our Indonesian, Canadian French, and Dutch users.

## Version 1.22.1
*(Released July 11, 2026)*

Following the major acoustic engine and onboarding upgrades in 1.22.0, this follow-up patch focuses entirely on global accessibility and underlying codebase stability. We have massively expanded our language support across both devices and resolved critical string formatting and manifest build issues.

#### 📱 Phone
* **Global Localization: Expanded i18n Support:** A massive expansion of localized string resources to bring the complete v1.21.0 and v1.22.0 feature sets to millions of new users.
  * **New Languages:** Full localization support added for Dutch, Swedish, Simplified & Traditional Chinese, Indonesian, Czech, Greek, Filipino, and regional variants like French (Canada) and English (Australia, Canada, India).
  * **Complete Feature Parity:** All core features—including true background recording, smart health alerts, the comprehensive recycle bin, and V2 sync—are now fully translated across these new locales.
* **Fixes & Stability: Codebase Maintenance:**
  * **String Formatting Crash Fix:** Resolved an AAPT2 build error by strictly enforcing positional format specifiers (e.g., `%1$.1f`) across all localized strings. This ensures dynamic variables can be safely reordered by translators without causing formatting crashes in the app.

#### ⌚ Wear OS
* **Global Localization: Expanded i18n Support:** The smartwatch experience is now fully accessible in all newly supported languages.
  * **Wrist Parity:** Complete translations provided for the main noise meter, historical exposure graphs, health insights, and watch-specific settings across 12+ new locales.
  * **Update Highlights:** Wear OS specific UI release notes (covering the compact chip style, marquee text, and animated permission layers) have been fully localized for international users.

## Version 1.22.0
*(Released June 23, 2026)*

Welcome to Pixel Pulse 1.22.0. This update introduces profound enhancements to our acoustic analysis engine, specifically integrating global safety standards directly into your health dashboard. Alongside this, we have completely overhauled the app's onboarding experience, introducing a highly expressive, hardware-accelerated introductory flow that now includes seamless backup restoration for returning users.

#### 📱 Phone
* **New: ITU-T H.870 Safe Listening Standard:** We have integrated the World Health Organization and ITU's global standard for safe listening devices.
  * **Weekly Dose Limit:** The `AcousticHealthReportManager` now actively calculates your cumulative weekly sound dose against the ITU-T H.870 standard (based on a reference of 80dB for 40 hours per week).
  * **Depletion Rate Analysis:** A new smart analyzer (`analyzeItuDoseDepletionRate`) monitors your exposure over rolling 48-hour periods. If your weekly allowance is depleting too rapidly due to acute exposure, you will receive immediate, actionable insights to protect your hearing.
  * **Global Translations:** All new safe-listening insights (danger, warning, excellent, and normal states) are fully translated into all supported languages.
* **New: Seamless Backup Restoration:** Returning users can now pick up exactly where they left off directly from the initial setup.
  * **Onboarding Integration:** A dedicated restore step has been wired into the new welcome flow. You can now securely import previous backups using the native document picker before ever reaching the main dashboard.
  * **Expressive Material 3 UI:** The restoration process features an intelligent status dashboard, equipped with the new experimental `LinearWavyProgressIndicator`, delivering a fluid, highly modern visual experience while your data is processed.
  * **Smart State Handling:** The flow elegantly manages all background states (preparing, progress, success, and error handling) and seamlessly integrates necessary notification permission requests for a frictionless setup.
* **UI & UX Polish: Next-Generation Onboarding:** Completely redesigned the initial setup experience for new users.
  * **Responsive Architecture:** The welcome flow has been rebuilt from the ground up to intelligently adapt to your device, featuring bespoke layouts for portrait, landscape, and tablets (`LocalWindowInfo`).
  * **Hardware-Accelerated Visuals:** Introduced stunning new graphics, including a fluid `SoundWavePulse` background, an asymmetrical floating permission cluster, and an animated mock recording sequence (complete with typing and playback animations) to demonstrate core features.
  * **Swipe Dynamics:** Replaced static page transitions with custom `graphicsLayer` transforms, creating buttery-smooth translation, scaling, and rotation effects as you swipe through the expanded 6-page onboarding carousel.
* **Core & Performance: Acoustic Math Refinements:** * **Interval-Aware Budgets:** Fixed a calculation error where the weekly noise budget was not accounting for your specific background monitoring interval. The engine now safely retrieves your interval preference to accurately weight noise budget progress.
  * **Codebase Modernization:** Significant cleanup across the codebase, modernizing Kotlin iteration idioms (`DayPeriod.entries`), streamlining `ExposureDetailViewModel` state management, and optimizing the `ExposureCalculator`.

#### ⌚ Wear OS
* **New: ITU-T H.870 Safe Listening Standard (Shared):** The smartwatch engine perfectly mirrors the phone's new health standards.
  * **Wrist Insights:** The new safe-listening health insights are seamlessly integrated into the smartwatch dashboard and `ExposureDetailScreen`, utilizing the sleek `DonutLarge` iconography for immediate recognition.
* **Core & Performance: Acoustic Math Refinements (Shared):**
  * **Interval-Aware Budgets:** Just like the mobile client, the Wear OS `WearExposureViewModel` now strictly applies your monitoring interval when evaluating your weekly noise budget limits on your wrist.

## Version 1.21.1
*(Released June 11, 2026)*
 
Building on the major architectural updates of 1.21.0, this minor patch refines our acoustic exposure logic. We have globally standardized the Time-Weighted Average (TWA) calculations across both devices and introduced new developer testing tools to ensure perfect data parity.

#### 📱 Phone
* **Core & Performance: Standardized Time-Weighted Averages:** We have unified how the `ExposureCalculator` handles time across all dashboards and analytics.
  * **Sampling Interval Integration:** The engine now strictly requires the active `intervalMinutes` (e.g., your configured monitoring interval) when calculating any daily, weekly, monthly, or sleep data aggregation.
  * **TWA Enforcement:** Replaced internal averaging functions with the centralized `ExposureTimeMath.calculateTimeWeightedAverage`. This aligns all app calculations precisely with WHO (World Health Organization) Time-Weighted Average standards, ensuring that data points are appropriately weighted by the duration of the sample interval.
  * **Peak Analysis Refinement:** Weekly peak metrics now derive directly from pre-aggregated daily averages rather than raw individual entries, smoothing out erratic outliers.
* **Core & Performance: Validated Data Retrieval:** Hardened the analysis pipeline against corrupted or soft-deleted data.
  * **Database Validation:** Introduced `getValidEntriesBetween()` to both the DAO and Repository layers. All dashboard and insight analyzers now exclusively query validated entries, ensuring soft-deleted items (in the Recycle Bin) are never included in your health metrics.
  * **Peak Health Insights:** Split daily peak analysis within the `AcousticHealthAnalyzer` into distinct danger (≥ 100dB) and warning (≥ 85dB) insights, rather than blending them with average-based checks.
* **Fixes & Stability: Debug & Diagnostic Tools:** Enhanced the internal debugging suite for developers.
  * **Structured Analysis Reports:** Introduced a new UI in the Debug settings to generate structured `AnalysisReport`s. Developers can now run on-demand analyses for specific insight categories, view raw data summaries, and copy structured report sections directly to the clipboard.
  * **Debug Data Grouping:** Simplified debug output by grouping raw entry data points by calendar day ("YYYY-MM-DD: HH:mm=level"), making it significantly easier to trace daily exposure behaviors.

#### ⌚ Wear OS
* **Core & Performance: Parity with Mobile Averages (Shared):** The smartwatch engine perfectly mirrors the TWA updates on the phone.
  * **Interval-Aware Calculations:** `WearExposureDetailViewModel` and `WearExposureViewModel` now actively listen to the `intervalFlow` and pipe `intervalMinutes` into all local calculations (heatmaps, habit consistency, loudest/quietest periods, long-term trends). This guarantees your wrist data is mathematically identical to the mobile client.
  * **Weekly Peaks:** Like the phone, the smartwatch now computes weekly peaks from pre-aggregated daily results rather than raw entries.

## Version 1.21.0
*(Released June 08, 2026)*

We have completely revolutionized how the app operates in the background, introduced professional-grade data management, and fundamentally upgraded our core acoustic engine for unprecedented accuracy.

By synthesizing dozens of beta iterations, this stable release delivers seamless true-background recording, an intelligent routine-based health alert system, and a lightning-fast V2 synchronization pipeline. Your dashboards are now smarter, faster, and powered by highly optimized background workers, setting a new standard for mobile acoustic tracking.

#### 📱 Phone
* **New: True Background Recording:** Never miss a moment with our resilient new recording engine.
  * **Uninterrupted Measurement:** Live recording now utilizes an optimized foreground service. If you exit the app, it seamlessly continues measuring your audio exposure in the background with zero data loss.
  * **Interactive Notifications:** Control your sessions directly from your notification tray. Securely "Save" or "Stop" recordings without opening the app.
  * **Dynamic Decibel Coloring:** Notification backgrounds now feature dynamic ARGB coloring that fluidly shifts based on live decibel levels.
  * **Samsung Expanded UI:** We built tailored, highly optimized expanded notification layouts specifically for Samsung devices, ensuring native alignment and perfect rendering.
* **New Engine: Smart Health Alerts & Background Processing:** An autonomous intelligence engine that works for you.
  * **RoutineInsightWorker & Scheduler:** A powerful new background worker actively evaluates your daily acoustic routines (like sleep or work patterns) to dispatch contextual health insights.
  * **HealthAlertEvaluator:** To prevent notification fatigue, this dedicated evaluator enforces strict smart cooldowns (e.g., 24 hours for general warnings), ensuring you only receive alerts that truly matter.
  * **Deep Linked Notifications:** Tapping a smart health alert now routes you directly into the specific analytical views and historical charts relevant to that insight.
* **New: Comprehensive Recycle Bin:** Total control over your data lifecycle.
  * **Data Recovery:** Soft-deleted sessions and exposures now land in a fully-featured Recycle Bin where they can be reviewed, safely restored, or permanently deleted.
  * **Automated Retention:** Set intelligent auto-delete policies that clean up your trash automatically in the background.
* **New: Pixel Pulse Notification Manager:** A completely unified alert system.
  * **Unified Engine:** All notifications across the app are now routed through a single, centralized manager, heavily optimizing system resources.
  * **NotificationSettingsContent:** A brand new granular settings hub allows you to independently toggle specific alert categories and background permissions.
* **Core: Next-Generation Backup Engine:**
  * **Multitasking Backups:** Manual imports and exports have been upgraded to run as memory-safe background workers. You can now navigate away while transferring years of data.
  * **Platform Optimization:** Rebuilt using streaming JSON with intelligent batching to completely eradicate memory crashes during massive exports.
* **Core & Performance: Under the Hood Architecture:**
  * **Android SDK 37 Upgrade:** The entire project has been upgraded to compile and target Android SDK 37, pushing the app to the cutting edge of Android OS performance.
  * **TopBarViewModel:** Centralized all top-bar UI states (like live backups and battery banners) into a single optimized ViewModel to reduce redundant background processing.
  * **RecordingState Enum:** Replaced legacy boolean toggles with a robust, lifecycle-aware state machine, ensuring the engine perfectly syncs with UI controls.
  * **Core & Performance: V2 Sync Architecture:** Deployed a blazing-fast, bidirectional inventory streaming system for effortless data handshakes.
* **UI & UX Polish: Adaptive & Expressive Design:** A premium interface that adapts to your device.
  * **Dynamic Scaling:** The main Decibel Meter now intelligently measures your screen height and system font scaling, ensuring UI elements never cut off.
  * **Compact vs. Expanded:** The app automatically switches to a clean "Compact Layout" when vertical space is limited, keeping the core gauge fully visible.
  * **Gauge Refinements:** The central gauge ring now utilizes fluid constraints rather than hardcoded pixels, keeping it perfectly proportioned on any display.
  * **Tablet & Foldable Polish:** Upgraded large-screen layouts with scroll-driven scrims, refined center cards, and optimized dynamic margins.
  * **Button Marquees & Curved Text Fix:** Long translated text on action buttons now features smooth scrolling (Marquee), and curved dashboard text will gracefully ellipsize to prevent overlapping.
  * **System Navigation Scrims:** Applied edge-to-edge insets so scrollable lists never clash with your Android navigation bars.
  * **Dynamic Canvas Animation:** Interfaces like the Recycle Bin now execute fluid color animations across selection and scroll states.
  * **Settings Reorganization:** Streamlined the settings menu for faster navigation, moving Data settings to the top.
  * **Force Resync UI:** Added a dedicated "Resync All Data" button with animated progress feedback for absolute data control.

#### ⌚ Wear OS
* **New Engine: Smart Health Alerts & Background Processing (Shared):** Wrist-based intelligence without the spam.
  * **RoutineInsightWorker & Scheduler:** The smartwatch autonomously evaluates your acoustics locally, independent of your phone.
  * **HealthAlertEvaluator:** Respects the same strict smart cooldowns to keep your watch face clear of redundant warnings.
  * **Deep Linked Notifications:** Native wrist notifications now route taps directly into the wearable's internal exposure screens.
* **New: On-Wrist Recycle Bin:** Total control over your data directly from your smartwatch.
  * **Native Data Recovery:** View, multi-select, restore, or permanently delete your exposure data through dedicated Wear OS trash screens.
* **New: Pixel Pulse Notification Manager (Shared):**
  * **Unified Engine:** Centralized notification routing natively implemented for the Wear OS environment.
  * **NotificationCategoriesScreen:** A newly designed Wear-native settings screen allows you to toggle specific alert categories (like Acoustic Fatigue) directly from your wrist.
* **Core & Performance: V2 Sync Architecture (Shared):**
  * **Background Streaming:** Adopts the new high-performance inventory sync pipeline, executing data transfers effortlessly without freezing the watch UI.
  * **New: Wrist-to-Phone Sync Alerts:** You will now receive a satisfying success notification when a session perfectly synchronizes from your watch to your phone.
* **Core & Architecture: Wear Stability:**
  * **Android SDK 37 Upgrade (Shared):** The Wear OS module has been brought up to the latest SDK standards for maximum hardware compatibility.
  * **Remote Intent Hardening:** Re-engineered phone-to-watch intent handshakes with strict error handling to prevent background crashes if the phone is unreachable.
* **UI & UX Polish: Wrist Interface:**
  * **Info Screen Upgrades:** Values displayed on the Info screen now feature a sleek, compact chip styling for vastly improved readability.
  * **Smooth Scrolling (Marquee):** Long text values and titles now smoothly scroll horizontally, guaranteeing perfect rendering on circular displays.
  * **Settings Reorganization:** Swapped top-level menu buttons and added clear list headers to streamline watch navigation.
  * **Permission Screens:** Modularized all onboarding and permission flows into dedicated, cleanly animated overlays.

## Version 1.21.0 Release Candidate 1
*(Released June 05, 2026)*

This milestone release brings critical architectural and mathematical core corrections to our acoustic analysis engine, resolving underlying tracking anomalies and aligning data parity across platforms. This candidate stabilizes background workers, expands historical data context, and refines layout boundaries for the final stable rollout.

Under the hood, we have completely overhauled how decibel data is averaged and grouped, eliminating multi-day tracking errors and year-transition gaps. Historical windows have been expanded from 30 to 90 days, supplying both the mobile dashboard and wearable complications with deep, high-fidelity environmental contexts.

#### 📱 Phone
* **Core & Performance: Logarithmic Acoustic Engine:** Replaced flawed linear arithmetic averages (`.average().toFloat()`) with mathematically precise acoustic averaging inside `ExposureCalculator`.
  * **Acoustic Energy Mean:** Implemented the private `logarithmicAverage()` extension function for `List<Float>` to safely convert decibels into linear acoustic energy, average the values, and map them back to the logarithmic dB scale.
  * **Systemic Parity:** Applied true logarithmic calculation uniformly across daily, weekly, monthly summaries, sleep tracking, long-term trends, and heatmap generators.
* **Fixes & Stability: Temporal Year-Boundary Resolution:** Corrected a critical calendar bug where chronological groupings failed during the New Year transition due to a strict reliance on `Calendar.DAY_OF_YEAR`.
  * **Absolute String Keys:** Refactored all data-grouping keys to utilize absolute, format-safe strings via `SimpleDateFormat` (e.g., `"yyyyMMdd"`, `"yyyyMMddHH"`, and `"yyyy-ww"`).
  * **Affected Pipelines:** Restructured `processDailyData`, `calculateHabitConsistency`, `calculateWeeklyPeaks`, and `processAcousticFatigueHistory` to guarantee unbroken charts when transitioning across year boundaries.
* **Core & Performance: 90-Day Analytics Window (Shared):** Upgraded the dashboard and historical detail query boundaries to ingest 90 days of exposure records instead of the legacy 30-day timeframe, dramatically improving the precision of trend analysis.
* **Fixes & Stability: WorkManager & Routine Scheduling:** Hardened background execution behaviors within the routine management ecosystem.
  * **Enqueuing Semantics:** Added explicit `ExistingWorkPolicy` boundaries (`KEEP` for initial hooks, `REPLACE` for structural updates) to `routineInsightScheduler.updateScheduleStatus`.
  * **Thread-Safe Fetching:** Replaced volatile, nullable UI stream inspection (`userRoutineFlow.value?`) with a synchronous, coroutine-backed repository fetch (`userRoutineFlow.first()`).
  * **Self-Rescheduling Workers:** Augmented `RoutineInsightWorker` to automatically re-enqueue subsequent evaluations using `APPEND_OR_REPLACE` constraints, shifting targeted past-times smoothly to the next calendar day.
* **UI & UX Polish: Edge-to-Edge Insets:** Integrated native system gesture tracking to prevent layout overlaps.
  * **System Navigation Scrims:** Applied `WindowInsets.navigationBars` bottom padding to `DeleteByPeriodScreen` and `RecycleBinScreen` to keep scrollable items and interactive footers clear of Android navigation fields.
  * **Dynamic Canvas Animation:** Refactored the `RecycleBinScreen` scaffold color routing to execute via `animateColorAsState`, animating fluidly across selection, scrolled, and container states.
* **UI & UX Polish: Component Layout Extensions:** Optimized interactive controls and information boards.
  * **FAB Size Interpolation:** Shifted the `animateContentSize` modifier from the root `Surface` to an inner `Box` wrapper on the primary FAB, guaranteeing a smooth visual transition when shifting between macro and selection variants.
  * **Scrollable Legend:** Wrapped the sound intensity guidelines in a centered `horizontalScroll` layout, visually mapping dynamic `DecibelLevel` tiers from `FAINT` straight through to `PAINFUL`.
* **Global Localization: Trash Retention Resource Bundles:** Distributed localized string translations for the newly implemented `trash_retention_sheet_title` across 15 international locale files.

#### ⌚ Wear OS
* **Core & Performance: 90-Day Analytics Window (Shared):** Migrated `WearExposureDetailViewModel` data bindings to utilize the expanded 90-day exposure datasets (`getDataForLast90Days`), offering deep chronological historical trends directly on your wrist.
* **Fixes & Stability: Complication Analytics Rounding:** Swapped truncating integer casts (`toInt()`) for mathematically correct `roundToInt()` constraints inside `ExposureDetailScreen`, refining displayed precisions for weekend averages, loudest values, and dominant zone percentages.
* **Global Localization: Wear Recycle Bin Locales:** Dispatched comprehensive translation bundles for the on-wrist recycle bin, time-range deletion screens, and secure confirmation overlays to all primary locale targets.

## Version 1.21.0 Beta 6
*(Released May 29, 2026)*

This release is intensely focused on bringing a robust, fully-featured Recycle Bin and Data Management architecture to both the mobile and Wear OS experiences, ensuring your data is safe and giving you granular control over what you keep.

#### 📱 Phone
* **New: Comprehensive Recycle Bin:** A fully-featured trash system has been introduced, allowing you to review, restore, or permanently delete soft-deleted sessions and exposure entries.
  * **Advanced Filtering & Sorting:** The Recycle Bin UI now features a tabbed interface (Sessions vs. Exposures) with contextual, tab-aware filter chips and a new search bar for sessions. You can sort by expiration date or title, and filters (like "Favorites" or "Recording Type") smartly disable when viewing exposures.
  * **Intelligent Retention Policies:** Added an automated Trash Retention feature with customizable periods (7, 14, 30, 45 days, or Never). This is managed via the `TrashRetentionSheet` and is automatically synced to your smartwatch.
  * **Visuals:** The UI has been heavily polished. Features a dynamic app bar that transitions colors on scroll, an animated `DynamicFabGroup` for bulk actions (Select All/Restore/Delete), fast-scrolling for long lists, and unified device-source iconography.
* **New: Granular "Delete by Period":** A powerful new data management flow allows you to surgically remove data.
  * **Date & Time Range Selection:** You can now soft-delete data by specific predefined periods, a single specific day, or a highly customized date and hour range.
  * **Impact Estimation:** The UI (`DeleteByPeriodScreen`) calculates and displays an estimated impact (e.g., number of records affected) before you commit to the deletion, utilizing a new slide-to-confirm safety overlay.
  * **Responsive Layouts:** The Delete by Period UI intelligently adapts to expanded screens and tablets, moving action buttons inline for better space utilization.
* **Core & Performance: Background Cleanup Engine:** * Introduced the `RecycleBinCleanupWorker`, a highly efficient background task that automatically purges expired recycle-bin items based on your retention settings. It utilizes the new `isDeleted` database flag, respects battery constraints, and provides a silent progress notification via newly added vector drawables (`ic_monitor_heart`, `ic_cloud_done`).
* **UI & UX Polish: Contextual Top Menus:** Replaced generic dropdowns across the app (like in the session viewer and recycle bin) with a new, unified `AppDropdownMenu` component that supports destructive styling (red text), icons, and haptic feedback.

#### ⌚ Wear OS
* **New: On-Wrist Recycle Bin:** The complete data recovery experience is now available directly on your smartwatch.
  * **Session & Exposure Management:** Introduced `WearSessionTrashScreen` and `WearExposureTrashScreen` to view, multi-select, restore, or permanently delete soft-deleted data.
  * **Dynamic Overlays:** Built a specialized `TrashSelectionOverlays` component to handle multi-selection states, featuring animated top/bottom panels with "Select All" and "Restore" actions.
* **New: Granular "Delete by Period":** You no longer need your phone to perform complex data management.
  * **Native Wear Flow:** Introduced `WearDeleteByPeriodScreen`, guiding you through predefined ranges or custom dates using native Wear OS inline sliders and pickers.
  * **Safe Deletion:** Replaced bespoke deletion confirmations with a new, shared `SafeDeleteConfirmOverlay` that requires a deliberate "slide-to-confirm" action to prevent accidental data loss.
* **Core & Performance: Configuration Sync:** The smartwatch now actively listens for the `KEY_CONFIG_TRASH_RETENTION_PERIOD` payload during config syncs, ensuring your auto-delete preferences are instantly applied across your entire device ecosystem.
* **UI & UX Polish: Visual Upgrades:** Replaced text buttons with clearer icon-buttons in deletion flows, and implemented robust empty states featuring centered `EventBusy` or `DeleteOutline` icons for better visual affordance on the small screen.

## Version 1.21.0 Beta 5
*(Released May 20, 2026)*

This release focuses on a complete architectural rewrite of the data synchronization pipeline between your phone and smartwatch, moving from a legacy request model to a high-performance inventory streaming system. We have also refined the Wear OS data management experience and polished the UI placeholders across both devices.

#### 📱 Phone
* **Core & Performance: V2 Sync Architecture:** Introduced a robust, bidirectional inventory streaming system (`ExposureDataSyncManager`) for exposure data.
  * **Inventory Handshake:** The app now performs an active handshake (`MESSAGE_PATH_SYNC_INVENTORY`), comparing raw database boundaries (oldest/newest timestamps) to dynamically route between bulk channel streams or targeted delta syncs.
  * **IO Offloading & Streaming:** Completely removed blocking `runBlocking` calls from the wearable service. The sync engine now heavily utilizes `Dispatchers.IO`, chunked DB insertions, and buffered `ChannelClient` streams to transfer large datasets without locking the UI.
* **Core & Performance: Soft-Delete Database Logic:** Changed how exposure and session data is handled locally.
  * **Logical Deletion:** Implemented DB schema v7, adding an `isDeleted` flag to both `exposure_entries` and `sessions`. Deleting data no longer physically removes the row, enabling historical auditing and graceful sync handling.
  * **Wipe Syncing:** Wiping exposure data locally now broadcasts a `MESSAGE_PATH_EXPOSURE_CLEAR` payload to attached nodes, automatically executing a background wipe on synced devices.
* **UI & UX Polish: Settings & Typography:**
  * **Force Resync UI:** The Data settings page now features a dedicated "Resync All Data" button with an animated `SyncProgressAnimatedCard` and explicit toast feedback.
  * **Tablet & Foldable Polish:** Rebuilt the settings detail placeholder as a premium, centered `Surface` card with translucent `surfaceVariant` backgrounds and enlarged primary icons. Added scroll-driven status bar scrims and dynamic width constraints (`widthIn`) for significantly improved layouts on large screens.
  * **Icon Update:** Replaced the legacy `PhoneAndroid` icon with a clean `Lightbulb` icon in General Settings.
  * **Typography:** Expanded `RobotoFlexFamily` to utilize true variable font weights (100-1000) mapped dynamically, enabling pixel-perfect typographic rendering.

#### ⌚ Wear OS
* **Core & Performance: V2 Sync Architecture (Shared):** The smartwatch client fully adopts the new `Dispatchers.IO` and inventory-based sync pipeline.
  * **Session JSON Handling:** Incoming new sessions (`DATA_PATH_NEW_SESSION`) are safely parsed via Moshi on a background coroutine, correctly updating active sessions and discarding duplicates.
  * **Up-to-Date Acknowledgments:** If both devices are aligned, the watch gracefully logs and completes a `MESSAGE_PATH_SYNC_UP_TO_DATE` transaction, avoiding unnecessary data transfer overhead.
* **UI & UX Polish: History & Data Management:**
  * **On-Wrist Wiping:** Added full support for triggering and receiving the `MESSAGE_PATH_EXPOSURE_CLEAR` wipe command directly from the watch face, complete with local toast feedback for success or error states.
  * **Layout Optimizations:** Adjusted `HistoryScreenContent` and `DeleteExposureDataScreen` by disabling auto-centering on `ScalingLazyColumn` and tightly managing `scaffoldPadding` to ensure UI elements don't bleed into the physical bezels and provide better vertical spacing.
  * **Placeholder Rebuild:** Replaced the legacy title-card placeholder with a sleek, centered column design that strictly adheres to the newest Material 3 Wear typographic guidelines.

## Version 1.21.0 Beta 4
*(Released April 27, 2026)*

This beta introduces significant refinements to the Background Recording engine, resolving crucial platform constraints, optimizing performance, and expanding our notification system globally with complete translations.

#### 📱 Phone

* **Core: Recording State Machine Refactor:**
  * **Strict Decibel Gating:** The `MeterViewModel` now strictly gates audio sampling based on the `RecordingState`. If you pause the recording, the app completely drops the microphone connection and ceases to sample audio flows in the background. This immediately frees up CPU cycles and prevents any unnecessary battery drain when not actively recording.
  * **Interactive Recording Controls:** The primary recording buttons on the Meter screen have been completely reworked. They now feature `AnimatedShapeButton` transitions, smoothly morphing the button colors, labels, and icons (e.g., swapping a 'Mic' for a 'Start' label or a 'Play' arrow for a 'Pause' icon) depending on the exact `RecordingState` (IDLE, RECORDING, PAUSED).
* **Core & Architecture:**
  * **Update Prompt Cooldown:** If you decline a flexible in-app update prompt, the app will now log a timestamp and enforce a strict 48-hour cooldown before asking you to update again, eliminating repetitive update popups.
* **UX & UI Polish:**
  * **Responsive Meter Adjustments:** Refined the `MeterExpandedLayout` and `MeterCompactLayout` to better handle extreme constraints. The UI now intelligently adjusts the density and scaling when vertical space is severely limited (like in split-screen mode).
  * **Master Switch UI:** The background recording toggle in the Notifications settings screen now renders as a standalone (`SINGLE`) list item for better visual prominence.
* **Global Localization:**
  * **100% Notification Coverage:** Finalized and pushed translations across 17 languages for the new Background Recording controls, Backup/Restore ETA toasts, Smart Health Alerts categories, and Notification permission states.
  * **Typographic Polish:** Switched several Arabic translations to use proper typographic ellipses (`…`) instead of three standard dots (`...`) for better rendering.
* **Smart Health Alerts Default:** The "Smart Health Alerts" feature is now enabled by default for all users, proactively monitoring your daily acoustic routines and sending insights.

#### ⌚ Wear OS

* **Core & Architecture:**
  * **Smart Health Alerts Default:** The "Smart Health Alerts" feature is now enabled by default for all users, proactively monitoring your daily acoustic routines and sending insights.
  * **Wearable Data Layer Robustness:** Hardened the exposure sync pipeline. Instead of a single combined flow, the UI now requests specific data streams.
  * **Async Session Persisting:** The `WearMainViewModel` now strictly persists recorded sessions to the local database and triggers the phone sync over `Dispatchers.IO`, keeping the main thread free and ensuring the watch interface doesn't stutter when saving a heavy session.
* **UX & UI Polish:**
  * **Paused Timer Feedback:** The active recording timer on the watch face now animates and highlights its background colors when you pause a session, giving you instant visual confirmation that the mic is disengaged.
  * **Dynamic Controls:** The watch's `MeterControls` have been rewritten to utilize the new `RecordingState`. The buttons dynamically shift sizes, swap icons (Play/Pause/Stop), and adjust their layout to match the phone's behavior exactly.
  * **Sync Progress State:** Introduced real-time sync progress tracking to the settings UI. The `WearMainViewModel` now tracks the exact `lastUiSyncTimestamp` and displays an animated `SyncProgressCard` with a 15-second timeout, so you know exactly when your watch data has reached your phone.
  * **Info Screen Polish:** Swapped several internal icons (like the Volume Mute icon) to their `AutoMirrored` variants, ensuring the UI looks perfect for users operating their watch in Right-to-Left (RTL) languages.

## Version 1.21.0 Beta 3
*(Released April 24, 2026)*

Welcome to version 1.21.0 Beta 3. This is a massive under-the-hood update that completely redesigns our background engine and synchronization architecture. The highlight of this release is the introduction of the Smart Health Alerts ecosystem, a proactive, routine-based evaluation engine that intelligently analyzes acoustic data and dispatches contextual insights while strictly managing notification cooldowns.

In addition to the new intelligence layer, we have completely refactored our recording state management to utilize robust state machines, decoupled global UI states via dedicated ViewModels, and executed a highly granular pass on Samsung-specific expanded notifications. This build lays the heavy technical groundwork necessary for our final stable release, optimizing everything from dynamic notification coloring to deep-linked contextual routing across both platforms.

#### 📱 Phone

* **New Engine: Smart Health Alerts & Background Processing:** Introduces a fully autonomous, routine-based acoustic evaluation pipeline.
  * **RoutineInsightWorker & Scheduler:** Implemented a new `RoutineInsightWorker` (via CoroutineWorker) injected with Hilt to trigger background acoustic report generation. The `RoutineInsightScheduler` dynamically manages WorkManager queues based on the user's specific routine (e.g., sleep end, work end).
  * **HealthAlertEvaluator:** Engineered a singleton evaluator to parse generated `HealthInsight` objects. It actively filters insights based on user-selected categories and severity (WARNING/DANGER), enforcing strict 24-hour (default) or 6-hour (danger) cooldowns persisted via `healthAlertCooldownMapFlow` to prevent notification fatigue.
  * **Boot Resilience:** Added a `BootReceiver` listening for `BOOT_COMPLETED` and `MY_PACKAGE_REPLACED` intents, ensuring the routine insight scheduler flawlessly rebuilds background tasks after a device restart or app update.
  * **Deep Linked Notifications:** Smart Insight notifications now support contextual deep links (`pixelpulse://app/exposure_detail/<route>`), utilizing `PendingIntent` with `FLAG_UPDATE_CURRENT | FLAG_IMMUTABLE` to route taps directly into specific analytical views.
  * **Dedicated Alert Channel:** Registered a new `SMART_INSIGHTS` notification channel under the ALERTS group specifically for contextual health insights.

* **Core & Performance: Recording State Machine Refactor:** Migrated away from legacy boolean toggles to a robust, lifecycle-aware recording state architecture.
  * **RecordingState Enum:** Deprecated the legacy `isRecording` boolean in favor of a strict `RecordingState` enum (`IDLE`, `RECORDING`, `PAUSED`).
  * **Explicit Actions & Callbacks:** Replaced generic toggle callbacks with explicit lifecycle methods (`startRecording`, `pauseRecording`, `resumeRecording`, `stopRecording`, `restartRecording`).
  * **Broadcast Integration:** Engineered a local broadcast receiver listening for `ACTION_BROADCAST_STOPPED` emitted directly from the `RecordingService`, ensuring the UI perfectly reflects background teardowns.
  * **Auto-Start & Background Prefs:** Introduced `autoStartRecordingFlow` and `backgroundRecordingEnabledFlow` to `UserPreferencesRepository`, persisting autonomous recording settings via DataStore.

* **Architecture & Refactoring: Decoupled Global States:** Major cleanup of ViewModel responsibilities to isolate UI concerns from global background logic.
  * **TopBarViewModel:** Created a centralized Hilt ViewModel to handle universal top-bar flows (`liveSessionState`, `backupState`, `hasDismissedBatteryBanner`), entirely stripping these responsibilities from `ExposureViewModel`, `HistoryViewModel`, and `MeterViewModel`.
  * **DebugViewModel Injection:** Isolated developer and debug tools into a dedicated `DebugViewModel`. Added a "Populate Session Data" synthetic seeder and a mock trigger for UI testing Smart Health Alerts.
  * **Header Relocation:** Relocated and cleaned up `WeeklyAnalysisHeader` and `MonthlyAnalysisHeader` to the `exposure.detail` package, standardizing Compose modifier delegations.

* **UI & UX Polish: Samsung Notification Overhaul & Dynamic Theming:** Highly granular layout adjustments for system notifications.
  * **Dynamic Decibel Coloring:** Implemented dynamic ARGB coloring for ongoing recording notifications. The builder now injects `getDynamicColor(decibels)` directly into `NotificationCompat` and Samsung RemoteViews based on the live exposure level and system dark mode.
  * **Samsung Expanded UI:** Massively refined `samsung_live_notification_expanded.xml`. Tightened container margins, removed redundant headers, pushed chronometers to right-aligned containers, and set progress bars to `wrap_content` for perfect native alignment.
  * **Manufacturer Precedence:** Reordered the notification selection pipeline so Samsung device checks execute *before* the SDK 35 (Baklava) branch, guaranteeing Samsung-specific extras apply correctly.
  * **ETA in Backups:** `BackupState.Progress` now formats and passes an `estimatedTimeRemainingMs` payload, rendering a live ETA sub-text on manual and automatic backup notifications.
  * **Animated Recording Controls:** Upgraded meter buttons using `AnimatedContentSize` and `AnimatedShapeButton`, dynamically morphing icons between Start, Pause, Resume, Stop, and Restart based on the new `RecordingState`.

* **Settings & Customization: Smart Insight Management:** Granular user control over the new intelligence engine.
  * **NotificationSettingsContent:** Built a new dedicated settings sub-screen for notification preferences, including a master system permission toggle and Plus-gated toggles for background monitoring.
  * **CategorySelectionDialog:** Introduced an `AlertDialog` housing a `ScalingLazyColumn` of `InsightCategory` checkboxes. Users can individually toggle alerts for Sleep Quality, Acoustic Fatigue, Habit Patterns, Long-Term Trends, and Summaries.
  * **Exposure Interval Refactor:** Swapped manual string interpolations for localized `MonitoringInterval.entries`, utilizing `stringResource` fallbacks.

* **Synchronization: Multi-Device Config Sync:** Enhanced Wearable Data Layer communications.
  * **Config DataMap Extensions:** Added `KEY_CONFIG_SMART_ALERTS_ENABLED`, `KEY_CONFIG_BACKGROUND_RECORDING`, and `KEY_CONFIG_ACTIVE_CATEGORIES` to the `PutDataMapRequest` pipeline.
  * **String Set Parsing:** Ensured active categories are correctly serialized as string arrays and synced natively to the wearable.
  * **Backup Manager:** Upgraded `PlusSettingsBackupManager` to safely persist and restore active smart alert categories via string-set DataStore keys.

#### ⌚ Wear OS

* **New Engine: Smart Health Alerts & Background Processing (Shared):** Introduces a fully autonomous, routine-based acoustic evaluation pipeline to the wrist.
  * **RoutineInsightWorker & Scheduler:** Receives the injected `RoutineInsightWorker` to autonomously evaluate acoustics locally on Wear OS. `RoutineInsightScheduler` was integrated directly into `WearMainViewModel` and `WearableDataListenerService` to immediately refresh target times upon receiving routine updates from the phone.
  * **HealthAlertEvaluator:** Utilizes the shared insight evaluator and cooldown tracking to prevent wrist-based notification spam.
  * **Boot Resilience:** Registered `BootReceiver` in the Wear Manifest with `RECEIVER_BOOT_COMPLETED` permission, ensuring workers reschedule gracefully upon watch reboot.
  * **Deep Linked Notifications:** Wrist notifications now natively support deep link routing (`pixelpulse://app/exposure_detail/<route>`) mapped directly to internal exposure screens.

* **Synchronization: Multi-Device Config Sync (Shared):** Enhanced Wearable Data Layer communications.
  * **Inbound Sync Parsers:** Wear OS app now natively parses `smartAlertsEnabled`, `backgroundRecording`, and `activeCategories` from incoming `PutDataMapRequest` payloads, applying them to the local `UserPreferencesRepository`.
  * **Outbound Sync:** Using `exposureSyncManager.syncConfig()`, any change made to active smart alert categories from the watch is immediately broadcasted back to the phone.

* **Architecture & Refactoring: Meter UI Componentization:** Modularized the wearable recording interface for testing and performance.
  * **Stateless Refactor:** Extracted the monolithic `MeterScreen` into `MeterComponents.kt` and `MeterSideEffects.kt`. Replaced complex local UI states with a stateless `MeterContent` composable handling immersive overlays, reactive backgrounds, and readout logic.
  * **Permission Screens:** Moved all permission and onboarding UI overlays into a dedicated `PermissionDeniedScreen.kt` component.
  * **API Documentation:** Executed a massive KDoc sweep on `WearMainViewModel`, strictly documenting StateFlows, permission checks, and sync actions.

* **Core & Performance: Auto-Start Integration:** Autonomous recording logic brought to Wear OS.
  * **Guard Evaluation:** Added a `LaunchedEffect` within `MainActivity` that evaluates `hasAttemptedAutoStart`, firing `viewModel.handleAutoStart()` *only* after `POST_NOTIFICATIONS` / `RECORD_AUDIO` permissions are granted and onboarding is complete.
  * **Recording Control:** Migrated watch logic to respect the shared `RecordingState` enum and explicit lifecycle intents.

* **UI & UX Polish: Notification Settings & Wrist Customization:** Granular control over the intelligence engine directly from the watch.
  * **NotificationCategoriesScreen:** Designed a Wear-native `ScreenScaffold` and `ScalingLazyColumn` utilizing `CheckboxButton` to allow users to toggle specific smart alerts (e.g., Acoustic Fatigue) without touching their phone.
  * **Settings Reorganization:** Swapped the "General" and "Notifications" top-level UI buttons to streamline flow. Added `ListHeader` entries for Data and Support.
  * **Auto-Start UI:** Added an explicit "Auto-start Recording" SwitchButton to the watch's Meter Settings UI.
  * **Manage Categories Action:** Added a full-width `Button` directly inside the Notifications view to jump straight into category management.

## Version 1.21.0 Beta 2
*(Released April 19, 2026)*

Welcome to the second beta of Pixel Pulse 1.21! This release brings highly requested background capabilities, massive optimizations to the backup engine, and a completely unified notification system across your devices.

#### 📱 Phone

* **New: True Background Recording:**
  * **Uninterrupted Measurement:** Live recording now utilizes a dedicated Foreground Service. If you exit the app, it will seamlessly continue measuring and recording your audio exposure in the background.
  * **Interactive Notifications:** While recording in the background, a rich notification will display a live chronometer and current decibel levels. You can now securely "Save" or "Stop" the session directly from the notification tray without opening the app.
  * **Platform Optimization:** Added beautifully tailored, expanded notification layouts specifically for Samsung devices, alongside robust support for Android 13+ permission flows.
* **New: Background Import & Export:**
  * **Multitasking Backups:** Manual imports and exports have been upgraded to run as background workers. You no longer need to keep the screen open while transferring massive amounts of data.
  * **Top Bar Integration:** You can now track the live progress of an ongoing backup or restore directly from the app's Top Bar.
* **UX & UI Polish:**
  * **Backup Progress Sheet:** Completely revamped the visual layout. It now intelligently formats large numbers (e.g., 1,000 vs 1.000) based on your device's regional settings and fixes a bug where progress text would awkwardly wrap into two lines.
  * **Settings Reorganization:** For easier access, the "Sound Exposure" settings have been moved to the very top of the Data category and updated with a fresh `GraphicEq` icon for better visual clarity.
* **New: Pixel Pulse Notification Manager:**
  * **Unified Engine:** Both the phone and watch now route all alerts through a single, centralized `PixelPulseNotificationManager`. This system intelligently groups notifications into distinct categories (like "Recording" and "Live Sessions"), paving the way for deep, granular user customization in future updates.
* **Core: Next-Generation Backup Engine:**
  * **Memory Safe Streaming:** The backup engine has been completely rebuilt to use streaming JSON with intelligent batching and throttling. This completely eradicates memory crashes when exporting or importing years' worth of exposure data.
  * **Live ETA:** The engine now calculates and broadcasts an Estimated Time of Arrival (ETA) for large backup operations, which is dynamically displayed in your notifications and the in-app progress sheet.

#### ⌚ Wear OS

* **New: Wrist-to-Phone Sync Alerts:**
  * **Sync Confirmations:** You will now receive a satisfying success notification whenever a session successfully synchronizes from your Wear OS device to your phone.
* **Core & Performance:**
  * **Debounced Complications:** Watch tiles and complications are now intelligently "debounced." This prevents background service leaks and massive battery drain if you are syncing a heavy batch of exposure data from the watch.
  * **Platform Stability:** We temporarily reverted the internal `compileSdk` and `targetSdk` to API 36 to ensure the watch module remains perfectly stable and compatible with current Wear OS hardware.
* **New: Pixel Pulse Notification Manager:**
  * **Unified Engine:** Both the phone and watch now route all alerts through a single, centralized `PixelPulseNotificationManager`. This system intelligently groups notifications into distinct categories (like "Recording" and "Live Sessions"), paving the way for deep, granular user customization in future updates.

## Version 1.21.0 Beta 1
*(Released April 18, 2026)*

Welcome to the first beta of the 1.21.0 cycle! This update brings crucial responsive UI upgrades to the Phone app, ensuring the Decibel Meter looks perfect on any screen size or font scaling. Under the hood, we've executed a massive build system upgrade across the entire ecosystem, pushing both Phone and Wear OS to the cutting edge of Android development.

#### 📱 Phone

* **UX & UI Polish: Responsive Meter Layouts:**
  * **Dynamic Scaling:** The main Decibel Meter screen has been completely re-architected. It now intelligently measures your device's available screen height and your system's font scaling settings to ensure the UI never cuts off or overflows.
  * **Compact vs. Expanded:** If space is tight (like on smaller phones or when using large accessibility fonts), the app automatically switches to a "Compact Layout." This hides non-essential visual elements (like the background chart or secondary stats) so the primary decibel gauge remains perfectly visible and fully functional.
  * **Gauge Refinements:** The central Decibel Gauge now uses fluid `BoxWithConstraints` math to draw its arcs and text. This replaces hardcoded pixel values, ensuring the gauge ring and its numbers are always perfectly proportioned relative to each other, no matter the screen size.
  * **Button Marquees:** Action buttons (Start, Stop, Reset) on the meter screen now support smooth scrolling (marquee) if their translated text is too long to fit.
  * **Curved Text Fix:** The text drawn along the curved dashboard rings (like budget or status strings) will now properly ellipsize (...) if the translation is too long, preventing the text from awkwardly overlapping itself.
* **Core & Stability:**
  * **Android SDK 37 Upgrade:** The entire project—across Phone, Wear OS, and Shared UI modules—has been upgraded to compile and target **Android SDK 37**. This ensures the app is fully optimized for the latest Android OS features and security standards.
  * **Build System Overhaul:**
    * Upgraded the build pipeline to use Android Gradle Plugin (AGP) 9.1.1 and Gradle 9.3.1.
    * Consolidated Kotlin compiler options and implemented the Foojay toolchains resolver for more reliable, reproducible builds.
    * Updated dozens of underlying libraries (Compose BOM, Wear Protolayout/Tiles, Hilt, WorkManager) to their latest stable versions, squashing hidden bugs and improving overall framework stability.

#### ⌚ Wear OS

* **UX & UI Polish:**
  * **Info Screen Upgrades:** Values displayed on the watch's Info screen now feature a sleek, compact "chip" styling (with rounded backgrounds and adjusted padding) for better readability.
  * **Smooth Scrolling (Marquee):** Long text values and titles on the Info screen will now smoothly scroll horizontally, ensuring you can read complete messages on small circular displays.
  * **Calibration Chevron:** Added a trailing chevron icon to the calibration card on the Info screen to clearly indicate it's a tappable navigation item.
* **Core & Stability:**
  * **Remote Intent Hardening:** Re-engineered how the watch sends intents to open links or the Play Store on the connected phone. It now uses stricter intent construction and better error handling (properly rethrowing `CancellationExceptions`) to prevent background crashes if the phone is unreachable.
  * **Kotlin Enum Optimization:** Upgraded internal state tracking for `MonitoringMode`, `UpdateSpeed`, and `FrequencyWeighting` to use modern, optimized Kotlin Enum entries, resulting in slightly faster execution
  * **Build System Overhaul:**
    * Upgraded the build pipeline to use Android Gradle Plugin (AGP) 9.1.1 and Gradle 9.3.1.
    * Consolidated Kotlin compiler options and implemented the Foojay toolchains resolver for more reliable, reproducible builds.
    * Updated dozens of underlying libraries (Compose BOM, Wear Protolayout/Tiles, Hilt, WorkManager) to their latest stable versions, squashing hidden bugs and improving overall framework stability.


## Version 1.20.1
*(Released April 10, 2026)*

This is a targeted hotfix release focused on correcting a localization issue introduced in the previous update for our French-speaking users.

#### 📱 Phone

* **Fix: French Localization Correction:**
  * **Translation Fix:** Resolved a widespread issue where Spanish text was mistakenly displaying instead of French. All app text—including settings, permissions, exposure analytics, onboarding, and export flows—has been properly restored to accurate French translations.

## Version 1.20.0
*(Released March 25, 2026)*

This is the final, stable release of Pixel Pulse Version 1.20. This massive update completely transforms the app into a comprehensive, WHO-compliant hearing health tool. It introduces advanced Acoustic Health analytics, automated backups, personalized daily routines, and a completely new in-app support system.

#### 📱 Phone

* **New: Advanced Acoustic Health Engine:**
  * **WHO Guidelines Integration:** The app now analyzes your sound exposure against official World Health Organization (WHO) thresholds, providing actionable insights for Weekly Leisure Limits, Cognitive Performance, Cardiovascular Risk, and Ear Recovery Time.
  * **Personalized Daily Routines:** Define your exact Sleep and Work schedules. The app will now specifically monitor "Workplace Stress" and "Pre-Sleep Noise," alerting you if your environment might impact your health or rest.
  * **Smart Curated Insights:** A brand-new horizontal scrolling carousel on the Exposure Dashboard intelligently filters your data, displaying only the most critical, highest-risk health cards without overwhelming you with duplicates.
  * **Interactive Health Charts:** Every summary card on the dashboard now features its own dedicated, full-screen Detail View packed with highly interactive, data-driven charts (like the 90-day interactive calendar for Long-Term Trends or the selectable Habit Pattern heatmap).
* **Core: True Time-Weighted Accuracy & Massive Performance Scaling:**
  * **True Time-Weighted Accuracy (Major Fix):** The internal exposure calculator has been completely overhauled. Taking frequent short measurements (like during a Live Session) no longer artificially skews your daily or weekly averages. The engine now uses true "time-weighted" averaging for mathematically perfect WHO health insights.
  * **Massive Performance Scaling:** We've fundamentally re-architected how the Acoustic Health Engine loads data. Heavy analytics are now "lazy-loaded" only when you open a detail screen. Furthermore, the app now leverages optimized SQLite pre-aggregations, offloading heavy math directly to the database to drastically reduce CPU and memory usage.
* **New: Automated Local Backups:**
  * **Set and Forget:** You can now schedule automatic backups to run daily, weekly, or monthly.
  * **Google Drive Integration:** Backups are saved securely in a local folder that fully supports Android's native Google Drive backup, ensuring your exposure history is safe even if you change phones.
* **New: In-App Feedback & Support System:**
  * **Seamless Support:** We have completely removed the old method of opening an external email app. You can now submit bug reports, feature requests, and screenshots securely directly from within the app.
  * **Smart Auto-Replies:** When you submit feedback, you will now instantly receive a beautifully formatted, localized confirmation email acknowledging your request.
* **New: Custom Monitoring Intervals & Notifications:**
  * **Total Control:** You can adjust how often the app measures background noise, ranging from every 5 minutes up to every 60 minutes, helping you balance data accuracy with battery life.
  * **Expanded Text Block Notifications:** System notifications (including ongoing background monitoring alerts and backup statuses) have been upgraded to support expanded text blocks (`BigTextStyle`), ensuring you can comfortably read long alerts directly from your notification tray without truncation.
  * **Enhanced Live Notifications:** The Live Session notification now dynamically changes color (Green, Yellow, Red) based on your current decibel level, displays a progress bar, and includes a quick "Save" action button.
* **UI & Layout Polish:**
  * **Adaptive Large Screen Layouts:** The Exposure screen has been completely rewritten. On large screens (Tablets/Foldables), it now uses a beautiful two-column split layout with responsive background colors and dynamic typography that scales text weight based on danger levels.
  * **Refinement, UX & Smoother Animations:** Replaced generic click animations with smooth, spring-based scaling for Insight cards. We also introduced the custom `PixelPulseTopBar` featuring animated back buttons and fluid, physics-based transitions.
  * **Interactive Disabled Settings:** Tapping on a "disabled" settings row (such as a Premium feature) no longer does nothing. It now intelligently intercepts the tap and provides a helpful prompt or explanation.
  * **Expressive History List:** The Session History list has been redesigned to be cleaner and more modern. Session items now visually display the icon of the device that recorded them (Phone or Watch) for instant clarity.
  * **Legal & Policy Updates:** A new, clean dialogue will now proactively notify you of any changes to our Privacy Policy or Terms of Use, ensuring you are always informed about your data.
* **Global Localization:**
  * **100% Translated:** All features, including the complex Acoustic Health Insights and formatting, have been fully translated into 17 languages.

#### ⌚ Wear OS

* **New: Wear OS Ecosystem Parity:**
  * **Wrist-Powered Analytics:** Background data collected by your watch now feeds directly into the advanced Acoustic Health Engine, powering insights like Ear Recovery Time and Workplace Stress exactly like the phone app.
  * **Deep Detail Screens:** Just like the phone app, Wear OS now has dedicated detail screens for Sleep Quality, Acoustic Fatigue, Habit Patterns, and Long-Term Trends, featuring custom charts optimized for circular displays.
  * **Data-Driven Carousel:** The main Exposure Dashboard acts as a smart, swipeable carousel that prioritizes your most critical Health Insights (e.g., placing a "Poor Sleep" warning front and center).
* **Core & Performance:**
  * **True Time-Weighted Accuracy (Shared):** The watch app inherits the massive time-weighted calculation fix. Data recorded on your watch will blend perfectly with your background measurements without skewing long-term averages.
  * **True Quick Check Reliability:** "Quick Checks" triggered from a Tile or Complication now run directly and silently within an invisible Activity. This guarantees that your instant decibel readings will *always* succeed without failing or getting stuck.
  * **Optimized 24h Tile:** The "Last 24h" bar chart tile now utilizes pre-aggregated database flows, rendering significantly faster and drastically reducing battery consumption.
  * **On-Wrist Settings Sync:** Configure your background monitoring interval or your Daily Routine directly from your watch; changes instantly sync to your phone.
* **UI & Navigation Polish:**
  * **Visual Overhaul:** The watch app now shares the exact same semantic `WearHealthColors` palette as the phone, ensuring that Danger, Warning, and Excellent states look identical across devices.
  * **Ongoing Notification Polish:** The background recording notification has been upgraded to properly utilize the Wear OS "Ongoing Activity" system, remaining consistently visible at the bottom of your watch face without buzzing or vibrating unnecessarily.
  * **Tactile Sliders & Pagers:** Introduced precise haptic "ticks" for all adjustment sliders, and added beautiful, animated "Expressive" pager indicators when swiping through your health dashboard.
  * **Responsive Typography:** Upgraded text components to use scrolling marquee text for long labels, preventing awkward text-wrapping on small circular screens.

## Version 1.20.0 Release Candidate 2
*(Released March 20, 2026)*

This Release Candidate focuses heavily on polishing the user interface, introducing a cleaner Session History design, and ensuring a smooth, welcoming onboarding experience for new users.

#### 📱 Phone

* **New: Policy Onboarding Flow:**
  * **First-Time Welcome:** New users will now be greeted with a clean, welcoming dialogue to review and accept the Privacy Policy and Terms of Use on their first launch.
  * **Localized Update Summaries:** If our policies change, returning users will see a scrollable, localized summary explaining exactly what was updated, rather than just a generic notification.
* **UI & UX Polish:**
  * **Expressive Session History:** The Session History list has been completely revamped following Material 3 Expressive guidelines. We've simplified the metadata, grouped the date and duration, and introduced a cleaner, more concise decibel stats row with softer corner radii and smoother animations.
  * **Device Source Icons:** Session items now instantly display a device-specific leading icon (Smartphone or Watch) instead of a generic play button, making it instantly clear where the audio was recorded.
  * **Smart Top Bar:** Settings and sub-screens have been upgraded to use the custom `PixelPulseTopBar`. This brings collapsible large titles, premium gradient text for Plus users, and beautifully animated circular back buttons.
* **Core & Architecture:**
  * **Clean Cleanup:** We have fully purged the legacy third-party email intent code, completing the transition to the secure, serverless in-app Feedback API introduced in RC1.

## Version 1.20.0 Release Candidate 1
*(Released March 16, 2026)*

This Release Candidate transitions Pixel Pulse to a modern, fully integrated in-app support system and brings the final layer of polish to the UI before the stable release.

#### 📱 Phone

* **New: In-App Feedback & Support System:**
  * **Seamless Support:** We have completely removed the old method of opening your email client to send feedback. You can now submit bug reports, feature requests, and screenshots directly within the app via a new, secure Feedback Bottom Sheet.
  * **Automated Support Infrastructure:** The app now integrates directly with the Resend API to securely transmit your feedback.
  * **Branded Auto-Replies:** When you submit feedback, you will now instantly receive a beautifully formatted, localized confirmation email (with full Light/Dark mode support) acknowledging your request.
  * **Smart Drafts & Validation:** The feedback form now features real-time email validation, visual loading states, and it automatically saves your message as a draft if you close the sheet accidentally.
* **UI & Polish:**
  * **Expressive Settings Actions:** Standardized the behavior of "disabled" settings items. If a feature requires a Plus subscription or a specific permission, tapping the disabled row now triggers a helpful prompt or action instead of doing nothing.
  * **Visual Cleanups:** Disabled settings items now use a consistent 50% opacity for better visual hierarchy, and long setting titles will now smoothly scroll (marquee) instead of getting cut off on smaller screens.
* **Core & Architecture:**
  * **Deep Link Tracking:** The app now intelligently tracks where you opened the Feedback screen from (e.g., via a website link vs. in-app menu) to help us better categorize support tickets.
  * **Performance:** Replaced several redundant UI checks with streamlined `isReady` flags in the Exposure Engine, slightly improving the speed at which charts render.

#### ⌚ Wear OS

* **UI Polish (Shared):**
  * **Text Formatting:** Fixed an issue where the "Loudest Period" label on the Habit Pattern card could wrap awkwardly on smaller watches. The text now properly scrolls (marquee) on a single line.

## Version 1.20.0 Beta 8
*(Released March 8, 2026)*

This beta is heavily focused on the **Wear OS Experience**. We've addressed several layout and background service issues specifically on smartwatches, significantly improved the Tile and Complication reliability, and introduced smoother navigation indicators for your wrist.

#### ⌚ Wear OS

* **Fix: True Quick Check Reliability:**
  * **Instant Measurements:** We have completely rebuilt how "Quick Checks" are handled when triggered from a Tile or Complication. Instead of attempting to launch a background service (which the OS often blocks), Quick Checks now run directly and silently within an invisible Activity. This guarantees that your instant decibel readings will *always* succeed without failing or getting stuck.
  * **Consistent Noise Budget Math:** Fixed a critical bug where the 24h Tile sometimes calculated your Noise Budget using a hardcoded interval, leading to mismatched numbers between the Tile and the main app. The Tile now correctly pulls your custom monitoring interval for perfectly accurate math.
* **Core & Performance:**
  * **Optimized 24h Tile:** The "Last 24h" bar chart tile now utilizes the new pre-aggregated database SQLite flows introduced in Beta 7. By offloading the heavy math to the database, the tile renders significantly faster and uses less battery.
  * **Persistent Monitoring Notification:** The background recording notification has been upgraded to properly utilize the Wear OS "Ongoing Activity" system (LocusId). This ensures the monitoring icon remains consistently visible at the bottom of your watch face without buzzing or vibrating unnecessarily.
* **UI & Layout Polish:**
  * **Expressive Pager Indicators:** Replaced the simple static dots on the Exposure Dashboard with a beautiful, animated "Expressive" indicator that dynamically scales as you swipe through your health cards.
  * **Unified Progress Bars:** Centralized the design of the Acoustic Fatigue progress bars, ensuring consistent, rounded segment styling and proper color mapping across all Fatigue detail screens.
  * **Text Formatting:** Prevented awkward text-wrapping on small circular screens. The Habit Pattern and Sleep Quality cards now intelligently scroll (marquee) long labels or cleanly truncate them to ensure your data is always legible.

## Version 1.20.0 Beta 7
*(Released March 7, 2026)*

This beta is completely dedicated to **Performance Scaling and Global Localization**. As we prepare for the final release, we've entirely re-architected how the Acoustic Health Engine loads your data, resulting in dramatically faster dashboard load times on both your phone and watch, while also finalizing our 17-language translation effort.

#### 📱 Phone

* **Core: Massive Performance Scaling:**
  * **Lazy-Loaded Analytics:** We've fundamentally changed how your Exposure Dashboard loads. Heavy, deep-dive calculations (like 90-day heatmaps or sleep interruptions) are now completely deferred until you actually tap into a specific Detail Screen. This makes the main dashboard load near-instantly and massively reduces battery drain.
  * **Database-Level Aggregation:** Instead of loading thousands of raw sound measurements into memory, the app now uses optimized SQLite pre-aggregations. The database itself does the heavy lifting for your hourly and daily averages, drastically reducing CPU usage.
  * **Asynchronous UI Updates:** Separated fast UI updates (like toggling a switch or updating a live session state) from the heavy background health analysis. The app will no longer "stutter" or drop frames while calculating your weekly noise budget in the background.
* **UI & UX Polish:**
  * **Smart Status Pill:** The top navigation bar's status pill will now only expand when its actual status *type* changes (e.g., from Idle to Loading), rather than unnecessarily expanding every time the text updates, creating a much less distracting experience.
  * **Duration Formatting:** Centralized and polished how durations (MM:SS) are formatted across the app, ensuring labels look perfectly centered and never clip, regardless of your screen size.
* **Global Localization:**
  * **Full Translation:** Completed the translation effort for all the new Beta 1.20 features. Everything from Weekly Peaks analysis to the new Live Session "Save" actions and Habit Consistency info dialogs are now perfectly localized across 17 languages.

#### ⌚ Wear OS

* **Core: Extreme Performance Scaling (Shared):**
  * **Lazy-Loaded Analytics:** Just like the phone app, the Wear OS dashboard now only calculates top-level summaries. Deep analytics are strictly deferred to the new Detail Screens, preventing memory spikes and keeping your watch UI buttery smooth.
  * **Database-Level Aggregation:** The watch app also inherits the new pre-aggregated database flows, saving precious battery life by offloading heavy math to the SQLite engine.
* **Global Localization (Shared):**
  * **Wrist Translations:** The entire suite of new Wear OS Acoustic Health features—including Sleep Quality metrics, Fatigue Recovery formats, Trend labels, and new Noise Budget states—have been fully translated into 17 languages.

## Version 1.20.0 Beta 6.1
*(Released March 6, 2026)*

This is a focused hotfix and polish update. We've introduced a major overhaul to how the Acoustic Health Engine calculates averages, completely redesigned the Monthly Analysis chart, and squashed several UI and notification bugs.

#### 📱 Phone

* **Core: True Time-Weighted Accuracy (Major Fix):**
  * **No More Data Skewing:** Previously, taking frequent short measurements (like during a Live Session) could artificially skew your daily and weekly averages. The engine now uses true "time-weighted" averaging, meaning a 10-second loud spike is mathematically weighed correctly against hours of background quiet time. Your Acoustic Health Insights are now dramatically more accurate.
* **UI: Monthly Chart Redesign:**
  * **Animated Vertical Bars:** The Monthly Analysis header has been completely redesigned. It now features a beautiful, compact vertical bar chart for your 4-week history, complete with staggered entry animations, dynamic typography, and a highlighted track for the current week.
* **Bug Fixes & UX Polish:**
  * **Stuck Notifications Fixed:** Resolved an issue where the Live Session timer and notification could sometimes get stuck or linger in the notification tray after you clicked "Stop" or "Save".
  * **Scrollable Sheets:** Fixed a layout bug where the "Start Live Session" setup sheets couldn't be scrolled on smaller screens, cutting off content.
  * **Budget Ring Sizing:** Improved the text scaling inside the main Noise Budget ring to ensure the percentage text never overflows the circle, even when hitting exactly 100% (Danger state).

#### ⌚ Wear OS

* **Core: True Time-Weighted Accuracy (Shared):**
  * **Precision on the Wrist:** The watch app inherits the massive time-weighted calculation fix. Any data recorded manually or via Live Sessions on your watch will now blend perfectly with your background measurements without skewing your long-term WHO health insights.

## Version 1.20.0 Beta 6
*(Released March 5, 2026)*

This beta is heavily focused on **Wear OS Parity and Ecosystem Polish**. We have brought the massive Acoustic Health updates from the phone directly to your wrist, complete with new data-rich charts and a beautiful, unified color system.

#### 📱 Phone

* **New: Smart Top Bar Status:**
  * **Dynamic Status Pill:** The top navigation bar now features an intelligent, animated status indicator for active Live Sessions, battery optimization warnings, and missing permissions.
  * **Status Modal:** Tapping the new top bar status pill opens a dedicated bottom sheet with detailed information, live progress indicators, and quick actions (like stopping/saving a session or fixing permissions).
  * **Auto-Hiding Titles:** The main screen title now automatically fades out if the status pill needs more room, preventing awkward text overlaps on smaller screens.
* **UI: Color & Theme Unification:**
  * **Semantic Health Colors:** The entire Exposure Screen now can use a unified `HealthColors` system. All charts, icons, and text automatically adapt their shades (Danger, Warning, Normal, Excellent) based on whether you are using Light or Dark mode, ensuring perfect contrast at all times.
  * **Dynamic Typography Polish:** Tweaked the dynamic font scaling introduced in recent betas. Progress percentages and decibel values now scale with a more aggressive font weight, making critical information punchier and easier to read at a glance.
* **UI: Interactive Health Charts:**
  * **90-Day Trend Calendar:** The Long-Term Trend chart is now fully responsive. On tablets and foldables, it expands to show a massive 90-day grid. We've also added drag-to-scrub support so you can smoothly slide your finger across the calendar to view daily averages.
  * **Interactive Habit Heatmap:** The Habit Pattern heatmap now supports touch selection. Tap or drag across the morning, afternoon, or night blocks to see the exact decibel values.
  * **Fatigue History Chart:** Added drag-to-scrub support to the Acoustic Fatigue chart, allowing you to easily glide through your 7-day recovery history. We also improved the visual weighting so "Today" is always prominently highlighted.
* **Refinement & UX:**
  * **Exposure FAB Group:** Added a new dynamic Floating Action Button (FAB) on the Exposure screen. It intelligently adapts to your recording state, providing quick access to start, stop, or save a Live Session with smooth animations and haptic feedback.
  * **Live Session Summary:** Redesigned the post-session summary dialog. It now groups your metrics cleanly with custom wavy dividers and features a completely rewritten, exposure-focused bar chart that intelligently downsamples large datasets for perfect rendering.
  * **Samsung Layout Fix:** Fixed an issue where the Samsung "Now Bar" setup tip could break the layout in the Live Session bottom sheet on smaller devices. The tip is now a neatly expandable/collapsible interactive card.
  * **Habit Consistency Insights:** Added a helpful info dialog explaining how the 0-100 "Consistency Score" is calculated based on your daily routines.
  * **Smart Deduplication (Continued):** Further refined the detail screens to prevent duplicate cards (e.g., ensuring Sleep Averages or Noise Budget histories aren't shown twice on the same page).

#### ⌚ Wear OS

* **Core: Unified Insight Engine:**
  * **AcousticHealthAnalyzer:** The watch app now fully utilizes the shared `AcousticHealthAnalyzer` to generate your health insights, perfectly matching the phone's advanced WHO-based logic. The legacy `ExposureCalculator` has been completely refactored to focus exclusively on rendering the new visual charts and raw metric cards.
* **New: Wrist-Based Health Analytics:**
  * **Deep Detail Screens:** Just like the phone app, Wear OS now has dedicated detail screens for Sleep Quality, Acoustic Fatigue, Habit Patterns, and Long-Term Trends.
  * **On-Wrist Charts:** We've built custom, highly optimized charts specifically for circular displays. You can now view your Sleep Interruptions bar chart, a 4-week Noise Budget history graph, and a daily Habit Heatmap right from your watch.
* **UI: Visual Overhaul:**
  * **Health Color System:** The watch app now shares the exact same `WearHealthColors` palette as the phone, ensuring that Danger (Red), Warning (Yellow), and Excellent (Green) states look identical across your devices.
  * **Data-Driven Carousel:** The main Exposure Dashboard has been rewritten. It now acts as a smart, swipeable carousel that prioritizes your most critical Health Insights (e.g., automatically placing a "Poor Sleep" warning front and center).
  * **Responsive Typography:** Upgraded the text components (`WearHabitMetricRow`, `SleepDataRow`) to use scrolling marquee text for long labels, ensuring nothing gets cut off on small screens.

## Version 1.20.0 Beta 5
*(Released March 2, 2026)*

This massive update brings the 1.20 feature set near its final form. We've introduced dedicated Detail Screens for every single Acoustic Health metric on your phone, completely overhauled the Live Session notifications, and fixed a critical bug regarding background microphone access.

#### 📱 Phone

* **New: Comprehensive Acoustic Health Detail Screens:**
  * **Deep Dives:** Every single summary card on the Exposure Dashboard (Daily Analysis, Weekly Peaks, Sleep Quality, Ear Recovery, Habit Patterns, Noise Distribution, and Long-Term Trends) now features its own dedicated, full-screen Detail View.
  * **Interactive Analytics:** Tapping a card now opens these new screens, which are packed with highly interactive, data-driven charts (like the new 90-day interactive calendar for Long-Term Trends and the selectable donut chart for Noise Distribution).
  * **Smart Deduplication:** The new detail screens intelligently prioritize your Health Insights, ensuring you only see the most critical warning per category without duplicate cards cluttering your view.
* **New: Enhanced Live Session Notifications:**
  * **Dynamic Decibel Colors:** The Live Session notification now dynamically changes color in real-time (Green, Yellow, Red) based on your current decibel exposure level. This works seamlessly across standard Android notifications and the Samsung's Now Bar ("Ongoing Activity") pill.
  * **Save From Notification:** You can now instantly save a Live Session directly from the notification tray using the new localized "Save" action button.
  * **Redesigned Setup Sheet:** The "Start Live Session" bottom sheet has been completely visually refreshed with a cleaner, list-driven layout and modern typography.
* **Fix: Shared Microphone Reliability:**
  * **Background Audio Bug:** Resolved a critical issue where the app would stop actively listening to audio if you left the app open while the background continuous monitoring service was running. The microphone is now intelligently shared via a new client-tagging and reference-counting system, ensuring both live UI meters and background services can record simultaneously without locking each other out.
* **UI & Layout Polish:**
  * **Large Screen Mastery:** The new detail screens automatically adapt to tablets and foldables, utilizing smart split-pane layouts and dynamic, scroll-responsive scaffold background colors.
  * **Snappier Interactions:** Replaced generic click animations with smooth, spring-based scaling for Insight cards.
  * **Dynamic Typography V2:** Refined the `HealthTypographyMapper` introduced in Beta 4. Decibel values and progress percentages now scale with a smoother, punchier font-weight algorithm.
* **New: Global Localization Expansion:**
  * **100% Translated:** Almost all of the massive text additions from the 1.20 cycle—including every new Acoustic Health Insight, Daily Routine setting, Automated Backup flow, and Chart Label—have been fully translated into 17 languages.

#### ⌚ Wear OS

* **Fix: Shared Microphone Reliability (Shared):**
  * **Background Audio Bug:** The watch app also receives the new microphone reference-counting architecture. This ensures that opening the main app on your watch will no longer interrupt or break the continuous background monitoring service.
* **UI & Navigation Polish:**
  * **Exposure Settings Redesign:** The Exposure settings screen has been reorganized for clarity, neatly grouping Plus-exclusive features and adding a dedicated "Delete Data" button.
  * **Smart Loading States:** Added visual loading indicators (spinners) when the app is fetching or updating your routine settings to prevent screen freezing during syncs.

## Version 1.20.0 Beta 4
*(Released February 28, 2026)*

This beta brings a massive visual and analytical overhaul to Pixel Pulse. We've completely redesigned how your health data is presented, introducing dynamic typography that reacts to noise levels, highly interactive charts for Sleep and Fatigue analysis, and even more advanced Acoustic Health insights.

#### 📱 Phone

* **New: Advanced Acoustic Health Insights:**
  * **Deeper Analytics:** The Acoustic Health Engine has been significantly expanded to evaluate your environment against even more WHO guidelines. New insights now track Cognitive Performance (focus environments), Cardiovascular Risk Trends, and Loud Leisure Noise exposure.
  * **Smarter Curation:** The dashboard now intelligently filters your insights, displaying only the most critical, highest-risk warning per category so you aren't overwhelmed with duplicate alerts.
* **UI: Dynamic "Expressive" Typography & Colors:**
  * **Data-Driven Fonts:** Introduced a completely new typography system (`HealthTypographyMapper`). The font size and weight of decibel values and warnings now dynamically scale up and become bolder as the noise levels or risk factors increase, making critical data instantly grab your attention.
  * **Themed Health Colors:** Health and success indicators now perfectly adapt their shades (Light/Dark) based on your system theme for maximum contrast and readability.
* **UI: Interactive Health Charts:**
  * **Sleep Analysis Revamp:** The Sleep Quality screen now features dynamic, data-driven charts. If noise spikes are detected, you'll see a detailed "Interruptions" bar chart; otherwise, you'll get a clear comparative Peak vs. Average chart.
  * **Ear Recovery (Fatigue) Chart:** Redesigned the Acoustic Fatigue history chart. It now filters out empty days, automatically scales to fit your data, and features larger touch targets with distinct shapes for met vs. unmet recovery goals.
  * **Noise Budget History:** Replaced the old "Success/Fail" badges with a fully interactive, tappable bar chart that shows your exact usage percentage for the past 4 weeks.
  * **Habit Pattern Heatmap:** The Habit Pattern screen now uses a richer "Heatmap" layout to visualize your daily noise exposure, alongside a new "Consistency Score" (0-100) that tracks how stable your listening habits are from day to day.
* **Refinement & UX:**
  * **Responsive Dialogs & Sheets:** Replaced older pop-up dialogs with modern, smooth Modal Bottom Sheets across the app (e.g., Duration Selection, Monitoring Mode, History Filters).
  * **History Filters:** The History filter menu now uses a much clearer multi-select list layout instead of chips, making it easier to combine filters. The "No Results" screen also intelligently suggests clearing active filters if nothing is found.
  * **Minimal Exposure States:** The main Noise Budget ring now displays a dedicated "Minimal Exposure" status if you've barely recorded any noise, rather than showing a tiny, unreadable fraction.

#### ⌚ Wear OS

* **UI: Global Localization (Shared):**
  * **Full Translation Support:** All the new features introduced in the 1.20 cycle—including Automated Backups, Custom Monitoring Intervals, Daily Routines, and all the new Acoustic Health Insights—have been fully translated across 17 languages (including Spanish, French, German, Japanese, and Portuguese).
* **Refinement (Shared):**
  * **Smoother Animations:** Day selection chips and settings buttons now use spring-based scaling animations that adapt to the button's size for a more tactile, premium feel.


## Version 1.20.0 Beta 3
*(Released February 26, 2026)*

This beta focuses heavily on **Personalization and Advanced Health Insights**. We have significantly expanded the Acoustic Health Engine to detect complex noise patterns and introduced fully customizable daily routines, allowing the app to adapt its analysis to your specific lifestyle.

#### 📱 Phone

* **New: Personalized Daily Routines:**
  * **Custom Sleep & Work Hours:** You can now define your exact Sleep and Work/Study schedules, including which days of the week you work.
  * **Smart Regional Defaults:** Even if you don't set a routine, the app now uses your time zone to intelligently guess standard sleep and work hours for your region (e.g., North America vs. East Asia).
  * **Material 3 Time Picker:** Upgraded the time selection interface to a modern, fully localized Material 3 picker. You can now toggle between a visual clock dial or direct keyboard input.
* **New: Advanced Acoustic Insights:**
  * **Workplace Stress:** The engine now specifically monitors your noise exposure during your personalized work hours and alerts you if levels exceed WHO stress thresholds.
  * **Pre-Sleep Noise:** A new analysis checks the 2-hour window before your scheduled bedtime, warning you if loud environments might disrupt your upcoming sleep quality.
  * **Interruption Tracking:** The app now detects "Constant Interruptions," warning you if your quiet periods are frequently broken by sudden noise spikes.
  * **Habit & Anomaly Detection:** Added insights to track long-term Monthly Progress and instantly flag "Daily Anomalies" (e.g., when a specific day is unusually quiet or loud compared to your weekly average).
* **UI & Layout Polish:**
  * **Exposure Dashboard:** The summary cards on the main dashboard have been enlarged for better readability. The "Dominant Noise" card now features an elegant crossfade animation, alternating between the percentage and the noise zone label.
  * **Insights Carousel:** Refined the spacing and sizing of the Health Insights carousel so cards fit perfectly on both compact phone screens and large tablet displays.

#### ⌚ Wear OS

* **New: On-Wrist Routine Management (Shared):**
  * **Custom Sleep & Work Hours:** You can now configure your Sleep schedule, Work hours, and Active Work Days directly from your watch via dedicated new settings screens.
  * **Wrist-to-Phone Sync:** Any changes you make to your routine on your watch instantly sync to your phone, ensuring the Acoustic Health Engine always has your latest schedule.
* **UI Polish & Interactions:**
  * **Exposure Settings Redesign:** The Exposure settings screen has been reorganized for clarity, neatly grouping Plus-exclusive features and adding a dedicated "Delete Data" button.
  * **Smart Loading States:** Added visual loading indicators when the app is fetching or updating your settings to prevent screen freezing.
* **New: Advanced Acoustic Insights (Shared):**
  * **Wrist-Powered Analytics:** The data collected by your watch during your newly defined Sleep and Work routines directly feeds into the expanded Acoustic Health Engine, powering the new Workplace Stress and Pre-Sleep Noise insights.


## Version 1.20.0 Beta 2
*(Released February 25, 2026)*

This major beta update introduces the **Acoustic Health Engine**, a powerful new analytics system that evaluates your listening habits against World Health Organization (WHO) guidelines. We've also completely overhauled the Exposure screen to look stunning on tablets and foldables, and made exposure alerts significantly smarter.

#### 📱 Phone

* **New: Acoustic Health Engine:**
  * **WHO Guidelines Integration:** The app now analyzes your sound exposure against official WHO thresholds, including weekly leisure max limits and daytime stress levels.
  * **Smart Insights:** Added new danger and warning insights for "No Ear Recovery" (when you have virtually no quiet time in 24 hours), "Daytime Stress", and "Sleep Quality" (evaluating noise between 11 PM and 7 AM).
  * **Health Insights Carousel:** A brand-new horizontal scrolling carousel on the Exposure screen displays your personalized health cards. The cards dynamically change color based on the risk level (Excellent, Normal, Warning, Danger).
* **UI: Adaptive Large Screen Layouts:**
  * **Tablet & Foldable Optimization:** The Exposure screen has been completely rewritten. On large screens, it now uses a beautiful two-column split layout, allowing you to view your charts and insights side-by-side with independent scrolling.
  * **Dynamic Backgrounds:** The top app bar and background now smoothly animate their colors as you scroll through your data.
  * **Dashboard Polish:** The central Noise Budget ring now features a split-text design to clearly show your usage status (e.g., "Exceeded" in red). Summary cards have also been enlarged for better touch targets and readability.
* **New: Advanced Alert Tracking:**
  * **Database Logging:** Exposure alerts are no longer just temporary notifications. They are now permanently logged to your database with full context (Threshold, Duration, Interval, and Source Device).
  * **Live dB Notifications:** When an exposure alert is triggered, the notification now displays the exact current decibel level that caused the warning.
  * **Backup Integration:** Your automated and manual backups now track and restore your entire alert history.
* **Refinement & UX:**
  * **Streamlined Settings:** Consolidated the monitoring toggle into a new "Master Switch" and improved the layout of exposure interval warnings. Enabling background monitoring now seamlessly prompts a Plus upgrade if you aren't subscribed.
  * **Responsive Permissions:** The "Permission Denied" screen has been updated to be fully responsive on all screen sizes and now includes a direct shortcut to your device settings.

#### ⌚ Wear OS

* **New: Acoustic Health Engine (Shared):**
  * **Wrist-Powered Analytics:** The background data collected by your watch now directly feeds into the new Acoustic Health Engine. Your wrist measurements will help calculate WHO-based metrics like Ear Recovery Time and Weekly Habit Patterns.
* **New: Advanced Alert Tracking (Shared):**
  * **Historical Logging:** Exposure alerts triggered while wearing your watch are now securely logged to the unified database (Room v6), preserving the exact decibel level and duration that triggered the warning.
  * **Live Context:** Watch-triggered alert notifications now intelligently include the real-time decibel value.
* **Core & Stability:**
  * **Database Upgrade:** The core database has been cleanly migrated to Version 6 to support the new alert context fields without losing your existing history.
  * **Code Optimization:** Applied `@Keep` annotations to critical internal models (like `MonitoringInterval` and `SourceDevice`) to ensure flawless data synchronization between your watch and phone under strict code shrinking rules.

## Version 1.20.0 Beta 1
*(Released February 25, 2026)*

This first beta for 1.20 introduces two highly requested features: **Automated Backups** to keep your history safely stored without lifting a finger, and **Custom Monitoring Intervals** to let you perfectly balance data accuracy with battery life across your devices.

#### 📱 Phone

* **New: Automated Local Backups:**
  * **Set and Forget:** You can now schedule automatic backups to run daily, weekly, or monthly.
  * **Drive Integration:** These automatic backups are saved securely in a dedicated local folder that fully supports Android's native Google Drive backup, ensuring your data is safe even if you change phones.
  * **Restore Hub:** We've completely redesigned the Backup & Sync settings into a cleaner list layout, featuring new modern Bottom Sheets for easily enabling schedules and restoring previous automatic backups.
* **New: Custom Monitoring Intervals:**
  * **Total Control:** You can now adjust how often the app measures background noise, ranging from every 5 minutes up to every 60 minutes.
  * **Smart Warnings:** The UI now provides helpful contextual warnings if your chosen interval might drain the battery too quickly (under 15 mins) or reduce data accuracy (over 30 mins).
* **UI & UX Polish:**
  * **Fluid Feature Cards:** Upgraded the "Feature Cards" with smoother, spring-based expand/collapse animations and dynamically rotating arrows for a more premium feel.
  * **Expanded Notifications:** System notifications have been upgraded to support expanded text blocks (`BigTextStyle`), ensuring you can comfortably read long alerts or backup statuses directly from your notification tray.

#### ⌚ Wear OS

* **New: Custom Monitoring Intervals:**
  * **Wrist Control:** You can now configure the background monitoring interval (5 to 60 minutes) directly from a new dedicated settings screen on your watch.
  * **Instant Sync:** Whatever interval you choose on your watch will automatically sync and apply to your phone (and vice versa).
* **UI Polish & Haptics:**
  * **Tactile Sliders:** Introduced a completely custom `WearInlineSlider` for both Interval Selection and Microphone Calibration. It now features precise haptic "ticks" for every adjustment step, making it much easier to configure settings on a small screen.

## Version 1.19.0
*(Released February 24, 2026)*

This major update transforms Pixel Pulse with an intelligent **Cross-Device Ecosystem**, massive performance scaling, and a refined history engine. We've introduced "Zero-Gap" automatic fallback monitoring, a 30-day offline grace period for Plus users on Wear OS, and silky-smooth high-performance waveforms to handle your largest recording sessions.

#### 📱 Phone

* **New: Zero-Gap Ecosystem Monitoring:**
  * **Fix Smart Fallback:** If your watch is disconnected or taken off-wrist in Automatic mode, the phone now intelligently detects the stale data state (5-minute threshold) and automatically takes over monitoring duties to ensure no data is lost.
  * **Contextual Notifications:** The notification engine has been completely rebuilt. It now clearly shows "Remote Active" or "Standby" states so you always know which device is actively monitoring. These alerts are fully localized across 17 languages.
* **New: High-Performance History Engine:**
  * **Visual Downsampling:** The waveform charts now use an intelligent peak-preserving downsampling algorithm, maintaining smooth 60 FPS scrolling even when viewing sessions spanning several hours.
  * **Multi-Filter System:** Apply multiple filters simultaneously. Filter your history by source (Phone vs. Watch), session type, and Favorites all at once via a modern Bottom Sheet.
  * **Smart Pagination & Selection:** Introduced "Load More" to dramatically reduce initial load times. A new "Select All" toggle intelligently filters across your *entire* database, not just what's visible on screen.
* **Visual & UI Polish:**
  * **Fluid Animations:** Re-engineered the background "Blob" animations for a completely smooth, jank-free experience.
  * **Unified Top Bar:** Standardized the header across the app with bold branding, integrated Plus gradients, and dynamic build badges.
  * **Restore Purchases:** A dedicated, modern Modal Bottom Sheet now handles Plus status restoration with real-time feedback and troubleshooting tips.
* **Core & Reliability:**
  * **Resilient Monitoring:** Added strict timeouts and a "Cycle Guard" to background measurements. This prevents overlapping audio cycles, eliminates race conditions, and safely handles microphone lockups.
* **Project Modernization:** Fully upgraded to Gradle 9.1, Android Gradle Plugin 9.0.1, Kotlin 2.2, and Java 17 for faster processing and a smaller app footprint.
* **Billing Stability:** Hardened the Play Store billing connection to strictly preserve your Plus status during temporary network timeouts and prevent concurrent API requests.
* 
#### ⌚ Wear OS

* **New: Premium Offline Persistence:**
  * **30-Day Grace Period:** The app now tracks your last successful Plus license sync. If you go off-grid, your premium features remain active for 30 days before requiring a phone connection.
  * **Sync Dashboard:** A new UI in settings displays the exact timestamp of your last license check and calculates your remaining offline days.
* **New: "Silky Smooth" Performance Engine:**
  * **GPU-Accelerated UI:** The Compass and Meter screens now cache heavy elements into GPU bitmaps, drastically reducing battery drain and CPU usage during active navigation.
  * **Async Analytics:** Heavy exposure calculations are now precomputed in the background, preventing UI stutters when opening the dashboard.
  * **Memory Optimization:** Added history pagination ("Load more") with smooth 300ms transition delays to conserve watch memory.
* **New: Tile & Complication Mastery:**
  * **Unified Data Layer:** Tiles and Complications now pull directly from the core `ExposureRepository`. They update instantly after a sync with your phone, ensuring your watch face is always accurate.
  * **Smart Loading:** Complications now feature intelligent loading states that only appear if the displayed data is older than 5 seconds.
  * **On-Demand Updates:** Removed background collectors from complications in favor of on-demand updates to significantly improve idle battery life.
* **Core & Reliability:**
  * **Rock-Solid Background Starts:** Replaced legacy broadcast receivers with a secure, transparent `QuickCheckActivity` trampoline. This ensures continuous monitoring launches reliably from your watch face on modern Wear OS versions without failing.

## Version 1.19.0 Release Candidate 2
*(Released February 22, 2026)*

This Release Candidate focuses on hardening the background monitoring architecture for Wear OS and polishing the notification system across the entire ecosystem. We've introduced a more robust activity-based trigger for quick checks and improved the clarity of cross-device notification states.

#### 📱 Phone

* **Notifications:**
  * **Clearer States:** Streamlined the notification engine to provide clearer, more concise messages for active, fallback, and remote-monitoring (standby) states. Notifications now feature a more compact data description for better readability.
* **UI Polish:**
  * **Settings Screen:** Removed an unnecessary status bar overlay (scrim) from the Settings screen, resulting in a cleaner, flush appearance.
* **Stability:**
  * **Data Layer:** Refined the internal preference repository with an updated caching mechanism for Plus user status synchronization, alongside minor formatting and documentation improvements.

#### ⌚ Wear OS

* **Core & Reliability:**
  * **Quick Check Architecture:** Replaced the previous broadcast-based Quick Check system with a secure, transparent `QuickCheckActivity` "trampoline." This ensures the continuous monitoring service launches reliably from Watch Face Complications and Tiles by adhering to strict OS background-start restrictions.
* **UI/UX Polish:**
  * **Interactive Feedback:** The new Quick Check architecture now includes user-facing toasts. If a background service launch fails, it gracefully prompts you to restart the service via the notification manager.
* **Notifications:**
  * **Clearer States:** Streamlined the notification engine to provide clearer, more concise messages for active, fallback, and remote-monitoring (standby) states. Notifications now feature a more compact data description for better readability.
* **Stability:**
  * **Data Layer:** Refined the internal preference repository with an updated caching mechanism for Plus user status synchronization, alongside minor formatting and documentation improvements.


## Version 1.19.0 Release Candidate 1
*(Released February 21, 2026)*

This Release Candidate finalizes the **Cross-Device Plus Experience** and significantly improves ecosystem reliability. We have introduced a 30-day grace period for plus access, a sophisticated license-sync dashboard for Wear OS, and completed a massive localization effort across 17 languages.

#### 📱 Phone

* **UI: Visual Refinement:**
  * **Fluid Blob Animations:** Re-engineered the background "Blob" animations. By persisting randomness across recompositions and scaling durations instead of using delays, the visuals are now smoother and free of "jank."
  * **Contextual Alerts:** Improved the "Standby" notification to clearly communicate when the phone has taken over monitoring because the remote device (watch) is disconnected.
* **New: Global Expansion:**
  * **Full Localization:** Added hundreds of localized UI strings for Beta settings, and Restore Flows across 17 languages, including Arabic, German, Spanish, French, Hindi, Italian, Japanese, Korean, Polish, Portuguese, Russian, Thai, Turkish, Vietnamese, and Chinese.
* **Stability:**
  * **Deduplication:** Applied `distinctUntilChanged` to the Plus-status flow to prevent redundant UI refreshes.

#### ⌚ Wear OS

* **New: Plus Persistence:**
  * **30-Day Grace Period:** The app now tracks the last successful license sync. If you go offline, your Plus features will remain active for 30 days before requiring a new check, ensuring uninterrupted service in remote areas.
  * **Optimized Syncing:** Implemented timestamp rounding (to 12-hour intervals) and deduplication for license data transfers. This reduces background battery drain and prevents redundant updates between your phone and watch.
* **New: Premium Sync Dashboard:**
  * **Sync Status Card:** A new UI in the settings displays the exact timestamp of your last license check and calculates the remaining days in your 30-day grace period.
  * **Live Purchase Sync:** When completing a purchase on your phone, the watch now displays a "Waiting for Phone" spinner and automatically dismisses the screen once the Plus status is synchronized.
* **Fix: Reliability Architecture:**
  * **Broadcast Trampoline:** Tiles and Complications now use a `QuickCheckReceiver` broadcast to trigger measurements. This improves reliability on Android 12+ by avoiding direct foreground service starts from static UI components.
  * **Smart Service Fallback:** The app now intelligently attempts a standard service start before falling back to a foreground service, optimizing system resource usage.
* **UI/UX Polish:**
  * **Interactive Toasts:** Added success toasts and haptic feedback when a Plus license is successfully detected.
  * **Standby Awareness:** Notifications now reflect the "Remote Disconnected" state if the phone is handling monitoring duties.
* **Stability:**
  * **Lifecycle Fix:** Corrected a critical service bug ensuring the `onDestroy` lifecycle event is handled properly for background tasks.
  * **Data Layer:** Refined internal coroutine logic and reflection-based timestamp fetching for faster, safer preference access.

## Version 1.19.0 Beta 2
*(Released February 20, 2026)*

This update focuses on **Ecosystem Reliability** and **Advanced History Management**. We have introduced a smart automatic fallback system to prevent data gaps when devices disconnect, alongside a powerful multi-filter engine for your session history.

#### 📱 Phone

* **New: Multi-Filter History Engine:**
  * **Combined Filtering:** You can now apply multiple filters simultaneously. Filter your history by source (**Phone vs. Watch**), session type (**Live Monitoring**), and **Favorites** all at once to find exactly what you need.
  * **Filter Bottom Sheet:** Replaced the top chips with a modern Modal Bottom Sheet for a cleaner UI. Active filters are now displayed as interactive InputChips with easy-remove actions.
  * **Sort Dropdown:** Streamlined the history header by replacing sort chips with a unified Dropdown Menu, maximizing screen space for your data.
* **New: Automatic Fallback System:**
  * **Zero-Gap Monitoring:** If your watch is disconnected or taken off-wrist in Automatic mode, the phone now intelligently detects the stale data state.
  * **Smart Thresholds:** Reduced the stale data threshold to **5 minutes**. When reached, the phone automatically takes over monitoring duties to ensure no data is lost.
  * **Contextual Notifications:** Updated the notification manager to show a "Remote Disconnected" standby message, clearly informing you which device is currently active and why.
* **Refinement & UX:**
  * **Haptic Feedback:** Added tactile "ticks" to all history actions, including sorting, filtering, and session removal.
  * **Data Integrity:** Refined the Exposure analysis logic to handle empty chart data correctly, ensuring the "Not Enough Data" state is shown instead of empty graphs.
  * **Animation Polish:** Fixed enter/exit transition glitches in the Backup Progress Sheet by implementing keyed content animations.
* **Core & Reliability:**
  * **Cycle Guard:** Introduced an internal `isMeasuring` flag to prevent overlapping measurement cycles, eliminating race conditions and redundant microphone activations.

#### ⌚ Wear OS

* **New: Automatic Fallback System:**
  * **Zero-Gap Monitoring:** If the watch is disconnected or taken off-wrist in Automatic mode, the system intelligently triggers a fallback flow.
  * **Smart Thresholds:** Reduced the stale data threshold to **5 minutes**, ensuring the ecosystem reacts faster to device state changes.
  * **Contextual Notifications:** Tiles and notifications now reflect the fallback state, providing clear status updates when the phone takes over monitoring.
* **New: Complication & Tile Optimization:**
  * **On-Demand Updates:** Completely re-architected the Complication services. By removing background collectors and switching to on-demand data production, we’ve significantly reduced idle battery drain.
  * **Complication Refresh:** Implemented a reflection-based update trigger that ensures all watch complications refresh instantly alongside tiles.
* **Performance & UX:**
  * **Service Startup Logic:** Refined service initialization to prioritize standard start actions, falling back to foreground services only when required by the OS. This improves startup speed and reduces system overhead.
  * **Smooth Pagination:** Introduced a `isLoadingMore` state with a subtle **300ms delay** to ensure loading transitions feel intentional and smooth.
  * **UI Polish:** Centered the loading spinners within the vertical pager and updated the layout to fill the maximum screen real estate on round displays.
  * **Loading UX:** The "Show more" button now features a centered loading spinner (24dp) and becomes disabled during fetching to prevent accidental duplicate loads.
* **Core & Reliability:**
  * **Cycle Guard:** A new internal guard prevents concurrent measurement cycles, ensuring stable microphone management and preventing duplicate data entries.
  * **Lifecycle Fix:** Corrected a critical service lifecycle bug where `onDestroy` was not being called correctly, improving long-term memory management.

## Version 1.19.0 Beta 1
*(Released February 19, 2026)*

This update marks a significant shift towards **Performance Scaling** and **UI Standardization**. We have introduced advanced data downsampling to handle massive datasets with ease, a unified Top Bar architecture, and a modern billing restoration experience.

#### 📱 Phone

* **New: High-Performance Waveforms:**
  * **Visual Downsampling:** The `ZoomableWaveform` now uses an intelligent peak-preserving downsampling algorithm. By aggregating data into visual "chunks" based on screen pixels, the app maintains smooth 60 FPS scrolling even when viewing sessions spanning several hours.
  * **Frame-Based Playback:** Rewrote the playback engine to use monotonic frame-based timing. This ensures that audio playback and visual progress remain perfectly synchronized regardless of processing load or selected speed.
* **New: Enhanced History & Bulk Actions:**
  * **Smart Pagination:** Introduced "Load More" and "Load All" controls to the history list. This reduces initial load times and memory footprint by fetching sessions incrementally.
  * **Intelligent Selection:** Added a "Select All" toggle to the contextual app bar with fluid scale animations. It now intelligently filters across your entire database, allowing you to select matching sessions even if they aren't currently visible on the screen.
  * **Interactive Controls:** Seek and playback buttons now feature a more modern, transparent, and rounded design with enhanced haptic feedback.
* **New: Visual Branding & Banners:**
  * **Unified Top Bar:** Standardized the header across Meter, History, and Exposure screens. It features a bold branding style, integrated Plus-user gradients, and dynamic build badges.
  * **Highlights Carousel:** The settings screen now features a "Highlights Banner" that auto-scrolls through multiple informational cards, such as "What's New" and "Premium Appreciation" notices.
  * **Dynamic Build Badges:** New expressive badges automatically identify Alpha, Canary, Dev, and Release Candidate builds with distinct color-pair gradients.
* **New: Subscription Management:**
  * **Restore Purchases UI:** A dedicated Modal Bottom Sheet now handles the restoration of Plus status. It provides real-time feedback (Loading, Success, Not Found) and built-in troubleshooting tips for network or Play Store connectivity issues.
* **Refinement & UX:**
  * **Related Settings:** Added "Looking for something else?" quick links at the bottom of settings pages to improve discoverability between related categories.
  * **Experimental Features:** Developers and power users can now long-press the version number in the "About" screen to toggle experimental UI features.
* **Project Modernization:**
  * **Gradle 9 & AGP 9:** Upgraded the entire project to the latest **Gradle 9.1** and **Android Gradle Plugin 9.0.1** for faster builds and better code shrinking.
  * **Kotlin 2.2 & KSP 2.0:** Fully migrated to the latest Kotlin compiler and KSP engine to optimize Hilt and Room performance.
  * **Java 17:** Standardized the build toolchain to JVM 17 using the latest Gradle compiler options.
* **Billing Stability:**
  * Prevented concurrent billing connection attempts to avoid Play Store service conflicts.
  * Improved status persistence; the app now strictly preserves your Plus status during temporary network timeouts.
* **General Fixes:**
  * Wrapped deep link navigation in safety guards to prevent crashes from malformed external routes.
  * Centralized all dependency versions using a project-wide **Version Catalog**.

#### ⌚ Wear OS

* **New: Performance "Silky Smooth" Engine:**
  * **GPU-Accelerated Display:** The Compass UI now separates static and dynamic layers, caching heavy elements into GPU-accelerated bitmaps. This drastically reduces CPU usage during active navigation.
  * **Async Analytics:** Heavy exposure calculations are now precomputed on background threads (`Dispatchers.Default`). This prevents UI stutters when opening the dashboard after long recording sessions.
  * **Split-Flow Sampling:** The app now samples rotation at 60Hz for fluid movement while downsampling secondary data (Altitude/Location) to preserve battery.
* **New: History Pagination:**
  * To conserve watch memory, the history screen now uses pagination similar to the phone app, including a "Load more" trigger at the bottom of the session list.
* **Project Modernization:**
  * **Gradle 9 & AGP 9:** Upgraded the entire project to the latest **Gradle 9.1** and **Android Gradle Plugin 9.0.1** for faster builds and better code shrinking.
  * **Kotlin 2.2 & KSP 2.0:** Fully migrated to the latest Kotlin compiler and KSP engine to optimize Hilt and Room performance.
  * **Java 17:** Standardized the build toolchain to JVM 17 using the latest Gradle compiler options.
* **Billing Stability:**
  * Prevented concurrent billing connection attempts to avoid Play Store service conflicts.
  * Improved status persistence; the app now strictly preserves your Plus status during temporary network timeouts.
* **General Fixes:**
  * Wrapped deep link navigation in safety guards to prevent crashes from malformed external routes.
  * Centralized all dependency versions using a project-wide **Version Catalog**.

## Version 1.18.0
*(Released January 30, 2026)*

This milestone update extends the Pixel Pulse ecosystem to your wrist with the launch of our dedicated Wear OS app, alongside a complete re-architecture of the phone experience. We have introduced military-grade encrypted backups, fully interactive charts, and an intelligent synchronization engine that seamlessly bridges your devices.

#### 📱 Phone

* **New: Immersive Interactive Charts:**
  Gain deeper insights into your sound environment with a completely rebuilt visualization engine that puts your data at your fingertips.
  * **Touch & Scrub Analysis:** Interact directly with your data using the new scrubbing engine. Drag your finger across daily exposure graphs to view precise decibel values for specific time blocks, featuring bars that scale dynamically as you touch them.
  * **Semantic Visuals:** Waveforms now utilize "Zebra Striping" and distinct semantic markers to help you visually distinguish between different recording events and sessions at a glance.

* **New: Industrial-Grade Data Security:**
  Your privacy is paramount. We have overhauled our storage architecture to ensure your sensitive recording data remains yours and yours alone.
  * **Native Encryption:** We have rebuilt the backup engine using a native C++ library, securing your data with high-performance encryption via a custom native secret key.
  * **Portable Backups:** You can now open `.ppbk` backup files directly from your file manager or email to instantly import history from another device.
  * **Streaming Architecture:** Exporting and importing massive history files is now instant and stable, utilizing a memory-efficient streaming engine that handles large datasets without compromising performance.

* **New: Intelligent Ecosystem:**
  Pixel Pulse is no longer just an app, it's a connected system. Your phone and watch now work in perfect harmony to capture every moment.
  * **Gapless Synchronization:** The app now performs a smart "Handshake" startup routine, detecting and filling any data gaps between your phone and watch automatically to ensure a unified history.
  * **Smart Monitoring Modes:** Introduced "Automatic" monitoring. The system intelligently determines which device (Phone or Watch) should handle background recording based on battery life and whether you are currently wearing your watch.
  * **Worn State Detection:** The phone app now detects your watch's on-wrist status in real-time to optimize battery usage and pause redundant monitoring.

* **New: Advanced History Management:**
  Managing your library of recordings has never been easier. We've added powerful tools to help you organize, find, and review your sessions.
  * **Smart Playback:** The audio player now features an **'Auto'** speed mode, intelligently adjusting playback velocity based on the session duration to help you review long recordings faster.
  * **Search & Filter:** Instantly locate specific sessions using the new Material 3 search bar, or filter your history by **Favorites**, **Date**, or **Name**.
  * **Metadata Inspection:** View deep technical details of any recording via the new Metadata Dialog, including the specific calibration offset and frequency weighting used.

* **Visual Overhaul:**
  A fresh coat of paint that goes beyond just looks. We've refined the interface to be more fluid, responsive, and delightful to use on any screen size.
  * **Expressive Cards:** Analysis cards have been redesigned with dynamic background tints, expanding animations, and "squircle" iconography for a premium feel.
  * **Adaptive Layouts:** The entire app now features a responsive design that adapts intelligently to foldables and tablets, including optimized landscape layouts and edge-to-edge support.
  * **Polished Notifications:** Critical alerts are now persistent to ensure you never miss a result, while success messages automatically clear themselves to keep your tray clean.

* **Core Experience & Reliability:**
  Under-the-hood improvements to ensure the app runs smoothly and complies with the latest standards.
  * **Policy Transparency:** Added a transparent update dialog to keep you informed about Terms of Service or Privacy Policy changes.
  * **Deep Link Support:** Improved navigation allows external links (from web or watch) to take you directly to specific screens, such as the Plus subscription page.
  * **Audio Stability:** Enhanced the recording engine with a fallback mechanism to ensure stability even on devices with non-standard audio hardware.

#### ⌚ Wear OS

* **New: Pixel Pulse for Watch:**
  Experience the full power of Pixel Pulse, reimagined for your wrist. It's not just a companion; it's a fully featured standalone tool.
  * **Immersive Meter:** A wrist-first experience featuring a reactive atmosphere background that breathes gently when idle and pulses with a radial glow in sync with real-time sound intensity.
  * **Remote Actions:** Seamlessly control your phone from your wrist. Use the watch to open policies, send feedback, or rate the app directly on your connected device.
  * **Morphing Controls:** Tactile animated shape buttons that physically morph their corners when pressed, providing satisfying visual and haptic feedback.
  * **Adaptive Typography:** A smart layout engine that automatically resizes and reflows decibel readings to ensure perfect visibility on any watch screen size or shape.

* **New: Wrist-Based Analytics:**
  Leave your phone in your pocket. You can now track your noise budget and analyze exposure trends directly on your watch.
  * **Exposure Dashboard:** A complete analytics suite on your wrist that displays your **Noise Budget**, **Daily/Weekly Charts**, and **Peak Levels** without needing your phone.
  * **Distribution Bars:** Visualize exactly how much time you spend in Quiet, Normal, or Loud environments with custom-built donut and bar charts optimized for circular screens.
  * **Daily Highlights:** Contextual insight cards that appear within the dashboard to highlight key stats, such as your "Quietest Day" or "Loudest Event."

* **New: Standalone Capability:**
  Built for independence. The watch app is designed to work flawlessly even when your phone is out of range or battery.
  * **Background Recording:** A robust foreground service keeps monitoring sound levels even when you lower your wrist or exit the app.
  * **Off-Body Intelligence:** The app utilizes low-latency sensors to detect when the watch is taken off, automatically entering **Standby Mode** to preserve battery.
  * **Service Recovery:** If the system interrupts monitoring to save resources, a smart "Service Reactivation" notification allows you to resume with a single tap.

* **New: On-Wrist Configuration:**
  Total control, right on your wrist. Tweak professional settings and calibration without ever opening the phone app.
  * **Professional Settings:** Adjust **Frequency Weighting** (A/C/Z), **Update Speed**, and **Noise Thresholds** directly from the watch.
  * **Calibration:** A dedicated screen allows you to fine-tune the microphone input offset to match professional equipment directly on your wrist.


## Version 1.18.0 Release Candidate 3
*(Released January 20, 2026)*

This release brings a massive functionality boost to your wrist! We've introduced a complete suite of **Interactive Tiles** and **Watch Face Complications**, transforming Pixel Pulse on Wear OS into a standalone monitoring powerhouse.

#### ⌚ Wear OS

* **New: Advanced Tiles Suite:**
  * **Current dB Tile:** Now features a **Quick Measure Button** to trigger a check directly from the tile, visualized with a new segmented circular progress indicator.
  * **Noise Budget Tile:** Displays your weekly usage with dynamic status text (Safe, Nearing, Exceeded) to keep you informed at a glance.
  * **Last 24h Tile:** A brand-new tile offering a **Bar Chart Visualization** of your sound exposure over the last day.
* **New: Watch Face Complications:**
  * **Seamless Integration:** You can now add **dB Level** and **Noise Budget** data directly to your favorite watch face.
  * **Rich Data:** Supports Short Text, Ranged Values (progress bars), and Small Images across compatible watch faces.
* **Stability & Experience:**
  * **Smart Error Handling:** Complications now feature clickable error indicators that allow you to retry failed updates without opening the app.
  * **Visual Polish:** Tiles now include "Preview" states for better configuration in the companion app and smoother loading animations.

## Version 1.18.0 Release Candidate 2
*(Released January 19, 2026)*

This update focuses on refined interactions, visual fluidity, and robust connectivity. We've overhauled the banner system with spring-based animations, added tactile feedback to charts, and hardened the synchronization logic between Phone and Watch.

#### 📱 Phone

* **New: Visuals & Animation:**
  * **Live Session Waveform:** The Live Session banner has been redesigned as a floating card featuring a real-time **animated audio waveform**, making active recording status instantly recognizable.
  * **Spring Physics:** InfoBanners now use a custom layout with **spring-based scale animations** for entry and exit, providing a more organic feel.
  * **Material 3 Polish:** The "Beta" badge and History Filter chips have been updated to modern pill-shaped designs with improved spacing and outlined/filled states.
* **New: Tactile Interactions:**
  * **Haptic Charts:** Scrubbing through the **Daily Exposure Chart** now triggers haptic feedback as you cross between bars, making data inspection physically responsive.
  * **Selection Logic:** Enhanced the selection experience in History Mode with clearer color contrasts (especially in Dark Mode) and the ability to toggle/deselect items directly.
* **Core Improvements:**
  * **Sound Exposure Onboarding:** Introduced a dedicated onboarding screen that adapts based on your subscription status (Activate vs. Upgrade) to guide you through exposure features.
  * **License Card:** The subscription management card is now flippable with a cleaner layout, distinguishing clearly between new and returning Plus users.
  * **Accessibility:** Improved color contrast for "Loud" and "Very Loud" decibel levels in Dark Mode to ensure text remains legible against vibrant indicators.
* **Stability & Sync:**
  * **Smart Fallback:** If the remote (watch) data becomes stale or the Wearable API is unavailable, the phone automatically falls back to its own microphone to ensure continuous monitoring.
  * **Connection Robustness:** Added explicit handling for API connection failures to prevent crashes or log spam during sync operations.
* **Notifications:**
  * **Remote Active State:** Notifications now intelligently display the **"Remote Active"** status, clearly indicating when the monitoring is being powered by your watch versus the phone.

#### ⌚ Wear OS

* **Stability & Sync:**
  * **Smart Fallback:** If the remote (watch) data becomes stale or the Wearable API is unavailable, the phone automatically falls back to its own microphone to ensure continuous monitoring.
  * **Connection Robustness:** Added explicit handling for API connection failures to prevent crashes or log spam during sync operations.
* **Notifications:**
  * **Remote Active State:** Notifications now intelligently display the **"Remote Active"** status, clearly indicating when the monitoring is being powered by your watch versus the phone.

## Version 1.18.0 Release Candidate 1
*(Released January 16, 2026)*

This is the final polish before our major public release! We've focused on perfecting the layout for all screen sizes, ensuring rock-solid stability, and finalizing translations for our global community.

#### 📱 Phone

* **New: Adaptive Layouts & Insets:**
  * **Edge-to-Edge Perfection:** We've refined how the app handles system bars (status/navigation) across the entire app. Screens now draw beautifully behind system UI with safe padding for cutouts and gesture areas.
  * **Large Screen Optimization:** History, Settings, and Meter screens now adapt intelligently to tablets and foldables, utilizing specific "Expanded" layouts with proper window insets.
* **New: Notification Logic:**
  * **Persistent Alerts:** Critical notifications (like Backup Success/Failure) are now persistent to ensure you never miss the result of a long operation.
  * **Auto-Reset:** Success notifications automatically clear themselves after a short delay to keep your tray clean.
* **UI Polish:**
  * **Cleaner Favorites:** The favorite star icon in lists now only appears for favorited items, reducing visual clutter.
  * **Meter Layout:** The main dB meter now dynamically hides less critical labels on very small screens to preserve readability of the main value.
* **Globalization:**
  * **100% Translated:** Added missing translations for all new features (Backup, Monitoring Modes, Exposure Insights) across all 15+ supported languages.

#### ⌚ Wear OS
* **Globalization:**
  * **100% Translated:** Added missing translations for all new features (Backup, Monitoring Modes, Exposure Insights) across all 15+ supported languages.

## Version 1.18.0 Beta 7
*(Released January 14, 2026)*

**Wear OS Beta:** The watch app graduates to Beta with a massive visual polish! On the phone, we've introduced interactive charts and a refined backup experience.

#### 📱 Phone

* **New: Interactive Charts:**
  * **Touch Scrubbing:** You can now touch and drag across the **Daily Exposure Chart** to view specific decibel values for any time block. Bars scale up dynamically as you interact with them.
  * **Visual Refresh:** The **Weekly** and **Monthly** analysis cards now feature new pill-shaped bars, animated progress tracks, and clearer labels.
* **New: Expressive UI Overhaul:**
  * **Insight Cards:** Completely redesigned with dynamic background tints, expanding animations, and "squircle" iconography.
  * **Noise Budget:** Now features a custom-drawn **Capsule Progress Bar** for a premium look.
  * **Distribution:** The Donut chart now highlights the dominant noise zone in the center and features a cleaner legend.
* **New: Backup Experience:**
  * Moved the Backup/Restore progress from a simple dialog to a modern **Modal Bottom Sheet**.
  * Added smooth transitions between states (Preparing, Encrypting, Uploading) to prevent UI flickering.
* **New: Smart Ecosystem:**
  * **Worn State Sync:** The phone now knows if you are wearing your watch. It uses this real-time status to optimize battery usage in "Automatic" monitoring mode (e.g., pausing phone monitoring when the watch is on your wrist).
  * **Notification Actions:** Added **"Measure Now"** and **"Retry"** buttons directly to service notifications.

#### ⌚ Wear OS

* **New: Meter Redesign:**
  * **Adaptive Layout:** The main dB meter now automatically resizes text based on your screen shape, ensuring perfect visibility on all watch sizes.
  * **Reactive Background 2.0:** The background now "breathes" gently when idle and switches to a reactive radial glow when recording.
  * **Animated Buttons:** Replaced static controls with **Morphing Shape Buttons** that animate their corners when pressed, providing satisfying visual and haptic feedback.
* **New: Service Recovery:**
  * Introduced a **Service Reactivation Screen**. If the background monitoring service is killed by the system, a smart notification helps you restart it with a single tap.
* **New: Data Sync:**
  * The watch now actively broadcasts its **"Off-Wrist"** state to the phone to help coordinate monitoring duties.

## Version 1.18.0 Beta 6
*(Released January 12, 2026)*

This update introduces industrial-grade security for backups, "gapless" synchronization, and intelligent battery management.

#### 📱 Phone

* **New: Native Secure Backups:**
  * **C++ Encryption:** We've moved our security core to a native C++ library. Backups are now encrypted with a high-performance native secret key, making them significantly more secure.
  * **Streaming Engine:** Implemented a new memory-efficient streaming architecture. You can now export and import massive backup files without crashing the app or freezing the UI.
  * **Progress UI:** Added a detailed **Backup Progress Dialog** to track export/import status in real-time.
* **New: Gapless Data Sync:**
  * **High watermark:** The app now performs a smart "Handshake" with your watch on startup to detect and request any missing data gaps.
  * **Smart Merge:** The database now intelligently merges sessions, ensuring that if you have data on both devices, the highest quality version is preserved.
* **New: Intelligence & Monitoring:**
  * **Automatic Mode:** The default monitoring mode is now **"Automatic"**. The system intelligently decides which device (Phone or Watch) should handle recording based on battery and active state.
  * **Centralized Notifications:** Completely rewrote the notification system (`PixelPulseNotificationManager`) for consistent alerting across foreground services and exposure warnings.
* **UI/UX:**
  * **Responsive Layouts:** Session and Playback screens now adapt dynamically to screen width, looking perfect on foldables and tablets in landscape mode.

## Version 1.18.0 Alpha 11
*(Released January 12, 2026)*

**Wear OS:** This update makes the watch app smarter about battery usage and data transmission.

#### ⌚ Wear OS

* **New: Off-Body Detection:**
  * The monitoring service now utilizes the low-latency off-body sensor. If you take the watch off, the app automatically enters **Standby Mode** to stop recording and save battery.
* **New: Batched Synchronization:**
  * To respect system limits and save power, the watch now sends exposure data in optimized **Batches** rather than real-time streams, while still maintaining near-instant sync when the phone requests it.
* **Improvement:**
  * **Standby Logic:** improved logic to pause microphone usage immediately when the watch is not the active master device or is off-wrist.
  * **Sync Handshake:** The watch now listens for "Handshake" requests from the phone to re-send any missing historical data.

## Version 1.18.0 Beta 5
*(Released January 10, 2026)*

This update transforms how you analyze your data with **Immersive Charts** and overhauled **History Management**.

#### 📱 Phone

* **New: Immersive Analysis:**
  * **Semantic Markers:** Charts now feature "Zebra Striping" and icon markers to visually distinguish between different recording events and sections.
* **New: Advanced History Management:**
  * **Filter & Sort:** A new toolbar allows you to filter by **Favorites** or sort sessions by **Date** and **Name**.
  * **Fast Scroller:** Navigate through years of recordings instantly with a new invisible side-scrubber for dates.
  * **Search:** Added a dedicated Material 3 search bar to quickly find sessions by name.
* **New: Session Metadata:**
  * Added a **Metadata Dialog** to view technical details of a recording, including the Calibration offset, Frequency Weighting, and Update Speed used during the session.
* **UI: Adaptive Design:**
  * **Landscape Support:** Completely refactored the Session and History screens to look great in landscape mode, optimizing space for tablets and foldables.
  * **Responsive Layouts:** Buttons and controls now dynamically resize and rearrange based on the available screen width.

## Version 1.18.0 Beta 4
*(Released January 9, 2026)*

This update refines the Session History experience, adds intelligent playback controls, and enhances the connection with your wearable.

#### 📱 Phone

* **New: Auto Playback Speed:**
  * Introduced a smart **'Auto'** playback speed option. The app now dynamically adjusts playback speed based on session duration (targeting ~15s), making it easier to review long recordings quickly.
  * Revamped the **Playback Speed UI** with clearer visual states and a dedicated Auto option.
* **New: Monitoring Modes (Plus):**
  * Added a new **Monitoring Mode** selection in Exposure Settings. Plus users can now choose which device handles background monitoring: **Phone Only**, **Watch Only**, or **Hybrid (Both)**.
  * Settings changes (thresholds, enabled state) now instantly sync to the Watch.
* **UI: History & Sessions:**
  * **Redesigned Session Items:** List items now feature animated transitions, better visual hierarchy, and display key stats (Avg/Max dB, Duration) directly on the card.
  * **Empty States:** Added beautiful placeholder UI and dashed charts for sessions with missing or empty data.
  * **Loading Indicators:** The History screen now shows a proper loading state while fetching data.
  * **Selection Overlays:** Refactored selection mode for a smoother experience when managing multiple items.
* **Visuals:**
  * **Charts:** Replaced the standard doughnut chart with a custom **Animated Donut Chart** in the Noise Distribution card.
  * **Marquee:** Added scrolling text effects to long labels (e.g., Sync switches) to prevent truncation.
* **Performance & Fixes:**
  * **Audio Stability:** Added a fallback mechanism to use the standard MIC source if UNPROCESSED audio is not supported by the device, and fixed a crash when stopping the recorder.
  * **Sampling:** The main meter now throttles UI updates based on your selected "Update Speed" preference, improving performance.
  * **Sync:** Improved logging and stability for the Wearable Data Listener service.


## Version 1.18.0 Alpha 10
*(Released January 9, 2026)*

A massive update to the Exposure Dashboard and User Experience, bringing feature parity with the phone app.

#### ⌚ Wear OS
* **New: Exposure Dashboard 2.0:**
  * **Insights & Highlights:** Added **Daily Highlights** (e.g., "Quiet Day") and contextual **Insight Cards** interleaved with your charts.
  * **Section Headers:** Organized the dashboard with clear headers (Daily Summary, Weekly Trends, Peaks).
  * **Scroll Hint:** Added a dynamic "Scroll Hint" at the top of the screen that updates as you scroll through different dashboard sections.
  * **Visuals:** Unified card shapes and added "Distribution Bars" to visualize noise zones.
* **New: Settings & Navigation:**
  * **Monitoring Mode:** Added a screen to select **Phone**, **Watch**, or **Both** for background monitoring (syncs with phone).
  * **Alert Configuration:** Replaced small steppers with dedicated **Slider Screens** for setting Noise Threshold and Duration, making it easier to adjust on a small screen.
  * **Structure:** Moved settings to a dedicated route and improved navigation logic.
* **New: User Experience Hub:**
  * Completely redesigned the "Plus" status screen with **Gradient Cards**, shimmer effects, and a clear list of unlocked benefits.
* **Audio & Playback:**
  * **Auto Speed:** Added the 'Auto' playback speed logic to the watch player.
  * **Warmup:** Implemented a 1-second warmup period for the microphone to prevent audio artifacts at the start of recordings.
  * **Stability:** Added placeholders for the player UI when decibel data is missing.
* **UI Polish:**
  * **Marquee Text:** Long texts in cards, policy dialogs, and info links now scroll automatically for better readability.
  * **Policy Dialog:** Redesigned the Legal/Policy dialog with modern Wear OS chips and icons.
  * **Charts:** Localized labels for "Peak" and "Avg" in chart cards.

## Version 1.18.0 Beta 3.1
*(Released January 7, 2026)*

#### 📱 Phone
* **Fix:** Resolved a ProGuard/R8 obfuscation issue affecting `Moshi` serialization and enum fields, ensuring data is saved and loaded correctly.

## Version 1.18.0 Alpha 09
*(Released January 7, 2026)*

#### ⌚ Wear OS
* **Fix:** Resolved a ProGuard/R8 obfuscation issue affecting `Moshi` serialization and enum fields, ensuring data is saved and loaded correctly.


## Version 1.18.0 Beta 3
*(Released January 7, 2026)*

This update focuses on legal compliance, data portability, and refining the user experience for backups and onboarding.

#### 📱 Phone
* **New: Policy Transparency:** Introduced a transparent **Policy Update Dialog**. You will now be notified when Terms of Service or Privacy Policies change, with direct links to review them.
* **New: Backup Import via File:** The app now supports opening `.ppbk` (Pixel Pulse Backup) files directly from your file manager or email attachments.
* **New: Data Settings:** Added a dedicated **"Data & History"** settings screen to manage backups, view last sync timestamps for both Phone and Watch, and manually export/import data.
* **Security:** Backups are now encrypted using AES-GCM to ensure your sensitive session data remains private.

## Version 1.18.0 Alpha 08
*(Released January 7, 2026)*

This massive update introduces the **Exposure Analytics** dashboard to your wrist. You can now analyze your sound environment in detail without reaching for your phone.

#### ⌚ Wear OS

* **New: Exposure Dashboard:** A comprehensive new screen displaying your **Noise Budget**, **Daily/Weekly Charts**, and **Peak Levels**.
* **New: Detailed Views:** Tap on any card in the dashboard to drill down into detailed reports:
  * **Daily/Weekly/Monthly:** View bar charts of your exposure over time.
  * **Distribution:** See a donut chart breaking down how much time you spent in Quiet, Normal, or Loud environments.
  * **Peaks:** Track the loudest sounds recorded each day.
* **New: Visualizations:** Built custom, high-performance **Bar** and **Donut Charts** specifically designed for small circular screens.
* **New: Budget Insight:** A dedicated card shows your remaining "Safe Listening" budget for the day.
* **Settings:** Added a toggle to show/hide the Exposure screen in the main navigation loop.
* **New: Policy Integration:** The Wear OS app now includes the Policy Update Dialog, ensuring legal compliance directly on the wrist.
* **Localization:** Added "Terms of Use" strings for all 15+ supported languages.

## Version 1.18.0 Alpha 07
*(Released January 4, 2026)*

This update implements the **Synchronization & Backup** infrastructure, ensuring your watch data is safe and consistent with your phone.

#### ⌚ Wear OS

* **New: Sync Engine:** The app can now synchronize recorded sessions from your Watch to your Phone.
  * **Manual Sync:** Select specific sessions in History to send, or use the "Sync All" button.
  * **Auto Sync:** Sessions are automatically queued for sync immediately after recording (configurable).
  * **Status:** Added icons to the History list indicating which sessions are safely synced to the phone.
* **New: Sync Settings:** A dedicated settings screen to control synchronization behavior.
* **New: Exposure Settings:** Configure background monitoring directly from the watch.
  * **Alerts:** Set custom dB thresholds and duration triggers for noise alerts.
  * **Data Management:** Added a "Delete Exposure Data" screen with a safety "Slide-to-Confirm" UI.
* **New: Debug Tools:** Added a hidden Debug menu for developers to populate test exposure data.
* **Core:** Migrated data models to a shared domain to ensure consistent logic between Phone and Watch apps.

## Version 1.18.0 Alpha 06
*(Released January 3, 2026)*

This update introduces the complete **History & Playback** ecosystem. You can now save, manage, and view to your recordings directly from your wrist.

#### ⌚ Wear OS

* **New: Session History:** A dedicated **History Screen** allows you to browse saved sessions grouped by month. Includes support for "Select All", batch deletion, and toggling favorites.
* **New: On-Watch Playback:** Implemented a full **Session Player** with db visualization, play/pause controls, and adjustable playback speed.
* **New: Session Actions:** Added powerful management tools. You can now **Rename** sessions (using the on-screen keyboard), **Delete** them with a confirmation dialog, or view detailed metadata.
* **New: Save Flow:** When you stop a recording, a new **Save Screen** appears, allowing you to review the session stats before choosing to save or discard.

## Version 1.18.0 Alpha 05
*(Released January 2, 2026)*

* **New: Background Service:** Recording is now handled by a robust **Foreground Service**. This ensures uninterrupted recording even if you lower your wrist, complete with a live notification showing real-time dB levels.
* **UX:** Improved permission handling with dedicated "Locked" screens for denied Microphone or Notification permissions, guiding the user to settings if needed.

## Version 1.18.0 Beta 2
*(Released January 1, 2026)*

This update prepares Pixel Pulse for the upcoming Wear OS companion app. We've built the bridges needed for the two devices to talk to each other, improved deep linking, and refined the feedback system to understand where your reports are coming from.

#### 📱 Phone
* **New: Smart Feedback Source:** The feedback system is now context-aware. If you send a report triggered from your Watch, the phone app knows it, helping us debug wearable-specific issues faster.
* **New: Expanded Deep Links:** Added support for new navigation routes (like `/buy`), allowing external triggers (such as the Watch app) to take you directly to specific screens like the Plus purchase page.
* **Fix:** Improved the reliability of the Billing Client connection when resuming the app.

#### ⌚ Wear OS
* **New: Plus Status Sync:** We've added a background listener service that communicates with your watch. When you upgrade to **Pixel Pulse+** on your phone, your watch will automatically unlock premium features without you needing to do a thing.

## Version 1.18.0 Alpha 04
*(Released January 1, 2026)*

**Wear OS:** This update brings the Meter to life! We've implemented the core real-time monitoring interface and the synchronization engine.

* **New: Immersive Meter UI:** The main screen now displays live decibel readings with a beautiful **Reactive Background** that pulses and changes color based on sound intensity.
* **New: Recording Controls:** You can now Start, Stop, and Reset recordings directly from your wrist. A new timer shows your session duration.
* **New: Plus Syncing:** The app now listens to your phone for subscription updates. If you are a Plus user, your watch app will automatically unlock premium settings.
* **New: User Experience Screen:** Added a dedicated screen in Settings to view your current plan status and force a sync if needed.


## Version 1.18.0 Alpha 03
*(Released December 29, 2025)*

**Wear OS:** This update focuses on professional tools and deep configuration options.

* **New: Audio Calibration:** Added a dedicated **Calibration Screen**. You can now manually adjust the microphone input offset directly on the watch to match professional equipment.
* **New: Advanced Settings:** Implemented selection dialogs for **Frequency Weighting** (A/C/Z) and **Update Speed**, allowing you to tune the meter's behavior.
* **New: Info Screen:** A new hub accessible via vertical swipe, displaying quick status info and shortcuts to settings.
* **UI:** Added "Smart Toggles" to the Info screen cards—tap to cycle options, long-press to view the full list.

## Version 1.18.0 Alpha 02
*(Released December 28, 2025)*

**Wear OS:** This update introduces the navigation structure and remote phone interactions.

* **New: Remote Interactions:** Your watch can now control your phone! Added buttons to **Open Privacy Policy**, **Send Feedback**, and **Rate App** which automatically launch the corresponding action on your connected phone.
* **New: Redesigned 'About' Screen:** A complete visual overhaul for the About section, featuring the new remote action buttons.
* **New: Onboarding Overlay:** Added a helpful animated overlay to guide users on how to swipe between the Meter and Info screens.
* **Navigation:** Implemented the vertical pager system, allowing seamless transition between the main Meter and the Info/Settings stack.

## Version 1.18.0 Alpha 01
*(Released December 27, 2025)*

**Wear OS:** Initial foundation release.

* **New:** Initial project setup for **Pixel Pulse on Wear OS**.
* **Visuals:** Added the animated Splash Screen, adaptive launcher icons, and the base Material 3 theme implementation.
* **Core:** Integrated logging and basic preference storage.

## Version 1.18.0 Beta 1
*(Released December 23, 2025)*

This beta release focuses on architectural improvements, enhanced deep linking capabilities, and a major cleanup of legacy web assets to support our new cloud infrastructure.

#### 🌐 Web & Infrastructure
* **New: Premium Web Portal:** We have replaced the old static documentation with a fully rebuilt, high-performance **React Portal** (`apps.fertwbr.com`).
* **Enhanced User Experience:** In-app links (Help, Privacy) now lead to a modern site featuring **Instant Navigation**, **Dynamic Material 3 Theming** (that matches the app's look), and **AI-Powered Translations** in 6 languages.
* **Cleanup: Repository Hygiene:** Removed legacy web assets (`docs/`, `website-content/`) from the app package. This reduces the project size and ensures you always see the most up-to-date documentation from the cloud.

#### 📱 Phone
* **New: Deep Link Support:** Added robust deep linking for the `/buy` route (`pixelpulse://open/buy`), allowing external sources (like our website or future Wear OS app) to direct users straight to the Plus subscription screen.
* **New: Source Tracking:** The app now intelligently tracks the source of deep links (e.g., "Web", "WearOS") to provide context-aware feedback and analytics.
* **Improvement: Smart URL Handling:** Refactored the URL generation logic into a shared module, ensuring consistent, themed links to our new web portal across the app.
* **Fix: HTTPS Verification:** Updated `assetlinks.json` and manifest intent filters to support verified App Links for both `fertwbr.github.io` (legacy) and `apps.fertwbr.com` (new).

## Version 1.17.0
*(Released December 16, 2025)*

This is a massive update focused on **Deep Customization** and **User Experience**. We've introduced a powerful drag-and-drop editor for the Meter Toolbar, expanded theming options, and completely rebuilt the subscription, onboarding, and feedback flows with a modern, responsive design.

#### 📱 Phone
* **New: Meter Toolbar Editor(Plus):** You can now fully customize the main action bar! Use the new **Drag-and-Drop Editor** in settings to reorder, add, or remove actions (like Speed, Theme, Calibration) to suit your workflow.
* **New: App Theme Colors (Plus):** Personalize Pixel Pulse with **9 new color palettes**, including **Emerald**, **Sunset**, **Purple**, **Crimson**, **Teal**, and more.
* **New: AMOLED Theme Mode(Plus):** Added a dedicated AMOLED option that switches the app to a pure black background for battery savings on OLED screens.
* **New: Redesigned Subscription Flow:** The entire "Plus" experience has been reimagined with responsive layouts optimized for all screen sizes:
    * **User Experience Screen:** Formerly "Your Plan," this screen now features a **Flippable License Card**, animated status badges, and clearer benefit grouping.
    * **Welcome Screens:** Brand new "Welcome to Plus" and "Welcome Back" screens greet you with animated headers and clear feature highlights.
    * **Expired Screen:** A helpful new layout guides you when your plus status ends, showing exactly which features are paused and which settings are backed up.
* **New: Smart Feedback System:** Sending feedback is now a seamless experience. The new bottom sheet features **Draft Autosave** (so you never lose your text) and **Context-Aware Guidance** to help you write better reports.
* **New: Enhanced Session Naming:** New recordings are now automatically named with the date and a daily sequence number (e.g., "Dec 16 • #1") for better organization.
* **New: "What's New" Redesign:** The update screen features a fresh look with animated, expandable feature cards and a split layout optimized for tablets and foldables.
* **Settings Overhaul:**
    * **Customization Hub:** A new settings section consolidates Themes, Haptics, and Toolbar editing.
    * **Dedicated Exposure Settings:** Exposure alerts and monitoring settings have been moved to their own dedicated screen for easier access.
* **Improvement: Settings Backup:** Your custom Meter Toolbar layout and App Theme color are now automatically backed up and restored for Plus users.
* **Improvement: Smarter Noise Budget:** The Weekly Noise Budget card now provides dynamic insights and tips based on your remaining "safe" days.
* **Visual Polish:**
    * **Empty History:** A beautiful new look for when you haven't recorded any sessions yet.
    * **Permissions:** The "Microphone Permission Denied" screen has been modernized with clear steps and animations.
    * **Dynamic Icons:** The Theme button in settings now updates its icon dynamically to match the active mode.
    * **Refined Text:** Updated descriptions for Plus benefits to be clearer and more descriptive.
* **Performance:** Images for banners and changelogs are now loaded dynamically from the cloud, significantly reducing the app's install size.

## Version 1.16.0
*(Released November 18, 2025)*

This release brings a fresh look to Pixel Pulse with a brand new app icon and introduces powerful new ways to share your data. You can now generate and share beautiful images of your session summaries and charts. We've also made the Noise Budget card smarter and more dynamic.

#### 📱 Phone
* **New: Shareable Image Exports:** You can now export your session summaries and waveform charts as beautiful images, perfect for sharing. A new **Preview Dialog** lets you see exactly what the image looks like before saving or sharing.
* **New: Fresh Visual Identity:** We've refreshed the app with a bolder, more consistent **App Icon** and **Splash Screen** design.
* **Improvement: Smarter Noise Budget:** The Weekly Noise Budget card has been overhauled. It now features an animated progress bar, a "Days Remaining" counter, and provides **Dynamic Insights** to help you manage your exposure throughout the week.
* **UX:** Added confirmation messages (Toasts) when saving images to your gallery for better feedback.

## Version 1.15.8
*(Released October 20, 2025)*
#### 📱 Phone
* **Fix:** Removed unused highlight color and tinting logic from the notification service, simplifying the code and removing unnecessary dependencies.

## Version 1.15.7
*(Released October 19, 2025)*

This update focuses on enhancing the user experience for Samsung devices by adopting platform-specific UI features for notifications.

#### 📱 Phone
* **New:** Introduced a custom brand highlight color to the Samsung notification UI for improved visual consistency.
* **Improvement:** Enhanced the live session notification on Samsung devices by including the notification title, making it clearer.
* **Fix:** Improved the `FileLogger` to use a dedicated coroutine scope, enhancing logging performance and thread safety during background operations.

## Version 1.15.6
*(Released October 18, 2025)*

This release introduces a richer, custom notification experience for users on Samsung devices and provides more at-a-glance information in the general monitoring notification.

#### 📱 Phone
* **New:** Added custom, richer notification layouts for live sessions specifically for Samsung devices, improving the user experience with dedicated expanded and collapsed views.
* **Improvement:** The continuous monitoring service notification now shows the last measurement value and the last check time directly in the notification for better visibility.


## Version 1.15.5
*(Released October 16, 2025)*

This release overhauls the background service's reliability and startup logic, making it more robust and efficient.

#### 📱 Phone
* **Improvement:** Replaced the device reboot receiver with a more reliable periodic **Service Health Worker**. This worker ensures the monitoring service is running as expected and prompts you to restart it if needed, improving reliability and modernizing service management.
* **Improvement:** Simplified and strengthened the service state synchronization logic on app startup to ensure continuous monitoring is always active when it should be.
* **New:** Added a one-time cleanup of legacy background tasks on app startup to ensure a smooth transition for users updating from older versions.

## Version 1.15.4
*(Released October 15, 2025)*

This update improves how the app behaves after a device restart and adds special support for Samsung's notification features.

#### 📱 Phone
* **Improvement:** Instead of automatically restarting, the app now shows a notification prompting you to restart monitoring after a device reboot. This complies with modern Android standards and gives you more control.
* **New:** Added support for Samsung's **"Ongoing Activity"** notification style, enhancing the appearance and integration of the live session notification on Samsung devices.

## Version 1.15.3
*(Released October 6, 2025)*

This is a major architectural update that replaces the old background monitoring system with a more reliable and efficient foreground service.

#### 📱 Phone
* **New:** Migrated background sound monitoring from a WorkManager-based system to a more reliable persistent **foreground service**. This significantly improves the consistency of background monitoring.
* **New:** Introduced an `AppLifecycleManager` to intelligently pause background monitoring when the app is in the foreground, preventing resource conflicts and ensuring a smooth user experience.
* **New:** Added haptic feedback to key UI actions (like activating monitoring) and introduced a **"Beta" badge** to clearly mark new features.
* **Improvement:** Replaced the old permission dialog with a more informative **Activation Bottom Sheet** for a clearer and more user-friendly process to enable background monitoring.
* **Improvement:** Enhanced the accuracy of the weekly noise budget calculation using a more precise noise dose methodology.


## Version 1.15.2
*(Released October 5, 2025)*

A patch release focused on improving the live session notification and user interface consistency.

#### 📱 Phone
* **Improvement:** The live session notification progress bar now reflects the **elapsed session time** rather than the average dB level, providing a more intuitive sense of progress.
* **Fix:** Removed a dependency on MaterialTheme from the notification service, simplifying the code and improving performance.
* **UI:** Replaced several hourglass icons with podcast icons for better visual consistency throughout the app.

## Version 1.15.1
*(Released October 5, 2025)*

This release revamps the Live Session feature with a more intuitive setup flow and visualizes your session data with a new sparkline chart.

#### 📱 Phone
* **New:** Redesigned the "Start Live Session" screen with a **multi-step flow** for a more guided and user-friendly setup.
* **New:** Added a **sparkline chart** to the live session summary dialog to visualize your sound exposure over the entire session.
* **Improvement:** Included a helpful tip specifically for Samsung users on how to enable the enhanced live notification style for the best experience.


## Version 1.15.0
*(Released October 4, 2025)*

This version introduces a modern notification style for live sessions and improves the robustness of background monitoring.

#### 📱 Phone
* **New:** Introduced a modern, enhanced notification for live exposure sessions on newer Android versions, featuring a **progress bar** and a real-time **dB status chip**.
* **Improvement:** Updated all notification icons for better visibility and a cleaner look.
* **Fix:** Improved the resilience of background audio recording with a new retry logic, making it more reliable when system resources are busy.
* **Fix:** Prevented background sound sampling when a live session is already active to avoid resource conflicts.

## Version 1.14.0
*(Released October 3, 2025)*

This is the first stable release of Pixel Pulse, marking its graduation from the initial alpha and beta phases. This landmark update introduces **Live Sound Exposure Monitoring**, a powerful new way to track your sound exposure in real-time for specific durations. We've also significantly enhanced the existing Sound Exposure Analysis with more detailed charts, deeper insights, and a more intuitive user interface.

#### 📱 Phone
* **New: Live Sound Exposure Monitoring:** You can now start a "Live Session" to actively monitor your sound exposure for a set duration (e.g., a concert, a work shift). The feature runs as a foreground service, providing a real-time notification with a sparkline chart of your exposure.
* **New: Live Session Summaries:** At the end of a live session, you'll receive a detailed summary card with key metrics like duration, average/max decibels, and your noise budget consumption.
* **New: Deeper Exposure Insights & Charts:**
    * **Noise Distribution Chart:** A new donut chart shows you the percentage of time you've spent in different noise zones (e.g., Quiet, Moderate, Loud).
    * **Weekly Peaks Analysis:** A bar chart visualizes the loudest event for each of the last 7 days.
    * **New Metrics:** The analysis now includes weekday vs. weekend averages and identifies the loudest time of day (morning, afternoon, or night) based on your weekly patterns.
* **Improvement: Smarter & More Contextual Insights:** The insight engine is now much more powerful. It compares your daily exposure to your weekly average, identifies patterns in your weekly habits, and analyzes your monthly consistency to provide more personalized and actionable advice.
* **UX: Configurable Live Update Rate:** You can now choose the data update frequency for live sessions, balancing real-time detail with battery efficiency.
* **UX: Deep Link Notifications:** Tapping a notification from a Live Session or a background alert now takes you directly to the Exposure screen.

## Version 0.13.0-beta
*(Released October 1, 2025)*

Introducing **Pixel Pulse+**! This release brings an optional premium subscription to unlock advanced features and support future development. We've built a robust system to automatically back up your Plus settings and created a seamless experience for managing your subscription, ensuring your personalized setup is always safe.

#### 📱 Phone
* **New: Introducing Pixel Pulse+:** An optional subscription to unlock exclusive features, including advanced sound analysis, professional frequency weighting, customizable haptics, and more powerful export options.
* **New: Automatic Settings Backup & Restore:** Plus members' settings are now automatically backed up. If your subscription lapses and you return, you can restore your personalized setup with a single tap.
* **New: Redesigned Subscription Screens:** Enjoy a seamless experience with new welcome screens for new and returning Plus members, screens for expired subscriptions, and clearer information on your current plan.
* **Improvement: Feature Gating & Upgrade Prompts:** Premium features are now clearly marked throughout the app. Non-Plus users will see friendly prompts to upgrade when accessing these features.


## Version 0.12.0-beta
*(Released September 30, 2025)*

This update focuses on making background Sound Exposure monitoring much more reliable. The monitoring task now runs as a foreground service to comply with modern Android standards, ensuring it isn't unexpectedly terminated by the system.

#### 📱 Phone
* **Improvement: Reliable Background Monitoring:** The Sound Exposure worker now runs as a foreground service with a persistent notification while active, making it significantly more reliable and less likely to be stopped by the OS.
* **New: Developer Debug Screen:** A new debug section in settings (on debug builds) provides tools to view logs, trigger background tasks, and populate sample data for easier testing and feedback.
* **Fix:** The background worker now handles audio recording failures more gracefully, preventing errors from stopping the monitoring schedule.


## Version 0.11.1-beta
*(Released September 30, 2025)*

A quick maintenance release to add full translation support for all recent features and polish the user interface for tablets and large-screen devices.

#### 📱 Phone
* **New: Full Internationalization:** Added full translation support for all recent features (like the new Onboarding and Exposure Analysis screens) into our 15+ supported languages.
* **UI Polish:** Made several UI adjustments for a more polished experience, including ensuring that dialogs with long content are now scrollable and adding haptic feedback to the navigation rail.


## Version 0.11.0-beta
*(Released September 30, 2025)*

This release brings full internationalization and a completely redesigned user experience for tablets and other large-screen devices. Every major screen now adapts its layout to make the most of the available space, and the app is now fully translated into over 15 languages.

#### 📱 Phone
* **New: Full App Translation:** The entire app is now available in over 15 languages, including Spanish, French, German, Japanese, Portuguese, and more.
* **New: Two-Pane Layout for Large Screens:** On tablets and foldables, the **Meter**, **History**, and **Exposure** screens now use a responsive two-pane layout, showing your data and controls side-by-side for a much-improved experience.
* **Improvement: More Reliable Background Monitoring:** The background task scheduler has been re-architected for better reliability, ensuring that Sound Exposure monitoring is more consistent.
* **Improvement: Polished UI & Interactions:** Added haptic feedback to the navigation rail, made long dialogs scrollable, and improved the labeling on exposure charts for a more polished user experience.


## Version 0.10.0-beta
*(Released September 29, 2025)*

This update is all about creating a more welcoming and informative experience. We've introduced a brand-new, fully animated onboarding flow for new users and a "What's New" screen to highlight changes after an update. The settings screen and large-screen navigation have also been completely overhauled.

#### 📱 Phone
* **New: Full Onboarding Experience:** A new, multi-page animated guide introduces new users to all the app's features, from the real-time meter to the new sound exposure analysis.
* **New: "What's New" Screen:** After an update, you'll see a new screen with confetti animations highlighting the latest changes and a button to view the full changelog.
* **New: Redesigned Adaptive Settings:** The settings screen has been completely restructured with new sub-sections (**General**, **Meter**, **Haptics**) and support for a two-pane layout on tablets for easier navigation.
* **New: Navigation Rail for Tablets:** The app now automatically switches to a side navigation rail on larger screens for better ergonomics and layout.
* **Improvement: Immersive Onboarding Haptics:** Added custom haptic feedback patterns that sync with the onboarding animations for a more immersive and delightful first-time experience.


## Version 0.9.0-beta
*(Released September 29, 2025)*

This release significantly expands the Sound Exposure feature. You can now analyze your sound environment over longer periods with new weekly and monthly reports. The underlying data processing and insights have also been made much smarter and more accurate.

#### 📱 Phone
* **New: Weekly & Monthly Exposure Analysis:** The analysis screen now provides reports for your weekly and monthly sound exposure, in addition to the daily view, giving you a comprehensive overview of your listening habits.
* **Improvement: Smarter Insights & Trends:** The analysis insights are now more intelligent. The app can detect trends in your monthly exposure and provides helpful feedback even on "normal" exposure days.
* **Improvement: More Accurate 24-Hour Chart:** The daily chart now uses a true sliding 24-hour window for its data and clearly highlights the current hour with a "Now" label, making the analysis more accurate and easier to read.
* **UX: Interactive & Informative Cards:** All cards on the exposure screen are now more interactive, providing visual and haptic feedback when tapped. New info banners also guide you in granting the necessary permissions for reliable background monitoring.

## Version 0.8.0-alpha
*(Released September 28, 2025)*

This release introduces a powerful new feature: **Sound Exposure Analysis**. Understand your listening habits over time with daily, weekly, and monthly reports, and get smart insights to protect your hearing. We've also polished the app's look and feel with new animated buttons and navigation icons.

#### 📱 Phone
* **New: Sound Exposure Analysis:** A brand-new screen (previously 'Alerts') dedicated to analyzing your sound exposure. The app can now monitor levels in the background, providing you with **daily, weekly, and monthly reports** on your listening habits.
* **New: Smart Insights & Noise Budget:** The analysis screen provides personalized insights based on your exposure data and helps you track your "noise budget" to understand safe listening limits according to established standards.
* **New: Background Monitoring & Notifications:** With your permission, the app can monitor sound levels periodically in the background and notify you if you've been exposed to potentially harmful noise levels for too long. Monitoring can even resume automatically after your device reboots.
* **Improvement: Expressive UI & Animations:** We've replaced many standard buttons with new, custom-animated buttons that provide a delightful "squish" effect when pressed. Navigation icons also feature new animations for a more polished feel.
* **UX: Informational Dialogs:** You can now tap on any analysis card to open a dialog with a detailed explanation of what the metrics mean, helping you better understand your sound environment.

## Version 0.7.0-alpha
*(Released September 27, 2025)*

This is a major update focused on user experience and interactivity. We're introducing a comprehensive haptic feedback system, including a unique 'Ambient Haptics' feature that responds to sound levels. We've also added advanced controls for playback speed and a new session export feature for sharing your data.

#### 📱 Phone
* **New: Comprehensive Haptic Feedback System:** Feel your sound with a brand-new haptic system. Enable **"Ambient Haptics"** for feedback that scales with decibel levels, adjust the overall intensity in settings, and enjoy tactile responses when scrubbing through playback and interacting with buttons.
* **Improvement: Advanced Speed Controls:** We've enhanced the speed controls for both live monitoring and session playback. You can still tap to cycle through speeds, but now you can also **long-press** the speed button to open a dialog and directly select the speed you want.
* **New: Session Data Export:** You can now export your saved session data. A new export sheet in the session detail screen allows you to share your recording data as a text summary or a detailed **CSV file**.
* **UI Polish:** Introduced new "wavy" dividers for a unique visual touch and improved various layouts to better handle system navigation bars and screen space.


## Version 0.6.0-alpha
*(Released September 26, 2025)*

This release marks a significant visual and functional upgrade. We've replaced our third-party charting library with a completely custom-built solution, resulting in smoother, more beautiful waveform animations.

#### 📱 Phone
* **Improvement: All-New Custom Waveform Charts:** We've replaced the previous charting library with our own custom-built solution. This results in smoother animations, a more minimal and polished look, and better interactive performance when scrubbing through your history.
* **Improvement: Animated Chart Colors:** The session detail playback chart now animates its color based on the decibel level, providing better visual feedback during playback.
* **Fix:** The animation for the minimal waveform chart has been refactored for better stability and smoother transitions.


## Version 0.5.0-alpha
*(Released September 25, 2025)*

This update focuses on improving the app's core lifecycle and permission handling. We've integrated support for in-app updates and reviews, and refined the initial permission request flow for a smoother first-time experience.

#### 📱 Phone
* **New: In-App Updates:** The app will now prompt you when a new version is available on the Play Store, allowing you to update directly from within the app.
* **New: In-App Review Prompts:** To help us grow, the app will now occasionally ask for a review on the Play Store after you've used it a few times.
* **Improvement: Refined Permission Flow:** The initial microphone permission request is now better integrated with the app's startup sequence and splash screen, creating a smoother and more logical first-time user experience.


## Version 0.4.0-alpha
*(Released September 24, 2025)*

This update introduces a major navigation overhaul, creating a more intuitive and modern user experience. We've added a new bottom navigation bar with expressive animations, a brand new 'Alerts' screen, and polished the user interface across the entire app for better consistency and visual appeal.

#### 📱 Phone
* **New: Modern Bottom Navigation:** A completely new bottom navigation bar has been implemented, making it easier and faster to switch between the Meter, History, and new Alerts screens.
* **New: 'Alerts' Screen:** Introduced a dedicated screen for future alert features, establishing the foundation for upcoming sound-level notification capabilities.
* **New: Expressive Navigation Animations:** Navigation is now more delightful and intuitive. Icons bounce and rotate upon selection, and screen transitions use a smooth shared-axis animation for better visual feedback.
* **New: Data Privacy Link:** Added an informational link on the History screen to provide users with clear access to data privacy details.
* **Improvement: Consistent UI Padding & Insets:** Reworked the handling of window insets and padding across multiple screens (History, Settings, Meter) to ensure a more consistent and polished edge-to-edge layout.
* **Improvement: Expressive Decibel Label:** The decibel status label on the meter screen has been upgraded to a new, animated component for a more dynamic and visually engaging display.
* **Improvement: Updated Icons:** The main navigation icons have been updated to be more representative of their functions (Speed, ListAlt, Campaign).

***

## Version 0.3.1-alpha
*(Released September 24, 2025)*

This release focuses on minor but important bug fixes and build optimizations.

#### 📱 Phone
* **Fix: String Formatting:** Corrected the string formatting for the average and maximum decibel values to ensure they always display correctly.
* **Fix: Build Warnings:** Resolved ProGuard build warnings related to `sun.misc.Cleaner` to ensure a cleaner and more stable release build.

***

## Version 0.3.0-alpha
*(Released September 24, 2025)*

This is a landmark update focused on measurement precision and customizability. We've replaced the core audio processing engine with a more advanced system, introducing professional-grade frequency weighting and giving you more control over how the meter behaves.

#### 📱 Phone
* **New: High-Precision Measurement Engine:** The app's core audio recording system has been upgraded from `MediaRecorder` to `AudioRecord` with a custom Fast Fourier Transform (FFT) implementation. This provides significantly more accurate decibel analysis.
* **New: A/C/Z Frequency Weighting:** You can now choose between A-weighting, C-weighting, and Z-weighting (no weighting) from the settings. This allows for more professional and context-aware sound level measurements.
* **New: Meter Settings Dialogs:** The settings screen now features a dedicated 'Meter' section with new dialogs that allow you to easily configure Update Speed, Calibration, and the new Frequency Weighting options.
* **Improvement: Enhanced Settings UI:** The settings dialogs for meter options have been redesigned to be more user-friendly, with added descriptions and improved layouts to help you understand each option.

***

## Version 0.2.0-alpha
*(Released September 23, 2025)*

This release introduces a complete and powerful session history and management system. You can now save your recordings, review them in detail with an interactive chart, and organize them with tools like search, favorites, and batch editing.

#### 📱 Phone
* **New: Full Session History:** The app can now save your recording sessions. A new History screen displays all your saved sessions, conveniently grouped by month.
* **New: Interactive Playback Chart:** A new Session Detail screen allows you to dive deep into any recording. It features an interactive chart that visualizes the entire session's decibel levels over time, complete with a draggable playback marker for precise scrubbing.
* **New: Full Playback Controls:** The detail screen includes controls to play, pause, and seek through your recorded sessions, allowing for a thorough review.
* **New: Advanced Session Management:**
    * **Multi-Select & Batch Actions:** Long-press any session to enter selection mode, allowing you to delete multiple recordings at once.
    * **Favorites:** Mark important sessions as favorites with a star icon for quick identification.
    * **Rename Sessions:** You can now rename any saved session for better organization.
* **New: History Search:** A new search bar on the History screen lets you quickly find specific sessions by name.
* **Improvement: Enhanced UI & Accessibility:** The session list items have been redesigned for clarity, now showing a favorite indicator and key stats. The UI also includes better accessibility with localized content descriptions for controls.
* **Improvement: Smooth Chart Scrubbing:** The playback chart's scrubbing and scrolling behavior has been optimized for a smooth and responsive experience.

***

## Version 0.1.0-alpha
*(Released September 22, 2025)*

This is the initial release of Pixel Pulse, establishing the core functionality of a modern, feature-rich, and beautifully designed sound level meter.

#### 📱 Phone
* **New: Real-Time Decibel Meter:** A highly responsive decibel meter provides at-a-glance sound level readings with an expressive, color-coded gauge.
* **New: Live History Chart:** A real-time chart visualizes the last few seconds of sound levels, giving you immediate context for spikes and changes.
* **New: Core Session Statistics:** The meter screen displays essential statistics for the current recording session, including the minimum, average, and maximum decibel levels.
* **New: Recording Controls:** Easily start, stop, and reset your recording session with animated, intuitive action buttons.
* **New: Microphone Calibration:** A calibration feature allows you to apply a decibel offset, ensuring more accurate readings tailored to your device's microphone.
* **New: Configurable Update Speed:** A dedicated button lets you cycle through Slow, Normal, and Fast update speeds for the meter, balancing responsiveness with readability.
* **New: Comprehensive Settings:** A full settings screen provides control over the app's behavior, including:
    * **Theme Selection:** Choose between Light, Dark, or System Default themes.
    * **Keep Screen On:** An option to prevent the device from sleeping while the app is active.
    * **About & Help:** A dedicated section for getting help, providing feedback, and viewing open-source licenses.
* **New: Modern Material 3 Design:** The app is built from the ground up with Material 3, featuring a minimalist design, dynamic color animations, a custom Roboto Flex font for beautiful typography, and an animated splash screen.