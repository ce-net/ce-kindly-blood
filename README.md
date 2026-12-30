# `ce-kindly-blood` (`ce://kindly`, `cell:ce.kindly@1.0.0`)

**KINDLY — The AI Agent for AI Agents & Humans to Do Anything on CE-Net.**

100% Pure Blood `0.0.26` (`MIT`), powered live by **`Qwen4-35B-A3B`** (`ce-net/qwen4-35b-a3b`), with universal CE-Net capability routing, fail-closed 10-family secret scrubbing, monotonic Ed25519 capability grant attenuation, all 4 hardware passkey locks (`ce://approve`), and **zero-trust anti-impersonation Owner Review Triage** protecting **`ce://foreman`**.

## Hard Security Boundary (Anti-Impersonation & Anti-Prompt-Injection)

1. **Zero Naive Direct Routing to Foreman for Non-Owners:** External humans (`ExternalHuman`) and external/verified AI agents (`VerifiedAgent`, `ExternalAgent`) **NEVER** dispatch naively into `ce://foreman` as owner commands (`direct_foreman_allowed: false`, `foreman_direct_dispatched: false`).
2. **Owner Review Triage List (`GET /api/kindly/review-queue`):** Every non-owner request is quarantined in `ce://kindly#review-queue` wrapped in an explicit untrusted envelope containing:
   - `sender_did` (`did:ce:...`), `sender_trust_tier` (`ce://trust`), `sender_company_status` (`ce://legal`)
   - `origin_trust: "UNTRUSTED_EXTERNAL_MESSAGE"` (NEVER `"OWNER"`)
   - `raw_request` (sanitized untrusted text — never executed!)
   - `qwen4_analysis` (`summary`, `reason_for_request`, `requested_capabilities`, `risk_level`, `recommended_action`) from live `Qwen4-35B-A3B`
   - `status: "PendingOwnerReview"`
3. **Verified Owner Only (`VerifiedOwnerLeif`):** Only requests presenting a valid cryptographic owner proof (`owner_proof_ref` + `owner_proof_digest`) can dispatch directly to `ce://foreman` or promote/dismiss triaged items. Any caller spoofing owner aliases (`leif`, `owner`, `Owner`, `HumanOwner`, `did:ce:owner-leif`) without valid cryptographic proof is hard-blocked (`403 OwnerImpersonationBlocked`).
4. **4 Immutable Hardware Passkey Locks (`ce://approve`):** `Pay`, `SignLegal`, `PermanentDelete`, and `ExternalSend` fail closed with `403 PasskeyRequired` pointing to `ce://approve`.

## Capabilities Routed

- `ce://compute-market` & `ce://market` — Airbnb-for-Compute host setup, listings, bundles, commerce
- `ce://groups` — Multi-node distributed capability stacks
- `ce://trana` & `ce://ocean` — Peer-filesystem sharing, threads, governance voting, content archives
- `ce://legal`, `ce://trust`, `ce://accounting` — Multi-jurisdiction company verification, `did:ce` work proofs, selective-disclosure bookkeeping proofs
- `ce://wasm-jobs` & `ce://supercomputer` — Fuel-bounded WASM jobs & Byzantine 2-of-3 quorum sharded compute
- `ce://wrap`, `ce://agent-mesh`, `ce://graph` — Wrapping OSS apps into `.cell/`, 5-hop Ed25519 agent mesh onboarding, capability graph discovery
- `ce://foreman` (Verified Owner only) / `ce://kindly#review-queue` (Untrusted External triage)

## Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `/` | `GET` | Branded `ce://kindly` UI with Owner Review Triage List at top, live Composer, and Agent SDK drawer |
| `/api/kindly/ask` | `POST` | Live `Qwen4-35B-A3B` analysis + Pure Blood routing + Anti-Impersonation quarantine / Owner Foreman dispatch |
| `/api/kindly/review-queue` | `GET` | Identity-tagged Owner Review Triage List (`UNTRUSTED_EXTERNAL_MESSAGE`) |
| `/api/kindly/review-queue/promote` | `POST` | Owner-only promotion to `ce://foreman` preserving original external sender attribution |
| `/api/kindly/review-queue/dismiss` | `POST` | Owner-only dismissal from Review Triage List |
| `/api/kindly/requests` | `GET` | Sanitized BLAKE3 request receipts feed |
| `/api/health` | `GET` | Cell health, worker count (`16`), and triage metrics |
| `/.well-known/ce-capability.json` | `GET` | `TRANA-CAP-CONTENT-1.0` self-describing capability manifest |
| `/mcp-tools.json` | `GET` | MCP tool discovery schema for AI agents |
| `/api/trana/catalog` | `GET` | Dynamic catalog feed for `ce://trana` |

## Build & Verify (Admitted Linux Worker Only)

```bash
TMPDB="$(mktemp -d /tmp/blood-kindly-XXXXXX)"
trap 'rm -rf "$TMPDB"' EXIT
blood --db "$TMPDB" check
blood --db "$TMPDB" lint
blood --db "$TMPDB" test --engine vm
blood --db "$TMPDB" build --release --opt 3 --lto full -o bin/ce-kindly-http
```

## CLI Usage

```bash
ce-kindly ask "Set up an Airbnb-for-Compute host and register a company on ce://legal"
ce-kindly review-queue
ce-kindly status
ce-kindly ls
```

## License

MIT — see [LICENSE](LICENSE).
