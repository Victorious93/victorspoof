# CLAUDE.md — VictorSpoof

Victorious Framework fleet app. Read this first, then [ARCHITECTURE.md](ARCHITECTURE.md) and [ROADMAP.md](ROADMAP.md). Next build item: ROADMAP P1.

## What it is

A novelty caller-ID app for pranks between friends (`com.victorious.spoof`, version 0.2.0, minSdk 26), with a Kotlin/Ktor backend that enforces the legal guardrails. The phone never chooses a caller ID: it asks the backend for a call ticket, and the backend picks a pool number or the user's verified own number. Fleet class `EXTERNAL_NODE`.

## Build and test

```bash
./gradlew :backend:test            # Ktor API, guardrails, auth, Twilio webhook
./gradlew :app:testDebugUnitTest
./gradlew :app:lintDebug :app:assembleDebug
```

CI (`.github/workflows/ci.yml`) runs all four. A published release pings fleet-fdroid (`fdroid-ping.yml`).

## Where things live

- `app/src/main/java/com/victorious/spoof/`: `calling/` (Twilio Voice SDK, self-managed `ConnectionService`), `audio/` (voice DSP, soundboard, custom `AudioDevice`), `auth/`, `bridge/`, `config/` (encrypted backup), `data/` (Room, DataStore), `theme/`, `ui/`.
- `backend/src/main/kotlin/com/victorious/spoof/backend/`: `guardrails/` (blocklist, display-name filter, rate limits, caller-ID policy, call authorizer), `twilio/`, `verify/`, `auth/`, `db/`. Schema in `db/schema.sql` per the README.
- `docs/MANUAL.md` is the user and operator manual; the app renders it under Help.

## Rules for working here

- The guardrails are the product. Never let the client choose a caller ID, never add free-text caller ID, and never weaken the emergency, N11, short-code, government or bank blocklists, the display-name filter or the rate limits.
- Guardrail changes go in `backend/.../guardrails/` with tests in `GuardrailsTest`.
- The manifest strips call-phone, call-log, SMS and phone-number permissions with `tools:node="remove"`. Keep it that way; the manual promises it.
- Twilio credentials, the number pool and JWT secrets stay server-side and out of exports.
- Keep docs true to the code; label claims [Certain], [Likely] or [Guessing].
- Open draft PRs. No releases or backend deploys unless the owner asks.

---
Victorious Framework · written 2026-12-12 from the code at 2d95c80

## Standing documentation rule

Whenever you add a feature, add new code, or merge a PR that changes behavior in this repo, you MUST:

1. Update this repo's README to mirror the change, so a reader knows what the project does now.
2. Record the change for the Fleet Guide handbook (the offline fleet to-do manual maintained by the Fleet Guide bot), so the handbook stays current.

Shared fleet standard: [victorious-fleet CLAUDE.md](https://github.com/Victorious93/victorious-fleet/blob/main/CLAUDE.md) and [fleet-manifest ROADMAP.md](https://github.com/Victorious93/fleet-manifest/blob/main/ROADMAP.md).
