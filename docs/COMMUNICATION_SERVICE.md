# Communication Service — calls, messaging, groups, attachments and multi-transport routing

**Module:** `tools/communication_service.py` · **Crypto:** `tools/private_nostr_envelope.py`
**Status:** local working prototype with passing unit tests; **SIMULATION_ONLY transports**

## What is implemented

- **End-to-end encryption** for messages, attachments, group messages, call signalling and call media frames:
  - secp256k1 ECDH shared secret from sender private key + recipient public key;
  - HKDF-style per-nonce key derivation; ChaCha20 encryption; HMAC-SHA256 authentication;
  - private keys remain inside `SecureCommClient`; the hub/transports receive only public keys and ciphertext envelopes.
- **Direct messaging** (`send_text`) and **encrypted attachments** (`send_attachment`).
- **Group messaging** (`create_group`, `send_group_text`): one ciphertext envelope per recipient; an outsider cannot send or decrypt.
- **Calls** (`start_call`, `answer_call`, `end_call`, `send_media_frame`):
  - `audio`, `video`, `screen` media labels;
  - ringing → connected → ended state machine;
  - per-frame encrypted media with strictly increasing sequence numbers per sender;
  - tampered frames and wrong-key decryption fail authentication.
- **Transport manager** with simulated routing and deterministic fallback:
  - WiFi → internet relay → cellular → Bluetooth → mesh → satellite;
  - per-transport payload limits, priority, cost, latency;
  - offline queue if no route is available; `flush_offline()` delivers when a route returns.
- **Audit** stores delivery metadata/status only — never plaintext or ciphertext payloads.

## Honest limitations

- **WiFi, Bluetooth, cellular, satellite, internet relay and mesh are simulated endpoints in this module.** No radio, sockets, relay publishing, WebRTC media plane or actual satellite modem is invoked on the iPad. Real device/network integration requires host adapters and owner approval.
- The cryptographic envelope is **not certified NIP-44 v2 byte-compatible** and has had **no external audit**.
- No forward-secret ratchet/key rotation yet; no signed identity binding yet; the public-key directory and call membership are local hub state.
- No live key exchange, no group key agreement (per-recipient envelopes), no media codec/RTP/SRTP, no delivery receipts, no push notifications.
- Call signalling is policy-checked by the local hub, not by a remote authenticated service.

## Tests

`python3 tests/test_communication_service.py -v` — **8 passed locally**:
public-key E2E/tamper, transport fallback, offline queue → satellite flush, ciphertext-only messages/attachments, group per-recipient encryption, call signalling/media/end, call access control/tampered frame, validation/sequence.

`tests/test_private_nostr_envelope.py` — 4 passed; `tests/test_private_message_service.py` — 5 passed.
