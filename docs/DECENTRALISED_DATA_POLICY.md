# Decentralised Data Policy — chain or Nostr for all projects

**Date:** 2026-12-23 · **Owner policy:** all persistent shared data in every Aetherius project/build is stored **on-chain (blockchain)** or **on Nostr**. Meaning fully decentralised: no central application database or proprietary server is the source of truth.

## Data routing policy

| Data / action class | Destination | Notes |
|---|---|---|
| Payments, settlement, ledgers, balances | **Chain** | Simulated practice only until owner compliance/audit; no real wallets/funds now |
| Ownership, assets, tickets, credentials, registry anchors | **Chain** | Store hashes/commitments; no personal data on-chain |
| Provenance, supply-chain attestations, contract/evidence anchors | **Chain** | Hash + chain tx; content encrypted/off-chain via Nostr |
| Consensus votes, validator/attestation records, cross-chain messages | **Chain** | Cross-chain consensus goal (ordos.io-inspired improved) |
| Social posts, profiles, communities, reviews, event announcements | **Nostr** | Signed NIP-01 events; relays are replaceable transport |
| Creator publishing, notifications, presence, public updates | **Nostr** | User-controlled identity/keys; anti-spam/moderation |
| Direct messages, private notes, drafts, preferences | **Nostr (encrypted)** | Requires NIP-44-grade encryption; never plaintext on relays; never central DB |
| Purchase + announcement, NFT marketplace, ticket + social post, creator payout + announcement | **Both** | Chain settles/owns; Nostr announces/shares |
| Local device cache / offline outbox | **Local ephemeral only** | Encrypted cache/outbox; sync to chain/Nostr when online; not authority |

## Rules
- Persistent app data is **never** stored only in a central server database. Relays and infrastructure are interchangeable transport, not custodians.
- No plaintext secrets or personal data on-chain. Sensitive content must be encrypted Nostr payloads or chain hash commitments.
- Private keys (`nsec`/wallet keys) stay in Keychain/Secure Enclave; Agent-Bridge is the only signing/execution authority with approval/audit.
- Relays/nodes: replaceable pools, read-only public defaults, retry/offline queue, no central lock-in.
- High-risk actions (payments, live trading, custody, token issuance, robotics/medical) remain owner/legal/security gated.
- Existing centralised fixtures/mocks must be labelled and migrated; no fake claims of decentralisation when only local simulation exists.

## Implemented now (simulation/verification only)
- `tools/app_chain_nostr_integration.py` + tests: routes app actions to chain / Nostr / both; private Nostr actions are blocked pending NIP-44 encryption (never plaintext); no local persistent category. **6 tests passed locally.**
- `tools/estate_protocols.py`: NIP-01 event id + BIP340 sign/verify, internal evidence ledger; `tools/cross_chain_consensus_sim.py` + 4 tests.
- Not live: chain nodes/wallets/contracts, Nostr publishing/relays, NIP-44 encryption, Tor/onion transport.

## Applies to
All projects: Aetherius-OS, Aetherius-ONE, Agent-Bridge, Genesis, Genesis-Model, Genesis Human/World, IDE-Workspace, Pi-Agent, Poietek, Universal-Bridge, LedgerLands, football-card-game, MAT, hive-mind, and all Aetherius apps/platforms. A copy of this policy is placed in each active repo; app-level TODO lists must implement it.
