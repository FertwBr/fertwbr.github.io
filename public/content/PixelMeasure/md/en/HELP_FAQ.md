# Pixel Measure — Help & Frequently Asked Questions

Welcome to the official **Pixel Measure** Help & FAQ guide! Pixel Measure turns your Android device into a fast, privacy-first, **100% ad-free** Augmented Reality (AR) measuring instrument powered by **Google ARCore** and Material 3 Expressive design.

## Getting Started {: data-toc-key="getting_started" }

### 1. What permissions does Pixel Measure need?

Pixel Measure is designed with strict data minimization:

- **Camera (Required):** Enables **Google ARCore** so your phone can detect horizontal floors, tables, and vertical walls in real time and anchor 3D measurement points. **Your camera feed is never recorded, saved, or uploaded to any server.**
- **Internet (Optional for Core AR):** Core AR measurements work **100% offline**. Internet access is only used to verify Google Play purchases, run Play Integrity / App Check verification, check legal policy updates, and submit voluntary in-app feedback.
- **No Location Permission:** Pixel Measure never requests GPS or Wi-Fi location access.

### 2. How do I take my first AR measurement?

1. Open **Pixel Measure** (or launch it instantly from the **Quick Settings Tile** or **App Shortcut**) and grant Camera access.
2. Move your phone slowly from side to side while pointing at a well-lit, textured floor, table, or wall.
3. Wait for the **surface dot cloud** to appear—this visual grid confirms ARCore has mapped the surface depth.
4. Aim the central reticle at your starting point. The floating action button (**"+"**) morphs smoothly when targeting a valid spatial surface—tap it to place your first anchor.
5. Move your phone to the endpoint and tap **"+"** again to complete the segment. The live **distance chip** appears directly at the 3D midpoint of the line.
6. After placing the second point of a segment, the reticle automatically detaches so you can start a new independent measurement—or snap directly onto an existing point to continue a multi-segment path.

## Spatial Tools, Snapping & 3D Extrusion {: data-toc-key="tools" }

### 1. Magnetic Point Snapping & Smart Angle Snap

- **Magnetic Point Snapping & Welding:** Moving the reticle close to an existing anchor locks onto it cleanly using spatial hysteresis (preventing accidental jitter or rubber-banding). Vertices placed within **5 cm** of an existing anchor automatically weld together for airtight corners.
- **Smart Angle Snap (0°, 90°, 180°):** Toggle **Smart Angle Snap** in **Quick Settings** to magnetically align consecutive segments to straight lines (`0°` / `180°`) or right angles (`90°`), guided by a live visual protractor and dashed alignment lines.

### 2. 3D Volume Extrusion (Push / Pull)

When your measurement segments form a closed horizontal or vertical polygon, Pixel Measure automatically detects the closed shape. You can use **Push / Pull** extrusion to pull the surface vertically or horizontally into a **3D volume**, or translate objects across the horizontal plane to inspect spatial dimensions in three dimensions.

### 3. Precision Dragging, Segment Details & Undo

- **Precision Crosshair:** Touching and dragging an anchor switches the standard reticle into a fine-lined precision crosshair directly beneath your finger for exact micro-adjustments.
- **Segment Details Sheet:** Tap any measurement distance chip to open **Segment Details**, where you can inspect exact values in both **Metric** and **Imperial** units simultaneously or delete that specific segment.
- **Snapshot Undo & Clear All:** Tap **Undo** to step backward through your spatial graph (restoring deleted segments, anchors, and polygons cleanly), or tap **Clear** to reset the workspace with a confirmation safeguard.
- **Exit Protection:** If you have active measurements on screen, Pixel Measure asks for confirmation before discarding them (with a *"Don't show again"* option).

## Accuracy, AR Guidance & Power Saving {: data-toc-key="accuracy" }

### 1. Best Practices for Accurate AR Measurements

AR measurement relies on real-time computer vision and motion tracking. For the highest accuracy:

- **Use Good Lighting:** Dim or dark rooms prevent ARCore from tracking visual features.
- **Aim at Textured Surfaces:** Wood grain, tiles, rugs, and patterned surfaces track far better than plain white walls.
- **Avoid Mirrors & Glass:** Highly reflective or transparent surfaces scatter depth estimates.
- **Move Smoothly:** Sweeping your phone slowly lets ARCore build a dense, stable 3D surface map.
- **Verify Critical Work Physically:** Always double-check construction, renovation, or safety-critical dimensions with a physical tape measure.

### 2. Understanding AR Guidance Prompts

When tracking conditions degrade, Pixel Measure displays real-time guidance banners:

- *"Move your phone left and right"* — Keep panning slowly so ARCore can detect planes.
- *"Environment is too dark"* — Increase room lighting.
- *"Move your device slower"* — Reduce sudden motion to avoid motion blur.
- *"Look at a surface with more details"* — Aim at an area with visible texture or edges.
- *"Reacquiring tracking…"* — Hold steady for a moment while ARCore relocalizes your existing anchors.

### 3. Automatic Power Saving Mode

AR rendering is camera-intensive. After **45 seconds of inactivity**, Pixel Measure automatically activates **Power Saving Mode**, pausing heavy AR processing over a blurred snapshot of your last frame to reduce battery drain and device heat. Tap anywhere or move your phone to resume measuring instantly. You can also toggle **Keep Screen On** under **Settings > Display & Units**.

