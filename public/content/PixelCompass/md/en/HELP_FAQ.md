# Pixel Compass — Help & Frequently Asked Questions

Welcome to the official **Pixel Compass** Help & FAQ guide! Whether you are using Pixel Compass on an Android phone, tablet, foldable, or **Wear OS** smartwatch, this guide covers every feature, sensor tool, customization option, and troubleshooting step so you can get the most accurate and reliable experience.

## Getting Started {: data-toc-key="getting_started" }

### 1. What permissions does Pixel Compass need and why?

Pixel Compass uses **Precise Location** for its core environmental and geographic features:

- **True North & Magnetic Declination:** Calculates local magnetic declination via Android's `GeomagneticField` so your compass can point to geographic True North instead of Magnetic North.
- **Celestial, Qibla & Waypoint Bearings:** Computes real-time Sun, Moon, Qibla, and GPS Waypoint directions locally on your device.
- **Weather, Location Name & Elevation:** Fetches hyper-local weather conditions, forecasts, reverse-geocoded place names, and topographical altitude baselines.
- **Background Widgets & Smart Alerts (Optional Background Location):** Allows Home Screen Widgets, Wear OS Tiles/Complications, and Smart Weather Alerts to stay up to date when the app is closed.

For **At a Glance System Insights** and optional utilities, the app may request:

- **Notifications (Optional):** Displays foreground sensor status and Smart Weather Alerts.
- **Notification Access (Optional):** Reads live countdowns for running **Timers** and upcoming **Alarms** (within 1 hour) from Google, Samsung, OnePlus, Oppo, Huawei, Vivo, and other native clock apps.
- **Calendar (Optional):** Surfaces your next upcoming calendar event within the next 24 hours on the At a Glance widget.
- **Bluetooth Connect (Optional):** Detects connected headphones, earbuds, and speakers to display device names and battery levels.
- **Camera / Flashlight (Optional):** Detects whether your flashlight is left on (At a Glance widget) and powers optional LED pulses in **Flip-to-Align** leveling mode. Pixel Compass **never** captures photos or videos.

> **Privacy First:** Sensor streams, calendar events, timers, alarms, and Bluetooth states are processed **100% locally on your device** and are never uploaded or tracked. Pixel Compass is **100% ad-free** across all plans.

### 2. Understanding the Main Compass Screen

- **16-Point Compass Rose:** Displays granular directions (such as `NNE`, `SSW`, `WSW`) alongside your live heading in **Degrees (360°)** or **NATO Mils (6400)**, with automatic **tilt compensation** when holding your phone upright (pitch above 45°).
- **Circular Data Arcs:** Four customizable corner arcs around the dial that can display **Altitude**, **Incline**, **Latitude**, **Longitude**, **Speed** (using Accelerometer + GPS sensor fusion), **Atmospheric Pressure**, **Time**, or remain **Empty**.
- **Interactive Compass & Long-Press:** Tap the compass to open the **Compass Detail Panel** (sensor accuracy, True North toggle, calibration) or **long-press the compass** to toggle True North instantly.
- **Smart Status Pill & Status Sheet:** Tap the status pill in the top bar (e.g., *Calibration Needed*, *True North*, *Low Power*, *Altitude Status*) to expand an interactive **Status Sheet** with explanations and one-tap controls.
- **Dynamic Info Cards & Contextual Pager:** A customizable grid below the compass showing live location, weather metrics, pressure, time, and auto-rotating smart insights. Tap any card to open its interactive detail panel.
- **Custom Floating Action Bar (FAB):** Drag and drop your favorite quick actions—True North, Calibration, Theme Toggle, Keep Screen On, Mechanical Haptics, Low Power Mode—via **Settings > Customization**, or hide the FAB completely for a distraction-free view.
- **Interactive Edit Mode:** Enter Edit Mode from the top bar to drag and drop Dynamic Cards, tap individual elements (Compass, Arcs, Cards, Status Icons) to customize them in real time, and use **Undo / Redo / Reset** before saving.
- **Foldables, Tablets & Custom App Screens:** Supports **Navigation Rail**, **Tabletop Mode**, and **Book Mode** on foldables, plus a **Mirror Layouts** toggle in **Settings > User Experience**. You can also hide or re-enable the **Weather** or **Level** tabs anytime under **Settings > User Experience > App Screens**.

