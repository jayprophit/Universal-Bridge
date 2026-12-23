# Onboarding — AI Permit, OS Binding and Payment Network ID

**Date:** 2026-12-23 · **Implementation:** `tools/onboarding_network_id.py` · **Tests:** `tests/test_onboarding_network_id.py` (**5 passed**)

## Owner-defined model
- Every user can register a **unique AI** with a **permit** bound to their **username**.
- The permit is attached to the user's **operating system ID** and assigned to their **government ID** (represented by a one-way commitment; raw government ID is never stored here).
- **Network ID = hash(government-ID commitment + AI ID + OS ID)** (`AETHERIUS-NETWORK-ID-v1`).
- **Network ID is required only for payment transactions.**
- **Browser and normal everyday activities do not require the Network ID.**

## Built and tested
`OnboardingService` + `Permit`:
- register username + unique AI ID + OS ID + government-ID commitment after verified onboarding/KYC permit status;
- rejects duplicate username, duplicate AI ID, duplicate government-ID commitment or duplicate Network ID;
- computes deterministic `nid_<sha256>` from government commitment + AI ID + OS ID;
- public view and audit never expose raw government ID or the commitment; only username/AI/OS/network/permit IDs;
- revoke permit disables payment authorization while browser/everyday activity stays allowed;
- `authorize_activity(action, network_id, username)`:
  - payments (`payment`, `fiat_payment`, `crypto_payment`, `checkout`, `transfer`, etc.) require active Network ID and matching username;
  - browser, search, social post, private note, local preferences, everyday activity do not require Network ID;
- audit log records registration/revocation/payment authorization without sensitive values.

## Security, privacy and compliance boundaries
- **Never commit, log, or put raw government IDs on-chain/Nostr.** Store only a salted one-way commitment (derived on device or by an authorised KYC provider); production key/salt stays in Keychain/Secure Enclave or provider vault.
- Real government-ID verification/KYC requires an authorised provider and owner/legal approval; this module is an in-memory policy simulation, not a KYC provider or legal identity system.
- Payment transactions additionally remain subject to governance policy (`GOVERNANCE_AND_COMPLIANCE.md`) and KYC mode; no-KYC mode does not exempt regulated payments.
- Network ID is a payment-correlation identifier: avoid exposing it in public Nostr/chain data; use chain hashes/verifiable credentials and encrypted Nostr as per `DECENTRALISED_DATA_POLICY.md`.
- Revocation and recovery require authorised appeal/owner process; uniqueness tombstones prevent duplicate AI/government permits.

## Not built yet
- Real OS device attestation binding and app onboarding UI.
- Government-ID/KYC provider integration, verifiable credentials, sanctions/AML screening.
- Decentralised/encrypted permit registry storage (chain/Nostr) and cross-device recovery.
- Legal review and jurisdiction rules for government-ID handling and payment eligibility.
