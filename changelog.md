# Release Notes — LocationJoystick (v5.0.0)

Major generation release combining a ground-up **"Obsidian Telemetry"** visual redesign, custom bundled typography, a new adaptive launcher icon, realistic road routing, overlay HUD upgrades, environmental sensor coupling, hardened end-to-end security, and a next-generation **Xposed API 102** simulation engine.

---

## 🚀 Version 5.0.0

### Design, Typography & Launcher Identity
- **"Obsidian Telemetry" Redesign**: Completely rebuilt every screen, submenu, modal sheet, and dialog with layered deep-obsidian OLED surfaces, hairline rim lighting, high-contrast status indicators, and consistent Material 3 geometry.
- **New Adaptive Launcher Icon**: Redesigned app icon with layered obsidian/cyan/gold telemetry styling, rounded/squircle/circle raster mipmaps across all densities, dedicated Android 13+ Material You monochrome theming, and a flicker-free obsidian cold-start splash screen.
- **Optimized Bundled Typography**: Embedded **Plus Jakarta Sans** across the entire UI hierarchy for sharp readability and **JetBrains Mono** for live coordinates, version badges, slider readouts, timestamps, and telemetry metrics.

### Navigation, Road Routing & Overlay Controls
- **Street & Footpath Routing Engine**: Added one-click **"Snap to Roads"** with selectable **Walk / Bike / Car** routing profiles so routes follow real footpaths and streets, complete with natural corner deceleration and brief intersection pauses.
- **HUD Speed Presets & Auto-Walk Lock**: Added a compact 1-tap speed preset pill (**5 · 10 · 18 · 50 km/h**) and **Auto-Walk / Direction Lock** directly on the floating joystick overlay so you can lock movement hands-free.
- **Saved Route Library & GPX 1.1 Export**: Save, rename, sort, and load custom routes locally, plus export and share any route as a standard `.gpx` file via the Android Share Sheet.
- **Quick-Settings Tile & Notification Controls**: Added a native Android Quick-Settings Tile and interactive foreground-notification actions (**Pause / Resume · Hide / Show HUD · Stop**) for instant control without opening the app.

### Core Architecture & Compatibility
- **API 102 Engine Migration**: Rebuilt the core runtime to fully align with modern Xposed API 102 specifications, including native framework service integration and seamless hot-reload support.
- **Modern Android Support**: Verified support across Android 14, 15, and 16 (including strict SELinux Enforcing environments) with forward compatibility for upcoming releases.
- **Low-Latency State Synchronization**: Lock-free cross-process state delivery and native remote configuration sync without legacy world-readable storage.

### Location, Environmental Sensors & Telemetry
- **Barometer, Elevation & Magnetometer Coupling**: Automatic local terrain altitude resolution paired with physically derived barometric pressure (hPa) and geomagnetic compass / rotation alignment coupled to the live movement vector.
- **Kinematic Motion & Full Environment Coherence**: Physically calibrated velocity and heading derivation coupled with accelerometer, gyroscope, and step-counter streams, plus consistent GNSS, NMEA, Wi-Fi, and cellular telemetry alignment.
- **Live Telemetry Inspector & Diagnostics Export**: Real-time diagnostics panel in Settings (framework API status, live sequence counter, coordinates, speed, heading, altitude/barometer, simulated satellite count), 1-tap PII-free support diagnostics export for Telegram, and dismissible map alerts when jumping across timezones.
- **Intelligent Auto-Pause Standby**: Optional automatic pause when the screen locks and seamless resume upon unlock to prevent unintended movement drift.

### Security, Privacy & Integrity
- **Verified Updates & Release Integrity**: Enforced signing-certificate verification, anti-downgrade protection, and strict HTTPS host validation for in-app updates — fully compatible with Root, Magisk/KernelSU, and Xposed environments.
- **Hardened Storage & Metadata Sanitization**: Encrypted local credential storage with backup exclusion, isolated configuration boundaries, and automatic stripping of mock indicators and provider metadata extras across outgoing location updates.
- **Backend & Access Hardening**: Tightened server-side authorization rules, role guards, presence privacy isolation, and moderation audit integrity.

> **Upgrade Note:** Please activate all necassary packages in LSposded scope and do a one-time device reboot is recommended after updating to **v5.0.0** so the updated system-level pipeline initializes cleanly.