## Compass Trackers, Celestial & Waypoint Navigation {: data-toc-key="compass_trackers" }

Pixel Compass projects live directional indicators directly onto the compass perimeter. Configure them from the **Trackers** tab in the Compass Editor or **Settings > Compass > Trackers & Indicators** (on both Phone and Wear OS).

- **Sun & Moon Trackers (Free):** Projects real-time solar and lunar azimuth and elevation around the dial, with dynamic vector icons that reflect the current **Moon Phase** and twilight state.
- **Qibla Direction (Free):** Calculates the exact Great-Circle bearing toward Mecca. It is **enabled automatically by default** for users in eligible regions (based on SIM/locale), and **anyone anywhere in the world can turn it on or off at any time** directly from the Trackers tab or Compass Settings—no special mode required.
- **Wind Direction Indicator (Plus):** Adds a live wind vane directly onto your compass rose showing the direction the wind is blowing from.
- **GPS Waypoint Navigation (Plus):** Enter any target **Latitude and Longitude** to project a live Great-Circle bearing toward your destination on the dial.
  - **On Phone:** Uses a segmented GPS input field supporting **DD** (Decimal Degrees), **DDM** (Degrees & Decimal Minutes), and **DMS** (Degrees, Minutes, Seconds), plus a **Smart Clipboard** button that automatically parses pasted coordinates.
  - **On Wear OS:** Uses native **RemoteInput** (keyboard or voice-to-text) with instant format validation.
  - *Note:* Waypoint tracking provides a straight-line geographic bearing and does not calculate road routing or terrain obstacles.
- **Smart Peripheral Clustering:** When multiple tracker icons overlap with each other or with cardinal letters (`N`, `E`, `S`, `W`), Pixel Compass automatically groups and shifts them along clean repulsion stems so every icon stays readable.
- **Compass Layout Priority:** Choose between **Balanced**, **Emphasize Data (Arcs)**, or **Emphasize Compass** to dynamically scale the compass rose, arcs, and peripheral icons on both Phone and Wear OS.

## Dedicated Weather Screen & Layout Editor {: data-toc-key="weather" }

Version 2.0.0 introduces a dedicated, customizable **Weather** tab on both **Phone** and **Wear OS** powered by a multi-tier environmental engine.

### 1. Modular Weather Blocks (15 Types)

- **Included in Free:** **Current Conditions** (with Feels Like and Temperature Range bar), **Wind** (speed, gusts, direction, Beaufort scale, interactive mini compass), **Precipitation**, **UV Index** (with safe burn-time guidance), **Solar Intensity**, **Humidity** (with thermal comfort analysis), **Cloud Cover**, **Visibility**, **Dew Point**, **Time**, **Atmospheric Pressure**, and **Location** (coordinates, altitude, hemisphere, season).
- **Unlocked with Pixel Compass+:**
  - **Hourly Forecast** (next 24 hours) and **Daily Forecast** (7–10 day outlook) blocks.
  - **Sun & Moon Block** with an interactive, hemisphere-aware **Sun & Moon Path Chart** (automatically adapts Left-to-Right / Right-to-Left paths for Northern and Southern Hemispheres, with a nighttime moon phase dome and live countdown).
  - **Interactive Forecast Charts** inside weather blocks and detail panels—touch and drag (scrub) along any chart with haptic ticks to inspect exact hourly values.
  - **Immersive & Expanded Animated Backgrounds:** Dynamic skies with volumetric hills, seasonal flora, clouds, rain slant physics, snow accumulation, fog, lightning, starry nights, auroras, and seasonal Easter Eggs (such as a melting snowman, boats with night lanterns, airplanes, and meteor showers).
  - **Frosted Glass Transparency & Horizontal Current Layouts:** Real-time frosted glass blur behind cards and expanded horizontal typography arrangements.

