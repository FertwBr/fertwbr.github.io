# Pixel Pulse Roadmap {: data-toc-key="top" }

Welcome to the Pixel Pulse roadmap! Our mission is to build the most reliable, beautiful, and intuitive sound meter and hearing health coach for Android. This document outlines our recent launches and future directions.

We believe in continuous improvement. Your feedback is crucial to this process, so if you have ideas or suggestions, we'd love to hear them!
# Pixel Pulse Roadmap {: data-toc-key="top" }

Welcome to the **Pixel Pulse** roadmap! Our mission is to build a reliable, privacy-first, **100% ad-free** sound level meter and hearing health companion for Android and **Wear OS**.

## ✅ Recently Launched (Through Version 1.26.0) {: data-toc-key="launched" }

### **Core Metering, History & Backups**
- **Acoustic Engine v2.1 & Metering:** `AudioRecord` + FFT with Hann window compensation, ±50 dB calibration (with 1.0 dB steps and ±25 dB warnings), `dBA`/`dBC`/`dBZ` weighting, adjustable update speeds, and **Fluid Wave** / **Dynamic Wave** backgrounds.
- **Session History, Recycle Bin & `.ppbk` V2:** 60fps downsampled waveform playback with Auto Speed, multi-filters, image/CSV exports, soft-delete **Recycle Bin** with retention policies and **Delete by Period**, and streaming **V2 `.ppbk`** backups with native C++ encryption and automatic **V1** migration.
- **Performance & Security:** Baseline Profiles (up to 30% faster launches), build optimizations (up to 40% smaller footprint), **30-day local Plus settings backup**, multi-attachment feedback (up to 7 MB), and Firebase App Check / Play Integrity / `CLOCK_SKEW` / offline RS256 JWT verification.

### **Acoustic Health & Wear OS Ecosystem**
- **WHO & ITU-T H.870 Health Analytics:** Background monitoring (5–60 min), **Automatic** multi-device mode with fallback, live dB-colored notifications (including Samsung Now Bar), custom Sleep/Work routines, 90-day detail views, and auto-expiring Smart Health Alerts (`1h` / `2h` / `8h` / `16h`).
- **Standalone Wear OS App & Surfaces:** On-wrist recording, off-body detection, V2 inventory sync, **Tiles**, **Complications**, **Wear OS 7+ Glance Widgets** (WebP previews), on-watch Plus experience with a **3D flippable license card**, and 30-day local Plus restore.

## 🛠️ Upcoming Priorities (Next Releases) {: data-toc-key="future" }

### **Individual Health Analytics Refinements**
- **Deeper Sleep & Noise Budget Analytics:** Enhance individual analysis views—including **Sleep Quality** and **Weekly Noise Budget**—with richer breakdowns, clearer context, and refined visualizations.

### **Community Device Calibration**
- **Community-Shared Device Calibrations:** Enable users to share and browse device-specific microphone calibration offsets contributed by the community (for example, when a user calibrates a specific phone model such as a Galaxy S24 and makes that profile available for others using the same device model).

### **Phone Home Screen Widgets**
- **Android Home Screen Widgets:** Design and introduce configurable home screen widgets for the mobile app (while Wear OS already provides Tiles, Complications, and Wear OS 7+ Glance Widgets).

### **Low-Priority Usability Ideas**
- **Session Tags & Notes *(Low Priority)*:** Optional custom tags and notes on saved sessions for extra organization when reviewing recordings.

## Your Voice Matters {: data-toc-key="feedback" }

This roadmap evolves with your feedback. Share suggestions or report issues via **Settings > About & Help > Send Feedback**, through **[https://apps.fertwbr.com](https://apps.fertwbr.com)**, or by emailing **[support@fertwbr.com](mailto:support@fertwbr.com)**.