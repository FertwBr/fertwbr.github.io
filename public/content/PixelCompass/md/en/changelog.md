# Version History
Track the evolution of Pixel Compass. Here you'll find a detailed log of new features, improvements, and fixes for each version.

## Version 2.1.1
*(Released January 1, 2027)*

Version 2.1.1 delivers a refined Material 3 Expressive overhaul to the floating toolbar customization experience alongside stronger subscription resilience for Pixel Compass Plus members.

From smoother, flicker-free drag-and-drop editing to smarter protection against temporary verification hiccups, this update focuses on everyday polish, accessibility, and uninterrupted access to your tools.

#### 📱 Phone

- **UI & UX Polish**: A redesigned, more expressive toolbar customization experience with smoother interactions and improved accessibility.
  - **Overhauled FAB Toolbar Editor**: Redesigned the toolbar editor with a horizontally scrollable centered dock, a dynamic animated inspection header, and a streamlined single-row bar for available action chips, making it faster and more intuitive to preview and customize your quick actions.
  - **Flicker-Free Drag-and-Drop Reordering**: Introduced a dedicated drag-and-drop state manager that decouples slot reordering from layout recomposition, delivering fluid, responsive rearrangement without visual flicker.
  - **Material 3 Expressive Action Controls**: Updated draggable toolbar items and available action chips with animated surface transitions, tap-to-inspect feedback, direct removal badges, and custom pill surfaces with clear active and disabled states.
  - **Improved Accessibility**: Added descriptive accessibility labels for toolbar action removal controls to provide a clearer experience for screen reader users.
- **Fixes & Stability**: Strengthened subscription continuity and backend diagnostics to prevent false interruptions for Plus subscribers.
  - **Resilient Plus Entitlement Verification**: Prevented temporary App Check or Play Integrity verification failures from revoking active Pixel Compass Plus entitlements or showing false expiration notices when Google Play confirms an active purchase. Cached Plus access and offline verification remain intact, and the app can retry immediately once verification recovers.
  - **Enhanced Backend Error Diagnostics**: Added structured logging for backend verification errors—including error codes and clock-skew detection—to help diagnose and resolve rare verification issues faster.
- **Core & Architecture**: Streamlined internal settings components for cleaner organization and visual consistency.
  - **Standardized Settings Components**: Consolidated settings UI components, previews, and toolbar editor modules into a unified architecture with shared list-item shape utilities, ensuring consistent styling and easier maintenance across the app.

#### ⌚ Wear OS

**Fixes & Stability**: Strengthened subscription continuity and backend diagnostics to prevent false interruptions for Plus subscribers.
  - **Resilient Plus Entitlement Verification**: Prevented temporary App Check or Play Integrity verification failures from revoking active Pixel Compass Plus entitlements or showing false expiration notices when Google Play confirms an active purchase. Cached Plus access and offline verification remain intact, and the app can retry immediately once verification recovers.
  - **Enhanced Backend Error Diagnostics**: Added structured logging for backend verification errors—including error codes and clock-skew detection—to help diagnose and resolve rare verification issues faster.

## Version 2.1.0
*(Released December 30, 2026)*

Pixel Compass 2.1.0 refines the 2.0 experience with a fresh wave of Material 3 Expressive polish, the debut of the new **Amber** color theme across both Phone and Wear OS, smarter winter weather intelligence, and major reliability upgrades to Pixel Compass+ billing and entitlement handling.

From fluid staggered animations and jump-free loading transitions to snow-accurate weather alerts and resilient offline subscription protection, this release focuses on making every daily interaction feel smoother, smarter, and effortlessly dependable across your devices.

#### 📱 Phone

* **New Additions**: Expanding your personalization palette and companion app discovery.
  * **New Amber Theme**: Introduces the warm, vibrant **Amber** theme to the color selector, crafted with full Material 3 tonal palettes for both light and dark modes.
  * **Expanded Free Theme Tier**: Both **System (Dynamic Color)** and **Pixel Blue** are now included as permanent free-tier themes, preserved cleanly without being reset or overwritten during plan changes or settings backups.
  * **Companion App Discovery & Detail Sheets**: Adds full-bleed promotional banners and rich modal detail sheets in Settings to explore companion apps like Pixel Pulse and the Pixel Measure closed beta—complete with custom branding, feature highlights, and screenshot previews.
* **UI & UX Polish**: Smoother motion, expressive loading states, and rock-solid layouts across every screen size.
  * **Expressive Loading & In-Slot Compass Shimmer**: Separates initial screen loading (now powered by a Material 3 Expressive loading indicator) from the compass shimmer skeleton. The shimmer now crossfades seamlessly inside the exact compass bounds across compact, expanded, tabletop, compass-only, and onboarding layouts—backed by smarter sensor-readiness detection to eliminate layout jumps.
  * **Staggered Settings Animations**: Settings categories now glide into view with a subtle, sequential pop-in and fade entrance when the screen first loads, playing once cleanly without re-triggering during scrolling or screen updates.
  * **Fluid Wallpaper Preview Transitions**: Enhances wallpaper configuration previews with coordinated Material 3 Expressive progress indicators, spring-driven scale and fade reveals for single and split views, and smarter dynamic fallback gradients that match chromatic themes cleanly.
  * **Uniform Highlight Banners**: Locks Settings highlight banner cards to a consistent, font-scale-aware height to prevent layout shifts during auto-scrolling, and routes Wear OS and beta promotions to informative detail sheets instead of abruptly opening external links.
* **Core & Architecture**: Upgrading visual foundations and localization quality under the hood.
  * **Full Material 3 Color Scheme Engine**: Consolidates the app's color system into structured Material 3 color schemes with complete surface container roles, delivering sharper contrast and more cohesive tonal depth throughout the interface.
  * **Global Localization Expansion**: Adds full translations across supported languages for the new Amber theme, wallpaper previews, image loading accessibility states, and Pixel Measure highlights, while fixing apostrophe formatting across French, Canadian French, Italian, and Turkish string resources.
* **Fixes & Stability**: Smarter winter weather logic, bulletproofing Pixel Compass+ access, and eliminating background edge cases.
  * **Winter-Accurate Snow Alerts & Trend Insights**: Fixes an issue where precipitation notifications and trend insights displayed rain-specific copy during snowfall. Snow and ice conditions now trigger dedicated snow alerts, snow-clearing insights, and heavy snow warnings—preventing false hydroplaning alerts and properly clearing obsolete snow alerts when precipitation probability drops to 0%.
  * **Resilient Pixel Compass+ Entitlement Protection**: Hardens purchase verification so temporary network hiccups, clock skew, or partial Play Billing query failures never revoke cached Pixel Compass+ access or active authentication tokens, requiring both one-time and subscription checks to succeed before updating entitlement state.
  * **Clearer Purchase Restoration Feedback**: Transient backend or verification issues during purchase restoration now display accurate network or verification error messages instead of generic unknown errors, supported by improved diagnostic logging.
  * **Startup Weather Policy Synchronization**: Fixes a startup race condition by validating persisted Pixel Compass+ credentials immediately at launch, ensuring subscribers receive their proper weather fetch policy right away.
  * **What's New Scroll Animation Fix**: Eliminates blank gaps when scrolling quickly through the What's New screen by dynamically resolving entrance delays so newly visible cards animate immediately.
  * **Installed App Banner Detection**: Adds Android 11+ package visibility support and modern package checks so companion app banners accurately detect already-installed apps and stay out of your way.
  * **Legacy Background Worker Cleanup**: Automatically clears orphaned v1.x widget background tasks during startup maintenance, preventing recurring background errors.

#### ⌚ Wear OS

* **New Additions**: Bringing fresh visual customization directly to your wrist.
  * **New Amber Theme**: Introduces the warm, vibrant **Amber** color theme to Wear OS, tailored with high-contrast Material 3 tones for smartwatch displays.
* **Core & Architecture**: Modernizing the Wear OS theming engine for richer depth and smoother performance.
  * **Full Material 3 Color Scheme Engine**: Upgrades the Wear OS theme system to pre-allocated Material 3 color schemes with complete surface container and dim roles, delivering more refined contrast and faster theme resolution across the watch interface.
  * **Optimized Theme Selection**: Derives theme palette previews directly from the new color schemes and optimizes list scrolling performance in the theme picker.
* **Fixes & Stability**: Refining winter weather intelligence and visual accuracy on your smartwatch.
  * **Winter-Accurate Snow Alerts & Trend Insights**: Fixes an issue where precipitation notifications and trend insights displayed rain-specific copy during snowfall. Snow and ice conditions now trigger dedicated snow alerts, snow-clearing insights, and heavy snow warnings—preventing false hydroplaning alerts and properly clearing obsolete snow alerts when precipitation probability drops to 0%.
  * **Teal Theme Contrast Refinement**: Corrects the dark primary container tone for the Teal theme to improve visual balance and legibility on Wear OS screens.

## Version 2.0.0
*(Released December 25, 2026)*

Welcome to Pixel Compass 2.0.0—the biggest update in the history of the app. Representing four months of dedicated design and engineering, this milestone introduces a complete, immersive Weather experience across both Phone and Wear OS, a powerful live Compass Tracker ecosystem, a refreshed visual identity with realistic magnetic launch physics, and the official arrival of Pixel Compass+ on your smartwatch.

Built from the ground up on a faster, state-driven architecture, Pixel Compass 2.0.0 pairs expressive Material 3 visuals with smarter meteorology, rock-solid offline reliability, and deep customization. Whether you are charting a GPS waypoint on your wrist, arranging frosted-glass weather blocks on a foldable display, or relying on proactive smart alerts throughout your day, everything feels faster, smarter, and effortlessly tailored to you.

#### 📱 Phone

- **New Additions: The Complete Weather Experience**: A brand-new, dedicated Weather destination combining living atmospheric visuals, deep meteorological telemetry, and unmatched layout customization.
  - **Volumetric Living Weather Backgrounds**: Watch your forecast come alive with multi-layered, real-time animated skies featuring volumetric clouds, fog, wind-slanted rain, snow accumulation, lightning, and starry night skies. Rolling 3D terrain creates true horizon occlusion for the sun, moon, and water reflections, while seasons shift on exact astronomical dates (equinoxes and solstices) with falling autumn leaves, spring flora, automatic winter snowscapes, and dedicated scenes for extreme events like heat mirages, frost, tornadoes, and hurricanes.
  - **Dynamic Environmental Easter Eggs**: Discover a lively, weather- and season-reactive world hidden in your background—including a snowman that builds during snowstorms and gradually melts in warmer weather, buoyant sailboats and fishing boats with glowing night lanterns, airplanes with daylight contrails and night navigation strobes, playful loop-de-loop paper planes that react to wind and rain, hemisphere-aware auroras and real-world meteor showers (such as the Perseids and Geminids), migrating V-formation bird flocks, and seasonal Halloween pumpkins.
  - **15 Modular Adaptive Weather Blocks**: Build your ideal dashboard from 15 expressive weather blocks—Current Conditions (with embedded Feels Like bar, temperature range, precipitation highlights, and live insights), Hourly Forecast, Daily Forecast (with dynamic temperature gradients), Precipitation, Wind, UV Index, Solar Intensity, Atmospheric Pressure, Sun & Moon, Humidity, Dew Point, Cloud Cover, Visibility, Location, and Edge-to-Edge Time.
  - **Next-Gen Interactive Charts & Info Dialogs**: Explore rich, surface-agnostic charts that blend seamlessly into solid or frosted-glass cards with smart label collision avoidance, interactive gesture scrubbing with precision haptic ticks, and toggleable legends. Tap metric badges on Wind, UV, and Dew Point blocks to open contextual info dialogs complete with embedded visual trends and Beaufort scale guidance.
  - **Interactive 2D Masonry Weather Layout Editor**: Long-press any block to rearrange your dashboard with pixel-perfect 2D drag-and-drop, resize blocks from any of the four corners across five adaptive sizes (Small, Wide, Tall, Large, and Extra Large), tap empty slots to add new blocks, and experiment freely with full Undo/Redo history and expressive haptic feedback. A floating tool studio lets you customize card transparency (Solid, real-time Frosted Glass, or Auto), icon styles (Legacy, Vibrant, or Immersive), background display modes (Compact, Expanded, Immersive, or Hidden), and typography layouts.
  - **Tier-Aware Dual-Profile Layouts & Guided Onboarding**: Free and Plus layouts are automatically kept separate, with smart default grids tailored to both 2-column phones and 3-column tablets and foldables. A new interactive Weather onboarding tutorial helps you get oriented and personalize your layout right away.
  - **Foldable & Tablet Posture Architecture**: On foldables and large screens, Pixel Compass automatically detects Tabletop and Book modes—pinning current conditions cleanly to one side of the hinge while keeping forecast blocks scrollable on the other, without interrupting live background animations. A new **Mirror Layouts** toggle in User Experience settings lets you choose whether your folded and unfolded screens share one layout or stay completely independent.

- **New Additions: Compass Trackers & Customization**: Transform your compass perimeter into an active navigation and environmental instrument.
  - **Live Celestial Tracking (Sun & Moon)**: Project the real-time azimuth and elevation of the Sun and Moon directly onto the compass dial with dynamic lunar phase and twilight icons. Hemisphere-aware celestial math ensures accurate horizon paths and arc directions for users in both the Northern and Southern Hemispheres.
  - **Intelligent Qibla Navigation**: Track the exact Great-Circle bearing to Mecca directly on your compass, complete with smart regional discovery and easy one-tap toggling in settings.
  - **GPS Waypoint Navigation (Plus)**: Custom bearing indicators now go far beyond static degrees. Enter real-world Latitude and Longitude coordinates to track a live Great-Circle straight-line bearing to any destination, backed by a new segmented coordinate field (supporting DD, DDM, and DMS formats) and a smart clipboard parser that automatically detects, formats, and validates pasted coordinates.
  - **Live Wind Direction Tracker (Plus)**: View real-time wind direction directly on the compass rose with clean visual contrast.
  - **Smart Peripheral Clustering**: When multiple trackers (Sun, Moon, Wind, Qibla, or Waypoint) converge or approach cardinal letters (N, S, E, W), an automatic repulsion engine cleanly clusters and separates them along connected stems so every icon stays crisp and legible.
  - **Compass Layout Priority**: Fundamentally tune the visual hierarchy of your compass with three selectable modes—**Balanced**, **Emphasize Arcs**, and **Emphasize Compass**—dynamically scaling the dial, peripheral readouts, status icons, and corner geometry in real time.
  - **Reorganized 3-Tab Compass Editor**: Customize your instrument effortlessly across three dedicated tabs—**Style**, **Dial**, and **Trackers**—with instant live draft previews before saving.

- **New Additions: Intelligence, App Controls & Support**: Smarter daily guidance, cleaner navigation choices, and a completely upgraded support workflow.
  - **Insight Engine 7.0 & Smart Weather Alerts**: Rebuilt from the ground up for sharper relevance, Insight Engine 7.0 adapts phrasing automatically for compact widgets versus full cards, eliminates repetitive notices with smart deduplication and recalibrated anti-fatigue cooldowns, and expires time-sensitive insights automatically (such as clearing UV advice at sunset). Expanded environmental analysis now tracks snow conditions, thermal comfort, pavement heat, hydroplaning, frostbite risks, rain and snow start/stop transitions, and rapid pressure drops signaling incoming storms—while filtering out routine battery states so important weather alerts stay front and center.
  - **Customizable App Screen Visibility**: Toggle the visibility of the **Weather** and **Level** screens in User Experience settings to streamline main navigation down to only the tools you rely on.
  - **30-Day Pixel Compass+ Settings Backup & Restore**: Your Plus customizations—including complex weather layouts and styling choices—are automatically backed up. Whenever you reactivate Pixel Compass+, a dismissible banner and restore sheet give you a 30-day window to bring your entire setup back with one tap or discard it cleanly.
  - **Revamped Feedback & Support System**: Submit richer reports with new categories (Crash, Performance, Widgets & Wearables, and Refund), attach up to 7 MB of multiple files with thumbnail previews, optionally include diagnostic logs, receive helpful context-aware guidance as you type, and rely on redesigned dark-mode-ready confirmation emails with an automatic email fallback if cloud submission is unavailable.

- **UI & UX Polish**: A bold 2.0.0 design refresh with tactile motion, adaptive typography, and expressive clarity across every screen.
  - **The 2.0.0 Visual Identity & Magnetic Launch Physics**: Pixel Compass sports a completely redesigned app icon suite featuring a symmetrical fluid silhouette, deep blue 3D lighting gradients, and a high-contrast ice-blue center—paired with perfected Material You monochrome and notification icons. On launch, realistic magnetic needle physics replace the old bounce with a crisp, smooth magnetic settle.
  - **Customization Studio & Tactile Selectors**: Settings are cleanly organized into focused tabs featuring fluid, shape-morphing carousel selectors and synchronized haptic feedback.
  - **Modernized Detail Panels & Unit Menus**: Every detail panel features a streamlined inline header with smooth marquee scrolling and compact top-row unit switchers. A new **Condition & Insights** detail panel presents current conditions alongside semantic insight cards for faster reading.
  - **Redesigned "What's New" Experience**: Celebrate updates with an adaptive layout for phones and foldables featuring physics-driven confetti bursts paired with tactile haptic feedback.
  - **Expressive Loading Skeletons & State Screens**: Generic loading spinners have been replaced with shape-matched compass skeletons and layout-mirroring weather shimmer grids. Missing permissions, disabled GPS, and offline states now render with cohesive Material 3 Expressive screens and ergonomic full-width action buttons.
  - **Untruncated Location Titles & Variable Typography**: Location titles automatically strip redundant regional prefixes (such as "State of") and use smooth horizontal marquee scrolling in the top bar so long place names never clip awkwardly. Variable typography dynamically adjusts condition weight to match weather severity, and expanded screens deduplicate top-bar and navigation-rail icons for a cleaner header.

- **Improvements & Performance**: Major precision upgrades, faster launch times, smarter battery conservation, and broader language reach.
  - **16-Point Precision Compass Rose**: Core directional readouts have been upgraded from 8 points to a high-precision 16-point compass rose (such as NNE, SSW, and WSW) for granular heading accuracy.
  - **Hybrid GPS Altitude Tracking & Barometric Precision**: Devices without a dedicated hardware barometer can now track elevation changes accurately using a hybrid GPS offset baseline captured during manual or API calibration. For barometric devices, altitude calculations now derive Sea Level Pressure to eliminate drift at higher elevations, paired with smarter sensor wake-up during calibration.
  - **Time Display Mode & Location Timezone Sync**: Active location timezones are automatically preserved so weather blocks and dual-clock views consistently honor your selected Time Display Mode.
  - **Next-Gen State-Driven Performance & Smooth Scrolling**: Heavy formatting and meteorological calculations run off the main UI thread, weather masonry scrolling virtualizes off-screen blocks, shimmer effects render in the draw phase without layout recompositions, and compass rose rendering eliminates per-frame path allocations and first-frame visual flashes.
  - **Startup Speed, Storage Hygiene & Battery Savings**: Lazy initialization and updated Android baseline profiles significantly accelerate cold launches. Automated startup maintenance caps image cache size (8 MB), trims debug logs, and cleans up completed background jobs to keep storage usage lean.
  - **Smarter Home Screen Widgets**: Event-driven widget updates hydrate data immediately upon placement, adapt typography cleanly for compact widget heights, cycle insights reliably, and automatically pause background weather polling when no At-a-Glance widget is placed on your home screen.
  - **Expanded Global Localization**: Added full language support for **Afrikaans, Albanian, Bengali, Chinese, Marathi, Tamil, Telugu, and Urdu**, alongside comprehensive translations for all 2.0.0 weather, tracker, onboarding, and Plus features across every supported locale (plus refined Portuguese navigation labels).

- **Security & Stability**: End-to-end cloud protection and seamless offline resilience.
  - **Cloud Infrastructure & App Integrity**: Weather, elevation, feedback, and billing services now run through secure Firebase Cloud Functions protected by Google Play Integrity, Firebase App Check, and offline APK signature verification—safeguarding service reliability and user data from modified or unofficial builds.
  - **Offline Pixel Compass+ Protection**: Cryptographic offline verification with silent background renewal ensures your Plus features and home screen widgets stay unlocked seamlessly—even without an internet connection or during device clock skew.
  - **Network Resilience & Smart Caching**: Weather data is stored in dedicated atomic disk caches with smart staleness bounds, strict 15-second network timeouts, and global retry cooldowns that prevent hangs, rate-limit storms, and blank screens during unstable connections.

- **Fixes & Stability**: Resolving long-standing bugs across sensors, weather analysis, navigation, and layout rendering.
  - **Compass & Sensor Reliability**: Fixed an issue where compass headings could freeze at 0° on newer Android versions, balanced sensor lifecycle registrations to eliminate ghost background battery drain, and isolated owner-scoped sensor leases so background tasks never prematurely stop active UI sensors.
  - **Splash Screen & Deep-Link Fixes**: Resolved a startup freeze caused by slow cellular connections during billing checks, fixed cold-start crashes when opening detail panels from widget deep links, and prevented external deep links from breaking navigation bar visibility or leaving unsaved editor states locked.
  - **Accurate Precipitation & Pressure Detection**: Eliminated false-positive rain warnings by requiring measurable precipitation volume alongside probability thresholds, ensured active rain and snow display accurately for Free-tier users, and improved pressure trend detection using 6-hour linear regression.
  - **Layout & Visual Refinements**: Fixed altitude calibration sheets occasionally rendering behind bottom sheets, corrected weather block duplication and transparency sync glitches during editing, fixed dark-mode contrast on UV risk cards, and enforced crisp icon symmetry across dynamic insight cards.

#### ⌚ Wear OS

- **New Additions: Native Weather Experience**: The complete Pixel Compass Weather experience arrives natively on your smartwatch, crafted with Material 3 Expressive precision for circular displays.
  - **15 Modular Weather Blocks on Your Wrist**: Scroll through a full suite of viewport-adaptive weather blocks—Current Conditions (supporting monolithic or split auto-scrolling layouts with Feels Like, temperature range, precipitation highlights, and dynamic insights), Hourly Forecast, Daily Forecast, Wind (with interactive dial, gusts, and Beaufort badges), Precipitation (hybrid volume/probability chart), UV Index, Humidity, Cloud Cover, Visibility, Dew Point (dual-curve comfort chart), Atmospheric Pressure (compared live against your watch's built-in barometer), Sun & Moon (hemisphere-aware celestial arch and moon phase dome), Solar Intensity, Time (with dual-clock comparison), and Location (live coordinates, altitude, and magnetic declination).
  - **15 Interactive Material 3 Expressive Detail Screens**: Tap any weather block to dive into a dedicated, borderless detail view built with unified tonal cards, smart collision-aware charts (including 2D label collision avoidance), and continuous hourly or multi-day breakdowns:
    - **Current, Daily & Hourly Views**: Explore elevated precipitation highlights, thermal insights, a compact Today showcase card with split-pill upcoming day rows, and a 24-hour Min/Max split capsule paired with highlighted current-hour rows.
    - **Wind, Precipitation, Pressure & Visibility**: Inspect side-by-side wind compass telemetry with dual-tone sustained/gust bars, 24-hour precipitation probability curves and 12-hour accumulation bars, live API vs. watch barometer comparisons with 24-hour pressure trends, and clarity factor decks.
    - **UV, Solar, Cloud Cover, Dew Point, Humidity, Sun & Moon, Location & Time**: View semantic UV index badges, solar burn-time callouts, hourly cloud bars, dual-curve dew point vs. humidity graphs, comfort guidance with inline dew point footers, unified celestial horizon and lunar phase cards, GPS telemetry decks, and expressive dual-clock timezone panels.
  - **Immersive Backgrounds, Transient Scroll Hints & Phone Handoff**: Enjoy dynamic atmospheric backgrounds behind your forecast, bold marquee location headers, a transient floating scroll pill that indicates your active block or timeline position as you scroll, and an expandable data source footer that lets you open provider details right on your paired phone.
  - **On-Watch Drag-and-Drop Layout Editor**: Long-press any weather block or tap the edit edge button to rearrange blocks via continuous vertical drag-and-drop with edge auto-scrolling, add or remove blocks, undo or redo edits, and reset layouts—with independent Free and Plus layout storage.
  - **Weather Customization Settings & Smart Alerts**: Fine-tune Weather Backgrounds, Card Layouts, Icon Styles, Current Sub-Items, and proactive Smart Weather Alerts directly from your watch settings.

- **New Additions: Pixel Compass+ on Wear OS**: Your premium experience officially extends to your wrist with effortless cross-device sync.
  - **Seamless Phone-to-Watch Entitlement Sync**: Your active license tier, purchase history, and cryptographic verification sync automatically from your companion phone over the Wearable Data Layer—unlocking live Wind and GPS Waypoint trackers, extended weather blocks, detail charts, and Smart Alerts even when your watch is offline.
  - **3D Flippable License Card & Benefits Showcase**: Tap your subscription card in User Experience settings to trigger a smooth 3D Y-axis flip with haptic feedback and tier-based shimmer, paired with a clean benefits breakdown featuring custom vector icons and ergonomic Material 3 EdgeButtons.

- **New Additions: Compass Trackers & Customization**: Bring full environmental and directional tracking straight to your watch face.
  - **Live Celestial Tracking (Sun & Moon)**: Project the real-time azimuth and elevation of the Sun and Moon directly onto the compass dial with dynamic lunar phase and twilight icons. Hemisphere-aware celestial math ensures accurate horizon paths and arc directions for users in both the Northern and Southern Hemispheres.
  - **Intelligent Qibla Navigation**: Track the exact Great-Circle bearing to Mecca directly on your compass, easily toggled anytime from tracker settings.
  - **GPS Waypoint Navigation (Plus)**: Enter real-world Latitude and Longitude coordinates to track a live Great-Circle straight-line bearing to any destination right from your wrist.
  - **Live Wind Direction Tracker (Plus)**: View real-time wind direction directly on the compass rose, powered by live environmental data.
  - **Smart Peripheral Clustering**: When multiple trackers (Sun, Moon, Wind, Qibla, or Waypoint) converge or approach cardinal letters (N, S, E, W), an automatic repulsion engine cleanly clusters and separates them along connected stems so every icon stays crisp and legible on compact displays.
  - **Compass Layout Priority**: Preview and apply **Balanced**, **Emphasize Arcs**, or **Emphasize Compass** modes using an interactive horizontal pager with peeking neighboring previews, scaling watch arcs, typography, status icons, and the compass dial harmoniously.
  - **Dedicated Tracker Settings & Native Remote Input**: Manage all dial trackers from one dedicated customization screen, input GPS waypoint coordinates via native Wear OS keyboard or voice-to-text with inline validation, and receive proactive toast guidance if prerequisites like Location or Advanced Data are missing.

- **New Additions: Intelligence & App Controls**: Proactive guidance and personalized navigation tailored for quick wrist glances.
  - **Insight Engine 7.0 & Smart Weather Alerts**: Rebuilt from the ground up for sharper relevance, Insight Engine 7.0 adapts phrasing automatically for compact watch surfaces, eliminates repetitive notices with smart deduplication and recalibrated anti-fatigue cooldowns, and expires time-sensitive insights automatically (such as clearing UV advice at sunset). Expanded environmental analysis now tracks snow conditions, thermal comfort, pavement heat, hydroplaning, frostbite risks, rain and snow start/stop transitions, and rapid pressure drops signaling incoming storms—while filtering out routine battery states so important weather alerts stay front and center.
  - **Customizable App Screen Visibility**: Toggle the visibility of the **Weather** and **Level** screens in User Experience settings to streamline main navigation down to only the tools you rely on.
  - **30-Day Pixel Compass+ Settings Backup & Restore**: Your Plus customizations—including complex weather layouts and styling choices—are automatically backed up and ready to restore for 30 days whenever you reactivate Pixel Compass+.

- **UI & UX Polish**: Purpose-built circular ergonomics, expressive Wear Material 3 components, and true OLED clarity.
  - **The 2.0.0 Visual Identity & Magnetic Launch Physics**: Pixel Compass sports a completely redesigned app icon suite featuring a symmetrical fluid silhouette, deep blue 3D lighting gradients, and a high-contrast ice-blue center. On launch, realistic magnetic needle physics replace the old bounce with a crisp, smooth magnetic settle.
  - **Unified Dynamic Onboarding Tour**: Separate per-screen tutorials have been streamlined into a single fluid global onboarding tour that adapts automatically to whichever screens you have enabled, complete with a lightweight weather preview, redesigned directional wrong-way swipe prompts, and deferred subscription pop-ups so nothing interrupts setup.
  - **Overhauled Altitude Calibration & Policy Screens**: Redesigned Altitude Status and full-screen Material 3 Policy screens feature pinned EdgeButtons, clear hybrid GPS/barometer indicators, and specific troubleshooting messages for network, rate-limit, and verification states. Dependent display settings (such as GPS Format and Status Icon) now stay tappable when Advanced Data is off, offering a quick dialog to turn it on directly.
  - **True Black OLED Theme & Expressive Controls**: Enforced pure black (`#000000`) dark theme backgrounds for maximum OLED contrast and battery efficiency, added shape-morphing theme icons, and refined dialog spacing across settings.
  - **Circular Bezel & Max Font-Scale Precision**: Compass status icons dynamically position themselves within safe margins between the watch bezel and compass dial across every Layout Priority, while verification error states dynamically measure text scaling so labels never clip or truncate at maximum system font sizes.
  - **Shape-Matched & Layout-Aware Loading Skeletons**: Replaced generic spinners with draw-phase shimmer skeletons that match your active compass shape and customized weather block layout.

- **Improvements & Performance**: Autonomous watch updates, ultra-smooth swiping, leaner storage, and expanded language support.
  - **16-Point Precision Compass Rose**: Core directional readouts have been upgraded from 8 points to a high-precision 16-point compass rose (such as NNE, SSW, and WSW) across the main dial, Complications, and Tiles.
  - **Hybrid GPS Altitude Tracking & Barometric Precision**: Watches without a dedicated hardware barometer can now track elevation changes accurately using a hybrid GPS offset baseline captured during manual or API calibration. For barometric watches, altitude calculations now derive Sea Level Pressure to eliminate drift at higher elevations, paired with smarter sensor wake-up during calibration.
  - **Time Display Mode & Location Timezone Sync**: Added a dedicated Time Display Mode control in Display Settings backed by persistent location timezone resolution, ensuring every watch weather block honors your preferred time format.
  - **Autonomous Background Syncing**: Periodic background weather syncing keeps your watch tiles, complications, and smart weather alerts fresh automatically, while cached reprocessing lets settings changes update insights instantaneously without extra network calls.
  - **Zero-Jank Pager Transitions & Faster Performance**: Horizontal pager swipes stay silky smooth by deferring heavy weather composition until pages settle, synchronizing compass readiness to eliminate first-frame visual flashes, using drift-free live second tickers, and leveraging updated Android baseline profiles.
  - **Leaner Watch App Size & Storage Hygiene**: Resource shrinking, WebP tile and widget previews, and automated startup cleanup of completed background jobs and temporary cache files keep the watch app lightweight and fast.
  - **Expanded Global Localization**: Added full language support for **Afrikaans, Albanian, Bengali, Chinese, Marathi, Tamil, Telugu, and Urdu**, alongside comprehensive translations for all 2.0.0 weather, onboarding, notification, and Pixel Compass+ experiences across every supported smartwatch locale.

- **Security & Stability**: End-to-end cloud protection and seamless offline resilience.
  - **Cloud Infrastructure & App Integrity**: Weather, elevation, and verification services now run through secure Firebase Cloud Functions protected by Google Play Integrity, Firebase App Check, and offline APK signature verification—safeguarding service reliability and user data from modified or unofficial builds.
  - **Offline Pixel Compass+ Protection**: Cryptographic offline verification ensures your synced Plus features remain unlocked seamlessly on your watch—even when away from your phone or during device clock skew.
  - **Network Resilience & Smart Caching**: Weather data is stored in dedicated atomic disk caches with smart staleness bounds, strict 15-second network timeouts, and global retry cooldowns that prevent hangs, rate-limit storms, and battery drain during weak connectivity.

- **Fixes & Stability**: Rock-solid sensor lifecycles, reliable entitlement sync, and clean visual rendering on every watch face.
  - **Sensor & Ambient Mode Reliability**: Eliminated compass and altitude sensor deadlocks when entering Ambient Mode, isolated owner-scoped sensor leases to prevent premature hardware shutdowns, and resolved `-1°` loading stalls before the first compass reading arrives.
  - **Offline Plus & Entitlement Sync**: Fixed cold-start race conditions where Plus or Legacy users could briefly see locked features before sync completed, ensured offline Plus status is respected for forecasts and background syncs, and added clear localized feedback if the paired phone is unreachable.
  - **Display, Icon Tinting & Navigation Fixes**: Fixed weather background preview icons and multicolor weather icons losing their intended colors, persisted visited Weather page state across horizontal swipes so skeletons don't re-flash, prevented touch leakage during onboarding gestures, and ensured layout priority selection syncs accurately with saved preferences.

## Version 2.0.0 Release Candidate 1
*(Released December 15, 2026)*

Version 2.0.0 Release Candidate 1 marks a major architectural and visual milestone for Pixel Compass, hardening application integrity across both platforms while delivering a complete Material 3 Expressive weather detail suite on Wear OS. Under the hood, this release introduces offline APK signature verification, owner-scoped hardware sensor leases, draw-phase shimmer rendering, and viewport virtualization to eliminate first-frame visual flashes and scrolling jank.

On mobile, weather layouts now adapt natively to expanded and foldable screens with tier-aware default indexing, while the compass rendering pipeline eliminates per-frame path allocations. On Wear OS, users gain 15 dedicated interactive weather detail screens powered by a unified tonal component library, smart collision-aware charting primitives, transient scroll hints, and rigorous circular bezel and font-scale compliance.

#### 📱 Phone

* **New Additions**: Expanded layout support for large screens and upgraded visual loading states across the compass and weather experiences.
  * **Expanded & Foldable Default Weather Layouts**: Added `expandedDefaultBlocks` in `WeatherLayoutDefaults` tailored for 3-column expanded and foldable displays (promoting `block_precip` and `block_uv` to `WIDE` spans) alongside updated 2-column mobile `defaultBlocks`. Introduced tier-aware `getDefaultLayout(isPlusUser, isExpandedScreen)` to filter subscription-gated blocks and re-index block ordering contiguously.
  * **Shape-Matched Compass Loading Skeleton**: Introduced `CompassLoadingSkeleton` during `CompassLayoutType.Loading`, replacing the generic spinner with a shimmer placeholder that dynamically matches the active `selectedCompassStyle` (with `DEFAULT` fallback) and `layoutPriority` scale exposed via `CompassScreenStateBundle`.

* **Core & Architecture**: Hardened security verification, isolated hardware sensor lifecycles, and modularized weather and detail panel architectures.
  * **Offline APK Signature Verification**: Exposed `PLAY_SIGNING_SHA256` via `BuildConfig` from `local.properties` (with quote normalization) and injected `AppSignatureVerifier` into application `onCreate` to verify the official Play App Signing SHA-256 certificate offline at startup without impacting Google Play review environments. Updated `AppSignatureVerifier` in the shared module to inject `Application` directly instead of `@ApplicationContext Context` and query `PackageManager.GET_SIGNING_CERTIFICATES` without legacy pre-API 28 branching.
  * **Unified App Verification & Plus Entitlement Guards**: Aligned integrity checks, billing states, and Plus feature gating with the shared `AppVerificationStateHolder` across platforms so Play Integrity and App Check failures consistently gate Plus entitlements without locking out offline users or wiping cached JWTs on device clock skew.
  * **Owner-Scoped Sensor Leases**: Refactored `SensorDataManager` to support `startListening(owner)` and `stopListening(owner)` backed by a synchronized set of active owners alongside legacy reference counting. Hardware sensor listeners now remain registered until both `activeOwners` and `activeListeners` reach zero, preventing unowned background `stopListening()` calls from prematurely shutting down active UI sensors.
  * **Modularized Detail Panels & `PremiumForecastChartGate`**: Extracted `PremiumForecastChartGate` to centralize subscription validation, loading states, and error handling for premium forecast charts. Modularized inline Compose hierarchies into focused sub-composables across all 13 weather and compass detail panels (Cloud Cover, Compass, Dew Point, Feels Like, Humidity, Location, Precipitation, Pressure, Temperature, Time, UV, Visibility, and Wind).
  * **Unified Default Layout Delegation**: Removed the legacy abstract `WeatherLayoutFactory` hierarchy from `WeatherLayoutMigrationManager`, delegating `getMobileDefaultLayout` and `getExpandedDefaultLayout` directly to `WeatherLayoutDefaults.getDefaultLayout`.

* **Performance & Optimizations**: Eliminated per-frame allocations, off-screen composition overhead, and layout-phase shimmer recompositions.
  * **Weather Masonry Grid Virtualization**: Virtualized off-screen blocks in `WeatherMasonryGrid` by passing `rememberLazyGridState()` from `ResponsiveWeatherGrid` and tracking viewport offsets via `MASONRY_GRID_ITEM_KEY` and `derivedStateOf`. In view mode, only visible blocks plus a `320dp` overscan buffer are composed (wrapped in `key(blockConfig.id)`), while edit mode retains full composition to preserve drag-and-drop and resize state.
  * **Zero-Allocation Compass Rose Rendering & First-Frame Sync**: Updated `CompassRose` to resolve canvas bounds synchronously via `BoxWithConstraints` to eliminate first-frame size flashes, replaced snapshot-mutating `derivedStateOf` angle tracking with `MonotonicAngleTracker`, and cached `arrowPath` and `arrowBounds` in `CompassRoseGraphics.drawCenterArrowsAndText` to eliminate per-frame `Path` allocations during dial rotation.
  * **Draw-Phase Shimmer Consolidation**: Refactored the shared `Modifier.shimmerEffect` to render animated gradients inside `drawBehind` rather than layout-positioned backgrounds, preventing per-frame recompositions. Added an overload supporting custom color lists and easing curves, and removed redundant local shimmer implementations in `WeatherLoadingState` and `FlippableLicenseCard`.

* **UI & UX Polish**: Refined typography overflow handling, scroll-driven animations, and error-state ergonomics.
  * **Untruncated Location Title Formatting**: Added `parseLocationParts` in `LocationTitleFormatter` and updated `LocationBlockMapper` to preserve complete primary and secondary location names for multi-line blocks. Updated `formatTitle` to omit the secondary region string entirely rather than truncating mid-word when exceeding length limits, and extracted `"State of"` stripping into `REGION_PREFIX` constants.
  * **Top Bar Location Marquee**: Added horizontal marquee scrolling fallback for the primary location title in `PixelCompassTopBar` to prevent strict ellipsis clipping on narrow viewports, and updated `WeatherScreenStateHolder` to format titles via `parseLocationParts` while properly tracking `defaultTitle`.
  * **Weather Tutorial Button Reveal Refinement**: Updated `ContextualTopButtonSlot` in `WeatherTutorialBottomSheet` with custom layout measurement, bottom-anchored scaling, and fade transitions to eliminate border clipping while scrolling. Replaced `enabled` with `isInteractive` in `WeatherTutorialTopActionButton` and `AnimatedOutlinedShapeButton` so buttons maintain active styling during transitions while gating tap execution.
  * **Error State Button Ergonomics**: Updated action buttons in `ErrorState` and `WeatherErrorCard` to use `fillMaxWidth()`, `heightIn(min = 48.dp)`, and `TextAlign.Center` to cleanly accommodate varying localized labels.

* **Fixes & Stability**: Resolved sensor registration leaks during screen navigation and permission transitions.
  * **Compass Screen Sensor Lifecycle Balancing**: Tracked active client registration via `isClientRegistered` inside `DisposableEffect(lifecycleOwner, hasLocationPermission)` in `CompassScreen`, guaranteeing that `compassViewModel.unregisterClient` is cleanly invoked in `onDispose` when navigating away or when location permission states change during startup.

#### ⌚ Wear OS

* **New Additions**: Delivered a full interactive Material 3 Expressive weather detail ecosystem, transient scroll feedback, and layout-aware loading skeletons.
  * **Interactive Weather Detail Suite (15 Dedicated Panels)**: Introduced the `WeatherDetail` navigation route, borderless `WearWeatherDetailScreen` scaffold (supporting optional `titleOverride`, localized headers, data source footers, and `WearDetailConfirmationOverlay`), and `WearWeatherDetailContentDispatcher` routing taps across 15 new detail screens:
    * **Current Conditions (`WearCurrentDetailContent`)**: Features a hero overview, elevated precipitation highlights, weather insights, daily temperature range, feels-like comparisons, and `combinedClickable` long-press gesture support (`onLongClick`) with immersive ripple suppression routed through `WearWeatherBlockRenderer` and `WearNormalWeatherBlockItem`.
    * **Daily & Hourly Forecasts (`WearDailyDetailContent`, `WearHourlyDetailContent`)**: Features a compact Today tonal showcase card with asymmetric split-pill upcoming day rows, alongside an asymmetric 24-hour Min/Max split capsule paired with `WearTemperatureRangeBar` and highlighted current-hour rows.
    * **Wind & Precipitation (`WearWindDetailContent`, `WearPrecipitationDetailContent`)**: Delivers a side-by-side wind compass hero with unified tonal direction/gust telemetry, 12-hour wind forecast chart, and dual-tone sustained/gust intensity bars; plus an asymmetric precipitation hero deck, peak accumulation highlight card, 24-hour probability curve, and 12-hour accumulation bar chart.
    * **UV Index, Solar Intensity & Cloud Cover (`WearUvDetailContent`, `WearSolarDetailContent`, `WearCloudCoverDetailContent`)**: Adds compact hero headers, semantic UV index badges, solar intensity hero ring badge with guidance cards and burn-time callout, and an animated smart hourly cloud coverage bar chart.
    * **Dew Point & Humidity (`WearDewPointDetailContent`, `WearHumidityDetailContent`)**: Adds a dual-curve dew point vs. relative humidity chart with 2D bounding-box label collision avoidance, alongside a humidity comfort guidance card with inline dew point footer and 24-hour wave chart.
    * **Sun & Moon (`WearSunMoonDetailContent`)**: Displays the celestial arch (`WearSunMoonPathChart` with optional `cycleMoonPhaseInDome`), a unified horizon deck, an elevated tonal Moon Phase card, and compact upcoming sunrise/sunset rows.
    * **Atmospheric Pressure, Visibility, Location & Time (`WearPressureDetailContent`, `WearVisibilityDetailContent`, `WearLocationDetailContent`, `WearTimeDetailContent`)**: Adds API vs. device barometer comparison and 24-hour pressure curve, visibility clarity hero with borderless factor icons and hourly forecast chart, GPS coordinates and regional telemetry deck, and an expressive primary digital clock with dual-clock comparison and timezone identity details.
  * **Transient Scroll Hints (`WearScrollHint`)**: Implemented a floating pill indicator that surfaces active weather block titles in `WearWeatherScreenContent` and timeline keys in `WearWeatherDetailScreen` while scrolling `ScalingLazyColumn`.
  * **Dynamic Weather Loading Skeleton**: Replaced the static circular spinner in `WeatherLoadingState` with a dynamic, shimmer-animated skeleton that mirrors the user's customized block sequence, Plus entitlements, background mode, and viewport-adaptive card sizes.
  * **Shape-Matched Compass Loading Skeleton**: Added `WearCompassLoadingSkeleton` in the dedicated components package, rendering a shimmer placeholder matched to the active compass shape (with `DEFAULT` fallback) instead of a generic spinner.

* **Core & Architecture**: Hardened security verification, standardized Wear Material 3 Expressive primitives, and coordinated startup navigation gates.
  * **Offline APK Signature Verification**: Exposed `PLAY_SIGNING_SHA256` via `BuildConfig` from `local.properties` (with quote normalization) and injected `AppSignatureVerifier` into application `onCreate` to verify the official Play App Signing SHA-256 certificate offline at startup without impacting Google Play review environments. Updated `AppSignatureVerifier` in the shared module to inject `Application` directly instead of `@ApplicationContext Context` and query `PackageManager.GET_SIGNING_CERTIFICATES` without legacy pre-API 28 branching.
  * **Unified App Verification & Plus Entitlement Guards**: Aligned integrity checks, billing states, and Plus feature gating with the shared `AppVerificationStateHolder` across platforms so Play Integrity and App Check failures consistently gate Plus entitlements without locking out offline users or wiping cached JWTs on device clock skew.
  * **Wear Plus Revocation & Offline Guarding**: Wired Plus revocation payloads in `WearableDataListenerService`, gated offline JWT and Plus UI preferences in `WearPlusFeatureGuard` and `WearPreferencesStateProvider` (defaulting free compass shapes to `"DEFAULT"`), and added dedicated clock-skew guidance in `AppVerificationErrorState`.
  * **Owner-Scoped Sensor Leases**: Refactored `SensorDataManager` to support `startListening(owner)` and `stopListening(owner)` backed by a synchronized set of active owners alongside legacy reference counting. Hardware sensor listeners now remain registered until both `activeOwners` and `activeListeners` reach zero, preventing unowned background `stopListening()` calls from prematurely shutting down active UI sensors.
  * **Shared Wear Detail Component Library & Smart Charting Engine**: Introduced `WearDetailCommonConstants`, `WearDetailCapsulePill`, `WearDetailHourlyRowContainer`, `WearDetailTimeSlot`, `WearDetailInfoCallout`, `WearDetailProportionalBar`, and borderless `WearDetailTonalCard` (expressing hierarchy purely through tonal elevation with `DIVIDER_ALPHA = 0.28f`). Expanded `WearChartRenderer` with `calculateWearEnclosedAreaPath`, `selectSmartWearChartIndices`, `drawWearPoint`, `drawWearIndicatorLine`, `WearLabelCollisionManager`, and 2D bounding-box collision resolution (`occupiedLabelBounds`, `computeLabelRect2D`) to prevent cross-series label overlap. Extracted `resolveWearPressureTrendColor` into `WearPressureTrendColorResolver` to eliminate duplication.
  * **Startup Gate & Policy Check Coordination**: Added `hasCompletedInitialCheck` in `PolicyManager` (exposed via `WearMainViewModel`), decoupled onboarding completion from automatic policy acceptance in `WearPreferencesHandler`, and gated Wear OS subscription and policy screen navigation until initial policy checks, onboarding, and permissions complete.
  * **Wear Policy Screen Material 3 Migration**: Migrated `WearPolicyScreen` and its subcomponents from legacy Wear Material (`Chip`) to Wear Compose Material 3 (`FilledTonalButton`, M3 color/typography tokens, extracted spacing constants, and stable list item keys).
  * **Compass Display State Decoupling & Package Cleanup**: Introduced immutable `WearCompassDisplayState` and refactored Wear `CompassScreen` into focused lifecycle, mode resolution, and routing composables. Corrected `WearWeatherClickableCard`'s package namespace to `io.github.fertwbr.pixelcompass.wear.presentation.components.weather.cards` and updated references in `WearMockWeatherBlock`.

* **Performance & Optimizations**: Eliminated pager swipe jank, first-frame compass flashes, and shimmer recompositions.
  * **Zero-Jank Pager Transitions & Draw-Phase Shimmer**: Refactored Wear OS `Modifier.shimmerEffect` to draw inside `drawBehind` without `onGloballyPositioned` or per-frame recompositions. Wired `isPageSettled` from `WearMainPager` into `WeatherScreen` to display the lightweight skeleton during horizontal swipes and defer heavy `WearWeatherSuccessSection` composition and weather sync activation until the pager settles.
  * **Synchronized Compass Readiness & First-Frame Bounds**: Updated `WearCompassDisplay` to compute `canvasSize` synchronously via `BoxWithConstraints` and removed duplicate ViewModel collection, while waiting for both preference loading and valid sensor data before revealing the dial to eliminate two-state visual flashes.

* **UI & UX Polish**: Refined default block layouts, tonal typography, and marquee scrolling for round watch faces.
  * **Untruncated Location Title Formatting**: Added `parseLocationParts` in `LocationTitleFormatter` and updated `LocationBlockMapper` to preserve complete primary and secondary location names for multi-line blocks. Updated `formatTitle` to omit the secondary region string entirely rather than truncating mid-word when exceeding length limits, and extracted `"State of"` stripping into `REGION_PREFIX` constants.
  * **Expanded Default Weather Layout**: Added `SOLAR_INTENSITY`, `PRESSURE`, `SUN_MOON`, `LOCATION`, and `TIME` to Wear OS `defaultBlocks`, swapped the default wind and precipitation order, and applied contiguous `order` re-indexing in `getDefaultLayout()` after filtering Plus-restricted blocks.
  * **Inline Telemetry & Simplified Headers**: Replaced pill badges in `WearWideLocationBlock` and `WearWideTimeBlock` with clean inline telemetry rows (`WearLocationInlineMetric`, `WearTimeMetadataLine`, `WearDualClockRow`). Simplified `WearWeatherListHeader` to render a bold primary location title using `basicMarquee()` with `softWrap = false` and `TextOverflow.Clip` (also applied across `WearWeatherDetailScreen` and Sun & Moon labels), and extracted `HEADER_FADE_DURATION_MS`.
  * **Expressive Detail Rhythm**: Removed hairline dividers (`WearWeatherDetailDivider`, `WearOptionalDetailDivider`) across detail panels, increased `DETAIL_ITEM_VERTICAL_SPACING` from `10.dp` to `14.dp`, introduced `WearCurrentThermalTokens` tonal icon micro-badges, and streamlined Daily and Hourly detail screens by removing redundant trend charts in favor of compact tonal cards and split telemetry layouts.

* **Fixes & Stability**: Resolved critical Wear OS sensor deadlocks, circular bezel clipping, pager sync bugs, and icon tinting issues.
  * **Premature Sensor Shutdown & `-1` Azimuth Loading Deadlock**: Bound `WearSensorLifecycleManager` to an explicit `WEAR_UI_OWNER` lease on `SensorDataManager`, resolved `activeMainPage` dynamically in `AppNavigation` from `showLevelScreen` and `showWeatherScreen` instead of hardcoded indices, and required `uiAzimuth >= 0f` and non-null `compassData` before transitioning out of `WearCompassLoadingSkeleton`.
  * **Status Icon Bezel Clipping Across Layout Priorities**: Replaced fixed horizontal offsets in `WearStatusLayer` with `BoxWithConstraints` and `resolveStatusHorizontalOffset` (clamping icon centers to a `2dp` bezel safety margin), passed `effectiveCompassRadiusFactor` from `WearCompassDisplay`, and tuned `ResolvedLayoutMetrics` icon scales (`0.85f` BALANCED, `1.10f` EMPHASIZE_ARCS, `0.65f` EMPHASIZE_COMPASS) to prevent bezel clipping and dial overlap.
  * **Bezel & Max Font-Scale Compliance in `AppVerificationErrorState`**: Applied circular safe-area insets (15% horizontal, 17% vertical) to stay strictly inside the round bezel and clear `TimeText` and `HorizontalPageIndicator`. Added dynamic text measurement via `rememberTextMeasurer` to step down layout tiers (standard, compact, title-with-icon, title-only) so text never clips or truncates with ellipses at maximum system font scales without introducing pager-conflicting scrolling.
  * **Layout Priority Picker Sync & Adjacent Previews**: Keyed `remember(allPriorities, savedPriority)` for `isCurrentPageApplied` and added a `rememberSaveable`-guarded one-shot `LaunchedEffect` to scroll `HorizontalPager` to the persisted priority once preferences load. Adjusted `HorizontalPager` (`58.dp` horizontal padding, `6.dp` page spacing, `beyondViewportPageCount = 1`, `74.dp` preview container) and replaced `onSizeChanged` with `BoxWithConstraints` in `LayoutPriorityPreview` so neighboring previews peek cleanly on the first frame.
  * **Weather Settled State Persistence**: Changed `hasSettledOnce` in Wear `WeatherScreen` from `remember` to `rememberSaveable` so `HorizontalPager` preserves visited state across off-screen page disposals and avoids re-flashing the loading skeleton when swiping back.
  * **Weather Background Preview Icon Tinting**: Registered `custom_icon_preview_bg_*` drawables (compact, expanded, hidden, immersive) in `IconTintResolver.isIconTintable` so `WeatherSettingsScreen` and `WeatherBackgroundSettingsScreen` properly tint them with `MaterialTheme.colorScheme.primary` instead of raw white.

## Version 2.0.0 Beta 13
*(Released December 6, 2026)*

Version 2.0.0 Beta 13 delivers a major under-the-hood architectural overhaul alongside aggressive binary size, memory, and storage optimizations across both Phone and Wear OS. The monolithic preferences layer has been decomposed into clean, domain-scoped repositories backed by dedicated file-based weather JSON caching, while tightened R8 rules, resource shrinking, WebP asset conversions, and automated startup maintenance significantly reduce APK footprint and disk usage.

On Wear OS, this beta also brings full **Time Display Mode** support with accurate location timezone resolution, a smarter interactive prompt for enabling **Advanced Data** from dependent display settings, refined Material 3 dialog ergonomics, and comprehensive multi-language localization spanning onboarding, weather customization, notifications, and Pixel Compass+.

#### 📱 Phone
* **Core & Architecture:** A comprehensive refactoring of data persistence, domain modeling, and App Check build isolation for cleaner maintainability and faster runtime I/O.
  * **Modular Preferences Architecture:** Refactored `UserPreferencesRepository` into a clean facade delegating to specialized, domain-scoped repositories—`AppPreferencesRepository`, `WeatherPreferencesRepository`, `CompassPreferencesRepository`, `InsightsPreferencesRepository`, `SubscriptionPreferencesRepository`, and `WearPreferencesRepository`. Removed redundant explicit repository providers from DI modules and centralized DataStore access in `DataStoreExtensions.kt` with corruption recovery and safe reactive helpers (`safeData`, `observeValue`, `observeNullableValue`, `observeEnum`, `setValue`), alongside a new `PreferencesSerializers` helper for structured layout and map serialization.
  * **File-Backed Weather JSON Caching:** Introduced `WeatherCacheDataSource` to offload current and forecast weather JSON payloads from DataStore into dedicated disk files protected by `Mutex` synchronization and atomic temporary-file writes, while automatically purging legacy DataStore cache keys through `WeatherPreferencesRepository`.
  * **Domain Model Decoupling:** Relocated core enums and data classes out of the preferences data layer into dedicated domain packages (`shared.domain.model`, `shared.domain.model.units`, and `shared.domain.model.altitude`), including `PressureUnit`, `AzimuthUnit`, `WindSpeedUnit`, `GpsCoordinateFormat`, `AltitudeReferenceSource`, `AltitudeReferenceData`, `ThemeSetting`, `TimeDisplayMode`, `FeedbackDraft`, and `CompassLayoutPriority`.
  * **Build-Variant AppCheck Isolation:** Split `AppCheckProvider` out of the `main` source set into dedicated `debug` (`DebugAppCheckProviderFactory`) and `release` (`PlayIntegrityAppCheckProviderFactory`) variants, isolating debug dependencies to `debugImplementation` and relocating the release provider into its proper package directory (`app/src/release/java/io/github/fertwbr/pixelcompass/`).
* **Performance & Build Optimizations:** Aggressive shrinking, cache bounding, and startup hygiene to keep storage usage low and release builds lean.
  * **Startup Storage Maintenance & Coil Cache Cap:** Implemented `ImageLoaderFactory` in `PixelCompassApplication` to cap Coil's disk cache at 8 MB (automatically evicting oversized caches on existing installations), added startup pruning for completed WorkManager entries and orphaned temporary weather cache files, and restricted release WorkManager logging to errors only.
  * **R8 Rule Tightening & Log Stripping:** Removed overly broad R8 keep directives for Moshi, Okio, Coroutines internals, Composable names, Android Views/components, and shared preferences while safeguarding app enums and OSS Licenses, and configured release builds to strip verbose and debug Timber log calls.
  * **Narrowed Shared R8 Consumer Rules:** Refined `shared/consumer-rules.pro` to keep only DTOs, insight models, `@JsonClass`-annotated types, and shared enums, allowing R8 to strip unused platform-specific preference code during release compilation.
  * **Packaging & Dependency Cleanup:** Configured `localeFilters` and safe packaging resource excludes in `app/build.gradle.kts`, removed the unused `androidx.databinding` compiler dependency, and deleted the duplicate `roboto_flex_variable.ttf` font file from `app/src/main/res/font` so typography relies solely on `uicommon`'s single source of truth.
* **Localization:** Expanded multi-locale string coverage across onboarding, feedback, navigation, and Pixel Compass+ backup flows.
  * **User Feedback & Weather Tutorial Translations:** Added localized string resources across supported locale files (`values-*`) for the user feedback flow (report types, attachment handling, order verification tips) and the weather tutorial onboarding flow (feature highlights, layout customization tips, Plus upgrade incentives, and weather tab visibility options).
  * **Navigation Visibility & Plus Backup Translations:** Added localized strings across supported locales for toggling main navigation screen visibility (Weather and Level) and for the Pixel Compass+ settings backup and restore UI, including banners, bottom sheets, actions, and expiration indicators.
* **Fixes & Stability:** Targeted fixes for timezone accuracy, log memory safety, Gradle configuration, and regional string resources.
  * **Location Timezone Persistence:** Updated `CoreWeatherHandler` to persist the active location's IANA timezone ID from current weather responses (with automatic startup backfill from cached JSON if empty) into `UserPreferencesRepository`, ensuring consistent timezone access for `TimeDisplayMode`.
  * **Thread-Safe & Size-Capped Debug Logger:** Enforced a 512 KB maximum size on `app_debug_log.txt` in `FileLogger` with automatic tail trimming to 256 KB on startup and writes to prevent OOM risks from oversized legacy logs, and synchronized file I/O using a `Mutex` and a thread-safe `DateTimeFormatter`.
  * **Standardized Gradle Locale Filters:** Updated `localeFilters` in Gradle build scripts to standard Android resource qualifier formats—applying the `r` region prefix (e.g., `bn-rBD`, `en-rAU`, `zh-rCN`), adopting BCP 47 syntax (`b+fil`) for Filipino, and removing the redundant `id` tag in favor of `in`.
  * **Clean ListenableFuture Dependency Resolution:** Removed the global `listenablefuture`-to-empty substitution from the root `build.gradle.kts` so modules that no longer pull full Guava retain the lightweight `listenablefuture:1.0` artifact required by WorkManager and Firebase without class conflicts.
  * **Regional English Compass Priority Keys:** Corrected mismatched string resource keys (`compass_layout_priority_emphasize_arcs` and `compass_layout_priority_emphasize_compass`) across regional English locales (`en-rAU`, `en-rCA`, `en-rGB`, `en-rIN`).

#### ⌚ Wear OS
* **New Additions:** Enhanced Display settings with location-aware time display controls and seamless inline prompts for dependent features.
  * **Time Display Mode Support:** Exposed `timeDisplayMode` across `WearPreferencesState`, `WearPreferencesStateProvider`, `WearPreferencesHandler`, and `WearSettingsViewModel`, and updated `WearWeatherViewModel` to resolve `locationZoneId` (with fallback to `currentConditions.timeZone.id`) so every Wear OS weather block respects the selected time display mode. Added a Wear OS-tailored **Time Display Mode** `SwitchButton` and explanatory `InfoText` under Display settings.
  * **Interactive Advanced Data Prompt:** Created `EnableAdvancedDataDialog` following Wear Material 3 patterns and registered `Screen.EnableAdvancedData` in `AppDestinations` and `AppNavHost`. Updated **GPS Format** and **Show Status Icon** in `DisplaySettingsScreen` to remain clickable with dimmed styling when Advanced Data is off, allowing users to enable Advanced Data directly from the dialog.
* **UI & UX Polish:** Visual and ergonomic refinements across Wear OS settings screens and modal dialogs.
  * **Settings Dialog Layout & Padding:** Updated `ScalingLazyColumn` in `AdvancedDataDialog`, `DisableRegionalFormatsDialog`, and `EnableAdvancedDataDialog` to respect `scaffoldPadding.calculateBottomPadding()`, disabled `autoCentering`, increased horizontal content padding to `12.dp`, and explicitly center-aligned header text with `onSurfaceVariant` description styling in `AdvancedDataDialog`.
  * **Optional Icons in InfoText:** Added a nullable `icon` parameter to the `InfoText` composable (defaulting to `Icons.Outlined.Info`) and passed `icon = null` for the regional formats and time display mode hints in `DisplaySettingsScreen` for a cleaner layout.
  * **Reusable Display Button Styling:** Refactored `DisplaySettingsScreen` to extract and reuse `activeButtonColors` and `dimmedButtonColors`, eliminating duplicated color declarations across unit, advanced data, and compass calibration controls.
* **Core & Architecture:** A comprehensive refactoring of data persistence, domain modeling, and App Check build isolation for cleaner maintainability and faster runtime I/O.
  * **Modular Preferences Architecture:** Refactored `UserPreferencesRepository` into a clean facade delegating to specialized, domain-scoped repositories—`AppPreferencesRepository`, `WeatherPreferencesRepository`, `CompassPreferencesRepository`, `InsightsPreferencesRepository`, `SubscriptionPreferencesRepository`, and `WearPreferencesRepository`. Removed redundant explicit repository providers from DI modules and centralized DataStore access in `DataStoreExtensions.kt` with corruption recovery and safe reactive helpers (`safeData`, `observeValue`, `observeNullableValue`, `observeEnum`, `setValue`), alongside a new `PreferencesSerializers` helper for structured layout and map serialization.
  * **File-Backed Weather JSON Caching:** Introduced `WeatherCacheDataSource` to offload current and forecast weather JSON payloads from DataStore into dedicated disk files protected by `Mutex` synchronization and atomic temporary-file writes, while automatically purging legacy DataStore cache keys through `WeatherPreferencesRepository`.
  * **Domain Model Decoupling:** Relocated core enums and data classes out of the preferences data layer into dedicated domain packages (`shared.domain.model`, `shared.domain.model.units`, and `shared.domain.model.altitude`), including `PressureUnit`, `AzimuthUnit`, `WindSpeedUnit`, `GpsCoordinateFormat`, `AltitudeReferenceSource`, `AltitudeReferenceData`, `ThemeSetting`, `TimeDisplayMode`, `FeedbackDraft`, and `CompassLayoutPriority`.
  * **Build-Variant AppCheck Isolation:** Split `WearAppCheckProvider` out of the `main` source set into dedicated `debug` (`DebugAppCheckProviderFactory`) and `release` (`PlayIntegrityAppCheckProviderFactory`) variants, and moved it into its proper package directory.
* **Performance & Build Optimizations:** Significant watch APK reduction, reflection removal, WebP asset conversion, and automated background maintenance.
  * **Resource Shrinking & Reflection Removal:** Enabled `isShrinkResources` in Wear release builds, configured `localeFilters` and safe packaging excludes, replaced `moshi-kotlin` with codegen-only Moshi to drop the heavy `kotlin-reflect` dependency, and moved Compose and Tiles tooling to `debugImplementation`.
  * **R8 Rule Tightening & Log Stripping:** Removed redundant wildcard R8 keep rules for Moshi, Okio, Coroutines internals, Composable names, shared preferences, and Android components already handled by AAPT2 and library consumer rules, and stripped Timber verbose and debug log calls in release builds.
  * **Narrowed Shared R8 Consumer Rules:** Refined `shared/consumer-rules.pro` to keep only DTOs, insight models, `@JsonClass`-annotated types, and shared enums, allowing R8 to strip unused platform-specific preference code during release compilation.
  * **WebP Tile & Widget Previews:** Converted Tile preview drawables (`tile_altitude_preview`, `tile_compass_preview`) and Widget preview drawables (`widget_altitude_large_preview`, `widget_altitude_small_preview`, `widget_compass_large_preview`, `widget_compass_small_preview`) from PNG to WebP to further reduce watch APK size.
  * **Startup Storage Maintenance:** Added startup maintenance in `WearPixelCompassApplication` to prune completed WorkManager jobs, clean up orphaned temporary weather cache files, and limit release WorkManager logs to errors only.
* **Localization:** Full multi-language coverage across all Wear OS onboarding, weather, settings, and Pixel Compass+ flows.
  * **Onboarding & Display Settings Translations:** Added localized strings across all Wear OS locale files (`values-*`) for global onboarding steps, navigation hints, Time Display Mode settings, and Advanced Data prompt dialogs.
  * **Weather Attribution & Layout Editor Translations:** Added localized strings across Wear OS locales for weather provider attributions, update timestamps, regional restriction disclaimers, weather editor actions, block management options, and layout reset confirmation prompts.
  * **Weather & Notification Settings Translations:** Added localized strings for weather settings, location permissions, GPS status banners, smart alerts, and notification permission rationales across supported watch locales.
  * **Pixel Compass+ & Subscription Translations:** Added localized strings across all Wear OS locales for Pixel Compass+ feature dialogs, welcome and showcase screens, backup restoration prompts, and subscription expiration notices.
  * **Navigation Visibility & Plus Backup Translations:** Added localized strings across supported locales for toggling main navigation screen visibility (Weather and Level) and for the Pixel Compass+ settings backup and restore UI, including banners, bottom sheets, actions, and expiration indicators.
* **Fixes & Stability:** Targeted fixes for timezone accuracy, log memory safety, Gradle configuration, and regional string resources.
  * **Location Timezone Persistence:** Updated `CoreWeatherHandler` to persist the active location's IANA timezone ID from current weather responses (with automatic startup backfill from cached JSON if empty) into `UserPreferencesRepository`, ensuring consistent timezone access for `TimeDisplayMode`.
  * **Thread-Safe & Size-Capped Debug Logger:** Enforced a 512 KB maximum size on `app_debug_log.txt` in `FileLogger` with automatic tail trimming to 256 KB on startup and writes to prevent OOM risks from oversized legacy logs, and synchronized file I/O using a `Mutex` and a thread-safe `DateTimeFormatter`.
  * **Standardized Gradle Locale Filters:** Updated `localeFilters` in Gradle build scripts to standard Android resource qualifier formats—applying the `r` region prefix (e.g., `bn-rBD`, `en-rAU`, `zh-rCN`), adopting BCP 47 syntax (`b+fil`) for Filipino, and removing the redundant `id` tag in favor of `in`.
  * **Clean ListenableFuture Dependency Resolution:** Removed the global `listenablefuture`-to-empty substitution from the root `build.gradle.kts` so modules that no longer pull full Guava retain the lightweight `listenablefuture:1.0` artifact required by WorkManager and Firebase without class conflicts.
  * **Regional English Compass Priority Keys:** Corrected mismatched string resource keys (`compass_layout_priority_emphasize_arcs` and `compass_layout_priority_emphasize_compass`) across regional English locales (`en-rAU`, `en-rCA`, `en-rGB`, `en-rIN`).

## Version 2.0.0 Beta 12
*(Released December 3, 2026)*

Pixel Compass 2.0.0 Beta 12 introduces a comprehensive Weather onboarding experience on mobile, streamlines Wear OS onboarding into a unified dynamic tour, and adds a 30-day restoration window for Plus settings backups. Under the hood, this release overhauls preference stream type safety on the watch, eliminates weather forecast concurrency deadlocks, deduplicates top bar and navigation rail branding on large screens, and centralizes R8 obfuscation rules alongside Android SDK 37.1 baseline profile updates.

#### 📱 Phone

* **New Additions:** Interactive onboarding flows, dynamic navigation badging, and Plus backup recovery tools designed to guide configuration and protect user customizations.
  * **Interactive Weather Onboarding Tutorial:** Introduced a persistent, tier-aware onboarding flow for the Weather experience powered by `WeatherTutorialStep` in `shared.domain.model.weather` and persisted via `WEATHER_TUTORIAL_STEP` in `UserPreferencesRepository`. Extracted `WeatherTutorialCoordinator` to start after initial content loads, resume in-progress steps across visits, and auto-advance past `PLUS_UPGRADE` upon Plus activation. Built `WeatherTutorialBottomSheet` with a swipeable `HorizontalPager`, scroll-offset-interpolated body height and contextual upper action slots to prevent competing spring animations, `AnimatedShapeButton` / `AnimatedOutlinedShapeButton` controls, dynamic navigation "New" badging driven by `weatherTutorialStepFlow` and `showWeatherNewBadgeFlow`, and clean Weather tab disabling without triggering generic toast messages.
  * **30-Day Plus Settings Backup Restoration UI:** Added `BannerType.RESTORE_PLUS_BACKUP` across `BannerVisibilityHandler` and `BannerRepository` to surface a dismissible Settings banner whenever an unexpired backup exists for active Plus users. Exposed `availablePlusBackup`, `restorePlusBackup`, and `discardPlusBackup` in `SettingsViewModel` (supporting banner dismissal without deleting underlying backup data), and created `RestorePlusBackupBottomSheet` using `rememberBottomSheetState` to display backup timestamps, remaining retention days, and restore/discard actions from both `SettingsBannerHandler` and `AccountManagementSection` in compact and expanded `UserExperienceScreen` layouts.
  * **30-Day Plus Settings Backup Engine:** Added `PlusBackupInfo` and reactive `backupInfoFlow` in `PlusSettingsBackupManager` with a 30-day post-reactivation restore window, banner dismissal tracking, and lifecycle helpers (`startRestoreWindowIfNeeded`, `dismissBackupBanner`, `clearBackup`, `purgeIfExpired`). Updated `SubscriptionLifecycleManager` to start the restore window when Plus reactivates, trigger `ShowWelcomeBack` whenever a valid backup exists (including recent repurchases), and clear stored backups once restored.

* **UI & UX Polish:** Layout refinements, expressive button hierarchies, and responsive gesture handling across mobile screens.
  * **Top Bar & Navigation Rail Brand Icon Deduplication:** Extracted a reusable `AppBrandIcon` composable with standardized `40.dp` sizing and `1.6f` adaptive-icon scaling, replacing duplicated icon rendering across `AppNavigationRail` and `PixelCompassTopBar`. Added `showAppIcon` and `TopBarLeadingStatusOrAppIcon` across `CompassOnlyLayout`, `CompassWithCardsLayout`, `FtueLayout`, `LevelScreenContent`, and `WeatherScreen`, and introduced `LocalIsNavRailVisible` in `AppNavigation` so `PixelCompassTopBar` automatically hides its leading icon when the navigation rail is visible on expanded displays while preserving smooth fullscreen transitions.
  * **Weather Error Hierarchy & Button Spacing:** Wrapped the `buttons` slot in `ExpressiveStateLayout` inside a dedicated `Column` with `12.dp` vertical spacing to prevent double-spacing conflicts with the parent `16.dp` arrangement, added `ExpressiveSecondaryStateButton` (`OutlinedButton`), and updated `WeatherErrorState` to render "Open Play Store" as the primary filled action and "Retry" as the secondary outlined action during verification errors.
  * **Drag-Aware Slider State Synchronization:** Replaced direct `Slider` value bindings with `rememberSliderState` in `VolumeSlider`, `IntensitySliderItem`, and `WeatherDebugOverlay`. Added `LaunchedEffect` synchronization to apply external state updates only when `!isDragging`, and updated `VerticalVolumeSlider` and `HorizontalVolumeSlider` signatures to accept `SliderState`.

* **Core & Architecture:** Composable modularization, Android SDK 37.1 alignment, and baseline profile regeneration.
  * **Top Bar & Navigation Rail Composable Modularization:** Decomposed `PixelCompassTopBar` into dedicated composables (`TopBarTitleLoadingIndicator`, `TopBarEditModeCloseButton`, `TopBarStandardActions`, `TopBarEditModeActions`, and individual undo, redo, reset/done, fullscreen, customization, and settings buttons) while scoping `@OptIn(ExperimentalMaterial3ExpressiveApi::class)` strictly to private expressive composables. Extracted `NavigationRailBrandHeader`, `NavigationRailItemIconSlot`, and `NavigationRailBadgedIcon` in `AppNavigationRail` with full KDoc documentation.
  * **Android SDK 37.1 & Baseline Profile Optimizations:** Updated `compileSdk` in `shared`, `uicommon`, and `baselineProfile` build configurations to Android SDK release 37 with `minorApiLevel = 1`, added Guava (`33.1.0-android`) to baseline profile modules, and regenerated `baseline-prof.txt` and `startup-prof.txt` profiles for faster cold startup and AOT-compiled UI execution.
  * **Release Build Versioning (2.0.0-Beta-12):** Bumped `versionName` / `appVersionName` to `2.0.0-Beta-12` and incremented `versionCode` across mobile (`330200201`) and Wear OS (`300200102`) build configurations.

* **Fixes & Stability:** Concurrency safeguards, instant skeleton loading states, and centralized release obfuscation protections.
  * **Weather Forecast & Cache Refresh Concurrency:** Decoupled forecast fetch concurrency tracking from UI state in `CoreWeatherHandler` using an `AtomicBoolean` (`isForecastFetchInProgress`) with a guaranteed `finally` reset, preventing `fetchForecastInBackground` from self-blocking when `_forecastState` is already `Loading`. Moved the `ForecastUiState.Loading` transition into `fetchForecastInBackground`, emitted cached current weather data when only a forecast sync is required so manual `forceLoadingState()` triggers resolve properly, and replaced mutable `lateinit` fields in `FetchPolicyManager` with an immutable `PolicyContext` snapshot to eliminate worker/UI race conditions.
  * **Weather Error Cooldown Emission Reliability:** Added an `emissionTimestamp` property to `WeatherFetchResult.Error` in `CoreWeatherHandler` and emitted fresh copies during active error cooldowns so `MutableStateFlow` does not suppress repeated error emissions.
  * **Instant Skeleton Loading States:** Removed the `150ms` `INITIAL_EMPTY` delay in `WeatherScreenStateHolder` by mapping `InitialChoiceRequired`, `WaitingForLocation`, and `Loading` directly to `LoadingDisplayState.SKELETON`, and rendered `WeatherLoadingState` instead of an empty block for `InitialChoiceRequired` in `DynamicInfoContentHelpers` to eliminate blank areas on the Compass screen.
  * **Centralized R8 ProGuard Rules for Moshi & Insights:** Consolidated R8 keep rules for shared DTOs, models, preferences, and enums in `shared/consumer-rules.pro` and annotated `DisplaySurface` with `@Keep` in `GlanceInsight.kt`, preventing Moshi's `EnumJsonAdapter` from throwing an `AssertionError` (`NoSuchFieldException: AT_A_GLANCE`) in obfuscated release builds.

#### ⌚ Wear OS

* **New Additions:** Lightweight weather onboarding previews and reactive Plus backup lifecycle support tailored for Wear OS.
  * **Minimal Weather Onboarding Preview:** Added `WearWeatherOnboardingPreview` to supply a lightweight current-conditions `WeatherScreenState` (keeping unused forecast and telemetry fields null) while global onboarding is active. Injected the preview state into `WeatherScreen`, hid the edit edge button until onboarding completes, and gated `WearMainViewModel` synchronization behind `canSyncWeatherFlow` so network fetches and app verification wait until the onboarding tour finishes.
  * **30-Day Plus Settings Backup Engine:** Added `PlusBackupInfo` and reactive `backupInfoFlow` in `PlusSettingsBackupManager` with a 30-day post-reactivation restore window, banner dismissal tracking, and lifecycle helpers (`startRestoreWindowIfNeeded`, `dismissBackupBanner`, `clearBackup`, `purgeIfExpired`). Updated `SubscriptionLifecycleManager` to start the restore window when Plus reactivates, trigger `ShowWelcomeBack` whenever a valid backup exists (including recent repurchases), and clear stored backups once restored.

* **Improvements:** Unified onboarding architecture and clearer directional gesture feedback on circular watch displays.
  * **Streamlined Global-Only Onboarding Tour:** Consolidated Wear OS onboarding into a single unified tour by removing legacy per-screen onboarding overlays (`LevelOnboarding`, `WeatherOnboarding`, `SettingsOnboarding`), unused preference keys (`WEAR_ONBOARDING_LEVEL_COMPLETED`, `WEAR_ONBOARDING_WEATHER_COMPLETED`, `WEAR_ONBOARDING_SETTINGS_COMPLETED`), and ViewModel completion hooks. Replaced fixed step indices in `WearMainPager` and `CompassStackScreen` with `GlobalOnboardingStage` and dynamic parameterized strings (`onboarding_global_step2_dynamic`, `onboarding_global_step3_dynamic`, `onboarding_global_level_next`, `onboarding_global_weather_next`) so the tour adapts automatically when Level or Weather screens are enabled or hidden.
  * **Redesigned Wrong-Way Swipe Prompt:** Overhauled `OnboardingWrongWayPrompt` with a circular error badge, contextual swipe-direction pill, compact tonal skip button, and smooth fade/scale transitions, clearing the banner immediately when the user begins swiping in the expected direction.

* **Core & Architecture:** Compile-time type-safe preference streaming, Android SDK 37.1 alignment, and baseline profile updates.
  * **Type-Safe Preference Stream Provider (`WearPreferencesStateProvider`):** Replaced untyped `combine(listOf(...))` arrays and unchecked casts with `WearPreferencesStateProvider`, grouping preference streams into compile-time type-safe combines with `distinctUntilChanged`. Migrated `WearMainViewModel` and `WearSettingsViewModel` to consume `WearPreferencesStateProvider` and refactored `WearMainViewModel.sensorState` into strongly-typed intermediate combine groups.
  * **Android SDK 37.1 & Baseline Profile Optimizations:** Updated `compileSdk` in `shared`, `uicommon`, and `baselineProfile` build configurations to Android SDK release 37 with `minorApiLevel = 1`, added Guava (`33.1.0-android`) to baseline profile modules, and regenerated `baseline-prof.txt` and `startup-prof.txt` profiles for faster cold startup and AOT-compiled UI execution.
  * **Release Build Versioning (2.0.0-Beta-12):** Bumped `versionName` / `appVersionName` to `2.0.0-Beta-12` and incremented `versionCode` across mobile (`330200201`) and Wear OS (`300200102`) build configurations.

* **Fixes & Stability:** Onboarding touch isolation, subscription modal gating, weather concurrency fixes, and R8 release crash prevention.
  * **Onboarding Gesture Deadlock & Touch Leakage Prevention:** Blocked background touches in `OnboardingOverlay` so taps and scrolls cannot leak into underlying screens (such as `InfoScreen`) while preserving horizontal pager swipes on navigation stages. Triggered `INFO_COUNTDOWN` and stage transitions strictly on settled pager pages (`settledPage` with `!isScrollInProgress`) and hoisted countdown `LaunchedEffect` blocks above the pagers in `CompassStackScreen` and `WearMainPager` so rapid back-swipes cannot cancel timers or trap gestures.
  * **Deferred Plus Subscription Modals During Onboarding:** Gated `WearSubscriptionStatusObserver` navigation behind `isOnboardingStateReady`, `wearOnboardingCompleted`, policy acceptance, and the initial permission prompt, retaining unconsumed `SubscriptionUiState` (`WelcomeNewPlus`, `WelcomeBackPlus`, or `SubscriptionExpired`) until all startup gates clear so background Plus syncs never interrupt the onboarding tour.
  * **Weather Forecast & Cache Refresh Concurrency:** Decoupled forecast fetch concurrency tracking from UI state in `CoreWeatherHandler` using an `AtomicBoolean` (`isForecastFetchInProgress`) with a guaranteed `finally` reset, preventing `fetchForecastInBackground` from self-blocking when `_forecastState` is already `Loading`. Moved the `ForecastUiState.Loading` transition into `fetchForecastInBackground`, emitted cached current weather data when only a forecast sync is required so manual `forceLoadingState()` triggers resolve properly, and replaced mutable `lateinit` fields in `FetchPolicyManager` with an immutable `PolicyContext` snapshot to eliminate worker/UI race conditions.
  * **Weather Error Cooldown Emission Reliability:** Added an `emissionTimestamp` property to `WeatherFetchResult.Error` in `CoreWeatherHandler` and emitted fresh copies during active error cooldowns so `MutableStateFlow` does not suppress repeated error emissions.
  * **Centralized R8 ProGuard Rules for Moshi & Insights:** Consolidated R8 keep rules for shared DTOs, models, preferences, and enums in `shared/consumer-rules.pro` and annotated `DisplaySurface` with `@Keep` in `GlanceInsight.kt`, preventing Moshi's `EnumJsonAdapter` from throwing an `AssertionError` (`NoSuchFieldException: AT_A_GLANCE`) in obfuscated release builds.

## Version 2.0.0 Beta 11
*(Released November 30, 2026)*

Version 2.0.0 Beta 11 marks a massive architectural and functional milestone spanning nearly two months of intensive development. On Wear OS, this release introduces the complete, native Weather experience—featuring 15 modular weather blocks, custom animated charts, an interactive on-watch drag-and-drop layout editor, autonomous background syncing, and Smart Weather Alerts.

Under the hood, both Phone and Wear OS benefit from a deep cross-platform unification that extracts core weather sync, altitude calibration, insight generation, and offline Plus entitlement validation into shared domain layers. Alongside these foundational upgrades, Phone receives a completely revamped multi-attachment feedback system, customizable navigation screen visibility, standardized responsive layouts across all weather blocks, and an upgrade to Android SDK 37.

#### 📱 Phone

*   **New Additions:** Major user-facing capabilities giving you greater control over app navigation and a more powerful, diagnostic-ready feedback workflow.
    *   **Customizable App Screen Visibility:** Added an "App Screens" section to both compact and expanded `UserExperienceScreen` layouts, allowing you to toggle the visibility of the Weather and Level screens. `AppBottomNavigation` and `AppNavigationRail` now dynamically filter items based on `showWeatherScreenFlow` and `showLevelScreenFlow`, while `AppNavHost` and `MainAppContent` enforce navigation and deep-link guards that safely redirect to the Compass screen with a toast notification when attempting to access a disabled screen. `SettingsViewModel` is now scoped to the activity level across navigation composables.
    *   **Revamped Feedback & Support System:** Overhauled the entire feedback pipeline with expanded `FeedbackType` categories (`CRASH`, `PERFORMANCE`, `WIDGETS_AND_WEARABLES`, and `REFUND`) and multi-file attachment support via `OpenMultipleDocuments`. Enforced a 7MB cumulative attachment limit with a horizontal `LazyRow` preview (`AttachmentListPreview`) powered by Coil thumbnails and fallback file icons, plus proactive attachment suggestion dialogs for both bug and crash reports.
    *   **Advanced Operational Log Export & Smart Guidance:** Integrated `FileLogger` into `FeedbackViewModel` and `FeedbackRepository` to optionally attach Base64-encoded operational logs (`logFileBase64`) alongside multiple attachments (`attachmentsBase64`). Expanded `FeedbackUtils.analyzeInputForGuidance` with context-specific tips and order keyword matching, introduced `FeedbackUiEvent` for one-time toast dispatch, and centralized error reporting via `PixelCompassErrorHandler`.
    *   **Redesigned Auto-Reply Email Templates:** Overhauled `EmailTemplateBuilder` with redesigned HTML email layouts featuring updated typography, border radii, enhanced dark mode support, new language localizations, and unified Indonesian locale code handling.

*   **Core & Architecture:** Deep cross-platform unifications, offline entitlement validation, and cleaner modular boundaries across the codebase.
    *   **Unified Plus Entitlement Provider:** Introduced a shared `PlusEntitlementProvider` interface exposing `isPlusUserFlow` as the single source of truth across `FetchPolicyManager`, `CoreWeatherHandler`, and `EnvironmentSyncOrchestrator`. On Phone, `PlusFeatureGuard` now implements `PlusEntitlementProvider` and is bound via Hilt in `AppModule` for mobile weather handlers and policies.
    *   **Direct Offline JWT Validation & Sync Refactor:** Updated `BillingClientManager` and `PlusStatusSyncManager` to validate Plus status directly through `JwtOfflineValidator.isTokenValidAndActive` on cached tokens, clear persisted JWTs immediately upon entitlement loss, and persist updated preferences before notifying `SubscriptionLifecycleManager`. `PlusStatusSyncManager` now requires both active Plus and legacy flags for `LicenseTier.LEGACY`, uses Kotlin `Duration` for cache intervals, and `SubscriptionCheckWorker` now consumes `PlusEntitlementProvider`.
    *   **Synchronous Firebase App Check Initialization:** Moved `initializeFirebaseAppCheck()` out of `appScope.launch` in `PixelCompassApplication` so the token provider registers synchronously during app startup before any network or billing requests execute, while keeping anonymous sign-in asynchronous.
    *   **Shared Weather & Altitude Domain Extraction:** Extracted `BaseWeatherSyncOrchestrator`, `BaseWeatherLocationHandler`, `BaseAltitudeCalibrationHandler` (with `AltitudeCalibrationStringRes`), and `GenerateAndPersistInsightsUseCase` into the `shared` module, refactoring mobile handlers to extend these base classes and eliminating duplicated orchestration, cooldown, and JSON serialization logic. Added `WeatherIconStyleMapper.parseOrDefault` for safe icon style parsing.
    *   **Centralized Background Sync Orchestration:** Extracted background fetch policies, weather network calls, smart alert evaluation (`WeatherAlertEvaluator`), and insight generation/rotation into a shared `EnvironmentSyncOrchestrator` returning standardized `SyncResult` states (`SUCCESS`, `RETRY`, `FAILURE`). `EnvironmentSyncWorker` now delegates core sync strategy directly to this orchestrator.
    *   **Shared Trackers, Insights & UI Utilities:** Moved `CompassTrackersHandler`, `ActiveTrackersState`, and `InsightsPresentationHandler` to the `shared` module. Enhanced `InsightCategoryMapper` with `InsightCategoryIcon`, localized descriptions, and dynamic icon resolution—refactoring `DynamicCardsSettingsContent` to populate categories dynamically from `InsightCategory.entries`. Renamed and moved `IconAttributes` to `IconTintResolver` in `shared`, added `getPrimaryCompassDialLabels` in `WindFormatters.kt`, and migrated `DrawableToBitmapConverter` (with safe 1x1 fallback sizing and `ARGB_8888` enforcement) and platform-agnostic `TextStyle` tokens into `uicommon`.
    *   **Shared Screen Visibility Preferences:** Added `SHOW_WEATHER_SCREEN` and `SHOW_LEVEL_SCREEN` preference keys, reactive getter flows, update methods in `UserPreferencesRepository`, and localized strings for screen toggles and disabled-screen toasts.
    *   **Custom Icon Resource Migration:** Migrated all `custom_icon_*` drawable XML assets from `app` to the `uicommon` module and updated references across dialogs, detail panels, widgets, settings, and ViewModels.
    *   **Component Modularization:** Relocated feedback classes into a dedicated `ui.feedback` package and decomposed `FeedbackSheet` into modular sub-composables. Modularized `InteractiveWindCompass` (`CompassConstants`, `CompassDegreesView`, `getPrimaryCompassDialLabels`) and decomposed `RestorePurchasesBottomSheet` into dedicated state composables with a reusable `RestorePurchaseGenericErrorState`.

*   **UI & UX Polish:** Comprehensive layout standardization, responsive constraints, and visual refinements across weather blocks, widgets, and settings.
    *   **Centralized Weather Block Paddings & API Consistency:** Introduced `WeatherBlockPaddings` to standardize outer margins, internal spacing, time metric paddings, and standard/compact chart label reserves across every Small, Tall, Wide, Large, and Extra Large weather block (Cloud Cover, Dew Point, Humidity, Location, Precipitation, Pressure, Sun/Moon, Solar Intensity, Time, UV, Visibility, and Wind), while normalizing `modifier` parameter ordering across all block composables.
    *   **Responsive Tall, Wide & Large Block Layouts:** Added configurable `topPaddingReserve` and `bottomPaddingReserve` across all weather forecast charts and integrated `LabelCollisionManager` into `WindForecastChart` to eliminate label and tooltip clipping. Refactored Tall blocks (Dew Point, Precipitation, Solar Intensity, Visibility, Pressure, and Wind) with `BoxWithConstraints` to adapt to tight vertical bounds by scaling typography/icons and conditionally hiding secondary cards. Standardized `0.35f / 0.65f` weight splits across Wide and Large blocks, replaced `isCollapsed` with `isCompactTypography` (`maxHeight < 110.dp`) in Wide Dew Point and Humidity blocks, and refined `TallCloudCoverBlock` weights (`0.4f / 0.6f`) and `SmallDewPointBlock` weighted spacers.
    *   **Adaptive Block Content & Smart Cards:** Added height-based chip limiting (`getMaxLargeChips`) and 2-line marquee location names in `LargeLocationBlock`, adaptive AM/PM hiding (`maxWidth < 160.dp`) in `SmallTimeBlock`, and replaced `HumidityComfortCard` with `FeatureBadge` in `TallHumidityBlock` to prevent vertical clipping. Refined `PrecipitationInsightCard`, `LargePrecipitationHighlightCard`, `HumidityComfortCard`, and `SolarExposureSmartCard` with adaptive icon visibility, single-line marquee text, tighter compact thresholds, and an expanded width threshold of `480.dp`.
    *   **Detail Panels & Block Headers:** Replaced `SolarIntensityGauge` in `SolarIntensityDetailPanel` with a `160.dp` styled `DetailPanelSolarExposureCard` wrapper. Enforced explicit action icon dimensions (`20.dp` in `WeatherBlockDetailedHeader`, `18.dp` in `WeatherBlockHeader`).
    *   **Adaptive At A Glance Widget Typography:** Updated `AtAGlanceLayout` to compute height-based `effectiveFontSize` (scaling down below `75.dp` and `55.dp`) and dynamically tighten vertical padding (`4.dp` under `65.dp`) for compact widget sizes.
    *   **User Experience Settings Polish:** Replaced dual-profile `SettingDisplayItem` entries with iconless `InfoText` components in compact and expanded layouts, updated the sync layouts switch to `ListItemPosition.SINGLE`, and refined vertical spacing before the community and support section.

*   **Fixes & Stability:** Targeted fixes for background worker reliability, widget insight rotation, entitlement consistency, and AndroidX startup configuration.
    *   **App Startup & WorkManager Manifest Fix:** Changed `InitializationProvider` in `AndroidManifest.xml` from `tools:node="remove"` to `tools:node="merge"` and explicitly removed only `WorkManagerInitializer` via `<meta-data>`, ensuring other AndroidX App Startup initializers continue functioning properly.
    *   **EnvironmentSyncWorker Reliability & Location Fallbacks:** Added comprehensive `Timber` lifecycle logging, introduced an `effectiveLocation` fallback to cached coordinates when fresh GPS retrieval fails, added a `0.0` coordinate validation guard to abort invalid API calls and trigger retries, ensured `CancellationException` is safely rethrown, and added explicit null checks for `currentConditions`.
    *   **At A Glance Widget Insight Rotation Fix:** Migrated current insight index tracking in `AtAGlanceWidget` from Glance `Preferences` to `userPreferences.currentInsightIndexFlow` initialized with `cachedInsightIndex` for consistent insight cycling.
    *   **Mundane Battery Insight Filtering:** Replaced time-based expiration in `BatteryInsightProvider` with an `isNotableState` check (`isLowBattery`, `isBatterySaverOn`, or `isPlugged`), preventing healthy unplugged battery states from dominating widgets and overriding weather insights.

*   **Build & Dependencies:** Platform SDK alignment and major library upgrades for performance, stability, and modern Compose capabilities.
    *   **Android SDK 37 & Dependency Upgrades:** Updated `compileSdk` to SDK 37 (`release(37)` with `minorApiLevel = 1`). Upgraded Compose BOM (`2026.11.01`), Material 3 (`1.5.0`), Compose UI/Foundation/Animation (`1.13.0`), Wear Compose (`1.7.2`), AndroidX Core Ktx (`1.19.1`), Lifecycle (`2.11.1`), Navigation Compose (`2.10.2`), DataStore Preferences (`1.3.0`), WorkManager (`2.12.0`), Firebase BOM (`35.2.0`), Haze (`2.1.0`), Glance Wear, Google Play Services, and Macrobenchmark/UI Automator testing libraries.

#### ⌚ Wear OS

*   **New Additions: Weather Experience & Telemetry Blocks:** The complete Pixel Compass Weather experience arrives natively on Wear OS with 15 modular blocks, expressive animated charts, and dynamic atmospheric visuals.
    *   **Native Weather Screen & Environment Engine:** Built `WeatherScreen`, `WearWeatherViewModel`, and `WearWeatherScreenContent` (`ScalingLazyColumn`) with complete UI state coverage (`WeatherLoadingState`, `WeatherPermissionState`, `WeatherGpsDisabledState`, `WeatherErrorState`, and `WeatherEmptyState`). Added `WearWeatherEnvironmentProvider` to supply live celestial progress, seasons, and background state via `LocalWeatherEnvironment`, paired with `WearImmersiveWeatherBackground`, `WearWeatherListHeader` (dynamic location formatting, loading morphs, and Plus gradient styling), and `WearWeatherBlockRenderer` / `WearWeatherLayoutDefaults`.
    *   **Current Conditions & Contextual Sub-Pages:** Built `WearCurrentWeatherBlock` supporting both monolithic (`WearStandardWeatherCard`) and split (`WearExpandedWeatherCard` with auto-scrolling pager) layouts. Added `WearCurrentWeatherLayoutDispatcher` with automatic celestial avoidance, `WearCurrentSubItemsPriorityManager` for smart ordering, and modular sub-pages for Feels Like, Temperature Range (`WearTemperatureRangeBar`), Precipitation Highlights, and Dynamic Insights. Introduced reusable expressive primitives including `WearWeatherAnimatedIcon`, `WearAnimatedSlideText`, `WearExpressivePagerIndicator`, `WearWeatherClickableCard`, and `WeatherShapes`.
    *   **Hourly & Daily Forecast Blocks:** Added horizontally scrollable `WearHourlyForecastBlock` with staggered entrance animations, `WearPrecipitationIndicator`, and error retry cards. Added `WearDailyForecastBlock` featuring `WearDailyTemperatureBar` min/max gradient bars, `WearGradientDayLabel` with marquee support, and a centralized `WearWeatherBlockErrorView`.
    *   **Wind & Precipitation Blocks:** Added `WearWindBlock` with `WearInteractiveWindCompass`, `WearCompassDial`, `WearFeatureBadge`, and specialized Beaufort, Gust, and Direction badges. Added `WearPrecipitationBlock` (Free and Plus layouts) powered by `WearPrecipitationHybridForecastChart` (combining volume bars and Bezier probability curves) alongside shared `WearChartRenderer` and `WearLabelCollisionManager` utilities.
    *   **UV Index, Humidity & Cloud Cover Blocks:** Added tier-aware `WearUvBlock` (`WearUvForecastChart` severity-gradient area chart + burn time advice), `WearHumidityBlock` (`WearHumidityForecastChart` dynamically amplified Bezier area chart), and `WearCloudCoverBlock` (`WearCloudCoverForecastChart` dynamic bar chart + condition badge).
    *   **Visibility, Dew Point & Atmospheric Pressure Blocks:** Added tier-aware `WearVisibilityBlock` (`WearVisibilityForecastChart` with day/night period bands), `WearDewPointBlock` (`WearDewPointForecastChart` dual-curve dew point/humidity chart with comfort gap shading), and `WearPressureBlock` (`WearPressureBarChart` with a live watch barometer reference baseline powered by `SensorDataManager` in `WearWeatherViewModel`).
    *   **Sun & Moon, Solar Intensity, Time & Location Blocks:** Added `WearSunMoonBlock` featuring `WearSunMoonPathChart` (inverted-U horizon arch with LTR/RTL support and a crossfading daylight/night countdown & moon phase dome overlay), `WearSolarIntensityBlock` (4-segment severity gauge), `WearTimeBlock` (expressive clock digits, GMT offset pills, localized date, and dual-clock badges), and `WearLocationBlock` (live coordinates, altitude, and `GeomagneticField` magnetic declination telemetry).
    *   **Data Source Attribution Footer & Phone Handoff:** Added an expandable `WearDataSourceFooter` (`wearWeatherDataSourceFooter`) displaying provider attribution and cache freshness timestamps, wired to `RemoteInteractionHelper` and `OpenOnPhoneConfirmationDialog` to seamlessly open provider links on your paired phone.

*   **New Additions: Layout Editor, Settings & Smart Alerts:** Full on-watch customization for weather layouts, appearance, navigation screens, and proactive weather notifications.
    *   **Interactive On-Watch Weather Layout Editor:** Built `WearWeatherEditorViewModel` and full edit mode UX accessible via long-press (`WearEditableTriggerWrapper`) or `WearWeatherEditEdgeButton`. Supports continuous vertical drag-and-drop reordering with edge auto-scrolling (`WearListDragDropState` and `wearVerticalListDragAndDrop`), adding/removing blocks (`WearAddWeatherBlockDialog`), undo/redo history, layout reset confirmation (`WearWeatherResetLayoutDialog`), tier-specific layout persistence (`WEAR_FREE_LAYOUT_CONFIG` / `WEAR_PLUS_LAYOUT_CONFIG`), `BackHandler` draft discarding, and automatic horizontal pager locking with animated indicator hiding in `WearMainPager` while editing.
    *   **Weather Customization Settings Hub:** Added `WeatherSettingsScreen`, `WeatherBackgroundSettingsScreen`, `WeatherLayoutSettingsScreen`, `WeatherStyleSettingsScreen`, and `WeatherSubItemsSettingsScreen` accessible from both `SettingsScreen` and `CustomizationScreen`. Automatically falls back from `AUTOMATIC` to `SPLIT_RIGHT` layout if the weather background is set to `HIDDEN`.
    *   **Smart Weather Alerts & Dynamic Insights:** Added `SmartAlertsSettingsScreen` with dynamic category icons via `InsightCategoryMapper`, `NotificationPermissionScreen` for Wear OS `POST_NOTIFICATIONS` permission rationale handling, and `WearPlusFeatureGuard.getSmartWeatherAlertsEnabled()`. Wired `InsightsPresentationHandler` into `WearWeatherViewModel` and `InsightEngine` persistence into `WearLocationHandler`.
    *   **Customizable App Screen Visibility:** Added an "App Screens" section in `UserExperienceScreen` allowing users to toggle both Weather and Level screen visibility in `WearMainPager` (relocating the weather toggle from `DisplaySettingsScreen`), with safe dynamic page index resolution during onboarding transitions.

*   **Core & Architecture:** Autonomous background synchronization, offline entitlement validation, cached reprocessing, and cross-platform architecture unification.
    *   **Autonomous Background Sync & Tile/Complication Updates:** Added `WearEnvironmentSyncWorker`, `WearEnvironmentSyncScheduler`, and `WearEnvironmentSyncLifecycleManager` (initialized in `WearPixelCompassApplication.onCreate`) to dynamically schedule periodic background weather syncs, dispatch smart alerts, and refresh Wear OS tiles and complications. Implemented `Configuration.Provider` with `HiltWorkerFactory` in `WearPixelCompassApplication`, added `androidx.work` and `androidx.hilt.work` dependencies, and disabled default `WorkManagerInitializer` in `wear/src/main/AndroidManifest.xml`.
    *   **Unified Plus Entitlement Provider:** Introduced a shared `PlusEntitlementProvider` interface exposing `isPlusUserFlow` as the single source of truth across `FetchPolicyManager`, `CoreWeatherHandler`, and `EnvironmentSyncOrchestrator`. On Wear OS, `WearPlusFeatureGuard` now implements `PlusEntitlementProvider` and is bound via Hilt in `WearAppModule` for `FetchPolicy`, `FetchPolicyManager`, `WearLocationHandler`, and `WearWeatherViewModel`.
    *   **Cached Weather Reprocessing:** Added `reprocessCachedDataAndNotifyUIs` with `LastProcessedState` deduplication in `WearLocationHandler` and preference observation in `WearMainViewModel`, allowing setting changes to immediately regenerate weather insights from cached data without network calls. Exposed full UI state flows (`weatherAndLocationState`) and removed the legacy `WearLocationAndCalibrationHandler`.
    *   **Shared Weather & Altitude Domain Extraction:** Extracted `BaseWeatherSyncOrchestrator`, `BaseWeatherLocationHandler`, `BaseAltitudeCalibrationHandler` (with `AltitudeCalibrationStringRes`), and `GenerateAndPersistInsightsUseCase` into the `shared` module, refactoring Wear handlers to extend these base classes and delegating altitude update text formatting in `WearMainViewModel`. Added `WeatherIconStyleMapper.parseOrDefault` for safe icon style parsing.
    *   **Centralized Background Sync Orchestration:** Extracted background fetch policies, weather network calls, smart alert evaluation (`WeatherAlertEvaluator`), and insight generation/rotation into a shared `EnvironmentSyncOrchestrator` returning standardized `SyncResult` states (`SUCCESS`, `RETRY`, `FAILURE`).
    *   **Shared Trackers, Insights & UI Utilities:** Moved `CompassTrackersHandler`, `ActiveTrackersState`, and `InsightsPresentationHandler` to the `shared` module. Enhanced `InsightCategoryMapper` with `InsightCategoryIcon`, localized descriptions, and dynamic icon resolution. Renamed and moved `IconAttributes` to `IconTintResolver` in `shared`, added `getPrimaryCompassDialLabels` in `WindFormatters.kt`, and migrated `DrawableToBitmapConverter` (with safe 1x1 fallback sizing and `ARGB_8888` enforcement) and platform-agnostic `TextStyle` tokens into `uicommon`.
    *   **Shared Screen Visibility Preferences:** Added `SHOW_WEATHER_SCREEN` and `SHOW_LEVEL_SCREEN` preference keys, reactive getter flows, update methods in `UserPreferencesRepository`, and localized strings for screen toggles and disabled-screen toasts.
    *   **Compose Remote Widget API Migration:** Updated `AltitudeWidgetLayout` and `CompassWidgetLayout` to use `rememberPendingIntentAction`, `RemoteFontWeight`, `RemoteTextOverflow`, and the updated `bitmap` parameter on `RemoteImage`.

*   **UI & UX Polish:** Viewport-proportional scaling, compact chart rendering, and clean modularization tailored for circular watch displays.
    *   **Viewport-Proportional Sizing & Compact Chart Modes:** Introduced `WearWeatherBlockSizeCalculator`, `WearBlockDensityMetrics`, and centralized `WearWeatherLayoutConstants` / `WearWeatherBlockPaddings` to dynamically scale card heights, padding, and chart canvases to the watch screen size. Added compact layout thresholds across forecast charts (Humidity, Precipitation, UV, Cloud Cover, Visibility) that tighten vertical reserves and suppress overlapping value labels on smaller circular screens, while migrating chart `MaterialTheme` imports to Wear Compose Material 3.
    *   **Block Modularization & Shared Wear Primitives:** Refactored Wear weather blocks into clean free, large, common, and `constants` subpackages. Extracted `WearWeatherBlockHeader` and `WearDrawableIcon` for consistent headers and settings icons, unified precipitation highlight titles and timestamps into a single marquee `AnnotatedString` (`WearPrecipitationHighlightText`), removed unnecessary font weight animations in `WearHourlyForecastItem`, and adopted `getPrimaryCompassDialLabels` in wind components.

*   **Fixes & Stability:** Critical fixes for offline Plus status on watches, circular display text clipping, multicolor icon rendering, and insight filtering.
    *   **Offline Plus Entitlement Sync Fix:** Resolved an issue where Wear OS Plus users fell back to `WATCH_FREE` policies, skipped forecast updates, and had background sync workers canceled after migrating to offline RS256 JWT validation. Binding `WearPlusFeatureGuard` as `PlusEntitlementProvider` ensures offline JWT status is respected even when disconnected from the phone.
    *   **Weather Block Text Clipping & Marquee Overflow Fixes:** Increased `FREE_BLOCK_MAX_HEIGHT_RATIO` (`0.52f -> 0.62f`, `116.dp..148.dp`) in `WearWeatherBlockSizeCalculator` to prevent description truncation, scaled down free-tier icon badges (`48.dp -> 34.dp`), enabled compact typography in humidity, UV, visibility, and wind blocks, enforced single-line marquee scrolling on free-tier descriptions and precipitation highlights, and applied `BlockDensityMetrics` padding to wind containers.
    *   **Multicolor Weather Icon Tinting Fix:** Updated `WearInsightSubPage`, `WeatherBackgroundSettingsScreen`, `WeatherSettingsScreen`, and `WeatherStyleSettingsScreen` to evaluate `isIconTintable` and pass `Color.Unspecified` for multicolor weather icons, preserving their original artwork colors.
    *   **Mundane Battery Insight Filtering:** Replaced time-based expiration in `BatteryInsightProvider` with an `isNotableState` check (`isLowBattery`, `isBatterySaverOn`, or `isPlugged`), preventing healthy unplugged battery states from dominating widgets and overriding weather insights.

*   **Build & Dependencies:** Platform SDK alignment and major library upgrades for performance, stability, and modern Compose capabilities.
    *   **Android SDK 37 & Dependency Upgrades:** Updated `compileSdk` to SDK 37 (`release(37)` with `minorApiLevel = 1`). Upgraded Compose BOM (`2026.11.01`), Material 3 (`1.5.0`, also added directly to `wear`), Compose UI/Foundation/Animation (`1.13.0`), Wear Compose (`1.7.2`), AndroidX Core Ktx (`1.19.1`), Lifecycle (`2.11.1`), Navigation Compose (`2.10.2`), DataStore Preferences (`1.3.0`), WorkManager (`2.12.0`), Firebase BOM (`35.2.0`), Haze (`2.1.0`), Glance Wear, Google Play Services, and Macrobenchmark/UI Automator testing libraries.

## Version 2.0.0 Beta 10.1
*(Released October 15, 2026)*

This patch release refines the adaptive layout behavior for the newly introduced Cloud Cover and Visibility weather blocks on mobile viewports, while resolving critical tier-synchronization race conditions and polishing the subscription benefits UI on Wear OS.

#### 📱 Phone
* **UI & UX Polish: Adaptive Weather Blocks:** Enhanced layout responsiveness and typography scaling for constrained grid sizes.
  * **Visibility Blocks:** Added `BoxWithConstraints` checks (`isCompactTypography`) across Small, Wide, and Large visibility blocks to dynamically scale down display typography and enable marquee scrolling in tight viewports. Added compact mode support to `VisibilityInsightCard` to gracefully manage padding, spacer heights, and line limits.
  * **Cloud Cover Blocks:** Implemented dynamic typography scaling in `SmallCloudCoverBlock` and `WideCloudCoverBlock`. Introduced an `isCollapsed` state in the Wide variant to conditionally hide condition description badges and prevent vertical clipping under strict height constraints.

#### ⌚ Wear OS
* **Fixes & Stability: Entitlement & Tier Mapping:** Resolved synchronization discrepancies and inaccurate feature lock indicators.
  * **Plus Initialization Race Condition:** Fixed a cold-start bug where `UserExperienceScreen` temporarily displayed a locked state despite holding a valid JWT token. The UI now prioritizes the cryptographically verified `isPlusUser` boolean flag over raw string payloads during initial sync.
  * **Legacy & Free Tier Corrections:** Updated `WearPlanBenefit` mappings to ensure Legacy users properly see all Plus features (such as the wind indicator, extended metrics, and sun/moon paths) as unlocked. Corrected the "Auto-healing altitude/barometer" benefit to accurately display as unlocked for Free tier users.
* **UI & UX Polish: User Experience & License Card:** Refined the visual presentation of subscription tiers on circular displays.
  * **Flippable License Card Redesign:** Modularized the `WearFlippableLicenseCard` architecture and redesigned the back face for Free tier users, replacing the upgrade prompt with a welcoming "Core Features" summary and a `Stars` icon.
  * **Benefits List Refinements:** Updated `WearBenefitRow` to render authentic feature vector icons instead of generic checkmarks when unlocked, complete with single-line marquee scrolling for long titles. Adjusted bottom list padding (`48.dp`) to prevent content from clipping against the bottom `EdgeButton` and eliminated double-padding scroll inflation.

## Version 2.0.0-Beta-10
*(Released October 13, 2026)*

Welcome to Beta 10 of the 2.0.0 milestone. This massive update lays the technical foundation for bringing Pixel Compass+ to Wear OS, introducing secure entitlement synchronization and unlocking real-time data for the watch's Sun, Moon, and Wind dial trackers. We have also engineered a highly secure offline JWT validation system to protect the app against piracy and unofficial modifications, alongside critical architectural fixes that resolve weather sync retry storms and ghost sensor leaks. *(Note: Wear OS Tiles, Complications, and dedicated weather screens are in active development and will arrive in a future update).*

#### 📱 Phone
* **New: Contextual Weather Visualizations:** Enhanced the Material Design data components with deeper visual context and responsive scaling.
  * **Embedded Dialog Charts:** Upgraded the `WeatherInfoDialog` framework to support native graphical visualizations. The Dew Point and Wind information dialogs now feature fully rendered, embedded charts to provide immediate clarity on data trends.
  * **Toggleable Legends & Layouts:** Added explicit, toggleable legends to the Dew Point and Wind charts. Replaced rigid vertical dividers with responsive spacers in Extra Large blocks, and reordered the `LargePressureDetailRow` for a more natural reading hierarchy.
  * **Visibility & Solar Refinements:** Extracted visibility descriptions into a beautifully stylized `VisibilityInsightCard` with a semi-transparent background. Updated the `SolarIntensityBadge` to use dynamic `aspectRatio(1f)` constraints, ensuring perfect responsive scaling across all layout variants without overflow.
* **Core & Architecture: Offline Security Engine (JWT):** A major leap forward in application security and anti-piracy measures.
  * **Cryptographic Validation:** Implemented the `JwtOfflineValidator` featuring RS256 signature verification. This new engine locally verifies backend-signed JWTs, securing Pixel Compass+ features against unauthorized, modified, or pirated APKs, protecting user data from unofficial sources.
  * **Silent Background Renewal:** Created the `SubscriptionCheckWorker` to silently renew the offline JWT token in the background. This ensures users who exclusively interact with home screen widgets maintain their plus entitlements without needing to open the main app.
* **Core & Architecture: Weather Sync Resilience:** Fortified the synchronization engine against API rate limits and redundant network calls.
  * **Global Error Cooldown:** Engineered a strict 60-second global cooldown (`ERROR_RETRY_COOLDOWN_MS`) system. This intercepts `RateLimitExceededException` errors and prevents the app's ViewModels and WorkManagers from triggering infinite "Retry Storms" against Firebase Functions.
  * **Premium Fetch Policy:** Introduced a new `WATCH_PLUS` fetch policy. The engine now dynamically evaluates the user's subscription status to apply decreased TTL and tighter distance thresholds, delivering much faster and more accurate updates for premium smartwatch users.
* **Fixes & Stability: Sensors & State Leaks:** Resolved critical battery drain issues and background rendering freezes.
  * **Ghost Sensor Leak Fix:** Fixed a critical bug in `WeatherScreen` where `DisposableEffect` recompositions failed to unregister the active client, creating ghost sensor listeners that silently drained the battery and duplicated UI updates.
  * **Singleton Orchestrator:** Annotated `DeviceSensorOrchestrator` as a `@Singleton` to resolve an architectural bug that spawned multiple polling instances, causing duplicate network requests.
  * **Widget Freeze Tracing:** Injected verbose lifecycle and DataStore logging into `AtAGlanceWidget` and `PixelCompassWidget` to actively trace and resolve "black box" freezes caused by stale cache emissions.
* **Global Localization: Expanded i18n:**
  * Added comprehensive, region-specific string resources for license tiers (`free`, `plus`, `lifetime`, `legacy`), celestial calculators, and advanced geographic trackers across all supported languages.

#### ⌚ Wear OS
* **New: The Pixel Compass+ Experience:** Premium features officially make their debut on your wrist.
  * **Flippable License Card:** Introduced the premium `WearFlippableLicenseCard`. Tap your subscription card to trigger a 3D Y-axis flip rotation featuring haptic feedback and dynamic, battery-efficient shimmer effects based on your active tier.
  * **User Experience Screens:** Added a comprehensive suite of premium UI screens, including `UserExperienceScreen`, `PlusLockedScreen`, and detailed onboarding flows (`WelcomeNewPlus`, `WelcomeBackPlus`).
  * **EdgeButton Migration:** Replaced legacy inline action buttons with ergonomic `EdgeButton` components across all subscription and welcome screens for improved Wear OS usability.
* **New: Live Dial Trackers:** Empowering the compass dial with real-time environmental data.
  * **Real-Time Celestial & Wind Data:** The Sun, Moon, and Wind trackers on the compass dial are no longer placeholders. They now consume live environmental data powered by the `CoreWeatherHandler` injected directly into the Wear OS module.
  * **Premium Feature Gating:** Advanced tracking tools, including the live Wind direction display on the compass rose and Custom Bearing indicators, are now fully functional and exclusively gated behind the Plus feature guard.
* **Core & Architecture: Phone-to-Watch Entitlement Sync:** Seamless cross-device subscription management.
  * **Data Layer Synchronization:** Engineered the `PlusStatusSyncManager` and `WearableDataListenerService`. The watch now seamlessly and securely syncs your active purchase date, license tier, and cryptographic JWT authentication tokens directly from the companion phone app via the Google Play Services Wearable Data Layer.
  * **Smart Background Polling:** Weather sync is now explicitly gated by UI visibility. The `setWeatherSyncActive` lifecycle event prevents unnecessary background data updates when compass screens are inactive, massively reducing battery drain.
* **Fixes & Stability: Sync Resilience:**
  * **Robust Error Handling:** Implemented a comprehensive `PlusSyncException` hierarchy with a strict 15-second timeout for phone-to-watch communication. Added granular, localized Toast feedback if the watch cannot reach the phone (e.g., Device Unreachable, Service Unavailable).
* **Global Localization: Expanded i18n:**
  * Added comprehensive, region-specific string resources for Plus features, synchronization statuses, feature locks, and detailed plan benefits across all supported smartwatch languages.


## Version 2.0.0 Beta 9
*(Released October 6, 2026)*

Welcome to Beta 9 of the 2.0.0 milestone. This update introduces three entirely new modular weather blocks to the forecast engine and a brand new Layout Priority architecture that lets users fundamentally customize the scale and emphasis of the compass interface across both Phone and Wear OS. Alongside these features, we've fortified the core widget sync engines and implemented rigorous timeout fallbacks for maximum offline resilience.

#### 📱 Phone
* **New: Advanced Weather Blocks:** Engineered full UI components, state mappers, and layout adapters for three new weather blocks: Visibility, Cloud Cover, and Dew Point.
  * **Visibility Block:** Added adaptive premium layouts (Small through ExtraLarge) and free-tier variants, featuring a specialized `VisibilityForecastChart` with collision-aware labels and empty state handling.
  * **Cloud Cover Block:** Introduced timeline charts with dynamic bar width sizing and local neighborhood bar height calculations to prevent visual crowding.
  * **Dew Point Block:** Built the `DewPointHumidityChart` with animated Bezier curves and a dynamic gap gradient fill between dew point and humidity data, complete with interactive haptic scrubbing and annotated tooltips.
* **New: Compass Layout Priority:** Implemented a new core customization engine allowing users to fundamentally alter the compass visual hierarchy.
  * Added three selectable modes: **Balanced**, **Emphasize Arcs**, and **Emphasize Compass**.
  * Built a premium `CompactPainterSegmentedRow` selector in the Compass Editor Panel for seamless switching.
  * Integrated `ResolvedLayoutMetrics` to dynamically calculate and scale the compass rose, peripheral texts, action buttons, and corner radii in real-time based on the selected priority.
* **Core & Performance: Glance Widget Sync Engine:** Resolved critical At a Glance sync freezes and state update failures.
  * Implemented `scheduleImmediateUpdate()` on widget placement to guarantee instant data hydration.
  * Isolated `updateAppWidgetState` within `EnvironmentSyncWorker` try-catch blocks to prevent single DataStore write collisions from aborting global widget redraws.
  * Hardened hardware camera request fallbacks in `ToggleFlashlightAction` to ensure the UI state reliably resets and redraws upon failure.
* **Core & Performance: Weather Engine Resilience:** Fortified network requests against packet loss and deadlock.
  * Enforced a strict 15-second timeout on Firebase Cloud Functions, organically remapping timeouts to standard offline fallbacks instead of infinitely hanging.
  * Bypassed the 10-minute network TTL cooldown when users manually trigger a forecast retry via UI interactions.
  * Intercepted empty backend forecast payloads (HTTP 200 with null body) and forcefully routed them to `EmptyResponseBodyException` to prevent infinite loading deadlocks.
* **Fixes & Stability: Altitude Engine:** Resolved critical barometric calculation drifting and sensor caching delays.
  * Refactored the Barometric Formula to derive Sea Level Pressure (P0) rather than utilizing strictly local pressure, eliminating severe altitude drift at higher elevations.
  * Implemented a 2.5-second `withTimeoutOrNull` lock during API calibration to actively await sleeping barometer sensors, preventing null caching and forcing stable pressure offsets over raw GPS.
* **Global Localization: Comprehensive Translations:** Massively expanded international string support across the app.
  * Added localized strings for all new weather info blocks (Wind Gusts, Beaufort Scale, UV Index, Dew Point) and specific visibility conditions (excellent, good, moderate, poor, very poor).
  * Translated the new compass layout priority settings.
  * Added localized error states including "extended details unavailable" and "tap to retry".

#### ⌚ Wear OS
* **New: Compass Layout Priority:** Brought the complete layout hierarchy customization directly to the wrist.
  * Added a new `LayoutPrioritySelectionScreen` featuring a horizontal pager for previewing and applying the **Balanced**, **Emphasize Arcs**, and **Emphasize Compass** modes.
  * Dynamically scales all Wear compass elements—including status icons, periphery typography, indicator metrics, and arc radii—using the shared `ResolvedLayoutMetrics` engine.
* **Core & Performance: Sensor Orchestration:** Decoupled monolithic handlers for cleaner architecture.
  * Split `WearLocationAndCalibrationHandler` into dedicated `WearLocationHandler` and `WearAltitudeCalibrationHandler` components for focused location and barometer streaming.
* **Fixes & Stability: Altitude Engine:** Resolved critical barometric calculation drifting and sensor caching delays.
  * Refactored the Barometric Formula to derive Sea Level Pressure (P0), eliminating severe altitude drift at higher elevations.
  * Implemented a 2.5-second `withTimeoutOrNull` lock during API calibration to actively await sleeping barometer sensors, preventing null caching.
* **Global Localization: Preview Labels & Weather Strings:**
  * Added localized preview labels for layout coordinates (LAT, LON) and altitude (ALT, INC) to support the new wrist layout preview selections.
  * Inherited all new weather metadata and visibility translation strings from the core shared modules.

## Version 2.0.0-Beta-8.1
*(Released October 02, 2026)*

This beta introduces a massive structural overhaul to spatial UI boundaries, focusing heavily on responsive micro-layouts and Material 3 Expressive components. We have replaced legacy static panels with highly intelligent, adaptive components, including new interactive charting engines and a fully hemisphere-aware celestial logic system that natively maps astronomical accuracy to your precise latitude.

Under the hood, this release fortifies the core state architecture. We've introduced strict emission guarantees and intelligent cache fallbacks to ensure weather data remains seamless and resilient during unexpected network drops or rate limit exceptions, preventing silent state failures across the application.

#### 📱 Phone
**Core & Architecture**: Structural enhancements to caching, network resilience, shared utilities, and UI state emissions.
- **State Management & Data Layer**
  - **Intelligent Weather Caching**: Overhauled fallback paths in `CoreWeatherHandler` to securely preserve and serve local cache data during network anomalies (`NoConnectivityException`, `RateLimitExceededException`). Enforced strict maximum cache staleness bounds (6 hours for current conditions, 24 hours for forecasts).
  - **State Flow Emission Guarantee**: Appended an `emissionTimestamp` property to the `WeatherFetchResult` payload. This forcefully bypasses `isSameData` equality constraints, guaranteeing robust downstream StateFlow emissions even when the upstream weather payload remains unchanged.
  - **Time Conversion Utility**: Added a `getLocalDateFromTimestamp` mapper inside the shared `TimeManager` to centralize highly precise epoch-to-LocalDate transformations dynamically mapped to the resolved target timezone.
- **Location Orchestration**
  - **Reactive Flow Mapping**: Wired full weather telemetry directly to location flow observations (`deviceSensorOrchestrator.currentLocation`), proactively triggering `attemptToLoadWeatherLocationData` the moment valid coordinates become available.

**New Additions**: Brand new interactive charting components, celestial capabilities, and localized telemetry dialogs.
- **Celestial Mechanics**
  - **Hemisphere-Aware Logic Engine**: Integrated `isApparentPathRightToLeft` telemetry to dynamically invert apparent celestial paths, arc sweep angles, and event markers across all Sun and Moon charts. This guarantees mathematically accurate horizon and celestial rendering for users in the Southern Hemisphere.
- **Interactive Weather Components**
  - **Pressure Bar Charts**: Completely replaced the legacy pressure comparison panel with a robust `PressureBarChart`. This new engine features interactive gesture scrubbing, haptic feedback ticks on selection changes, dynamic tooltips via `drawAnnotatedDataLabel`, and animated bar loading sequences.
  - **Contextual Weather Dialogs**: Introduced a unified `WeatherInfoDialog` framework. Badges across Wind and UV blocks are now interactive, revealing dynamically colored mini-cards detailing Beaufort Scale safety, Wind Gust speeds, exact Wind Direction mapping, and general UV Index explanations.

**UI & UX Polish**: Deep refinements to edge-to-edge layout rendering, typography scaling, and spatial optimizations.
- **Material 3 Expressive Design System**
  - **Modular State Screens**: Completely refactored the Weather Error, GPS Disabled, and Permission Request screens using the new `ExpressiveStateLayout` framework. This injects scrollable grid padding natively and scales dynamic `CloudOff` and `GpsOff` M3 icons perfectly.
  - **Edge-to-Edge Time Blocks**: Redesigned all time block variants for seamless edge-to-edge rendering, ripping out rigid constraints and adopting Material 3 Expressive typography rules (heavy weights, tight letter spacing, and compact `ExpressiveAmPmIndicator` views).
- **Responsive Micro-Layouts**
  - **Intelligent Spatial Bounds**: Conducted a massive spatial optimization across Wind, UV, Humidity, and Precipitation blocks. Enforced strict 1:1 aspect ratios (`.aspectRatio(1f)`) on icon surfaces, enabled text auto-hyphenation (`Hyphens.Auto`), and dynamically scaled layout proportions during `isCompact` state evaluations on narrow screens.
  - **Specialized Constrained Charts**: Engineered spatial-aware chart variants (`WideHumidityForecastChart`, `TallHumidityForecastChart`) that natively compress horizontal labels and amplify vertical curve variances to sit flawlessly within highly restricted grid columns.

**Fixes & Stability**: Crucial crash preventions, drawing glitch resolutions, and state guards.
- **Crash Resolutions**
  - **Deep Link Resource Fault**: Fixed a fatal `Resources$NotFoundException: Resource ID #0x0` triggered by external deep links (e.g., `showCard=PRECIPITATION`) opening Detail Panels while the app was force-stopped. Implemented a `DetailPanelSafeIcon` with a `CircularWavyProgressIndicator` loading fallback while dynamic drawables resolve.
- **Rendering Fixes**
  - **Precipitation Chart Glitch**: Eliminated a persistent 1-frame double-flash drawing bug in the `PrecipitationHybridForecastChart` by removing the redundant `AnimatedContent` transition wrapper and securely keying the drawing `Animatable` instance directly to the view state.
- **State Consistency**
  - **Infinite Loop Prevention**: Implemented strict state guards in `WeatherLocationHandler` to actively block redundant fallback weather refreshes if an `Error` or `Loading` state is already actively resolving in the UI.

## Version 2.0.0-Beta-8
*(Released September 29, 2026)*

This critical Beta release focuses on massive architectural upgrades, deeply refactored weather components, and crucial stability fixes. We have fundamentally restructured our weather engine, migrating the core fetching logic into our unified shared module. This not only resolves critical fetching loops and significantly accelerates UI loading times, but also paves the exact foundation required for advanced Wear OS weather integrations in the future.

Visually, this update introduces highly adaptive, dynamic chart systems for Pressure and Solar data, smart layout routing for an array of new weather blocks, and a highly requested mathematical upgrade to a precision 16-point compass rose. Alongside exhaustive internationalization, robust edit-mode protections, and smarter widget lifecycles, Beta 8 delivers a highly polished and stable experience.

#### 📱 Phone

* **Dynamic Weather Blocks & UI**: A massive expansion of the dashboard's visual capabilities, featuring fully adaptive layouts and smart container routing.
  * **Dynamic Pressure & Solar Charts**: Upgraded from static graphics to fully dynamic, responsive architectures. These charts now seamlessly adapt their scale, layout, and data density to fit various grid sizes (Small, Wide, Tall, Large, Extra-Large) and include full support for transparent and frosted backgrounds.
  * **New Block Architectures**: Introduced structural rendering components and UI state mappers for Time, Clock, Humidity, Location, Cloud Cover, and Visibility blocks. *(Note: Cloud Cover, Visibility, and Wind Quality are currently integrated into the default design schemas and data mappers; active UI rendering for these specific metrics will arrive in a future update).*
  * **Edit Mode Protections**: Implemented strict touch interception (`isEditMode`) across all newly added dynamic blocks. This ensures interactive elements (like nested smart cards) are safely disabled while the user is actively arranging their dashboard, preventing accidental taps.
  * **Smart Typography & Clustering**: Replaced static layouts with adaptive `BoxWithConstraints` and `DynamicChipGrid` systems. Text, icons, and charts now automatically scale, stack vertically, or conditionally suppress secondary descriptions based on the exact millimeter of available screen real estate.
  * **Peripheral Icon Contrast**: Fixed a clustering bug where stacked peripheral tracking indicators lost their contrast. Grouped icons now dynamically inherit a unified primary color tint, guaranteeing perfect legibility inside shared repulsion bubbles.

* **Core & Architecture**: Foundational upgrades to data fetching, geographical mathematics, and sensor telemetry.
  * **Decoupled Weather Engine**: We successfully extracted the `CoreWeatherHandler` and caching logic from the mobile app layer and migrated it entirely into the shared architecture module. By decoupling the UI from raw network execution, the dashboard now renders significantly faster, instantly consuming ready-state emissions.
  * **16-Point Compass Rose**: Completely upgraded the core directional mathematics from an 8-point system to a high-precision 16-point compass rose. The center readout and dynamic UI formatters will now accurately display granular headings (e.g., NNE, SSW, WSW).
  * **Hybrid GPS Altitude Tracking**: Engineered a proactive, barometer-less altitude tracking fallback system. Devices lacking dedicated hardware pressure sensors will now accurately track altitude changes using a mathematical GPS offset baseline captured at the exact moment of manual or API calibration.
  * **Global Localization**: Pushed a massive i18n update, adding comprehensive string translations for the compass dial editor, foldable mirroring setups, custom trackers, Qibla banners, and all newly introduced weather metrics across all supported language locales.

* **Fixes & Stability**: Deep systemic resolutions for application lifecycle and networking errors.
  * **Infinite Fetch Loop Resolved**: Fixed a critical caching logic flaw where microscopic physical sensor fluctuations (or a missing reverse-geocoded location name) triggered endless API retry requests. The engine now utilizes strict state equality checks and localized boundary validation to instantly break the loop, eliminating API rate-limit exceptions and massive battery drain.
  * **Widget Anti-Fatigue Recalibration**: The original widget cooldown mechanism was too aggressive. We reduced the lifecycle fatigue delays (e.g., Lifestyle insights dropped from 3 days to 24 hours, Observation insights from 2 days to 12 hours). Widgets will now feel significantly more "alive" and reactive to changing daily conditions, and a new temporal check ensures expired insights (like a Morning Greeting at 3 PM) are instantly flushed from the cache.
  * **Network Timeout ANR Prevented**: Replaced unbounded Kotlin standard library URL reading with explicit `HttpURLConnection` wrappers enforcing strict 15-second timeouts. This prevents the application's IO thread pool from starving on poor network connections, completely eliminating silent `nativePollOnce` Application Not Responding (ANR) crashes.
  * **Widget Deep Link Crash Fix**: Resolved a navigation crash where tapping a Glance Widget while the app was already in the background would aggressively nullify the intent before Jetpack Compose could read its arguments, breaking the routing tree.
  * **Dynamic Card Proportions & Sizing**: Fixed critical layout distortion and boundary issues affecting the dynamic Insight and Condition smart cards.
    * **Expressive Shape Symmetry**: Applied strict `aspectRatio(1f)` constraints to the icon surface containers within both cards. This guarantees that our dynamically generated expressive shapes maintain perfect mathematical symmetry and never stretch, squash, or skew, regardless of the viewport or container constraints.
    * **Insight Card Bounding Fix**: Resolved a layout bug where the `PrecipitationInsightCard` inadvertently consumed the entire vertical space of large blocks due to a hardcoded `fillMaxSize()` modifier, which was crushing adjacent charts. The cards now smartly wrap their intrinsic content while retaining the ability to stretch dynamically only when explicit layout weights are assigned by the parent.
    * **Component Modularization**: Decomposed the monolithic card structures (e.g., `ConditionSurfaceIconContainer`, `InsightTextColumn`) into scoped, highly reusable composables and unified the random shape generation logic via a centralized `ExpressiveShapeMapper` for absolute visual consistency across the dashboard.

#### ⌚ Wear OS

* **Core & Architecture**: Foundational upgrades to data fetching, geographical mathematics, and sensor telemetry.
  * **Decoupled Weather Engine**: We successfully extracted the `CoreWeatherHandler` and caching logic from the mobile app layer and migrated it entirely into the shared architecture module. By decoupling the UI from raw network execution, the dashboard now renders significantly faster, instantly consuming ready-state emissions. *(Note: This shared architectural leap is the exact foundation required to bring the advanced weather dashboard to Wear OS in the future).*
  * **16-Point Compass Rose**: Completely upgraded the core directional mathematics from an 8-point system to a high-precision 16-point compass rose. This precision upgrade automatically cascades down to the watch's center readouts, native Complications Services, and Wear OS Tiles (e.g., NNE, SSW, WSW).
  * **Hybrid GPS Altitude Tracking**: Engineered a proactive, barometer-less altitude tracking fallback system. Watches lacking dedicated hardware pressure sensors will now accurately track altitude changes using a mathematical GPS offset baseline captured at the exact moment of manual or API calibration.

* **UI & UX Polish**: Streamlining the wearable experience and optimizing render cycles.
  * **Calibration UI Overhaul**: Deeply modularized the altitude calibration screens into discrete action and effect handlers. We implemented exhaustive UI state mapping and custom edge button layouts to explicitly support the new hybrid `API_GPS` and `MANUALLY_GPS` tracking modes.
  * **Live Time Tickers**: Removed legacy inline coroutine delays on the Wear OS Compass Display, replacing them with a drift-free, highly optimized `LiveZonedDateTimeSecondTicker` for flawless periodic updates.

* **Fixes & Stability**: Deep systemic resolutions for application lifecycle and networking errors.
  * **Infinite Fetch Loop Resolved**: Fixed a critical caching logic flaw where microscopic physical sensor fluctuations triggered endless API retry requests. The engine now utilizes strict state equality checks and localized boundary validation to instantly break the loop, eliminating API rate-limit exceptions and battery drain.
  * **Network Timeout ANR Prevented**: Replaced unbounded Kotlin standard library URL reading with explicit `HttpURLConnection` wrappers enforcing strict 15-second timeouts. This prevents the application's IO thread pool from starving on poor network connections, completely eliminating silent `nativePollOnce` Application Not Responding (ANR) crashes.


## Version 2.0.0-Beta-7
*(Released September 25, 2026)*

This Beta release fundamentally transforms the Pixel Compass tracking architecture. We have introduced an advanced tracking ecosystem, transitioned to fully dynamic GPS waypoint navigation, and centralized our canvas rendering algorithms into a unified library. Furthermore, the Compass Editor has been reorganized to handle these new capabilities cleanly, and we've resolved critical layout persistence bugs for our foldable users.

*Note: The highly anticipated dynamic compass sizing adjustments are currently in development and will arrive in a future update.*

#### 📱 Phone

* **Trackers & Indicators**: A brand-new tracking ecosystem mapped directly onto your compass dial. Controls for these trackers are universally accessible across the app, located in both the new "Trackers" tab of the Compass Editor and under the "Trackers & Indicators" category in Compass Settings.
  * **Celestial Tracking (Sun & Moon)**: Integrated high-fidelity celestial tracking that projects the real-time azimuth and elevation of the Sun and Moon directly onto the compass perimeter. Includes dynamic vector icons that shift to reflect the current lunar phase and twilight events.
  * **Intelligent Qibla Navigation**: Implemented a localized Great-Circle calculator to dynamically track the bearing to Mecca. We've built an intelligent banner system: existing users in eligible regions will see a discovery banner, while new users in those regions will have the feature auto-enabled during onboarding (FTUE) with a banner explaining that it can be disabled at any time.
  * **GPS Waypoint Navigation (Plus Feature)**: Transitioned custom indicators from static degrees to a fully dynamic, real-world coordinate tracking engine. Plus users can now input specific Latitude and Longitude coordinates to calculate a real-time Great-Circle route to a destination. *(Note: This provides a straight-line geographical bearing and does not account for routing, topography, or elevation).*
  * **Segmented GPS Input & Smart Clipboard**: To support the new Waypoint system, we engineered a highly advanced `GpsTextField` composite. It natively supports segmented inputs for Decimal Degrees (DD), Degrees and Decimal Minutes (DDM), and Degrees, Minutes, Seconds (DMS). We also introduced an intelligent clipboard parser that automatically detects, extracts, formats, and validates coordinates pasted directly from your clipboard.

* **UI & UX Polish**: Streamlined customization workflows and expressive design updates.
  * **Compass Editor Overhaul**: To cleanly accommodate the new tracking features, the Compass Editor panel has been decoupled and divided into three distinct, scrollable tabs: **Style**, **Dial**, and **Trackers**.
  * **Smart Peripheral Clustering**: Engineered a dynamic repulsion algorithm (`PeripheralIndicatorCluster`) for the compass perimeter. If multiple tracking icons (Wind, Qibla, Moon, Custom) intersect or collide with cardinal text (N, S, E, W), the engine automatically clusters and displaces them along connected stems, guaranteeing pristine readability.

* **Weather Dashboard & Foldables**: Powerful fixes for dual-profile layouts and weather UI enhancements.
  * **Foldable Layout Synchronization**: Added a "Mirror Layouts" toggle inside the User Experience settings screen specifically for Foldable and Tablet users. You can now choose whether your compact (folded) and expanded (unfolded) screens share the exact same grid design, or remain entirely independent. An educational banner now appears in expanded viewports to explain this architecture.
  * **Weather Block Persistence Fix**: Resolved a deeply rooted deserialization bug where adding multiple weather blocks of the exact same type (e.g., two precipitation grids) would cause one to be silently discarded upon exiting edit mode.
  * **Precipitation Probability Fallback**: Updated the weather engine to intelligently default to a "Probability View" if active precipitation is detected but the actual liquid volume evaluates to zero, preventing the UI from appearing broken or empty.
  * **Celestial Chart Icons**: Replaced generic arrows with custom, high-fidelity vector icons (`moonrise`, `moonset`, `twilight`, and `dusk`) across the Sun & Moon path charts and celestial weather blocks.

* **Core & Architecture**: Structural reorganizations for UI state management and universal rendering.
  * **Unified Canvas Engine**: Migrated the entire compass face, tick placement, and peripheral indicator rendering logic into the shared `uicommon` module. The phone and watch now draw from the exact same mathematical geometry interface (`CoreCompassShapeMetrics`).
  * **Centralized Unit Conversions**: Centralized all degree, azimuth, and NATO Mil mathematical conversions into shared `TextFormatters` and `CompassMathUtils`. This completely eliminates redundant parsing logic and prevents formatting errors across both platforms.
  * **Trackers Handler Loop**: Created `CompassTrackersHandler` to continuously orchestrate location flows, weather states, and a 60-second internal ticking coroutine to calculate celestial shifts and waypoint bearings without freezing the UI thread.

#### ⌚ Wear OS

* **Trackers & Limitations**: Bringing the new tracker engine to the watch face, with specific platform considerations.
  * **Celestial & Qibla Navigation**: Inherits the exact same Great-Circle and celestial calculations as the mobile app. You can project Sun, Moon, and Mecca bearings directly onto your watch face.
  * **Important Wear OS Limitations**: Please note that the Plus subscription features (including GPS Waypoints) are not yet available on Wear OS. Additionally, the advanced weather data pipeline is not yet bridged to the watch. Because of this, the **Wind tracker is currently non-functional**, and the **Sun/Moon trackers will not display dynamic phase or weather icons** until a future update.
  * **Smart Peripheral Clustering**: Inherits the dynamic repulsion algorithm from the shared library. Watch face tracking icons will gracefully dodge cardinal letters (N, S, E, W) and cluster together on constrained displays.

* **Settings & UI**: Streamlined customization workflows and proactive feedback.
  * **Dedicated Tracker Settings**: Extracted all tracking toggles into a new, standalone `TrackerCustomizationScreen`. For maximum convenience, these controls are accessible from both the main Compass Settings and the visual Customization Screen.
  * **Native Wear OS Remote Input**: To prepare for future GPS Waypoint integration, we deprecated the cumbersome rotational picker for custom coordinates. We implemented native Wear OS `RemoteInput` intents, allowing users to type or use voice-to-text to define coordinates with built-in format validation and persistent inline error handling.
  * **Proactive Toast Warnings**: Implemented a centralized system for Toast messages. The watch will now actively intercept and warn you if you attempt to enable a tracker without meeting the proper prerequisites (e.g., missing Location permissions, Advanced Data disabled, or undefined target coordinates).

* **Core & Architecture**: Structural reorganizations for UI state management and universal rendering.
  * **Unified Canvas Engine**: Wear OS now directly consumes `drawUniversalCompassRose` and `PeripheralIndicatorMetrics` from the shared UI module, ensuring rendering parity with the mobile app while retaining watch-specific priority scaling (e.g., dynamically shrinking the compass to emphasize data arcs).
  * **Centralized State Validation**: Shifted boolean checks for True North and Tracker enablement directly into the `WearMainViewModel`, preventing local UI layers from falling out of sync with actual hardware or permission states.

## Version 2.0.0-Beta-6.1
*(Released September 22, 2026)*

This release focuses on deep architectural refactoring and vital stability improvements across the physical sensor orchestration layer. By completely overhauling the precipitation analysis engine and restructuring how flows combine during sensor initialization, we've resolved critical data freezing issues on SDK 37 and ensured highly accurate weather reporting for Free-tier users.

Alongside a unified UI state migration between mobile and watch modules, Beta 6.1 introduces highly responsive, constraint-aware layout optimizations, stunning custom weather vectors, and entirely new contextual error state frameworks designed to handle missing permissions and hardware drops gracefully.

#### 📱 Phone

* **Weather Engine & Logic**: Refinements to precipitation evaluation and chart synchronization.
    * **Precipitation Analyzer Free-Tier Fix**: Bypassed domain limitations for Free-tier users (who lack hourly array data) by evaluating `currentPrecipProb`, `currentPrecipQpf`, and `currentPrecipType` as explicit core parameters. This prevents the internal engine from falsely defaulting to "Clear/Dry" conditions when active precipitation is occurring.
    * **Precipitation Volume Thresholds**: Removed hardcoded probability constraints (e.g., `maxProb < 25`), enforcing strict minimum liquid and snow volume limits. This securely prevents trace atmospheric amounts from being inaccurately categorized as steady or prolonged precipitation windows.

* **Core & Architecture**: Structural reorganizations for UI state management, state holders, and sensor initializations.
    * **Weather State Encapsulation**: Refactored `WeatherScreen` to consume a single `WeatherScreenStateBundle` from `WeatherScreenStateHolder.kt`. This perfectly isolates layout strategy calculations, title formatting, and experimental API math from the pure UI rendering layer.
    * **Sensor Orchestrator Evolution**: Rebranded `CompassSensorOrchestrator` to `DeviceSensorOrchestrator` to accurately reflect its expanded responsibilities in managing all physical hardware tracking and GPS client lifecycles across the application.
    * **Centralized Permission Handling**: Injected `PermissionsAndFtueHandler` directly into ViewModel layers. This establishes a dynamic `locationPermissionStatus` StateFlow to continuously track sensor clearance across OS system dialogs.

* **Fixes & Stability**: Critical bug resolutions and system integration improvements.
    * **SDK 37 Sensor Deadlock Fix**: Resolved a critical issue where the compass azimuth permanently locked at 0 degrees. Injected `.onStart { emit(...) }` across all hardware sensor flows inside `DeviceSensorOrchestrator` to bypass coroutine deadlocks triggered by strict OS background execution delays.
    * **Location Permission Delegation**: Updated the permissions handler to immediately invoke `onPermissionLaunchResult.launch` for fine location access, bypassing redundant ViewModel validation hops and ensuring a seamless refresh upon explicit user consent.

* **UI & UX Polish**: Deep layout optimizations, vector integrations, and responsive constraints.
    * **Night Mode High-Contrast Visibility**: Replaced surface variant colors with `onSurfaceColor` fallbacks in the UV Risk card, drastically improving text readability and contrast in dark mode environments.
    * **Contextual Error & Loading States**: Implemented decoupled state components (`WeatherEmptyState`, `WeatherErrorState`, `WeatherGpsDisabledState`, `WeatherPermissionState`). Replaced static loaders with a structural skeleton loader that dynamically mirrors the user's custom masonry grid layout positioning using `WeatherGridSpanResolver`.
    * **Dynamic Layout Constraints**: Constrained the Sun/Moon path chart to `fillMaxSize` using a calculated `safeTextWidth` matching 1.4x the inner arc radius, guaranteeing labels never collide with the dome stroke. Transitioned degree conversions to highly precise `kotlin.math.PI` calculations.
    * **Adaptive Typography in Pressure Blocks**: Introduced `shouldUseCompactTypography` to dynamically scale down metrics and spacing within the Pressure layout, gracefully hiding secondary trends via `shouldHideTrendEntirely` when vertical space compresses below 85dp.
    * **Custom Weather Vectors**: Replaced generic Material icons with custom, high-fidelity drawable resources for rain, snow, and sun categories. Enabled single-color vector tinting for assets like `ic_weather_rainy` to seamlessly inherit dynamic OS themes.
    * **Compact Daily Forecast Enhancements**: Replaced text-based arrows with dynamic Material vector icons (`ArrowUpward`, `ArrowDownward`) in the super compact temperature pills, calculating exact inner width and utilizing infinite `basicMarquee` scrolling to prevent horizontal clipping.

* **Localization**: Regional translation updates.
    * **Portuguese (pt-rPT) Tuning**: Refined the bottom navigation label from "Meteorologia" to "Clima" for a more natural, concise fit.

#### ⌚ Wear OS

* **Core & Architecture**: Structural reorganizations for UI state management and sensor initializations.
    * **Unified UI State Module**: Extracted `WeatherAndLocationUiState` from local app packages and relocated it into `shared.viewmodel.weather`, establishing a unified state architecture across both mobile and watch platforms.
    * **Nullable Altitude Flow**: Modified `AltitudeManager` to return `Flow<Double?>`, explicitly handling the absence of altitude data during cold starts to bypass initialization null pointer constraints and allow downstream orchestrators to recover gracefully.

* **Fixes & Stability**: Critical sensor initialization and loop prevention updates.
    * **Ambient Mode Sensor Deadlocks**: Added `.onStart { emit(...) }` to combine blocks within `WearCompassSensorOrchestrator` and `WearMainViewModel` to definitively eliminate coroutine deadlocks when the watch enters Ambient Mode or delays initial sensor boot.
    * **Altitude Type Mismatch Resolution**: Integrated the updated nullable `AltitudeManager` flow using explicit type casting, falling back safely to GPS altitude or `0.0` to guarantee `CompassData` instantiation without crashing watch face complications or background tiles.

* **UI & UX Polish**: Visual refinements, watch-specific layout protections, and error handling.
    * **App Verification Error State**: Implemented a responsive `AppVerificationErrorState` composable that halts infinite loading loops if Play Integrity or Firebase App Check validation fails. The layout automatically scales between `CompactAppVerificationError` and `StandardAppVerificationError` to perfectly map constrained Wear OS viewports without forcing the user to scroll.

## Version 2.0.0 Beta 6
*(Released September 21, 2026)*

Welcome to Beta 6! This massive update overhauls our underlying layout storage architecture, introducing an intelligent, declarative dual-profile system that completely separates free and premium configurations across mobile and expanded viewports.

We are also rolling out deeply responsive, adaptive weather blocks for Atmospheric Pressure, UV Index, and Sun & Moon cycles, packed with interactive, surface-agnostic forecast charts. Expect precise rendering, smarter meteorology logic, massive battery optimizations for data synchronization, and a heavily polished layout editor experience.

#### 📱 Phone
* **Core & Architecture**: A completely rebuilt, declarative foundation for layout management and state synchronization.
  * **Dual-Profile Layout Engine**: Introduced a silent `WeatherLayoutMigrationManager` that seamlessly upgrades legacy layouts and generates device-specific grids (2-column for mobile, 3-column for tablets/foldables). Layouts are now strictly segregated by Free and Plus subscription tiers via `PlusFeatureGuard`, safely isolating premium blocks into their own independent preference flows.
  * **Editor State Synchronization**: Upgraded `WeatherViewModel` to track reactive screen dimensions and route structural mutations explicitly to the active viewport profile. Deserialization logic now automatically sanitizes and deduplicates weather blocks, resolving long-standing legacy caching bugs.
  * **Deep Link Navigation Fix**: Resolved a critical navigation controller bug where handling external deep links (e.g., Settings) during edit mode would globally hide the bottom navigation bar and rail. The edit state evaluation is now strictly bound to the active editor route.
* **Weather Engine & Logic**: Smarter, proactive meteorological analysis to prevent false alerts and track intense weather shifts.
  * **Proactive Precipitation Analyzer**: Eliminated false positive rain alerts. The engine now strictly requires volumetric data (`qpf > 0.0`) alongside probability thresholds (min 30%) before triggering active rain or snow warnings, effectively filtering out high-chance but zero-volume anomalies.
  * **Rapid Pressure Trends**: Rebuilt the domain `PressureAnalyzer` to evaluate 6-hour atmospheric windows using linear regression instead of basic two-point comparisons. Added tracking for high-intensity `RAPIDLY_RISING` and `RAPIDLY_FALLING` states to predict fast clearing skies or impending severe storms.
  * **Insights String Formatting**: Fixed a UI rendering issue where raw unformatted string placeholders (`%1$s`) appeared in weather state transitions. Parameterized forecast strings are now properly separated from static current-state transition labels.
* **Expressive UI & Charts**: Massive visual upgrades, surface-agnostic rendering, and dynamic responsiveness.
  * **Surface-Agnostic Charts**: Stripped rigid background Cards from `SunMoonPathChart`, `MoonPhaseChart`, `UvForecastChart`, and `CloudCoverForecastChart`. These components now natively inherit external container styles (like frosted glass) and utilize interactive pointer inputs for smooth hover scrubbing without blocking native horizontal scrolling.
  * **Dynamic Temperature Gradients**: The Extra Large Daily Forecast chart now utilizes procedurally generated, theme-aware `Brush.horizontalGradient` mappings for stroke lines and fill areas, beautifully visualizing temperature shifts sequentially across the canvas.
  * **Precipitation Chart Refinements**: Removed legacy dynamic zoom, relying instead on calculated ceiling thresholds (1.5x max value) for organic magnification. Fixed Bezier fill paths to align strictly with X-offsets, eliminating visual triangle artifacts at the zero origin. Start and Peak highlight chips now dynamically hide when scrubbing nearby to prevent label overlap.
  * **System Integration & Haptics**: The immersive mode `DataSourceFooter` now renders a stunning frosted glass background and dynamically syncs with the OS 12/24-hour time format preference. Action icons on weather block headers now trigger precision tick haptics.
* **Weather Modules**: Deep sub-categorization of our new adaptive blocks and forecast blocks.
  * **Precipitation Precision**: Transitioned to `DecimalFormat` to automatically strip trailing zeros while preserving 2-3 decimal precision for trace amounts. Negligible quantities (below 0.001in or 0.01mm) are safely clamped to zero to eliminate visual noise. Highlight sections now feature 16dp rounded corners and dynamic gradient brushes.
  * **Atmospheric Pressure**: Shipped completely new responsive grid components (Small through Extra Large). Includes a `PressureComparisonChart` with an adaptive legend that dynamically hides when vertical viewport space drops below 140dp, ensuring the canvas is never clipped.
  * **UV Index Engine**: Built a robust `UvTypographyMapper` that dynamically scales font weight and text style based on the active risk severity (Night to Extreme). Long advice strings now utilize an infinite, smooth marquee scroll (30dp velocity) instead of abrupt text truncation.
  * **Sun & Moon Cycles**: Completely redesigned the `ExtraLargeSunMoonBlock` to feature a full-width vertical layout with an underlying row of synchronized celestial statistics (Sun Events, Moon Phase, Rise/Set times).
  * **Daily & Wind Forecasts**: Built a "Super Compact" mode for vertically constrained Daily Forecast footprints, morphing temperature pills into a circular layout that auto-toggles between minimum and maximum temperatures every 3 seconds. The Wind block now forces strict single-line constraints to prevent text wrapping on smaller viewports.

## Version 2.0.0 Beta 5
*(Released September 17, 2026)*

Welcome to Beta 5. This update brings a massive under-the-hood engine overhaul with our new 2D absolute masonry grid layout, delivering ultra-smooth drag-and-drop mechanics and block resizing. We are also introducing completely redesigned adaptive Precipitation, Wind, and Daily Forecast blocks, alongside expanded free-tier variants. Finally, we are rolling out critical stability fixes for data caching, UI state preservation, and dynamic layout adaptation.

#### 📱 Phone

* **Core & Architecture: Masonry Grid Layout Engine:** Implemented a new absolute 2D bin-packing layout resolver to handle complex dynamic weather grids.
  * Replaced sequential lazy grids with coordinate-based `WeatherGridSpanResolver` for exact 1:1 pixel-perfect drag, drop, and resize gestures, now supporting dynamic resizing from all four corners.
  * Introduced `WeatherGridDragDropState` to decouple real-time interaction coordinate translations from persistent data stores.
  * Implemented seamless spatial transitions using `animateDpAsState` for computed block offsets.

* **New: Precipitation Ecosystem:** A complete overhaul of precipitation data mapping and visualization.
  * Added `PrecipitationHybridForecastChart` utilizing `horizontalScroll` with dynamic content bounds, gracefully toggling between probability and volume metrics.
  * Introduced adaptive `PrecipitationBlock` routing, including new optimized Free-tier layouts (`SmallPrecipitationBlockFree`, `WidePrecipitationBlockFree`) and a universal `PrecipitationDryStateCard` fallback.
  * Built advanced timeline intelligence in `PrecipitationBlockMapper` to calculate peak volumes, start/stop times, exact timezone-aware localized markers, and precise snow detection logic.

* **New: Advanced Wind Blocks:** Comprehensive modularization and visual redesign of wind telemetry.
  * Extracted the `InteractiveWindCompass` as a highly flexible dial component capable of adapting to parent constraints with native tap-to-toggle gestures.
  * Integrated Beaufort scale calculations, localized gust badges, and direction vector mapping directly into the UI state, supporting expanded Free-tier layouts.
  * Centralized `WindForecastChart` as a robust shared component, featuring rich tooltips, dynamic inner padding, and responsive density-aware scaling.

* **New: Daily & Hourly Forecast Enhancements:** Major visual and structural updates to predictive timelines.
  * Redesigned the `ExtraLargeDailyForecastBlock` into a dual-pane layout optimized for tablets and foldables, featuring staggered entrance animations.
  * Introduced adaptive compact modes for hourly forecast pills, scaling dimensions dynamically based on available vertical constraints.
  * Added vibrant gradient day labels ("Today") and adaptive temperature pills that smartly format text when vertical space is restricted.

* **UI & UX Polish: Editor Haptics & Interactions:** Introduced deep tactile feedback and intelligent touch handling for layout customization.
  * Added specialized haptic waveforms: ascending confirmation when placing blocks, lightweight double-ticks when crossing grid boundaries, and rigid double-buzzes when hitting layout resize limits.
  * Automatically disabled interactive block elements (like charts, daily forecast paging, tabletop mode switching, and compasses) while in Edit Mode to prevent nested gesture conflicts.
  * Introduced clickable `WeatherEmptySlot` targets to streamline adding new blocks directly to the grid.

* **UI & UX Polish: Environmental Backgrounds:** Upgraded atmospheric rendering layers and logical season resolutions.
  * Redesigned `HorizonHillsLayer` with multi-layered 3D terrain shading, utilizing distinct vertical gradients to create a tactile sense of depth.
  * Migrated `CelestialStarsLayer` to procedural generation bound by fixed seeds, permanently fixing visual jump artifacts during device rotation or layout resizing.
  * Refined seasonal mapping to trigger on precise astronomical days (equinoxes/solstices) rather than basic month changes.
  * Preserved immersive particle animations across foldable hinge transitions (Tabletop/Book modes) using `movableContentOf` composable locals.
  * Added strict override logic to force `Winter` volumetric terrain rendering during active snow conditions regardless of the calendar date, and removed unrealistic swaying effects from ground-level spring flowers.

* **Improvements: Insight & Alert Engine:** Smarter local notification generation and contextual data evaluation.
  * Implemented stateful precipitation tracking (`wasPrecipitating`) to dispatch localized trend alerts based on real-time starting and stopping transitions.
  * Added `expirationTimeMs` to `GlanceInsight` logic to automatically purge obsolete system insights (e.g., UV Index fading perfectly at sunset).
  * Upgraded `CurrentSubItemsPriorityManager` to guarantee critical safety alerts render above standard metrics in the active conditions block.

* **Fixes & Stability: Data Caching & Reliability:** Addressed critical bugs affecting data accuracy, deep linking, and layout stability.
  * Fixed an issue where duplicate weather blocks failed to update their transparency state; transparency is now accurately synchronized via type-based keys instead of instance UUIDs.
  * Resolved a localization bug where current condition headers defaulted to raw English enums; the UI now correctly binds to the translated API descriptions.
  * Protected essential fixed blocks from accidental deletion during masonry layout reordering passes.
  * Validated spatial cache boundaries before reusing weather data, explicitly preventing stale fallback data from rendering if the user traverses outside defined location thresholds.
  * Eliminated skeleton loading flash artifacts by implementing a staggered opacity crossfade and a strict 150ms initialization grace period.
  * Handled `ScreenCutoutScaffold` to apply animated corner radii to all four structural edges correctly.
  * Ensured App deep links gracefully discard unsaved `WeatherEditorViewModel` states to prevent UI lockups during intent navigation.
  * Fixed combined text formatting errors in `AtAGlanceLayout` and ensured the detail panel reactively observes `fullWeatherData` to prevent stale rendering.

#### ⌚ Wear OS

* **Core & Architecture: Masonry Grid Layout Engine:** Implemented a new absolute 2D bin-packing layout resolver to handle complex dynamic weather grids.
  * Replaced sequential lazy grids with coordinate-based `WeatherGridSpanResolver` for exact 1:1 pixel-perfect drag, drop, and resize gestures, now supporting dynamic resizing from all four corners.
  * Introduced `WeatherGridDragDropState` to decouple real-time interaction coordinate translations from persistent data stores.
  * Implemented seamless spatial transitions using `animateDpAsState` for computed block offsets.

* **New: Precipitation Ecosystem:** A complete overhaul of precipitation data mapping and visualization.
  * Added `PrecipitationHybridForecastChart` utilizing `horizontalScroll` with dynamic content bounds, gracefully toggling between probability and volume metrics.
  * Introduced adaptive `PrecipitationBlock` routing, including new optimized Free-tier layouts (`SmallPrecipitationBlockFree`, `WidePrecipitationBlockFree`) and a universal `PrecipitationDryStateCard` fallback.
  * Built advanced timeline intelligence in `PrecipitationBlockMapper` to calculate peak volumes, start/stop times, exact timezone-aware localized markers, and precise snow detection logic.

* **New: Advanced Wind Blocks:** Comprehensive modularization and visual redesign of wind telemetry.
  * Extracted the `InteractiveWindCompass` as a highly flexible dial component capable of adapting to parent constraints with native tap-to-toggle gestures.
  * Integrated Beaufort scale calculations, localized gust badges, and direction vector mapping directly into the UI state, supporting expanded Free-tier layouts.
  * Centralized `WindForecastChart` as a robust shared component, featuring rich tooltips, dynamic inner padding, and responsive density-aware scaling.

* **New: Daily & Hourly Forecast Enhancements:** Major visual and structural updates to predictive timelines.
  * Redesigned the `ExtraLargeDailyForecastBlock` into a dual-pane layout optimized for tablets and foldables, featuring staggered entrance animations.
  * Introduced adaptive compact modes for hourly forecast pills, scaling dimensions dynamically based on available vertical constraints.
  * Added vibrant gradient day labels ("Today") and adaptive temperature pills that smartly format text when vertical space is restricted.

* **UI & UX Polish: Editor Haptics & Interactions:** Introduced deep tactile feedback and intelligent touch handling for layout customization.
  * Added specialized haptic waveforms: ascending confirmation when placing blocks, lightweight double-ticks when crossing grid boundaries, and rigid double-buzzes when hitting layout resize limits.
  * Automatically disabled interactive block elements (like charts, daily forecast paging, tabletop mode switching, and compasses) while in Edit Mode to prevent nested gesture conflicts.
  * Introduced clickable `WeatherEmptySlot` targets to streamline adding new blocks directly to the grid.

* **UI & UX Polish: Environmental Backgrounds:** Upgraded atmospheric rendering layers and logical season resolutions.
  * Redesigned `HorizonHillsLayer` with multi-layered 3D terrain shading, utilizing distinct vertical gradients to create a tactile sense of depth.
  * Migrated `CelestialStarsLayer` to procedural generation bound by fixed seeds, permanently fixing visual jump artifacts during device rotation or layout resizing.
  * Refined seasonal mapping to trigger on precise astronomical days (equinoxes/solstices) rather than basic month changes.
  * Added strict override logic to force `Winter` volumetric terrain rendering during active snow conditions regardless of the calendar date, and removed unrealistic swaying effects from ground-level spring flowers.

* **Improvements: Insight & Alert Engine:** Smarter local notification generation and contextual data evaluation.
  * Implemented stateful precipitation tracking (`wasPrecipitating`) to dispatch localized trend alerts based on real-time starting and stopping transitions.
  * Added `expirationTimeMs` to `GlanceInsight` logic to automatically purge obsolete system insights (e.g., UV Index fading perfectly at sunset).
  * Upgraded `CurrentSubItemsPriorityManager` to guarantee critical safety alerts render above standard metrics in the active conditions block.

* **Fixes & Stability: Data Caching & Reliability:** Addressed critical bugs affecting data accuracy, rendering, and layout stability.
  * Fixed an issue where duplicate weather blocks failed to update their transparency state; transparency is now accurately synchronized via type-based keys instead of instance UUIDs.
  * Resolved a localization bug where current condition headers defaulted to raw English enums; the UI now correctly binds to the translated API descriptions.
  * Protected essential fixed blocks from accidental deletion during masonry layout reordering passes.
  * Validated spatial cache boundaries before reusing weather data, explicitly preventing stale fallback data from rendering if the user traverses outside defined location thresholds.
  * Eliminated skeleton loading flash artifacts by implementing a staggered opacity crossfade and a strict 150ms initialization grace period.
  * Fixed combined text formatting errors in `AtAGlanceLayout` and ensured the detail panel reactively observes `fullWeatherData` to prevent stale rendering.

* **Core & Architecture: Onboarding Refactor:** Dedicated Wear OS cleanup for user introduction flows.
  * Extracted, renamed, and centralized all tutorial layers (Level, Settings, and Compass) into a unified `onboarding` package for cleaner screen composition on compact surfaces.

## Version 2.0.0 Beta 4
*(Released September 12, 2026)*

Welcome to Beta 4 of Pixel Compass 2.0.0! This release introduces the foundational architecture for our highly anticipated adaptive weather layout grid and customizable block editor. Please note that the **Grid, Resize interactions, and the new Wind layout are currently Work In Progress (WIP)**. Additionally, several other weather cards have been temporarily disabled in this beta to ensure baseline stability while we stress-test the new editor engine.

Under the hood, this update completely integrates the Plus tier access controls, refines our frosted glass rendering aesthetics, optimizes editor state management, and fixes critical background sync loops to protect battery life during fatal authentication errors.

#### 📱 Phone
* **[WIP] New: Adaptive Layout Grid & Resizing Engine:** We've completely rewritten the weather grid to support fully dynamic, customizable block layouts.
  * **Lifecycle Gestures:** Refactored interactions to use discrete `onResizeDragStart`, `onResizeDrag`, and `onResizeDragEnd` callbacks. Added bottom-right corner gesture detection for bidirectional, symmetrical block resizing.
  * **Grid Span Resolution:** Replaced legacy look-ahead reordering with `WeatherGridSpanResolver`. This provides strict sequential block processing, context-aware gap sizing, and automatically appends interactive empty slots (`WeatherEmptySlot`) during edit mode.
  * **2D Thresholds:** Introduced `resolveAdvancedResize` to calculate target layout sizes based on 2D cumulative drag offset thresholds upon gesture completion.
* **[WIP] New: Wind Block & Expanded Sizes:** Expanding the widget library with new adaptive footprints.
  * **Wind Variants:** Implemented `WindBlock` featuring Large, Wide, and Small variants. Includes an animated Mini Compass and a mapped insight card for wind speed, gusts, and cardinal direction.
  * **Vertical Adaptation:** Introduced `TALL` (1:2 aspect ratio) and `EXTRA_LARGE` (3:2 aspect ratio) grid sizes. `DailyForecastBlock` now utilizes dimension-based adaptive rendering via `BoxWithConstraints` instead of rigid height parameters.
  * **Dynamic Sub-item Widths:** Contextual cards inside the Current Conditions block now calculate adaptive horizontal widths based on available container bounds, eliminating hardcoded widths.
* **Core & Performance: Plus Tier Enforcement:** Comprehensive access control and state management for premium features.
  * **Feature Gating:** Deployed `PlusFeatureGuard` across the layout engine to securely filter premium weather blocks, downgrade background/transparency modes, and gate advanced detail panels (Dew Point, Visibility, etc.) for non-Plus users.
  * **Upgrade UI:** Integrated `PlusUpgradePlaceholder` featuring a beautiful glassmorphic container layered over a Canvas-based simulated chart, replacing the old generic shimmer state.
  * **Preference Alignment:** Updated `PlusSettingsBackupManager` to serialize and restore complex weather layout preferences, handling element-specific card transparency settings.
* **UI & UX Polish: Editor Controls & Frosted Glass:** Major aesthetic upgrades to the editing experience and core visuals.
  * **Frosted Glass Tuning:** Dialed in `HazeBlurStyle.Material3` by increasing blur radius and noise factor. Reduced container and border opacities to enhance the premium glass effect.
  * **Smart Typography Contrast:** Text colors now dynamically adapt using `WeatherEnvironmentLogic.isBackgroundDark`, evaluating day/night cycles alongside severe dark-sky weather (e.g., thunderstorms).
  * **Unified Editor Panels:** Centralized opacity and styling logic with `WeatherCommonStylePanel`. Editor controls, toggles, and segments now dynamically dim and display a Plus badge for premium options.
  * **Responsive PillTabSelector:** Upgraded transitions using Material 3 Expressive motion constraints (Emphasized Decelerate). Unselected tabs smoothly collapse into compact icon-only modes instead of abruptly clipping off-screen.
  * **Skeleton Loading:** Replaced static loading spinners with a responsive skeleton shimmer grid (`WeatherLoadingState`) that accurately mirrors the active layout strategy configuration.
* **Fixes & Stability: Engine & State:**
  * **Background Sync Loop Fix:** Fixed an issue where `EnvironmentSyncWorker` would continuously retry on fatal `AppVerificationFailedException` or unauthenticated Firebase errors. It now cleanly cancels via `EnvironmentSyncScheduler` and returns a failure result.
  * **Selection Desync:** Resolved a visual bug where dynamic cards and compass arcs maintained overlapping active selection borders in edit mode by properly observing global `CompassEditorViewModel` state shifts.
  * **Book Mode Fixes:** Fixed vertical layout constraints in `BookModeLeftPane` during edit mode, enabling dynamic column heights and scrolling without overlapping editor overlays.
  * **Deep Linking:** Added native `/weather` intent handling via `MainIntentHandler` for deep link navigation routing.

## Version 2.0.0 Beta 3
*(Released September 9, 2026)*

This beta marks a massive leap forward for customization and environmental immersion. We're introducing a fully interactive Weather Layout Editor, a completely rewritten and dynamic Easter Egg system, and deep architectural upgrades to make the app flawless on foldable devices and tablets.

#### 📱 Phone
* **New: Interactive Weather Layout Editor:** Take complete control over your Weather screen with our new robust, drag-and-drop customization engine.
  * **Drag, Drop & Resize:** Long-press any block to enter edit mode. You can drag and drop blocks to reorder them or use the new visual resize handles on the borders to dynamically stretch blocks (Small, Wide, Large) with smooth, elastic scale animations.
  * **Floating Tool Studio:** A new floating bottom bar (`WeatherEditorFloatingBar`) offers modular tabs to change block types, toggle card transparency (Solid, Frosted Glass, Auto), and swap icon styles (Legacy, Vibrant, Immersive).
  * **Background & Layout Controls:** Customize how the environment renders (Compact, Expanded, Immersive, or the Hidden mode) and arrange your current condition typography (Automatic, Split, Horizontal).
  * **Undo/Redo History:** The editor saves snapshots of your drafts in real-time, allowing you to seamlessly undo, redo, or discard changes before saving them to your preferences.
* **New: Dynamic Environmental Easter Eggs:** We completely tore down the old easter egg system. It is now highly modular, tracks concurrent events (e.g., ground and sky effects simultaneously), and reacts dynamically to real-world weather, seasons, and hemispheres.
  * **Snowman Lifecycle:** The snowman now has "structural health". He gets built during snowstorms, blows around in the wind, and slowly melts into a puddle if the weather warms up over the following days.
  * **Boats & Sailboats:** Discover sailboats, dinghies, and fishing boats dynamically bobbing in the water layer, complete with physical buoyancy, dynamic shadows, and glowing lanterns that reflect on the water at night.
  * **Aviation Upgrades:** Commercial airplanes now leave daylight vapor trails (contrails) and feature blinking red/white navigation strobes at night. Paper planes have new loop-de-loop flight physics and will crash and crumple if it rains or winds get too heavy.
  * **Auroras & Meteor Showers:** Added volumetric Aurora Borealis/Australis and shooting star showers that reflect off the water. The engine now actively tracks real-world meteor peaks (Perseids, Geminids, etc.) based on your hemisphere.
  * **Migrating Birds & Halloween:** Look out for V-formation bird flocks migrating across the sky and a glowing, carved pumpkin (Jack-o'-lantern) that appears during Halloween. *(Note: UFO and Sandcastle easter eggs have been retired).*
* **UI & UX Polish: Volumetric Rendering Engine:** We've pushed the background rendering engine to new heights for unprecedented realism.
  * **True Depth & Occlusion:** Sun, moon, and water reflections now respect the actual horizon line generated by the rolling hills and terrain, instead of being cut off by an invisible straight line.
  * **Seasonal Terrain & Flora:** The volumetric terrain dynamically blends grass colors and spawns seasonal details: falling leaves in Autumn and swaying flowers in Spring.
  * **Glassmorphism:** Added the latest Haze library (2.0.0-beta02) to deliver gorgeous, real-time frosted glass blur effects behind your weather cards.
  * **Dynamic Typography:** Integrated *Roboto Flex* variable fonts. The physical weight of the weather condition text now animates dynamically based on weather severity (e.g., heavier fonts during storms and high winds).
* **UI & UX Polish: Foldable & Tablet Architecture:** The app no longer just scales up; it intelligently adapts to any screen posture.
  * **Native Book Mode:** On foldable devices, the `FoldableLayoutResolver` detects if you are in tabletop or book mode, brilliantly routing the layout to avoid the hinge by placing current conditions on one screen and scrollable forecast grids on the other.
  * **Adaptive Blocks:** Forecast blocks dynamically alter their internal components based on available space—switching from simple horizontal lists on small screens to detailed Canvas charts on expanded displays.
* **UI & UX Polish: "What's New" Screen Overhaul:** The update release notes screen has been completely redesigned and modularized from the ground up.
  * **Adaptive Foldable Layouts:** Through the new `WhatsNewLayoutDispatcher`, the screen now intelligently adapts its layout and feature cards to look perfect on both compact phones and expanded foldable displays.
  * **Confetti Physics & Haptics:** Celebrate new updates with a brand-new `ConfettiExplosion` particle system featuring frame-based physics. This is perfectly synchronized with the `HapticFeedbackManager` to deliver satisfying tactile responses as you interact with the release notes.
* **Fixes & Stability: Compass & Diagnostics Overhaul:**
  * **Compass Modularization:** Broke down the monolithic Compass screen. Elements like calibration hints, altitude status, and layouts are now cleanly separated.
  * **Smarter Wind Indicator:** Redesigned the wind indicator on the compass rose. It now auto-hides colliding cardinal labels to keep the dial clean and legible.
  * **Unified Diagnostic Banners:** The new `BannerOrchestrator` intelligently manages and prioritizes diagnostic warnings (GPS, battery optimization, missing permissions) across both the Weather and Compass screens.
* **Under the Hood: Debug Tools & Synchronization:**
  * **WeatherSyncOrchestrator:** A new central brain manages all network calls, permission checks, and hourly cache expirations, specifically optimizing forecast fetches for Plus users.
  * **Advanced Developer Menu:** The Debug Overlay was totally rebuilt. It now features interactive "pill" selectors, a time-slider, auto-play time simulation, and the ability to force-spawn specific seasons, hemispheres, or easter egg stages.
  * **Build System:** Bumped the NDK to `27.1.12297006` and resolved deep dependency conflicts for Guava and AndroidX Concurrent Futures.

#### ⌚ Wear OS
* **Core & Performance: NDK Update:** Upgraded to NDK 27.1.12297006 for improved performance and stability.

## Version 2.0.0 Beta 2
*(Released September 3, 2026)*

This beta update introduces a fully functional Weather screen, complete with stunning atmospheric background animations and specialized layouts for foldable devices. We've also deeply refined the underlying architecture and completely overhauled how detail panels and insights are displayed.

#### 📱 Phone
* **New: Immersive Weather Environments:** We've introduced a stunning, dynamic weather environment engine. The app now features a fully animated background layer for the new Weather screen.
    * **Dynamic Canvas Layers:** The background dynamically composes layers for volumetric clouds, fog, lightning, starry night skies, rain (including wind-slant physics), and snow accumulation based on live weather data.
    * **Extreme Conditions:** Dedicated environment themes have been added to visualize specific severe scenarios, including hot heat mirages, freezing frost, tornadoes, and hurricanes.
* **New: Foldable & Tablet Weather Layouts:** The Weather screen now fully supports foldable devices (like the Pixel Fold) and large tablets.
    * **Adaptive Grids:** The layout automatically transitions from a compact 2-column view to an expanded 4-column view, applying correct system insets to prevent overlap with the navigation bar.
    * **Posture Awareness:** When a foldable device is in "half-opened" (tabletop) mode, the UI intelligently pins the current conditions to the top half of the screen while keeping the forecast blocks scrollable below.
* **UI & UX Polish: Detail Panels & Insights Redesign:** We've completely restructured how detailed information is presented.
    * **Condition & Insights Panel:** The obsolete monolithic Forecast panel has been retired (as forecasting is now handled by the new Weather screen). In its place, we introduce the brand new `ConditionInsightDetailPanel`. This panel beautifully presents current atmospheric conditions alongside dynamic, contextual insights using newly designed, semantic `InsightDetailCard`s.
    * **Header Redesign & Unit Menus:** Completely redesigned the `DetailPanelHeader` across all panels (Compass, UV, Wind, etc.). It now features an inline layout with marquee scrolling for long titles, and seamlessly integrates the new `ExpressiveUnitMenu` directly into the top row—replacing the bulky legacy unit selectors.
    * **Cleaner Visual Hierarchy:** We stripped out redundant section headers and removed repetitive secondary charts (like cloud cover or sun path charts) from specialized panels (UV, Visibility, Solar Intensity) to provide a much cleaner, focused data view.
    * **"Feels Like" Temperature:** The current weather block on the main screen now prominently embeds the "Feels Like" temperature directly within the visual temperature range bar.
* **Fixes & Stability: Altitude Calibration & Polish:**
    * **Z-Ordering Bug:** Fixed a visual glitch where the altitude calibration sheets would sometimes render *behind* the main bottom sheet.
    * **Haptic Consistency:** Added missing tactile haptic feedback to the bottom navigation bar tabs, top bar action buttons, and all buttons within the altitude calibration sheet.
    * **Geocoded Titles:** The top bar on the Weather screen now properly parses raw geocoded location names, intelligently stripping out redundant prefixes (like "State of") for a cleaner display.
* **Under the Hood: Architecture & Build Updates:**
    * **Unified Entrance Animations:** Forecast blocks now slide and fade onto the screen using a unified, staggered entrance animation orchestrated by a new `WeatherBlockRenderer` for a buttery-smooth initial load.
    * **Dependency Upgrades:** Bumped Android Gradle Plugin (9.3.2), Kotlin Symbol Processing (2.3.6), and Jetpack Compose (BOM 2026.08.00). We also promoted the Glance widget library to its stable 1.2.0 release.

## Version 2.0.0 Beta 1
*(Released September 2, 2026)*

Welcome to Pixel Compass 2.0.0 Beta 1. This milestone release represents a fundamental architectural evolution and a visual rebirth for the platform. We have completely rebuilt the UI rendering engine, migrated our core services to a secure cloud infrastructure, and introduced a stunning, modern visual identity.

Under the hood, the application now runs on a highly decoupled, state-driven architecture. This ensures buttery-smooth performance, significantly smarter background updates, and bulletproof security. We've also packed in massive upgrades to the Insight Engine and resolved long-standing bugs to make this the fastest and most expressive version of Pixel Compass ever built.

#### 📱 Phone
* **New: Insight Engine 7.0 Rebuilt:** We tore down the old Insight Engine and rebuilt it entirely from scratch to be infinitely more intelligent and adaptable.
    * **Intelligent Text Variations:** Insights now generate dynamic text variations (short/long titles and subtitles) that perfectly adapt based on the display surface, ensuring flawless readability whether viewed on a small At-a-Glance widget or a full-screen Dynamic Card.
    * **Advanced Deduplication:** Implemented a new category-based budgeting system and a strict `rootCause` identifier to prevent you from ever seeing repetitive or overlapping insights.
    * **Deep Environmental Analysis:** Significantly expanded the generator logic to include granular snow condition tracking, thermal comfort evaluations, and specific localized health alerts (e.g., pavement heat, hydroplaning, frostbite risks).
* **UI & UX Polish: The 2.0.0 Visual Identity:** We've completely redesigned the app icon suite, bringing a unified, highly symmetrical fluid shape with deep blue 3D lighting gradients and a high-contrast ice-blue center.
    * **Fluid Launch Physics:** The splash screen animation has been completely overhauled. We replaced the artificial "jelly" bounce with realistic magnetic physics—the needle now drops smoothly and performs a subtle magnetic settle, creating a premium, snappy launch experience.
    * **Material You Perfection:** Monochrome and notification icons have been perfectly tailored for seamless dynamic theming.
* **UI & UX Polish: Fluid Dynamic Grid & Editor:** Interacting with the Dynamic Card Grid is smoother than ever with new spring-based scale, fade, and expand transitions. The customization editor now features real-time draft previews, allowing you to see changes to card orders and styles before committing them.
* **UI & UX Polish: Customization Studio Expansion:** The settings menu has been modularized into distinct tabs (Interface, Compass, Cards).
    * **Tactile Interactions:** Migrated legacy configuration screens to a new `CarouselSelector` featuring instantaneous tactile haptic feedback, shape-morphing, and smooth container color transitions upon touch.
* **UI & UX Polish: Expressive Loading States:** Completely redesigned the app's loading placeholders.
* **UI & UX Polish: Weather Navigation Destination:** Added a dedicated Weather screen destination in the main UI, featuring bouncy, expressive scaling animations for the navigation icon in the bottom bar and rail. More news on this is coming soon.
* **Core & Performance: State-Driven UI Engine:** A massive architectural refactor representing hundreds of commits. Every dynamic card, forecast chart, and detail panel has been rewritten as a stateless visual component.
    * **Zero Main-Thread Bottlenecks:** Heavy operations like unit conversions, Beaufort scale mapping, and timezone formatting are now handled completely by isolated UI State Mappers. The UI layer now only handles drawing, guaranteeing perfectly smooth rendering and animations.
* **New: Next-Generation Forecast Charts:** The entire chart visualization suite (Wind, Precipitation, Daylight, Moon Phase, UV, Visibility, Cloud Cover, Temperature, Pressure) has been completely rewritten.
    * **Smart Label Collision:** Implemented a new `CollisionManager` with precise edge-clamping to ensure time and data labels never overlap or clip off-screen, dynamically adjusting themselves as you scroll.
    * **Dynamic Scaling:** Charts now feature dynamic Y-axis scaling, unit-specific step sizes, and priority highlighting for critical data points (like the current hour or peak UV index).
* **Core & Performance: Massive Startup Optimizations:** App launch times have been drastically reduced to prevent hang-ups.
    * **Lazy Initialization:** Deferred Firebase App Check initialization, Play Services connections, and AppUpdateManager injection to background scopes, removing artificial UI delays entirely.
* **Core & Performance: Smart Widget Updates:** Replaced legacy interval-based polling with an intelligent, event-driven `WidgetUpdateTrigger`.
    * **Battery Saver:** The forecast sync worker now actively checks if the At-a-Glance widget is physically placed on your launcher before waking up the network. If the widget isn't there, background API requests are halted, drastically reducing battery drain.
* **Security & Stability: Firebase Cloud Infrastructure:** All external API communications (Weather, Elevation, Feedback, Billing) are now securely proxied through Firebase Cloud Functions, fully hiding API keys from the client layer.
    * **Advanced App Integrity:** Fully integrated Google Play Integrity and Firebase App Check. Unofficial, modified, or spoofed versions of the app will now be blocked from accessing premium APIs, triggering a dedicated error UI with a redirect to the official Play Store listing.
    * **Server-Side Purchase Validation:** Purchases are now validated directly against our backend. We've included a robust offline fallback mechanism that respects your historical premium status during server outages or poor connectivity.
* **Fixes & Stability: Critical Bug Resolutions:** Addressed multiple structural bugs to ensure rock-solid stability.
    * **Splash Screen Freeze:** Fixed a severe bug where poor cellular connectivity could cause the app to freeze indefinitely on the splash screen while waiting for the billing service to respond.
    * **Cache Race Conditions:** Resolved data corruption issues by safely splitting the local storage mechanisms for current conditions and extended hourly forecasts.
    * **Orphaned UI Elements:** Fixed a layout bug in the detail panels where section titles would incorrectly render over empty spaces when cached forecast data was stale or invalid.
    * **Feedback Email Fallback:** If cloud functions are blocked by Play Integrity failures, the feedback panel will automatically surface an email fallback button, allowing you to send your drafted text directly to support.
* **Global Localization: Massive Language Expansion:** Added full localized string support for Afrikaans, Bengali, Marathi, Albanian, Tamil, Telugu, Urdu, and Chinese.

#### ⌚ Wear OS
* **UI & UX Polish: The 2.0.0 Visual Identity:** The Wear OS experience inherits the redesigned, unified 2.0.0 app icon and the ultra-smooth, realistic magnetic physics on the splash screen animation.
* **Fixes & Stability: True Black OLED Background:** Corrected a UI regression from a previous build; the dark theme background is now explicitly enforced to pure black (`#000000`) for maximum contrast and OLED battery efficiency.
* **UI & UX Polish: Overhauled Altitude Calibration UI:** The `AltitudeStatusScreen` has been completely redesigned for better wrist interaction.
    * **Fluid Layout:** It now features fluid state transitions, an expandable technical info card, and a streamlined Material 3 `EdgeButton` to consolidate recalibration and dismissal actions without cluttering the screen.
* **UI & UX Polish: Dedicated Policy Screen:** Replaced the legacy policy pop-up dialog with a full-screen `WearPolicyScreen` utilizing `ScreenScaffold` and pinned edge buttons for significantly better readability on circular displays.
* **UI & UX Polish: Customization Studio:** Theme selection icons now feature dynamic shape morphing, smoothly transitioning between circular profiles and rounded rectangles as you interact with them.
* **Fixes & Stability: Granular Calibration Errors:** Replaced generic, unhelpful failure messages with dedicated, highly specific UI states.
    * **Specific Troubleshooting:** You will now see tailored icons and localized messaging for API Rate Limits (Hourglass), App Verification blocks (Lock), and Network failures (CloudOff).
* **Security & Stability: Firebase Cloud Infrastructure (Shared):** Elevation requests are now securely routed through Firebase Cloud Functions and protected by Play Integrity, ensuring reliable backend service and mitigating unauthorized access from unofficial clients.
* **Security & Stability: Anonymous Authentication:** Integrated Firebase Anonymous Authentication directly on the watch, ensuring secure and verified sessions for all backend requests, initialized on a background thread for zero startup impact.
* **UI & UX Polish: Customization Studio:** Theme selection icons now feature dynamic shape morphing, smoothly transitioning between circular profiles and rounded rectangles as you interact with them.
* **Global Localization: Massive Language Expansion (Shared):** Wear OS now fully supports translated experiences in Afrikaans, Bengali, Marathi, Albanian, Tamil, Telugu, Urdu, and Chinese.

## Version 1.22.2
*(Released August 10, 2026)*

This update focuses on deep architectural improvements to the Insight Engine, ensuring notifications and widget updates are more precise and context-aware than ever. For Wear OS, we're introducing highly requested Glance Widgets to replace traditional Tiles on compatible devices, alongside crucial stability fixes for background sensors.

#### 📱 Phone
* **Fixes & Stability: Insight Fatigue & Cooldowns:** We've completely restructured the Insight Engine. Non-critical insights (like comfort or lifestyle suggestions) now utilize a smart 12-hour to 3-day cooldown system. This prevents the widget from endlessly repeating the same suggestions, ensuring you only see fresh, relevant information.
* **Fixes & Stability: Bulletproof Countdowns:** Fixed an annoying bug in the At-a-Glance widget where native timers, alarms, and calendar events would occasionally freeze at zero or display negative countdown values. Countdowns now trigger an exact, targeted UI refresh precisely when they expire.
* **New: Self-Destructing Weather Alerts:** Weather notifications are now significantly smarter. Alerts for upcoming rain, sunrise, or sunset now include a strict expiration timestamp. The app utilizes native system APIs to automatically self-destruct these notifications exactly when the event begins, ensuring you never look at stale alerts.
* **Fixes & Stability: Tilt-Compensated Compass:** Resolved an issue where the compass heading would become unstable or inaccurate when holding the phone upright. The sensor engine now dynamically remaps its coordinate system when the device pitch exceeds 45 degrees, guaranteeing a stable reading regardless of how you hold your phone.
* **Under the Hood: Architecture & Clean up:**
  * Modularized the monolithic `InsightEngine` using the Strategy pattern, splitting logic into domain-specific generators for Safety, Health, Comfort, and Trend analysis.
  * Replaced relative time formats ("in 30 mins") with absolute local times ("at 2:30 PM") in weather alerts to ensure context remains accurate regardless of when you actually read the notification.

#### ⌚ Wear OS
* **New: Native Glance Widgets (Wear OS 7+):** We've introduced modern, Glance-based widgets for both Altitude and Compass tracking.
  * **Automatic Replacement:** If your smartwatch is compatible with Wear OS 7+, these new interactive widgets will seamlessly replace the legacy Tiles. The Android system automatically decides which version to display based on your device capabilities.
  * **Feature Parity:** The new widgets natively support manual rotation inversion, True North adjustments, and real-time calibration status tracking right on your watch face.
* **Fixes & Stability: Background Sensor Freezes:** Addressed a critical issue specific to Wear OS 7 where aggressive background resource management would cause the compass and level sensors to intermittently freeze. The app now explicitly binds the hardware sensor lifecycle directly to the active UI screen, guaranteeing they remain active while you are looking at them.
* **Fixes & Stability: App Duplication Bug:** Fixed a navigational bug where returning to the app would sometimes spawn a duplicate instance. The main activity now enforces a strict `singleTask` launch mode.

## Version 1.22.1
*(Released August 4, 2026)*

This update focuses on refining the app's visual structure, introducing a new comprehensive account management system, and squashing bugs related to the new Material 3 layouts. We also implemented a major cleanup of our deep linking architecture for a more robust navigation experience.

#### 📱 Phone
* **New: Account Management & Subscriptions:** We've built a brand-new account hub. You can now easily check your license status, view your membership history, and quickly compare Free vs. Premium benefits side-by-side.
* **New: Lifetime & Legacy Tiers:** We've updated our licensing structure to better distinguish between legacy supporters and new lifetime members, complete with unique badges and customized support options.
* **UI & UX Polish: The Premium License Card:** The flippable license card has received a massive visual upgrade. We smoothed out the flip animation using custom spring physics, simplified the background rendering for better performance, and added a handy tap-to-copy button for your Order ID.
* **UI & UX Polish: Responsive Layouts & Insets:** We perfected the edge-to-edge drawing on larger screens (like tablets and foldables) to ensure the UI gracefully clears the system navigation bar without awkward cutoffs. We also completely modularized the main Features screen to cleanly adapt between compact and expanded views.
* **UI & UX Polish: Level & At-a-Glance:** Tweaked the Level tool's bubble animation so its shadow no longer awkwardly clips when bouncing off the edges. For the At-a-Glance widget, we enabled native chronometer countdowns for active timers and tightened the logic so calendar events only appear right when you need them.
* **Fixes & Stability: Deep Links & Navigation:** We tore down the old declarative deep link system and rebuilt it using manual intent dispatch. This stops annoying bugs where the app would mistakenly trigger redundant navigation paths or trap you on the wrong screen after opening a notification.
* **Fixes & Stability: Billing Feedback:** Added clear, localized error banners that gracefully explain when the Google Play Store is temporarily unavailable or if there's an issue loading subscription plans.
* **Under the Hood: Architecture & Localization:** Massive code cleanup! We centralized our shape-drawing logic, removed hundreds of lines of unused translation strings to reduce app size, and added full support for Afrikaans and Albanian.

## Version 1.22.0
*(Released July 31, 2026)*

This release transforms the Pixel Compass experience, bringing profound intelligence to your home screen, unprecedented accuracy to your environmental sensors, and hardened app security. We've completely reimagined some of our widgets, updated weather charts, engineered a better manual altitude system that auto-corrects itself as you move, and deeply restructured our core architecture for maximum performance.

#### 📱 Phone
* **New: At-a-Glance Hub & System Insights:** Your widget is now a comprehensive, proactive system hub, seamlessly blending weather data with live system intelligence.
  * **System Carousel & Live Timers:** The widget now intelligently surfaces upcoming calendar events, active alarms (within 1 hour), and live-updating chronometers for timers from all major OEM clock apps (Samsung, OnePlus, Oppo, etc.).
  * **Contextual Intelligence:** Automatically detects and displays connected Bluetooth peripherals and provides experimental real-time battery insights, complete with charging estimates and low-battery warnings.
  * **Feature Discovery:** Added a smart discovery banner to help you explore and configure unused widget capabilities.
* **New: Altitude Auto-Healing Engine:** We’ve made manual altitude calibration radically smarter, eliminating tedious recalibrations through intelligent location anchoring.
  * **Location Anchors:** When you manually calibrate, the app remembers your exact coordinates. If you return to within 50 meters of that anchor later, the engine silently corrects any barometric pressure drift that occurred while you were gone.
  * **Confidence Tracking:** A new health system tracks your calibration age, clearly warning you if your altitude readings drop to medium or low confidence due to shifting weather patterns.
* **New: Astronomy Alerts:** Stay connected to the sky with proactive, context-aware notifications.
  * **Smart Timing:** The app now intelligently notifies you 60 minutes before sunrise or sunset, featuring dynamic iconography that accurately reflects the current moon phase.
* **Security & Subscriptions: Trust & Seamless Updates:** We've hardened the app's foundation and payment flows.
  * **Google Play Integrity:** Integrated the Play Integrity API directly into the app's startup sequence, ensuring your environment is fully verified, secure, and running in a trusted state from the moment you open it.
  * **Seamless Subscriptions:** Added Google Play In-App Messaging to natively and seamlessly handle transactional updates—like subscription status changes or payment issues—directly inside the app without interrupting your flow.
* **UI & UX Polish: Widgets & Configuration:** We rebuilt the widget configuration experience and layout visuals.
  * **Location Widget & Previews:** Redesigned with Material 3 Expressive principles. Typography, hierarchy, and icon sizing dynamically adapt across all grid sizes. Widget loading states now perfectly match your system's dynamic theme colors.
  * **Adaptive Settings & Menus:** The configuration screen features dynamic layouts and unified permission banners. We also completely rebuilt the widget selection menus (like clock faces) with a smooth, horizontally scrolling design that adapts to your screen size, eliminating awkward text wrapping.
  * **Intelligent Contrast:** The widget now actively scans your home screen wallpaper's luminance, intelligently switching text color to guarantee maximum legibility against your specific background.
* **UI & UX Polish: Interactive Charts & Weather Panels:** Every forecast visualization has been completely overhauled for maximum expressiveness and precision.
  * **Time Display Modes:** You now have full control over time representation in the settings. Choose between "Device Local Time" or "Location-based Time" to instantly convert and view all charts in the remote city's native timezone.
  * **Dynamic Detail Panels:** Weather detail panels (like Weekly and Hourly forecasts) no longer load as static blocks. Days and hours now elegantly slide and scale into view with fluid, staggered entrance animations, and feature live internal clocks that tick perfectly on the minute boundary.
  * **Sun & Moon Path:** The Sun Path chart now smoothly transitions into the night, tracking elapsed darkness and providing accurate, live moon phase visualizations under a new shaded dome effect.
  * **Tactile Scrubbing & Sky Visibility:** Drag your finger across the Daylight Forecast chart to scrub through hourly data with satisfying haptic ticks, and explore the new "Sky Visibility" score that analyzes cloud cover, rain probability, and atmospheric clarity.
  * **Dynamic Scaling & UV Tweaks:** UV Index and Cloud Cover charts now feature dynamic Y-axis scaling. Additionally, the UV forecast chart now correctly displays the current time's initial data point by default, rather than prematurely showing the daily maximum.
* **UI & UX Polish: Responsive Layouts:** Deep optimizations for modern hardware displays.
  * **Better Foldable Device Support:** The compass natively adapts to Tabletop mode (splitting UI vertically) and Book mode (expanding side-by-side) for an immersive large-screen experience.
  * **Refined Interfaces:** Expanded scroll padding prevents UI overlap, and the manual calibration UI has been modernized with clear warning colors and pill-shaped status indicators.
* **Core & Performance: Architecture & Hardware Fallback:** Major under-the-hood upgrades for speed and stability.
  * **Deep Link & Navigation Architecture:** Decoupled the main screen into specialized handlers. All deep links, navigation routing, and system actions (like toggling the flashlight) are now managed by a dedicated `MainIntentHandler`, making navigating between the Compass, Level, and Settings faster and more reliable.
  * **TimeManager Engine:** All timezone resolution, date parsing, and localized timestamp formatting have been centralized into a robust new `TimeManager` engine, drastically reducing edge-case errors across all 15+ weather charts.
  * **Barometer Safety:** If your device lacks a physical pressure sensor, the app gracefully falls back to standard atmospheric pressure models and displays a clear "Sensor Unavailable" UI, preventing calculation crashes.
* **Fixes & Stability: System & Interface:** A massive round of bug crushing ensures a bulletproof experience.
  * **Samsung One UI & Touch Routing:** Completely rebuilt how the At-a-Glance widget handles touch interactions via a new explicit proxy system, permanently resolving issues where widget buttons failed to respond on third-party launchers.
  * **Smart Onboarding & Policies:** Refined the initial welcome flow. If you skip the onboarding tutorial, the app now intelligently detects this and ensures you are still properly prompted to review our Legal Policies. Added advanced telemetry to track setup drop-offs.
  * **Widget Reliability:** Fixed text cropping on heavier fonts, resolved a bug where new widgets ignored layout selections, and fixed calendar insights stalling on old events.
  * **Calibration & Logic:** Resolved conflicts when opening the calibration sheet with active manual overrides, and overhauled sunrise/sunset math for pinpoint accuracy.

#### ⌚ Wear OS
* **New: Altitude Auto-Healing Engine:** We’ve made manual altitude calibration on your smartwatch radically smarter, utilizing intelligent location anchoring.
  * **Wrist Auto-Healing:** Your watch actively tracks manual calibration anchors and silently corrects atmospheric pressure drift as you navigate, completely eliminating the need for constant manual recalibrations.
  * **Wrist Drift Warnings:** A new health system tracks your calibration age, clearly warning you on your wrist if your altitude readings drop to medium or low confidence due to weather changes.
* **UI & UX Polish: Contextual Global Onboarding:** The initial tutorial has been entirely rebuilt into a fluid, interactive, gesture-driven experience.
  * **Gesture Tracking:** Master the interface by actually using it. The tutorial actively tracks your horizontal and vertical swipes, advancing automatically and instantly correcting you if you swipe in the wrong direction.
  * **Smart Transitions:** Reaching milestones triggers automated transitions back to the main face, and system permission dialogs are delayed to ensure an uninterrupted learning flow.
* **Core & Performance: Compass Rendering & Sensor Management:** We have entirely rewritten the smartwatch graphics engine and sensor lifecycle for peak efficiency.
  * **Direct GPU Binding:** Compass rotation is now bound directly to the hardware `graphicsLayer`, bypassing layout calculations. This delivers buttery smooth, instant responsiveness to wrist movements without stuttering.
  * **Smart Sensor Lifecycle:** Hardware sensors intelligently spin down the moment the compass or level UI is not actively visible on your screen, drastically saving battery life.
* **Core & Performance: Intelligent Hardware Fallback:** We've engineered a robust safety net for smartwatches that do not have a built-in physical barometer.
  * **Barometer Safety:** If your smartwatch lacks a physical pressure sensor, the app gracefully falls back to standard atmospheric pressure models, completely preventing calculation crashes during elevation checks and ensuring a stable experience.
* **Fixes & Stability: Wear Interface & Logic:** Critical squashed bugs for a reliable wrist experience.
  * **Architecture Parity:** Inherited the phone app's robust policy validation logic and shared onboarding telemetry to ensure a stable, crash-free experience on your wrist.
  * **Onboarding & Navigation:** Fixed bugs where users could prematurely swipe into incomplete tutorial states, and resolved a critical issue where hidden dialogs were generated behind the main screen.
  * **AOD Freezes:** Fixed an issue where the app could freeze when transitioning to the Always-On Display.
  * **Text Clarity:** Completely rewrote the manual calibration text explanations for better clarity and understanding.

## Version 1.22.0 Release Candidate 2
*(Released July 26, 2026)*

As we approach the final stable release of 1.22.0, this second Release Candidate focuses heavily on hardening app security, perfecting the widget configuration layouts, and completely restructuring our main screen architecture for maximum performance.

#### 📱 Phone
* **Security: Google Play Integrity:** We've integrated the Google Play Integrity API directly into the app's startup sequence. This ensures your app and environment are fully verified, secure, and running in a trusted state from the moment you open it.
* **Fixes & Stability: Smart Onboarding & Policies:** We've refined the initial welcome flow. If you skip the onboarding tutorial, the app now intelligently detects this and ensures you are still properly prompted to review and accept our Legal Policies. We also added advanced telemetry to better understand where users drop off during the setup process.
* **UI & UX Polish: Widget Configuration Menus:** We completely rebuilt the selection menus inside the widget configuration screens (like choosing clock faces or insight categories). They now feature a smooth, horizontally scrolling design that dynamically adapts to your screen size, eliminating awkward text wrapping and layout breaking.
* **UI & UX Polish: UV Index Chart:** Tweaked the UV Index forecast chart to correctly display the current time's initial data point by default, rather than prematurely showing the daily maximum before you even start interacting with the chart.
* **Fixes & Stability: Seamless Subscriptions:** Integrated Google Play In-App Messaging to natively and seamlessly handle transactional updates—like subscription status changes or payment issues—directly inside the app without interrupting your flow.
* **Under the Hood: Deep Link & Navigation Architecture:**
  * Massive architectural cleanup: We decoupled the main screen into specialized handlers. All deep links, navigation routing, and system actions (like toggling the flashlight) are now managed by a dedicated `MainIntentHandler`.
  * Centralized all bottom bar and side navigation rail items into a unified system model, making navigating between the Compass, Level, and Settings faster and more reliable.

## Version 1.22.0 Release Candidate 1
*(Released July 24, 2026)*

 As we approach the final stable release, this update brings a massive overhaul to widget reliability, introduces smart Astronomy notifications, and adds deep visual polish to our interactive weather charts.

#### 📱 Phone
* **Fixes & Stability: Bulletproof Widgets (Samsung One UI Fix):** We've completely rebuilt how the At-a-Glance widget handles touch interactions and deep links. By routing actions through a new explicit proxy system, we've resolved a major issue where widget buttons (like toggling the flashlight or skipping to the next insight) would fail to respond on certain third-party launchers, most notably Samsung's One UI.
* **Fixes & Stability: Widget Configuration State:** Resolved an annoying bug where placing a new widget would occasionally ignore your selection during setup and incorrectly force the default "Altitude" fallback layout. Your chosen widget type is now accurately captured and rendered immediately.
* **New: Astronomy Alerts:** The app can now notify you 60 minutes before sunrise or sunset. These smart alerts include dynamic icons based on the current moon phase. You can toggle this new category on or off in **Settings > Notifications**.
* **UI & UX Polish: Advanced Chart Visualizations:**
  * **Sun & Moon Path:** The Sun Path chart has been upgraded to the `SunMoonPathChart`, now featuring accurate, dynamic moon phase visualization during nighttime hours.
  * **Sky Visibility Analysis:** The Daylight Forecast chart now actively visualizes atmospheric "Sky Visibility"—a calculated score combining cloud cover, rain probability, and visibility distance. Tap or scrub the chart to see a detailed explanation panel.
  * **Dynamic Scaling:** The UV Index and Cloud Cover charts now feature dynamic Y-axis scaling. They will automatically adapt their height to ensure data looks great and remains legible, even on low-intensity or 0% cloud cover days.
  * **Haptic Scrolling:** Scrolling through the Hourly Forecast list now provides satisfying, tactile haptic "ticks" as each new hour comes into view.
* **UI & UX Polish: Widget Layouts & Previews:**
  * **Location Widget Redesign:** The Location widget layout has been completely refactored with Material 3 Expressive principles. Typography, hierarchy, and icon sizing now dynamically adapt to look beautiful across compact, wide, and full-screen widget configurations.
  * Completely redesigned the widget preview (Altitude and Location) with modern Material 3 expressive principles, accurate mock data, and better resizing constraints.
  * Widget initial loading states now perfectly match your system's dynamic theme colors.
  * Fluid, responsive layout transitions added to the main compass screen to seamlessly handle switching between compact, expanded, and foldable tabletop modes.

#### ⌚ Wear OS
* **Fixes & Stability: Onboarding Flow:** Stricter navigation constraints have been applied to the initial onboarding experience, fixing bugs where users could prematurely swipe into incomplete states or accidentally skip tutorial steps.
* **Localization Parity:** The global onboarding flow, manual altitude calibration drift warnings, and the new "Invert Direction (180°)" setting have been fully translated into Arabic, German, Spanish, French, Hindi, Japanese, Korean, Russian, and Chinese.

## Version 1.22.0 Beta 7
*(Released July 22, 2026)*

This update focuses heavily on giving you complete control over how time is displayed across the app's weather and forecast charts, alongside a massive visual polish pass that adds expressive animations and interactive elements to detail panels.

#### 📱 Phone
* **New: Time Display Mode Setting:** You can now fully control how time is represented in weather forecasts when searching for remote locations.
  * Head to **Settings > Display & Units** to find the new "Time Display Mode" toggle.
  * Choose between **Device Local Time** (charts align with your current timezone) or **Location-based Time** (charts show the local time of the remote city you are viewing).
  * *Every single forecast chart* across the app—from Cloud Cover and Precipitation to UV Index and Pressure—has been rebuilt to dynamically adapt to this new setting, complete with real-time timezone conversion algorithms under the hood.
* **UI & UX Polish: Sun Path Chart Overhaul:**
  * **Nighttime Tracking:** The chart no longer stops at sunset. It now smoothly transitions into a nighttime state, displaying a moon indicator and tracking the elapsed darkness until the next sunrise.
  * **Responsive Layout:** Replaced the rigid sizing with a dynamic constraint system. Text will no longer clip on smaller screens or when using large system accessibility fonts, and longer labels will elegantly scroll.
  * **Smoother Animations:** Replaced the jerky spring physics with a polished, eased transition (`FastOutSlowInEasing`) for the sun's trajectory when opening the panel.
* **UI & UX Polish: Interactive Forecast Charts:**
  * **Daylight Scrubbing:** The Daylight Forecast chart is now fully interactive. You can drag your finger horizontally to scrub through hourly data, complete with tactile haptic "ticks" and dynamic highlighting of the selected hour. A new color legend has also been added to clarify day/night periods.
  * **Staggered Animations:** Detail panels (like Weekly and Hourly forecasts) no longer load as a static block. Days and hours now gracefully slide and scale into view with a staggered, bouncy entrance animation.
  * **Live Clocks:** Weather detail panels (Temperature, Wind, UV, etc.) now feature a live internal clock that ticks over precisely at the minute boundary, ensuring "Current Time" displays never drift.
* **Fixes & Stability: Altitude Calibration Conflicts:**
  * Fixed a logic bug where opening the calibration sheet while a manual altitude override was active would cause undefined behavior. The sheet now intelligently detects the manual state and provides a dedicated UI to either update your manual reference or clear it to restore automatic API calibration.
* **Under the Hood: Architecture & Clean up:**
  * **TimeManager Engine:** All timezone resolution, date parsing, and localized timestamp formatting have been centralized into a robust `TimeManager` engine, drastically reducing code duplication and edge-case errors across the 15+ weather charts.
  * **Modernization:** Migrated all UI animation delays from legacy milliseconds to Kotlin's type-safe `Duration` API.

## Version 1.22.0 Beta 6
*(Released July 20, 2026)*

 This update brings battery tracking to the At-a-Glance widget on your phone, squashes annoying UI bugs on Wear OS, and completely revamps the Sun Path chart calculations.

#### 📱 Phone
* **New (Experimental): Battery Insights in At-a-Glance:** You can now see real-time battery status directly on your widget. It intelligently displays "Time until full" when charging, alerts you of low battery, and shows when Battery Saver is active.
  * *Note: This is currently an experimental feature. You must manually enable the master "Experimental Features" toggle in the app settings to use it.*
* **New: Feature Discovery:** Added a smart discovery banner and bottom sheet to help you explore and configure unused At-a-Glance widget capabilities (like timers, calendar, and flashlight).
* **Fixes & Polish: Sun Path Chart Overhaul:** We fixed a major bug where sunrise and sunset calculations were displaying incorrectly. The Sun Path chart has been completely redesigned with a new shaded dome visual effect, accurate local date tracking, and a live countdown timer that updates every second.
* **Under the Hood:** Improved the loading animations on the Level screen for a much smoother transition, and migrated internal coroutine delays to Kotlin's modern Duration API.

#### ⌚ Wear OS
* **Fixes & Stability: Hidden Dialogs Bug:** Fixed an issue where certain UI dialogs (Compass Inversion prompt) were being generated *behind* the main screen, making them impossible to interact with. We've entirely replaced this dialog with a dedicated, fully accessible navigation screen.
* **Fixes & Stability: Manual Calibration Text:** The text explaining manual calibration was confusing and has been completely rewritten for better clarity. *Note: These new explanations are currently in English; localized translations for other languages will be added in a following update.*
* **Under the Hood:** Cleaned up and reformatted the core azimuth calculation logic within the sensor orchestrator for better performance and maintainability.

## Version 1.22.0 Beta 5
*(Released July 16, 2026)*

This release delivers significant performance improvements to the Wear OS smartwatch compass, adds better support for foldable devices on mobile, and introduces a sophisticated "Auto-Healing" altitude engine across both platforms.

#### 📱 Phone
* **New: Foldable Device Support:** The compass interface has been completely redesigned to gracefully handle foldable screens.
  * **Tabletop Mode:** When your foldable device is half-opened horizontally (Tabletop mode), the interface now splits vertically, pushing the compass to the top half and the weather cards to the bottom.
  * **Book Mode:** When opened vertically (Book mode), the UI adapts into a side-by-side expanded view for maximum screen utilization.
* **New: Altitude Auto-Healing Engine:** We've made manual altitude calibration much smarter and less tedious.
  * **Location Anchors:** When you manually calibrate your altitude, the app now remembers your exact coordinates as an "Anchor Point."
  * **Auto-Healing:** If you return to within 50 meters of that Anchor Point later in the day, the app silently detects this and automatically updates your barometric pressure baseline to correct any drift that occurred while you were gone.
  * **Confidence Tracking:** A new confidence tracking system monitors how old your calibration is. If the calibration hasn't auto-healed and is older than 6 hours (Medium drift) or 12 hours (High drift), the Altitude Settings screen will display clear warnings explaining that your current reading may be inaccurate due to weather changes.
* **UI & UX Polish: Refined Interfaces:**
  * **Expanded Padding:** We increased the bottom scroll padding in the main layout, ensuring you can comfortably scroll through all cards without the Floating Action Button (FAB) obscuring content.
  * **Calibration UI:** The manual calibration dialogs and altitude status cards have been modernized with Material 3 components, utilizing clear warning colors and pill-shaped status indicators to instantly communicate sensor health.

#### ⌚ Wear OS
* **Core & Performance: Buttery Smooth Compass Rendering:** We have entirely rewritten how the smartwatch draws the compass face to eliminate stuttering.
  * **Direct GPU Binding:** The compass rotation is now bound directly to the hardware `graphicsLayer`, bypassing the Compose animation system entirely. This allows for native, stutter-free rotation that responds instantly to wrist movement.
  * **Optimized Recomposition:** Fixed an issue where rapid sub-degree changes in compass direction were causing unnecessary text remeasurement and 60fps bitmap regeneration. The UI now intelligently skips these expensive layout calculations, saving significant battery life while maintaining visual fluidity.
* **Core & Performance: Shared Altitude Intelligence:**
  * **Wrist Auto-Healing:** The same intelligent Altitude Auto-Healing engine added to the phone is now fully active on your smartwatch. Your watch will track manual calibration anchors and silently correct pressure drift as you navigate.
  * **Wrist Drift Warnings:** The altitude settings screen on the watch will now clearly communicate if your calibration confidence has dropped to "Medium" or "Low" due to barometric drift over time.

## Version 1.22.0 Beta 4
*(Released July 13, 2026)*

This release tackles critical layout and logic bugs affecting the At-a-Glance widget, ensuring cross-manufacturer compatibility for system timers and drastically improving text legibility and notification deep linking.

#### 📱 Phone
* **UI & UX Polish: Intelligent Widget Contrast (AUTO Mode):**
  * **Wallpaper Luminance Detection:** When your widget background is disabled and the font color is set to "AUTO," the app now actively scans your home screen wallpaper's luminance using the `WallpaperManager` (API 27+). It intelligently switches the text between stark black or white to guarantee maximum legibility against your specific background.
* **Fixes & Stability: Universal System Timer Support:**
  * **Cross-OEM Compatibility:** The `TimerNotificationListenerService` has been drastically expanded. It no longer relies solely on the Google DeskClock app; it now actively detects and synchronizes live timers from Samsung, OnePlus, Oppo, Huawei, and Vivo native clock apps.
  * **Pre-existing Timers:** The service will now actively scan existing notifications upon connection, ensuring timers started *before* the widget was placed are immediately picked up and displayed.
* **Fixes & Stability: Glance Widget Layout Glitches:**
  * **Text Cropping Fix:** Resolved a widespread issue where the bottom of letters (like 'y', 'g', 'p') were brutally clipped by the launcher when using heavier fonts or dynamic sizing. We restructured the `RemoteViews` hierarchy, wrapping text nodes in explicit columns with forced structural spacers to ensure the Android layout engine grants the text proper breathing room.
  * **Content Wrapping:** Explicit `wrapContentHeight()` constraints have been applied across the widget to prevent UI compression.
* **Core & Performance: Smarter Notifications & Insights:**
  * **Contextual Deep Linking:** Severe weather alerts generated by the `EnvironmentSyncWorker` (like rain, UV, or temperature drops) now contain specific deep links. Tapping the notification bypasses the home screen and launches you *directly* into the relevant UI card (e.g., jumping straight to the detailed UV index view).
  * **Calendar Stalling Fix:** The `CalendarInsightProvider` now utilizes an active 15-minute ticker loop. This fixes a bug where the widget would stubbornly hold onto an old calendar event because the internal clock wasn't re-evaluating the "now" state unless the database manually changed.

## Version 1.22.0 Beta 3.2
*(Released July 8, 2026)*

 This update focuses heavily on the underlying architecture of the Wear OS app. We've optimized how the app manages hardware sensors to drastically improve battery life, reliability, and Always-On Display (AOD) performance.

#### ⌚ Wear OS
* **Core & Performance: Smart Sensor Lifecycle Management:** We've completely overhauled when and how the app listens to your smartwatch's hardware sensors.
  * **Visibility-Aware Polling:** The app now actively tracks your vertical and horizontal navigation (`currentHorizontalPage` and `currentVerticalPage`). Sensors are instantly spun down when the compass or level UI is not actively visible on your screen, saving crucial battery life.
  * **Resume Reliability:** Introduced a deliberate 300-millisecond stabilization delay when waking the app from the background. This ensures hardware sensors have enough time to initialize properly before rendering, preventing glitched initial readings.
  * **Centralized Delegation:** Sensor state and reference counting have been modernized and moved directly into the `SensorDataManager` for a cleaner, more robust architecture.
* **Fixes & Stability: Always-On Display (AOD) Freezes:** Addressed a critical issue where the app could occasionally freeze when transitioning to the Always-On Display. The engine now properly clears its internal navigation matrices and velocity states the moment it stops listening to hardware events.
* **Fixes & Stability: Barometer Fallbacks & Elevation:**
  * **Pressure Safety:** Continued improvements for watches without physical barometers. The sensor orchestrator now seamlessly falls back to standard atmospheric pressure (`PRESSURE_STANDARD_ATMOSPHERE`) if raw data is missing, preventing calculation crashes.
  * **Sequential Fetching:** Elevation data fetches are now processed sequentially to ensure no altitude calibration requests are dropped or prematurely canceled.
* **Under the Hood: Codebase Modernization:**
  * **Duration API:** Replaced legacy, raw millisecond integers with Kotlin's modern, type-safe `Duration` API across the entire Wear OS module—spanning complication update monitors, calibration screens, and sensor orchestration.
  * **Math Optimization:** Migrated heavy sensor math calculations from legacy Java utilities to highly optimized `kotlin.math` functions.

## Version 1.22.0 Beta 3.1
*(Released July 06, 2026)*

This rapid hotfix focuses entirely on the Wear OS client, bringing crucial stability improvements for smartwatches that lack built-in barometer hardware. We've ensured that altitude recalibration remains smooth and crash-free by intelligently falling back to standard atmospheric data.

#### ⌚ Wear OS
* **Core & Performance: Altitude & Sensor Reliability:**
  * **Barometer Fallback:** Matching the mobile client updates, the `WearLocationAndCalibrationHandler` now includes robust null-safety checks. If your smartwatch lacks a hardware pressure sensor, the app safely falls back to standard atmospheric pressure to prevent crashes during altitude recalibration.

## Version 1.22.0 Beta 3
*(Released July 06, 2026)*

This release completely overhauls the smartwatch onboarding experience with an intuitive gesture-based interface, while simultaneously delivering critical under-the-hood improvements across both platforms to gracefully support devices lacking physical barometer sensors.

#### 📱 Phone
* **Core & Performance: Barometer Hardware Fallback:** We have heavily refactored our sensor architecture to properly support smartphones that do not have a built-in physical pressure sensor (barometer).
  * **Graceful UI Handling:** Instead of attempting to render invalid null values, the `PressureTrendIndicator` will now display a clear, localized "Sensor Unavailable" message (styled in the theme's error color) if your device lacks the required hardware.
  * **Altitude Calibration Safety:** `SensorService`, `AltitudeManager`, and `AltitudeCalibrationHandler` now explicitly handle missing pressure data. The engine will safely return standard atmospheric defaults or explicitly flag the data as unavailable (`NaN`), ensuring your altitude calculations remain stable and crash-free.
  * **Accurate Data State:** The underlying `SensorDataManager` now accurately initializes with a `null` state rather than a spoofed standard atmosphere, allowing the UI to accurately reflect true hardware capabilities.
* **Core & Performance: Codebase Modernization:**
  * **Duration API Integration:** Modernized the `CompassSensorOrchestrator` by replacing raw millisecond integers with Kotlin's robust `Duration` API, ensuring much safer and highly predictable time-based polling and timeouts.

#### ⌚ Wear OS
* **UI & UX Polish: Contextual Global Onboarding:** We have rebuilt the smartwatch tutorial from the ground up, moving away from static button-based dialogs to an interactive, gesture-driven flow.
  * **Gesture Tracking:** The tutorial now actively monitors your navigation (swiping left, right, up, or down). Instead of tapping "Next," you simply perform the requested swipe gesture, and the app automatically advances the tutorial step.
  * **"Wrong Way" Detection:** If you swipe in the wrong direction during the tutorial (e.g., swiping down when instructed to swipe left), the app instantly detects this, halts the transition, and displays a helpful "wrong way" error overlay with an option to skip the tutorial if you prefer.
  * **Automated Transitions:** To keep the flow moving, reaching specific tutorial milestones (like accessing the Quick Settings panel) triggers a short, visual countdown timer. Once the timer completes, the app automatically scrolls you back to the main Compass face to prepare for the next lesson.
  * **Auto-Dismiss Settings:** When the tutorial guides you to the Settings menu, it performs an automated scrolling preview of the available options to show you what's there. If you don't interact with the screen, the tutorial auto-dismisses after 10 seconds.
* **Core & Performance: Onboarding State Architecture:**
  * **State Hoisting:** Onboarding state management has been lifted to the top-level `AppNavigation` and `CompassStackScreen` layers, utilizing `rememberSaveable` to ensure your tutorial progress isn't lost if the watch face turns off or configuration changes occur during setup.
  * **Delayed Policy Dialogue:** Refactored the initialization sequence so that mandatory policy/permission dialogs are delayed by 5 seconds. This ensures you can complete the visual onboarding flow without being immediately interrupted by system-level prompts.

## Version 1.22.0 Beta 2
*(Released July 01, 2026)*

This update focuses on heavily refining the widget configuration experience and enhancing the logic behind the new At-a-Glance system insights introduced in Beta 1. We have entirely rebuilt the settings UI to be more adaptive, dynamic, and visually cohesive.

#### 📱 Phone
* **UI & UX Polish: Adaptive Widget Settings Framework:** The configuration screens for both the Classic and At-a-Glance widgets have been redesigned.
  * **Dynamic Architecture:** Replaced static layouts with a new suite of reusable components (`WidgetConfigSwitchRow`, `WidgetConfigSurface`, etc.). These components utilize intelligent corner-radius animations based on their structural position (first, middle, last), creating a seamless, grouped-block appearance similar to modern Android system settings.
  * **Responsive Max-Height:** The configuration screen now uses dynamic constraints (`BoxWithConstraints`) to calculate the maximum scrollable area. This guarantees that the live widget preview always remains visible on-screen, regardless of how many permission banners or settings are expanded below it.
* **UI & UX Polish: Unified Permissions Banners:** Streamlined how the app asks for critical system permissions.
  * **Priority Banner System:** Introduced a centralized `PermissionsViewModel` and `BannerUiState` that intelligently ranks missing permissions (Location, Battery Optimization, Calendar, Notification Listener, Bluetooth). Only the highest-priority missing permission is shown at a time via a new, smoothly animated `PermissionsBanner`, eliminating UI clutter.
  * **Status Dashboard:** Added a new "Status & Integrations" section to the settings. This dashboard shows the active count of your widgets, tracks your permission health for all system insights (Alarms, Timers, Bluetooth), and includes an animated "Sync Now" button with immediate toast feedback.
* **Core & Performance: Refined System Insights:** Tweaked the At-a-Glance behavior based on Beta 1 feedback.
  * **Alarm Proximity:** The Alarm insight window has been aggressively narrowed. The widget will now only show an upcoming alarm if it is scheduled to ring within the next **1 hour** (down from 24 hours), keeping the widget relevant and reducing screen clutter.
  * **Intelligent Previews:** The live widget preview inside the configuration screen is now fully dynamic. It actively listens to your feature toggles and uses `AnimatedContent` to cross-fade between weather mockups and live system insight previews (like connected Bluetooth devices or timers) as you adjust your preferences.

## Version 1.22.0 Beta 1
*(Released June 28, 2026)*

This release introduces a major expansion to our "At-a-Glance" widget, transforming it from a weather-focused card into a comprehensive system hub. We are bringing native system intelligence—including alarms, calendar events, timers, and Bluetooth peripheral status—directly to your home screen.

#### 📱 Phone
* **New: Expanded "At-a-Glance" System Intelligence:** The widget now integrates seamlessly with your system state to provide context-aware insights.
  * **System Carousel:** Insights are now aggregated and prioritized. The widget can cycle through weather, system-level alerts, active alarms, upcoming calendar events, and running timers.
  * **Interactive Actions:** Key insights are actionable. You can now toggle your flashlight, jump to system Bluetooth settings, or tap calendar/timer alerts to open the corresponding native app instantly.
  * **Deep Linking:** Added deep link support for specific weather cards. Whether it's UV Index, Humidity, or Wind stats, you can now launch directly into the desired card view from external intents or widget actions.
  * **Live Chronometers:** For active alarms and timers, the widget now utilizes `AndroidRemoteViews` to render live-updating chronometers, keeping your countdowns accurate in real-time.
* **New: Bluetooth Peripheral Insight Provider:**
  * **Device Connection Awareness:** Automatically detect and display a temporary system insight when Bluetooth devices (headphones, earbuds, speakers, or peripherals) connect.
  * **Real-time Status:** Insights show the device name and status, including battery levels where available, helping you keep track of your gear status at a glance.
* **Core & Performance: UI Modernization & Stability:**
  * **Responsive Widget Framework:** Completely refactored the layout engine. New layout tuning abstractions (`WideAndShort`, `LargeFormatLayout`) ensure the widget looks perfect across all grid sizes.
  * **Caching & Flicker Reduction:** Implemented robust in-memory state caching during widget updates to eliminate visual flickering and reset-to-default states during recomposition.
  * **Config Screen Adaptability:** The widget configuration screen now uses dynamic `maxHeight` calculations via `BoxWithConstraints`. This ensures the live preview and settings controls remain accessible and proportional, regardless of device screen size or active system banners.

## Version 1.21.1
*(Released June 21, 2026)*

Following the major updates in 1.21.0, this minor patch focuses on refining under-the-hood UI animations and presentation stability. We've smoothed out background transitions and cleaned up top-bar visual behaviors to ensure the app feels as responsive and polished as possible.

#### 📱 Phone
* **UI & UX Polish: Fluid Background Blending:** We've overhauled how the compass screen transitions its background colors.
  * **Alpha & Lerp Blending:** Moving between the base compass view, Edit Mode, and the Status Sheet now utilizes advanced float-alpha animations and linear interpolation (`lerp`) rather than direct color animation. This eliminates jarring color shifts and delivers a buttery-smooth visual transition across all layout variants (`CompassOnly`, `CompassWithCards`, and `FtueLayout`).
* **UI & UX Polish: Top Bar Status Indicator:** Simplified the visual behavior of the top-bar status pill.
  * **Static Color States:** Removed the previous spring-based color animations that could sometimes cause unwanted visual artifacts. The indicator now uses clean, static colors with a subtle 12% opacity background for immediate, clear status feedback without unnecessary animation overhead.
* **Fixes & Stability: Codebase Maintenance:** Cleaned up the presentation layer code.
  * **Transition Scopes:** Removed redundant `sharedTransitionScope` wrappers within the First Time User Experience (`FtueLayout`), flattening the code for better readability and maintainability without altering the core user experience.

## Version 1.21.0
*(Released June 15, 2026)*

This update introduces a massive leap forward in proactive weather intelligence, highly expressive customization capabilities, and advanced wind tracking. We have completely overhauled our smart forecasting engine to cure notification fatigue and redesigned the user interface to give you ultimate control over your personalized compass toolkit.

#### 📱 Phone
* **New: Proactive Weather Intelligence:** Our upgraded Smart Engine now scans up to 5 days ahead, analyzing the true duration of complex environmental events.
  * **Sudden Shift Detection:** Receive immediate, intelligent warnings for rapid temperature drops (≥8°C) and severe wind directional shifts.
  * **Smart Alert Cooldowns:** We've cured notification fatigue. The system now recognizes continuous events (like prolonged rain or multi-day extreme heat) and automatically adjusts alert frequencies to provide single, elegant daily updates rather than repetitive hourly countdowns.
  * **Beyond the Forecast:** The app now proactively understands when a storm will outlast standard forecasting windows, gracefully replacing complex metrics with clear, human-readable summaries.
* **New: Advanced Wind Visualizations:** Complete control over how you interpret incoming wind data.
  * **Dynamic Chart Scaling:** The wind speed and gust charts now feature dynamic, step-based scaling that adapts organically to weather conditions, ensuring high readability even during low-wind scenarios.
  * **Precision Rendering:** Improved gust indicator logic uses pixel-distance calculations to ensure the gust dot remains distinct and visible, preventing overlap with the primary wind speed bars.
  * **Interactive Experience:** Scrubbing through the forecast timeline is more intuitive, with dynamic tooltip positioning that prevents clipping and guide lines that follow your interaction precisely.
  * **Unit Flexibility:** Seamlessly toggle between raw speed (km/h, mph, Knots) and the human-readable Beaufort Scale, with full support for Knots (`kts`) across all summaries and charts.
* **UI & UX Polish: Custom Floating Action Bar (FAB):** Tailor your primary navigation tools to your exact workflow.
  * **Interactive Builder:** Build your perfect toolkit using the new drag-and-drop editor. Add, remove, or reorder quick actions like True North, Keep Screen On, Mechanical Haptics, and Low Power Mode.
  * **Minimalist View:** The responsive action bar intelligently truncates based on screen size, or you can hide it entirely for a gorgeous, distraction-free compass layout.
  * **Tactile Feedback:** Added high-precision haptic feedback to all segmented buttons, providing a premium, mechanical feel when adjusting settings.
* **Global Localization: Expanded i18n Support:** A premium experience, fully accessible worldwide.
  * **Multilingual Precision:** Expanded localization support across all new severe weather insights, continuous precipitation logic, and wind display settings, including corrected pluralization for regional languages.
* **UI & UX Polish: Red North Highlight:** Customize your compass for instant orientation.
  * **Bold North Indicator:** Enable a new setting to highlight the North ('N') indicator in a bold red, utilizing your active theme's error color to make it instantly identifiable at a glance.
  * **Compact Editor Icons:** Replaced text-heavy customization rows with visually pleasing, high-density vector icons for a tighter, cleaner customization layout.

#### ⌚ Wear OS
* **UI & UX Polish: Red North Highlight:** Customize your smartwatch compass for instant orientation.
  * **Bold North Indicator:** Explicitly highlight the North ('N') indicator in bold red, ensuring instant global readability and visual pop against any customized watch face.
* **UI & UX Polish: Refined Customization Menu:** A cleaner, more intuitive smartwatch experience.
  * **Menu Reorganization:** Streamlined the Customization screen to prioritize your active "Theme" at the top, grouping all compass-specific tweaks cleanly under a dedicated header.
  * **Power Management:** Upgraded the low-power mode toggle to a clear, actionable split-switch button, providing immediate, premium visual feedback on your active battery management state.

## Version 1.21.0 RC 2
*(Released June 11, 2026)*

We are actively squashing the final bugs reported during the RC 1 cycle. This build focuses entirely on perfecting the Wind Forecast chart visuals, improving haptic interactions, and ensuring all wind measurement units are globally supported.

#### 📱 Phone
* **UI & UX Polish: Wind Forecast Chart Enhancements:** The wind speed and gust chart has been significantly refined to handle diverse weather conditions gracefully.
  * **Dynamic Y-Axis Scaling:** Removed the hardcoded minimum ceiling on the chart's Y-axis. The grid now utilizes dynamic step-based scaling (steps of 5 for KMH, 3 for MPH/KNOTS), allowing the graph to organically adapt and remain readable even during low-wind conditions.
  * **Gust Indicator Overlap:** Rewrote the gust indicator rendering logic to use pixel-distance calculations rather than strict data values. This guarantees the gust dot is always distinctly visible and never awkwardly overlaps the primary wind speed bar, even when the values are nearly identical.
  * **Interactive Scrubbing Fixes:** Addressed multiple bugs when scrubbing through the forecast timeline. Highlighted bars now correctly follow your finger rather than locking to the "now" position. Additionally, Y-axis guide labels will dynamically shift to the left side of the screen when scrubbing past the midpoint, preventing the tooltip from clipping off-screen.
  * **Default State Restoration:** The vertical guide line and tooltip now default to the current time ("now") when not actively interacting with the chart, complete with an idle pulse animation.
* **Core & Performance: Global Wind Unit Support:** Ensured all parts of the app respect your wind unit preference.
  * **Current Conditions Row:** Replaced legacy imperial toggles with the centralized `windSpeedUnitFlow` and `TextFormatters.formatWindSpeed()`, bringing full support for Knots (`kts`) to the quick-glance weather summaries.
* **UI & UX Polish: Settings & Interaction Polish:** Minor quality-of-life adjustments.
  * **Haptic Segments:** Added explicit haptic feedback (`LocalContext` / `HapticFeedbackUtils`) to all segmented button clicks across the app, vastly improving the tactile feel when tweaking settings.
  * **Wind Display Toggle:** Added the `Speed` vs. `Beaufort` wind display toggle to the general customization settings for easier access.
  * **Pluralization Fixes:** Corrected a pluralization translation error for the "Continuous Rain" insight within Portuguese locales (pt, pt-BR, pt-PT).

## Version 1.21.0 Release Candidate 1
*(Released June 8, 2026)*

As we lock down the feature set for our final stable release, this technical update focuses on finalizing global localization, refining Glance widget rendering pipelines, and seamlessly integrating our newest wind display controls directly into the Dynamic Cards settings architecture.

#### 📱 Phone
* **Global Localization: Expanded i18n Support:** Massive expansion of localized string resources to support the newest Beta features across 20+ locales.
  * **Action & UI Strings:** Added complete translations for the new configurable FAB actions (True North, Low Power, Haptics, Keep Screen On, etc.) and editor tab labels.
  * **Weather Insights:** Fully localized the advanced severe weather alerts, covering temperature drops, wind shifts, and continuous/prolonged precipitation (rain, snow, and hail), including proper pluralization handling.
* **UI & UX Polish: Dynamic Cards Wind Controls:** Integrated wind unit controls directly into the customization settings.
  * **Segmented Toggles:** Deployed a new segmented button in the `DynamicCards` settings to dynamically switch the wind display mode between raw `Speed` and the `Beaufort` scale, actively backed by the `windCardDisplayModeFlow`.
* **Core & Performance: Glance Widget Architecture:** Executed a structural refactor of the home screen widget layout engine to fix data formatting.
  * **Centralized Formatting:** Stripped redundant string concatenation from `getInfoForContentType`. Wind speeds no longer append unit strings locally, relying entirely on the centralized formatting engine to prevent duplicate unit text.
* **Fixes & Stability: Codebase Maintenance:** Cleaned up the presentation layer code and settings hierarchy.
  * **Settings Cleanup:** Removed the redundant regional formats explanatory `InfoText` from `DisplayAndUnitsContent` for a tighter, cleaner layout.
  * **Animation Housekeeping:** Purged unused `Spring` animation imports from the onboarding screens and standardized internal KDoc parameter formatting.

#### ⌚ Wear OS
* **Global Localization: Red North Indicator:** Finalized translation support for smartwatch customization.
  * **Compass Settings:** Added localized labels and descriptions (`settings_item_red_north_letter`) across all supported languages, ensuring global users can fully utilize the new red compass highlight feature.

## Version 1.21.0 Beta 3
*(Released June 03, 2026)*

This update tackles two major areas: curing "notification fatigue" during severe weather and providing highly requested customizations for how you view wind data. We've deeply refactored our forecasting intelligence to understand the difference between a passing shower and a multi-day storm, ensuring you only get the alerts you actually need.

#### 📱 Phone
* **Core & Performance: Intelligent Horizon Forecasting:** The weather engine is no longer "myopic."
  * **5-Day Analysis:** The `PrecipitationAnalyzer` now scans up to 120 hours (5 days) ahead to understand the true duration of weather events, while intelligently restricting rain accumulation metrics (mm/inches) to the next 24 hours so your charts remain readable.
  * **Beyond Forecast Detection:** Introduced the `isBeyondForecast` logic. The app now understands when a storm will outlast the API's forecasting window, replacing confusing countdowns with a clear, human-readable message: *"Rain/Snow expected for the next few days."*
* **Core & Performance: Smart Cooldowns & Alert Logic:** Curing notification fatigue for long-running events.
  * **24-Hour Cooldowns:** The `WeatherAlertEvaluator` now recognizes continuous events (like Extreme Heat or Prolonged Rain). The re-alert cooldown has been extended from 12h to 24h. If a storm lasts for three days, you will only receive a single, elegant daily update rather than being spammed with hourly countdowns.
  * **Prolonged Event Detection:** The system now generates specific static alerts (`PROLONGED_RAIN`, `PROLONGED_SNOW`) when consecutive precipitation exceeds 36 hours.
* **New: Advanced Wind Data Customization:** Complete control over how you visualize wind conditions.
  * **Wind Speed Units:** You can now fully customize how wind speed is displayed across the app and widgets. Choose between km/h, mph, or the newly added Knots (`kts`).
  * **Beaufort Scale Mode:** Introduced a new `WindCardDisplayMode` setting. You can now toggle the Wind Card to display raw speed or localized, human-readable Beaufort Scale classifications (e.g., "Gentle Breeze", "Strong Gale") via the new `WindFormatters` engine.
  * **Chart & Tooltip Polish:** Enhanced the `WindForecastChart` to dynamically cap scales based on your chosen unit, and upgraded tooltips to use beautifully colored annotated strings to distinctly separate speed, separators, and gusts.
* **UI & UX Polish: Insight Cards & Humanized Copy:** Enhanced how weather data is presented to you.
  * **Card Evolutions:** The `PrecipitationInsightCard` dynamically transforms when a prolonged event is detected, utilizing deep storm/snow themes while retaining full interactivity.
  * **Unified Card Editor:** Completely refactored the compass card editing interface into a unified `DynamicCardEditorPanel`. The editor flow is now cleanly divided into dedicated "Style" and "Customization" tabs, making it significantly more intuitive to tweak global layouts or configure individual card behaviors.

## Version 1.21.0 Beta 2
*(Released June 01, 2026)*

Building directly upon Beta 1, this release significantly upgrades the application's weather intelligence and smart alert systems, empowering you to stay ahead of sudden environmental changes. We have also refined the Wear OS customization flow and introduced powerful new developer tools to help test these systems.

#### 📱 Phone
* **New: Advanced Severe Weather Analyzer:** The weather alert engine has been significantly upgraded to detect and warn you about rapid short-term environmental changes.
  * **Wind & Temperature Shifts:** The app now actively monitors the next 4 hours for severe weather events. You will receive immediate alerts for dangerous temperature drops (≥8°C) and sudden, severe wind shifts (≥90° change coupled with wind speeds ≥20km/h).
  * **Continuous Rain Intel:** The engine now intelligently differentiates between passing showers and prolonged storms. If high-probability precipitation is expected to last longer than 4 continuous hours, you will receive a specific "Continuous Rain" alert, complete with localized duration estimates.
  * **Dynamic Cooldowns:** To prevent notification fatigue during long-running weather events, the app now applies dynamic alert cooldowns (e.g., 3 hours for transient alerts, 12 hours for continuous conditions like extreme heat or continuous rain).
* **New: Compass Styling & "Red North":** You can now customize your smartwatch compass even further.
  * **Red North Highlight:** Added a new setting to explicitly highlight the North ('N') indicator in a bold red (using your active theme's error color), making it instantly identifiable at a glance.
* **UI & UX Polish:** Continued polish the ui.
  * **Compact Icon Segments:** Replaced text-heavy Segmented Rows in the compass editor (Arrow style, Indicators, Cardinal Points) with a new `CompactIconSegmentedRow`, utilizing clean vector icons (`AllOut`, `FilterCenterFocus`, `SwapVert`) for a much denser and visually pleasing customization experience.
* **Core & Performance: Developer & Debug Options:** Introduced a new, robust internal testing suite.
  * **Debug Dashboard:** A new "Debug Options" menu is now available (in DEBUG builds only). It provides tools to force-generate real weather alerts from cached data, inspect raw GPS coordinates, perform hard calibration resets, and clear alert cooldowns.
  * **Enhanced Diagnostics:** Injected extensive `Timber` logging across the `SevereWeatherAnalyzer` and `WeatherAlertEvaluator` to trace probability values, fallback paths, and cooldown decisions, dramatically improving developer observability.
  * **SDK Target:** Following the Wear module in Beta 1, the `shared` and `uicommon` modules have now also had their `compileSdk` bumped to version 37 to ensure full ecosystem alignment with the latest Android build tools.

#### ⌚ Wear OS
* **New: Compass Styling & "Red North":** You can now customize your smartwatch compass even further.
  * **Red North Highlight:** Added a new setting to explicitly highlight the North ('N') indicator in a bold red (using your active theme's error color), making it instantly identifiable at a glance.
  * **Customization Reorganization:** Reordered the Wear OS Customization screen to prioritize "Theme" at the very top, and grouped all compass-specific tweaks (like Compass Style and the new Red North setting) under a dedicated "Compass" header.
* **UI & UX Polish: Power Management Toggle:** Upgraded the Power Management setting on the smartwatch from a standard button to a clear, actionable `SplitSwitchButton`, providing immediate visual feedback on your low-power mode status.
* **Core & Performance: Future-Proofing:**
  * **SDK Target:** Following the Wear module in Beta 1, the `shared` and `uicommon` modules have now also had their `compileSdk` bumped to version 37 to ensure full ecosystem alignment with the latest Android build tools.

## Version 1.21.0 Beta 1
*(Released May 31, 2026)*

Welcome to Pixel Compass 1.21.0 Beta 1! Following the release of 1.20.1, we are immediately kicking off our next beta cycle. This fist beta update focuses entirely on customizing your compass experience, allowing you to tailor the floating action bar to your exact workflow, alongside some crucial codebase modernizations.

#### 📱 Phone
* **New: Fully Custom Floating Action Bar (FAB):** The compass screen now features a completely configurable and responsive action bar, moving away from the static 3-button design.
  * **Interactive Editor:** Added a new `FabToolbarEditor` in the customization settings. You can now drag-and-drop to reorder, add, or remove tools (like True North, Calibration, Theme Toggle, Keep Screen On, Mechanical Haptics, and Low Power Mode) to build your perfect toolkit.
  * **Responsive Design:** Engineered a new `ResponsiveActionContainer` that intelligently calculates available screen width. If you add more tools than can fit, the bar automatically truncates and animates to an expanded/collapsed state, ensuring a perfect layout regardless of your screen size.
  * **State Synchronization:** The active FAB configuration is instantly persisted via a new string array `FAB_ACTIONS` DataStore preference, ensuring your custom layout is saved across sessions.
  * **Visibility Toggle:** You can now hide the FAB entirely for a minimalist, distraction-free compass view. The compass layouts (`CompassOnlyLayout`, `CompassWithCardsLayout`, `FtueLayout`) have been refactored to dynamically adjust their bottom padding, eliminating awkward blank spaces when the FAB is hidden.
* **Core & Performance: UI Component Upgrades:** Significant under-the-hood modernization to keep pace with the latest Android UI frameworks.
  * **Bottom Sheets API:** Migrated all bottom sheets (e.g., `AltitudeCalibrationSheet`, `FeedbackSheet`, `FlashWarningSheet`) from the older modal state implementation to the newer Material 3 `rememberBottomSheetState()` API.
  * **Theme Interoperability:** Refactored `PixelCompassTopBar` to use `TopAppBarDefaults.topAppBarColors` and set icon/title content colors to `Color.Unspecified`. This allows the top bar to naturally inherit its colors from your chosen active theme.
  * **RTL Mirroring:** Updated the support contact icon in the altitude calibration menu to use the `AutoMirrored` variant for correct rendering in right-to-left languages.

#### ⌚ Wear OS
* **Core & Performance: Future-Proofing:** * **SDK Target:** Bumped the Wear OS module `compileSdk` to version 37 to align with the latest platform tools and prepare for upcoming Wear OS features.

## Version 1.20.1
*(Released May 30, 2026)*

This minor patch addresses several stability issues and visual polish details identified after the 1.20.0 release. We've enhanced the layout of the level bubbles, improved background service handling on Wear OS, and fixed a crash related to the Open Source Licenses menu.

#### 📱 Phone
* **Fixes & Stability: Open Source Licenses Menu:** Resolved an issue where opening the "Open Source Licenses" menu would crash the app.
  * **Library Migration:** Migrated the internal Intent from the deprecated OSS Licenses activity to the modern v2 implementation (`com.google.android.gms.oss.licenses.v2.OssLicensesMenuActivity`), ensuring compatibility with the latest Android Gradle Plugin (AGP).
* **UI & UX Polish: Bubble Shadow Rendering:** Fixed an issue where the drop shadow of the level indicator bubble was being clipped.
  * **Layout Refactor:** Introduced a `shadowAllowance` padding parameter to the outer container in both `FlatLevel` and `LinearLevel` modes.
  * **Z-Index Correction:** Moved the visual elements, unclipped elevation modifiers, and gesture detectors into an inner `Box`, allowing the hardware-accelerated shadow to render properly outside the physical bounds of the bubble.
* **Fixes & Stability: Widget Configuration Safety:** Added defensive error handling to prevent crashes during home screen widget setup.
  * **Invalid ID Checks:** The configuration activity now aggressively checks `AppWidgetManager` for valid `appWidgetId` and `glanceId` instances, failing gracefully and closing the activity if the launcher provides invalid data.
* **Core & Performance: Audio Thread Safety:** Upgraded the internal audio track cache in `SoundFeedbackManager`.
  * **Concurrency:** Swapped the standard `mutableMapOf` for a thread-safe `ConcurrentHashMap`, eliminating potential race conditions when the "Flip-to-Align" feature rapidly requests stereo feedback across different audio threads.

#### ⌚ Wear OS
* **Fixes & Stability: Complication Service Management:** Refined how background complications start and stop to improve stability across different Wear OS versions.
  * **Service Initialization:** Replaced `startForegroundService` with standard `startService` calls and removed brittle exception handling (like `ForegroundServiceStartNotAllowedException`), relying instead on graceful degradation and warning logs.
* **Core & Performance: Diagnostic Logging:** Expanded internal `Timber` logs across `AltitudeComplicationService` and `WearComplicationUpdateService` to better trace sensor lifecycle events and complication activation flows for future debugging.

## Version 1.20.0
*(Released May 18, 2026)*

Welcome to Pixel Compass 1.20.0! This major release completely reinvents the Level Tool across all your devices, introducing a high-performance physics engine, stunning fluid visuals, and deeply intelligent features like "Flip-to-Align" that allow you to measure with unprecedented precision.

Under the hood, we have synthesized months of beta testing to deliver an incredibly stable experience. We've optimized our sensor pipelines for massive battery savings on your smartwatch, deployed native liquid shaders for buttery-smooth 60fps animations on your phone, and introduced hardware-accelerated 3D onboarding to guide you through our smartest tools.

#### 📱 Phone
* **New: Flip-to-Align (Sensory Alignment):** Achieve perfect zero-vision leveling without ever looking at your screen.
  * **Dynamic Feedback Orchestrator:** The app now translates your physical tilt deviation into distinct sensory zones using low-latency stereo sound, precision haptics, and smart flashlight pulses to guide your movement.
  * **Integrated Volume Controls:** Seamlessly adjust system media volume or mute the audio feedback entirely via a new contextual floating slider directly within the Level screen.
* **New: Advanced Level Controls:** Master your environment with powerful, proactive measurement tools.
  * **Custom Zero (Tare):** Instantly calibrate the level to any custom surface to establish a new relative 0° baseline.
  * **Hold Measurement:** Freeze the current pitch and roll values on-screen with a single tap, allowing you to easily read angles in tight spaces.
  * **Immersive Full-Screen Mode:** Hide the app topbar and navbar UI for a massive, distraction-free measurement canvas that smartly adapts to device camera cutouts and dynamically locks orientation.
* **Core & Performance: Precision Gravity Engine & Physics:** A complete architectural rewrite for absolute stability and realism.
  * **Direct Sensor Access & Filtering:** Bypassing standard compass pipelines, the app now hooks directly into the hardware gravity sensor with a sophisticated low-pass filter, completely eliminating hand-shake jitter.
  * **Native Liquid Shaders:** Rebuilt the fluid dynamics using native Android 13+ AGSL shaders, delivering incredibly realistic slosh, stretch, and wave physics with virtually zero CPU overhead.
* **UI & UX Polish: Volumetric Engine & Expressive HUD:** A premium, intelligent, and highly responsive interface.
  * **3D Smart Tutorials:** Learn our newest features through hardware-accelerated, interactive 3D device mockups complete with frosted glass, realistic lighting, and dynamic camera lenses.
  * **Advanced Metrics:** The linear level now actively warns you of Z-axis depth inaccuracies, while the flat level features elegant curved metrics, a morphing reticle, and a high-visibility precision grid.
  * **Contextual Onboarding:** Long-press any major control button (Hold, Haptics, Calibrate) to instantly summon localized, on-demand tutorials.
* **Fixes & Stability: Global Localization & Settings:** Massive quality-of-life improvements across the entire app.
  * **Language Polish:** Executed a comprehensive rewrite of Traditional Chinese translations for a natural, native tone across all metrics and weather data.
  * **Settings Overhaul:** Redesigned the settings architecture with beautiful transparent scrims, an animated premium upgrade button, and accessible haptic toggles.

#### ⌚ Wear OS
* **New: Linear Level Engine:** The smartwatch leveling experience has been completely reimagined for vertical orientations.
  * **Fluid Dynamics:** Enjoy a mathematically simulated liquid indicator that features adaptive wave rendering and smooth spring-based slosh physics right on your wrist.
  * **Animated Transitions:** The UI seamlessly and intelligently crossfades between the traditional flat bubble and the new linear track based purely on your wrist's pitch and roll.
* **New: Advanced Level Controls:** Master your environment with powerful, proactive measurement tools tailored for touch.
  * **Hold & Calibrate Gestures:** Single-tap the central reticle to instantly freeze your current angle, or double-tap to calibrate a new zero offset without reaching for a button.
  * **Quick Action Menu:** Tap anywhere on the level screen to summon a rapid adjustment overlay, granting instant access to manual calibration resets, haptics, and keep-screen-awake toggles.
* **Core & Performance: Smart Sensor Orchestration:** Massive battery optimizations designed for all-day reliability.
  * **Centralized Lifecycle Engine:** A new reference-counted architecture strictly manages the hardware sensors, drastically reducing background battery drain by shutting down raw data streams the moment you swipe away.
* **UI & UX Polish:** Customize your digital watch face with new graphics.
  * **New compass shapes:** Reintroduced the highly requested "Sunny" and "Cookie" compass styles from phone to wear, rebuilt from the ground up using scalable vector graphics that perfectly map to circular displays.
* **New: Interactive Overlays & Onboarding (Shared):** A premium, intelligent interface built for quick comprehension.
  * **Multi-Step Tutorials:** Master the new gestural controls via a discrete, slide-animated onboarding engine that protects against accidental underlying touches.
  * **OLED Optimization:** Boosted contrast and linear track background opacities for significantly better outdoor readability on smartwatch displays.

## Version 1.20.0 Release Candidate 2
*(Released May 16, 2026)*

 As we approach the final stable release, this highly technical update focuses on deep structural refactoring of our 3D volumetric engine, fine-tuning animation state machines, and modernizing our codebase with idiomatic Kotlin practices.

#### 📱 Phone
* **Core & Performance: Volumetric Pipeline Architecture:** Completely modularized the 3D device rendering engine to improve separation of concerns and reusability.
  * **Component Extraction:** Dismantled the monolithic device composable into strictly scoped components (`VolumetricFrontFace`, `VolumetricChassis`, `VolumetricBackFace`, and `VolumetricCamera`).
  * **Projection Math:** Upgraded layered slice processing to utilize rigorous density-aware projection math and perspective scaling based on camera distance.
* **UI & UX Polish: 3D Device Enhancements:** Added high-fidelity hardware details to the volumetric mockups.
  * **Selfie Camera:** Introduced a new `SelfieCamera` composable on the `FrontFace` layout, engineered with precise radial gradients and specular highlights to simulate depth and glass materials.
  * **Explicit Orientation:** Replaced generic boolean propagation with explicit vertical/horizontal orientation flags when drawing the `FlashAndTemperatureSensor` to guarantee precise coordinate mapping.
* **UI & UX Polish: Animation State Tuning:** Streamlined tutorial animations and button transitions for a more fluid 60fps experience.
  * **Icon Swapping:** Consolidated separate calibration visibility blocks into a unified `AnimatedContent` surface. We now leverage combined fade and scale transitions (`togetherWith`) and `animateColorAsState` to seamlessly morph the button from a settings icon to a center focus success state.
  * **Phase Optimization:** Removed the redundant `TAP_UI` flip sequence phase. Its delay has been intelligently merged into the focus step (yielding a smooth 1900ms transition), and the `fabScale` logic was simplified to prevent unnecessary recompositions.
* **Core & Performance: Codebase Modernization:** Executed systemic cleanup across the presentation layer.
  * **Kotlin Stdlib Migration:** Purged legacy Java Math operations in favor of `kotlin.math.PI` and `kotlin.math.abs` for adaptive wave and sine computations. String formatting was also updated to idiomatic Kotlin standard (`"%.1f".format(...)`).
  * **Package Reorganization:** Relocated sprawling tutorial files into tightly encapsulated `showcase`, `sheets`, and `components` packages to enforce strict architectural boundaries.

## Version 1.20.0 Release Candidate 1
*(Released May 15, 2026)*

As we approach our final stable release, this update aggressively polishes the internal rendering pipelines and finalizes our global translation matrices. We have heavily refactored the volumetric UI logic to support flawless horizontal orientations, overhauled the physics-based animations of the bubble level, and stripped away legacy composables for a cleaner, highly optimized render layer.

Under the hood, both platforms benefit from meticulous state synchronization fixes and refined layout calculations, ensuring that our sensor data is mapped to the screen with absolute, jitter-free precision.

#### 📱 Phone
* **UI & UX Polish: Volumetric FrontFace Engine:** Engineered full horizontal and linear mode support within the 3D device mockup.
  * **Dynamic Blending:** Replaced basic `AnimatedVisibility` blocks with explicit `animateFloatAsState` alphas (`linearAlpha`, `flatAlpha`) for seamless crossfading between linear and flat visual states.
  * **Canvas Waveform:** Implemented a continuous, hardware-accelerated wave background driven by an `infiniteTransition` phase shift, complete with formatted angle labels and orientation-aware bubble reticles.
  * **Layout Mathematics:** Introduced a `splitFraction` multiplier (0.5 for horizontal, 0.4 for vertical) and routed `animatedOffsetX` and `animatedOffsetY` to dynamically restructure the display based on active orientation.
* **Core & Performance: Bubble Animation Refactor:** Standardized the physics and layout transitions for the leveling bubble.
  * **State Migration:** Stripped out duplicated `Box` blocks and hardcoded values, migrating bubble size, corner radius, offsets, and icon scales to unified `animateDpAsState` targets.
  * **Showcase Rendering Fix:** Resolved a bug in `AnimatedCalibrationShowcase` where `bubbleOffsetX` was erroneously zeroed out by mapping directly to `bubbleOffsetY.dp`.
  * **Data Integrity:** Modified the core angle display to read directly from raw sensor measurement variables, rather than the animated UI state, ensuring that the presented number is completely accurate regardless of ongoing transition animations.
* **UI & UX Polish: Render Layer Cleanup:** Optimized the 2D flat level rendering phase.
  * **Precision Grid Deprecation:** Completely removed the legacy `PrecisionGrid` composable and its associated Canvas drawing calls (concentric circles and grid lines) from `FlatLevelContent` to reduce GPU draw overhead and simplify the aesthetic.
* **Global Localization: Contextual Tutorials:** Expanded global string resource availability.
  * **Feature Coverage:** Injected fully localized text elements (titles, descriptions, button labels) for the new "Lock Orientation", "Haptic Feedback", and "Keep Screen Awake" long-press tutorial sheets across all `res/values-*` directories.

#### ⌚ Wear OS
* **UI & UX Polish: Physics-Based Icon Rotation:** Synchronized the central level icon with the underlying fluid dynamics simulation.
  * **Spring Interpolation:** Injected an `IconRotationAnimation` state utilizing `animateFloatAsState` backed by a custom spring spec (`dampingRatio = 0.5`, `stiffness = 50f`) targeting the `baseLiquidRotation`.
  * **Render Transform:** Applied the computed animation directly to the icon modifier via `graphicsLayer { rotationZ }`, ensuring the graphic smoothly follows the liquid slosh movements without triggering layout passes.
* **Global Localization: Interface Expansion:** Finalized smartwatch translations ahead of stable release.
  * **Extensive Key Additions:** Added comprehensive i18n support for action overlays (calibrate, reset, haptics, screen states), status badges (locked, offsets), and the multi-step `LevelOnboardingOverlay`.

## Version 1.20.0 Beta 6.1
*(Released May 13, 2026)*

This minor technical patch refines the sensor initialization sequence introduced in Beta 6 and addresses a bug regarding sensory feedback behavior when the level is locked.

#### 📱 Phone
* **Core & Performance: Sensor Initialization Refactor:** Streamlined the data readiness checks to process initial gravity readings more efficiently.
  * **Boolean Tracking:** Replaced the integer-based `sensorEventCount` with a direct `isFirstReadingProcessed` boolean flag, removing unnecessary counting logic.
  * **Initialization & Smoothing:** The engine now explicitly initializes `gravityValues` precisely on the first reading, resetting the flag upon `startSensors`, and seamlessly transitions into applying low-pass smoothing on all subsequent updates.
* **Fixes & Stability: Suspended Sensory Feedback:** Resolved an issue where haptic and audio feedback would continue to trigger even when the level angle was manually frozen.
  * **Hold State Synchronization:** Wired `LevelScreen` to notify `LevelViewModel` of hold state transitions via `setHoldState(isHolding)` inside a `LaunchedEffect`.
  * **Feedback Suspension:** `updateFeedbackState()` now actively evaluates `isHoldStateActive`, immediately returning early and halting all tactile and sonic feedback while the device orientation is locked, restoring it seamlessly upon release.

## Version 1.20.0 Beta 6
*(Released May 12, 2026)*

This technical release focuses heavily on underlying architecture, sensor stabilization, and rendering polish. For the mobile client, we completely refactored the UI state management into cohesive data classes and introduced a robust sensor stabilization phase to eliminate initial UI jitter. We also significantly upgraded the volumetric device engine with high-fidelity frosted glass and gradient shaders. On Wear OS, we implemented a sophisticated, reference-counted sensor lifecycle manager to drastically reduce battery consumption when swiping through the pager.

#### 📱 Phone
* **New: Contextual Long-Press Tutorials:** Integrated localized, on-demand onboarding directly into the main UI controls.
  * **Gesture Hooks:** Wired `combinedClickable` to support long-press actions on all primary buttons (Hold, Haptics, Keep-Screen-On, Flip, and Calibrate) without interrupting their standard single-tap behaviors.
  * **Targeted Bottom Sheets:** Long-pressing now dynamically summons specific `TutorialBottomSheet` variants (e.g., `HoldTutorialSheet`, `HapticsTutorialSheet`) to provide immediate contextual help.
* **Core & Performance: Sensor Initialization & Loading UI:** Eliminated data jumpiness when first opening the level screen.
  * **Data Readiness Flow:** Introduced a `sensorEventCount` and `isInitialDataReady` `StateFlow` that intentionally waits for the first 5 sensor events before rendering the UI.
  * **Filter Bypassing:** The engine now intercepts the very first sensor event to establish a baseline gravity value, completely bypassing the low-pass filter to prevent the level bubble from "jumping" into position.
  * **Animated Handoff:** Wrapped the rendering sequence in an `AnimatedContent` block, showing a centered loading indicator that elegantly crossfades into the live `LevelScreenContent` once the data has stabilized.
* **Core & Performance: UI State Architecture:** Executed a massive cleanup of the Compose hierarchy.
  * **State Consolidation:** Refactored a sprawling parameter list into tightly scoped data classes (`LevelScreenState`, `LevelOverlayState`, `LevelLayoutState`) and structured action interfaces (`LevelOverlayActions`).
  * **Component Decoupling:** Extracted `LevelScreenContent` into its own file, completely separating the visual configurations and layout rules from the root `LevelScreen` logic.
* **UI & UX Polish: Volumetric Engine High-Fidelity Pass:** Overhauled the 3D device visuals for a more premium, realistic aesthetic.
  * **Frosted Glass & Gradients:** Replaced flat radial backgrounds with a dual-layer frosted glass composition on the `BackFace`, utilizing precise gradient stops (`metallicStart`) for dynamic specular highlights.
  * **Hardware Detailing:** Updated the camera visor to a muted metallic gray theme, tightened structural spacing, and engineered new `TertiaryLens` and `FlashAndTemperatureSensor` composables for a highly accurate hardware representation.

#### ⌚ Wear OS
* **Core & Performance: Centralized Sensor Lifecycle:** Replaced fragmented, per-screen sensor observers with a unified, battery-saving orchestration layer.
  * **Reference-Counted Management:** Engineered a DI-injected, singleton `WearSensorLifecycleManager` that safely starts and stops sensor listening based on active client counts using thread-safe `AtomicInteger` operations.
  * **Pager-Aware Orchestration:** Tied the centralized sensor lifecycle directly to the `HorizontalPager` state. The view model now automatically tears down raw data streams whenever the user swipes away from sensor-dependent screens, maximizing battery efficiency.

## Version 1.20.0 Beta 5.5
*(Released May 11, 2026)*

 This is technical release heavily focused on stabilizing the smartwatch architecture and rendering pipelines. We have completely decoupled our sensor orchestration from the UI layer to minimize battery drain and introduced highly optimized, scalable SVG-based compass shapes

#### ⌚ Wear OS
* **Core & Performance: Sensor Orchestrator & Architecture:** Executed a massive architectural refactor of the Wear OS data layer to improve battery life and data stability.
  * **Unified Sensor Fusion:** Introduced `WearCompassSensorOrchestrator` to fuse raw streams (location, altitude, rotation) into a single `CompassData` state. The orchestrator handles `GeomagneticField` declination, applies true north corrections, and throttles sampling to an efficient 250ms.
  * **Smart Lifecycle Management:** Wired hardware sensor listeners to `LifecycleEventObserver`. Sensors now strictly invoke `startSensors()` on `ON_RESUME` and `stopSensors()` on `ON_PAUSE`, drastically reducing background battery consumption.
  * **Decoupled UI Events:** Implemented `WearCompassUiInteractionHandler` backed by a `SharedFlow` to manage transient UI events (like Toasts) safely outside the main state loop.
  * **ViewModel Consolidation:** Renamed the legacy `WearCompassViewModel` to `WearMainViewModel`, dropping monolithic logic in favor of delegating to the new orchestrator and interaction handler classes.
* **UI & UX Polish: Premium Compass Shapes:** Reintroduced the "Sunny" and "Cookie" compass styles with hardware-accelerated vector rendering.
  * **Dynamic SVG Parsing:** Engineered `SunnyCompassShape` and `CookieCompassShape`. These custom Shapes parse embedded SVG reference paths via `PathParser`, cache the base vector, and dynamically scale it to the available bounds using an Android `Matrix`.
  * **Carousel Optimization:** Refined the `CompassStyleSelectionScreen` list behavior. Disabled auto-centering, increased horizontal paddings (68.dp), and tweaked off-center item scaling and alpha to make the focused compass style drastically more prominent.
  * **Hardware Clipping:** Applied a dynamic `CircleShape` root clip to the `LevelScreen` by querying `LocalConfiguration.isScreenRound`, ensuring UI elements never bleed into the smartwatch bezels.
* **Fixes & Stability: Dynamic Level Engine:** Corrected fluid simulation logic when transitioning between physical device orientations.
  * **Vertical vs. Flat Matrix:** Fixed a bug where switching between flat and vertical orientations caused incorrect liquid rotation. The level engine now calculates absolute raw angles to preserve the correct liquid rotation sign, while actively computing `primaryDeviation` for accurate level evaluation in vertical mode.

## Version 1.20.0 Beta 5
*(Released May 10, 2026)*

This release heavily iterates on the Wear OS experience, introducing a fully animated Linear Level, gesture-based calibration, and a highly interactive multi-step onboarding engine. For the mobile client, we focused on UI scalability, rendering optimizations for the volumetric engine, and extensive global localization to prepare for the stable release.

#### 📱 Phone
* **Global Localization: Level & Torch i18n:** Expanded translation support for the Level and Flashlight features.
  * **Coverage Expansion:** Added localized string resources for calibration, hold/resume actions, lock states, flip-to-align, and proactive flashlight warnings across 28+ locales.
* **UI & UX Polish: Responsive Level Controls:** Enhanced the `LevelControlPanel` to dynamically adapt to varying screen dimensions.
  * **Space-Aware Layout:** Wrapped the panel in `BoxWithConstraints` to compute available space, automatically hiding lower-priority controls (like dynamic feedback and keep-screen-on) for graceful degradation on compact displays.
* **Core & Performance: Volumetric Rendering Optimization:** Refactored the 3D device mockup to improve rendering performance and code maintainability.
  * **Theme Centralization:** Introduced a `DeviceThemeColors` data class to pipe centralized color and brush data down through `FrontFace`, `ChassisLayer`, and `CameraBumpLayer`.
  * **Geometry Simplification:** Removed computationally heavy inner-slice details like `SpeakerGrilleHole` and `UsbCHole` from the chassis, and stripped the translated bottom overlay from `AnimatedCalibrationShowcase` for a cleaner, more performant tutorial UI.

#### ⌚ Wear OS
* **New: Linear Level Engine:** Engineered a new `LinearLevelContent` composable that mathematically simulates a liquid level indicator for vertical orientations.
  * **Dynamic Wave Rendering:** Implemented a custom `WaveShape` that builds an adaptive sine-based path with phase/amplitude mapping and algorithmic caching.
  * **Animated Transitions:** Hooked up an `AnimatedContent` block to smoothly fade (400ms spec) between the traditional flat bubble mode and the new linear mode, dynamically driven by device pitch and roll data.
  * **Fluid Dynamics:** Applied a dedicated spring animation to the secondary `sloshAngle` for highly realistic, smoothed fluid motion.
* **New: Gestures & Calibration:** Built a robust state machine for holding (freezing) and calibrating the level directly from the watch face.
  * **Pointer Input:** Wired `detectTapGestures` directly into the UI: single-tap to freeze/hold the current angle, and double-tap to define a new 0° calibration offset.
  * **Animated Status Indicators:** Added a centralized status cluster that seamlessly transitions between Check, Lock, and CenterFocusStrong icons using `AnimatedContent` to visually reflect current hold/offset states.
* **UI & UX Polish: Overlays & Onboarding:** Rebuilt the Wear OS interaction layers to prevent accidental underlying touches and improve feature discoverability.
  * **Multi-Step Tutorial:** Replaced the legacy scrollable onboarding list with `LevelOnboardingOverlay`, featuring discrete steps, slide/fade transitions, and strict `pointerInput` tap consumption.
  * **Action Menu:** Added a `LevelActionOverlay` accessible via screen tap. It injects active `WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON` management, haptics toggles, and manual calibration resets directly into the Wear view.
  * **Contrast Adjustments:** Boosted the linear track background opacities (up to 0.7f) for significantly better OLED readability.
* **Core & Performance: Package Architecture:** Executed a structural refactor of the Wear OS presentation layer.
  * **Reorganization:** Migrated components into dedicated `.graphics`, `.overlay`, and `.tutorial` packages to cleanly separate visual components from state management.

## Version 1.20.0 Beta 4
*(Released May 07, 2026)*

This update focuses heavily on technical refactoring and the introduction of a 3D tutorial engine to onboard users to our smartest features. We have entirely rebuilt the gesture handling and rendering pipelines to ensure an incredibly responsive and expressive UI.

Under the hood, this release migrates local UI states to robust, persistent flows within our preference repository and cleans up our composable hierarchy, unifying animations and laying the groundwork for a stable 1.20.0 release.

#### 📱 Phone
* **New: Volumetric 3D Device Engine:** Implemented a new, reusable hardware-accelerated volumetric 3D device mockup (`VolumetricDevice.kt`) to power our smart onboarding experiences.
  * **Layered Rendering:** Computes per-layer projection and depth sorting from `rotationX/rotationY`, display density, and camera distance to accurately render the chassis, camera bumps, speaker grilles, and USB-C ports.
  * **Expressive UI:** Features animated colors, dynamic scaling FABs, and precise lens flash glow effects for realistic, immediate visual feedback.
* **New: Smart Onboarding & Tutorials:** Complete architectural rewrite of the tutorial flow, centralizing logic into a reusable `TutorialBottomSheet` component.
  * **Flip-to-Align Sequencing:** Introduced `AnimatedPhoneShowcase` driven by a new `FlipSequence` state machine, precisely animating focus, tap, turn, and placement phases.
  * **Surface Calibration:** Added `AnimatedCalibrationShowcase` with inverted Z-rotation targets for clearer physical mapping during the `FOCUS` phase.
  * **Proactive Warnings:** Implemented a persistent Flashlight Warning bottom sheet prior to enabling camera flash, ensuring user safety regarding photosensitivity.
* **Core & Performance: Gesture & Volume Management:** Replaced rigid volume handling with a fluid, custom `pointerInput`-based gesture recognition system.
  * **Orientation-Aware Swipes:** Introduced `Modifier.volumeSwipeGesture` to detect swipes and trigger slide-in/slide-out transitions that adapt dynamically to portrait or landscape orientations.
  * **System Synchronization:** Mapped `rememberSystemVolume` directly to Android's `AudioManager` via a `BroadcastReceiver`, coupled with a 5-second auto-hide lifecycle for the overlay.
* **UI & UX Polish: Premium Shapes & Graphics:** Extensive refactoring of the level screen's render layer to offload work to the GPU.
  * **PowerfulBlurBackground:** Deployed a new Jetpack Compose Canvas implementation utilizing a 160f `RenderEffect` for a soft, glowing radial gradient background.
  * **Custom Fluid Shapes:** Engineered `MorphShape` and `WaveShape` for high-performance liquid-like clipping paths, utilizing adaptive sampling steps and algorithmic path caching.
  * **Unified Transitions:** Replaced custom detail screen spring specs with standardized `springSpecIntOffset` and uniform fade durations for a cohesive navigation experience.
  * **Keep Screen On:** Exposed a new `isKeepScreenOn` toggle directly within the level UI control panel, represented by a Lightbulb icon.
* **Fixes & Stability: Layouts & Refactoring:** Restructured package architecture (`overlay`, `controls`, `graphics`) for improved scalability.
  * **Render-Layer Transforms:** Migrated layout offsets to explicit pixel translations via `graphicsLayer` to keep visual transforms strictly on the render thread.
  * **Insets & RTL:** Corrected `LevelOverlayManager` inner padding calculations for full-screen landscape modes and applied `Icons.AutoMirrored.Rounded.VolumeUp` for proper RTL mirroring.
* **Core & Performance: Smart Onboarding Preferences (Shared):** Synchronized the user persistence layer to maintain a unified onboarding state across the ecosystem.
  * **StateFlow Migration:** Introduced `UserPreferencesRepository` data flows for `has_seen_flip_tutorial`, `has_seen_calibrate_tutorial`, and `has_accepted_flash_warning`, ensuring users are not prompted redundantly across synced devices.

## Version 1.20.0 Beta 3
*(Released May 2, 2026)*

This third beta introduces our most ambitious accessibility feature yet: "Flip-to-Align." We've completely engineered a new sensory feedback orchestrator that allows you to level objects perfectly without ever looking at the screen, using dynamic sound, haptics, and flashlight cues.

#### 📱 Phone

* **New: Flip-to-Align (Sensory Alignment):**
  * **Zero-Vision Leveling:** You can now flip the phone face-down (or hold it out of view) and still achieve perfect alignment. The app utilizes a brand-new `LevelFeedbackOrchestrator` that continuously translates your tilt deviation into distinct sensory feedback zones (Far, Approaching, Close, and Aligned).
  * **Dynamic Sound Synthesizer:** Engineered a custom `SoundFeedbackManager` that generates low-latency stereo PCM audio tones in real-time. As you get closer to 0.0°, the beeps speed up, culminating in a satisfying stereo chord when perfectly level. The audio dynamically pans left or right to guide your movement.
  * **Flashlight Assist:** Added a smart flashlight toggle. When enabled during Flip-to-Align, the camera's LED flash will pulse in sync with the audio. We utilize the minimum brightness strength (on supported devices) to prevent blinding reflections.
  * **Volume Integration:** Added a new floating `VolumeSlider` directly to the Level screen. You can instantly adjust the system media volume or mute the audio feedback entirely without leaving the app or fumbling with hardware buttons. The slider can be oriented horizontally or vertically depending on device rotation.
* **Core & Architecture:**
  * **Fluid Physics Polish:** Drastically smoothed out the liquid animation engine. The bubble and liquid wave offsets are now decoupled and driven by independent spring physics. The bubble dynamically squashes and stretches based on your tilt velocity, creating a vastly more realistic fluid feel. We also increased the phase multipliers to make the liquid waves feel more organic and pronounced.
  * **Orientation & Full-Screen Polish:** The full-screen toggle now intelligently animates the Top Bar out of the way and correctly handles camera cutouts in portrait mode, rounding the container corners so the liquid shader never clips into the notch. The app also strictly locks the screen orientation only when you are actively "holding" a measurement.
  * **Update Prompt Cooldown:** The in-app update manager now persists a strict cooldown. If you dismiss a prompt to update the app, it will silently wait before asking again, preventing repetitive interruptions.
  * **Lifecycle & State Enhancements:** The sensor update loop has been tightened. The app now strictly checks the `Lifecycle.State.RESUMED` status and correctly unregisters the background observers to prevent memory leaks and unnecessary battery drain when navigating away from the Level screen.
* **UX & UI Polish:**
  * **Expressive Toolbar Swaps:** The floating `LevelControlPanel` now dynamically swaps its buttons based on your current tool mode. The calibration and flip-assist buttons physically trade places and animate their icons/colors to clearly indicate which action is active.
  * **Modular Level Architecture:** The massive Level screen has been refactored into smaller, modular components (`LevelScreenContent`, `LevelGraphics`, `LevelOverlayManager`). This separation cleans up the code and ensures that heavy UI overlays (like the volume slider and flashlight toggle) render perfectly without stuttering the liquid physics.

## Version 1.20.0 Beta 2
*(Released May 1, 2026)*

This second beta polishes the incredible new Level Tool features introduced in Beta 1. We've replaced our custom liquid rendering engine with native Android 13+ shaders for buttery-smooth performance, completely redesigned the floating controls, and implemented proper full-screen support for heavy measurements.

#### 📱 Phone

* **New: Immersive Full-Screen Mode:**
  * **Distraction-Free Measurement:** You can now toggle the Level Tool into a pure, immersive full-screen mode directly from the top bar. This removes all navigation tabs and system bars, giving you a massive, clean canvas when trying to level large objects like picture frames or TVs.
  * **Smart Cutout Handling:** The UI now intelligently detects camera "hole-punch" cutouts and subtly rounds its corners and pads the content, ensuring the liquid background never bleeds awkwardly under your front-facing camera.
* **Core & Architecture:**
  * **Native AGSL Liquid Shaders:** We ripped out the old, CPU-heavy "blur and ripple" math used to simulate the liquid in the Flat Level. The app now leverages native Android 13+ `RuntimeShader` (AGSL) to render the liquid background. This provides a stunning, high-performance fluid effect that uses almost zero CPU.
  * **Lifecycle Intelligence:** The sensor update loop is now strictly tied to the `Lifecycle.State.RESUMED` event. If you background the app while measuring, the gravity sensor shuts down instantly, preventing unnecessary battery drain.
  * **Orientation Management:** The app now strictly separates screen-on logic from orientation locking. When you use the "Hold Measurement" feature, the screen orientation is locked to prevent UI shifts while holding the frozen values, instantly reverting to free rotation when released.
* **UX & UI Polish: Advanced Level HUD:**
  * **Precision Grid:** The Flat Level now features a gorgeous, scalable `PrecisionGrid` overlaid on the liquid background, making it much easier to eyeball fractional degree offsets.
  * **Curved Arc Metrics:** The pitch, roll, and slope metrics are no longer crammed into a static box. They now elegantly wrap and draw along the dynamic outer arcs of the bubble, rotating smoothly as you tilt the device.
  * **Expressive Floating Controls:** We overhauled the Level floating action buttons (FABs). They now utilize a centralized `LevelControlPanel` powered by Material 3 Expressive UI. The buttons automatically rearrange themselves based on portrait or landscape orientation, and morph their icons/colors dynamically when you lock a measurement or trigger a calibration.
  * **Level State Colors:** Expanded the internal `LevelColors` palette. The control panel and calibration icons now smoothly transition through dedicated semantic colors (Secondary/Tertiary) based on whether you are actively calibrating or holding a measurement.
  * **Animated Top Bar:** The main Top App Bar now utilizes a fluid spring animation to smoothly transition its background color from transparent to surface color when navigating between full-screen and standard modes.
  * **Settings Scrim:** Rebuilt the internal architecture of the Settings detail screens. They now use a sophisticated `StatusBarScrim` overlaid on a constrained `Box`, ensuring long scrolling content fades beautifully under the top bar without clipping.
  * **Haptic Toggles:** You can now entirely disable the Level Tool's haptic feedback "ticks" via a new toggle in the Customization Settings.
* **Localization:**
  * **Traditional Chinese (zh-rTW):** Executed a massive polish pass on the Traditional Chinese translations. Weather metrics, sun paths, moon phases, and error messages have been rewritten for a much more natural, native-sounding tone, replacing several lingering Japanese placeholders.

## Version 1.20.0 Beta 1
*(Released April 29, 2026)*

Welcome to the first beta of Pixel Compass 1.20.0! This release focuses on a complete overhaul of the Level Tool, introducing incredibly fluid physics, high-precision rendering, and a smarter underlying sensor architecture.

#### 📱 Phone

* **Core & Architecture: Precision Gravity Engine:**
  * **Direct Sensor Access:** The Level Tool has been completely detached from the general compass sensor pipeline. It now directly hooks into the Android hardware's dedicated Gravity Sensor (`TYPE_GRAVITY`). This bypassing significantly reduces latency and provides much smoother, highly responsive pitch and roll data.
  * **Low-Pass Filtering:** The raw gravity data now passes through a mathematical low-pass filter (alpha = 0.8). This removes the tiny jitters caused by your hand shaking, making the level bubble incredibly stable and accurate to read.
* **New Feature: Level Calibration & Freeze:**
  * **Custom Zero (Tare):** You can now calibrate the level to a custom surface. Placing your phone on a slightly tilted table and hitting "Calibrate zero" will set that exact tilt as the new perfect `0°` (relative zero). This offset is saved to your preferences.
  * **Hold Measurement:** Need to check an angle but can't see the screen? Tapping "Hold measurement" will instantly freeze the current pitch and roll values on the screen so you can read them comfortably.
* **UX & UI Polish: Fluid Dynamics (Flat Level):**
  * **Slosh & Stretch Physics:** The 2D bubble on the Flat Level screen no longer just slides around. It now dynamically squashes, stretches, and rotates based on the speed and angle of your movement, perfectly simulating a fluid trapped under glass.
  * **Liquid Wave Effects:** The background of the Flat Level now features multiple layered, rotating wave shapes that "slosh" organically as you tilt the device. A heavy background blur effect creates a stunning sense of depth.
* **UX & UI Polish: High-Precision Linear Level:**
  * **Z-Axis Depth:** The Linear Level (the tube style used for vertical/horizontal edges) now reads a "secondary angle." If you are trying to measure the edge of a painting, but the top of your phone is tilted away from the wall, the bubble will dynamically fade out and shrink, warning you that the measurement is inaccurate due to Z-axis tilt.
  * **Morphing Reticle:** The simple center marker has been replaced with a dynamic reticle. It heavily scales up, changes color, and thickens its borders the closer you get to a perfect `0.0°`, providing excellent visual feedback.
  * **Responsive Angles:** The numerical angle display now intelligently formats negative numbers (e.g., `- 0.5°`) and ensures the bubble never overflows on split-screen or smaller devices.
* **UI Polish: Settings Overhaul:**
  * **Scrim Overlay:** The deep settings screens now utilize a transparent `StatusBarScrim` overlaid on top of a scrolling `Box`. This allows the content to scroll smoothly under the top bar without clipping.
  * **Animated FAB:** The floating upgrade/settings button now smoothly morphs between a diamond and a pill shape depending on your Pixel Compass+ subscription status, dropping the legacy animation code.

## Version 1.19.1
*(Released April 27, 2026)*

This is a targeted patch release focused on strengthening background service stability, resolving edge-case crashes, and refining UI responsiveness for accessibility.

#### 📱 Phone

* **Core & Stability:**
  * **Foreground Service Reliability:** Hardened the background Sensor Service against strict Android limitations. The app now strictly verifies location permissions *before* attempting to start the background service, preventing `ForegroundServiceStartNotAllowedException` crashes on newer Android versions.
  * **Update Prompt Cooldown:** If you decline an in-app update prompt, the app will now respect a strict 48-hour cooldown period before asking again, eliminating repetitive popups.
* **UX & UI Polish:**
  * **Responsive Loading Skeletons:** Fixed an issue where "skeleton" loading placeholders in the UI wouldn't scale correctly for users with large accessibility font sizes. The layouts now dynamically adapt to your device's exact font scaling.
* **Data Processing:**
  * **Sensor Data Hardening:** Added strict safety checks to the text formatting engine. The app is now fully protected against invalid or corrupted hardware sensor readings (NaN values) for azimuth, latitude, longitude, and altitude, preventing unexpected UI crashes.

#### ⌚ Wear OS

* **Core & Stability:**
  * **Tile Crash Fix:** Re-engineered the dependency injection pipeline (`Hilt EntryPoint`) for Wear OS Tiles. This resolves an issue where Tiles could crash the app during early lifecycle stages if dependencies weren't fully initialized.
  * **Complication Battery Optimization:** Fixed a sensor leak within the watch face complications. The app now strictly manages the sensor lifecycle, ensuring the magnetometer is completely shut down when complication updates are paused, preserving watch battery life.
  * **Safe Background Execution:** Similar to the phone app, Wear OS background services now safely catch and handle system-level foreground restrictions without causing the app to crash.
* **Data Processing:**
  * **Sensor Data Hardening:** Added strict safety checks to the text formatting engine. The app is now fully protected against invalid or corrupted hardware sensor readings (NaN values) for azimuth, latitude, longitude, and altitude, preventing unexpected UI crashes.


## Version 1.19.0
*(Released April 20, 2026)*

Welcome to the 1.19.0 update! This release introduces intelligent background weather alerts, a global weather fallback engine, and deep architectural optimizations that drastically reduce battery consumption.

**🚨 CRITICAL COMPATIBILITY NOTICE:**
Starting with version 1.19.0, **Pixel Compass strictly requires a physical hardware compass sensor (magnetometer)** to function. We have updated our system requirements on Google Play to enforce this rule, preventing users from installing an app that will not work on their device.
* **If you are a Plus user** and your device is no longer compatible, please contact us at **suport@fertwbr.com** with your Google Play Order ID for a manual refund.
* **If you are currently using v1.18.3** on a device without a compass, you can continue to use it indefinitely. However, you will not receive future updates. Please check the Help section on our website for more details.


#### 📱 Phone

* **New: Smart Weather Alerts:**
  * **Proactive Warnings:** The app now features a powerful `SevereWeatherAnalyzer`. It constantly evaluates your environment in the background and dispatches high-priority, rich notifications if it detects dangerous imminent conditions (Extreme UV, Dense Fog, High Wind Gusts, or Severe Thunderstorms).
  * **Granular Control:** Pixel Compass+ users can precisely toggle which categories of alerts they want to receive (Severe Weather, Health Risks, or Precipitation) directly from the new "Notifications & Alerts" settings.
  * **Smart Cooldowns:** To prevent notification spam during storms, the engine enforces a strict 3-hour cooldown *per alert category*.
* **New: Global Weather Redundancy (OpenWeatherMap Fallback):**
  * **Uninterrupted Forecasts:** If you live or travel to a country where our primary Google Weather services are geofenced or restricted, the app will intelligently detect the blockage and silently switch to the **OpenWeatherMap One Call API v3.0**. Your widgets and dynamic cards will never go blank.
  * **Dynamic Attribution:** The UI automatically updates its footers to display the active provider ("Powered by OpenWeather") with location-aware web links.
* **Core: Advanced Calibration Engine:**
  * **Interference Detection:** The calibration engine actively monitors raw magnetic field strength (µT) alongside device movement. If it detects a magnetic field stronger than 85µT, an animated banner warns you of "Magnetic Interference" and guides you away from metal objects.
  * **Help Integration:** Added themed "Help" links directly to the calibration dialog that open online troubleshooting guides if your calibration times out.
* **Core & Performance: Smart Interactive Engine:**
  * **Massive Battery Savings:** The core Sensor Service now continuously monitors your screen's interactive state. When your phone is locked or asleep, it drops into an "idle throttle" mode, pausing heavy widget and compass calculations.
  * **Resilient Sync Worker:** The new `EnvironmentSyncWorker` gracefully handles strict Android 14 background limits. If background GPS is blocked, it seamlessly falls back to your last-known location instead of crashing.
  * **Smart Caching:** A new `LastProcessedState` engine hashes your weather data. If nothing changes between background refreshes, it skips UI reprocessing entirely, saving CPU cycles.
* **UX & UI Polish:**
  * **Settings Polish:** Settings are neatly categorized, Plus-only features dim intelligently for free users, and a new Master Notification switch reflects your OS-level permissions.
* **Fixes & Stability:**
  * **Global Localization:**
    * **Context-Aware GPS:** GPS coordinates (DMS/DDM) across the app now use fully localized cardinal directions (N/S/E/W) based on your system language.
  * **Service Lifecycle Fix:** Resolved a critical bug where sending a "stop" command to background sensor services incorrectly triggered a foreground start command.
  * **UI Rendering Fix:** Replaced pixel-based offset calculations (`Dp`) with exact integer offsets (`IntOffset`) for much crisper rendering of animated elements and scrolling lists. Fixed misaligned labels on the Wind Forecast chart.
  * **Optimized Insight Parsing:** Complex "Glance Insight" analytics are now parsed securely outside of the main UI rendering flow, making widget initialization noticeably faster.
  * **Premium Messaging:** Refined the wording within the onboarding flow and widget configuration screens to better explain how background updates utilize the Pixel Compass+ subscription.
  * **Widget Previews:** Overhauled the widget configuration screen. The preview layouts are now much cleaner, utilizing proper string resources for mock data (like "120° SE") instead of hardcoded placeholders, giving you a better idea of how the final widget will look.
  * **Chart Rendering Fix:** Corrected a visual bug in the Wind Forecast chart where the bottom labels were slightly misaligned with the active scrub line.

#### ⌚ Wear OS

* **Core & Architecture (Shared):**
  * **Hardware Enforcement:** The Wear OS app now also strictly requires a physical magnetometer.
* **Core: Smart Interactive Engine & Weather Redundancy (Shared):**
  * **Zero-Drain Complications:** Watch face Complications (Compass and Altitude) now utilize the `SystemStateMonitor`. They strictly pause all sensor polling the instant your watch goes into Ambient mode or the screen turns off.
  * **Advanced Calibration:** The watch app actively detects magnetic interference, providing dynamic instructions and scrolling (marquee) warning chips right on your wrist.
  * **Dynamic Instructions:** The calibration screen on the watch no longer displays a single, generic instruction. It now intelligently swaps its guidance text based on your current sensor accuracy and interference levels.
* **UX & UI Polish:**
  * **Info Screen Upgrades:** The values on the watch's Info screen now use compact "chip" styling. Long text (like the interference warnings) will now smoothly scroll (marquee) so you can read the full message on a small screen.
  * **Complication Customization:** You can now toggle a "Hide Units" switch to remove the degree symbol (°) from the Compass complication for a minimalist look.
  * **Animated Toggles:** Settings buttons now feature fluid, squishy animations (`AnimatedCircleIconButton`) with satisfying haptic feedback.
  * **True North Indicator:** The "True North" indicator on the compass dial now uses a muted color to blend in better with the watch face, and uses custom, state-aware icons instead of generic Material symbols.

## Version 1.19.0 RC3
*(Released April 18, 2026)*

This third Release Candidate addresses a critical platform compatibility issue with Wear OS and brings further localization polish to our GPS formatting engine.

#### 📱 Phone

* **Localization & Polish:**
  * **Localized GPS Coordinates:** GPS coordinate formatters (DMS and DDM) have been completely refactored to be context-aware. The cardinal direction indicators (N, S, E, W) in the Location Card and Compass Display now perfectly translate to your device's active language, rather than defaulting to English.
  * **UI Refinements:** Renamed internal settings screens (`UserPlanScreen` to `UserExperienceScreen`, and `AdPlanScreen` to `FeaturesScreen`) to better reflect their purpose and improve navigation clarity.

#### ⌚ Wear OS

* **Core & Architecture (Shared):**
  * **SDK 36 Downgrade:** We temporarily reverted the `compileSdk` and `targetSdk` from API 37 back to API 36 across the Wear OS, Shared, and UI Common modules. *Reasoning:* Google has not yet made SDK 37 fully available and stable for Wear OS devices. This downgrade guarantees that the watch app remains perfectly compatible and installable on all current smartwatches without unexpected platform crashes.
* **Localization (Shared):**
  * **Wrist-Based GPS Formatting:** Just like the phone app, the GPS coordinates displayed along the compass arcs on your watch face now correctly utilize localized cardinal direction strings.

## Version 1.19.0 RC2
*(Released April 17, 2026)*

**🚨 CRITICAL COMPATIBILITY NOTICE:**
Starting with version 1.19.0, **Pixel Compass strictly requires a physical hardware compass sensor (magnetometer)** to function. We have updated our system requirements on Google Play to enforce this rule, preventing users from installing an app that will not work on their device.
* **If you are a Plus user** and your device is no longer compatible, please contact us at **suport@fertwbr.com** with your Google Play Order ID for a manual refund.
* **If you are currently using v1.18.3** on a device without a compass, you can continue to use it indefinitely. However, you will not receive future updates. Please check the Help section on our website for more details.


#### 📱 Phone

* **Core & Architecture:**
  * **Hardware Enforcement:** Added strict `<uses-feature android.hardware.sensor.compass>` flags to the Android Manifest for both Phone and Wear OS. This ensures the app is only distributed to devices physically capable of running it.
  * **Build System Upgrade:** Completely overhauled the project's build pipeline. Upgraded to Android Gradle Plugin (AGP) 9.1.1, Gradle 9.3.1, and finalized the transition of all modules (including Baseline Profiles and Shared UI) to compile and target Android SDK 37.
* **UI & UX Polish:**
  * **Master Notification Switch:** Added a new master toggle at the top of the "Notifications & Alerts" settings. This switch directly reflects your Android system-level notification permissions. If notifications are blocked by the OS, a clear warning is displayed with a shortcut to fix it.
  * **Dynamic Weather Attribution:** The weather attribution footer (e.g., "Powered by Google Weather" or "Powered by OpenWeather") now features smooth, animated crossfades. If OpenWeather is active, the link now intelligently points to the specific city's forecast page rather than the generic homepage.
  * **Category Dialog Polish:** The Category Selection Dialog (used for Insights and Notifications) now features fixed-height rows and a smooth scrolling marquee for long descriptions, preventing awkward text wrapping on smaller screens.
* **Global Localization:**
  * **Weather & Notification Strings:** Finalized translations for the new OpenWeatherMap attribution footers and the granular Notification Category settings across all 24 supported languages.
  * **Google Weather API Fix:** Corrected an issue where the app was sending legacy unit strings (e.g., "C", "km/h") instead of the strict constants required by Google's API (e.g., "CELSIUS", "KILOMETERS_PER_HOUR"), ensuring weather requests don't fail unexpectedly.

#### ⌚ Wear OS

* **Core & Architecture (Shared):**
  * **Hardware Enforcement:** The Wear OS app now also strictly requires a physical magnetometer.
  * **Build System Upgrade:** Upgraded to target Android SDK 37 alongside the phone app.

## Version 1.19.0 RC1
*(Released April 16, 2026)*

This Release Candidate locks in all features for the 1.19.0 update. We've finalized the new Notification Categories engine, significantly expanded our global translations, and updated to Android SDK 37.

#### 📱 Phone

* **New: Notification Categories Control:**
  * **Granular Control:** You can now precisely control which types of Smart Weather Alerts you receive. We've added a new "Notifications & Alerts" section to the main Settings, allowing Pixel Compass+ users to toggle alerts for Severe Weather, Health Risks (Extreme UV/Heat), or Precipitation changes independently.
  * **Smart Cooldowns:** The Smart Weather Alert engine now tracks cooldowns per category rather than globally. This means an extreme heat warning won't accidentally suppress an incoming thunderstorm warning.
* **Core & Architecture:**
  * **Android SDK 37:** Upgraded the entire project to compile and target Android SDK 37, ensuring full compatibility and performance on the latest devices.
  * **Environment Sync Polish:** The background engine now caches its worker schedule to prevent redundant `WorkManager` API calls, slightly reducing battery overhead.
  * **OpenWeatherMap Safety:** Added strict null-safety checks to the OpenWeatherMap fallback mappers, preventing crashes if the API returns partial data during severe storms.
* **UI & UX Polish:**
  * **Clearer "Plus" Features:** Settings that require a Pixel Compass+ subscription now appear visually dimmed when you don't have an active subscription. Tapping them will smoothly open the upgrade flow.
  * **Power Mode Toggle:** The Power Mode switch in the Settings menu is now fully functional and instantly updates your power preferences.
  * **Weather Provider Footers:** The detailed weather panels now dynamically display the active weather provider (Google or OpenWeather) at the very bottom, ensuring complete transparency if the app falls back to the secondary API.
* **Global Localization:**
  * **100% Translation Coverage:** This RC finalized all remaining translations. Hundreds of new strings—covering the new Smart Calibration interference warnings, Complication "Hide Units" toggles, and OpenWeatherMap fallback disclaimers—are now fully translated across all 24 supported languages.
  
#### ⌚ Wear OS

* **Core & Architecture (Shared):**
  * **Android SDK 37:** The watch app has also been upgraded to target Android SDK 37.
* **Global Localization:**
  * **100% Translation Coverage:** This RC finalized all remaining translations. Hundreds of new strings—covering the new Smart Calibration interference warnings, Complication "Hide Units" toggles, and OpenWeatherMap fallback disclaimers—are now fully translated across all 24 supported languages.

## Version 1.19.0 Beta 4
*(Released April 15, 2026)*

This update introduces a sophisticated weather fallback engine designed to ensure consistent data availability across all geographic regions. By integrating OpenWeatherMap as a secondary provider, the app now automatically navigates regional geofencing and service limitations without interrupting the user experience.

Beyond the new provider integration, Beta 4 focuses on hardening the core weather repository with intelligent throttling, improved data persistence, and a transition to standardized unit constants. These architectural refinements reduce redundant processing and improve the reliability of background services and UI synchronization.

#### 📱 Phone
* **New: OpenWeatherMap Fallback System:** Implemented a robust secondary data pipeline using the OpenWeatherMap One Call API v3.0 to handle regional service gaps.
  * **Automatic Failover:** The weather engine now catches HTTP 400 and 404 responses from primary services, triggering a seamless transition to OpenWeatherMap via a new `RegionLimitedException` handler.
  * **Data Translation Layer:** Introduced `OpenWeatherMappers` to convert OWM-specific DTOs into the app's internal Google-compatible weather format, ensuring UI consistency regardless of the data source.
  * **Attribution & Transparency:** Added dynamic provider attribution and a "provider switched" disclaimer to the UI to comply with data requirements and keep users informed.
* **Core & Performance: Intelligent Weather Repository:** Refactored the data layer to optimize network usage and processing efficiency.
  * **State Caching:** Implemented `LastProcessedState` with data hashing to skip redundant UI reprocessing when weather data remains unchanged between cycles.
  * **Error Throttling:** Introduced a 10-minute cooldown (`errorCooldownMs`) for failed fetch attempts, preventing battery drain caused by rapid-fire retries during network instability.
  * **Persistent Regional Tracking:** Replaced simple boolean flags with a persistent ISO country code storage in DataStore, allowing the app to remember regional limitations across sessions.
* **UI & UX Polish: Standardized Units & Clean Layouts:** Refined the visual presentation and underlying data standards.
  * **Google Unit Constants:** Migrated to standardized unit constants (e.g., `FAHRENHEIT/CELSIUS`, `MILES_PER_HOUR`, `MILLIMETERS`) across all mappers to ensure precise conversion and formatting.
  * **UI Simplification:** Removed the manual `UnsupportedRegionWarning` composable; the app now handles region-specific logic silently through the fallback engine.
* **Fixes & Stability: Lifecycle & Build Fixes:** Addressed critical issues in service management and environment configuration.
  * **Service Management:** Fixed a bug in `AppSensorLifecycleManager` and `WidgetLifecycleManager` where stopping the service incorrectly triggered a foreground start command.
  * **API Key Injection:** Corrected the `OPEN_WEATHER_API_KEY` assignment in the build configuration to ensure valid credentials are used for the OWM fallback.

## Version 1.19.0 Beta 3
*(Released April 12, 2026)*

This third beta focuses on massively improving the Compass Calibration experience on both the phone and watch. We've introduced a much smarter engine to detect magnetic interference and provided more detailed guidance to help you resolve it.

#### 📱 Phone

* **Core: Advanced Calibration Engine:**
  * **Movement & Interference Detection:** The calibration engine is now significantly smarter. Instead of just looking at the raw accuracy number provided by Android, it now actively monitors device movement (azimuth, inclination, and roll) and measures the raw magnetic field strength (in microteslas, µT).
  * **Smart Interference Warnings:** If the app detects a magnetic field stronger than 85µT, it will instantly flag this as "Magnetic Interference." A new, animated warning banner will appear at the top of the calibration dialog, guiding you to move away from metal objects or electronics.
  * **Forced Calibration States:** If you force a calibration despite interference, the app now clearly reports this state ("Success with Interference" or "Optimized with Interference") so you know the compass might still be slightly off.
* **UX & UI Polish:**
  * **Calibration Help Links:** Added themed "Help" links directly to the calibration dialog. If your calibration times out or fails, tapping this link will instantly open the relevant troubleshooting guide on our website.
  * **Settings Reorganization:** The main Settings screen has been neatly grouped into three clear categories: "Personalization," "Navigation & Tools," and "System & Background."
  * **Chart Rendering Fix:** Corrected a visual bug in the Wind Forecast chart where the bottom labels were slightly misaligned with the active scrub line.
* **Global Localization:**
  * **Language Cleanup:** Centralized and cleaned up hundreds of duplicated unit formats (e.g., ft/m, hPa/mbar), compass directions (N, NE, SW), and example strings across 24 languages, significantly reducing the app's resource size.
  * **English Standardization:** Unified spelling and phrasing across regional English locales (Australia, Canada, UK, India) to use consistent US English spelling (e.g., "color" instead of "colour", "optimize" instead of "optimise").
  * **Fix Locale:** Added official system support for the Indonesian (`in`) locale.

#### ⌚ Wear OS

* **Core: Advanced Calibration Engine (Shared):**
  * **Wrist-Based Interference:** The watch app also inherits the new smart calibration engine. It now actively detects magnetic interference and movement, updating its UI to warn you if your watch is too close to a strong magnetic source.
* **UX & UI Polish:**
  * **Dynamic Instructions:** The calibration screen on the watch no longer displays a single, generic instruction. It now intelligently swaps its guidance text based on your current sensor accuracy and interference levels.
  * **Info Screen Upgrades:** The values on the watch's Info screen now use compact "chip" styling. Long text (like the interference warnings) will now smoothly scroll (marquee) so you can read the full message on a small screen.
  * **Wrist Help Links:** The calibration screen now features a smart "Help" link. Tapping it will automatically open the detailed calibration troubleshooting guide on your connected phone.
  * **True North Indicator:** The "True North" indicator on the compass dial now uses a muted color to blend in better with the watch face, and uses custom, state-aware icons instead of generic Material symbols.

## Version 1.19.0 Beta 2
*(Released April 10, 2026)*

This second beta introduces a powerful new background system: **Smart Weather Alerts**. We've also finalized the transition of our internal scheduling engine and applied significant performance optimizations to both the phone and watch.

#### 📱 Phone

* **New: Smart Weather Alerts:**
  * **Proactive Warnings:** The app now features a `SevereWeatherAnalyzer` that constantly evaluates the environment in the background. It will automatically dispatch high-priority, system-level notifications if it detects dangerous conditions like extreme UV, dense fog, high wind gusts, or severe thunderstorms in your immediate forecast.
  * **Rich Notifications:** These new alerts utilize expanded text blocks and display the specific weather condition icon directly in the notification tray.
  * **Smart Cooldown:** The engine enforces a strict 3-hour cooldown per alert type, ensuring you are informed about dangerous conditions without being spammed with repetitive notifications.
* **Core & Performance:**
  * **Environment Sync Engine:** The legacy `WidgetUpdateWorker` has been completely rewritten and rebranded as the `EnvironmentSyncWorker`. It is now much more resilient against Android 14's strict background limits. If the OS blocks a background location request, the sync engine will instantly fall back to your last-known location rather than failing silently, ensuring your widgets and alerts stay up-to-date.
  * **Centralized Notifications:** All notification logic (from background services to weather alerts) has been moved into a single `PixelCompassNotificationManager`, standardizing how the app requests permissions and handles channels.
  * **Dependency Upgrades:** Upgraded dozens of internal libraries (Compose BOM, Material 3, WorkManager) to their latest versions for improved stability.
* **UI & UX Polish:**
  * **Widget Previews:** Overhauled the widget configuration screen. The preview layouts are now much cleaner, utilizing proper string resources for mock data (like "120° SE") instead of hardcoded placeholders, giving you a better idea of how the final widget will look.
  * **Onboarding Refinements:** Refined the typography and layout of the onboarding screens, specifically tightening the spacing on the "Core Features" page and ensuring the "Continue" button is perfectly anchored above the system navigation bar.

#### ⌚ Wear OS

* **Core & Performance (Shared):**
  * **System State Monitor:** The watch app now fully utilizes the shared `SystemStateMonitor` introduced in Beta 1. Heavy sensor calculations and background updates are strictly tied to whether your watch screen is currently interactive, maximizing battery life.
  * **Centralized Notifications:** The Wear OS module also inherits the new `PixelCompassNotificationManager`, ensuring that any background service notifications on your watch are handled efficiently and cleanly.
  * **Dependency Upgrades:** Updated internal Wear components, including `wear-compose-navigation` and `protolayout/tiles`, to their latest stable versions.

## Version 1.19.0 Beta 1
*(Released April 9, 2026)*

This first beta of the 1.19 cycle focuses heavily on background optimization and battery preservation. We've introduced a massive "Smart Interactive" engine to both the phone and watch, ensuring widgets, tiles, and complications only update when you are actively looking at them.

#### 📱 Phone

* **Core & Performance: Smart Interactive Engine:**
  * **Intelligent Sensor Throttling:** The core Sensor Service has been completely re-architected. It now continuously monitors your device's interactive state (whether the screen is on or off). When your phone is locked or asleep, the app drops into an "idle throttle" mode, drastically reducing battery drain from background compass and widget updates.
  * **Widget Update Robustness:** The `WidgetUpdateWorker` has been fortified against strict Android 14 background limits. If background location fails, the widget will intelligently fall back to your last-known location rather than forcing a fresh GPS lock, preventing crashes and saving battery.
  * **Optimized Insight Parsing:** Complex "Glance Insight" analytics are now parsed securely outside of the main UI rendering flow, making widget initialization noticeably faster.
* **Refinement & UX:**
  * **Premium Messaging:** Refined the wording within the onboarding flow and widget configuration screens to better explain how background updates utilize the Pixel Compass+ subscription.

#### ⌚ Wear OS

* **Core & Performance: Smart Interactive Engine (Shared):**
  * **Zero-Drain Complications:** Live watch face Complications (Compass and Altitude) now utilize the new `SystemStateMonitor`. They will strictly pause all sensor updates the moment your watch screen turns off or goes into Ambient mode, resulting in massive battery savings.
  * **Tile Update Optimization:** The Altitude and Compass Tiles now cache their update requesters and utilize more efficient background flow collections, reducing the CPU overhead required to render them when swiping through your watch.
* **New: Complication Customization:**
  * **Hide Units Option:** You can now toggle a "Hide Units" switch in the Complication settings. This removes the degree symbol (°) from the Live Compass complication, giving you a cleaner, more minimalist look on crowded watch faces.
* **UI Polish:**
  * **Animated Settings:** Replaced rigid toggle buttons in the Complication settings with fluid, animated circular icons (`AnimatedCircleIconButton` and `AnimatedShapeButton`) that provide a satisfying "squish" effect and haptic feedback when tapped.

## Version 1.18.3
*(Released April 6, 2026)*

This update focuses on a massive redesign of the onboarding experience, opening up widget previews to all users, and implementing strict background battery optimizations.

#### 📱 Phone

* **New: Redesigned Onboarding Flow:**
  * **Interactive Welcome:** We've completely overhauled the onboarding screens for new users. The flow now features a dynamic, Material 3-based "Welcome" page with responsive backgrounds and an interactive "Core Features" showcase that uses beautiful, animated Canvas illustrations (Compass, Map, and Level).
  * **Tablet & Landscape Support:** The entire onboarding flow now intelligently splits and adapts its layout when viewed on tablets or in landscape mode, ensuring perfectly scaled visuals and readable text.
  * **Smoother Animations:** Replaced the previous bouncy page transitions with smooth, consistent crossfades, making the first-time setup feel much more premium.
* **UX & Polish:**
  * **Widget Preview Freedom:** Non-Plus users can now fully explore and customize all widget shapes and types (like the Altitude widget or Modern shapes) in the configuration screen. Instead of locking the options, the app now shows a helpful explanatory sheet if you try to save a premium widget to your home screen.
  * **Altitude Calibration Help:** Added a new "Help" button directly to the Altitude Calibration screen. Tapping it instantly opens the relevant, themed online FAQ for quick troubleshooting.
* **Core & Battery Optimization:**
  * **Strict Background Locks:** To prevent unnecessary battery drain, the app now strictly enforces foreground locks on Elevation API calls. If the app is pushed to the background, it will instantly halt elevation requests.
  * **Smart GPS Priority:** The app now dynamically shifts its GPS priority. It uses "High Accuracy" when you are actively looking at the screen, and automatically drops to "Balanced Power" when updating widgets or background tasks, saving battery.
  * **Optimized Fetch Policies:** Increased the cooldowns for manual and session-start elevation refreshes, preventing redundant network calls and preserving device resources.

#### ⌚ Wear OS

* **Core & Battery Optimization (Shared):**
  * **Smart Fetch Policies:** The watch app inherits the new, highly optimized refresh cooldowns for manual altitude calibration, preventing excessive API calls and saving battery life.

## Version 1.18.2
*(Released April 1, 2026)*

This update focuses on refining the new features introduced in 1.18. We've completely rebuilt how the app calculates your speed for significantly better accuracy, and we've overhauled the Wear OS internal engine to match the massive performance gains recently brought to the phone.

#### 📱 Phone

* **Core: True Sensor Fusion for Speed:**
  * **Real-Time Speed Tracking:** Previously, the app relied purely on GPS to calculate your speed, which could lag or stutter. We've introduced a new "Sensor Fusion" engine that combines your phone's internal Linear Accelerometer with GPS data. This results in incredibly smooth, real-time speed tracking that responds instantly when you accelerate or decelerate.
* **Core & Architecture (Under the Hood):**
  * **State Refactor (Continued):** Following up on 1.18.1, we've extracted the heavy UI state logic from the main Compass Screen into a dedicated `CompassScreenStateHolder`. This makes the main screen render faster and prevents unnecessary UI redraws when sensors update.

#### ⌚ Wear OS

* **Core: True Sensor Fusion for Speed (Shared):**
  * **Precision on the Wrist:** The watch app also inherits the new Linear Acceleration + GPS Sensor Fusion engine. Speed displayed on your custom compass arcs is now much smoother and updates in true real-time.
* **New: True North Indicator:**
  * **Visual Confirmation:** When you enable "True North" in the watch settings, a new custom True North icon now appears directly on the compass dial next to your heading, providing clear visual confirmation that magnetic declination is being applied.
* **Core & Architecture (Under the Hood):**
  * **Massive State Refactor:** We have brought the massive architectural improvements from the phone directly to your wrist. Heavy tasks like Location Tracking, Altitude Calibration, and User Preferences have been broken out into dedicated, highly optimized handlers (`WearLocationAndCalibrationHandler`, `WearPreferencesHandler`). This drastically reduces the memory footprint and CPU load on the smartwatch, improving battery life.
  * **Rendering Optimization:** The Wear OS compass dial rendering has been heavily optimized. By utilizing cached bitmaps and vector painters for the compass arrows, the dial now rotates more smoothly and uses less processing power.


## Version 1.18.1
*(Released March 27, 2026)*

This update focuses on deep internal optimizations, squashing bugs, and refining the user interface to ensure the new 1.18 features run flawlessly. We've completely re-architected the app's internal state management, resulting in a snappier, more stable experience.

#### 📱 Phone

* **UX & UI Polish:**
  * **Add-Card Menu Readability:** Fixed an issue in Edit Mode where long card names could get cut off in the "Add Card" menu. They now utilize a smooth scrolling marquee effect for perfect readability.
  * **Independent Weather Rendering:** The dynamic weather cards no longer rely on your Location Permission state to render their layout placeholders. This allows the app to show a clean permission warning banner without breaking the underlying grid structure.
  * **Top Bar Refinements:** The intelligent Top Bar now uses a centralized color engine, ensuring status indicators (Error, Warning, Success, Info) perfectly match your active Material You theme across all scenarios.
* **Core & Architecture (Under the Hood):**
  * **Massive State Refactor:** We've completely rebuilt the Compass Engine's internal architecture. Heavy tasks like Sensor Fusion, Altitude Calibration, Top Bar Status management, and Legal Policy checks have been broken out into dedicated, highly optimized handlers. This drastically reduces the memory footprint and CPU load of the main compass screen.
  * **Sensor Orchestration:** Introduced a new `CompassSensorOrchestrator` that intelligently fuses magnetometer, accelerometer, and GPS data, providing a more stable and accurate compass heading while reducing battery drain.
  * **Edit Mode Stability:** Edit mode previews now reliably use a dedicated mock-data pipeline, guaranteeing that changes to your Weather Icon Style or Card Order instantly reflect accurately without interfering with live sensor data.
  * **Moshi KSP Upgrade:** Upgraded our internal JSON parser (Moshi) to use Kotlin Symbol Processing (KSP) code generation, resulting in slightly faster app startup times.

## Version 1.18.0
*(Released March 25, 2026)*

This is the massive, stable release of Pixel Compass Version 1.18. This update completely re-imagines how you customize your compass experience, introduces a powerful new Regional Formats engine, brings deep data customization to Wear OS, and adds a seamless in-app support system.

#### 📱 Phone

* **New: Advanced "Edit Mode" & Customization:**
  * **Intuitive Drag & Drop:** We have completely rewritten the customization engine. Enter the new dynamic, intuitive, and easy-to-use "Edit Mode" to instantly drag and drop your dynamic cards (Weather, UV, Solar, Location) to rearrange their custom order.
  * **Visibility Control:** You can now easily customize the visibility of specific cards and status icons. Hidden elements display a smart, dashed placeholder, making it incredibly easy to re-add them exactly where you want.
  * **Undo, Redo, and Reset:** Made a mistake while editing? The top bar now features a robust history stack with Undo and Redo arrows, allowing you to experiment safely.
* **New: Weather Icon Styles:**
  * **Choose Your Look:** You can now customize how weather is displayed across the app and home screen widgets. Choose between 3 distinct types: the classic **Legacy** icons, the colorful **Vibrant** set, or the clean **Immersive** style.
* **New: Smart Regional Formats Engine:**
  * **Smarter Auto-Detection:** The automatic region engine has been completely rebuilt. It now intelligently accepts new countries and uses smarter timezone/locale logic to set your default units automatically based on your location.
  * **Speed Tracking:** **Speed** measurement is now officially supported on both Phone and Wear OS, dynamically adapting to km/h or mph based on your region.
  * **Auto-Region Globe Icons:** The Regional Preferences menu now displays a dynamic "Globe" icon that visually matches your detected continent (North America, South America, Europe, Asia).
* **New: Direct In-App Feedback System:**
  * **No More Third-Party Apps:** We have completely replaced the old method of opening an external email client. You can now submit bug reports, ideas, and screenshots securely and directly from within the app via a new Feedback API.
  * **Smart Auto-Replies:** When you submit feedback, you will instantly receive a beautifully formatted, localized confirmation email (with full Light/Dark mode support).
* **UI & UX Polish:**
  * **Expressive Top Bar:** The `PixelCompassTopBar` has been completely redesigned with major design improvements. It features intelligent title collapsing (preventing text overlap), an animated back button, and expressive Material 3 action buttons.
  * **Revamped Settings Screens:** We've made massive improvements to the *Customization*, *Dynamic Cards*, and *Display & Units* settings screens. They now feature interactive, real-time preview boards (HUDs) and expressive chip-style tabs, letting you see exactly how your theme, cards, and units will look before applying them.
  * **Policy Updates:** A new, clean dialogue will proactively notify you of any changes to our Privacy Policy or Terms of Use, featuring a tailored flow for first-time users and localized update summaries.
* **Core & Stability:**
  * **Optimized Rendering:** Introduced a new internal mathematical ratio (`CONTENT_RADIUS_RATIO`) ensuring the compass dial, arcs, and central elements scale with absolute perfection on any screen size.
  * **Modernized Engine:** Upgraded to Gradle 9 and AGP 9, ensuring the app runs with the latest Android performance and stability standards.
* **Global Localization (Shared):**
  * **New Language:** Added comprehensive **Greek (el)** translations across the phone and Wear OS apps, bringing our total supported languages even higher.

#### ⌚ Wear OS

* **New: Configurable Compass Arcs:**
  * **Wrist Customization:** You can now fully customize the four data arcs around the compass dial on your watch (Top Left, Top Right, Bottom Left, Bottom Right).
  * **New Arc Data Types:** In addition to Altitude, Incline, and GPS, you can now display real-time **Speed**, Barometric **Pressure**, and **Time** directly on the curved arcs of the compass face.
  * **Instant Reset:** Added a convenient `EdgeButton` to instantly reset your arc customizations back to the default layout.
* **New: Regional Formats & Unit Control:**
  * **Wear OS Parity:** The powerful Regional Formats system from the phone is now fully available on your wrist.
  * **Automatic or Manual:** Toggle a master switch to leave your units on "Automatic", or manually override your preferred Measurement (Metric/Imperial), Temperature, Time Format, and new Pressure units directly from the watch.
* **UI & UX Polish (Shared):**
  * **Revamped Settings UI:** We've completely redesigned the Display and Units settings on Wear OS. The app now uses large, full-width buttons, making it much easier to tap and configure your preferences on a small screen.
  * **Scrolling Text:** Long text labels now utilize a scrolling marquee effect to ensure you can read everything clearly without awkward line breaks or truncation.
* **Global Localization (Shared):**
  * **New Language:** Added comprehensive **Greek (el)** translations across the phone and Wear OS apps, bringing our total supported languages even higher.

## Version 1.18.0 Release Candidate 2
*(Released March 20, 2026)*

This Release Candidate polishes the new customization engine and introduces a smoother onboarding experience for new users, along with bringing full compass arc configuration directly to the phone app's settings.

#### 📱 Phone

* **New: Policy Onboarding Flow:**
  * **First-Time Welcome:** New users will now see a clean, welcoming dialogue asking them to review and accept the Privacy Policy and Terms of Use on their first launch.
  * **Localized Update Summaries:** When policies change, the update dialogue will now show a scrollable, localized summary explaining exactly what was updated, rather than just showing a generic notification.
* **New: Arc Data Configuration via Settings:**
  * **Customizable Corners:** Just like the new Wear OS feature, you can now customize the four data arcs (Top Left, Top Right, Bottom Left, Bottom Right) directly from the phone app's Customization Settings menu via a new Bottom Sheet UI.
* **UI & Layout Polish:**
  * **Edit Mode Refinements:** The "Add Card" placeholder logic has been made smarter. It will no longer display confusing placeholders if only special/system cards (like the Location pill or Contextual Pager) are hidden.
  * **Compass Scaling:** Adjusted the internal mathematical layout ratio (`CONTENT_RADIUS_RATIO`) so that the compass dial's inner elements (status icons and calibration buttons) scale perfectly without overlapping the text or edge markings.
* **Global Localization:**
  * **Translation Complete:** Completed the translation effort for all the new Arc Position labels and Policy/First-Time user dialogue strings across 24 languages.

## Version 1.18.0 Release Candidate 1
*(Released March 16, 2026)*

This Release Candidate finalizes our major customization updates and introduces a massive quality-of-life upgrade with a completely new in-app feedback system. We have also brought full Regional Preferences parity to Wear OS and applied extensive UI and UX polish across all devices.

#### 📱 Phone

* **New: Direct In-App Feedback System:**
  * **No More Third-Party Apps:** We have completely replaced the old method of opening your external email client (like Gmail or Outlook). You can now submit bug reports, ideas, and screenshots securely and directly from within the app.
  * **Smart Auto-Replies:** When you submit feedback, you will instantly receive a beautifully formatted, localized confirmation email. These email templates now fully support dynamic Light and Dark modes to match your email client.
* **UI & UX Polish:**
  * **Interactive Disabled Settings:** Tapping on a "disabled" settings row (such as a Premium feature or a setting requiring permissions) no longer does nothing. It now intelligently intercepts the tap and provides a helpful prompt or explanation.
  * **Expressive Top Bar:** The top navigation bar now uses `ExpressiveIconButton` components, giving actions like Undo, Redo, and Settings satisfying, fluid animations when pressed.
  * **Visual Cleanups:** Disabled settings now use a consistent 38% opacity for better visual hierarchy. Long setting titles will now smoothly scroll (marquee) instead of getting cut off on smaller screens.
  * **Refined Placeholders:** The "Add Card" placeholders and compass overlays have received visual tweaks, using softer strokes and better scaling for a cleaner look during Edit Mode.

#### ⌚ Wear OS

* **New: Regional Preferences & Unit Control:**
  * **Wear OS Parity:** The powerful Regional Preferences system from the phone is now fully available on your wrist.
  * **Automatic or Manual:** You can now toggle a master switch to leave your units on "Automatic" (dynamically adapting to your location/timezone), or manually override your preferred Measurement (Metric/Imperial), Temperature, Time Format, and Pressure units directly from the watch settings.
* **UI & UX Polish:**
  * **Revamped Settings UI:** We've completely redesigned the Display and Units settings on Wear OS. Instead of small toggles, the app now uses large, full-width buttons, making it much easier to tap and configure your preferences on a small screen.
  * **Arc Customization Reset:** Added a convenient `EdgeButton` at the bottom of the Arc Customization screen, allowing you to instantly reset your corner data back to the defaults.
  * **Scrolling Text:** Long text labels (like specific data types or statuses) now utilize a scrolling marquee effect to ensure you can read everything clearly without awkward line breaks.

## Version 1.18.0 Beta 5
*(Released March 14, 2026)*

This beta finalizes the deep customization architecture for Pixel Compass. We've polished the Edit Mode experience, expanded Regional Preferences with intuitive visual previews, and brought the new highly configurable Compass Arcs to Wear OS.

#### 📱 Phone

* **UI: Smart Top Bar Redux:**
  * **Intelligent Title Collapsing:** The `PixelCompassTopBar` has been further refined. It now uses a custom "Constrained Fit Text" logic that mathematically guarantees your custom titles will never clip or awkwardly overlap with the status pill or action icons, smoothly hiding itself if space runs out on smaller screens.
  * **Expressive Action Buttons:** Replaced standard top bar icons with new `ExpressiveIconButton` components. Tapping Undo, Redo, or Settings now triggers satisfying, Material 3 spatial rotation and scale animations.
* **UI: Edit Mode & Dynamic Cards Polish:**
  * **Contextual Pager Mastery:** The Contextual Insight Pager now fully respects Edit Mode. You can select it, drag it, or hide it, and it will correctly display a dashed placeholder or a mock insight preview when edited.
  * **Responsive Grid Logic:** Introduced an `IntrinsicSizeBlocker` to the dynamic card grid. This fixes layout crashes and ensures perfectly stable drag-and-drop animations, even when rendering single-item rows or hiding the location/pager cards.
  * **Dynamic Weather Previews:** The "Dynamic Cards" settings screen now features a real-time `DynamicCardsPreviewBoard`. As you change your Weather Icon Style (Legacy/Vibrant/Immersive), the preview board instantly updates to show exactly how your cards will look.
* **New: Regional Preferences HUD:**
  * **Visual Format Previews:** Added a sleek, HUD-style preview board above the Regional formats switch so you can instantly see how your current time, temperature, and distance units will look before applying them.
  * **Auto-Region Globe Icons:** The Regional Preferences menu now displays a dynamic "Globe" icon that visually matches your detected continent (North America, South America, Europe, Asia) based on your Time Zone and Locale.
* **Core & Stability:**
  * **Compass Navigation Cleanup:** Removed redundant settings callbacks from the compass layouts, ensuring the new Edit Mode Floating Bar handles all customization routing cleanly.
  * **Altitude Status Accuracy:** Improved how the app reports altitude calibration during cold starts. It now defaults to "Awaiting Location" and correctly remembers your last calibration method (Barometer, Manual, or GPS Fallback).

#### ⌚ Wear OS

* **New: Configurable Compass Arcs:**
  * **Wrist Customization:** You can now fully customize the four data arcs around the compass dial on your watch.
  * **New Arc Settings Screen:** A dedicated `ArcCustomizationScreen` allows you to assign different metrics (Altitude, Incline, GPS Lat/Long, Speed, Pressure, or Time) to the Top Left, Top Right, Bottom Left, and Bottom Right positions.
  * **Live Data Rendering:** Added support for computing and rendering real-time Speed (km/h or mph), Barometric Pressure, and formatted Time directly onto the curved arcs of the compass face.
* **Global Localization (Shared):**
  * **Greek Language Support:** Added comprehensive Greek (el) translations across the app, shared modules, and Wear OS, ensuring all new customization menus and arc labels are fully localized.


## Version 1.18.0 Beta 4
*(Released March 12, 2026)*

This beta polishes the massive Edit Mode introduced previously, focusing on stability, layout refinements, and expanding editor support for Contextual Pagers and dynamic weather cards. We've also enhanced the Regional Preferences logic with automatic globe icons.

#### 📱 Phone

* **New: Expanded Edit Mode Capabilities:**
  * **Contextual Pager Editing:** The Contextual Insight Pager is now fully editable. You can select it, move it around, or hide it just like any other dynamic card.
  * **Plus Feature Smart Gating:** Edit mode is now fully aware of Premium (Plus) features. If a Plus-only card is hidden and you aren't a subscriber, it will appear dimmed in the "Add Card" menu with a Plus badge, and tapping it will prompt an upgrade instead of breaking the layout.
  * **Dynamic Weather Previews:** Weather cards and Condition text now correctly display your selected Weather Icon Style (Legacy, Vibrant, or Immersive) while in Edit Mode, giving you an accurate preview of your setup.
* **UI & Layout Polish:**
  * **Smart Top Bar Redesign:** The `PixelCompassTopBar` has been completely refactored to be more flexible. It now intelligently handles very long custom titles (which automatically scroll) and animates the back button smoothly.
  * **Responsive Grid Logic:** Addressed a layout crash issue on certain devices when dragging items in the grid. The underlying card layout now uses an `IntrinsicSizeBlocker` to ensure the drag-and-drop grid remains perfectly stable, even when rendering single-item rows.
  * **Theme Showcase Polish:** The `AppThemeShowcasePreview` in the customization settings has been updated to use fully responsive sizing (`fillMaxHeight`/`aspectRatio`), ensuring the theme previews look perfect on both narrow phones and wide tablets.
* **New: Regional Preferences Enhancements:**
  * **Auto-Region Globe Icons:** The Regional Preferences menu now displays a dynamic "Globe" icon that visually matches your detected region (e.g., North America, South America, Europe, Asia) based on your Time Zone and Locale.
  * **Expanded Unit Support:** The automatic unit detection has been expanded to support more countries for Fahrenheit and Imperial measurements (including Belize and the Bahamas), and pressure units (InHg/mbar/hPa) are now mapped more accurately by country.
  * **Preview HUD:** Added a sleek, HUD-style preview board above the Regional formats switch so you can instantly see how your time, temperature, and distance units will look.
* **Core & Stability:**
  * **Altitude Status Accuracy:** Improved how the app reports altitude calibration during cold starts. It now shows "Awaiting Location" instead of a confusing "Unavailable" state while searching for GPS, and correctly remembers your last calibration method (Barometer, Manual, or GPS Fallback) if the network fails.


## Version 1.18.0 Beta 3
*(Released March 11, 2026)*

This beta introduces a massive overhaul to how you customize Pixel Compass. We have completely rewritten the customization engine to introduce a powerful new "Edit Mode" featuring drag-and-drop layouts, individual element styling, and an undo/redo history stack.

#### 📱 Phone

* **New: Advanced "Edit Mode" Architecture:**
  * **Unified Customization:** The main screen now features a dedicated "Edit Mode." When activated, the bottom navigation hides, and a new Floating Editor Bar appears at the bottom of the screen.
  * **Drag & Drop Layouts:** You can now long-press and drag any dynamic card (Weather, UV, Solar, etc.) to rearrange your layout instantly. The grid will automatically shift and reorganize as you drag.
  * **Element Selection:** Tap on any individual element—like the Compass Rose, the Weather Cards, or the Status Icons—to select it. The new Editor Bar will instantly update to show settings specific to the item you selected.
  * **Undo, Redo, and Reset:** Made a mistake? The top bar now features a robust history stack with Undo and Redo arrows. You can also revert your entire layout back to the defaults with a single tap.
  * **Draft Saving:** Changes made in Edit Mode are kept in a "draft" state until you press "Done" to save them or "Close" to discard them, preventing accidental layout breaks.
* **New: Smart Placeholders & Visibility Toggles:**
  * **Hidden Elements Management:** You can now easily hide or show specific cards or status icons directly from the Editor Bar.
  * **Visual Placeholders:** When a card is hidden, Edit Mode will display a clean, dashed "Add" placeholder in its spot, making it incredibly easy to re-add elements exactly where you want them.
* **UI: Floating Editor Bar Refinements:**
  * **Tabbed Interface:** The Editor Bar is split into clean, logical tabs (e.g., Compass shape settings vs. Card styles) utilizing expressive, expanding chips.
  * **Split Buttons:** The top app bar now uses modern Material 3 "Split Buttons" to neatly separate the "Done" and "Reset" actions.
* **UI: Customization Preview Polish:**
  * **Responsive Previews:** The "Cards & Icons" preview board in the Settings menu has been upgraded to a responsive square grid that scales perfectly on tablets, foldables, and standard phones.
  * **Theme Showcase:** Added a dynamic `AppThemeShowcasePreview` that accurately reflects how your current Material You theme colors will look across different interface elements.
  * **Expressive Chip Tabs:** Replaced the old sliding indicator in the customization menu with independent, chip-style tabs that smoothly expand to reveal an icon when selected.
* **State Management:** * Introduced a dedicated `CompassEditorViewModel`. By completely separating the "editing" state from the "live" state, the compass and weather data remain perfectly stable and frozen while you are customizing your layout, preventing visual glitches.

## Version 1.18.0 Beta 2
*(Released March 7, 2026)*

This beta brings deep visual customization to Pixel Compass. We've introduced multiple Weather Icon Styles to match your aesthetic, a completely interactive Customization Preview Board, and significantly smoothed out app animations and stability.

#### 📱 Phone

* **New: Weather Icon Styles:**
  * **Choose Your Look:** You can now customize how weather is displayed across the app and widgets. Choose between the classic "Legacy" icons, the colorful "Vibrant" set, or the clean "Immersive" style.
  * **Dynamic Night Mode:** Added dozens of brand-new, high-quality vector assets for nighttime weather conditions across all style variants.
  * **Widget Integration:** Your chosen Weather Icon Style instantly syncs to your home screen widgets and previews.
* **UI: Customization Preview Board:**
  * **Interactive Settings:** We've completely redesigned the Customization Settings screen. It now features an animated, tabbed "Preview Board" that lets you instantly see how your Interface, Compass, and Card style changes will look before applying them.
  * **Pill Tab Selector:** Replaced the standard segmented buttons with a smooth, pill-shaped sliding tab selector that features satisfying haptic feedback when tapped.
  * **Rotating Previews:** The new "Cards & Icons" tab features a dynamic preview that automatically rotates between sample weather icons and different dynamic card layouts.
* **Visual Polish & Animations:**
  * **Fluid Feature Cards:** The expandable "Feature Cards" now use a smoother, spring-based expand/shrink animation with rotating arrows for a more premium feel.
  * **Stable Blob Backgrounds:** Re-engineered the animated background "Blobs" to be much smoother, eliminating jitter during screen transitions.
  * **Expanded Notifications:** Weather and location notifications now fully support expanded text (`BigTextStyle`), ensuring no information gets cut off.
* **New: Global Expansion:**
  * **Greek Language Support:** Pixel Compass is now fully translated into Greek (el), including all UI elements, settings, and widgets for both phone and watch.
* **Core & Stability:**
  * **Deep Link Safety:** Added safeguards to prevent the app from crashing when opened via malformed or unregistered deep links.
  * **Billing Reliability:** Improved the Play Store connection logic to prevent duplicate billing requests and race conditions.
  * **Modernized Build System:** Fully migrated the Open Source Licenses plugin to the new Version Catalog system.

#### ⌚ Wear OS
* **Global Expansion (Shared):**
  * **Greek Language Support:** The Wear OS app is now fully translated into Greek.

## Version 1.18.0 Beta 1
*(Released February 28, 2026)*

This update is a "Foundation & Modernization" release. We’ve overhauled the app's internal engine, upgrading to the latest industry standards to ensure long-term stability and performance.

#### 📱 Phone & ⌚ Wear OS

* **New: Cutting-Edge Build Engine:**
  * **Gradle 9 & AGP 9:** We've upgraded the project to use **Gradle 9.1** and **Android Gradle Plugin 9.0**. This prepares the app for the next generation of Android development, offering faster build times and better optimization.
  * **KSP 2.0:** Migrated to the latest Kotlin Symbol Processing engine for faster code generation in libraries like Hilt and Room.
* **Core: Dependency Modernization:**
  * **Unified Version Catalog:** All internal dependencies (Timber, Coil, Play Review, Animation) have been centralized. This means more consistent library versions across your Phone and Watch.
  * **Library Bumps:** Updated core components including **Compose**, **Hilt**, **WorkManager**, and **Play Services** to their latest stable versions for improved security and bug fixes.
* **Refinement: Clean Build Logic:**
  * Cleaned up hundreds of build-time warnings, ensuring the code is compliant with the latest API standards.
  * Added specific Android build flags to improve R8 resource shrinking, resulting in a slightly more optimized app binary.

## Version 1.17.0
*(Released February 27, 2026)*

This major release introduces the **Expressive Design System**, bringing the app to life with physics-based navigation and dynamic typography. We have also deployed **Insight Engine 6.0**, our most advanced weather analysis tool yet, capable of detecting complex conditions like "Wet-Bulb Temperature" and "Black Ice." For Wear OS, this update includes a complete re-architecture of the complication engine and massive battery optimizations.

#### 📱 Phone

* **New: Expressive Design System:**
  * **Physics-Based Navigation:** The top bar has been completely reimagined. It now reacts naturally to your scroll gestures, expanding and collapsing with fluid physics and "snapping" to the nearest state.
  * **Dynamic Typography:** We’ve introduced a new font engine using "Expanded" and "Condensed" *Roboto Flex* families. Text weight and width now animate based on the weather—hotter temps trigger heavier fonts, while cooler conditions use lighter styles.
  * **Harmonious Colors:** Refactored all themes to use a new **Material 3 Expressive** palette engine. Colors are generated using tonal pairs and semantic logic, ensuring perfect contrast between light and dark modes.
* **New: Insight Engine 6.0:**
  * **Physiological Alerts:** New warnings for **Wet-Bulb Temperature** (extreme heat risk) and **Wind Chill** (frostbite risk) based on combined weather factors.
  * **Cold Weather Mastery:** Added sophisticated rules for **"Crisp Clarity"** (Cold+Dry), **"Deceptive Sunshine"**, and specific risks like **Pipe Freezing**, **Black Ice**, and **Car Battery Drain**.
  * **Safety & Lifestyle:** Added alerts for **"Pavement Heat"** (Pet Safety), **Hydroplaning Risk** during heavy rain, and **Mold Risk** ("Heavy Air").
  * **Sleep Insights:** New **"Tropical Night"** and **"Dry Sleep"** alerts help you prepare your bedroom environment.
* **New: Smart Insight Cards:**
  * **Solar Exposure Card:** A new intelligent badge calculates your **"Time-to-Burn"** in minutes based on UV Index. It also warns of **"Deceptive Coolness"** when wind hides the sun's intensity.
  * **Advanced Humidity Insights:** Beyond simple percentages, this card analyzes **Thermal Comfort** using Dew Point calculations. It intelligently identifies **"Damp"** conditions (Cold + High Humidity) with a distinct Teal theme, separating them from "Sticky" or "Muggy" heat. You can also tap the card to toggle between the comfort summary and exact **Dew Point** data.
  * **Smart Summaries:** Precipitation cards offer a 12-hour summary (e.g., "Light rain starting in 20 min") alongside the visual data.
  * **Wind Analysis Card:** A dedicated card breaks down wind conditions using the **Beaufort Scale** (e.g., "Gale" vs. "Breeze") with expressive color themes that shift from calm blues to intense purples.
* **New: Interactive Charting:**
  * **Unified Chart Engine:** All charts (e.g., Temperature, Humidity, Pressure) now share a robust rendering engine with smoother Bezier curves and haptic touch-scrubbing to view precise hourly data.
* **UI: Detail Panel Overhaul:**
  * **Unified Architecture:** The `DetailPanelBottomSheet` has been completely rebuilt. Every weather metric (Wind, UV, Pressure, etc.) now shares a standardized, high-quality layout engine via the `ContentFactory`, ensuring a consistent experience across the entire app.
  * **Expressive Headers:** Section headers now feature a bold, clean design with large typography for values and a new `DateHeader` that respects your device's exact locale formatting (e.g., "Tuesday, March 10") with a smooth slide-in entry animation.
  * **Smart Data Grouping:** Introduced a **"Cohesive List"** system (`DetailList`). Data rows now intelligently detect their position (Top, Middle, Bottom) and merge into a single visual block with continuous rounded corners, reducing visual clutter compared to separated cards.
  * **Expressive Motion:**
    * **Morphing Cards:** New `ExpressiveInfoCard` components physically morph their shape (animating corner radius from 28dp to 48dp) and use fluid `Slide+Fade` transitions when expanding to show more details.
    * **Staggered Entry:** The "Current Conditions" row (UV, Air Quality, Feels Like) now uses a staggered entrance animation, with each "Pill" sliding in sequentially.
  * **Interactive Controls:** Added a new **Expressive Unit Menu** for selecting units (like Pressure). It features a custom dropdown with haptic feedback and smooth expansion animations, replacing standard system dialogs.
* **New: Global Expansion:**
  * **New Languages:** Added full localization support for **Filipino (Tagalog)** and **Indonesian (Bahasa Indonesia)**.
* **Improvement:**
  * **Restore Purchases UI:** Replaced the old toast message with a modern **Bottom Sheet** that visually tracks the restoration process and offers helpful troubleshooting tips for connection errors.
  * **Smart Altitude Calibration:** Completely redesigned the calibration dialog with **Smart Recalibration** logic (prevents redundant requests) and a "Last Updated" relative timestamp.
  * **Smart Travel Updates:** The weather engine now detects significant location changes (e.g., commuting between cities) to trigger an immediate update, ensuring you never see stale data.
  * **Visual Polish:** Updated all detail cards with rounded corners (28dp), improved padding, and corrected the Sun Path math for accurate day/night arc visualization.
* **Fixes & Core:**
  * **Billing Reliability:** Fixed a critical issue where the app might temporarily "forget" your Plus status if the Play Store query failed due to no internet. It now strictly preserves your premium state on errors.
  * **Localization:** Fixed an issue where Arabic text was appearing in the German translation.


#### ⌚ Wear OS

* **New: Live Complication Engine:**
  * **Real-Time Updates:** Replaced legacy logic with a dedicated `WearComplicationUpdateService` and `specialUse` service type. This enables true "Live Mode" for Compass and Altitude complications with high reliability.
  * **Permission Flow:** Introduced a dedicated screen to properly handle notification permissions required for persistent background updates.
* **New: Extreme Battery Optimization:**
  * **Lifecycle-Aware Sensors:** Sensors now strictly pause when the app is minimized or the screen turns off.
  * **Split-Flow Updates:** Separated data streams—Rotation updates at 60Hz for fluid movement, while heavier data (Altitude, Location) is sampled less frequently to save battery.
  * **Bitmap Caching:** The compass dial and text are now cached into GPU-accelerated bitmaps, significantly reducing CPU overhead.
* **New: Enhanced Experience:**
  * **Wear Status Layer:** Status and calibration icons have been moved to a dedicated layer with larger touch targets and smoother animations.
  * **Dynamic Altitude Range:** The Altitude Complication now uses your current session's Min/Max values for better context during hikes.
  * **Power-Mode Handshake:** The watch automatically re-checks altitude calibration as soon as it reconnects to the internet after being offline.
* **Stability & Fixes:**
  * **True North Correction:** Added rotation and declination handling to the compass complication and tiles, fixing incorrect directions when the watch orientation changes.
  * **Foreground Reliability:** Improved handling for background service starts on Android 12+, preventing rare crashes when the system restricts background tasks.

## Version 1.17.0 Release Candidate 2
*(Released February 20, 2026)*

This second Release Candidate introduces a new fluid navigation system and dynamic UI scaling for the phone app, alongside aggressive battery optimizations and fixes for Wear OS, ensuring the smoothest experience possible for the upcoming stable release.

#### 📱 Phone

* **New: Fluid Navigation & Physics:**
  * **Physics-Based Top Bar:** Replaced standard slide animations with a height-driven nested scroll system. The top bar now reacts naturally to your finger's movement and "snaps" to the nearest open or closed state when scrolling stops, preventing awkward half-states.
  * **Smart Snapping:** Implemented a `LaunchedEffect` that detects scroll idle states to smoothly animate the top bar to full expansion or collapse if left partially open.
* **New: Adaptive UI Engine:**
  * **Dynamic Compass Scaling:** The compass rose, degree text, and indicators now scale proportionally using a new `scaleFactor` logic. This ensures the compass looks perfectly balanced on screens of all sizes.
  * **Responsive Weather Grids:** Weather cards and skeleton loading states now use `BoxWithConstraints` to detect available width, dynamically adjusting the number of columns to fit the screen density.
* **Visual Polish & Fixes:**
  * **Shared Element Precision:** The compass now strictly enforces a 1:1 square aspect ratio during screen transitions, eliminating visual distortion during navigation.
  * **Refined Status Sheet:** Adjusted the collapsed content offset (-40dp) and removed redundant spacing for a tighter, more cohesive animation when the bottom sheet is interacting with the UI.
  * **Settings Cleanup:** Removed the "Wavy Vertical Divider" from the Settings screen for a cleaner, less cluttered look.
  * **Modern Loading:** The global loading indicator now uses scale-based sizing (2.5x) rather than fixed widths for smoother rendering.

#### ⌚ Wear OS

* **New: Extreme Battery Optimization:**
  * **Lifecycle-Aware Sensors:** Sensors now strictly pause when the app is minimized, the screen is turned off, or the device is locked. This drastically reduces background battery drain during daily wear.
  * **Balanced Listening:** Refined the internal sensor manager to prevent redundant sensor activation, ensuring the hardware only runs when absolutely necessary.
* **New: Enhanced Complications:**
  * **Dynamic Altitude Range:** The Altitude Ranged Complication now uses your current session's Min/Max values. Instead of fixed ranges, it displays your elevation relative to your specific hike or climb for better context.
  * **Live Complication Status:** Updated the background update notification to "Sensors Active" with clearer copy, ensuring you know exactly why the app is running in the background.
* **New: Connectivity & Calibration:**
  * **Power-Mode Handshake:** The watch now automatically re-checks altitude calibration as soon as it reconnects to the internet after being in an "Offline" mode.
  * **Altitude Freshness:** Added a "Last Updated" relative timestamp (e.g., "Updated 5 mins ago") to the Altitude Status screen.
* **Stability & Fixes:**
  * **Foreground Reliability:** Improved handling for background service starts on Android 12+ (API 31), preventing rare crashes when the system restricts background tasks.
  * **Rotation correction and True North:** Add rotation and declination handling to the compass complication and tiles. This fixes incorrect directions when the watch orientation changes and ensures thread-safety for rotation updates.

## Version 1.17.0 Release Candidate 1
*(Released February 19, 2026)*

This major Release Candidate focuses on extreme performance optimizations for Wear OS, a re-architected live complication engine, and significant stability fixes for the core sensor and UI layers.

#### 📱 Phone

* **New: Intelligent Sensor Stability:**
  * **Startup Suppression:** The app now intelligently suppresses "Low Accuracy" warnings for the first 2 seconds after launch, allowing sensors to stabilize before alerting the user.
* **New: Intelligent Navigation:**
  * **Scroll-Driven Top Bar:** The top bar now elegantly hides and reveals itself as you scroll through weather cards. This transition is accompanied by subtle haptic feedback and smooth slide-fade animations.
  * **Smart Collision Detection:** The app title now only hides when the Status Indicator (like "Calibration Needed") physically overlaps with it, maximizing the visibility of the app's identity on various screen sizes.

* **UI & Visual Polish:**
  * **Night Mode Tones:** Refined the night-time color palette for solar and weather charts to improve contrast and visual harmony in dark themes.
  * **Wind Iconography:** Updated the icons for "Gentle" and "Moderate" breezes to a new cloud-based design for better atmospheric representation.
  * **Card Layouts:** Improved the **Wind Direction Card** with more consistent spacing and a centered layout that adapts better to different screen widths.
  * **Scrim Animations:** Added a smooth, animated background scrim that transitions when the Status Sheet expands, providing better visual focus and depth.
  * **Transparent Aesthetics:** Refined the top bar transparency during scrolls for a more modern, edge-to-edge look.

* **Fixes & Stability:**
  * **Layout Safety:** Improved the internal layout engine (`DependentWidthLayout`) with null-safe measurements to prevent crashes on specific device configurations.
  * **Settings Management:** Temporarily disabled Top Bar settings/customization shortcuts in specific layouts to prepare for a major UI transition in the stable release.
  * **Metadata Handling:** Improved `PolicyManager` robustness by adding explicit handling for network timeouts and IO exceptions during metadata fetching.
  * **Type Safety:** Refined internal coroutine logic and generic type inference to prevent compile-time ambiguities and minor runtime memory leaks.
  * **Online Reconnect:** The app now intelligently detects when you transition from "Offline" to "Online" power modes, automatically triggering a weather data refresh to ensure your dashboard is up to date.
  * **Reactive Sensor Stabilization:** Replaced the fixed delay with a smart stabilization routine. The compass now declares itself "Ready" as soon as high sensor accuracy is detected, or falls back to a 4s timeout, making the startup feel much snappier.
  * **Enhanced FAB:** Increased the scroll threshold for the Floating Action Button, keeping it extended for longer while browsing to ensure quick access to key actions.

#### ⌚ Wear OS

* **New: Live Complication Engine:**
  * **Foreground Worker:** Replaced the legacy update logic with a dedicated `WearComplicationUpdateService`. This allows for true "Live Mode" updates for Compass and Altitude complications.
  * **Specialized Service:** Switched to the `specialUse` service type (API 34+) to reduce battery impact while maintaining high-frequency sensor updates.
  * **Permission Flow:** Introduced a dedicated **Live Complication Permission Screen** to properly handle notification permissions required for persistent background updates.
* **New: Wear Status Display:**
  * **Dedicated Layer:** Status and calibration icons have been moved to a new `WearStatusLayer`. This layer features improved touch targets and smoother animations for power, altitude, and sensor accuracy states.
* **Performance: "Silky Smooth" Optimization:**
  * **Bitmap Caching:** The `WearCompassDisplay` now separates static and dynamic layers. The compass dial and text are cached into GPU-accelerated bitmaps, significantly reducing CPU overhead and sustaining high FPS.
  * **Split-Flow Updates:** Separated azimuth (rotation) from other data. Rotation now updates at ~60Hz for fluid movement, while heavier data (Altitude, Location, Incline) is sampled every 250ms to save battery.
  * **Bubble Level Optimization:** The Flat Level screen now uses lambda-based providers for offsets, skipping full recompositions and reducing CPU usage during use.
* **Core & Battery:**
  * **Lifecycle Management:** Moved sensor control out of the `MainActivity` and into the navigation layer. Sensors now only activate when the relevant screen is visible, drastically reducing background battery drain.
  * **Tile Efficiency:** The Altitude Tile now caches user preferences and measurement units, eliminating blocking IO calls during tile requests for instant loading.
  * **Power Strategy:** Implemented dynamic screen wake-lock handling that adapts to your current **Power Strategy** and battery level.
* **Stability:**
  * **Metadata Handling:** Improved `PolicyManager` robustness by adding explicit handling for network timeouts and IO exceptions during metadata fetching.
  * **Type Safety:** Refined internal coroutine logic and generic type inference to prevent compile-time ambiguities and minor runtime memory leaks.


## Version 1.17.0 Beta 8
*(Released February 17, 2026)*

This beta expands our global reach with new languages, introduces a sophisticated Wind Analysis engine, and makes weather updates smarter for travelers.

#### 📱 Phone

* **New: Global Expansion:**
  * **New Languages:** Added full localization support for **Filipino (Tagalog)** and **Indonesian (Bahasa Indonesia)** across the entire app and Wear OS.
  * **Weather Insights:** All weather warnings, tips, and forecasts are now fully translated into these new languages.
* **New: Advanced Wind Analysis:**
  * **Wind Insight Card:** A new dedicated card breaks down wind conditions using the **Beaufort Scale** (e.g., "Light Breeze" vs. "Gale").
  * **Expressive Themes:** The wind card changes color dynamically based on intensity—from a calm blue for breezes to an intense purple/red for storms.
  * **Gust Detection:** The app now intelligently flags "Gusty" conditions when wind variance is high.
* **New: Smart Travel Updates:**
  * **Distance-Based Refresh:** The weather engine now checks your location. If you travel significantly (e.g., commute to another city), the app will trigger a weather update even if the data isn't "stale" yet, ensuring you always see local conditions.
* **Refinement:**
  * **Solar & Precip Logic:** Refactored the internal logic for Solar/UV and Precipitation into dedicated "Analyzers" for better accuracy and stability.
  * **Chart Visuals:** Tuned the precipitation chart bar width for a cleaner look and improved text wrapping on the Sun Path chart.
  * **Status Bar:** Added a specific status indicator for **"Calibrated with Barometer"** to confirm when altitude is derived from pressure data.
  * **Top Bar:** Simplified the logic to reduce clutter; "True North" status is now handled more gracefully.

#### ⌚ Wear OS

* **New: Global Expansion:**
  * **New Languages:** Added full localization support for **Filipino (Tagalog)** and **Indonesian (Bahasa Indonesia)** across the entire Wear OS app.

## Version 1.17.0 Beta 7
*(Released February 16, 2026)*

This beta introduces a massive expansion to the **Insight Engine** with over 15 new weather rules, adds critical cold-weather safety alerts, and polishes the app's visual feedback.

#### 📱 Phone

* **Update: Continuing Insight Engine 6.0:**
  * **Complex Conditions:** Added sophisticated new detection rules for:
    * **"Crisp Clarity":** (Cold + Low Humidity + High Visibility)
    * **"Heavy Air":** (Warm + Humid + Low Pressure)
    * **"Deceptive Sunshine":** (Sunny but very cold)
    * **"Oven/Sauna Effects":** Specific alerts for dry vs. humid extreme heat.
  * **Sleep Insights:** New **"Tropical Night"** and **"Dry Sleep"** alerts to help you prepare your bedroom environment.
  * **Home & Car:** Specific alerts for **Pipe Freezing**, **Windshield Frost**, **Black Ice**, **Tire Pressure Drops**, and **Battery Drain** risks during cold snaps.
  * **Lifestyle:** New suggestions for **"Indoor Cozy"** activities and **"Dry Skin"** care when the air is harsh.

* **UI: Visual Refinements:**
  * **Loading States:** The top bar now features a subtle **"Cloud Sync"** indicator when weather data is refreshing.
  * **Precipitation:** The precipitation chart now distinguishes between **Liquid** (Rain) and **Frozen** (Snow) totals, ensuring you know exactly how much of each to expect.
  * **Humidity:** The humidity chart now reserves space for top labels, preventing cut-off text on high values.
* **UX Improvements:**
  * **Smart Summaries:** The Precipitation Card now offers an expandable **"12-Hour Summary"** that analyzes upcoming rain/snow probabilities into a simple sentence (e.g., "Light rain starting in 20 min").
  * **Interactive Info:** Cards like Humidity and UV now flip/expand on tap to reveal deeper data (e.g., Dew Point vs. Temp) instead of just static text.
* **Refinement:**
  * **Temperature Units:** Unified temperature normalization across the entire app. All charts and gradients now perfectly respect your Fahrenheit/Celsius preference.

## Version 1.17.0 Beta 6
*(Released February 15, 2026)*

This update refines the visual language of our weather engine with snappier animations, smarter data summaries, and a new unified card system.

#### 📱 Phone

* **New: Expressive Info Cards:**
  * **Unified Design:** We've introduced `ExpressiveInfoCard`, a shared component that brings consistent, bouncy spring animations and "morphing" interactions to all detail cards (Humidity, UV, Forecast).
  * **Precipitation Summary:** A new **Precipitation Insight Card** analyzes the next 12 hours to give you a smart summary (e.g., "Light rain starting in 20 min") instead of just raw data.
* **Visual Polish:**
  * **Chart Aesthetics:** Hourly forecast animations are now faster and staggered for a "cascading" entry effect. The "Now" highlight is more subtle, using a transparent container instead of a border.
  * **Temperature Gradients:** The temperature range bar and weekly charts now share a unified color engine (`TemperatureChartDefaults`) that dynamically paints bars based on the exact temperature (hotter = warmer colors), respecting Dark Mode.
  * **Section Headers:** Added clear section headers to all detail panels (Wind, Humidity, Pressure, etc.) for better readability.
* **UX Improvements:**
  * **Transient Status:** The top bar status indicator now shows **"True North Enabled"** temporarily when toggled, then auto-hides.
  * **Smart Location:** The Detail Panels now display the **Location Name** and **Last Update Time** in the footer, so you always know how fresh the data is.
  * **Animation:** Replaced the slide-up animation in detail footers with a smoother **Crossfade + Scale** transition.
* **Fixes:**
  * **Night Mode:** UV and Solar cards now correctly switch to a "Night" theme (Moon icon, dark colors) when the sun is down, even if UV is zero.
  * **Precipitation Charts:** Fixed dashed line rendering and optimized label placement to prevent collisions.

## Version 1.17.0 Beta 5
*(Released February 14, 2026)*

This update focuses on **Meteorological Precision** and **Visual Polish**. We've introduced a new "Damp" comfort state, revamped the Humidity card, and refined the app's animations.

#### 📱 Phone

* **New: Advanced Humidity Insights:**
  * **"Damp" Comfort Level:** The app now correctly identifies cold, high-humidity conditions (Cold + High RH) as **"Damp"** instead of "Sticky," complete with a new Teal color theme.
  * **Dew Point Integration:** The Humidity Comfort card has been completely rebuilt to use **Dew Point** calculations for a more accurate representation of how the air actually feels.
  * **Interactive Details:** Tap the humidity card to see a breakdown of Relative Humidity vs. Dew Point and temperature.
* **New: Status & Layout Polish:**
  * **Animated Status Sheet:** The expanded layout (on tablets/foldables) now features a fully animated **Status Sheet** that slides down gracefully, with synchronized corner radius animations.
  * **Top Bar Indicators:** Status indicators in the top bar now use smoother **Fade & Scale** animations instead of sliding, feeling much snappier.
* **UI: Weather Visuals:**
  * **Temperature Range:** The current weather card now features a redesigned **Temperature Bar** with a visual "thumb" indicating exactly where the current temp sits between the daily Low and High.
  * **Precipitation Metrics:** The precipitation status now displays exact quantities (e.g., "1.2 mm") alongside probability when available.
  * **Dynamic Icons:** Updated precipitation icons to use specific "Cookie" shapes (4-sided, 7-sided, 9-sided) based on intensity and type (Rain vs. Snow/Hail).
* **Fix:**
  * **Chart Labels:** Cloud cover charts now intelligently pin labels to the top for high values (90%+) to prevent them from being cut off or overlapping.
  * **Navigation:** Fixed an issue where the settings click handler wasn't propagating correctly in some layouts.
* **Localization:**
  * **i18n:** Added comprehensive translations for all new weather insights (Wet Bulb, Mold Risk, Frostbite, etc.) and UI labels.
* **Refinement:**
  * **Adaptive Layout:** The compass display now uses a `BoxWithConstraints` to ensure perfect centering and sizing on all watch face shapes, preventing clipping on smaller screens.


## Version 1.17.0 Beta 4
*(Released February 13, 2026)*

This update introduces "Deceptive Weather" detection to keep you safe from the sun, unifies the interactive chart experience with a robust new rendering engine, and refines the app's color harmony.

#### 📱 Phone

* **New: Solar Exposure Smart Card:**
  * **Time-to-Burn:** A new intelligent badge calculates your estimated safe exposure time in minutes based on the current UV Index.
  * **Deceptive Weather:** The app now detects and warns you about **"Deceptive Coolness"** (high UV + wind/clouds) or **"Hidden Intensity"**, ensuring you don't get burned when it feels cool outside.
  * **Interactive Details:** Tap the solar card to reveal a beautiful, animated breakdown of why the risk is high (e.g., "Sweat Risk," "Rapid Burn").
* **New: Chart Engine 2.0:**
  * **Collision Avoidance:** We've rewritten the label renderer. Data points now intelligently shift to avoid overlapping with each other or the chart edges, ensuring perfect readability.
  * **Day/Night Axis:** The time axis on charts now features visual Sun and Moon icons to clearly mark day and night cycles.
  * **Unified Scrubbing:** All charts (Wind, Rain, UV, etc.) now share a unified touch-scrubbing engine with consistent haptic feedback and dashed indicator lines.
* **UI: Expressive Theme Engine:**
  * **Harmonious Colors:** Refactored all chart and card themes to use a new **Material 3 Expressive** palette engine. Colors are now generated using tonal pairs and semantic logic, ensuring perfect contrast and harmony between light and dark modes.
  * **Dynamic Layouts:** The "Contextual Card Pager" and "Insight Cards" now use a smarter layout engine that adapts text size, icon shapes, and spacing based on the available content.
  * **Material Shapes:** Forecast icons now sit on expressive Material 3 shapes, replacing old animations with a cleaner, more modern look.
* **Refinement:**
  * **Flow Legends:** Chart legends now use a "Flow" layout, wrapping gracefully on smaller screens without cutting off text.
  * **Precipitation Logic:** Refined the "Rain Starting Soon" logic to be more accurate, filtering out low-probability "phantom" rain events.
* **Core:** Inherited a critical shared fix for **Magnetic Accuracy**. The compass now intelligently prefers the Rotation Vector sensor over raw magnetic field updates when available, resulting in a much more stable needle.

#### ⌚ Wear OS

* **Core:** Inherited a critical shared fix for **Magnetic Accuracy**. The compass now intelligently prefers the Rotation Vector sensor over raw magnetic field updates when available, resulting in a much more stable needle on devices.

## Version 1.17.0 Beta 3
*(Released February 12, 2026)*

This update introduces the **Interactive Status Hub**, significantly refines the **Weather & Forecast** visuals with new animations, and hardens the billing system against network errors.

#### 📱 Phone

* **New: Interactive Status Hub:**
  * **Smart Sheet:** Tapping a status indicator (like "Calibration Needed" or "True North") now expands a **Status Sheet**. This gives you context, quick actions (e.g., "Disable True North"), and details without leaving the compass screen.
  * **Fluid Animations:** The top bar now morphs smoothly into the status sheet with spring-based animations, changing color and padding dynamically.
  * **True North Control:** You can now toggle "True North" off directly from the status indicator if you prefer Magnetic North.
* **New: Interactive Forecasts:**
  * **Live Highlight Cards:** The forecast card is now interactive. Tap it to toggle between a general summary ("Rain starts soon") and exact timing ("Rain in 2h 15m").
  * **New Weather Types:** Added distinct visual support for **Hail** and **Ice**, complete with specific icons and color themes.
  * **Lively Animations:** Weather icons now feature distinct motion types—Rain **bounces**, Snow **sways**, and Wind **glides**, making the dashboard feel alive.
* **New: Smart Altitude Calibration:**
  * **Modern UI:** Completely redesigned the Altitude Calibration dialog with a dedicated "Last Updated" timestamp and relative time text (e.g., "Updated 5 min ago").
  * **Smart Logic:** The app now prevents redundant calibration requests if the altitude data is already fresh (Smart Recalibration).
* **UI/UX Polish:**
  * **Expressive Lists:** Detail panels (Wind, Pressure, etc.) now use a unified **"Detail List"** design with grouped rounded corners and better hierarchy.
  * **Locale-Aware Dates:** The date header now respects your device's specific grammar rules (e.g., correctly formatting "10 de febrero" for Spanish/Portuguese).
  * **Visuals:** Updated gradients for Snow and Storm themes to improve text contrast.
* **Fixes & Core:**
  * **Billing Reliability:** Fixed a critical issue where the app might temporarily "forget" your Plus status if the Play Store query failed due to no internet. It now strictly preserves your premium state on errors.
  * **Localization:** Fixed an issue where Arabic text was appearing in the German translation.
 
## Version 1.17.0 Beta 2
*(Released February 11, 2026)*

This update brings the **Expressive Design** system to life with dynamic fonts that react to the weather, a smarter status bar, and beautiful new moon phase visuals.

#### 📱 Phone

* **New: Smart Status Bar:**
  * **Interactive Indicator:** The top bar now features an expandable status pill. It intelligently surfaces critical info like **Calibration Needed**, **Power Saving**, or **Altitude Status** without cluttering the screen.
  * **Auto-Hide:** The app title gracefully fades out when status messages need to be shown, ensuring zero overlap.
  * **Animations:** Status changes now use snappy spring animations for a fluid feel.
* **New: Expressive Weather UI:**
  * **Dynamic Typography:** We've introduced a new font engine. The font weight and width now **animate based on the temperature**—hotter weather uses heavier, expanded fonts, while cooler temps use lighter, condensed styles.
  * **Moon Phase Visuals:** Added a complete set of vector-based Moon Phase icons. The moon card now features a "shape morphing" animation that clips the container to match the current phase.
  * **Temperature Range Bar:** The current weather card now displays a visual Min/Max bar with a pip indicating exactly where the current temperature sits in the daily range.
* **Refinement: Charts & Details:**
  * **Unified Chart Engine:** All charts (Temperature, Humidity, Pressure, etc.) now share a robust rendering engine with smoother Bezier curves and improved touch scrubbing.
  * **Visual Polish:** Updated all detail cards with rounded corners (28dp), improved padding, and clearer hierarchy.
  * **Sun Path:** Corrected the sun positioning math and added a day/night arc visual to better represent the solar cycle.
* **Core:**
  * **Font Families:** Implemented "Expanded" and "Condensed" Roboto Flex families to support the new expressive UI.
  * **Accessibility:** Added clear content descriptions to all top bar actions for better screen reader support.

## Version 1.17.0 Beta 1
*(Released February 10, 2026)*

This major update introduces the **Expressive Weather Engine**, featuring fully interactive charts, fluid animations, and **Insight Engine 6.0**.

#### 📱 Phone

* **New: Interactive Charts:**
  * **Touch Scrubbing:** You can now touch and drag across **ALL** weather charts (Temperature, Precipitation, Wind, UV, Humidity, etc.) to view precise hourly data.
  * **Haptic Feedback:** Feel the data points as you scrub through forecasts with satisfying haptic ticks.
  * **Fluid Animations:** Charts now animate in smoothly with custom Bezier curves, gradient fills, and dynamic scaling.
* **New: Expressive Weather UI:**
  * **Animated Icons:** Weather icons now react to conditions—sun icons float gently, rain falls, and storm icons flash.
  * **Dynamic Cards:** The "Current Conditions" and "Wind Direction" cards now feature entrance animations, reactive scaling on touch, and improved layouts.
  * **Visual Polish:** Redesigned the UV Risk card with a color-changing gauge, added a "Day/Night" band to visibility charts, and switched to rounded "Pill" visuals for hourly forecasts.
* **New: Insight Engine 6.0:**
  * **Physiological Alerts:** New warnings for **Wet-Bulb Temperature** (extreme heat risk) and **Wind Chill** (frostbite risk).
  * **Pet Safety:** Alerts for "Pavement Heat" to protect your pets' paws on hot days.
  * **Safety:** Added hydroplaning risk alerts during heavy rain.
  * **Localization:** Moon Phase insights are now fully localized.
* **New: Restore Purchases UI:**
  * Replaced the old "restore" toast with a modern **Bottom Sheet** that clearly shows loading, success, or error states with helpful troubleshooting tips.
* **Refinement:**
  * **Performance:** Charts now use native text rendering (`TextMeasurer`) for better performance and accessibility.
  * **Moon & Sun:** Polished the Moon Phase and Sun Path charts with smoother arcs, better labels, and a cleaner design.


## Version 1.16.0
*(Released February 9, 2026)*

This massive update introduces a sophisticated **Adaptive Power System** that intelligently manages battery life by detecting your context (Normal, Low Power, Offline, or Offline Low Power). We've also added rich **Meteorological Insights**, a dedicated **Altitude Tile** for Wear OS, and a complete visual overhaul with our new **Expressive UI** engine.

#### 📱 Phone

* **New: Adaptive Power System:** The app now automatically detects your environment to optimize performance. It dynamically adjusts sensor sampling rates (Game vs. UI speed), pauses background updates, and manages network usage based on four distinct states: **Normal**, **Low Power**, **Offline**, and **Offline Low Power**.
* **New: Power Management Settings:** A new settings section allows you to customize how the app handles power, including options to **Override System Battery Saver**, disable animations to save energy, and **Force Pure Black (AMOLED)** mode.
* **New: Advanced Weather Insights:** The Insight Engine now detects and alerts you about complex conditions including **Dew Point**, **Fog**, **Frost**, **Icy Roads**, **Static Electricity**, **Frizz Risk**, and **Hydration** needs.
* **New: Expressive UI & Motion:** We've introduced "Expressive Interactive Cards" across the app. Weather and Location cards now feature reactive scaling, haptic feedback, and fluid physics.
* **New: Beta & Build Badges:** For our community testers, the app now visually identifies the build type with specific badges for **Alpha**, **Canary**, **Dev**, **Release Candidate (RC)**, and **Beta** versions directly in the settings.
* **New: Location State Intelligence:** The app now gracefully handles "GPS Disabled" and "Permission Missing" scenarios with specific banners, and introduces a **Waiting for Location** state to prevent UI confusion.
* **New: Purchase Architecture:** A completely rebuilt **Restore Purchases** flow provides clear status feedback (Loading, Success, Error) and displays **Discount & Original Price** info for lifetime plans.
* **New: Weather Skeleton Loading:** A new shimmering skeleton screen provides a smoother visual experience while fetching weather data.
* **New:** Added a **Calibration Hint** icon to the compass dial that appears specifically when sensor accuracy drops, prompting a recalibration.
* **Improvement:** The "What's New" screen now features the new **Animated Shape Button** for a cohesive design language.
* **Improvement:** Refined the **Compass Rotation** logic to use monotonic cumulative values, preventing animation glitches during 360° turns.

#### ⌚ Wear OS

* **New: Altitude Tile:** A brand new Tile features a segmented circular progress indicator, giving you quick access to your altitude without opening the app.
* **New: Altitude Complication:** You can now add a live altitude data provider to your favorite watch faces.
* **New: Session-Based Altitude:** The altimeter now uses a "Session Reference," allowing for immediate pressure-based relative altitude updates without waiting for a slow GPS lock.
* **New: Wearable Power Settings:** Full power management controls are now available on your wrist, allowing you to toggle animations and force dark themes to extend watch battery life.
* **Improvement:** The app startup flow now intelligently waits for **Rotation Readiness**, preventing the splash screen from appearing distorted on valid start.
* **Improvement:** Optimized **Location Intervals** specifically for Wear OS devices to balance tracking precision with battery drain.

## Version 1.16.0 Release Candidate 2
*(Released February 6, 2026)*

This update refines the subscription management experience with a new "Restore Purchases" interface and adds final UI polishes before the stable release.

#### 📱 Phone

* **New: Restore Purchases Interface:**
  * **Interactive Flow:** Replaced the old "toast" messages with a dedicated **Restore Bottom Sheet**. You can now visually track the restoration process (Connecting -> Searching -> Result).
  * **Clear Feedback:** The app now clearly communicates if purchases were successfully restored, if none were found, or if a connection error occurred, complete with troubleshooting tips.
* **UI: Visual Consistency:**
  * **What's New:** The "What's New" screen now uses the signature **Animated Shape Button** for the "Continue" action, matching the rest of the app's design language.
  * **Adaptive Community Card:** The Community Action card now intelligently hides the arrow icon on narrow screens (under 360dp) to prevent text truncation and layout issues.
  * **RC Badge:** The settings screen now correctly identifies and displays a **"Release Candidate"** badge for RC builds.
* **Under the Hood:**
  * **Billing Stability:** Improved the internal billing query logic (`queryPurchases`) to return explicit success flags, ensuring more reliable subscription status updates.

#### ⌚ Wear OS

* **Stability:**
  * **Billing Core:** Inherited improvements to the shared billing engine for more reliable subscription status checks on the watch.


## Version 1.16.0 Release Candidate 1
*(Released February 5, 2026)*

This release candidate finalizes the Altitude features on Wear OS, optimizes power consumption strategies, and significantly expands language support.

#### 📱 Phone

* **New: Global Expansion:**
  * **New Languages:** Added full localization support for **Dutch (Nederlands)**, **Portuguese (Portugal)**, **Swedish (Svenska)**, and **Traditional Chinese (繁體中文)**.
  * **Smart Insights:** "Smart Insights" and widget descriptions are now fully translated across all supported languages.
* **Performance: Power Strategy Tuning:**
  * Refined sensor sampling rates for **Normal** and **Low Power** modes. The app now balances responsiveness and battery usage more effectively by adjusting sensor delays dynamically.
* **UI: Settings Cleanup:**
  * Simplified the **Power Settings** screen for better clarity.
  * **Fix:** Corrected pluralization rules for rain duration insights in Czech.

#### ⌚ Wear OS

* **New: Smart Altitude Complication:**
  * **Battery Saver:** The Altitude complication has been re-architected to use **Barometric Pressure** (relative to your session) instead of constant GPS checks. This significantly reduces battery drain on your watch face while keeping data fresh.
  * **Instant Init:** The altitude session now initializes immediately upon app launch or resume, ensuring the complication shows data as soon as the sensors are ready.
* **Refinement: Power & Animations:**
  * **Animation Handling:** We've streamlined the Low Power experience. The manual toggle to "Disable Animations" has been removed; the app now intelligently handles animations to ensure smoothness without compromising battery life.
  * **Localization:** Added full translations for Altitude tiles, calibration prompts, and power settings.


## Version 1.16.0 Beta 4
*(Released February 1, 2026)*

This beta expands the **Insight Engine** with lifestyle-focused alerts, introduces a modern **"Upgrade to Plus"** experience, and refines navigation throughout the app.

#### 📱 Phone

* **New: Intelligent Power Management:**
  * **Custom Strategies:** A new "Power" settings screen allows you to customize how the app behaves. Choose between **Normal**, **Low Power** (disables animations, reduces GPS usage), or **Offline** modes.
  * **Offline Low Power:** A dedicated mode for extreme battery saving. It completely cuts network access, forces a dark AMOLED theme, and pauses background updates.
  * **Smart Adaptation:** The app now automatically detects when your system enters "Battery Saver" mode and gracefully degrades visuals (disabling blurs, ripples, and reducing frame rates) to extend runtime.
* **New: Advanced Weather Insights:**
  * **Meteorological Alerts:** Added deep insights for **Dew Point** comfort, **Fog/Frost** warnings, **Icy Road** risks, and **Pressure Changes** (barometer trends).
  * **Lifestyle Tips:** New suggestions for **Hydration** (based on humidity/temp), **Hair Frizz** forecasts, and **Running Conditions**.
  * **Vivid Skies:** The app now predicts vivid sunsets or sunrises based on cloud cover and atmospheric conditions.
* **New: Beta Experience:**
  * **Beta Badge:** A dynamic badge now appears in settings for users on Alpha/Beta/RC builds, with a direct link to the community.
  * **Smart Join:** The "Join Beta" option is now intelligently hidden if you are already running a pre-release version.
* **UI/UX Refinements:**
  * **Upgrade Dialog:** Redesigned the "Upgrade to Plus" prompt with Expressive Material 3 styling, better typography, and smoother animations.
  * **Related Settings:** Added quick navigation links at the bottom of settings pages (e.g., jumping from "Display" to "Customization") for faster access.
  * **Shimmer Effects:** The "Plus Required" placeholders now feature a premium branded shimmer animation.
* **Fix:**
  * **Regional Formats:** Added a dedicated confirmation dialog when disabling regional formats to prevent accidental changes.
  * **Optimization:** Weather insights are now strictly generated only for Plus users, saving processing power for free users.

#### ⌚ Wear OS

* **New: Power Settings:**
  * **Watch-Specific Control:** You can now toggle "Always Low Power" directly on the watch to extend battery life during long hikes.
  * **Force AMOLED:** A new option to force a pure black theme on the watch, regardless of the system setting, for maximum OLED efficiency.
* **Visuals:** The compass animation on the watch now respects the power strategy, disabling resource-intensive spring animations when battery is low.

## Version 1.16.0 Beta 3
*(Released January 23, 2026)*

This beta refines the purchase experience with clearer pricing transparency and smoothes out sensor interactions for a buttery-smooth compass.

#### 📱 Phone

* **New: Transparent Pricing:**
  * **Discount Clarity:** The purchase screen now explicitly shows the original price and the calculated discount percentage for all plans, making savings transparent.
  * **Lifetime Value:** A smart new indicator calculates exactly how many months of a subscription equal the one-time Lifetime price, helping you make the best choice.
  * **Promo Animations:** The Lifetime button now cycles between its price and the "X months equivalent" text with a slick spring animation.
* **New: Expressive Cards:**
  * **Interactive Motion:** We've unified all dashboard cards (Weather, Location, Wind) to use a new `ExpressiveInteractiveCard`. They now scale and elevate responsively on touch, providing satisfying tactile feedback.
* **Performance & Fixes:**
  * **Butter-Smooth Compass:** Completely rewrote the compass rotation logic. It now uses a cumulative rotation engine that eliminates "stutter" or freezing on devices with high-frequency sensors (120Hz+).
  * **Sensor Stability:** Improved validity checks for sensor data to prevent NaN (Not-a-Number) crashes and tuned the low-pass filter for a more stable needle.
  * **Location Flexibility:** The background service can now start with just **Coarse Location** permissions, improving compatibility for users who prefer approximate location access.
  * **Optimization:** Weather cards now intelligently skip UI updates if the data hasn't changed, reducing battery drain.


## Version 1.16.0 Beta 2
*(Released January 22, 2026)*

This beta focuses on **Location Reliability** and expanding the **Wear OS Ecosystem**. We've hardened the GPS logic against errors, added visual polish to weather loading, and introduced powerful new ways to view Altitude on your watch.

#### 📱 Phone

* **New: Robust Location Engine:**
  * **Smart Tracking:** The app now dynamically manages location updates based on GPS availability, significantly improving battery life and recovery from signal loss.
  * **Clearer Status:** Added specific states for **"Waiting for Location"** and **"GPS Disabled"**, complete with helpful banners to guide you if permissions or sensors are off.
* **New: Weather Loading State:** Gone are the spinning circles. The weather section now features a modern **Shimmer Skeleton** animation while loading data, providing a smoother visual experience.
* **New: Calibration Hint:** A new warning icon will appear on the compass dial if the magnetic sensor accuracy drops, allowing you to tap and recalibrate instantly.
* **Settings Organization:** The **"Show Status Icons"** toggle has been moved to the *Display & Units* section to better group visual customization options.
* **Fix:** Resolved an issue where billing error handling could trigger redundant state updates.

#### ⌚ Wear OS

* **New: Altitude Tile:**
  * **Vertical Context:** A brand-new Tile dedicated to Altitude! It displays your current elevation with a dynamic **Progress Indicator** that adapts to your metrics (Feet/Meters).
  * **Smart Caching:** Optimized to load instantly without blocking the main thread.
* **New: Altitude Complication:** You can now add a live **Altitude Data** complication directly to your favorite watch face.
* **Performance:**
  * **Wear-Optimized GPS:** Location update intervals have been specifically tuned for Wear OS to balance accuracy with the smaller battery capacity of watches.
  * **Rotation Readiness:** The app now intelligently waits for the rotation vector sensor to initialize before dismissing the splash screen, preventing "jumpy" initial headings.
* **Visual Polish:**
  * Updated preview images for Compass and Altitude tiles in the phone companion app.
  * Refined padding and layouts for the **Calibration** and **Status** screens for better readability on round screens.
* **New: Calibration Hint:** A new warning icon will appear on the compass dial if the magnetic sensor accuracy drops, allowing you to tap and recalibrate instantly.

## Version 1.16.0 Beta 1
*(Released January 18, 2026)*

This beta introduces a richer widget experience, deeper personalization for insights, and significant UI polish across the app.

#### 📱 Phone

* **New: Rich Widget Pinning:**
  * **Preview Cards:** Completely redesigned the widget pinning screen. You can now browse a horizontal carousel of rich preview cards that show exactly how each widget (Compass, Altitude, Clock, etc.) will look before pinning it.
  * **Smart Adaptation:** The "Plus Required" view on widgets now intelligently hides itself on small layouts to prevent clutter.
* **New: Insight Engine 5.0:**
  * **Smarter Suggestions:** The insight engine has been upgraded to v5.0, offering smarter, context-aware tips for **Safety, Health, Commute, Photography, and Lifestyle**.
  * **New Insights:** Added specific alerts for **Sun Glare** (during driving/low sun), **Clothing Recommendations** based on real-feel temp, and **Moon Phase Visibility** for photographers.
  * **Category Filtering:** You can now customize exactly which types of insights you want to see via a new "Insight Categories" settings screen.
* **New: Expressive UI:**
  * **Info Banners:** Permission and info banners now use an expressive Material 3 design with animated scaling on press and distinct icon badges.
  * **Dynamic Layouts:** The "Dynamic Cards" section now features a synchronized layout engine that ensures contextual cards perfectly match the width of the grid above them.
  * **Lifetime Offer:** Redesigned the Lifetime Upgrade offer with a high-contrast button and streamlined benefits view.
* **New: License Management:**
  * **Interactive Cards:** The License Card is now flippable and interactive. Free users see a clear "Upgrade" action, while Plus users get direct access to manage their subscription.
* **Fix:** Improved the reliability of stopping background sensor services to comply with strict Android foreground service policies.
* **Localization:**
  * **New Language:** Added full support for **Czech (Čeština)** across the entire app.

#### ⌚ Wear OS
* **Localization:**
  * **New Language:** Added full support for **Czech (Čeština)** across the entire app.

## Version 1.15.3
*(Released January 16, 2026)*

This update focuses on **Visual Fluidity** and **UI Refinements**. We've tuned the compass rendering engine to handle high-performance sensors flawlessly.

#### 📱 Phone
* **Fix: Silky Smooth Animation:** We resolved an issue where the compass needle could appear "jittery" or stuck on devices with high-frequency sensors (60Hz+). The needle movement is now fluid and responsive, regardless of your device's sensor speed.
* **UI: Layout Polish:**
  * **Feature Carousel:** Refined layout calculations for the "What's New" carousel and grid items to ensure perfect alignment on all screen sizes and densities.
  * **Purchase Screen:** The purchase footer now uses a responsive flow layout, improving how buttons are arranged on smaller screens or when using large fonts.
  * **Visuals:** Updated colors on the Premium Benefit cards for better contrast and consistency with the system theme.
* **Fix: RTL Support:** Icons in the Policy update dialogs now correctly mirror for Right-To-Left languages (e.g., Arabic, Hebrew).

#### ⌚ Wear OS
* **UI: Modern Policy Dialog:** The Terms & Privacy dialog has been completely redesigned to match the latest Wear OS standards. It now features a prominent header icon, improved typography, and large, accessible action chips.

## Version 1.15.2
*(Released January 10, 2026)*

This update focuses on compliance, stability, and refining the purchase experience for all user tiers.

#### 📱 Phone
* **New: Policy Management:** Implemented a transparent **Policy Update Dialog**. Users will now be notified when Terms of Service or Privacy Policies change, with direct links to review them within the app settings and About screen.
* **UI: Lifetime Card Redesign:** The "Lifetime Upgrade" card has been redesigned with a modern gradient background and improved typography to better highlight the premium offering.
* **UI: Smart Purchase Footer:** The purchase sticky footer is now context-aware, correctly differentiating between **Plus**, **Legacy**, and **Subscriber** users to show only relevant upgrade options.
* **Fix: Widget Stability:** Added robust error handling to the `SensorService` to prevent crashes when updating Glance widgets that may have been removed or are temporarily unavailable.

#### ⌚ Wear OS
* **New: Policy Integration:** The Wear OS app now includes the **Policy Update Dialog**, ensuring legal compliance and transparency directly on the wrist.
* **i18n:** Added localized strings for "Terms of Use" across all supported languages.


## Version 1.15.1
*(Released January 6, 2026)*

Welcome to 2026! This release introduces a highly requested accessibility feature and visual refinements.

#### 📱 Phone
* **New: Night Vision Theme:** A new, high-contrast **"Red Light"** theme is now available for **FREE** to all users. This theme preserves night vision by using red tones for dark modes.
* **Visuals:** Refreshed the color palettes for **Orange (Sunset)** and **Brown (Earth)** themes, making them more vibrant and natural.
* **Fix: Theme Logic:** Fixed an issue where free users could unintentionally select paid themes. Logic for "System" and "Night Vision" (Free) vs. Paid themes is now strictly enforced.
* **Fix: Haptics Guard:** Ensured that Mechanical Haptics settings are correctly locked behind the Plus subscription.
* **New:** Added full Russian translations for the "What's New" section.
* **Update:** Localized "Night Vision" strings across all supported languages.
* 
#### ⌚ Wear OS
* **New: Night Vision:** The "Red Light" theme is also available on Wear OS, perfect for maintaining low-light visibility during night hikes.
* * **Visuals:** Refreshed the color palettes for **Orange (Sunset)** and **Brown (Earth)** themes, making them more vibrant and natural.
* **UI: Compass Readability:** Added a bold **'N'** label to the North mark (0°) on the compass dial for faster orientation.

## Version 1.15.0
*(Released January 2, 2026)*

Welcome to **Pixel Compass 1.15**! This major update focuses on **Performance**, **Professional Tools**, and **Ecosystem Synergy**. We've completely overhauled the calibration experience, introduced NATO Mils for pros, made the app significantly faster, and brought your Phone and Watch closer together.

#### 🚀 Performance & Stability
* **Baseline Profiles:** We’ve optimized the app's core code. Startup times are now **26.5% faster** on Phone and **19.2% faster** on Watch.
* **Under the Hood:** A complete migration to **Timber** logging and refined sensor logic ensures better stability and battery life across the board.

#### 📱 Phone
* **New: Mechanical Haptics (Plus):** Feel the direction. This feature simulates the physical sensation of mechanical gears engaging as the compass dial rotates.
* **New: Professional Tools:**
  * **NATO Mils:** You can now switch the azimuth display unit to **6400 Mils** for professional/military use.
  * **Imperial Altitude:** Manual altitude input and display now supports **Feet (ft)**.
  * **Arrow Customization:** Choose between a single needle or a double arrow, and toggle between Cardinal Letters or Degree markers on the ring.
* **New: Compass Widget 2.0:**
  * **Rotation Modes:** Configure your widget to use a **Rotating Dial** (Classic) or **Fixed North-Up** (Needle moves).
  * **Visual Polish:** Refined designs for "Style" variants and dynamic bitmap generation.
* **New: Advanced Calibration UI:** A completely rebuilt calibration experience featuring a dynamic "figure-8" morphing animation, haptic feedback, and smart sensor accuracy detection.
* **New: Smart Notifications:** The foreground service notification now displays live **Temperature**, **Weather Conditions**, and **UV Index**.
* **New: Ecosystem & Web:**
  * **Deep Links:** Smarter links (e.g., `pixelcompass://`) allow for seamless navigation.
  * **Web Portal:** Access our new premium web portal at `apps.fertwbr.com` with verification.
* **Weather UI Overhaul:** Redesigned Astronomy charts, clearer Precipitation "Zero States," and localized Wind Direction labels.

#### ⌚ Wear OS
* **New: 60fps Experience:** The compass now uses dual-layer caching to render at a buttery smooth **60 frames per second**.
* **New: Settings Overhaul:** A reorganized menu with dedicated dialogs for "True North," "Advanced Data," and "Invert Compass."
* **New: Remote Interactions:** Trigger actions on your phone directly from your watch (e.g., open Privacy Policy, Buy Plus).
* **New: About Screen:** A complete visual redesign with quick actions to rate the app or send feedback.
* **Improvement:** The **Compass Tile** now uses smart throttling to save battery while keeping data fresh.


## Version 1.15.0 Release Candidate 1
*(Released December 29, 2025*

This is the final step before the public release. We have consolidated all features from the beta cycle, polished the UI, and finalized translations.

#### 📱 Phone
* **Final Polish:** Refined the **Compass Widget**
* **Localization:** Finalized translations for all new features (Calibration UI, Widget Config, and Deep Links) across all 15+ supported languages.
* **UI Polish:** Adjusted scale factors and padding for **PILL** and **ARCH** widget shapes to ensure perfect visual alignment.
* **Refactor:** Renamed all "Pro" UI references to "Plus" for consistency with the new branding.
* **Fix:** Improved Locale handling by using `Locale.Builder` with SIM Country ISO for more accurate region formatting.
* **Fix:** Refined the "Plus Required" view with improved icon hierarchy and padding.

#### ⌚ Wear OS
* **Localization:** Finalized translations for all new features (Calibration UI, Widget Config, and Deep Links) across all 15+ supported languages.

## Version 1.15.0 Beta 7
*(Released December 26, 2025)*

This update focuses exclusively on the **Compass Widget**, bringing a refreshed design to the "Style" variants and introducing new experimental configuration options.

#### 📱 Phone
* **New: Compass Widget Rotation (Beta):** We added a new configuration toggle for the Compass Widget. You can now choose between:
  * **Rotating Dial:** The entire compass rose rotates (Classic behavior).
  * **Fixed North-Up:** The rose stays fixed, and an indicator needle moves to show direction.
* **Visual Polish:** Updated the design for the "Style" versions of the Compass Widget to support dynamic bitmap generation.
* **Refinement:** Adjusted padding and layout for the **PILL** widget shape to ensure the new compass elements fit perfectly.
* **UI:** Added a "BETA" badge to experimental features in the widget configuration screen to clearly identify new capabilities being tested.

## Version 1.15.0 Beta 6
*(Released December 24, 2025)*

This update is dedicated to **Performance and Stability**. We have implemented Baseline Profiles across both platforms and optimized sensor usage to make the app significantly faster and more efficient.

#### 📱 Phone
* **Performance Boost:** Integrated **Startup Compilation Baseline Profiles**.
  * **The Verdict:** App startup time is now **26.5% faster**.
* **Fix:** Resolved a bug where the user-selected theme would delay applying for 2 seconds after the app opened.
* **Fix:** Addressed a potential crash in notifications when string resources were missing.
* **Fix:** Corrected an issue where the "Welcome to Plus" screen could enter a navigation loop.

#### ⌚ Wear OS
* **Performance Boost:** Implemented Baseline Profiles for the watch app, achieving a **19.2% improvement** in startup times.
* **Optimization:** Refactored the **Compass Tile**, introducing smart sensor throttling to reduce battery drain and system load while keeping the tile responsive.
* **Fix:** Solved an issue where tiles could cause performance hiccups by requesting data too aggressively.


## Version 1.15.0 Beta 5
*(Released December 22, 2025)*

This is a massive feature drop. We are introducing **Mechanical Haptics**, deeper Compass Customization, **Smart Notifications**, and a completely overhauled Weather UI.

#### 📱 Phone
* **New: Mechanical Haptics (Plus):** Feel the movement. This feature simulates the sensation of mechanical gears engaging as the compass dial rotates (note: increases battery usage).
* **New: Compass Customization:**
  * **Arrow Style:** Choose between a single needle or a double arrow.
  * **Indicator Format:** Toggle the compass ring between Cardinal Letters (N, S, E, W) or Degrees (0°, 90°, 180°).
* **New: App Shortcuts:** Long-press the app icon on your home screen to quickly access **Level**, **Settings**, or **Feedback**.
* **Weather UI Overhaul:**
  * **Precipitation:** Added a new "Zero State" visual for when no rain is expected.
  * **Astronomy:** Redesigned Sun Path and Moon Phase charts with distinct section headers.
  * **Wind:** Added localized wind direction labels to forecast charts.

## Version 1.15.0 Beta 4
*(Released December 20, 2025)*

This update focuses on **visual refinement and stability**. We have completely redesigned the Widget Debug experience, added smarter weather insights, and performed a major "under-the-hood" cleanup to improve app performance and logging.

#### 📱 Phone
* **New: Smart Notifications:** The foreground service notification has been upgraded. Instead of a generic "Sensor Active" message, Plus users now see live **Temperature**, **Weather Conditions**, and **UV Index** directly in the notification shade.
* **New: OSS Licenses Screen:** Added a dedicated screen in Settings to display Open Source Software licenses, ensuring proper attribution and compliance.
* **Improvement: Widget Debug UI:** A complete redesign of the Widget Debug info card. It now features a cleaner, modern layout with better empty states and organized info boxes.
* **Improvement: Wind Charts:** Added localized wind direction labels directly below the bars in the Wind Forecast Chart for easier reading.
* **Visual Polish:** Replaced standard buttons with **Animated Shape Buttons** across the app (Welcome, Error, and Subscription screens) for a more fluid and responsive feel.

#### ⚙️ Under the Hood
* **Performance:** We've replaced the internal logging system with **Timber**, improving error tracking and stability across both Phone and Watch.
* **Optimization:** Refactored the Compass Sensor logic to reduce battery usage and improve the smoothness of the needle movement (increased update granularity to 16ms).

## Version 1.15.0 Beta 3
*(Released December 18, 2025)*

This beta introduces a **brand-new Calibration experience** shared across both Phone and Watch, along with a massive overhaul of the Wear OS settings menu to make customization easier.

#### 📱 Phone
* **New: Advanced Calibration UI:** The calibration screen has been rebuilt from scratch. It now features:
  * **Morphing Animation:** A dynamic "figure-8" guide that changes shape based on your movement speed.
  * **Haptic Feedback:** Distinct vibration patterns now confirm when calibration succeeds or alert you if it times out.
  * **Smart Detection:** The app now checks sensor accuracy *before* prompting you to calibrate.
  * **Feedback:** Clear success/failure screens to let you know if the sensor is ready.
* **New: Imperial Altitude:** You can now manually input and view reference altitude in **Feet** (ft) as well as Meters. The app remembers your preference.

#### ⌚ Wear OS
* **New: Settings Overhaul:** We've reorganized the entire Settings menu. Critical options like **Unit Selection** (Imperial/Metric, Azimuth, GPS Format) are now at the top for quick access.
* **New: Dialog Settings:** The simple toggles for "True North", "Advanced Data", and "Invert Compass" have been upgraded to dedicated dialog screens that explain exactly what each feature does before you enable it.
* **Improvement: 60fps Performance:** The compass display now uses dual-layer caching. Static elements and dynamic elements (like the compass rose) are rendered separately, ensuring a buttery smooth 60fps experience.
* **Visual Polish:** The Compass Style selection screen now features improved pager animations and clearer "Applied" states.
* **New: Advanced Calibration UI:** The calibration screen has been rebuilt from scratch. It now features:
  * **Morphing Animation:** A dynamic "figure-8" guide that changes shape based on your movement speed.
  * **Haptic Feedback:** Distinct vibration patterns now confirm when calibration succeeds or alert you if it times out.
  * **Smart Detection:** The app now checks sensor accuracy *before* prompting you to calibrate.
  * **Feedback:** Clear success/failure screens to let you know if the sensor is ready.
* **New: Imperial Altitude:** You can now manually input and view reference altitude in **Feet** (ft) as well as Meters. The app remembers your preference.

## Version 1.15.0 Beta 2.1
*(Released December 16, 2025)*

This update finalizes the integration with our new web ecosystem and cleans up the project structure.

#### 🌐 Web & Infrastructure
* **New: Premium Web Portal:** We have replaced the old static documentation with a fully rebuilt, high-performance **React Portal** (`apps.fertwbr.com`).
* **Enhanced User Experience:** In-app links (Help, Privacy) now lead to a modern site featuring **Instant Navigation**, **Dynamic Material 3 Theming** (that matches the app's look), and **AI-Powered Translations** in 6 languages.
* **Cleanup: Repository Hygiene:** Removed legacy web assets (`docs/`, `website-content/`) from the app package. This reduces the project size and ensures you always see the most up-to-date documentation from the cloud.
#### 📱 Phone
* **New: App Link Verification:** Added intent filters for `apps.fertwbr.com`, enabling verified deep links that open directly in the app without browser redirection.
* **Refactor:** Unified URL handling logic with a new shared utility that generates consistent, theme-aware links for both Phone and Watch.

#### ⌚ Wear OS
* **Improvement: About Screen UI:** Further polished the "About" screen with a cleaner layout for version information and standardized button styles using tonal colors.
* **Improvement: Themed Links:** Action buttons now generate URLs that respect the user's active theme color, providing a seamless visual transition from Watch to Phone browser.

## Version 1.15.0 Beta 2
*(Released December 15, 2025)*

This beta improves the synergy between your Phone and Watch. We've introduced deep linking to allow smoother interactions between devices (like opening the purchase screen on your phone from your watch). We've added professional compass units and - for Wear OS users - a completely redesigned "About" screen.

#### 📱 Phone
* **New: Deep Link Support:** The app now handles intelligent links (e.g., `pixelcompass://open/buy`). This allows other apps (like our Watch app) to direct you to specific screens seamlessly.
* **Improvement: Smarter Feedback:** The feedback system now detects the source of the report. If you send feedback triggered from your Watch, we'll know, helping us debug wearable-specific issues faster.
* **New: Compass Unit Selection:** For professional use, you can now switch the azimuth display unit between **Degrees (360°)** and **NATO Mils (6400)** in the settings.
* **New: Remote Interactions:** You can now trigger actions on your connected phone directly from the watch, such as opening the "Plus" purchase screen or the privacy policy.
* **Improvement:** Added helpful descriptions to the GPS Format selection dialog.

#### ⌚ Wear OS
* **New: Compass Unit Selection:** For professional use, you can now switch the azimuth display unit between **Degrees (360°)** and **NATO Mils (6400)** in the settings.
* **New: Redesigned 'About' Screen:** A complete visual overhaul. It now features quick action buttons to Send Feedback, Rate the App, or Open the Companion App on your phone.
* **New: Remote Interactions:** You can now trigger actions on your connected phone directly from the watch, such as opening the privacy policy.


## Version 1.15.0 Beta 1
*(Released December 13, 2025)*

This update focuses on **harmonizing the design language** between **Pixel Compass** and **Pixel Pulse**. We've brought the refined UI elements and responsive layouts from Pixel Pulse into Compass to create a more unified and polished experience, particularly for plus screens.

#### 📱 Phone
* **New: Unified Plus Experience:** The "Welcome," "Plan Selection," and "Subscription Expired" screens have been completely redesigned to match the modern standards of Pixel Pulse. They now feature **responsive layouts** (perfect for Foldables/Tablets), feature carousels, and animated transitions.
* **Improvement: Adaptive Layouts:** The plus feature lists now use smart grids and split-views on larger screens, ensuring efficient use of space in both portrait and landscape modes.
* **Improvement: Smoother Navigation:** We've refactored the navigation logic for User Status and Upgrades to prevent "loops" and ensure the back button always takes you where you expect.
* **Improvement: Weather Error Handling:** The app now gracefully handles "Unsupported Location" errors from the Weather API, providing a clear message instead of a generic failure.
* **Visual Polish:** Updated the **AMOLED Theme** surface colors for better consistency and added dynamic status bar scrims to scrolling screens.
* **Localization:** Updated and refined translations for all Plus features, benefits, and backup flows across existing languages (German, French, Italian, Dutch, Spanish, Portuguese, Chinese, and English regions).


## Version 1.14.2
*(Released December 13, 2025)*

This update focuses on polishing the visual consistency of widget previews and ensuring robust background service handling on modern Android versions.

#### 📱 Phone
* **Improvement: Dynamic Widget Previews:** Widget previews now intelligently adapt their background color based on the selected shape and content type, ensuring better contrast and theme consistency.
* **Improvement: Clock Contrast:** Updated clock dial and hand colors to use high-contrast theme attributes, improving visibility on all backgrounds.
* **Improvement: Wallpaper Gradients:** Refined the gradient overlay on wallpaper previews for better text legibility and smoother color transitions based on your theme.

## Version 1.14.1
*(Released December 12, 2025)*

This is a maintenance release that addresses specific layout rendering issues for the Analog Clock widget on certain device configurations and improves localization coverage.

#### 📱 Phone
* **Fix: Android 14+ Compliance:** Removed the `DATA_SYNC` foreground service type to strictly adhere to Android 14 and 15 background policies, preventing potential crashes or restrictions.
* **Fix: Analog Clock Rendering:** Resolved an issue where the analog clock layout could render incorrectly on some devices by switching to native `RemoteViews` for improved performance and compatibility.
* **Fix: Transparent Clock Dials:** Added a transparent background layer to clock dial vectors to prevent rendering artifacts on certain launchers.

## Version 1.14.0
*(Released December 11, 2025)*

This major update brings the **Clock Widget** to life with deep customization, new digital styles, and a native engine for incredible battery efficiency. We've also completely redesigned the **Feedback** experience and overhauled the **Widget Configuration** screens.

For **Wear OS**, enjoy a massive visual upgrade with **9 new color themes** (including AMOLED Black) and an improved theme picker.

#### 📱 Phone
* **New: Ultimate Clock Widget Customization:** Make it yours! Choose from various face styles, hand designs, and tick marks. We've added new **Digital Layouts** for "Pill" and "Modern" shapes, and the Analog Clock has been rewritten to use native Android views for **maximum battery efficiency**.
* **New: Redesigned Feedback:** Sending feedback is now a seamless experience with a modern Expressive UI, **Draft Autosave** so you never lose your text, and Smart Guidance to help you write better reports.
* **New: Smart Wallpaper System:** The app is now smaller and smarter. Widget preview wallpapers are fetched dynamically from the cloud, and you can now download them directly to your gallery.
* **Improvement: Revamped Configuration:** The widget setup screens have been unified and polished for a consistent, smooth experience across all widget types.
* **Improvement: Regional Formats:** Widgets now fully respect your regional settings (Imperial/Metric, Pressure).
* **Stability:** Major refactor of background services for Android 14+ compliance and sensor stability.

#### ⌚ Wear OS
* **New: 9 New Color Themes:** Personalize your watch with a suite of new themes, including **AMOLED Black**, **Pixel Blue**, **Emerald**, **Sunset**, and more.
* **UI: Enhanced Theme Selector:** A redesigned theme picker with rich previews makes it easier to find your perfect look.
* **Improvement:** Added support for 10+ new regional locales and fixed issues with complication displays.

## Version 1.14.0 Beta 6
*(Released December 8, 2025)*

This beta brings a massive update to the Wear OS app with 9 new color themes and expanded regional support. On the phone, we've hardened the background service reliability and updated translations across the board.

#### 📱 Phone
* **Critical Fix: Service Stability:** We've completely refactored how the background sensor service starts. This resolves `ForegroundServiceStartNotAllowedException` crashes on Android 12+ and ensures monitoring restarts safely after system kills.
* **Localization:** Added and refined translations for the new Widget Configuration and Feedback screens in Arabic, Hindi, Japanese, Korean, Dutch, Polish, Russian, Swedish, and Thai.


#### ⌚ Wear OS
* **New: Expanded Color Themes:** You can now choose from 9 new color themes, including **AMOLED Black**, **Pixel Blue**, **Emerald**, **Sunset**, **Crimson**, and more.
* **UI: Enhanced Theme Selector:** The theme selection screen has been redesigned to show rich color previews and arcs, making it easier to pick your look.
* **Fix: Complication Support:** Fixed an issue with `RANGED_VALUE` complications to ensure the compass data displays correctly on all watch faces.
* **Fix: Onboarding State:** Improved the reliability of the onboarding flow to ensure it stays active until fully completed.
* **Localization:** Added 10 new regional locales (e.g., English AU/GB/IN, French CA, Portuguese PT) to better support regional formatting preferences.

## Version 1.14.0 Beta 5
*(Released December 5, 2025)*

This beta focuses on performance and visual polish. We've re-architected the Analog Clock widget under the hood for better battery efficiency and smoother rendering.

#### 📱 Phone
* **Performance: Native Analog Clock:** The Analog Clock widget has been rewritten to use native Android layouts (`RemoteViews`) instead of drawing bitmaps. This significantly reduces memory usage and improves battery life.
* **Visual Polish: Dynamic Backgrounds:** Widget shapes like "Cookie" and "Modern" now dynamically use your system's Primary color for their background, creating a more vibrant look.
* **Visual Polish: Refined Clock Hands:** The hour and minute hands have been redesigned with smoother shapes and better proportions.
* **Fix:** Added a transparent background layer to clock dials to prevent rendering artifacts on certain launchers.
* **Fix:** Removed the "Seconds Hand" option from previews to align with the new native layout limitations (seconds are not supported in native widget views to save battery).

## Version 1.14.0 Beta 4
*(Released December 3, 2025)*

This beta introduces a specialized digital clock layout for pill-shaped widgets and refines the widget configuration UI for better usability.

#### 📱 Phone
* **New: Pill Digital Clock Layout:** A specialized digital clock layout is now available for the "Pill" widget shape, featuring a stylish, skewed alignment for hours and minutes.
* **New: Modern Digital Clock:** The "Modern" and "Cookie" widget shapes now support a new, responsive digital clock layout that adapts to widget size.
* **Improvement: Widget Font Scaling:** Enhanced the font size calculation logic to ensure text fits perfectly within widget bounds, especially for pill shapes and compact layouts.
* **Improvement: Config UI Polish:** The widget configuration screen now intelligently limits the controls height on larger screens and features more rounded tabs.
* **Improvement: Clock Previews:** Widget previews now accurately reflect 12/24-hour system settings and use improved scaling logic for analog clocks.
* **Fix:** Corrected an issue where the clock or metric layout might not render correctly based on the widget content type.

## Version 1.14.0 Beta 3
*(Released December 1, 2025)*

This beta introduces deep customization and refines visual consistency for the **Clock Widget**.

#### 📱 Phone
* **New: Clock Widget Customization:** You can now fully personalize the Clock Widget! Choose from different face styles, hand styles, tick mark designs, and toggle the second hand visibility directly in the configuration screen.
* **New: Custom True North Icon:** Replaced the generic icon with a custom-designed vector asset for "True North" across the app (Navigation Bar, Detail Panels, Settings).
* **Improvement: Analog Clock Refinements:** The analog clock now uses a consistent red second hand for better visibility and improved scaling logic for a sharper look on all widget sizes.
* **Improvement: Widget Layouts:** Refined the "Arch" shape layout and simplified the Clock Widget by removing redundant city labels in wider layouts.
* **Improvement: Visual Polish:** Updated the clock scale factor and background image handling for a more balanced and aesthetically pleasing widget appearance.

## Version 1.14.0 Beta 2
*(Released November 26, 2025)*

This beta brings a massive under-the-hood refactor to the Widget Configuration screens and introduces a smarter, cloud-based wallpaper system to reduce app size.

#### 📱 Phone
* **New: Smart Wallpaper System:** We've significantly reduced the app size by removing local wallpaper assets. Wallpapers are now fetched dynamically with beautiful gradient fallbacks if loading fails. You can also now download these wallpapers directly to your gallery.
* **Improvement: Revamped Widget Configuration:** The setup screens for both 'Classic' and 'At a Glance' widgets have been completely rebuilt using a shared, modular architecture. This ensures a consistent look, smoother previews, and better performance across all widget types.
* **Improvement: Robust Image Loading:** Refactored the image loading logic across the entire app (Banners, Wallpapers, What's New) into a unified system for better caching and reliability.
* **Improvement: Localization:** Added and refined translations for the Feedback and Wallpaper features, with a specific focus on improving Portuguese support.
* **UI Polish:** Improved layout for compact widgets and refined the Feedback success screen buttons.

## Version 1.14.0 Beta 1.1
*(Released November 24, 2025)*

A quick patch to address specific compliance and localization issues found in Beta 1.

#### 📱 Phone
* **Fix: Foreground Service Compliance:** Updated the foreground service definition to explicitly include 'location', ensuring strict compliance with Android 14+ requirements for background location access.
* **Localization:** Added missing Portuguese strings for the new Feedback interface.

## Version 1.14.0 Beta 1
*(Released November 18, 2025)*

This beta introduces a completely redesigned Feedback experience with a modern Expressive UI and smart features like draft autosaving. We've also deepened the integration of Regional Formats into widgets and improved background reliability.

#### 📱 Phone
* **New: Redesigned Feedback Experience:** Sending feedback is now smoother than ever. The new **Material 3 Expressive** bottom sheet features:
    * **Draft Autosave:** Your message is saved automatically, so you never lose your progress if you close the sheet.
    * **Smart Guidance:** Dynamic, context-aware tips appear based on what you type to help you write better reports.
    * **Polished UI:** A cleaner layout with better input validation and distinct visual sections.
* **New: Regional Formats in Widgets:** Your Home Screen widgets now fully respect your "Regional Formats" settings, correctly displaying Imperial units and your preferred Pressure units.
* **Improvement: Robust Widget Updates:** We've hardened the background update logic (Worker) to handle Android 12+ restrictions and Android 14+ timeouts more gracefully, ensuring your widgets stay up to date.
* **Improvement: Live Time Card:** The Time card has been refactored to use live time data, ensuring even greater accuracy and reliability.
* **Fix: Sensor Stability:** Added safeguards to filter out invalid sensor data (NaN/Infinite values), preventing potential crashes during calibration or leveling.
* **Fix:** Added a safety dialog when disabling "Regional Formats" to prevent accidental unit overrides.

## Version 1.13.1
*(Released November 14, 2025)*

This update focuses on refining the user experience with smarter regional settings, more accurate location naming, and precise time synchronization.

#### 📱 Phone
* **New: Smarter Regional Formats:** The "Use Regional Formats" option is now much more intelligent. It automatically detects the correct units for Temperature, Distance, and Pressure based on your SIM card or system locale, removing the guesswork.
* **Improvement: Better Location Names:** We've improved the logic for formatting addresses from GPS coordinates. Location names in the app and widgets are now more concise and relevant, prioritizing your neighborhood and city.
* **fix: Precision Time Sync:** The Time card now synchronizes perfectly with your system clock, ensuring second-by-second accuracy without delays.
* **Fix: Card Style Selection:** Resolved an issue where Free users were unable to select "Legacy" card styles.

## Version 1.13.0
*(Released November 13, 2025)*

This release introduces a deeper level of personalization with **themes** and an **expanded color palette**. We've also completely redesigned the **"What's New" experience**, added powerful customization to the **"At a Glance" widget**, and expanded support to **Dutch**, **Swedish**, and **Traditional Chinese**.

#### 📱 Phone
* **New: AMOLED & Custom Themes:** Choose from a wide range of new color palettes (Emerald, Sunset, Purple, Crimson, and more) or switch to a dedicated **AMOLED** mode for pure black backgrounds.
* **New: "What's New" Redesign:** Stay informed with a completely rebuilt update screen featuring animated, expandable feature cards and a new split layout for tablets.
* **New: At a Glance - Dual Info Layout:** Introduced a new "Split" layout option for the widget, separating date and insights for better readability.
* **New: At a Glance - Insight Categories:** You can now filter exactly which types of insights (Weather, Sun, Moon, Alerts, etc.) appear in your widget.
* **New: Expanded Localization:** Added full support for **Dutch** 🇳🇱, **Swedish** 🇸🇪, and **Traditional Chinese** 🇹🇼. We also added regional variants for **English** (🇬🇧 🇦🇺 🇨🇦 🇮🇳) and **Canadian French** (🇨🇦).
* **New: Android 15+ Widget Previews:** Added dynamic previews for the "At a Glance" widget in the system widget picker on Android 15+.
* **Improvement: Sensor Stability:** Enhanced the Sensor Service lifecycle management to better handle background execution restrictions on Android 12+, preventing freezes.
* **Improvement: Responsive Config:** The widget configuration screen now adapts beautifully to landscape mode and larger screens.
* **Improvement:** Added robust checks to prevent invalid data (NaN values) from appearing in widgets.

## Version 1.13.0 Beta 3
*(Released November 12, 2025)*

This beta introduces a deeper level of theming with new AMOLED options and an expanded color palette. We've also refined the sensor service stability and improved widget reliability.

#### 📱 Phone
* **New: AMOLED Themes:** Added a dedicated "AMOLED" theme option. Selecting it automatically switches the app to a pure black dark mode for battery savings on OLED screens.
* **New: Expanded Color Palette:** Introduced a new app theme color selector with a wide range of options (Neutral, Pixel Blue, Emerald, Sunset, Purple, Crimson, Teal, Pink, Brown), each with custom light and dark schemes.
* **Improvement: Sensor Stability:** Enhanced the Sensor Service lifecycle management to better handle background execution restrictions on Android 12+, preventing crashes and ensuring smoother compass updates.
* **Improvement: Widget Reliability:** Added robust checks to prevent invalid data (NaN values) from appearing in the widget's azimuth and altitude displays.
* **Improvement: Undo Theme Switch:** Switching to the AMOLED theme now shows a helpful "Undo" snackbar, allowing you to quickly revert if needed.
* **Fix:** Removed redundant dependencies to optimize app size and build performance.

## Version 1.13.0 Beta 2
*(Released November 10, 2025)*

This beta focuses on refining the "At a Glance" configuration UI and adding expressive animations to the "What's New" feature cards.

#### 📱 Phone
* **New: Expandable Feature Cards:** The feature cards in the "What's New" screen now expand to reveal larger images with smooth, animated transitions.
* **Improvement: Refined Config UI:** The "At a Glance" configuration screen has been refactored for better responsiveness on all screen sizes, with improved layout handling for landscape mode.
* **Improvement: Updated Dependencies:** Upgraded core libraries (Compose, Material 3, Billing, Glance) to their latest versions for improved performance and stability.
* **Fix:** Removed duplicate metadata from the manifest to prevent potential conflicts with wearable notifications.

## Version 1.13.0 Beta 1
*(Released November 8, 2025)*

This update focuses on enhancing the "What's New" experience with a fresh design, introducing deep customization for the "At a Glance" widget, and significantly expanding localization support.

#### 📱 Phone
* **New: "What's New" Redesign:** The update screen has been completely redesigned with a new split layout for tablets/foldables, animated feature cards, and support for "Plus" feature badges.
* **New: "Explore" Updates:** A generic "What's New" screen now appears when detailed changelogs can't be loaded, ensuring you're always informed about updates.
* **New: At a Glance - Dual Info Layout:** Introduced a new "Split" layout option for the widget, separating the date and smart insights into two distinct areas for better readability.
* **New: At a Glance - Insight Categories:** You can now filter exactly which types of insights (Weather, Sun, Moon, Alerts, etc.) appear in your widget.
* **New: Android 15+ Widget Previews:** Added dynamic previews for the "At a Glance" widget in the system widget picker on Android 15+.
* **New: Expanded Localization:** Added full support for **Dutch** 🇳🇱, **Swedish** 🇸🇪, and **Traditional Chinese** 🇹🇼. We also added regional variants for **English** en-rAU (🇦🇺), en-rCA (🇨🇦), en-rGB (🇬🇧), en-rIN (🇮🇳) and **Canadian French** (🇨🇦).
* **Improvement: Responsive Widget Config:** The widget configuration screen now adapts beautifully to landscape mode and larger screens with a new responsive layout.
* **Improvement:** The "Pixel Pulse" banner now loads screenshots dynamically, reducing app size.
* **Improvement:** Added haptic feedback to interactions on the "What's New" screen.
* **Improvement:** The "What's New" screen now intelligently switches between compact and split layouts based on your device size.

## Version 1.12.0
*(Released November 6, 2025)*

This release brings a massive overhaul to home screen widgets with **real-time updates**, **custom shapes**, and a brand-new configuration experience. We've also upgraded to **Insight Engine 4.0** and significantly improved altitude calibration reliability across both Phone and Watch.

#### 📱 Phone
* **New: Custom Widget Shapes:** Personalize your home screen with 5 new widget shapes (Modern, Cookie, Pill, Arch, and Classic).
* **New: Redesigned Widget Config:** The widget setup screen has been completely rebuilt with a modern UI, live previews, and deep customization options for appearance and content.
* **New: Real-Time Widget Updates:** The widgets now supports high-frequency updates, providing incredibly smooth compass and altitude animations directly on your home screen.
* **New: Insight Engine 4.0:** Smarter weather insights now include "Picnic Day" and "Breezy Relief," plus better pressure drop detection and contextual day names (e.g., "Tomorrow").
* **New:** The Compass Detail Panel now displays detailed **Altitude Status** (Calibrating, Unavailable).
* **Improvement:** Updated the launcher and splash screen icons with a new, unified modern design.
* **Improvement:** Settings UI refreshed with modern segmented buttons for unit selection.
* **Improvement:** Smarter Altitude Calibration logic now handles network/API errors gracefully with clear user feedback (Toasts).
* **Fix:** Refactored internal temperature handling to eliminate conversion errors in charts and panels.

#### ⌚ Wear OS
* **Improvement:** Updated app icons to match the new modern branding.
* **Improvement:** Added visual feedback (Toasts) for manual calibration errors (e.g., "No Network" or "API Error").
* **Fix:** Corrected Spanish translations for calibration screens.

#### 🌐 Website
* **Improvement:** Updated the website's favicon and manifest icons to match the new, modern app branding. 


## Version 1.12.0 beta 4
*(Released November 3, 2025)*

This beta focuses on improving the reliability of altitude calibration, adding better error feedback, and refining widget layout scaling.

#### 📱 Phone
* **New:** The Compass Detail Panel now displays the current **Altitude Status**, providing context on whether the data is up-to-date, calibrating, or unavailable.
* **Improvement:** Widget layouts now scale much better across different sizes, optimizing text and icon visibility for "giant", "short", and "medium" configurations.
* **Improvement:** Added clear error messages (Toasts) for specific altitude calibration failures (e.g., network issues, API limits).
* **Improvement:** The altitude calibration logic is now smarter, handling API errors with cooldown periods to prevent unnecessary battery usage and repeated failures.
* **Localization:** Added missing translations for the new widget configuration screens and smart insights across all supported languages.

#### ⌚ Wear OS
* **Improvement:** Added visual feedback (Toasts) when manual calibration fails, explaining the specific reason (e.g., no network, API error).
* **Improvement:** Refined the altitude calibration engine for better stability and error handling.
* **Improvement:** Updated the launcher and splash screen icons with a new central circle element, matching the modern app branding.


## Version 1.12.0 beta 3
*(Released November 1, 2025)*

This beta introduces a major overhaul of the widget configuration UI and adds expressive new widget shapes.

#### 📱 Phone
* **New: Custom Widget Shapes:** You can now choose from 5 new widget shapes (Modern, Cookie, Pill, Arch, and Classic) to match your home screen.
* **New: Redesigned Widget Config:** The widget configuration screen has been completely rebuilt. It now features a modern UI with Top and Bottom bars (replacing the FAB) and new tabs for "Appearance," "Content," and "Layout."
* **New:** Added a "Force 1:1 Aspect Ratio" option for custom widget shapes in the new "Layout" tab.
* **New:** The widget preview in the config screen is now highly advanced, showing live shape changes, a split-wallpaper preview for font contrast, and new animations.
* **New:** Added a wallpaper credits dialog (info icon) to the widget configuration screen.
* **New:** Replaced the simple "Pixel Pulse Alpha" dialog with an enhanced promotional banner in settings, now featuring a logo and a carousel of app screenshots.
* **Fix:** Banners for battery and notification permissions no longer overlap in the widget config screen.

#### ⌚ Wear OS
* **Fix:** Corrected Spanish translations for the calibration and settings screens.

## Version 1.12.0 beta 2
*(Released October 29, 2025)*

This beta introduces high-frequency, real-time updates for the widget, making compass and altitude data incredibly responsive. It also includes significant UI polish to the settings screen and navigation components.

#### 📱 Phone
* **New:** The "At a Glance" widget now supports high-frequency, real-time updates from the sensor service, providing much smoother compass and altitude animations.
* **New:** Replaced the unit selection toggles (Time, Temp, Measurement) in Settings with a modern segmented button design for easier selection.
* **New:** Replaced the default "Level" screen navigation icons (bottom bar and rail) with new custom vector icons.
* **New:** Replaced the foreground service notification icon with a new custom compass icon for better brand consistency.
* **Improvement:** Refined the "Level" navigation icon animation for a more expressive and physical bounce effect.
* **Improvement:** The in-app update flow is now smarter; it will no longer repeatedly ask you to update during the same session if you decline.
* **Improvement:** Labels in the navigation rail (for tablets/foldables) now center-align and support up to two lines of text.
* **Fix:** The app now correctly restores the screen's previous orientation setting when leaving the "Level" screen.
* **Fix:** Added a fallback to prevent a crash if the user tries to open the changelog link without a web browser installed.
* **Fix:** Placeholders for "Plus" features (like detail panels) are now correctly clickable to trigger the upgrade flow.
* **Fix (Localization):** Ensured consistent terminology for "Settings" in Brazilian Portuguese (now "Ajustes").

#### 🌐 Website
* **Improvement:** Updated the website's favicon and manifest icons to match the new, modern app branding.

## Version 1.12.0 beta 1
*(Released October 27, 2025)*

This beta introduces a new, settings for 'At a Glance' widget, a new 'Smart Insights' engine (v4.0), and updates the app's icons to a modern design.

#### 📱 Phone
* **New:** Added a toggle to enable or disable 'Smart Insights' in the 'At a Glance' widget configuration.
* **New:** Added an animated carousel preview of Smart Insights to the widget configuration screen.
* **New:** Upgraded to 'Insight Engine 4.0', adding new insights (picnic day, breezy relief), pressure drop detection, and improved logic.
* **New:** Weather event insights now show contextual day names (e.g., 'today', 'tomorrow', 'on Monday') for better clarity.
* **Improvement:** Updated the launcher and splash screen icons with a new, unified, and modern vector design.
* **Improvement:** Standardized and simplified insight strings (thunderstorm, heavy rain) and contextual day strings across all languages.
* **Fix:** Fix 'At a Glance' widget with support for dynamic weather icons and text.
* **Fix:** Refactored all temperature conversion and formatting logic to use Celsius as the base, fixing inconsistencies and formatting errors across panels, cards, and charts.
* **Fix:** Corrected icon tinting logic for widgets to ensure proper display on transparent backgrounds.
* **Fix:** Corrected date formatting (removed periods) in the widget preview.
* **Fix:** Corrected Arabic translations for east-related direction abbreviations.
* **Fix:** Corrected UV index subtitle translations for insights across all languages.

#### ⌚ Wear OS
* **Improvement:** Updated the launcher and splash screen icons to a new, unified vector design, matching the phone app.

## Version 1.11.3
*(Released October 25, 2025)*

This release further polishes the compass animation and improves sensor data stability for both phone and watch.

#### 📱 Phone
* **New:** Insight generation now respects the user's preferred temperature unit (C/F).
* **Improvement:** Implemented specialized circular and linear low-pass filters for azimuth, inclination, and roll, improving orientation data stability.
* **Fix:** Fixed a critical bug where temperature preferences (Fahrenheit) were not applied correctly to insights. Insights are now generated with the correct unit and are automatically regenerated on preference change.
* **Fix:** Standardized all internal temperature handling to use Celsius as the base, preventing double-conversion bugs and formatting errors.
* **Fix:** Updated temperature string formatting in all translations to support non-integer values (e.g., 20.5°).

#### ⌚ Wear OS
* **Improvement:** Refined the spring animation parameters and angle calculation logic for an even smoother and more accurate compass rotation.
* **Improvement:** Implemented specialized circular low-pass filters for azimuth and roll, improving orientation stability and accuracy.

## Version 1.11.2
*(Released October 23, 2025)*

This release improves the compass animation for Wear OS and delivers a major UI and data visualization polish update for the phone app.

#### 📱 Phone
* **New:** The forecast UI (daily, hourly, and highlight cards) now displays a distinct snowflake icon for snow precipitation.
* **Improvement:** The Sun Path Chart now updates the current time every minute, displays the time remaining until the next sun event (sunrise/sunset), and features improved label positioning.
* **Improvement:** The weekly forecast chart now highlights the current day and uses theme-aware gradient colors that adapt to the system's light or dark theme.
* **Improvement:** Temperature labels in the comparison chart now dynamically position themselves (above/below) to prevent visual overlap.
* **Improvement:** Cleaned up the precipitation chart to only show probability labels for the current hour and the maximum probability point, improving readability.
* **Improvement:** The Solar Intensity Gauge colors are now optimized for dark theme.
* **Improvement:** Expanded localization by replacing many hardcoded text labels (moon phases, UV burn time, wind details, precipitation types) with localized string resources.
* **Improvement:** The "What's New" banner logic is now tracked by version code, ensuring it appears correctly after each update.
* **Improvement:** Implemented specialized circular and linear low-pass filters for all orientation values (azimuth, inclination, roll) to improve data stability and accuracy.

#### ⌚ Wear OS
* **New:** A compass inversion indicator icon is now shown next to the direction label when manual inversion is enabled.
* **Improvement:** Replaced the compass dial's rotation logic with a smooth, spring-based animation, eliminating abrupt jumps, improving stability, and removing the need for internal rotation correction.

## Version 1.11.1
*(Released October 19, 2025)*

This release focuses on critical bug fixes for the phone app, particularly around temperature calculations and localization, while delivering a major animation and UI polish update for Wear OS.

#### 📱 Phone
* **New:** The weekly forecast chart now highlights the current day and adapts its gradient colors to the system's light or dark theme.
* **Improvement:** Precipitation chart labels have been cleaned up to only show the probability for the current hour and the maximum probability point, improving readability.
* **Improvement:** Optimized precipitation chart data handling by pre-computing values for better performance.
* **Improvement:** Expanded localization with new Portuguese strings for moon phases, UV burn time, and wind details.
* **Improvement:** Replaced many hardcoded text labels (moon phases, precipitation types, UV burn time, wind descriptions) with localized string resources for better internationalization.
* **Improvement:** The splash screen now waits for initial data to be loaded before dismissing, providing a smoother startup.
* **Fix: Corrected Temperature Calculation:** Fixed a critical bug where temperature conversions were being applied twice (e.g., converting an already-Fahrenheit value to Fahrenheit again), which resulted in incorrect values in detail panels.
* **Fix:** Temperature, feels-like, and dew point panels now correctly use *current* conditions for their display values.
* **Fix:** All detail panels now use a consistent "Idle" placeholder state instead of "No Data" when forecasts are not yet loaded.
* **Fix:** Corrected a dependency injection issue in the `WidgetUpdateWorker`.

#### ⌚ Wear OS
* **Fix:** Corrected the azimuth calculation logic, improving the accuracy of compass correction.
* **Improvement:** Added full localization for the new Theme Selection and Manual Calibration features across all supported languages.
* **Improvement:** Added an explanation for the 'Automatic' theme option on the theme selection screen.
* **Improvement:** Onboarding overlays now wait for the state to be fully loaded, preventing them from appearing prematurely.

## Version 1.11.0
*(Released October 17, 2025)*

This release introduces a brand-new, unified **Forecast Detail Panel**, providing a comprehensive weather overview in one place. We've also completely redesigned our weather icon set with beautiful new expressive and context-aware (day/night) icons. Plus, charts have been polished for better clarity and theming.

#### 📱 Phone
* **New: Unified Forecast Detail Panel:** Instead of separate panels, tapping a weather card now opens a comprehensive forecast screen. It features a new weekly chart, a daily list, a scrollable hourly forecast, and a summary of current conditions, all in one beautiful and easy-to-read layout.
* **New: Expressive Weather Icon Set:** We've completely redesigned and expanded our weather icon set. The new icons uses Google's Weather V4 instead of v2. More beautiful, context-aware (with day/night variants for conditions like fog and storms), and the underlying system is faster and more reliable.
* **Improvement: Polished Charts & Theming:** The Sun Path and other forecast charts now have improved colors that adapt to your system's light or dark theme. We've also added smart anti-collision logic to data labels, so they no longer overlap.
* **Improvement: Full Directional Localization:** All cardinal and intercardinal directions (like N, NE, SW) are now fully translated across all supported languages.

#### ⌚ Wear OS
* **New: Precision Tools:** You can now **manually calibrate altitude** directly on your watch and **select your preferred GPS coordinate format** (DMS, DD, or DDM) in the display settings.
* **New: Theme Selection & Customization:** Personalize your watch with a new theme selector (Automatic, Purple, Blue, and more). We've also added a **Compass Inversion** setting for users who wear their watch on their right wrist.
* **Improvement: More Reliable Compass Rotation:** The rotation logic has been re-architected to use the device's physical display rotation, making it far more accurate and reliable, especially on devices like the Pixel Watch.
* **Improvement: Redesigned Level & Info Screens:** The Level screen has been updated with a cleaner UI. A new "Info" screen has been added to the main pager to provide quick access to your current GPS and compass status.
* **Improvement: New Onboarding Flow:** A new, streamlined onboarding flow and helpful overlays for the Level and Settings screens guide you through all the features.
* **Improvement: Full Internationalization:** All new features, including calibration and settings, are now fully translated into all 15+ supported languages.
* **Fix:** The Compass Tile now correctly uses the last known sensor data, improving performance and reducing resource usage.

## Version 1.11.0 Beta 1
*(Released October 17, 2025)*

#### ⌚ Wear OS
* **New: Manual Altitude Calibration:** You can now manually enter a known altitude directly on your watch to precisely calibrate the sensors, perfect for serious training and outdoor activities.
* **New: GPS Coordinate Format Selection:** Just like on the phone, you can now choose your preferred GPS coordinate format (DMS, DD, or DDM) right from the watch's display settings.
* **New: Compass Inversion Setting:** A new accessibility setting allows you to invert the compass direction, accommodating users who wear their watch on their right wrist or with a left-side crown.
* **Improvement: More Reliable Compass Rotation:** The compass rotation logic has been completely re-architected. It no longer relies on manufacturer-specific settings and instead uses the device's physical display rotation, making it far more accurate and reliable, especially on devices like the Pixel Watch.
* **Improvement: Redesigned Level Screen:** The Level screen has been updated with a new, cleaner `FlatLevelContent` UI for a more polished and responsive experience.
* **Improvement: Smarter Data Fetching:** Data fetching policies are now aware of the Wear OS platform, preventing unnecessary forecast data fetches and optimizing battery life.


## Version 1.10.1
*(Released October 22, 2025)*

This is a maintenance release that addresses a key bug discovered shortly after the launch of version 1.10.0. We recommend all users update to ensure the best experience with the new interactive detail panels.

#### 📱 Phone
* **Fix: Detail Panel Charts Not Updating:** Resolved an issue where forecast charts in the detail panels would not update immediately after changing their corresponding units (e.g., from Celsius to Fahrenheit, or from 24-hour to 12-hour format). All charts now refresh instantly to reflect your selection.


## Version 1.10.0
*(Released October 20, 2025)*

This is the first stable release after our extensive beta cycle, marking a major leap in functionality and polish. We're thrilled to introduce **Interactive Detail Panels** for all weather cards, a completely **redesigned Level Screen** with stunning animations, and powerful new features like **Manual Altitude Calibration**. Thank you to all our beta testers for your invaluable feedback!

#### 📱 Phone
* **New: Interactive Detail Panels with Forecasts:** You can now **tap any weather card** to open a beautiful detail panel packed with more information and **hourly forecast charts** for Temperature, Wind, Precipitation, UV Index, Humidity, and more.
* **New: Completely Redesigned Level Screen:** The Level screen has been rebuilt from the ground up with stunning new animations. The flat level mode now features an animated ripple effect, while the linear level mode has a fluid, wave-like background and a morphing bubble that shows a checkmark when you're perfectly level.
* **New: Manual Altitude Calibration:** For ultimate precision, you can now manually enter a known altitude in the settings to calibrate the app's sensors. You can also easily remove the manual calibration to return to automatic mode.
* **New: Compass Detail Panel & Shortcuts:** The compass is now interactive! **Click the compass** to open a new detail panel where you can check your sensor accuracy, toggle True North, and start a recalibration. You can also now **long-press the compass** on the main screen to quickly toggle True North.
* **New: GPS Coordinate Format Selection:** You can now choose how GPS coordinates are displayed throughout the app! Go to Settings to select from DMS (Degrees, Minutes, Seconds), DD (Decimal Degrees), or DDM (Degrees, Decimal Minutes).
* **New: Environmental Cards & Smarter Insights:** We've added new cards for Atmospheric Pressure, Solar Intensity, Visibility, and Cloud Cover. The Insight Engine is also smarter, now using forecast data to provide proactive insights about upcoming weather.
* **Improvement: Accessibility for Large Fonts:** All dynamic cards now automatically adapt their layout when large font sizes are enabled, preventing text from overlapping.

## Version 1.10.0 Release Candidate
*(Released October 15, 2025)*

This release candidate focuses on final polish and new interactive features for the Compass and Level screens before the official release.

#### 📱 Phone
* **New: Interactive Compass Detail Panel:** The compass is now clickable! Tapping it opens a new detail panel where you can view sensor accuracy, toggle True North, and start a recalibration.
* **New: Long-Press for True North:** You can now long-press directly on the compass to quickly toggle the True North setting.
* **Improvement: Smoother Level Transitions:** The bubble on the Level screen now uses shared element transitions, creating a seamless animation as you switch between flat and linear level modes.
* **Improvement: Full Translation:** All new features introduced in the beta cycle have now been fully translated into our 15+ supported languages.


## Version 1.10.0 Beta 3
*(Released October 14, 2025)*

This beta is all about bringing a new level of polish and precision to the app. The Level screen has received a complete visual and functional overhaul with stunning new animations, and we're introducing a powerful Manual Altitude Calibration feature.

#### 📱 Phone
* **New: Completely Redesigned Level Screen:** The Level screen has been rebuilt from the ground up with stunning new animations. The flat level mode now features an animated ripple effect, while the linear level mode has a fluid, wave-like background and a morphing bubble that shows a checkmark when you're perfectly level.
* **New: Manual Altitude Calibration:** For ultimate precision, you can now manually enter a known altitude in the settings to calibrate the app's sensors. A new status icon clearly indicates when a manual calibration is active, and you can easily remove it to return to automatic mode.
* **Improvement: Smoother Sensor Data:** We've added a low-pass filter to the orientation sensor data, reducing jitter and making both the Compass and Level screen movements significantly smoother.
* **Improvement: Forecast-Based Insights:** The Insight Engine is now even smarter, using hourly and daily forecast data to generate more proactive insights about upcoming rain, temperature trends, and weekend weather.


## Version 1.10.0 Beta 2.1
*(Released October 12, 2025)*

This is a quick stability update to address issues found in Beta 2, focusing on data parsing and fetching reliability.

#### 📱 Phone
* **Fix: Data Parsing & ProGuard:** Resolved issues with data serialization that could occur in release builds by updating ProGuard rules and Moshi configurations, making the app more stable.
* **Fix: Forecast Data Reliability:** Improved the logic for fetching and combining daily and hourly weather forecasts, ensuring the new detail panels receive data more consistently.


## Version 1.10.0 Beta 2
*(Released October 12, 2025)*

This release introduces a powerful new way to explore your weather data. You can now tap any dynamic card to open a beautiful detail panel with hourly forecast charts. We've added several new environmental cards (like Pressure and Solar Intensity), a Sun Path chart for Plus users, and significantly improved our error handling for weather services.

#### 📱 Phone
* **New: Interactive Detail Panels with Forecasts:** The biggest feature of this release! You can now **tap any weather card** to open a detail panel. These panels are packed with more information and beautiful **hourly forecast charts** for Temperature, Wind, Precipitation, UV Index, Humidity, and more.
* **New: Sun Path Chart (Plus):** For Plus users, the Location detail panel now includes a beautiful custom chart that visualizes the sun's path for the day, including sunrise and sunset times.
* **New: Environmental Cards:** We've added several new cards to give you a more complete picture of your environment:
    * **Atmospheric Pressure:** A new flippable card shows pressure from both the weather service and your device's internal sensor, complete with a comparison chart in its detail panel.
    * **Solar Intensity:** A new card that intelligently estimates the sun's intensity based on UV index, cloud cover, and time of day.
    * **Visibility & Cloud Cover:** New dedicated cards for visibility and cloud cover, each with its own detailed forecast chart.
* **Improvement: Robust Error Handling:** The app now provides clearer, more helpful messages for network issues or if the weather service isn't available in your region, with options to retry or disable the feature.
* **UX: Polished Animations & Interactions:** Card flipping and content transitions are now smoother and more expressive.


## Version 1.10.0 Beta 1
*(Released October 10, 2025)*

This is a major release focused on overhauling the Dynamic Information cards and providing deeper customization and accessibility options. We've redesigned the card system from the ground up to be more unified and dynamic, added new user-requested customization features, and improved widget reliability.



#### 📱 Phone
* **New: Unified Contextual Card Pager:** The weather condition and smart insight cards have been merged into a single, auto-rotating pager. This creates a cleaner, more dynamic, and unified experience on the main screen.
* **New: GPS Coordinate Format Selection:** You can now choose how GPS coordinates are displayed throughout the app! Go to Settings to select from DMS (Degrees, Minutes, Seconds), DD (Decimal Degrees), or DDM (Degrees, Decimal Minutes).
* **New: Deeper Weather & Environmental Insights:** The InsightEngine is now even smarter, providing new insights for air quality, sunrise/sunset times, and "golden hour" for photographers.
* **Improvement: Accessibility for Large Fonts:** All dynamic cards now automatically adapt their layout when large font sizes are enabled in system settings, preventing text from overlapping and improving readability.
* **Improvement: Smarter Widget Performance:** The background update logic for widgets has been refined. It's now more intelligent about when to fetch data to preserve battery life and no longer makes unnecessary network calls for elevation data, relying on GPS altitude instead.
* **UX: Weather Data Attribution:** A new attribution line now shows the source of the weather data and when it was last updated, providing more transparency.


## Version 1.9.8
*(Released October 1, 2025)*

This is a maintenance and reliability update. We've fixed the insight rotation mechanism for the 'At a Glance' widget by migrating it to a more modern and robust background task scheduler. We've also included new translations for all the recent widget features.

#### 📱 Phone
* **Fix: Reliable Insight Rotation:** The logic for rotating insights on the 'At a Glance' widget has been re-architected using WorkManager, resolving an issue where rotations could stop or become unreliable.
* **Improvement: Full Internationalization:** All new text related to widgets, settings, best practices, and insights has been fully translated into our 15+ supported languages.


## Version 1.9.7
*(Released September 30, 2025)*

This update focuses on making widgets more reliable and powerful. We've completely re-architected the background update system to be more robust, especially after a device reboot. We've also added new in-app banners to help you get the most out of your widgets by guiding you through important system settings.

#### 📱 Phone
* **New: Smarter Widget Reliability Banners:** The app now intelligently detects if settings like Battery Optimization are enabled and displays helpful, dismissible banners. These banners guide you on how to adjust system settings to ensure your widgets can update reliably in the background.
* **Improvement: Rearchitected Widget Updates:** We've replaced the old update scheduler with a more resilient system that uses a chain of one-time work requests and exact alarms. This makes widget data refreshes more reliable and timely.
* **Improvement: Updates After Reboot:** Widgets now automatically resume their update schedule after your device is restarted, ensuring you don't miss any insights.
* **Improvement: Foreground Service for Updates:** To comply with modern Android standards and improve reliability, widget updates now run as a short-lived foreground service, indicated by a temporary notification.
* **UX: Improved Onboarding:** The early access dialog for Pixel Pulse Alpha has been improved for a clearer user experience.
* **Fix:** Permission-related banners now correctly refresh their state when you return to the app after changing permissions in system settings.


## Version 1.9.6 Release Candidate
*(Released September 25, 2025)*

A quick follow-up release to polish the new 'At a Glance' widget configuration and improve the debugging tools.

#### 📱 Phone
* **Improvement: Widget Configuration UI.** Reorganized the 'At a Glance' settings into separate "Appearance" and "Content" tabs for better clarity. Added new options for font size and weight.
* **Enhancement: At a Glance Preview.** The widget configuration preview now fully supports font color modes (light, dark, or auto), allowing you to see exactly how it will look on your home screen.
* **Improvement: Widget Debugging.** The debug information screen now loads and displays details for both Pixel Compass and the new 'At a Glance' widgets.
* **UI Polish:** Applied rounded corners to the widget type selection chips for a cleaner look.


## Version 1.9.6 Beta 2.1
*(Released September 24, 2025)*

This is a critical stability update that resolves several crashes related to background services and app lifecycle events on modern Android versions.

#### 📱 Phone
* **Critical Fix: Service Stability.** Hardened the foreground service to prevent crashes on Android 12+ by adding required permissions, explicit service types, and robust error handling for cases where the OS blocks the service from starting in the background.
* **Critical Fix: App Startup Crash.** Resolved a race condition that could cause a `ForegroundServiceDidNotStartInTimeException` crash on app startup. A new delayed stop mechanism ensures the sensor service has time to initialize properly during rapid screen navigation.
* **Fix: Animation Crash.** Prevented a crash related to the dynamic cards animation.


## Version 1.9.6 Beta 2
*(Released September 24, 2025)*

This is a major beta release introducing the brand new, highly customizable "At a Glance" widget, bringing contextual insights directly to your home screen. We've also added a new Widget Settings screen to help you get the most out of your widgets and polished several UI elements throughout the app.

#### 📱 Phone
* **New: Deep Widget Customization:** Personalize the new 'At a Glance' widget to perfectly match your style:
    * **Color & Background:** Control background visibility and choose between automatic, light, or dark font colors.
* **New: Widget Settings Screen:** A new section in the app's settings provides best practices for ensuring widget reliability and includes a debug panel (for experimental users) to view active widget details.
* **New: Expanded Weather Insights.** The InsightEngine now generates new insights for thunderstorms, poor visibility, gusty winds, feels-like temperature, and humidity.
* **Enhancement: Rotating Insights.** The 'At a Glance' widget can now automatically cycle through multiple available insights, keeping the information fresh.
* **New: Promotional Banners.** Added in-app banners to invite users to the beta program and promote other projects like Pixel Pulse.
* **Improvement: Smart Data Fetching.** Reworked data fetch policies to better balance user experience, API costs, and battery life for both Free and Plus users.


## Version 1.9.6 Beta
*(Released September 23, 2025)*

This release introduces the brand new, highly customizable "At a Glance" widget, bringing contextual insights directly to your home screen. We've also added a new Widget Settings screen to help you get the most out of your widgets and polished several UI elements throughout the app.

#### 📱 Phone
* **New: 'At a Glance' Widget:** A brand-new widget inspired by Pixel's own, designed to provide contextual information and smart insights right on your home screen. It's powered by a new **InsightEngine** that prioritizes the most relevant information for you.
* **New: Deep Widget Customization:** Personalize the new 'At a Glance' widget to perfectly match your style:
    * **Font Control:** Adjust the **font size** and **font weight** (light, regular, bold) to your preference.
    * **Date Formats:** Choose from multiple date display formats.
    * **Background Transparency:** Control the opacity of the widget's background for a seamless look on any wallpaper.
* **New: Widget Settings Screen:** A new section in the app's settings provides best practices for ensuring widget reliability on your device and includes a debug panel (for experimental users) to view active widget details.
* **Enhancement: Smart Widget Rendering:**
    * Icons are now intelligently tinted; for example, weather icons retain their original colors for better recognition.
    * The minimum widget height has been reduced, offering greater flexibility in your home screen layout.
* **Improvement: UI & Localization Polish:** Made several small but meaningful UI improvements, including updated styling for the top app bar and navigation elements, and fixed localization for the Level screen labels.


## Version 1.9.5
*(Released September 22, 2025)*

This release is a major overhaul of the subscription management system, creating a more reliable, welcoming, and user-friendly experience for Pixel Compass+ members. We've introduced new screens, seamless settings backup/restore, and critical fixes to ensure the app starts up perfectly every time.

#### 📱 Phone
* **New: Automatic Plus Settings Backup & Restore:** To protect your personalized setup, Pixel Compass now automatically backs up your Plus-exclusive settings (like deep compass customizations and card styles) when a subscription expires. When you resubscribe, you'll be welcomed back and can restore your settings with a single tap.
* **New: Redesigned Subscription Screens:**
    * **Welcome New Plus Users:** A completely redesigned, animated welcome screen now greets new subscribers, highlighting the key features they've just unlocked.
    * **Welcome Back:** Returning subscribers are greeted with a new animated screen that lists the benefits they've reacquired and offers to restore their backed-up settings.
    * **Subscription Expired:** An improved screen clearly communicates the status and lists the benefits that are temporarily unavailable.
* **Enhancement: Smart Onboarding for New Plus Users:** When a user upgrades to Plus, the app now automatically enables popular premium features (like extended weather data and the wind-on-compass indicator) so they can enjoy the full experience right away.
* **Critical Fix: Reliable App Startup:** Fixed a critical bug where the splash screen could dismiss before the user's subscription status was fully loaded. The app now waits to ensure Plus members always see the correct features and UI immediately on launch.
* **Improvement: Robust Subscription Handling:** Rearchitected the entire subscription lifecycle management system to be more resilient and reliable. This improves the handling of new purchases, expirations, and renewals.
* **Improvement: Refined Design & Layouts:** Enjoy a more polished experience with numerous UI improvements, including better spacing, enhanced handling of display cutouts for an edge-to-edge feel, and more consistent layouts on larger screens like tablets.

#### ⌚ Wear OS
* **New: Advanced Rotation Correction:** The compass is now significantly more accurate, especially on devices like the Pixel Watch. A new system intelligently corrects the compass heading based on your watch's physical orientation on your wrist (e.g., button placement), ensuring the direction you see is always the direction you're facing.
* **Improvement: Enhanced Reliability:** Refactored the underlying rotation and display logic for a more stable and reliable compass experience across all watch models.

## Version 1.9.4
*(Released September 17, 2025)*

This is a landmark update focused on intelligent performance and efficiency. We've completely overhauled how Pixel Compass fetches data, resulting in significant battery life improvements and reduced data usage for all users, while also creating a more valuable and responsive experience for Plus members.

#### 📱 Phone
*   **New: Smart API Management:** Rearchitected how the app fetches weather and elevation data. This new system significantly reduces unnecessary API calls, leading to lower data usage and improved battery life.
*   **Enhancement for Plus Users:** The value of Pixel Compass+ is now even greater. Plus subscribers will receive more frequent weather and elevation updates, making it ideal for activities like hiking or cycling where conditions change. The Free tier remains robust with balanced, periodic updates that prevent data from becoming stale while minimizing costs.
*   **Improvement: Optimized Widget & App Syncing:** Data fetched by the app is now seamlessly shared with your home screen widgets (and vice versa). This eliminates redundant network requests, further saving battery and ensuring data consistency across the entire experience.

#### ⌚ Wear OS
*   **New: Major Battery Life Improvement:** Implemented the new intelligent data fetching system specifically tuned for wearables. The app now drastically reduces background network activity by updating weather and elevation on a smart schedule, significantly preserving your watch's battery life.
*   **Improvement: Reliable, Efficient Updates:** Weather and elevation data are now updated based on optimized time intervals and significant movement, ensuring you have relevant, up-to-date information without constant battery drain.


## Version 1.9.3
*(Released September 15, 2025)*

This update addresses key user feedback, dramatically improving the fluidity of the compass animation and optimizing the battery life of the Live Complication feature for a much-improved experience.

#### ⌚ Wear OS
* **Improvement: Ultra-Smooth Compass Rotation:** Rearchitected the data pipeline and UI rendering to deliver an ultra-smooth compass rotation. By removing the data update throttle.

## Version 1.9.2
*(Released September 12, 2025)*

#### ⌚ Wear OS
This update focuses on critical bug fixes and performance enhancements for the compass tile and main app.

* **Critical Fix: Tile Reliability:** The Compass Tile has been made more reliable and responsive. It now actively fetches fresh data when opened and falls back to the last known heading if new data isn't immediately available, preventing freezes.
* **Fix: Performance Boost:** Optimized the compass data flow to prevent excessive updates, resolving a bug that could cause the app to become unresponsive or crash.
* **Improvement: Stability:** Updated core libraries for better stability and performance.


## Version 1.9.1
*(Released September 5, 2025)*

#### 📱 Phone
This version introduces a deep customization system for both the compass and the dynamic info cards, allowing for a truly personal experience. These advanced options are available for Plus users via a new customization menu.

* **Deep Compass Customization:** A powerful new set of options to change the look of your compass, including:
    * **New Styles:** Choose from various new compass styles like `Sunny`, `Cookie`, and `Flower` in addition to the existing ones.
    * **Cardinal Points:** Control the level of detail with "Minimal" (N, S, E, W) or "Expanded" (N, NE, E, SE...) points.
    * **Degree Marks:** Toggle the visibility of the degree tick marks for a cleaner look.
* **Advanced Card Styling:** Personalize the shape and layout of the dynamic info cards with various new style packs, including `Bubbly`, `Wavy`, `Soft`, and `Crystal`.
* **Experimental Features Menu:** A hidden menu for advanced customization, activated by a long-press on the app version in the 'About & Help' screen.

* **Redesigned Customization Menu:** Settings are now logically grouped into 'Compass' and 'Cards' categories for easier navigation.
* **Style-Aware UI:** The app now provides visual recommendations and smart defaults for certain style combinations (e.g., hiding tick marks on complex shapes) and intelligently disables options incompatible with your current selection.
* **Clearer Plus Benefits:** The 'Your Experience' screen has been updated to include and describe the new customization and data precision benefits.
* **Animated Style Previews:** Selecting a style in the customization menu now triggers a small, pleasant animation, providing better visual feedback.

#### ⌚ Wear OS
This release brings major new features to Wear OS, including customization options and enhancements to complications and onboarding.

* **Feature: Compass Shape Customization:** You can now personalize your watch face by choosing from different compass shapes in the app's settings.
* **Feature: Live Complication (Beta):** A new setting lets you enable real-time updates for the compass complication, offering live, at-a-glance direction directly on your watch face.
* **Feature: Advanced Data Toggle:** A new switch in the settings allows you to show or hide advanced data (like altitude) on the main compass view.
* **Improvement: Revamped Onboarding:** The first-time setup experience has been redesigned with smoother animations and clearer instructions.
* **UX: Enhanced Style Selection:** The screen for choosing compass shapes now uses a more intuitive horizontal swipe gesture for easier navigation.


## Version 1.9.0
*(Released September 1, 2025)*

This release introduces a major UI/UX overhaul focusing on Material 3 Expressive principles and significantly improves the app's core stability, data reliability, and background processing.

#### 📱 Phone
*   **Feature: Expressive Card Shapes & Animations:** Dynamic info cards have been completely redesigned. They now use new shapes and fluid animations to visually communicate their function and state.
*   **Feature: Enhanced Home Screen Widgets:** Widgets are now fully responsive, adjusting content to perfectly fit any size and prevent clipped text.
*   **Feature: New Plus Feature - Hide Card Labels:** In the 'Display & Units' settings, Plus users can now hide card labels (like 'Humidity', 'Wind') for a more minimalist look.
*   **Feature: Smoother Navigation:** The icons in the navigation bar now have a 'pop' animation when selected, and transitions between settings screens are more fluid.
*   **Improvement: Simpler Settings & Feedback:** Banners have been redesigned and you'll now find helpful links to related options. Sending feedback is also easier with pre-formatted email templates.
*   **Critical Fix: Major Stability Overhaul:** Rearchitected the core sensor and service management to resolve critical crashes related to background services on modern Android versions, ensuring the app is more reliable than ever.
*   **Critical Fix: Smarter Data Updates:** Dynamic cards and widgets now update more intelligently. Data automatically re-validates after 15 minutes, even if you're stationary, and a bug where Plus features sometimes didn't appear on app start has been fixed.
*   **Fix: Improved Location Handling:** Fixed an issue where the Altitude settings screen would lose location access. Now, all screens that need live data keep it active seamlessly as you navigate.
*   **UX: Developer Easter Egg:** Long-press the app version in the 'About' screen to reveal the detailed version code. Useful for bug reports!

#### ⌚ Wear OS
*   **UI: Redesigned Compass Tile:** The Compass Tile has been visually refreshed with an improved layout, clearer typography, and better alignment, following the latest Material 3 guidelines.
*   **Improvement: Enhanced Sensor Reliability:** Sensor management has been re-architected to be more resilient, reducing freezes and ensuring your compass is always ready when you need it.

## Version 1.9.0 pre-release 1
*(Released August 26, 2025)*

This release introduces a major UI/UX overhaul focusing on Material 3 Expressive principles, smarter layouts, and improved user feedback channels.

#### 📱 Phone
* **Feature: Expressive Card Shapes & Animations:** Dynamic info cards have been completely redesigned. They now use a sophisticated shape system (`MaterialShapes`) to visually communicate their function (e.g., `Cookie4Sided` for informational, `Arch` for interactive) and state (e.g., `Slanted` for active). Transitions between states are now true "morphisms" with fluid `SizeTransform` animations.
* **Feature: Contextual Settings Navigation:** Introduced a "Looking for something else?" card at the end of each sub-setting screen, providing intelligent, contextual links to other relevant settings pages, improving discoverability and user flow.
* **Feature: Intelligent Feedback System:** The user feedback flow has been revamped. It now features new categories (Translation, UI), a user-controlled option to include non-sensitive diagnostic data (app/device info), and pre-formatted HTML email templates tailored to the feedback type for more structured and helpful reports.
* **Feature: Animated Navigation Icons:** Bottom navigation and navigation rail icons are now animated, providing expressive feedback on selection with a "pop" effect using a `spring`-based `AnimatedContent` wrapper.
* **UI: Redesigned Banners:** The highlights banners in settings now match the latest Material 3 "in-page" design, featuring a transparent background, a subtle border, and a cleaner layout with more expressive typography.
* **Improvement: Smarter Widget Layouts:** Widget layouts are now significantly more responsive. They intelligently calculate available space to prioritize content, dynamically hide secondary labels to prevent text clipping, and can show a variable number of extra info items (from 1 to 6) based on the widget's size.
* **Improvement: Enhanced Location Card:** The flippable location card now defaults to showing location name, flipping to reveal coordinates in clean decimal format (e.g., `37.421998, -122.084000`) instead of DMS. It also morphs its shape from a pill to a rounded rectangle on flip.
* **Fix: Dynamic Card Data Loading:** Resolved a critical race condition where dynamic cards would sometimes fail to load "Plus" data on app start. The ViewModel's state collection logic was upgraded from a simple `onEach` to a `combine` operator, ensuring that the card list is re-evaluated whenever *any* relevant user setting (`isPlusUser`, `showExtendedWeatherData`, etc.) is loaded or changed.
* **UX: Hide Card Labels:** Added a new setting for Plus users to hide the secondary labels/units on all dynamic cards for a cleaner, more minimalist look.
*   **Feature: Expressive Navigation Animations:** Icons in the navigation bar now feature more expressive, physics-based "layered" slide animations, providing clearer and more delightful feedback on selection.
*   **Feature: Version Code Easter Egg:** The app version item in the "About" screen now supports a long-press gesture to toggle the visibility of the detailed `versionCode`, making it easier for users to provide specific build information in feedback.
*   **Improvement: Intelligent Widget Layouts:** The layout logic for home screen widgets has been completely re-architected. It now uses a profile-based system (`TINY`, `MEDIUM`, `SPACIOUS`) to adapt to different device screen densities (e.g., Pixel vs. Samsung). This prevents text clipping, optimizes the number of information items displayed, and ensures a perfect layout for any widget size.
*   **Improvement: Refined In-App Update Flow:** The in-app update logic has been made more robust. The flow is now decoupled from the initial check, resolving a bug where users had to tap the update button twice. State management is clearer, and the listener cleanup in `onDestroy` prevents potential memory leaks.
*   **Improvement: Modernized Haptic Feedback:** Refactored `HapticFeedbackUtils` to exclusively use modern APIs (`VibratorManager`) for Android 13+, removing all deprecated code and improving consistency.
*   **Critical Bug Fix: Background Service Crash:** Resolved a `BackgroundServiceStartNotAllowedException` crash by replacing direct `startService` calls with `ContextCompat.startForegroundService`. This ensures compliance with modern Android background execution restrictions.
*   **Critical Bug Fix: Invalid Sensor Data Crash:** Eliminated an `IllegalArgumentException: Cannot round NaN value` by adding defensive checks in the compass UI. The display now safely handles invalid `NaN` azimuth values during initialization, preventing crashes.

#### ⌚ Wear OS
*   **UI: Redesigned Compass Tile:** The Compass Tile has been visually refreshed. The layout was re-architected for better alignment and typography, and it now features a custom compass icon for improved branding and clarity.
*   **Improvement: Enhanced Sensor Reliability:** The underlying sensor management on Wear OS was refactored to be more resilient, reducing potential freezes and ensuring complications and the main app have access to reliable, real-time data.

## Version 1.8.0
*(Released August 19, 2025)*

This stable release consolidates all the features and fixes from the 1.8.0 beta cycle, focusing on user engagement, Wear OS enhancements, and core stability.

#### 📱 Phone
*   **Feature: "What's New" & Onboarding:** A completely redesigned, expressive first-launch experience guides new users, while a new "What's New" screen informs existing users about the latest updates after an upgrade.
*   **Feature: Dynamic Highlights Banner:** An intelligent, dismissible banner carousel in the Settings screen now communicates important news, promotions, and feature discovery opportunities.
*   **Improvement: Smarter Altitude Calibration:** The altitude system is now more proactive, automatically checking for staleness based on atmospheric pressure changes in addition to time and distance, ensuring greater accuracy.
*   **UX: In-App Review Prompt:** The app now intelligently prompts for a Play Store review based on usage, following Google's best practices.

#### ⌚ Wear OS
*   **Feature: Compass Tile:** A brand-new Material 3 Tile provides quick, glanceable access to your last known compass heading directly from the carousel.
*   **Architecture: "Snapshot-and-Launch" Pattern:** The Tile displays the most recent cached data and includes a button to launch the full app for a real-time experience, perfectly balancing utility and battery preservation.
*   **Improvement: Enhanced Altitude Control:** Users can now manually force a recalibration of the altitude reference via a new button on the Altitude Status screen. The app also proactively checks for calibration when resumed.
*   **Bug Fix: Background Battery Drain:** Resolved a critical battery drain issue by completely re-architecting sensor management. The app no longer runs services in the background, and sensors are only active when the app or a complication is visible.

## Version 1.8.0 Beta 2
*(Released August 15, 2025)*

#### ⌚ Wear OS
*   **Feature: Compass Tile:** Introduced a brand-new, data-driven Compass Tile designed with Material 3. It acts as a "snapshot" of your last known heading, providing quick, glanceable information.
*   **Architecture: "Snapshot-and-Launch" Pattern:** The Tile displays the most recent cached compass data and includes a button to launch the full app for a real-time, high-frequency experience, perfectly balancing utility and battery preservation.
*   **UI: High-Fidelity Preview:** The tile selection screen now shows a high-fidelity PNG preview of the Tile's final design, generated directly from the layout code for perfect accuracy.

## Version 1.8.0 Beta 1
*(Released August 13, 2025)*

#### 📱 Phone
*   **Feature: "What's New" Screen:** After an update, users will now see a new screen highlighting the latest features and improvements, built with a data-driven XML backend for easy updates and translation.
*   **Feature: Dynamic Highlights Banner:** Implemented an intelligent, dismissible banner carousel on the Settings screen to communicate important news, such as new features or app promotions.
*   **Feature: In-App Review Prompt:** The app now intelligently prompts users for a Play Store review based on usage.
*   **UX: Expressive Onboarding Flow:** Completely redesigned the first-launch experience with a new, fully animated, and expressive multi-page onboarding flow.
*   **Improvement: Smarter Altitude Calibration:** The altitude reference is now automatically checked for staleness based on significant changes in atmospheric pressure.

#### ⌚ Wear OS
*   **Feature: Manual Altitude Recalibration:** Added a refresh button to the Altitude Status screen, allowing users to manually force a recalibration.
*   **Improvement: Proactive Altitude Check:** The app now automatically verifies the validity of the altitude reference when it's resumed.
*   **Refactor: Complication Reliability:** The internal logic for managing complication data and sensor updates was refactored for improved reliability and responsiveness.
*   **Critical Bug Fix: Background Battery Drain:** Rearchitected the app's sensor and service logic to resolve a major battery drain issue. The persistent `SensorService` has been removed. Sensors are now managed directly by the active UI component (Activity or Complication) and are only active when the app is in the foreground or a complication is visible, drastically improving battery life when idle.
*   **Bug Fix: First-Launch Flow:** Corrected a race condition during the initial app startup. The permission rationale screen is now reliably displayed to new users before the system permission dialog is triggered, preventing the main compass screen from appearing prematurely.

## Version 1.7.3
*(Released August 3, 2025)*

#### 📱 Phone
*   **Critical Bug Fix: In-App Update Crash:** Resolved a crash that occurred for production users when the in-app update notification (`Snackbar`) was displayed. The issue was traced to a theme/context mismatch and has been fixed by ensuring the `Snackbar` is created with the correct Activity context.


## Version 1.7.2 Beta 1
*(Released August 2, 2025)*

#### 📱 Phone
*   **Feature: One-Time Purchase Option:** Added a "Buy for life" option to the purchase screen, providing users with an alternative to the monthly subscription. The `BillingClientManager` has been refactored to query and handle both `SUBS` and `INAPP` product types in separate, compliant API calls, fixing a crash related to querying mixed product types.
*   **UX Improvement: Clearer Purchase Screen:**
    *   Redesigned the purchase action section to present both subscription and one-time purchase buttons clearly.
    *   Added a distinct "OR" separator to visually distinguish the two choices.
    *   Included a "Why a subscription?" link in the footer, directing users to a webpage for more information on the benefits of recurring support.
*   **Bug Fix: Dynamic Card Loading:** Fixed a critical bug where premium dynamic cards would not appear for Plus users when data was loaded from the cache. The `ViewModel` now reacts to changes in the user's subscription status and re-evaluates the card list to ensure all entitled features are displayed immediately.
*   **Bug Fix: Persistent Premium Features:** Corrected an issue where features like "Wind on Compass" could remain active for users whose subscription had expired. Feature visibility is now strictly tied to a real-time check of the `isPlusUser` status.

## Version 1.7.1 Beta 1
*(Released August 2, 2025)*

#### 📱 Phone (:shared Module)
*   **Architectural Refactor: Altitude Logic:** Simplified `AltitudeManager` into a pure calculator, removing its responsibility to request recalibration. This improves separation of concerns and centralizes control within the platform-specific ViewModels.
*   **Architectural Refactor: Location Repository:** Updated the `LocationRepository` to support different location request priorities, enabling more granular control over accuracy vs. battery consumption.

#### ⌚ Wear OS
*   **Critical Bug Fix: GPS Battery Drain:** Rearchitected the location logic to eliminate continuous background GPS usage. The GPS is now activated intelligently for short periods only when the app is active and a high-precision location is needed for altitude calibration, drastically improving battery life.
*   **Sensor Reliability: Anti-Freeze System:**
    *   Implemented a robust Foreground Service (`SensorService`) to ensure the operating system prioritizes sensor data collection, preventing freezes when the device enters ambient mode.
    *   Created a "Sensor Watchdog" mechanism within the `ViewModel` that actively monitors the sensor data stream. If data stops flowing, it automatically restarts the sensor listeners to self-correct without user intervention.
*   **Altitude System Overhaul:**
    *   Moved the core calibration logic from `AltitudeManager` to the `ViewModel`, making the `ViewModel` the central orchestrator for when to check and refresh the altitude reference.
    *   Fixed a bug that caused the app to request a new altitude calibration from the network every time it was opened, even if the location hadn't changed. The app now correctly uses the saved valid reference.
*   **UX Improvement: Permission Flow:** Redesigned the initial location permission flow. The app now requests permission from the system once upon startup. If the user denies it, they are shown a single, clear rationale screen where they can choose to proceed without location features, preventing them from being stuck.

## Version 1.7.0 Beta 1
*(Released July 31, 2025)*

#### 📱 Phone
* **Altitude Status & Settings:** Introduced a dedicated altitude settings screen with status display, calibration info, and permission management.
* **Altitude Status Icon:** Added an altitude status icon to the compass display that reflects the calibration state and allows for quick navigation to altitude settings.
* **In-App Updates:** Integrated flexible in-app update support using Play Core, managed by a new `InAppUpdateManager`.
* **UI & UX Refinements:** Relocated info text components to appear below their related settings for improved logical grouping and UI clarity.
* **Translations & Theming:** Added new translations for settings, notifications, and other new features, along with a custom dark color scheme and support for dynamic theming.
* **Location Accuracy:** Tuned location request priority between high accuracy and balanced power to optimize for precision and battery life.
* **Architecture Refactor:** Refactored altitude and location handling in the `CompassViewModel` and replaced `AltitudeLogic` with a more robust `AltitudeManager` for improved calculation and data storage.
* **Bug Fix:** Corrected the compass azimuth for display rotation, ensuring accurate readings regardless of screen orientation.

#### ⌚ Wear OS
* **Sensor Reliability:** Introduced a sensor watchdog to monitor and restart sensor listeners if no updates are received, ensuring continuous azimuth data.
* **Foreground Service:** Added a foreground `SensorService` for continuous sensor data collection, with necessary permissions and user-facing notifications.
* **Altitude Status & UI:** Added a new Altitude Status screen to the settings and introduced UI indicators on the compass display reflecting the reliability of altitude data.
* **Interactive Level Screen:** Implemented an interactive level screen with a dynamic blurred background, precision reticle, and haptic feedback for a more engaging experience.
* **Translation Updates:** Added new altitude-related string resources and updated existing translations for new features.
* **UI Polish:** Adjusted the compass icon and background sizes for improved visual balance.
* **Bug Fixes:** Normalized the azimuth value to prevent negative or overflow values and enabled live updates for the compass complication based on sensor changes.

#### 🌐 Website
* **Interactive Changelog:** The version history page has been completely redesigned into an interactive, accordion-style layout with platform-specific filtering, aligning with Material 3 expressive design principles.

## Version 1.6.1
*(Released July 31, 2025)*

#### ⌚ Wear OS
* **Display Rotation Fix:** Moved display rotation correction from the ViewModel to the UI layer, ensuring the compass azimuth is correctly adjusted based on the device's orientation.

## Version 1.6.0
*(Released July 30, 2025)*

#### 📱 Phone
* **Level Screen Redesign:** Introduced a new `FlatLevelContent` UI with a dynamic bubble, precision reticle, and blurred background. The screen now dynamically locks orientation for a consistent experience.
* **Adaptive Layouts:** Introduced `AppNavigationRail` for tablets and foldables, with logic to seamlessly switch between bottom navigation and the rail based on window size.
* **Settings Screen Overhaul:** Completely restructured the settings screen into sub-screens for better organization and added a responsive two-pane layout for larger displays.
* **Regional Formats:** Added a new master switch "Use regional formats" to automatically align units with the device's locale settings.
* **Pixel Compass+ Management:** Updated the billing system to support both existing one-time purchases (now "Legacy") and new subscription-based "Plus" features, ensuring early supporters retain lifetime access.
* **UI/UX Enhancements:** Improved compass rotation responsiveness, added an animated calibration dialog, enhanced navigation transitions, and included a "Keep screen on" option.
* **Code Optimizations:** Removed legacy code for status bar colors, centralized scrolling logic for settings panes, and refactored components for better maintainability.

#### ⌚ Wear OS
* **New Complication:** The compass complication now uses a custom icon for better visual branding and handles invalid data by showing the app name as a fallback.
* **New Features:** Added a dedicated compass calibration screen, support for dynamic theming, and a "Keep screen on" setting.
* **Compass Accuracy:** Corrected the azimuth calculation to adjust for the device's display rotation, ensuring accurate readings.
* **Compatibility Fix:** Updated the app manifest to resolve compatibility issues with certain complication types.

#### 🌐 Website
* **Major Documentation Localization:** Translated the entire documentation site into multiple languages, including Spanish, Portuguese, Japanese, French, German, and Hindi.
* **New Language Picker:** Added a new language picker with a dedicated UI to allow users to easily switch between supported languages.
* **Content Updates:** Added a new "Pixel Compass+" page with a feature grid, updated the homepage with a Wear OS section, and added a testimonials section.
* **Dynamic UI:** The "Latest Update" panel now dynamically fetches the most recent changelog, and a roadmap summary appears on the index page.
* **i18n Engine:** Reworked the language handling system to dynamically load UI strings and markdown content for each language, with a robust fallback to English.

## Version 1.5.4
*(Released July 25, 2025)*

#### 📱 Phone
* **Foreground Service:** Introduced a dedicated `Foreground Service` to manage sensor data, significantly improving compass reliability and preventing the OS from stopping updates.
* **Smarter Sensor Management:** The Compass and Level screens now manage their own sensor activity, optimizing battery consumption by ensuring sensors are active only when needed.
* **Persistent Weather Caching:** Implemented a new persistent cache for weather API responses to reduce network calls and provide the last known data instantly on startup.
* **Keep Screen On:** The screen now intelligently stays on when viewing the Compass or Level screens, preventing interruptions during active use.
* **Flexible Widgets:** Reduced the minimum size of home screen widgets to 1x1 and implemented adaptive font sizes for better readability.
* **Redesigned Condition Card:** The main weather condition card has been redesigned for better clarity and now includes the current temperature.
* **Smoother Transitions:** Navigation between main screens now uses the "Shared Axis" animation for a more fluid experience.
* **Theming Overhaul:** Updated the app's color palette to be fully compliant with Material 3 guidelines, fixing contrast issues.
* **Critical Data Sync Fix:** Resolved a bug that caused the app and widgets to display stale weather information, ensuring data is always up-to-date.
* **Level Screen Freeze Resolved:** Fixed the underlying issue that caused the Level screen to become unresponsive after navigating away from the compass.

## Version 1.5.3
*(Released July 23, 2025)*

#### 📱 Phone
* **Revamped Widget Configuration:** The widget setup screen has been redesigned from the ground up with a modern, intuitive, tab-based layout inspired by Android's native settings.
* **Enhanced Widget Previews:** Upgraded the widget picker experience with a dynamic live preview for Android 15+ and Material You colored static previews for Android 13 & 14.
* **Full Internationalization:** All new text in the redesigned widget configuration screen has been translated into all 18 supported languages.

## Version 1.5.2
*(Released July 20, 2025)*

#### 📱 Phone
* **Intelligent & Adaptive Widgets:** The home screen widgets have been completely redesigned to be smarter and more visually polished. They now feature adaptive layouts that automatically adjust to show the most relevant information based on the size the user chooses, preventing text from being cut off.
* **Contextual Information:** The "Extra Info" section on larger widgets is now contextual. For example, the Temperature widget will show complementary data like wind speed and precipitation chance, while the Altitude widget will display atmospheric pressure and temperature, making each widget a powerful, focused tool.
* **Official Google Weather Icons:** Replaced all generic weather icons in both the app and widgets with the official, full-color icon set provided by Google's Weather API. This ensures visual consistency and immediate recognition of weather conditions like "Mostly Cloudy," "Scattered Showers," and more.
* **UI & UX Refinements:**
    * Corrected a visual bug where custom icons (like Wind and UV Index) were incorrectly colored in larger widgets.
    * Improved the visual hierarchy in all widgets to make primary information stand out more clearly.
    * Fixed a bug in the main app's "Condition Card" where the new weather icons were being incorrectly colored by the app's theme.

#### ⌚ Wear OS
* **Full Migration to Material 3 Architecture:** Corrected a critical issue where the scrollbar (`PositionIndicator`) and the top clock (`TimeText`) would not appear correctly on scrollable screens. The app now properly uses `AppScaffold` and `ScreenScaffold`, fully complying with Google Play's UI guidelines and ensuring smooth animations.
* **Redesigned Permission Screen:** The permission request screen has been visually updated to precisely match Material 3 Expressive guidelines, featuring distinct "confirm" (circular) and "decline" (squircle) buttons for a more intuitive experience.
* **UI and Layout Polish:** Improved layout consistency, padding, and color usage across all Wear OS screens for a more polished and cohesive interface that adapts beautifully to round displays.
* **Architectural Refactor:** The app's internal structure was significantly improved by splitting the UI into modular, reusable screens (`SettingsScreen`, `PermissionScreen`) and centralizing navigation logic. This makes the app more robust and easier to maintain.

## Version 1.5.1
*(Released July 19, 2025)*

#### 🌐 Website
* **Complete Redesign:** Overhauled the project's documentation website using Material 3 for a modern, clean, and responsive user interface.
* **Single-Page Application (SPA):** The site is now a modular SPA, replacing static HTML files with dynamic routing and content loading.
* **Dynamic Navigation:** Implemented a fully dynamic navigation bar and footer for a consistent user experience.
* **Improved Mobile Experience:** Added a custom 404 page and made major improvements to mobile navigation and UI transitions.

#### ⌚ Wear OS
* **UI Refinements:** Refined the theme and settings UI for better clarity and usability on the wrist, ensuring consistency with Material 3 guidelines.

#### 📱 Phone
* **Reduced API Calls:** Implemented an intelligent caching system that allows the app and widgets to share data, eliminating redundant network requests and saving battery life.
* **Optimized Widget Performance:** Resolved an issue where adding or resizing a widget would trigger a "storm" of background tasks. Resizing is now a smooth, UI-only operation.
* **Smarter App Updates:** The app now intelligently waits for a significant location change or for data to become outdated before fetching new information.
* **Faster App Startup:** Significantly improved UI responsiveness on launch by optimizing data loading, reducing skipped frames by over 50%.
* **Bug Fix:** Corrected a critical issue where multiple background workers could be launched simultaneously by the widget, leading to excessive processing.

## Version 1.5.0
*(Released July 18, 2025)*

#### ⌚ Wear OS
* **Initial Release:** Launched the standalone Wear OS application with full compass functionality (True/Magnetic North), on-wrist settings, and a fluid, responsive UI.
* **Material 3 & Dynamic Theming:** Implemented Material 3 for Compose, including support for Dynamic Theming on Wear OS 4+.

#### 📱 Phone
* **Complete Widget Overhaul:** Rewrote widgets with a new architecture, responsive layouts, and the ability to display rich weather details.
* **Smarter Widget Updates:** Enhanced background update logic with network constraints and a robust retry system for transient failures.
* **Themed External Links:** External links within the app now use the primary color from the system's dynamic theme.
* **Refactoring & Improvements:** Optimized internal navigation, improved the app launch flow from widgets, and standardized the project structure with `:shared` and `:uicommon` modules.
* **Bug Fixes:** Fixed a critical issue with the predictive back gesture and corrected a broken widget configuration path.

## Version 1.4.1
*(Released July 15, 2025)*

#### ⌚ Wear OS
* **Play Store Visibility:** Updated build configurations to require watch hardware, improving the app's filtering and visibility in the Play Store.

## Version 1.4.0
*(Released July 15, 2025)*

#### 📱 Phone
* **Experimental Level Screen:** Introduced the Level Screen (Beta) for surface inclination measurement, accessible from the main navigation bar.

#### ⌚ Wear OS
* **Multi-language Support:** Added extensive multi-language support to the Wear OS application, including localized strings for all settings and UI components.

## Version 1.3.2
*(Released July 5, 2025)*

#### 📱 Phone
* **UI Enhancements:** Enhanced weather cards with new localized precipitation icons and a smoother animated wind indicator.
* **Locale-based Units:** The app now defaults to imperial or metric units based on the user's device locale for a better out-of-the-box experience.

## Version 1.3.1
*(Released July 2, 2025)*

#### 📱 Phone
* **Visual Upgrades:** Introduced new UI enhancements, including gradient backgrounds for subscription cards and scrolling marquee text for long titles.
* **Translation Updates:** Added new translations for several languages.
* **Legacy User Support:** Enabled Pixel Compass+ features for original "Pro" version owners to ensure a smooth upgrade path.

## Version 1.3.0
*(Released July 2, 2025)*

#### 📱 Phone
* **Wind Direction Indicator:** Added a major new feature for Plus users: a wind direction indicator directly on the compass rose.
* **Visual Upgrades:** Implemented significant visual upgrades to all dynamic weather cards and their animations for a more fluid display.

## Version 1.2.0
*(Released June 20, 2025)*

#### 📱 Phone
* **User Onboarding:** Implemented a comprehensive, animated, multi-page user onboarding flow to introduce core features and permission requirements.
* **Refined Animations:** Refined screen transition animations for a smoother navigation experience.
* **Translation Updates:** Added extensive new translations for the onboarding process and other UI elements.

## Version 1.1.0
*(Released June 16, 2025)*

#### 📱 Phone
* **Introducing Pixel Compass+:** A one-time purchase to unlock premium features and support future development.
* **Configurable Home Screen Widgets:** Add a single, versatile widget and configure its content to display Altitude, Compass, Location, or one of six Weather Info cards. All widgets are Material You themed.
* **Technical Implementation:** Integrated Google Play Billing Library v7+ and Jetpack Glance.

## Version 1.0.0
*(Released June 10, 2025)*

#### 📱 Phone
* **Core Functionality:** Initial release featuring True/Magnetic North navigation, integrated elevation data, and interactive compass calibration.
* **Customization:** Added options for Light/Dark/System themes and customizable units.
* **Comprehensive Localization:** Translated the app into 11 languages.
* **Initial Setup:** Implemented an animated splash screen and user-friendly permission flows.