<div align="center">

# Location Joystick (v4.3.0)

**High-Performance Location & Environment Simulation for Android**

[![Latest Release](https://img.shields.io/github/v/release/fzer0x/LocationJoystick_V4?label=Latest%20Release&style=for-the-badge&color=2ea44f)](https://github.com/fzer0x/LocationJoystick_V4/releases)
[![Android](https://img.shields.io/badge/Android-9%20%E2%80%93%2016%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/fzer0x/LocationJoystick_V4/releases)
[![Xposed API](https://img.shields.io/badge/Xposed%20API-102-6f42c1?style=for-the-badge)](https://github.com/fzer0x/LocationJoystick_V4/releases)
[![Telegram](https://img.shields.io/badge/Join%20Community-Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/+LTsF8mOwkRE3YzYy)

[English](#english) · [中文](#中文) · [Releases](https://github.com/fzer0x/LocationJoystick_V4/releases) · [Changelog](changelog.md)

<br/>

<img src="https://github.com/fzer0x/LocationJoystick/blob/main/screenshot3.jpg?raw=true" alt="Location Joystick Screenshot" width="320" />

</div>

---

## English

**Location Joystick** is a modern Android location simulation suite built on **Xposed API 102**, featuring a customizable floating joystick overlay, interactive mini-map, route automation, kinematic motion modeling, and full environment coherence — plus a built-in **No-Root Mock Location** mode for devices without Xposed.

### Key Features

#### Operation Modes
- **Xposed API 102 Mode (Recommended):** System-wide and app-level location simulation with real-time cross-process state delivery, native remote configuration, and full **SELinux Enforcing** compatibility.
- **No-Root / Mock Location Mode:** Standalone simulation using Android's Developer Mock Location provider (no Root or Xposed required).

#### Navigation & Overlay
- **Floating Joystick Overlay:** Smooth real-time directional control with persistent screen position, configurable speed, walk/run/cycle presets, opacity (alpha), and scale controls.
- **Interactive Mini-Map:** Resizable overlay map with dark mode, custom tile servers, and offline map tile caching.
- **Route Planner & Loop Mode:** Build multi-waypoint routes with automatic traversal and continuous loop playback.
- **Favorites & Search:** Search locations by name or coordinates, manage favorite spots, and import/export favorites.
- **Custom Visuals:** Selectable joystick and map marker skins, custom image paths, and customizable overlay menu buttons.
- **Multi-Language Support:** English, Deutsch, and 中文.

#### Simulation & Environment Coherence *(Xposed Mode)*
- **System-Wide Pipeline:** Keeps passive, network, fused, and application-level location providers synchronized.
- **Kinematic Motion & Sensor Coupling:** Derives realistic velocity and heading vectors with coupled accelerometer, gyroscope, and step-counter motion feedback.
- **Micro-Jitter & Walking Drift:** Optional latitude-corrected natural drift and randomization radius for organic movement.
- **GNSS, RF & Cellular Coherence:** Synthesizes consistent GNSS satellite status and NMEA streams while aligning Wi-Fi scan and cellular telemetry — active exclusively during simulation and completely transparent when idle.
- **Automatic Metadata Sanitization:** Strips mock indicators and provider metadata extras across outgoing location updates.

---

### Requirements

| Component | Xposed Mode | No-Root Mode |
| :--- | :--- | :--- |
| **Android Version** | Android 9 – 16+ (API 28–36+) | Android 9 – 16+ (API 28–36+) |
| **Root** | Required (Magisk / KernelSU / APatch) | Not required |
| **Xposed Framework** | **Xposed API 102** (e.g. **Vector** or API-102 compatible LSPosed fork) | Not required |
| **SELinux** | Works cleanly under **Enforcing** | Works cleanly under **Enforcing** |

---

### Installation & Setup

#### Option A: Xposed Mode (Recommended)
1. Download and install the latest APK from [GitHub Releases](https://github.com/fzer0x/LocationJoystick_V4/releases).
2. Open your Xposed Manager (API 102, e.g. **Vector**).
3. Enable the **Location Joystick** module.
4. Configure the module scope:
   - **System Framework (`android` / `system`)** — *Required* for system-wide location consistency.
   - **Phone Services (`com.android.phone`)** — *Recommended* for cellular telemetry coherence.
   - **Target Apps** — Select the apps you want to simulate (e.g. Google Maps, Pokémon GO).
5. **Reboot your device** once so the system-level pipeline initializes cleanly.
6. Open **Location Joystick** and grant the requested permissions (*Display over other apps* and *Location*).

#### Option B: No-Root Mode (Mock Location)
1. Install the APK from [GitHub Releases](https://github.com/fzer0x/LocationJoystick_V4/releases).
2. Enable **Developer Options** on your Android device.
3. Go to **Select mock location app** and choose **Location Joystick**.
4. Open **Location Joystick**, enable **Mock Location Mode** in Settings, and grant the required permissions.

---

### Usage
1. Open **Location Joystick** and tap a starting point on the map (or pick a saved favorite / search by address).
2. Adjust speed, altitude, accuracy, randomization, or sensor/drift options in **Settings**.
3. Start the overlay service to show the floating joystick and mini-map.
4. Open your target app and navigate freely using the joystick or an automated route.

---

### Community & Support

<div align="center">

<a href="https://t.me/+LTsF8mOwkRE3YzYy">
  <img src="https://img.shields.io/badge/👉_JOIN_OUR_TELEGRAM_COMMUNITY-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" />
</a>

Get release announcements, configuration help, and community support!

</div>

---

### Disclaimer & License

This software is provided for educational, testing, and development purposes only. You are solely responsible for how you use it.

See the [LICENSE](LICENSE) file for license details.

---

## 中文

**Location Joystick** 是一款基于 **Xposed API 102** 构建的现代 Android 定位与环境模拟工具，提供高度可定制的虚拟摇杆悬浮窗、内置小地图、路线自动巡航、运动学传感器耦合以及完整的环境一致性模拟；同时也内置了 **无需 Root / Xposed 的模拟定位模式**。

### 核心功能

#### 双模式运行
- **Xposed API 102 模式（推荐）：** 系统级与应用级同步定位模拟，支持低延迟跨进程实时状态同步、原生远程配置，并在 **SELinux Enforcing** 模式下稳定运行。
- **免 Root / 模拟定位模式：** 通过系统开发者选项中的模拟位置提供器运行，无需 Root 或 Xposed 框架。

#### 导航与悬浮窗体验
- **虚拟摇杆悬浮窗：** 实时平滑操控方向，支持自动记忆位置、自定义速度、步行/跑步/骑行预设、透明度（Alpha）及缩放比例调节。
- **交互式小地图：** 悬浮窗内置可缩放地图，支持深色模式、自定义地图瓦片源与离线瓦片缓存。
- **路线规划与循环模式：** 支持多航点路线规划、自动行走与循环巡航。
- **收藏夹与搜索：** 支持地址/坐标搜索、常用位置收藏以及收藏夹导入/导出。
- **外观自定义：** 内置多种摇杆与标记皮肤，支持自定义图片路径与悬浮菜单按钮配置。
- **多语言界面：** 支持中文、English 与 Deutsch。

#### 定位与环境一致性模拟 *（Xposed 模式）*
- **系统级定位管线：** 保持 Passive、Network、Fused 与应用层定位数据全局一致。
- **运动学与传感器耦合：** 自动计算实时速度与航向，并耦合加速度计、陀螺仪及计步器数据以呈现自然步态。
- **微抖动与自然漂移：** 可选按纬度校正的自然随机偏移与行走微漂移。
- **GNSS、Wi-Fi 与基站一致性：** 合成一致的 GNSS 卫星状态与 NMEA 数据流，并在模拟开启期间同步过滤 Wi-Fi 扫描与基站遥测；关闭模拟时完全透明，不影响日常使用。
- **自动元数据清理：** 自动清理输出定位数据中的模拟标记与附加元数据。

---

### 系统要求

| 项目 | Xposed 模式 | 免 Root 模式 |
| :--- | :--- | :--- |
| **Android 版本** | Android 9 – 16+（API 28–36+） | Android 9 – 16+（API 28–36+） |
| **Root 权限** | 需要（Magisk / KernelSU / APatch） | 不需要 |
| **Xposed 框架** | **Xposed API 102**（如 **Vector** 或兼容 API 102 的 LSPosed 分支） | 不需要 |
| **SELinux** | 完整支持 **Enforcing** 模式 | 完整支持 **Enforcing** 模式 |

---

### 安装与配置

#### 方式一：Xposed 模式（推荐）
1. 前往 [GitHub Releases](https://github.com/fzer0x/LocationJoystick_V4/releases) 下载并安装最新版 APK。
2. 打开支持 API 102 的 Xposed 管理器（例如 **Vector**）。
3. 启用 **Location Joystick** 模块。
4. 配置模块作用域：
   - **系统框架（`android` / `system`）** — *必选*，用于系统级定位一致性。
   - **电话服务（`com.android.phone`）** — *推荐*，用于基站遥测一致性。
   - **目标应用** — 勾选需要模拟定位的应用（例如 Google 地图、Pokémon GO 等）。
5. **重启一次设备**，使系统级管线正常初始化。
6. 打开 **Location Joystick** 并授予所需权限（悬浮窗权限、定位权限）。

#### 方式二：免 Root 模式（模拟定位）
1. 从 [GitHub Releases](https://github.com/fzer0x/LocationJoystick_V4/releases) 下载并安装 APK。
2. 在手机设置中开启 **开发者选项**。
3. 在 **选择模拟位置信息应用** 中选择 **Location Joystick**。
4. 打开 **Location Joystick**，在设置中开启 **模拟定位模式** 并授予所需权限。

---

### 使用方法
1. 打开应用，在地图上点选起始位置（或通过搜索 / 收藏夹快速定位）。
2. 在 **设置** 中按需配置速度、海拔、精度、随机偏移或漂移选项。
3. 启动悬浮窗服务以显示摇杆与小地图。
4. 打开目标应用，使用摇杆或自动路线开始移动。

---

### 社区与支持

<div align="center">

<a href="https://t.me/+LTsF8mOwkRE3YzYy">
  <img src="https://img.shields.io/badge/👉_加入我们的_Telegram_社区-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" />
</a>

获取最新版本通知、使用支持与社区交流！

</div>

---

### 免责声明与许可证

本软件仅供学习、测试与开发用途，使用过程中产生的任何风险均由使用者自行承担。

许可证详情请参阅 [LICENSE](LICENSE) 文件。
