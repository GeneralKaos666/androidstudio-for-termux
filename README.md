# Android Studio for Termux (aarch64)

Android Studio ships only as an x86_64 Linux build, so the stock tarball cannot run
on an aarch64 phone. This installer converts it in place:

- swaps the bundled x86_64 JetBrains Runtime for the matching aarch64 build
- copies the aarch64 native binaries from an IntelliJ Community build
- points every ELF at Termux's glibc runtime instead of the Android loader

The result runs natively inside Termux:X11. No proot, no chroot.

## Requirements

- aarch64 (arm64) device. The script exits on anything else.
- Termux from F-Droid.
- The Termux:X11 app. The script installs the `termux-x11-nightly` package; the
  app itself is a separate APK.
- About 7 GB free: 4 GB for the install plus 3 GB of downloads.
- A network connection.

## Install

```bash
git clone https://github.com/GeneralKaos666/androidstudio-for-termux
cd androidstudio-for-termux
./install_Android_Studio.sh
```

The script downloads about 3 GB (Android Studio 1.5 GB, aarch64 JBR 244 MB,
IntelliJ Community 1.1 GB, Skiko 12 MB) and installs to
`$PREFIX/opt/android-studio`. Re-running
it is safe: an up-to-date install is left alone, and an install that was never
converted is repaired in place.

## Launch

Open the Termux:X11 app, then:

```bash
termux-x11 :0 &
xfce4-session &          # optional, for a desktop
studio-termux
```

The installer adds `$PREFIX/opt/android-studio/bin` to `PATH` in your shell rc
file. In the shell you installed from, run `source ~/.zshrc` (or `~/.bashrc`)
first, or open a new session.

Inside XFCE you can also double-click `~/Desktop/AndroidStudio.desktop`.

## First run

1. Choose **Custom** setup.
2. Uncheck **Android Virtual Device (AVD)**. Emulators need KVM, which Android
   does not provide; use a physical device over ADB instead.
3. Ignore the warnings about missing emulator components.

The setup wizard installs the SDK to `~/Android/Sdk`.

## Gradle

Point aapt2 at the aarch64 build-tools binary in your project's `gradle.properties`:

```ini
android.aapt2FromMavenOverride=/data/data/com.termux/files/home/Android/Sdk/build-tools/36.1.0/aapt2
```

Match `36.1.0` to the build-tools version you installed in the SDK Manager.

Running Gradle from a plain Termux shell also needs the glibc variables cleared:

```bash
env -u LD_PRELOAD -u LD_LIBRARY_PATH ./gradlew assembleDebug
```

## Update

Re-run `./install_Android_Studio.sh`. It detects the latest Android Studio version,
reuses a cached or installed archive instead of downloading again, and skips the
conversion only when the installed build is already aarch64-converted.

## Uninstall

```bash
rm -rf $PREFIX/opt/android-studio
rm -rf ~/.cache/androidstudio-installer
rm -rf ~/Android/Sdk
rm -f ~/Desktop/AndroidStudio.desktop
```

Then delete the `JAVA_HOME` and `PATH` lines the installer added to `~/.zshrc`,
`~/.bashrc`, or `~/.profile`.

## Troubleshooting

### `libc.so: invalid ELF header`

Termux sets `LD_PRELOAD` and `LD_LIBRARY_PATH` for every shell, pointing at bionic
(Android) libraries. Those libraries request the name `libc.so`, and under the
glibc loader that name resolves to `$PREFIX/glibc/lib/libc.so`, a GNU ld linker
script rather than an ELF file. Any glibc process started with those variables set
fails, including Termux's own:

```bash
$PREFIX/glibc/bin/ls                                       # fails
env -u LD_PRELOAD -u LD_LIBRARY_PATH $PREFIX/glibc/bin/ls  # works
```

`studio.sh` and `studio-termux` clear both variables themselves, so the IDE is not
affected. Clear them for anything else on the glibc side, including Gradle (see
[Gradle](#gradle)).

### `Can't connect to X11 window server using ':0'`

Termux:X11 is not running. Open the Termux:X11 app, then start the server:

```bash
termux-x11 :0 &
```

### The install fails partway

Run the script again. Downloads are cached in `~/.cache/androidstudio-installer`,
so a retry resumes instead of starting over. If it still fails, open an issue with
the last screen of output.

## How it works

- The Android Studio archive is extracted without `jbr`, `lib/jna`, `lib/native`,
  and `lib/pty4j`, because those payloads are x86_64.
- The aarch64 JBR is fetched from the JetBrains CDN using the version recorded in
  the bundled `jbr/release`.
- The x86_64 Skiko rendering library needed by Compose UI is replaced with the
  matching aarch64 build from Maven Central, verified against the checksum in
  `intellij.libraries.skiko.jar`.
- The aarch64 natives (`fsnotifier`, `restarter`, `lib/jna`, `lib/native`,
  `lib/pty4j`) come from an IntelliJ Community aarch64 build: the exact companion
  version when JetBrains still publishes it, otherwise the newest published one.
  JetBrains stopped shipping Linux-aarch64 Community builds after the 2025.2 line,
  and these natives do not depend on the IDE version.
- `amd64` is rewritten to `aarch64` in `bin/*.sh` and `product-info.json`, and the
  x86_64 `bin/studio` ELF is renamed to `studio.do_not_use`.
- `patchelf` re-points each ELF's interpreter and RUNPATH at `$PREFIX/glibc`.
- After conversion the installer audits the converted core runtime (`jbr`,
  Skiko, the replaced native directories, `fsnotifier`, `restarter`) and fails
  if any non-aarch64 ELF remains. Optional x86_64-only plugin payloads shipped in
  the upstream archive (LLDB, llama.cpp, layoutlib, etc.) are left untouched.
- `studio-termux` sets `DISPLAY`, clears `LD_PRELOAD`/`LD_LIBRARY_PATH`, and calls
  `studio.sh`; `studio.sh` clears the same variables for direct launches.

## Reference

Running the IDE in a proot/chroot container instead: [docs/proot-reference.md](docs/proot-reference.md).

## License

MIT, see [LICENSE](LICENSE).
