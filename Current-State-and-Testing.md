# Current State and Testing — 12 Oct 2026

**Start here.** Where this page and older pages disagree, this page is correct.

## Status

| | |
|---|---|
| ✅ | Android phone ↔ Raspberry Pi connected over **BLE** (tested on a Redmi Note 11 Pro 5G) |
| ✅ | App → Pi commands arrive (`Time`, `Drill`) |
| ✅ | iOS app **compiles** in Expo's cloud (no Mac needed) |
| ⏳ | iPhone install: needs an **Apple Developer account** ($99/yr), nothing else |
| ❌ | Drill results: the Pi doesn't send them back yet |

## Tested on a real phone

| 1. Scan finds the unit | 2. Connected over BLE | 3. Home |
|:---:|:---:|:---:|
| <img src="https://github.com/AzureDataAnalytics/GymBeam-Mobile-App/wiki/images/app-testing/android-ble-scan.png" width="240"> | <img src="https://github.com/AzureDataAnalytics/GymBeam-Mobile-App/wiki/images/app-testing/android-ble-connected.png" width="240"> | <img src="https://github.com/AzureDataAnalytics/GymBeam-Mobile-App/wiki/images/app-testing/android-home.png" width="240"> |

Pi log during the test:

```
[BLE] Command received: '{"command":"Time","year":"2026","month":"10","date":"12","hour":"21","minutes":"8","second":"40"}'
[BLE] Command received: '{"command":"Drill","name":"Custom drill","coordinateCount":4,"cordinates":[[-0.5,1],[2,2.5],[-1.5,4.5],[2,5]]}'
```

## How it fits together

```mermaid
flowchart LR
    subgraph Phone["📱 GymBeam app (Android + iOS, one codebase)"]
        UI[Screens] --> T[BleTransport]
    end
    subgraph Pi["Raspberry Pi 4"]
        G["gatt_server.py<br/>(gatt-server.service)"]
        C[("/tmp/gymbeam_command.txt")]
        S[("/tmp/gymbeam_status.json")]
        D["Detection / laser program<br/>❌ not connected yet"]
        G -- writes --> C
        S -- read every 2 s --> G
        C -.-> D
        D -.-> S
    end
    T <== "Bluetooth Low Energy" ==> G
```

## BLE connection

```mermaid
sequenceDiagram
    participant A as App
    participant P as Pi (gatt_server.py)
    A->>P: Scan: finds name "GymBeam"
    A->>P: Connect + discover service ad1fbe54…
    A->>P: Subscribe to Status (notify)
    A->>P: Write {"command":"Time",…}
    Note over A: Shows "Connected"
    loop every 2 s
        P-->>A: Status JSON (placeholder today)
    end
    A->>P: Write {"command":"Drill",…}
    P--xA: Drill_result ❌ not sent yet
```

| | UUID | Flags |
|---|---|---|
| Service (advertised as **GymBeam**) | `ad1fbe54-5c04-425b-a9d3-22fd2b909804` | |
| Status | `cb11e114-b72d-4fcb-8f79-40d365427d1d` | read, notify |
| Command | `6b6a6d91-daa6-4b0f-9b18-47a700a2ef2a` | write |

## What the Pi still needs to do

The app already sends these and waits for the replies. Field spellings match the original Pi firmware; keep them exactly.

| App → Pi | JSON |
|---|---|
| Time (on connect) | `{"command":"Time","year":"2026","month":"10","date":"12","hour":"21","minutes":"8","second":"40"}` |
| Start drill | `{"command":"Drill","name":"…","coordinateCount":4,"cordinates":[[x,y],…]}` |
| Preview drill | same, with `"command":"Drill_preview"` |
| Stop drill | `{"command":"Drill_Stop"}` |

| Pi → App | JSON | When |
|---|---|---|
| Device info | `{"type":"device_info","device_id":"…","device_name":"…","device_type":"…","mac_addr":"…","device_manufature":"…"}` | Reply to `Time` |
| System info | `{"type":"system_info","cpuUsage":12.5,"memoryUsage":40,"diskUsage":55,"temperature":48.2,"uptime":3600}` | Periodically |
| Drill result | `{"type":"Drill_result","name":"…","coordinateCount":4,"point1":1.23,"point2":0.98,…}` | After each lap, until `Drill_Stop` |

## iOS: what's needed

```mermaid
flowchart LR
    A["Code<br/>✅ ready"] --> B["Expo cloud build (EAS)<br/>✅ compiles — no Mac"]
    B --> C{"Apple Developer<br/>account"}
    C -- "✅ have it" --> D["Signed app installed<br/>on iPhone via QR code"]
    C -- "❌ missing (today)" --> E["Can't install on<br/>a real iPhone"]
    D --> F["Connect to Pi over BLE<br/>(same code as Android)"]
```

- **Proven:** a full iOS build of this app completed in Expo's cloud in about 8 minutes, from a Windows PC.
- **Only missing piece:** an Apple Developer account. Apple requires it to sign apps for a real iPhone. No Mac is needed.
- **TestFlight** uses the same account.

With the account, from the Windows PC:

```bash
npx eas-cli@latest device:create     # register the iPhone (open the link on the phone)
npm run build:dev:device             # cloud build; sign in to Apple when asked
npx expo start --dev-client          # iPhone and PC on the same Wi-Fi
```

On the iPhone, after installing: **Settings → Privacy & Security → Developer Mode → On**.

## Connection types in the app

| Type | Android | iOS | Works with the Pi today |
|---|:---:|:---:|:---:|
| **BLE** | ✅ | ✅ | ✅ tested |
| Bluetooth Classic | ✅ | ❌ Apple blocks it | ❌ Pi has no Classic server |
| Wi-Fi (WebSocket) | ✅ | ✅ | ❌ Pi has no WebSocket server |
| Simulated (mock) | ✅ | ✅ | n/a |

## Changes in this round

| Commit | Change |
|---|---|
| `a653a65` | Tapping a GymBeam unit always tries BLE first (the Classic-name card **Gym_beam** used to fail) |
| `5579d1c` | Added `expo-dev-client`, needed for iPhone development builds |
| `0ac1702` | iPhones open the connect screen on Bluetooth |
| `39751c5` | Removed screens that showed made-up sample data, plus 3 unused native libraries |

## Run it on Android (Windows PC)

| Step | Detail |
|---|---|
| Phone | Developer options → **USB debugging** + **Install via USB** (Xiaomi). Plug in, tap **Allow**. |
| PC, once | `JAVA_HOME` = `C:\Program Files\Android Studio\jbr` |
| Real unit, not mock | `.env` → `EXPO_PUBLIC_ENABLE_MOCK_DEVICE=false` |
| Build and install | `npx expo run:android` (only after native changes) |
| Daily | `npx expo start --dev-client`, then `adb reverse tcp:8081 tcp:8081` |
| In the app | **Connect GymBeam → Bluetooth → GymBeam → Connect** (Bluetooth **and** Location on) |

If the Windows build fails with `build.ninja still dirty after 100 tries`, install CMake 3.31.6 into the Android SDK (long-path problem with the default 3.22.1).

## Pi access

| | |
|---|---|
| SSH | `pi-remote` alias on the dev PC; LAN address changes (was `192.168.0.113`) |
| BLE service | `systemctl status gatt-server` · logs: `journalctl -u gatt-server -f` |
| Script | `/home/thilina/aeonix/Lidar_Laser_prod/BLE/gatt_server.py` |
