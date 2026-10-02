# Backend Status

## There is no backend right now — on purpose

This phase of the project is scoped to the phone and the (real or simulated) Raspberry Pi device only. Backend integration — accounts as a service, exercise libraries, analytics, AI coaching — is an explicit, separate later phase that hasn't started. Auth today is entirely on-device.

## What happened to the old backend

An earlier version of this app read an API endpoint out of the legacy Flutter app's source code and integrated against it — **without first verifying that endpoint was still live.** That was a real mistake, caught by the project owner, not by any automated check. On verification (a plain HTTP request to the host), the backend turned out to be fully decommissioned — every endpoint returned "not found."

Once that was confirmed, the dependency was removed **entirely** rather than patched around: the backend-specific auth implementation was deleted, along with the generic HTTP client and query-caching scaffolding that had been built to support it (since nothing else used them once the backend dependency was gone — better to remove unused code than leave it sitting in the tree for a "someday"). Auth was rebuilt from scratch as `LocalAuthService`: accounts and sessions live entirely in the device's secure storage, with no network call anywhere in the authentication flow.

**Lesson applied going forward:** verify any external endpoint is actually reachable before writing real integration code against it, rather than trusting what an old client's source code implies was once true.

## What this means day to day

- Signing up / signing in works immediately, on any device, with no network connection — it's just writing to secure on-device storage.
- There's no "forgot password" flow, because there's no server to reset anything against yet.
- Screens that would need a backend and have no good substitute (an exercise library, a pattern editor, analytics, AI coaching) show an honest "not available yet" state rather than fabricated placeholder data. The project explicitly avoids dressing up fake data as real.

## The contract sketched out for whenever this phase starts

So that mobile, web, and the Pi-side firmware eventually agree on one shape, a REST-ish contract has already been drafted covering exercises, patterns, devices, sessions, and a telemetry-ingestion endpoint — along with the exact historical data shapes the old backend used, in case a future backend ever needs to interoperate with data it left behind. This lives in the repo under `docs/api-integration.md` rather than in this wiki, since it's a technical contract meant to be read alongside the code, not a narrative page.

The telemetry event model the app already uses internally (schema-versioned, validated) was deliberately written to be exactly what a future telemetry-ingestion endpoint would accept — so wiring up a real backend later is additive, not a rewrite of how the app already models sessions and events.
