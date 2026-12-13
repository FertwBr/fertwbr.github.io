# Roadmap & Vision

Explore the future of **Pixel Compass**. This document outlines our upcoming priorities, planned widget and Wear OS expansions, technical research, and the milestone history of the app across Android and Wear OS.

## 🚀 Current Status: Version 2.0.0 Beta 13 (Road to 2.0.0 Stable)

The **2.0.0** cycle has delivered our biggest architectural and visual leap yet—completing the unified `shared` domain migration, launching the dedicated **Weather Screen** (15 modular blocks, interactive charts, and layout editors) on both **Phone** and **Wear OS**, introducing **Insight Engine 7.0**, **Celestial / Qibla / GPS Waypoint trackers**, modular DataStore persistence with file-backed weather caching, and hardened Firebase App Check / Play Integrity / RS256 JWT verification.

Our immediate focus is finalizing **2.0.0 Stable**, followed by a major overhaul of Home Screen Widgets and Wear OS surfaces.

## 🛠️ Immediate Priorities (Next Updates)

### 🎯 Finalizing Version 2.0.0 Stable
- **Stability & Verification Polish:** Complete final testing across phones, foldables, and Wear OS—including unified app verification, clock skew (`CLOCK_SKEW`) diagnostics, and seamless Wear OS Plus routing.
- **Localization & Performance Audits:** Finalize translations across all supported locales and verify Baseline Profiles and R8 optimizations ahead of the stable rollout.

### 🧩 Phone Widgets Rework & Expansion
- **Widget Architecture Rework:** Redesign and modernize existing Home Screen Widgets for better responsiveness, visual polish, and cleaner configuration flows.
- **Free-Tier Widgets:** Introduce dedicated **Free versions of Home Screen Widgets** so every user can pin core Pixel Compass tools to their launcher.
- **Forecast Widgets:** Add new dedicated widgets for **Daily Forecast** and **Hourly Forecast** capable of actively fetching fresh data.
- **Compass Widget Pointer Toggle:** Add a configuration toggle to show or hide the needle/pointer on the Compass Widget.

### ⌚ Wear OS Surfaces Expansion (Tiles, Complications & Wear OS 7+ Widgets)
- **Existing Surface Refactoring:** Refactor and modernize current Compass and Altitude **Tiles**, **Complications**, and **Wear OS 7+ Glance Widgets** for higher efficiency and deeper customization.
- **New Weather Surfaces for Wear OS:** Build dedicated **Weather Tiles**, **Weather Complications**, and **Wear OS 7+ Weather Glance Widgets** to bring live conditions and forecasts straight to the watch face and carousel.

### 📱 Phone & Shared: Weather & Telemetry Features
- **Air Quality & Allergies:** Integrate Air Quality Index (AQI), Pollen, and Grass data into the dedicated Weather Screen and `InsightEngine` analyzers.
- **Dynamic Speed Card:** Add a dedicated dynamic info card for real-time speed tracking powered by our Accelerometer + GPS sensor fusion engine.

## ⚙️ Technical Research & Long-Term Exploration

- **1Hz Android Widget & Sensor Limitation Study:** Research compliant approaches (such as foreground service coordination and event-driven intent updates) to push past Android's 1-second (`1Hz`) update ceiling for smoother real-time home screen sensor widgets without impacting battery life.

## 📜 Version History (Summary)

*Track the thematic evolution of Pixel Compass. This is a high-level summary of our major milestones.*

| Version    | Title | Key Highlight |
|:-----------| :--- | :--- |
| **2.0.0**  | *The Weather, Trackers & Architecture Update* | Dedicated Weather Screen (15 blocks & editors) on Phone & Wear OS, Insight Engine 7.0, Celestial/Qibla/Waypoint trackers, Firebase Cloud Functions + RS256 JWT security, and modular `shared` architecture. |
| **1.22.0** | *The Hub & Auto-Healing Update* | At-a-Glance system hub, widget intelligence, Wear OS 7+ Glance widgets (Compass & Altitude), and Altitude Auto-Healing. |
| **1.21.0** | *The Wind & Control Update* | Advanced wind customizations (Beaufort/Knots), severe weather alert cooldowns, Red North highlight, and customizable FAB. |
| **1.20.0** | *The Level & Physics Update* | Precision Gravity Level tool, native AGSL liquid shaders, 3D volumetric tutorials, Flip-to-Align sensory feedback, and Wear OS Linear Level. |
| **1.19.0** | *The Intelligence & Redundancy Update* | Smart Weather Alerts, OpenWeatherMap fallback engine, magnetic interference detection, and hardware magnetometer enforcement. |
| **1.18.0** | *The Customization Update* | Drag-and-drop Edit Mode, Regional Formats engine, in-app Feedback system, and configurable Wear OS Compass Arcs. |
| **1.17.0** | *The Expressive & Insight Update* | Material 3 Expressive design system, touch-scrubbable charts, Insight Engine 6.0, and Wear OS Live Complications. |
| **1.16.0** | *The Power & Altitude Update* | Adaptive Power System, advanced meteorological insights, and dedicated Altitude Complications/Tiles for Wear OS. |
| **1.15.0** | *The Professional Update* | Mechanical Haptics, NATO Mils, Baseline Profiles, advanced calibration UI, and Ecosystem Deep Links. |
| **1.14.0** | *The Clock Update* | Native Clock Widget customization, cloud preview wallpapers, and 9 new Wear OS color themes. |
| **1.13.0** | *The Theme Update* | Pure Black AMOLED mode, expanded color palettes, and redesigned "What's New" experience. |
| **1.12.0** | *The Real-Time Update* | High-frequency widget updates, custom widget shapes, and Insight Engine 4.0. |
| **1.11.0** | *The Forecast Update* | Unified forecast panels, Google Weather V4 icons, and Wear OS precision calibration tools. |
| **1.10.0** | *The Detail Update* | Interactive detail panels with hourly charts, GPS formats, and manual altitude calibration. |
| **1.9.0**  | *The Expressive Update* | Material 3 Expressive card shapes, At a Glance widget debut, and Plus settings backup. |
| **1.8.0**  | *The Wear OS Update* | Compass Tile ("Snapshot-and-Launch") and lifecycle-aware watch battery management. |
| **1.7.0**  | *The Altitude Update* | Dedicated altitude settings, lifetime purchase option, and Wear OS interactive level. |
| **1.5.0**  | *The Wear OS Launch* | Standalone Wear OS companion app and responsive Jetpack Glance widgets. |
| **1.0.0**  | *Genesis* | Core compass functionality, True North support, and Material You foundation. |