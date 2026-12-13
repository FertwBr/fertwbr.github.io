# Pixel Measure Roadmap {: data-toc-key="top" }

Welcome to the **Pixel Measure** roadmap! Our goal is to build the cleanest, fastest, and most privacy-respecting AR measurement tool for Android—keeping core measurements **free, offline, and 100% ad-free** while expanding into advanced spatial utilities.

## ✅ Current Foundation (Version 1.0.0 Alpha) {: data-toc-key="launched" }

The core spatial engine and Material 3 Expressive foundation already implemented in the Alpha builds:

### **Core AR & Spatial Geometry**
- **ARCore Spatial Engine:** Real-time distance and multi-segment path measurement across horizontal floors and vertical walls with Depth API support and a 50,000-point persistent surface dot cloud.
- **Custom Zero-Churn Projection Pipeline:** Direct 3D-to-2D Canvas rendering with near-frustum Z-clipping (`-0.05f`), reused `Path` / matrix buffers, and `ThreadLocal` projection caches for smooth 60–120fps performance.
- **Smart Snapping & 3D Extrusion:** Magnetic point snapping with spatial hysteresis, 5 cm vertex welding, orthogonal **Smart Angle Snap** (0°, 90°, 180°), DFS polygon detection, 3D Push/Pull extrusion, precision drag crosshairs, and snapshot-based Undo.
- **Smart UX & Efficiency:** `SegmentDetailsSheet`, Quick Settings with **Single Unit Mode**, automatic Regional Formats, 45-second AR Power Saving overlay, AR guidance banners, Quick Settings Tile, and App Shortcuts.

### **Privacy, Security & Personalization**
- **100% On-Device & Ad-Free:** Zero camera recording, zero location tracking, and zero ads.
- **Material 3 Expressive & Pixel Measure+:** Dynamic Material You, free Night Vision (Red Light), Plus-exclusive color palettes and Pure Black AMOLED, custom haptic intensity levels, and 30-day local Plus settings backup.
- **Hardened Verification:** Firebase Cloud Functions v2, Anonymous Auth, Play Integrity, Firebase App Check, `CLOCK_SKEW` diagnostics, and offline RS256 JWT validation.

## 🛠️ Upcoming Priorities (Road to 1.0.0 & Post-Launch) {: data-toc-key="upcoming" }

Features actively planned for upcoming updates before and after the stable 1.0.0 launch:

- **Measurement History & Project Organization:** Save, organize, and revisit completed measurements and room sessions locally on your device.
- **Quick Shape Generators:** Drop geometric shapes (such as rectangles and triangles) onto mapped surfaces to calculate total areas and perimeters instantly.
- **Custom 3D Object Fitting Library:** Create virtual 3D bounding boxes with exact dimensions (Width × Height × Depth) to preview whether furniture or appliances fit in a real space.
- **Visual Measurement Cards & Exports (PDF / CSV):** Generate clean visual summary cards and export session dimensions to PDF or CSV for sharing with contractors, designers, or roommates.
- **Home Screen Widgets:** Quick-launch and measurement companion widgets built with Jetpack Glance.
- **Global Localization:** Expand full multi-language translations across all supported locales ahead of stable release.

## 🧭 Future Directions (Long-Term Exploration) {: data-toc-key="future" }

Concepts we are exploring for future major releases:

- **2D Floorplan Generation:** Automatically convert measured AR polygons into clean top-down 2D floorplan drawings with wall lengths and openings.
- **Multi-Room Connectivity:** Stitch adjacent room measurement sessions into a unified property layout.
- **Hardware Depth / ToF Optimization:** Deeper utilization of dedicated Time-of-Flight and multi-camera depth sensors on supported Android flagships.
- **Voice Annotations:** Attach quick voice notes (e.g., *"Kitchen Window"*) to individual measured segments.
- **Optional Encrypted Backup:** Opt-in, user-controlled encrypted backup for migrating saved measurement sessions across devices.

## Your Voice Matters {: data-toc-key="feedback" }

This roadmap evolves with community feedback. Share ideas or report bugs anytime via **Settings > About & Help > Send Feedback**, through our website at [https://apps.fertwbr.com](https://apps.fertwbr.com), or by emailing **[support@fertwbr.com](mailto:support@fertwbr.com)**.