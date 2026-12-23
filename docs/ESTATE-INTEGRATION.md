# Estate integration and shared policy adoption — Universal Bridge for DAWs, devices and other tools

**Date:** 2026-12-23 · **Repository:** `jayprophit/Universal-Bridge`

Audio/device/tool bridge and integration workstream.

## Shared estate policies adopted in this repository

- [Decentralised data policy](DECENTRALISED_DATA_POLICY.md) — app data routes to chain, Nostr or both; no central application database; local cache is ephemeral.
- [Governance and compliance](GOVERNANCE_AND_COMPLIANCE.md) — restricted/standard/unrestricted modes, KYC/no-KYC handling, consensus and non-bypassable hard invariants.
- [Onboarding and Network ID](ONBOARDING_AND_NETWORK_ID.md) — Network ID derived from unique AI permit + OS identity + government-ID commitment; required for payments only.
- [Communication service](COMMUNICATION_SERVICE.md) — E2E-encrypted messaging, attachments, groups, calls and media frames; transport integration remains simulated pending device adapters.
- [Mesh and smart network](MESH_AND_SMART_NETWORK.md) — multi-hop store-and-forward mesh simulation and policy-scored smart transport selection.
- [AI models and protocols](AI_MODELS_AND_PROTOCOLS.md) — model/learning catalogue and AI protocol contracts; deterministic local baselines are not trained neural models.

## Boundaries

- These documents are shared policy/architecture references; adopting them does not mean every capability is implemented here.
- Live high-risk actions (payments, custody, trading, mainnet writes, token issuance, robotics actuation, medical actions) remain owner/legal/security gated.
- No secrets, raw government IDs or private keys belong in this repository, logs, prompts or plaintext relay messages.
- Forked upstream code is never vendored blindly; provenance, licence, security and tests are required first.
