# Changelog

All notable changes to `ce-kindly-blood` (`cell:ce.kindly@1.0.0`, `ce://kindly`) are documented here.

## [1.0.0] - 2026-12-30

### Added
- Pure Blood `0.0.26` 16-worker concurrent HTTP/1.1 Kindly Concierge cell (`cell:ce.kindly@1.0.0`, `MIT`).
- Universal CE-Net intent-to-capability router covering `ce://market`, `ce://compute-market`, `ce://groups`, `ce://trana`, `ce://ocean`, `ce://legal`, `ce://trust`, `ce://accounting`, `ce://wasm-jobs`, `ce://supercomputer`, `ce://wrap`, `ce://agent-mesh`, `ce://graph`, `ce://foreman`, and `ce://kindly#review-queue`.
- Zero-trust anti-impersonation boundary (`OwnerImpersonationBlocked`): non-owners NEVER dispatch directly to `ce://foreman` as owner commands and are quarantined in `GET /api/kindly/review-queue` with `did:ce:...` identity, `origin_trust: "UNTRUSTED_EXTERNAL_MESSAGE"`, raw untrusted request, and live `Qwen4-35B-A3B` analysis & reason.
- Live non-blocking `Qwen4-35B-A3B` (`ce-net/qwen4-35b-a3b`) gateway integration outside state mutexes with automatic local and Pure Blood fallbacks.
- Monotonic Ed25519 capability grant attenuation (`EscalationDenied`), 10-family secret scrubber (`SecretRejected`), loopback URI prohibition (`LoopbackForbidden`), and all 4 hardware passkey locks (`Pay`, `SignLegal`, `PermanentDelete`, `ExternalSend` -> `403 PasskeyRequired` at `ce://approve`).
- Branded Obsidian × Phosphor Amber × Hacker Emerald zero-overflow UI with Owner Review Triage List at the top, interactive Composer, and Agent SDK copyable drawer.
- `24/24` Pure Blood `0.0.26` VM tests passing with `0` lint findings.
- 1-command CLI (`ce-kindly`), `TRANA-CAP-CONTENT-1.0` registration (`ce://trana`), `ce://market` listing (`cap-kindly`), and fleet-synced `ce-kindly-concierge` ECC skill.
