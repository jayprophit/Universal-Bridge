# Governance, Compliance, Rules, Consensus, KYC and Modes

**Date:** 2026-12-23 · Policy engine: `tools/governance_policy.py` · tests: `tests/test_governance_policy.py` (**6 passed**)

## Core design
Governance is built into the estate alongside chain/Nostr decentralisation:
- **Progressive modes:** `restricted` (safest defaults) → `standard` → `unrestricted`.
- **KYC modes:** `kyc` (regulated services require verified status) and `no_kyc` (permissionless/self-custody/privacy-first features).
- **Consensus gating:** high-impact rules (live chain writes, contract deployment, custody) require owner approval and weighted consensus quorum.
- **Hard invariants** apply in **every mode including unrestricted**: never export secrets, bypass audit, disable emergency stop, use non-consensual private data, self-grant permission, or act illegally/harmfully. Unrestricted relaxes configurable capability rules, not these hard boundaries.
- **Laws/regulations/rules** are per-jurisdiction policy profiles; the engine enforces configurable rules and preserves audit, but it is **not automatic legal compliance or legal advice**. Owner/counsel must configure jurisdiction-specific requirements.

## KYC vs no-KYC
- **KYC mode:** regulated services (fiat payments, regulated marketplaces/trading, custody/banking) require the actor to be KYC-verified by an authorised provider; only verification status/reference is checked, not documents in code.
- **No-KYC mode:** enables non-regulated permissionless features (practice currency, self-custody, public Nostr, direct peer interactions) without KYC. It **does not exempt regulated actions** — fiat/regulated/custody rules still deny with `kyc_required`.
- Switching modes is owner-only, requires explicit approval + confirmation, is logged/reversible, and never grants AI self-authorisation.

## Decision result statuses
`allowed`, `approval_required`, `consensus_required`, `kyc_required`, `denied_mode`, `denied_hard_invariant`, `denied_unknown_action`.

## Implemented and tested
- Mode switch with owner approval/confirmation and audit log.
- Restricted/standard/unrestricted rules; owner approval; weighted consensus with quorum.
- KYC/no-KYC modes; regulated action gating; no-KYC does not bypass regulated KYC.
- Hard invariants deny even in unrestricted mode; unknown actions deny.
- **Not implemented:** real KYC provider, jurisdiction legal rule packs, identity/credential verification, live chain/Nostr transports, smart-contract governance, tax/AML reporting.

## Applies to all projects
All Aetherius builds and apps share this governance layer; chain actions use cross-chain consensus simulation (`tools/cross_chain_consensus_sim.py`), Nostr/private data uses `DECENTRALISED_DATA_POLICY.md`, and Agent-Bridge remains the sole execution/signing authority.
