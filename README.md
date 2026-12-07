# KPCore (APK + KernelSU module)

Author: KacperPorts · version 1.1

Control the battery charging speed (Auto / 18W / 33W / MAX) with a thermal guard. Built for the ColorOS 17 port on Xiaomi 14T.

> **Disclaimer:** I'm not responsible for any broken device. Use at your own risk.
> This project changes charging current limits and can disable thermal throttling of the charger.

It has two parts:

- **KernelSU module (`module/`, released as `chargectl-v1.1.zip`)**: a root daemon that starts automatically at boot. No WebUI.
- **APK app**: the user interface. It **does not need root**. It talks to the module through files in its own folder,
  `Android/data/com.kacperports.chargectl/files/`.

## Features

The app has four tabs at the bottom: **Home** (charging control), **Perf** (performance and refresh rate), **Info** (sensors and node scanner) and **Theme** (appearance).

- Charging speed modes: Auto / 18W / 33W / MAX, with a thermal guard that falls back to Auto when the battery gets too hot.
- **Sensors panel**: per-core CPU clocks, GPU clock, the hottest thermal sensors, battery level / health / capacity vs new / charge cycles, RAM and uptime.
- **Performance modes**: Battery / Balanced / Performance via CPU frequency limits, with automatic fallback to Balanced when the phone gets hot. Depends on the kernel allowing cpufreq writes.
- **Refresh rate**: Auto / 60 / 90 / 120 / 144 Hz (only rates the display reports). The ROM may override or ignore it.
- **Recommended speed**: suggests Auto / 18W / 33W / MAX from battery level, temperature and charging state (a dot marks it, "Use" selects it).
- **Appearance**: Auto / Light / Dark / AMOLED, accent presets or any custom accent color, separate text colors for charging and discharging, and a choice of status icon (dot, bolt, battery, plug, drop). Settings are remembered.
- **App icon picker** (Theme tab): switch the home-screen icon between Classic, Battery, Gauge, Flame, Leaf and Plug without reinstalling (the launcher may take a few seconds to refresh).
- Node scanner for finding charging-related sysfs nodes on other devices.

## Install

1. Install `chargectl-v1.1.zip` in KernelSU / Magisk (Modules) and reboot.
2. Install the APK and open it. Accept the disclaimer.
3. If the module is missing or not running, the app shows "Module not found". Install the module, reboot and tap Retry.

## Build the APK

### A) GitHub Actions (nothing to install)
1. Push this repository to GitHub.
2. Open **Actions → Build APK → Run workflow** (it also runs on every push).
3. After about 3–5 minutes download `KPCore-v1.2.apk` from the **Artifacts** section of the finished run.

### B) Android Studio
1. **File → Open** and select this folder, then wait for the Gradle sync.
2. **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
3. Output: `app/build/outputs/apk/release/app-release.apk`.

### C) Command line (JDK 17 + Android SDK, `ANDROID_HOME` set)
```
./gradlew assembleRelease
```

The APK is signed with the debug key, so it installs without extra setup.

## Build the module zip

Zip the **contents** of the `module/` folder (files must be at the root of the archive):

```
cd module
zip -X ../chargectl-v1.1.zip module.prop service.sh customize.sh chargectl.sh nodes.conf profiles.conf conf_version
```

## How it works

- The app sends commands (`set`, `guard`, `probe`) as small `cmd.*` files in its own folder. The module daemon executes them.
  Only `auto|w18|w33|max` and numbers 300–600 are accepted; nothing is executed as code.
- The daemon publishes `status.txt` only while the app is open.
- `Android/data/<package>` is not accessible to other apps (Android 11+).
- Module settings live in `/data/adb/chargectl/` (`nodes.conf`, `profiles.conf`).

## Project structure

- `app/src/main/assets/index.html`: the UI
- `app/src/main/java/.../MainActivity.java`: WebView and the file-based IPC bridge
- `module/`: KernelSU module (`chargectl.sh`, `service.sh`, `customize.sh`, `module.prop`, configs)
- `.github/workflows/build.yml`: CI build of the APK

## License / warranty

Provided "as is", without warranty of any kind. You are solely responsible for what you do with your device.