### 2. Customizing Your Weather Layout

- **On Phone (2D Masonry Grid Editor):** Long-press any weather block to enter Edit Mode. Drag and drop blocks to reorder them, pull the bottom-right handle to resize blocks across **5 footprints** (**Small**, **Wide**, **Tall**, **Large**, **Extra Large**), add or remove blocks, change **Weather Icon Styles** (**Legacy**, **Vibrant**, **Immersive**), and switch card transparency (**Solid**, **Frosted Glass**, **Auto**). Free and Plus layouts are stored in separate profiles, and foldable devices can either mirror compact/expanded layouts or customize them independently.
- **On Wear OS (On-Watch Editor):** Long-press a block or tap the **Edit EdgeButton** at the bottom of the Weather screen to drag-and-drop reorder blocks, add or remove metrics, undo/redo, or reset your watch layout directly from your wrist.

## Using the Level Tool {: data-toc-key="level" }

The Level Tool hooks directly into your device's dedicated **Gravity Sensor** with low-pass filtering and native **AGSL liquid shaders** (Android 13+) for jitter-free, 60fps surface alignment.

### 1. Flat Mode vs. Linear Mode

- **Flat Mode (Bullseye):** Lay your device face-up on a surface to level in two axes (Pitch & Roll). The fluid bubble dynamically stretches and settles into a morphing center reticle, surrounded by curved arc metrics.
- **Linear Mode (Upright):** Hold your phone vertically or horizontally against a wall, shelf, or picture frame to level along a single edge. If the device tilts away from the wall along the Z-axis, the bubble fades and shrinks to warn you of depth inaccuracy.

### 2. Pro Level Controls & Flip-to-Align

- **Flip-to-Align (Sensory Zero-Vision Leveling — Phone):** Flip your phone face-down or measure out of sight. Pixel Compass guides you toward `0.0°` using **stereo-panned audio beeps** (speeding up as you approach level and playing a chord when aligned), **precision haptics**, and optional **LED flashlight pulses**. Swipe to reveal the floating **Volume Slider** to adjust or mute audio instantly. *(Avoid enabling flashlight assist if you are sensitive to flashing lights.)*
- **Custom Zero (Tare):** Tap **Calibrate** on a slightly sloped reference surface to set that angle as your new relative `0.0°` baseline.
- **Hold Measurement:** Freeze the current angle on-screen and temporarily lock screen orientation so you can read measurements in tight spaces.
- **Immersive Full-Screen & Keep Screen On:** Hide navigation bars for a distraction-free canvas that respects camera cutouts, and keep your display awake during long projects.
- **On-Demand 3D Tutorials:** Long-press any major Level control button (Hold, Haptics, Keep Screen On, Flip, Calibrate) to view an interactive 3D tutorial sheet.
- **Wear OS Level:** Automatically crossfades between **Flat Bubble** and **Linear Liquid Wave** modes on your watch. **Single-tap** to hold/freeze the angle, **double-tap** to set a custom zero, or tap the screen to open the quick action overlay.

## Pixel Compass on Wear OS {: data-toc-key="wearos" }

The Wear OS app runs as a **standalone watch experience** using your smartwatch's native sensors, while syncing your Pixel Compass+ entitlement seamlessly from your paired phone.

