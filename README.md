# Fernando Vaz | Portfolio & App Ecosystem Portal

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Cloudflare Pages](https://img.shields.io/badge/Cloudflare%20Pages-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?style=for-the-badge&logo=googlebard&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer%20Motion-111827?style=for-the-badge&logo=framer&logoColor=0055FF)
![Material Design 3](https://img.shields.io/badge/Material%203%20Expressive-7555FA?style=for-the-badge&logo=materialdesign&logoColor=white)

Source code for my personal portfolio and the unified web ecosystem powering **Pixel Compass**, **Pixel Pulse**, **Pixel Measure**, and **Gemini Expressive** — currently running **v4.5.0** on Cloudflare Pages.

**Live Portals:** [fertwbr.com](https://fertwbr.com) · [apps.fertwbr.com](https://apps.fertwbr.com) · [tools.fertwbr.com/geminiexpressive](https://tools.fertwbr.com/geminiexpressive)

---

## Purpose

This repository serves as a production showcase of modern front-end architecture, edge-computed SEO, Material 3 Expressive design discipline, and AI-driven automation:

- **Material 3 Expressive Design System:** Strict flat tonal surface hierarchy (`surfaceContainerLowest` through `surfaceContainerHighest`), dynamic color extraction via `@material/material-color-utilities`, and adaptive navigation across mobile, tablet, and desktop.
- **Multi-Domain Edge Architecture:** Single SPA codebase serving three distinct hostnames with Cloudflare Edge Middleware (`HTMLRewriter`), deterministic canonical URLs, and a serverless URL shortener.
- **Zero-Overhead Multilingual Documentation:** Custom Markdown parsers paired with an incremental **Gemini API** translation pipeline maintaining docs across 6 languages.
- **Full-Stack Serverless Tooling:** Custom Cloudflare Pages Functions powering live Google Play ratings and a 4-step Resend Support Wizard with Base64 attachments.

---

## Technical Highlights

### Multi-Domain Routing, Edge SEO & URL Shortener
- **Domain Strategy:** Hostname-aware routing serving the portfolio at `fertwbr.com`, the Android & Wear OS app hub at `apps.fertwbr.com`, and browser tools at `tools.fertwbr.com`.
- **Cloudflare Edge Middleware (`HTMLRewriter`):** Intercepts HTML responses at the edge to inject route-specific Open Graph tags, Twitter cards, `<title>`, and `theme-color` metadata for every product, changelog, and tool route.
- **Built-in URL Shortener:** Dedicated Cloudflare Pages Function expanding compact share links (e.g., `/s/pc/c/...`, `/compass/beta`, `/pulse/beta`, `/measure/beta`) cleanly without redirect loops.
- **Canonical & Legacy Safeguards:** Deterministic domain mapping for canonical tags, automatic `JSON-LD` (`SoftwareApplication` / `BrowserExtension`) structured data, static crawler fallbacks, and seamless redirects for legacy `fertwbr.github.io` URLs.

### Material 3 Expressive UI & Adaptive Navigation
- **Unified Tonal Surfaces:** Migrated away from legacy glassmorphism and arbitrary radial glows to solid Material 3 Expressive tonal surfaces with consistent light/dark/auto mode persistence and URL seed overrides (`?color=...`).
- **Responsive Navigation Suite:** Dedicated, Framer Motion–animated navigation per breakpoint — `TopBarDesktop` + collapsible `SidebarDesktop` (Drawer/Rail + dual-scroll right portal + dynamic footer offset), `NavbarTablet` (expanding search bar), and `NavbarMobile` (smart primary/secondary row grouping).
- **Cinematic Scrollytelling & Media:** Pure CSS Pixel Phone & Pixel Watch device frames, scroll-driven animations via **Lenis**, and `IntersectionObserver`-driven autoplaying demo videos for browser extensions.

### Secure Distribution (`/download`) & Early Access (`/beta`)
- **Anti-APK Download Portals:** Dedicated localized `/download` views for Pixel Compass, Pixel Pulse, and Pixel Measure featuring latest stable release badges, dynamic hardware requirement checks (Magnetometer, Microphone, ARCore), and proactive warnings against modified third-party APKs.
- **Dedicated Beta Hubs:** `BetaViewer` dynamically filters unstable releases (`alpha`, `beta`, `rc`) directly from Markdown changelogs with clear testing disclaimers and Play Store opt-in intents.

### Markdown Content Engine & Rich Email Sharing
- **Modular Viewers & Parsers:** Dedicated parsers and viewers for Changelogs, Roadmaps (with rich text and responsive Markdown-to-card tables), Help & FAQ, Technical Overviews, Plus comparisons, Privacy Policies, and Terms of Use.
- **Full-Screen Version Routing:** Direct shareable routes (`/changelog/:versionId`) with sequential Previous/Next navigation, platform badges (Phone / Wear OS / Web), and scrollable Table of Contents portals.
- **Rich Email Sharing Engine:** Generates cross-client inline-styled HTML email embeds directly from Markdown release notes with smart topic extraction, plain-text clipboard fallback, and toast feedback.

### Serverless APIs (`/api/feedback` & `/api/rating`)
- **4-Step Support Wizard (`/feedback`):** Context-aware (`?source=`) wizard with `localStorage` draft persistence, client-side validation, Base64 screenshot attachments, and a Cloudflare Pages Function dispatching themed Light/Dark support tickets and localized auto-replies via the **Resend API**.
- **Live Play Store Rating API (`/api/rating`):** Cached Cloudflare Pages Function fetching live star ratings and review counts for the `RatingBadge` component with offline fallbacks.

### AI-Driven Localization Pipeline (6 Languages)
- **Supported Locales:** English (`en`), Portuguese (`pt`), Spanish (`es`), German (`de`), Hindi (`hi`), and Japanese (`ja`), with timezone-aware FlagCDN region mapping (`DynamicLanguageFlag`) and deep-merge English fallbacks.
- **Incremental Gemini Translation:** Custom Node.js automation powered by the **Gemini API** that translates only missing changelog releases while preserving Markdown hierarchy and technical terminology, paired with an interactive `AutoTranslateBadge` letting readers toggle between translated and original English text.

---

## Integrated Product Ecosystem

- **[Pixel Compass](https://apps.fertwbr.com/pixelcompass)** — Navigation, sensor fusion, AGSL Level, and Weather suite for Android & Wear OS.
- **[Pixel Pulse](https://apps.fertwbr.com/pixelpulse)** — Acoustic health, WHO / ITU-T H.870 Noise Dose analytics, and session recorder for Android & Wear OS.
- **[Pixel Measure](https://apps.fertwbr.com/pixelmeasure)** — ARCore spatial ruler with 3D extrusion, 360° model viewer, and poster exports for Android.
- **[Gemini Expressive](https://tools.fertwbr.com/geminiexpressive)** — Material You browser extension for Chrome, Firefox, and Edge enhancing Google Gemini.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Front-end** | React 18, Vite, React Router DOM v6, Modular Semantic CSS |
| **Design & Motion** | Material Design 3 (`@material/material-color-utilities`), Framer Motion, Lenis Scroll |
| **Edge & Serverless** | Cloudflare Pages, Cloudflare Pages Functions, `HTMLRewriter` Middleware |
| **APIs & Automation** | Google Gemini API (`@google/generative-ai`), Resend API, Node.js scripts |
| **Content & Parsing** | `react-markdown`, `remark-gfm`, `rehype-raw`, `rehype-slug`, custom Markdown parsers |

---

## License & Intellectual Property

Copyright © 2026 **Fernando Vaz Bela (fertwbr)**.

The source code and design assets in this repository are **not** intended for redistribution, cloning, or commercial use. This project exists solely as a portfolio and official web portal for the listed applications. See the [LICENSE](LICENSE) file for details.

---

<p align="center">
  Developed by <b>Fernando Vaz</b>
</p>
