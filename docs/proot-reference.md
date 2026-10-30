# Reference: Android Studio in a Linux container (proot/chroot)

This is a translation of [lfdevs's blog post](https://blog.lfdevs.com/posts/run-android-studio-on-android/)
(published 2025-03-18). It describes the manual container approach that inspired
`install_Android_Studio.sh`. The installer runs Android Studio natively and needs
none of this; keep this page for history or if you prefer a container.

## Overview

Deploying a Linux container through Termux to run native arm64 apps usually works
out of the box. Android Studio, built on IntelliJ IDEA Community Edition, ships
only as a Linux x86 build, not a Linux arm64 one. Most of its components are
Java-based, so the x86 build can work inside an arm64 container after modifying
some files and configuration. Apart from the XML layout previewer and the
emulator, everything else should work.

*The original article is based on Qualcomm Snapdragon platforms with hardware
acceleration, but the approach applies to proot and chroot containers with or
without GPU acceleration.*

## Installation steps

1. Install prerequisites:

   ```bash
   sudo apt update && sudo apt upgrade -y
   sudo apt install wget ark -y
   ```

2. Download Android Studio, SDK, NDK, and JBR:

   ```bash
   cd ~/Downloads
   wget https://redirector.gvt1.com/edgedl/android/studio/ide-zips/2024.2.2.15/android-studio-2024.2.2.15-linux.tar.gz
   wget https://github.com/lzhiyong/android-sdk-tools/releases/download/34.0.3/android-sdk-tools-static-aarch64.zip
   wget https://github.com/lzhiyong/termux-ndk/releases/download/android-ndk/android-ndk-r27b-aarch64.zip
   wget https://cache-redirector.jetbrains.com/intellij-jbr/jbr_jcef-21.0.5-linux-aarch64-b750.29.tar.gz
   ```

3. Extract Android Studio:

   ```bash
   mkdir ~/Android
   tar -zxvf ./android-studio-*-linux.tar.gz -C ~/Android/
   ```

4. Replace the JBR with the arm64 build:

   ```bash
   tar -zxvf ./jbr_jcef-*-linux-aarch64-*.tar.gz
   cp -f ./jbr_jcef-*-linux-aarch64-* ~/Android/android-studio/jbr/
   ```

5. Set environment variables in `~/.profile`:

   ```bash
   export ANDROID_HOME=$HOME/Android/Sdk
   export ANDROID_USER_HOME=$HOME/.android
   export ANDROID_EMULATOR_HOME=$ANDROID_USER_HOME
   export ANDROID_AVD_HOME=$ANDROID_EMULATOR_HOME/avd/
   export PATH=$PATH:$ANDROID_HOME/tools:$ANDROID_HOME/tools/bin:$ANDROID_HOME/platform-tools
   ```

   ```bash
   source ~/.profile
   ```

6. Launch Android Studio:

   ```bash
   ~/Android/android-studio/bin/studio.sh
   ```

## SDK and NDK configuration

1. In the setup wizard, choose **Custom** and uncheck **Android Virtual Device (AVD)**.
2. Use an emulator stub patch (`emulator-ultracompact.zip`; see the
   [Stack Overflow answer](https://stackoverflow.com/a/77020732/31562594)) to prevent
   AVD-related errors. Extract the `emulator` directory into `~/Android/Sdk/`.
3. Extract `platform-tools` from `android-sdk-tools-static-aarch64.zip` (v34.0.3
   recommended) into `~/Android/Sdk/`.
4. In SDK Manager, install the Build-Tools and NDK versions you need, then replace
   the x86 `build-tools` and `ndk` binaries with the arm64 builds from lzhiyong.
5. Add to `gradle.properties`:

   ```ini
   sdk.dir=/home/<your_username>/Android/Sdk
   ndk.dir=/home/<your_username>/Android/Sdk/ndk/27.1.12297006
   android.aapt2FromMavenOverride=/home/<your_username>/Android/Sdk/build-tools/<patched_version>/aapt2
   ```

## Running and debugging apps

- Enable **Wireless debugging** (Android 11+) in Developer Options.
- Open the pairing dialog, keep it open, then run
  `adb pair 127.0.0.1:<pairing_port>` from the container.
- Connect with `adb connect 127.0.0.1:<wireless_debugging_port>`.
- If `adb pair` reports `unknown command`, your system `adb` is older than v30.
  Remove it: `sudo apt purge adb -y`.
- Building, debugging, and packaging APKs work like on a PC.

## Known limitations

- **No XML layout previewer**: it uses SKIA rendering that needs GPU features
  containers do not provide.
- **No emulator**: AVDs need KVM, which Android does not provide. Use a physical
  device over USB or wireless ADB.

## Related resources

- [android-sdk-tools (lzhiyong)](https://github.com/lzhiyong/android-sdk-tools): precompiled aarch64 SDK tools
- [termux-ndk (lzhiyong)](https://github.com/lzhiyong/termux-ndk): precompiled aarch64 NDK
- [Android Studio Archive](https://developer.android.google.cn/studio/archive)
- [JetBrainsRuntime](https://github.com/JetBrains/JetBrainsRuntime)
