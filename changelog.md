# Release Notes — LocationJoystick

---
## 🚀 Version 5.0.4

### Startup Diagnostics & One-Tap Scope Activation
- **One-Tap "Activate All" Scope Request**: Replaced the manual manager redirect in the startup Xposed Hook Diagnostics dialog with an **"Activate All"** action powered by API 102 scope requests, prompting a system notification to enable all missing core scopes automatically.
- **Live Activation Confirmation & Reboot Notice**: Automatically refreshes hook status badges upon approval, displays an immediate success confirmation banner and toast once all required scopes are active, and highlights an explicit **Full Device Reboot Required** notice whenever System Server is newly activated.


## 🚀 Version 5.0.3

### Google Maps Compass & Fused Orientation Alignment
- **Full 3D Sensor-Fusion Coherence**: Coupled gravity, accelerometer base tilt, calibrated & uncalibrated magnetometers, and calibrated & uncalibrated gyroscopes into a single physically consistent 3D orientation frame so Google Maps' blue-dot heading cone reliably tracks the live movement direction.
- **Fused Orientation & Android 13+ Heading Support**: Added direct alignment for Google Play Services fused orientation streams and native Android 13+ heading sensors, plus automatic resolution for sensors registered prior to module initialization.

### Community Statistics & Live Chat Presence
- **Resilient About Statistics**: Switched statistics loading to direct public presence aggregation with graceful fallbacks for all user roles and local caching, preventing `—` placeholders during offline states or backend quota limits.
- **Accurate Live Online Counter**: Resolved a startup ordering issue and duplicate listener registration in Chat so presence is updated before querying active users and signed-in users reliably see live online counts instead of `0 Online`.

---

## 🚀 Version 5.0.2

- **Security Improvements**: Enhanced application security and hardening.
- **Dependency Updates**: Updated project dependencies to their latest compatible versions.
- **Xposed Module**: Added the Xposed module description.
- **Bug Fixes**: Fixed various issues and improved overall stability.
- ** Targeted precision update following **v5.0.2**, bringing full 3D compass and fused-orientation alignment for Google Maps alongside resilient local-cached app statistics and accurate live chat presence counts.

---

## 🚀 Version 5.0.1

### GNSS, NMEA, Wi-Fi & Cellular Coherence
- **Expanded 300 km/h Max Velocity Limit**: Raised the maximum adjustable joystick velocity limit from 100 km/h up to **300 km/h** across the floating overlay HUD, settings sliders, quick preset bar (**5 · 18 · 50 · 100 · 300 km/h**), and core Xposed kinematics pipeline (up to 100 m/s / 360 km/h) without speed capping.
- **Native C++ & Google Maps Compass Alignment**: Implemented in-memory `Location` field mutation, Parcel serialization hooks, and `LocationCallback` / `LocationResult` interception along with support for `TYPE_GEOMAGNETIC_ROTATION_VECTOR` and uncalibrated magnetic sensors, ensuring native NDK C++ engines in Google Maps seamlessly orient the map camera and direction cone to the live movement bearing.
- **Multi-Constellation GNSS & NMEA 0183 Precision**: Upgraded simulated satellite geometry to a realistic multi-constellation fix (GPS, Galileo, and GLONASS with constellation-accurate carrier frequencies and thermal signal variation), synchronized active fix counts, corrected UTC centisecond formatting, added realistic geoid separation, and extended full sentence coverage across position and velocity streams.
- **Coherent Wi-Fi RF Environment**: Replaced empty Wi-Fi scan responses with location-anchored, non-colliding locally administered 2.4/5 GHz access point profiles and masked active connection identifiers to prevent physical network leakage.
- **3GPP Cellular Alignment**: Added region-aware carrier and country alignment paired with compliant LTE serving/neighbor cell telemetry and asynchronous cell-update callbacks.
- **Continuous Compass, Quaternion & Location Coherence**: Extended unit-normalized rotation alignment so compass and magnetometer streams remain mutually consistent while stationary and moving, disabled artificial step impulses at vehicle speeds, and ensured complete location accuracy and timestamp metadata across all providers.

### Stability, Live Telemetry & Operations
- **Constant Live Speed & Heading Readouts**: Eliminated intermittent `0.0 km/h` flickering in live telemetry and motion streams during high-frequency joystick and route updates.
- **Role-Based Access Hardening**: Enforced strict fail-closed role resolution across navigation, account switching, and admin views so administrative controls remain exclusively visible to verified administrators.
- **API Monitor & Cloud Efficiency**: Refined the API Rate-Limit Monitor status presentation (`BEREIT / OPTIMAL (200 OK)` with real-time local updates), added native **Vector** framework detection, and introduced batched telemetry synchronization with server-side aggregation counts to minimize backend load.

### Privacy & Build Hardening
- **Zero Advertising / Tracking Permissions**: Removed unused analytics dependencies and all transitive advertising-ID and install-referrer permissions from the release manifest, reducing APK size by ~1.6 MB.
- **Release Diagnostics Sanitization**: Disabled verbose debug trace persistence in release builds and ensured identifiers remain anonymized in local logs.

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

> **Upgrade Note:** Please ensure all required packages are active in your LSPosed / Vector scope and perform a one-time device reboot after updating so the system-level pipeline initializes cleanly.
