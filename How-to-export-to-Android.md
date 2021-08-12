Written for Linux. Tested Godot version: 3.3.2

## Preparations or for adb testing:
(https://docs.godotengine.org/en/stable/getting_started/workflow/export/exporting_for_android.html)

- Install adb tools: `sudo apt install adb`
- Install Android Studio from the official website
- Generate debug.keystore: `keytool -keyalg RSA -genkeypair -alias androiddebugkey -keypass android -keystore debug.keystore -storepass android -dname "CN=Android Debug,O=Android,C=US" -validity 9999 -deststoretype pkcs12`
- Set Up Android Settings in GoDot Editor Settings. 
    - SDK Path in Linux is `~/Android/SdK
    - Debug Keystore User: androiddebugkey
    - Debug Keystore Pass: android
- In MainMenu.tscn set 'Mobile Version' to true in the Inspector


## APK Export:
- Select 'Android APK' preset in export settings, check keystore settings for release and export.

## AAB Export:
- Open Up Android Studio -> Tools -> SDK Manager
    - Install SDK Platforms: Android 11.0, Android 10.0 SDK Tools: NDK, Android SDK Command-line Tools, Android SDK Platformtools, Android SDK Build-Tools
        - If you want to install a specific version of SDK Tools, check 'Show Package Details'
- Edit config.gradle file like: (https://github.com/godotengine/godot/issues/48636#issuecomment-894661464) if API version is to low
- In Godot select 'Android AAB' preset in export settings and export.