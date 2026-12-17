# android-sdk

Installs a user-owned Android SDK command-line toolchain.
Includes:

- OpenJDK 21
- Android device udev rules from `android-sdk-platform-tools-common`
- `72-adb-usb.rules` and `adb-usb.service`, which run `adb-usb-debugging` from the dotfiles repo when a phone is plugged in
- Android command-line tools
- `platform-tools`
- `platforms;android-36`
- `platforms;android-37.2`
- `build-tools;36.0.0`
- `build-tools;37.0.0`
- `~/.local/bin/sdkmanager`
- `~/.local/bin/adb`

This role requires you to manually configure this for your path.

```bash
# Export Android SDK ENV if its detected
ANDROID_SDK_DIR="$HOME/.android-sdk"
if [[ -d "$ANDROID_SDK_DIR" ]]; then
  export ANDROID_HOME="$ANDROID_SDK_DIR"
  export ANDROID_SDK_ROOT="$ANDROID_SDK_DIR"
fi
```

Commands:

- `sdkmanager` is installed with the Android command-line tools.
- `adb` is installed by the `platform-tools` SDK package.
