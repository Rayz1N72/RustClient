<div align="center">

<img src="app/src/main/res/mipmap-xxxhdpi/ic_launcher.png" alt="Rust Client logo" width="120" />

# Rust Client for Android

**A lightweight, fast and open-source launcher for Minecraft Bedrock Edition**

[![Release](https://img.shields.io/github/v/release/Rayz1N72/RustClient-Android?style=flat-square&color=blue)](https://github.com/Rayz1N72/RustClient-Android/releases)
[![License](https://img.shields.io/github/license/Rayz1N72/RustClient-Android?style=flat-square)](LICENSE)
[![Downloads](https://img.shields.io/github/downloads/Rayz1N72/RustClient-Android/total.svg?style=flat-square)](https://github.com/Rayz1N72/RustClient-Android/releases)
[![Android](https://img.shields.io/badge/Android-9.0%2B-green?style=flat-square&logo=android)](https://www.android.com/)

[Download](https://github.com/Rayz1N72/RustClient-Android/releases) · [Report a Bug](https://github.com/Rayz1N72/RustClient-Android/issues) · [Contribute](#contributing)

</div>

---

## Overview

**Rust Client** is an open-source Android launcher for Minecraft Bedrock Edition. It runs official Minecraft APKs inside its own environment, so you can keep several game versions on one device and switch between them. You don't need the original Minecraft app installed. Import an APK or download a version from the in-app download page, then press **Play**.

## Features

- **APK import and in-launcher versions:** Run official Minecraft APKs without installing each version on the system.
- **Native mod support:** Load native mods (`.so` libraries) to extend the game and improve performance.
- **Multi-version management:** Keep each version isolated, with its own configuration and data.
- **Multiple Xbox accounts:** Add several accounts and switch between them.
- **Resource pack and world manager:** Import, export and back up resource packs and worlds.

## System Requirements

| Component | Requirement |
|---|---|
| Operating system | Android 9.0 (API 28) or higher |
| Architecture | ARM64 (arm64-v8a) |
| RAM | 1 GB available minimum, 3 GB or more recommended |
| Storage | 2 GB free minimum, 5 GB or more recommended |
| Minecraft | Bedrock Edition 1.21.80 or later (older versions are rejected) |
| License | A legitimately purchased copy of Minecraft Bedrock Edition |

## Installation

1. Download the latest APK from the [Releases page](https://github.com/Rayz1N72/RustClient-Android/releases).
2. Open the APK from your browser or file manager.
3. If prompted, allow the app to install unknown apps (**Settings > Apps > Special app access > Install unknown apps**).
4. Tap **Install**.
5. Launch **Rust Client** from your app drawer and grant the requested permissions.
6. Import a Minecraft APK (1.21.80 or later) or use the in-app download page.
7. Select the version in the list and press **Play**.

> **Important:** Rust Client requires a legitimate, licensed copy of Minecraft Bedrock Edition linked to your Microsoft account. Do not use it with pirated or unauthorized copies.

## Building from Source

### Prerequisites

- Git
- Android Studio (latest stable version)
- JDK 21 or higher
- Android SDK (API 28 or higher)
- Android NDK and CMake (installed via SDK Manager) when building native code
- Discord Social SDK AAR placed at `app/libs/discord_partner_sdk.aar` (CI downloads the pinned build for releases)

### Steps

```bash
git clone https://github.com/Rayz1N72/RustClient-Android.git
cd RustClient-Android
./gradlew assembleDebug
```

On Windows, use `.\gradlew.bat assembleDebug`.

You can also open the project in Android Studio, wait for the Gradle sync to finish, connect a device or emulator (API 28+) and press **Run**.

> **Tip:** Use **Build > Make Project** during development for faster incremental builds.

## Contributing

Contributions are welcome. Please follow these guidelines:

- **Code quality:** Write clean, modular code with descriptive names, following the project's Kotlin and Java style.
- **Commits:** Keep commits small and focused, with clear messages. Each commit should cover one feature or fix.
- **Documentation:** Comment complex logic. Update the README and related docs when adding features.
- **Performance:** Avoid regressions in latency and smoothness.
- **Testing:** Test on multiple devices and Android versions, and run a full build before submitting.
- **Pull requests:** Describe the problem solved or feature added, link related issues, and attach screenshots or videos for UI changes.
- **Conduct:** Be constructive, respectful and professional.

## Usage Guidelines

**Permitted:**

- Modify Rust Client for personal use and testing.
- Create educational content such as videos, tutorials and articles.
- Fork and redistribute under the terms of the Apache License 2.0.

**Prohibited:**

- Using Rust Client to violate the Mojang or Microsoft user agreements.

> **Disclaimer:** Rust Client is not affiliated with, endorsed by, or associated with Mojang Studios or Microsoft. Minecraft is a trademark of Mojang Synergies AB. The authors and contributors are not responsible for bans, damages or other issues arising from use of this software. Use it at your own risk and in accordance with Minecraft's terms of service.

## License

Distributed under the **Apache License 2.0**. See [LICENSE](LICENSE) and, where present, [NOTICE](NOTICE) for details.

## Acknowledgements

Thanks to the Android developer community, the open-source libraries that power this project, and all [contributors](https://github.com/Rayz1N72/RustClient-Android/graphs/contributors).

## Support

- **Issues:** [GitHub Issues](https://github.com/Rayz1N72/RustClient-Android/issues)
- **Repository:** [github.com/Rayz1N72/RustClient-Android](https://github.com/Rayz1N72/RustClient-Android)

<div align="center">

**Made by the Rust Client contributors**

</div>