- **Full Native Weather & Compass Experience:** Swipe between the **Compass**, **Level**, **Weather**, and **Info** screens—or hide screens you don't use under **Settings > User Experience > App Screens**.
- **Wear OS 7+ Glance Widgets, Tiles & Live Complications:**
  - On **Wear OS 7+**, modern **Glance Widgets** for Compass and Altitude automatically replace legacy Tiles.
  - On earlier Wear OS versions, add **Compass** and **Altitude Tiles** to your watch carousel for instant snapshots.
  - Add **Live Compass** and **Live Altitude Complications** to your watch face, complete with a **Hide Units** option for minimalist dials and automatic zero-drain pausing when your screen turns off or enters Ambient Mode.
- **Themes, Styles & Wrist Controls:** Choose from **9+ Color Themes** (including **Pure Black AMOLED** and free **Night Vision / Red Light**), compass shapes (**Default**, **Modern**, **Sunny**, **Cookie**), **Red North Indicator**, **Compass Inversion (180°)** for right-wrist wearers, customizable **4-Corner Arcs**, and **Time Display Mode**.
- **Smart Battery & Sensor Lifecycle:** Sensors automatically spin down when you swipe away from the compass or level, and **Power Settings** let you enable Always Low Power or Force AMOLED on the watch.
- **Pixel Compass+ on Your Wrist:** Active Plus, Lifetime, or Legacy licenses automatically sync from your phone via Google Play Services (Wearable Data Layer) using an offline-verifiable cryptographic JWT—unlocking watch forecast charts, extended weather blocks, Smart Weather Alerts, Wind & Waypoint dial trackers, and a 3D flippable License Card in **Settings > User Experience**.

## Pixel Compass+ & Widgets {: data-toc-key="plus" }

### 1. What is Pixel Compass+ and why is the app 100% ad-free?

**Pixel Compass is 100% ad-free in every edition, including the Free version.** Upgrading to **Pixel Compass+** unlocks advanced customization, full weather forecasts, home screen widgets, and Wear OS premium tools—while directly covering ongoing third-party Weather and Elevation API costs so the core app can stay free and ad-free.

### 2. Plans & Licenses (Plus, Lifetime & Legacy)

- **Plus Subscription:** Flexible monthly subscription managed via Google Play. Cancel anytime in your Google Play Account settings.
- **Lifetime Purchase:** One-time purchase unlocking the Pixel Compass+ feature set with no recurring payments.
- **Legacy License:** Early supporters who purchased the one-time upgrade **before version 1.7.2** automatically retain lifetime access to the Pixel Compass+ feature set.
- *Note:* Currently, Plus Subscriptions, Lifetime, and Legacy licenses include the same core Plus feature set (future separate add-ons or tiers may be introduced independently).

### 3. Local Settings Backup (30-Day Restore Window)

If your Pixel Compass+ subscription expires, the app automatically saves a **local backup** of your Plus customizations (custom weather grids, card transparency, styles, and preferences) directly on your device.

- The backup is stored **strictly locally on your device** (never uploaded to cloud servers).
- If you reactivate Plus while the app remains installed, you have **30 days** to restore or discard your saved settings via the Settings banner or **Settings > User Experience**.
- Uninstalling the app or clearing app storage permanently deletes this local backup.

### 4. Home Screen Widgets & At a Glance System Hub (Phone)

1. **Add a Widget:** Long-press your home screen, choose **Widgets**, and pick **Pixel Compass** or **At a Glance**.
2. **Classic & Clock Widgets:** Configure **Compass** (Rotating Dial or Fixed North-Up), **Altitude**, **Location**, **Weather**, or the battery-efficient native **Clock Widget Suite** (Analog and Digital faces) in **Classic**, **Modern**, **Cookie**, **Pill**, and **Arch** shapes, plus downloadable cloud preview wallpapers.
3. **At a Glance System Hub:** Displays live weather and smart insights alongside optional local system integrations—**Calendar events**, **Live Timers** (cross-OEM support), **Upcoming Alarms**, **Bluetooth peripheral battery**, **Flashlight alert**, and optional experimental **Battery insights**—with automatic **wallpaper luminance contrast** detection so text stays sharp over any wallpaper.
4. **Best Practices for Reliable Updates:** Set Pixel Compass to **Unrestricted** in Android Battery Settings, grant **Allow all the time** location access if using background widget updates, and enable the optional permissions for any system integrations you turn on.

