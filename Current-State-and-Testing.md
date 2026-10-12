# Current State and Testing (12 Oct 2026)

**Start here.** This page records where the GymBeam app stands after the first real hardware test: what's in the code, what was tested on a real phone against the real Raspberry Pi, what's still missing, and how to pick up from here.

Where older pages disagree with this one, this page is correct. The biggest change: **the Pi now runs a BLE (Bluetooth Low Energy) server**, so iPhones can reach a real unit too, not only a simulated one.

## Summary

| | Status |
|---|---|
| Android phone ↔ Raspberry Pi over BLE | ✅ **Working.** Tested on a Redmi Note 11 Pro 5G. |
| App → Pi commands (time sync, start drill) | ✅ Received by the Pi. |
| Pi → app status messages | ✅ Arriving every 2 s, but still a placeholder (see [What's missing](#whats-missing)). |
| Drill results shown in the app | ❌ Not yet. Needs work on the Pi side. |
| iOS build | ✅ Compiles in Expo's cloud (EAS). A real-iPhone install needs a paid Apple Developer account. |
| Typecheck, lint, unit tests | ✅ All pass (84 tests in 13 suites). |

## What was tested, and how

### Setup

- **Phone:** Redmi Note 11 Pro 5G (Android), connected to the Windows dev PC by USB.
- **App:** a development build installed on the phone from the PC (`npx expo run:android`). It loads its JavaScript from the dev server on the PC over the USB cable (`adb reverse tcp:8081 tcp:8081`).
- **Raspberry Pi:** Pi 4 (`raspberrypi4-1`) running the GymBeam BLE GATT server.
- **Mock mode off:** `EXPO_PUBLIC_ENABLE_MOCK_DEVICE=false` in the local `.env`. With it on, the app only ever shows the simulated device.

### Result

1. **The app found the Pi.** Connect GymBeam → Bluetooth listed it (`D8:3A:DD:4B:96:0A`) with the green GymBeam badge. On a phone already paired with the Pi, the card first shows the Classic name **Gym_beam**, then switches to **GymBeam** once the BLE advert arrives. Either one connects over BLE.
2. **It connected over BLE.** The app showed **Connected — "Your GymBeam is ready."**
3. **The Pi received the app's commands.** From the Pi's log:
   ```
   [BLE] Command received: '{"command":"Time","year":"2026","month":"10","date":"12","hour":"21","minutes":"8","second":"40"}'
   [BLE] Command received: '{"command":"Drill","name":"Custom drill","coordinateCount":4,"cordinates":[[-0.5,1],[2,2.5],[-1.5,4.5],[2,5]]}'
   ```
4. **The app received the Pi's status messages** every 2 seconds. They're still placeholders, so the app logs them as "unrecognized message".

<p>
<img src="https://github.com/AzureDataAnalytics/GymBeam-Mobile-App/wiki/images/app-testing/android-ble-scan.png" width="260" alt="Scan finds the GymBeam unit">
&nbsp;
<img src="https://github.com/AzureDataAnalytics/GymBeam-Mobile-App/wiki/images/app-testing/android-ble-connected.png" width="260" alt="Connected to the real GymBeam over BLE">
&nbsp;
<img src="https://github.com/AzureDataAnalytics/GymBeam-Mobile-App/wiki/images/app-testing/android-home.png" width="260" alt="Home screen">
</p>

*Left to right: the scan finding the real unit (shown under its Classic name **Gym_beam**, with the GymBeam badge), connected over BLE after tapping Connect, and the cleaned-up Home screen. Screenshots from the Redmi Note 11 Pro 5G, taken with the rebuilt app. The grey gear button is Expo's developer menu, which appears only in development builds.*

### Problems found during testing (all fixed)

| Problem | Cause | Fix |
|---|---|---|
| Only the simulated device ever appeared | Mock mode was on in `.env` | Set `EXPO_PUBLIC_ENABLE_MOCK_DEVICE=false` (local setting, not committed) |
| Tapping the unit failed with "Couldn't connect to Gym_beam" | A paired Pi appears first under its Bluetooth Classic name (`Gym_beam`), before its BLE advert arrives. Tapping it then tried Classic, but the Pi runs no Classic server. | The app now tries BLE first for any GymBeam unit, and falls back to Classic only if BLE fails (commit `a653a65`). **Re-tested:** tapping the **Gym_beam** card now connects over BLE (screenshots above). |
| Android build failed on Windows: `ninja: build.ninja still dirty after 100 tries` | The build tool bundled with CMake 3.22.1 can't handle the project's long folder path | On the dev PC: installed CMake 3.31.6 into the Android SDK, plus a Gradle init script (`~/.gradle/init.d/android-cmake-version.gradle`) that selects it. This is machine-only; nothing in the repo changed. |
| App seemed to hang on the splash screen | It was sent to the background (by opening Settings) before drawing its first screen | Restart the app. Not a code bug. |

## What's in the code

One React Native / Expo codebase (SDK 57, TypeScript strict, Expo Router) for Android and iOS.

### Screens

| Screen | Route | Purpose |
|---|---|---|
| Login / Register / Forgot password | `(auth)/*` | On-device accounts (no backend), with password-reset codes by email |
| Home | `(tabs)/index` | Welcome, device status, **Start a drill**, **Drill history** |
| Drill | `(tabs)/drill` | Build a drill by placing targets on a grid, then send it to the unit |
| History | `(tabs)/history` | Past drills (last 30 days), stored on the phone |
| Drill detail | `runs/[id]` | Map of targets, per-target times, speed stats for one recorded drill |
| Profile | `(tabs)/profile` | Account, devices, history, sign out |
| Devices | `(tabs)/devices` | The connected unit and its status (hidden from the tab bar, linked from Home and Profile) |
| Connect GymBeam | `devices/connect` | **Bluetooth** (scan and connect), **Wi-Fi**, **Hotspot** tabs. Opens on Bluetooth on both platforms. |
| Paired devices | `devices/pair` | Android only: pick a Bluetooth Classic unit from the phone's paired list |

### How the app talks to the unit

All connection types implement one `DeviceTransport` interface (`src/services/device-transport/`), so the screens don't care which is in use. `createDeviceTransport.ts` picks one:

| Transport | Used when | Android | iOS | Works with the current Pi? |
|---|---|---|---|---|
| `MockDeviceTransport` | Mock mode is on (`.env`) | ✅ | ✅ | n/a, simulated |
| **`BleTransport`** | The unit was found by BLE scan | ✅ | ✅ | ✅ **Tested** |
| `BluetoothClassicTransport` | Older firmware with a Classic (SPP) server | ✅ | ❌ Apple doesn't allow it | ❌ The Pi runs no Classic server |
| `WifiTransport` | User enters the unit's address (WebSocket) | ✅ | ✅ | ❌ The Pi runs no WebSocket server yet |

**How the BLE scan recognises a GymBeam:** a Bluetooth name matching `gym beam`, `gym_beam` or `gym-beam` (any capitalisation). On connect, the app picks the first custom GATT service that has one writable and one notifying characteristic, then sends JSON commands as text over it.

### The Pi side, as tested

Service `gatt-server.service` runs `/home/thilina/aeonix/Lidar_Laser_prod/BLE/gatt_server.py`:

| | UUID | Flags | Behaviour |
|---|---|---|---|
| Service | `ad1fbe54-5c04-425b-a9d3-22fd2b909804` | | Advertised with local name **GymBeam** |
| Status | `cb11e114-b72d-4fcb-8f79-40d365427d1d` | read, notify | Sends the JSON in `/tmp/gymbeam_status.json` every 2 s, or a placeholder if the file doesn't exist |
| Command | `6b6a6d91-daa6-4b0f-9b18-47a700a2ef2a` | write | Appends each command to `/tmp/gymbeam_command.txt` |

### Cleanup done in this round

- **Removed:** placeholder screens that showed only made-up data:
  - the Home "Last session" card, marked *Sample data*
  - the "Multi Point Run" screen
  - a developer "demo drill" screen that Home's **Start session** button opened

  Home now opens the real Drill tab. Real results are in History. (Commit `39751c5`.)
- **Removed:** unused native libraries `expo-application`, `expo-device` and `expo-network`, and an unused `ErrorState` component. This makes the native build on both platforms smaller.
- **Added:** `expo-dev-client`. Development builds need it, and an iPhone uses it to load the app from the dev server over Wi-Fi (`5579d1c`).
- **Changed:** iPhones now open the connect screen on Bluetooth instead of Wi-Fi (`0ac1702`).

## What's missing

1. **Drill results from the Pi (blocks the full drill loop).** The Pi's BLE server stores commands in a file and sends a placeholder status. Nothing on the Pi yet reads the commands, runs the laser, or reports results. The detection program on the Pi needs to read `/tmp/gymbeam_command.txt`, act on each command, and send the replies below. It can write them to `/tmp/gymbeam_status.json` or send them directly.

   **Commands the app sends to the Pi:**

   | Command | JSON |
   |---|---|
   | Time (sent on connect) | `{"command":"Time","year":"2026","month":"10","date":"12","hour":"21","minutes":"8","second":"40"}` |
   | Start drill | `{"command":"Drill","name":"…","coordinateCount":4,"cordinates":[[x,y],…]}` |
   | Preview drill | same as Start drill, with `"command":"Drill_preview"` |
   | Stop drill | `{"command":"Drill_Stop"}` |

   **Replies the app expects from the Pi** (as defined in `src/services/device-transport/piProtocol.ts`):

   | Message | JSON | When |
   |---|---|---|
   | Device info | `{"type":"device_info","device_id":"…","device_name":"…","device_type":"…","mac_addr":"…","device_manufature":"…"}` | Reply to `Time` |
   | System info | `{"type":"system_info","cpuUsage":12.5,"memoryUsage":40,"diskUsage":55,"temperature":48.2,"uptime":3600}` | Periodically (health metrics) |
   | Drill result | `{"type":"Drill_result","name":"…","coordinateCount":4,"point1":1.23,"point2":0.98,…}` | After each lap of the drill, until `Drill_Stop` |

   The misspellings `cordinates` and `device_manufature`, and the capital D in `Drill_result`, are deliberate: they match the original Pi firmware's field names.
2. **Testing on a real iPhone.** The app compiles for iOS in Expo's cloud (a simulator build finished in about 8 minutes, with no Mac needed). Installing on a real iPhone needs a **paid Apple Developer account** for code signing. No Mac is needed. Steps are below.
3. **Wi-Fi connection** (optional): needs a WebSocket server on the Pi.

## How to pick up from here

### Android (works today, from Windows)

1. Phone: turn on Developer options, then **USB debugging** and **Install via USB** (Xiaomi). Plug in and tap **Allow**.
2. PC (one time): set `JAVA_HOME` to Android Studio's bundled Java (`C:\Program Files\Android Studio\jbr`).
3. In `.env`, set `EXPO_PUBLIC_ENABLE_MOCK_DEVICE=false` to use the real unit.
4. Build and install: `npx expo run:android`. Repeat only after native changes.
5. Day to day: `npx expo start --dev-client`, then `adb reverse tcp:8081 tcp:8081`, then open GymBeam on the phone. Code changes reload instantly.
6. In the app: **Connect GymBeam → Bluetooth → GymBeam → Connect**. Bluetooth **and** Location must be on.

### iOS (once there's an Apple Developer account)

All from Windows, no Mac:

1. `npx eas-cli@latest device:create`, then open the link on the iPhone to register it.
2. `npm run build:dev:device`. Sign in to Apple when prompted; EAS creates the certificates.
3. Install from the QR code, then turn on **Settings → Privacy & Security → Developer Mode**.
4. `npx expo start --dev-client` with the iPhone on the **same Wi-Fi** as the PC. If that's blocked, use `--tunnel`.

If the bundle ID `com.gymbeam.trainer` is already taken in Apple's portal, change it in `app.json`.

### Raspberry Pi

- SSH: host alias `pi-remote` in the dev PC's `~/.ssh/config` (LAN address was `192.168.0.113`; it can change).
- BLE server: `systemctl status gatt-server`, logs with `journalctl -u gatt-server -f`.
- Bluetooth name: `Gym-Beam` (Classic) / advertised as `GymBeam` (BLE).
