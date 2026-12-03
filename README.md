# UCHIHA VPN (Android, Kotlin, Jetpack Compose, Xray-core)

STATUS: source is complete but has NOT been compiled or run on a device by its author.
Treat the first build as "needs verification", especially the Xray engine glue (see step 2).

## Build the APK
1. Install Android Studio (Koala or newer) with Android SDK 35 and JDK 17.
2. Get the Xray-core AAR: download `libv2ray.aar` from the releases page of
   github.com/2dust/AndroidLibXrayLite (or build it with gomobile) and put it at `app/libs/libv2ray.aar`.
   `XrayEngine.kt` is the ONLY file that calls it. It targets the recent CoreController API
   (`Libv2ray.initCoreEnv`, `newCoreController`, `startLoop(config, tunFd)`, `measureDelay`, `queryStats`).
   If your AAR exposes different names (older versions use `newV2RayPoint`), edit that file only.
   Also check that the AAR's Xray build supports the `tun` inbound with a passed file descriptor;
   if not, you need a tun2socks layer (e.g. hev-socks5-tunnel) with a `socks` inbound instead.
3. Open this folder in Android Studio -> let Gradle sync (it creates the wrapper).
4. Debug APK: Build > Build APK(s) -> app/build/outputs/apk/debug/app-debug.apk
   or `gradle assembleDebug`.
5. Release: create a keystore (Build > Generate Signed Bundle / APK) and sign it.

## Test checklist (do this before trusting it)
- Import a vless:// link from a server you control. Tap Connect, accept the system VPN dialog.
- The app shows CONNECTED only after a request succeeds THROUGH the proxy; otherwise it shows the error.
- Verify: open a "what is my IP" site -> must show the server's IP. Check DNS leak and IPv6 leak tests.
- Turn the server off while connected -> app must leave CONNECTED state.
- Revoke the VPN from system settings -> app must show DISCONNECTED.

## Layout
Profile.kt (model+validation) | LinkParser.kt (vless/vmess) | ConfigBuilder.kt (Xray JSON)
Store.kt (local save) | XrayEngine.kt (AAR wrapper) | UchihaVpnService.kt (VpnService)
UI: Ui.kt (theme+components) HomeScreen.kt ServersScreen.kt EditScreen.kt LogsScreen.kt SettingsScreen.kt MainActivity.kt | VpnState.kt (status + real log buffer)

## Known limits
- Profiles are stored in app-private SharedPreferences (not encrypted).
- Supported transports: tcp, ws, grpc, h2. Security: none, tls, reality.
- No per-app split tunneling; the app itself is excluded from the tunnel so Xray's sockets don't loop.
