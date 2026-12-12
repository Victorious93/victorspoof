# Roadmap — VictorSpoof

Victorious Framework · 2026-12-12. One PR per item. Draft PRs only; no release or backend deploy without the owner's word.

| # | Item | Why | Done when |
|---|---|---|---|
| P1 | Fail closed without `VS_JWT_SECRET` outside dev | A random per-process key logs everyone out on restart and hides a missing secret. | Backend refuses to start in production mode without the secret; dev mode keeps the fallback; test covers both. |
| P2 | Backend container and run guide | Operators have no packaged way to run it. | A Dockerfile and a compose file with Postgres, documented in manual §15, built in CI (not deployed). |
| P3 | Device and live-call check | Nothing is verified on a device or live carrier. | One call through a test Twilio account recorded: guardrail refusal, ticket, 120 s cap, reveal sting. |
| P4 | Bridge tests for pairing and replay | `ReplayGuard` and `Pairing` guard the exported service. | Unit tests for replayed and unpaired envelopes. |
| P5 | Release 0.2.0 | Releases lag the source. | Signed 0.2.0 from CI, only when the owner asks. |

Later: Telnyx backup provider behind the same ticket flow.
