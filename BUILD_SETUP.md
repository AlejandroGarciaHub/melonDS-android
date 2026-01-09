# melonDS Android Build Setup Guide

This document outlines the steps to install and configure the Android SDK, NDK, and related tools required to build the melonDS Android application. This ensures your local development environment matches the project's build requirements.

## Table of Contents

1. [System Requirements](#system-requirements)
2. [Android SDK Installation](#android-sdk-installation)
3. [Android NDK Installation](#android-ndk-installation)
4. [CMake Installation](#cmake-installation)
5. [Local Configuration](#local-configuration)
6. [Verify Installation](#verify-installation)
7. [Build the Project](#build-the-project)

---

## System Requirements

- **Operating System**: Linux, macOS, or Windows
- **Java Development Kit (JDK)**: Java 17 or later (recommended)
- **Git**: For cloning the repository with submodules
- **Bash/Shell**: For running build commands

### Disk Space

- Android SDK: ~10-15 GB
- Android NDK: ~5-8 GB
- Build artifacts: ~3-5 GB
- **Total**: ~20-30 GB recommended

---

## Android SDK Installation

### Required SDK Versions

- **Compile SDK Version**: 35
- **Target SDK Version**: 35 (same as compileSdk)
- **Minimum SDK Version**: 24 (Android 7.0)

### Installation Steps

#### Option 1: Android Studio (Recommended)

1. Download Android Studio from [https://developer.android.com/studio](https://developer.android.com/studio)
2. Install Android Studio following the platform-specific instructions
3. Open Android Studio and complete the initial setup wizard
4. Go to **Preferences** → **Appearance & Behavior** → **System Settings** → **Android SDK**
5. In the **SDK Platforms** tab, ensure the following are installed:
   - Android API 35
   - Android API 34 (optional, but recommended)
   - Android API 24 (minimum)
6. In the **SDK Tools** tab, ensure the following are installed:
   - Android SDK Build-Tools (latest, 35.x.x)
   - Android Emulator
   - Android SDK Platform-Tools
   - Android SDK Tools

#### Option 2: Command Line Installation

If you prefer command-line tools only:

1. Download Android SDK Command-line Tools from:
   [https://developer.android.com/studio#downloads](https://developer.android.com/studio#downloads)

2. Extract the tools:
   ```bash
   mkdir -p ~/Android/Sdk
   unzip commandlinetools-linux-*.zip -d ~/Android/Sdk
   mv ~/Android/Sdk/cmdline-tools ~/Android/Sdk/cmdline-tools-temp
   mkdir -p ~/Android/Sdk/cmdline-tools/latest
   mv ~/Android/Sdk/cmdline-tools-temp/* ~/Android/Sdk/cmdline-tools/latest/
   ```

3. Set up environment variables:
   ```bash
   export ANDROID_HOME=$HOME/Android/Sdk
   export PATH=$ANDROID_HOME/cmdline-tools/latest/bin:$PATH
   export PATH=$ANDROID_HOME/platform-tools:$PATH
   ```

4. Accept licenses and install SDK:
   ```bash
   yes | sdkmanager --licenses
   sdkmanager "platforms;android-35"
   sdkmanager "platforms;android-24"
   sdkmanager "build-tools;35.0.0"
   sdkmanager "platform-tools"
   sdkmanager "tools"
   ```

---

## Android NDK Installation

### Required NDK Version

- **NDK Version**: 28.0.13004108

This is the exact version required by the project as specified in `buildSrc/src/main/kotlin/AppConfig.kt`.

### Installation Steps

#### Option 1: Via Android Studio

1. Open Android Studio
2. Go to **Preferences** → **Appearance & Behavior** → **System Settings** → **Android SDK**
3. Click on the **SDK Tools** tab
4. Enable **Show Package Details**
5. Under **NDK (Side by side)**, select version **28.0.13004108**
6. Click **Apply** and wait for installation to complete

#### Option 2: Via sdkmanager (Command Line)

```bash
sdkmanager "ndk;28.0.13004108"
```

#### Option 3: Manual Download

1. Visit [NDK Downloads](https://developer.android.com/ndk/downloads)
2. Download NDK version 28.0.13004108 for your platform
3. Extract to your Android SDK directory:
   ```bash
   unzip android-ndk-r28-linux-*.zip -d ~/Android/Sdk
   # Rename to match expected structure
   mv ~/Android/Sdk/android-ndk-r28 ~/Android/Sdk/ndk/28.0.13004108
   ```

### Verify NDK Installation

```bash
$ANDROID_HOME/ndk/28.0.13004108/ndk-build --version
# Should output: GNU Make 4.x and NDK version information
```

---

## CMake Installation

### Minimum Version

CMake 3.16 or later (required by project's CMakeLists.txt)

### Installation Steps

#### On Linux (apt)

```bash
sudo apt update
sudo apt install cmake
cmake --version  # Verify version >= 3.16
```

#### On macOS (Homebrew)

```bash
brew install cmake
cmake --version  # Verify version >= 3.16
```

#### Via Android SDK Manager

CMake is typically bundled with Android SDK:

```bash
sdkmanager "cmake;3.22.1"
```

---

## Local Configuration

### `local.properties` File

This file stores local environment-specific settings and is **not committed to version control**. It's automatically created if missing, but you may need to configure it manually.

#### Location

```
<project-root>/local.properties
```

#### Default Configuration (Debug Builds)

For debug builds, the minimal configuration is:

```properties
sdk.dir=/path/to/Android/Sdk
```

Example on Linux/macOS:
```properties
sdk.dir=$HOME/Android/Sdk
```

Example on Windows:
```properties
sdk.dir=C:\\Users\\YourUsername\\AppData\\Local\\Android\\Sdk
```

#### Complete Configuration (Release Builds)

For creating release builds, add signing configuration:

```properties
sdk.dir=/path/to/Android/Sdk
MELONDS_KEYSTORE=/path/to/your/keystore.jks
MELONDS_KEYSTORE_PASSWORD=your_keystore_password
MELONDS_KEY_ALIAS=your_key_alias
MELONDS_KEY_PASSWORD=your_key_password
```

**Note**: Do not commit sensitive credentials to version control. The `.gitignore` file excludes `local.properties`.

#### Current Project Configuration

The current `local.properties` in this workspace is configured as:

```properties
sdk.dir=/home/codespace/Android/Sdk
```

### `gradle.properties` File

Located at `<project-root>/gradle.properties`, this file contains project-wide Gradle settings.

#### Current Configuration

```properties
# JVM memory allocation for Gradle daemon
org.gradle.jvmargs=-Xmx2g

# Parallel build disabled for stability
org.gradle.parallel=false

# Limit worker threads
org.gradle.workers.max=2

# AndroidX and R8 settings
android.useAndroidX=true
android.enableR8.fullMode=false
```

**Key Settings**:
- `-Xmx2g`: Allocates 2GB RAM to Gradle daemon (adjust if you have more/less RAM)
- `parallel=false`: Ensures sequential builds for stability
- `workers.max=2`: Limits parallel workers to 2 threads

---

## SDK/NDK Version Summary

### Compiled and Target Versions

| Component | Version |
|-----------|---------|
| Compile SDK | 35 |
| Target SDK | 35 |
| Minimum SDK | 24 (Android 7.0 Nougat) |
| NDK Version | 28.0.13004108 |
| CMake (minimum) | 3.16 |
| Build Tools | 35.x.x |

### Configuration Source Files

- **SDK/NDK Versions**: [`buildSrc/src/main/kotlin/AppConfig.kt`](buildSrc/src/main/kotlin/AppConfig.kt)
- **App Build Config**: [`app/build.gradle.kts`](app/build.gradle.kts)
- **Root Build Config**: [`build.gradle.kts`](build.gradle.kts)
- **Gradle Properties**: [`gradle.properties`](gradle.properties)
- **Local Properties**: [`local.properties`](local.properties)

---

## Verify Installation

Run the following commands to verify your setup:

### 1. Verify SDK Installation

```bash
# List installed SDK platforms
$ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager --list_installed
```

Expected output should include:
```
  platforms;android-35
  platforms;android-24
  build-tools;35.x.x
```

### 2. Verify NDK Installation

```bash
# Check NDK version
$ANDROID_HOME/ndk/28.0.13004108/ndk-build --version
```

### 3. Verify CMake Installation

```bash
cmake --version
# Should output version >= 3.16
```

### 4. Verify Java/JDK Installation

```bash
java -version
javac -version
# Should output Java 17 or later
```

### 5. Verify Gradle Configuration

```bash
cd /path/to/melonDS-android
./gradlew --version
```

---

## Build the Project

### Prerequisites Checklist

- [ ] Android SDK 35 installed
- [ ] Android NDK 28.0.13004108 installed
- [ ] CMake 3.16+ installed
- [ ] Java 17+ installed
- [ ] `local.properties` configured with SDK path
- [ ] Repository cloned with submodules: `git clone --recurse-submodules https://github.com/rafaelvcaetano/melonDS-android.git`

### Build Debug APK

```bash
cd /workspaces/melonDS-android

# Build GitHub Production Debug variant
./gradlew :app:assembleGitHubProdDebug

# Output location
# app/build/outputs/apk/gitHubProd/debug/
```

### Build Release APK

Before building a release APK, configure signing credentials in `local.properties`:

```bash
cd /workspaces/melonDS-android

# Build GitHub Production Release variant
./gradlew :app:assembleGitHubProdRelease

# Output location
# app/build/outputs/apk/gitHubProd/release/
```

### Available Build Variants

The project supports multiple build flavors:

**Version flavors**:
- `playStore` - Google Play Store release
- `gitHub` - GitHub releases (default)

**Build type flavors**:
- `prod` - Production build (default)
- `nightly` - Nightly build variant

**Examples**:
```bash
./gradlew :app:assembleGitHubProdDebug      # GitHub Prod Debug
./gradlew :app:assemblePlayStoreProdDebug   # PlayStore Prod Debug
./gradlew :app:assembleGitHubNightlyDebug   # GitHub Nightly Debug
./gradlew :app:assemblePlayStoreNightlyDebug  # PlayStore Nightly Debug
```

### Clean Build

```bash
./gradlew clean :app:assembleGitHubProdDebug
```

### Troubleshooting Build Issues

#### NDK Version Mismatch

If you get NDK version errors:
1. Verify installed NDK version: `ls $ANDROID_HOME/ndk/`
2. Install correct version: `sdkmanager "ndk;28.0.13004108"`

#### SDK Not Found

If Gradle can't find the SDK:
1. Verify `local.properties` has correct `sdk.dir` path
2. Ensure path uses forward slashes: `/home/user/Android/Sdk`
3. On Windows, use `C:\\Users\\User\\AppData\\Local\\Android\\Sdk`

#### Out of Memory

If build fails with `OutOfMemoryError`:
1. Increase Gradle heap size in `gradle.properties`:
   ```properties
   org.gradle.jvmargs=-Xmx4g
   ```
2. Increase available system RAM or close other applications

#### CMake Not Found

If CMake is missing:
```bash
sdkmanager "cmake;3.22.1"
```

---

## Environment Variables (Optional)

For convenience, add these to your shell profile (`.bashrc`, `.zshrc`, or equivalent):

```bash
export ANDROID_HOME=$HOME/Android/Sdk
export NDK_HOME=$ANDROID_HOME/ndk/28.0.13004108
export PATH=$ANDROID_HOME/cmdline-tools/latest/bin:$PATH
export PATH=$ANDROID_HOME/platform-tools:$PATH
export PATH=$ANDROID_HOME/build-tools/35.0.0:$PATH
```

---

## Additional Resources

- [Android Developer Documentation](https://developer.android.com/docs)
- [Android NDK Guide](https://developer.android.com/ndk/guides)
- [Gradle Build System Guide](https://developer.android.com/build)
- [melonDS Project](https://melonds.kuribo64.net/)
- [melonDS Android GitHub](https://github.com/rafaelvcaetano/melonDS-android)

---

## Reference: Current Environment

This document was generated for the workspace environment with the following settings:

**Project Structure**:
- Root: `/workspaces/melonDS-android`
- App Module: `app/`
- Submodule: `melonDS-android-lib/`
- Build Source: `buildSrc/`

**Last Build Command**:
```bash
./gradlew :app:assembleGitHubProdDebug
# Status: Success (exit code 0)
```

**Date**: Generated January 9, 2026