## Smart Insights & Weather Alerts {: data-toc-key="smart_alerts" }

### 1. Insight Engine 7.0 (Dynamic Cards, Weather Screen & Widgets)

Instead of showing only raw numbers, **Insight Engine 7.0** cross-references current conditions with hourly and multi-day forecasts to surface actionable, deduplicated advice tailored to your display surface:

- **Safety & Alerts:** Thunderstorm risk, heavy rain/snow, hydroplaning risk, dense fog, extreme UV, black ice, pipe freeze, windshield frost, rapid temperature drops (≥8°C), and sudden wind shifts.
- **Health:** Wet-Bulb extreme heat stress, wind chill frostbite warnings, rapid barometric pressure drops (migraine alert), hydration reminders, tropical night / dry sleep alerts, and dry skin protection.
- **Comfort:** Oven Effect, Sauna Effect, Biting Cold, Raw Dampness, Crisp Air, hair frizz risk, static electricity, clothing recommendations, and window ventilation tips.
- **Activity & Observation:** Car wash timing (checks next 3 days for rain), picnic/beach/ski/running weather, outdoor laundry drying, Golden Hour, vivid skies, sun glare, and clear moon phase nights.
- **Filter Categories:** Choose exactly which categories appear in **Settings > Dynamic Cards** (or **Smart Alerts** on Wear OS).

### 2. Smart Weather Alerts (Push Notifications — Plus)

Available on both **Phone** and **Wear OS**, Smart Weather Alerts monitor severe weather, precipitation transitions (starting, stopping, prolonged rain/snow), health risks, and **Astronomy events** (60 minutes before sunrise or sunset).

- **Self-Destructing Notifications:** Time-sensitive alerts automatically expire and dismiss themselves once the weather event starts so you never see stale notifications.
- **Smart Per-Category Cooldowns:** Prevents notification fatigue during multi-day storms while ensuring critical warnings are never suppressed by lower-priority alerts.
- **Deep Links:** Tapping a weather notification opens the exact related weather card or detail view.

## Altitude & Calibration {: data-toc-key="altitude" }

### 1. How is altitude calculated?

Pixel Compass uses a multi-source altitude engine designed for accuracy and hardware compatibility:

- **Barometer (Primary):** Uses your device's atmospheric pressure sensor with **Sea Level Pressure (P0)** math to track smooth, real-time elevation changes.
- **Google Elevation API (Baseline):** Periodically fetches topographical ground elevation while the app is in the foreground to establish an accurate baseline for the barometer.
- **Hybrid GPS Fallback (No Barometer Required):** If your phone or watch does not have a physical barometer, Pixel Compass automatically tracks elevation using a mathematical GPS offset baseline captured at calibration time—no crashes and no broken displays.

### 2. Manual Calibration, Confidence Levels & Auto-Healing

- **Automatic vs. Smart Refresh:** Most of the time, altitude calibrates automatically when you travel significant distances. You can trigger a manual refresh in **Settings > Altitude** (the app will tell you if your reference is already optimized to save battery).
- **Manual Calibration (Meters or Feet):** If you know your exact elevation (from a trailhead sign or topographic map), enter it manually in **Settings > Altitude** to override automatic checks.
- **Confidence Levels (Barometric Drift):** Because weather fronts alter atmospheric pressure over time, Pixel Compass monitors calibration age and displays a **High**, **Medium**, or **Low** confidence indicator with drift warnings.
- **Altitude Auto-Healing:** When you manually calibrate your altitude, Pixel Compass anchors those coordinates locally. If you leave and later return within **50 meters** of that anchor point, **Auto-Healing** silently updates your barometric pressure baseline to eliminate drift automatically.

