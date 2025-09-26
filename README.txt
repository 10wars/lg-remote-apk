LG Remote - Android Studio project (Kotlin)
------------------------------------------

What you get:
- A minimal Android Studio project (app module) that:
  * Discovers LG TVs over the local Wi-Fi using SSDP.
  * Connects to TV via WebSocket (port 3000) and performs pairing.
  * Provides buttons for: Power (turnOff), Volume up/down, HDMI1-4, USB1-4.
  * Tries multiple methods to switch inputs; if one fails, fallbacks are sent (best-effort).

Important notes:
- Some webOS models expose different SSAP URIs for input switching. This app tries a few common URIs
  and falls back to sending the INPUT key. For broad compatibility, after first pairing you may
  need to test and adjust the input switching payloads (in MainActivity.switchInput).
- Power off uses ssap://system/turnOff. Power on typically requires Wake-on-LAN (WOL) which is not implemented.
- Persisting clientKey (so you don't re-pair) is not implemented in this minimal project; recommended to add SharedPreferences storage.
- Test on a real Android device on the same AP as the TV. Emulators often don't support multicast SSDP.

How to build:
1) Open the 'lg-remote-apk' folder in Android Studio.
2) Let Gradle sync. (You may need Android SDK 34 / Kotlin plugin)
3) Build -> Build APK(s) or Run on device.

If you want, I can:
- Add clientKey persistence (SharedPreferences).
- Improve input-switching commands after you test with your TV and tell me which payload worked.
- Add Wake-on-LAN implementation to power on the TV.