## Units, Regional Formats & Customization {: data-toc-key="units_settings" }

- **Quick Settings Sheet:** Tap the Quick Settings button right from the measurement screen to switch **Metric (m, cm)** vs. **Imperial (ft, in)**, toggle **Single Unit Mode**, or enable/disable **Smart Angle Snap** without losing your current session.
- **Single Unit Mode:** Locks measurement labels to a single consistent unit (for example, displaying everything strictly in centimeters instead of mixing meters and centimeters).
- **Use Regional Formats:** Automatically sets your measurement system and decimal separator (dot vs. comma) based on your device's locale and network region, or turn it off under **Settings > Display & Units** to customize each unit manually.
- **Themes & Night Vision:** Free users enjoy **Dynamic (Auto / Material You)** theming plus the free **Night Vision (Red Light)** palette, along with **Light**, **Dark**, or **System** theme modes and **Rounded Navigation Bar** customization.
- **Haptic Feedback:** Tactile confirmation for placing points, snapping to angles, dragging anchors, and toggling controls (with customizable intensity levels in Pixel Measure+).

## Pixel Measure+ & Licensing {: data-toc-key="plus" }

### 1. Is Pixel Measure really 100% ad-free?

**Yes.** Every core AR measurement tool—including unlimited real-time 3D measurements, floor and wall detection, Smart Angle Snap, flexible units, and Night Vision—is **100% free and ad-free**, with no artificial limits and no tracking.

### 2. What is included in Pixel Measure+?

Upgrading to **Pixel Measure+** (Lifetime one-time purchase) supports independent ad-free development and unlocks optional customization extras:

- **Exclusive Themes & Pure Black AMOLED:** Unlock custom Material 3 color palettes (*Pixel Blue*, *Emerald*, *Sunset*, *Royal Purple*, *Crimson*, *Ocean*, *Sakura*, *Earth*) and true-black **AMOLED** dark mode.
- **Custom Haptic Intensity:** Fine-tune vibration strength across **Light**, **Medium**, and **Strong** profiles.
- **Upcoming Plus Extras:** Early access to future Plus features on our roadmap—such as visual measurement cards, exports, and home screen widgets—as they roll out.
- **30-Day Local Settings Backup:** If a Plus entitlement ever becomes inactive, Pixel Measure automatically saves a **strictly local backup** of your Plus preferences on your device. Upon reactivating Plus while the app remains installed, you have **30 days** to restore or discard those settings.

## Troubleshooting & FAQ {: data-toc-key="troubleshooting" }

### App Verification & Security Errors

- **"Incorrect Date & Time" (`CLOCK_SKEW`):**
    - Secure HTTPS connections and Firebase verification require accurate device time.
    - **Fix:** Tap **Date & Time Settings** directly on the error screen (or open Android **Settings > System > Date & time**), enable **Automatic date & time** and **Automatic time zone**, then reopen Pixel Measure.
- **"Unofficial Version Detected" / App Verification Failed (`UNAUTHENTICATED`, `FAILED_PRECONDITION`, or Play Integrity error):**
    - Pixel Measure uses **Google Play Integrity** and **Firebase App Check** to protect purchase verification and backend support forms from tampered APKs.
    - **Fix:** Ensure Pixel Measure was installed from the official **Google Play Store**, update Google Play Services, and confirm automatic date & time are enabled. Legitimate offline users are **never** locked out—already-verified Plus licenses work completely offline via signed cryptographic tokens.

### Camera & ARCore Issues

- **"Camera Unavailable" Error:**
    - Another app may be using the camera, permissions may be restricted by device policy, or the camera sensor may need a reset. Close background camera apps, verify Camera permission in Android Settings, and tap **Try Again**.
- **ARCore Not Supported or Outdated:**
    - Make sure **Google Play Services for AR** is installed and up to date from the Google Play Store, and confirm your device model is officially ARCore-certified.

### Restoring Pixel Measure+ Purchases

- If you reinstalled the app, cleared storage, or switched phones, open **Settings > Pixel Measure+** and tap **Restore Purchases** while signed into the Google account used for the original purchase. Ensure you have an active internet connection so Google Play can re-verify your license and refresh your offline token.

## Support & Feedback {: data-toc-key="support" }

- **In-App Feedback (Recommended):** Open **Settings > About & Help > Send Feedback** to report bugs, crashes, performance issues, translation fixes, or refund requests. Supports automatic draft saving, up to **7 MB** of screenshots/attachments, and optional device diagnostics. If app verification blocks the cloud form, an email fallback button appears automatically.
- **Website Portal & Feedback:** [https://apps.fertwbr.com](https://apps.fertwbr.com)
- **Support Email:** [support@fertwbr.com](mailto:support@fertwbr.com)

## Legal & Privacy {: data-toc-key="privacy" }

Your camera feed and measurements never leave your device. Review our full legal documents anytime:

- **Privacy Policy:** [https://apps.fertwbr.com/pixelmeasure/privacy](https://apps.fertwbr.com/pixelmeasure/privacy)
- **Terms of Use:** [https://apps.fertwbr.com/pixelmeasure/terms](https://apps.fertwbr.com/pixelmeasure/terms)

Thank you for choosing **Pixel Measure**!