Rust Client — Android version
​<div align="center">
​A lightweight Android launcher for Minecraft Bedrock Edition
​</div>
​Introduction
​Rust Client is a lightweight, open-source Android launcher for Minecraft Bedrock Edition (MCBE).
​Rust Client imports official Minecraft APKs and runs them inside the launcher, so several game versions can be managed on one device. The original Minecraft app does not have to be installed on the device: import an APK into the launcher or download a version from the in-app download page, then press Play.
​Key Features
​APK Import & In-Launcher Versions – Import official Minecraft APKs and run them inside the launcher, without installing each version on the system and without the original Minecraft app being installed
​Native Mod Loading – Load native mods (.so libraries) to extend or enhance Minecraft features and performance
​Multi-Version Management & Version Isolation – Manage multiple Minecraft versions independently, with separated configurations and data
​Multiple Xbox Account Management – Manage multiple Xbox accounts inside the launcher and switch between them seamlessly
​Resource Pack & World Management – Import, export, and back up your resource packs and worlds with the built-in manager
​System Requirements
​Before installing Rust Client, ensure your device meets the following minimum specifications:
​Operating System: Android 9.0 (API 28) or higher
​Device Architecture: ARM64 (v8a)
​RAM: Minimum 1 GB available RAM (3 GB or more recommended)
​Storage: At least 2 GB of available storage for Minecraft and game data (5 GB or more recommended)
​Minecraft: Minecraft Bedrock Edition 1.21.80 or later, supplied as an APK you import or download inside the launcher (older versions are rejected by the launcher)
​License Requirement: You must own a licensed copy of Minecraft Bedrock Edition
​Note: For optimal performance and stability, especially when managing multiple versions or large worlds, use a device with at least 3 GB of available RAM and 5 GB of free storage.
​Installation
​Prerequisites
​Rust Client does not need the original Minecraft app installed. Have a Minecraft Bedrock Edition APK (1.21.80 or later) ready, either one you own or one you download through the launcher's own download page.
​Installation Steps
​1. Visit the Releases Page and download the latest APK build
​2. Open the downloaded APK from your browser or file manager
​3. When Android asks, allow that app to install unknown apps (Settings > Apps > Special app access > Install unknown apps), then go back
​4. Tap Install to install the APK
​5. Open the app from your app drawer (on the device it is shown as "Rust Client") and grant the permissions it requests
​6. Import a Minecraft APK (or use the in-app download page), pick it in the version list and press Play
​Important: Rust Client requires a legitimate, licensed copy of Minecraft Bedrock Edition. Do not use this launcher with pirated or unauthorized versions of the game. Ensure your Minecraft license is valid and properly linked to your Microsoft account.
​Development Setup
​If you want to build Rust Client from source or contribute to development, follow these steps to set up your development environment:
​Prerequisites
​Git installed on your system
​Android Studio (latest version recommended)
​Java Development Kit (JDK) 21 or higher
​Android SDK with API level 28 or higher
​Android NDK and CMake (install them through Android Studio's SDK Manager) when native code is built
​The Discord Social SDK AAR placed in app/libs/discord_partner_sdk.aar (the CI downloads the pinned build for every release)
​Setup Instructions