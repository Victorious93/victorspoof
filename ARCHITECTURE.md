# Architecture — VictorSpoof

Victorious Framework · written 2026-12-12 from the code at 2d95c80. Labels: [Certain] read in the code, [Likely] strong inference, [Guessing] assumption.

## 1. Modules

| Module | Role | Tests |
|---|---|---|
| `:app` | Android client: Compose, Hilt, Room, Twilio Voice SDK | 7 test files (bridge, backup, DSP, soundboard, theme, prefs, markdown) |
| `:backend` | Ktor API, Postgres (in-memory store for dev) | 8 test files (guardrails, webhook, auth, API, verify, Postgres store) |

## 2. Call flow

[Certain] from the README and backend sources:

```
app ──POST /v1/twilio/token──────────▶ backend  (10-min Voice token, max 10/hour)
app ──POST /v1/calls/authorize───────▶ backend  CallAuthorizer: AUP logged? 18+? target blocked?
                                                 display name allowed? rate limits? → single-use ticket
app ──Twilio Voice SDK (ticket only)──▶ Twilio ──POST /v1/twilio/voice──▶ backend
                                                 signature check, consume ticket,
                                                 set callerId + timeLimit=120 server-side
```

The app never learns the pool number (the authorize response masks it). Own-number caller ID needs Twilio Verify OTP first.

## 3. Surfaces

[Certain] from `app/src/main/AndroidManifest.xml`:
- `MainActivity` (launcher).
- `bridge.BridgeService`: exported Messenger (`com.victorious.spoof.action.BRIDGE`). Caller identity comes only from `Message.sendingUid`; `ReplayGuard` and `Pairing` handle replay and controller pairing.
- `calling.VsConnectionService`: guarded by `BIND_TELECOM_CONNECTION_SERVICE`.
- `theme.FleetThemeChangedReceiver`: exported with no permission; it only re-reads the fleet theme from VictorLaunch's provider, so a stray broadcast costs one refresh.
- Requested permissions: internet, network state, microphone, audio settings, contacts (picker), own calls, notifications, microphone foreground service. Call-phone, call-log, SMS and phone-number permissions are removed with `tools:node="remove"`.

## 4. Secrets

[Certain] Twilio account, API key, TwiML app, Verify SID, auth token, `PUBLIC_BASE_URL`, `VS_JWT_SECRET`, database URL and credentials, release keystore. Without `VS_JWT_SECRET` the backend uses a random key per process, so every restart logs everyone out (`backend/.../auth/Auth.kt`).

## 5. Known gaps

1. **[Certain] Nothing is tested against live carriers or on a device** (README status).
2. **[Certain] The latest GitHub release is `v0.1.1-debug`**, older than the 0.2.0 source.
3. **[Certain] No deployed backend is described**; operators deploy it themselves (manual §15). There is no container or deploy workflow in the repo.
4. **[Certain]** Telnyx is named as a planned backup provider and is not built.
5. **[Certain]** Until this PR, the README permission list named the removed permissions as requested; the manual was right.