### 3. How to Calibrate the Compass (Magnetometer) & Magnetic Interference

If the needle is stuck, drifting, or inaccurate:

1. Remove any **magnetic phone case, MagSafe accessory, or magnetic watch band**, and step away from metal desks, cars, speakers, or power cables.
2. Tap **Calibrate** on the Compass screen and move your device in a slow **figure-eight (∞)** motion while rotating it across all three axes.
3. **Live Magnetic Interference Detection:** Pixel Compass measures raw magnetic field strength in microteslas (`µT`). If interference exceeds **85 µT**, a live **Magnetic Interference** warning banner appears with step-by-step guidance.

## Power Modes, Regional Formats & Time Display {: data-toc-key="power_units" }

- **Adaptive Power System:** Automatically balances accuracy and battery life across four modes—**Normal**, **Low Power**, **Offline**, and **Offline & Low Power**. Under **Settings > Power**, you can manually force Low Power, override system Battery Saver, disable animations, or **Force Pure Black AMOLED**.
- **Smart Regional Formats:** Automatically configures **Temperature (°C / °F)**, **Distance & Speed (Metric / Imperial, km/h, mph, Knots, Beaufort scale)**, **Pressure (hPa, inHg, mbar, mmHg, atm)**, **12/24-hour clock**, **Hemisphere**, and **Astronomical Season** from your SIM/locale—or disable the master switch to override every unit individually.
- **Time Display Mode (Phone & Wear OS):** Located in **Settings > Display & Units**, lets you choose whether weather charts and timestamps show **Device Local Time** or **Location-based Time** (automatically formatted in the queried location's IANA timezone).

## Experimental Features {: data-toc-key="experimental_features" }

**Experimental Features** is an optional opt-in mode built for power users and testers who want early access to upcoming tools, prototypes, and diagnostic utilities before they graduate into standard features.

- **How to Enable:** Open **Settings > About & Help** and **long-press the app version** to reveal the hidden Experimental Features toggle (as well as the detailed build `versionCode`, helpful when reporting bugs).
- **What It Unlocks:**
  - **Early-Stage Features:** Lets you test work-in-progress capabilities marked with a **Beta / Experimental** badge, such as **Battery Insights** in the At a Glance widget (showing charging estimates, low battery warnings, and Battery Saver status).
  - **Widget Diagnostics:** Unlocks the **Widget Debug Panel** inside Widget Settings so you can inspect active widget IDs, configurations, and sync states.
  - **Preview Toggles:** Occasionally exposes upcoming customization or behavior options while they are still being refined.
- **Good to Know:** Because experimental features are still under active development, they may change, behave differently across Android manufacturers, or be removed in future updates. You can turn Experimental Features off at any time without affecting your core settings.

## Troubleshooting & FAQ {: data-toc-key="troubleshooting" }

### App Verification & Security Errors

- **"Incorrect Date & Time" (`CLOCK_SKEW`):**
  - Secure HTTPS certificates and Firebase authentication tokens require an accurate clock. If your phone or smartwatch date/time is out of sync, weather, elevation, and purchase verification will fail.
  - **Fix:** Tap **Date & Time Settings** on the error screen (or open your device/watch **Settings > System > Date & time**), enable **Automatic date & time** (and **Automatic time zone**), then reopen the app.
- **"Unofficial Version Detected" / App Verification Failed (`UNAUTHENTICATED`, `FAILED_PRECONDITION`, or Play Integrity error):**
  - Pixel Compass uses **Google Play Integrity** and **Firebase App Check** to protect backend weather, elevation, and billing services from modified or pirated APKs.
  - **Fix:** Ensure Pixel Compass was installed directly from the official **Google Play Store**, that Google Play Services is up to date, and that your device date & time are set automatically. If you are legitimately offline, Pixel Compass will **not** lock you out—offline sensors and already-verified Plus features remain usable without internet.

### Pixel Compass+ & Wear OS Sync

- **My Plus features aren't showing on Wear OS (or sync says "Device Unreachable"):**
  - Make sure Pixel Compass is installed on **both** your Android phone and your paired Wear OS watch, and that the watch is actively connected via Bluetooth or Wi-Fi.
  - Open Pixel Compass on your phone so it verifies your Google Play license and refreshes your signed offline token, then open **Settings > User Experience** on your watch and tap **Sync**.
- **I reinstalled the app or cleared storage and lost my Plus status:**
  - Open **Settings > User Experience** on your phone and tap **Restore Purchases** while signed into the Google account used to purchase. Once restored on your phone, it will automatically sync back to your watch.

### Hardware Compatibility & Refunds

- **Why does Google Play say my device is incompatible? (v1.19+ Magnetometer Requirement)**
  - Starting with version **1.19.0**, Pixel Compass strictly requires a physical **magnetometer (compass sensor)** so users without compass hardware are not misled into installing a compass app that cannot function.
  - **Can I keep using v1.18.3?** If you already have v1.18.3 installed on a device without a magnetometer, non-compass features (such as Level and Weather) continue working until that version is eventually deprecated, though it will not receive newer updates.
  - **Refund for Plus users on incompatible devices:** Contact us at **support@fertwbr.com** with your Google Play **Order ID** (e.g., `GPA.xxxx-xxxx-xxxx-xxxxx`) and we will gladly assist with a manual refund even if Google Play's standard refund window has passed.

### Sensors, Widgets & Weather Providers

- **My compass is stuck or pointing the wrong way:**
  - Check for **MagSafe accessories, magnetic clasps, metal cases, or watch straps**, then perform the figure-eight calibration away from electronics. On Wear OS, verify **Settings > Compass > Invert Compass (180°)** matches the wrist and crown orientation you use.
- **My Home Screen Widgets stopped updating:**
  - Set Pixel Compass to **Unrestricted** in Android Battery Settings, verify location permission is set to **Allow all the time** for background updates, and check the **Status & Integrations** health dashboard in Widget Settings.
- **How do Google Weather and OpenWeatherMap fallback work?**
  - Pixel Compass uses **Google Weather** as its primary provider. If your current country or coordinates are unsupported by Google Weather, the app automatically switches to **OpenWeatherMap One Call 3.0** so forecasts stay active—you will see the active provider noted in the footer.
  - Minor differences in available metrics between providers are normal; missing fields are hidden cleanly rather than showing broken data.
- **I still see "Location Not Supported" (and I am a Plus subscriber):**
  - If neither Google Weather nor OpenWeatherMap covers your coordinates, you can hide the Weather tab under **Settings > User Experience > App Screens** or contact **support@fertwbr.com** with your coordinates so we can investigate. If weather was your main reason for subscribing, reach out with your **Order ID** for refund assistance.

## Support & Feedback {: data-toc-key="support" }

- **In-App Feedback (Recommended):** Open **Settings > About & Help > Send Feedback**. Features automatic draft saving, dedicated categories (Bug, Crash, Performance, Widgets & Wearables, Refund, Feature Idea), up to **7 MB** of screenshots/attachments, and optional operational diagnostic logs (capped at 512 KB). If app verification blocks the cloud form, an email fallback button appears automatically.
- **Website Portal & Feedback:** [https://apps.fertwbr.com](https://apps.fertwbr.com)
- **Support Email:** [support@fertwbr.com](mailto:support@fertwbr.com)

## Legal & Privacy {: data-toc-key="privacy" }

We do not sell your data, run ads, or track your location history. Review our full legal documents anytime:

- **Privacy Policy:** [https://apps.fertwbr.com/pixelcompass/privacy](https://apps.fertwbr.com/pixelcompass/privacy)
- **Terms of Use:** [https://apps.fertwbr.com/pixelcompass/terms](https://apps.fertwbr.com/pixelcompass/terms)

Thank you for choosing **Pixel Compass**!