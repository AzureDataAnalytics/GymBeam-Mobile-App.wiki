# Project Status

> **Update 12 Oct 2026:** parts of this page are out of date. The Pi now runs a BLE (Bluetooth Low Energy) server, the app has connected to it over BLE from a real Android phone, and iPhones can use the same BLE connection. See **[Current State and Testing](Current-State-and-Testing)**, which is the up-to-date page.

Last updated: 2026-10-02. For the most current detail, check `docs/mobile-build-progress.md` in the repo — this page is a snapshot for anyone browsing the wiki, the repo doc is the living version.

## Built and verified

- Fresh Expo/TypeScript foundation — strict typing, routing, linting, formatting, and testing all configured and passing.
- A full design system with light/dark support and a consistent set of reusable components.
- On-device authentication — working sign-up, sign-in, and sign-out, no backend involved.
- A device transport layer with two implementations behind one shared interface: a fully-functional simulated device, and a real Android Bluetooth Classic connection to the Pi's existing firmware.
- A pairing screen that lists Bluetooth-bonded devices and lets the user choose their unit, with the choice remembered between app restarts.
- A working end-to-end demo: connect to a device (real or simulated), run a multi-target drill, and watch live telemetry stream in.
- 33 unit tests, all passing, covering the trickiest logic (see [Codebase Guide](Codebase-Guide)).

## Verified, concretely

- Clean TypeScript, ESLint, and `expo-doctor` runs.
- All 33 unit tests passing.
- The app bundles successfully for both Android and iOS, confirming the new native Bluetooth dependency resolves correctly on both platforms even though it's only used on Android.
- The claim "the old backend is dead" was verified with an actual network request, not assumed.

## Not yet verified

- **A real run against physical hardware.** Everything above is static analysis, unit testing, and bundling — the Bluetooth transport has never connected to an actual Raspberry Pi yet, because that requires a physical Android phone and a cloud-built development client, which weren't available in the environment this was built in. This is the clear next step — see [Device Integration](Device-Integration) for the exact walkthrough.

## Known limitations / explicitly not started

- Onboarding/calibration flow beyond basic device pairing.
- Exercise library, pattern editor, analytics, AI coaching — all depend on a backend that doesn't exist yet; see [Backend Status](Backend-Status).
- Session results/history screens.
- Push notifications.
- Final app icon, splash screen, and bundle identifiers — currently clearly-marked placeholders, not final branding.
- A suggested (not started, and not this app's scope) firmware enhancement: explicit start/stop acknowledgments from the Pi, so the app doesn't have to optimistically assume those transitions succeeded.

## Next up

1. Log into an EAS account and produce a development build.
2. Install it on a physical Android phone, pair with a real Pi, and run through the first-real-test checklist in [Device Integration](Device-Integration).
3. Fix whatever that test surfaces.
4. Then: onboarding/calibration UI, followed by the backend phase whenever that's explicitly greenlit.
