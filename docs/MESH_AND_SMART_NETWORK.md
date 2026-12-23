# Mesh Network and Smart Network

Local, tested simulations for resilient peer-to-peer and policy-driven transport
selection. **No real radio, WiFi Direct, Bluetooth, LoRa, satellite, Tor, socket
or cloud operation is performed on iPad.**

## `tools/mesh_network.py` — multi-hop mesh

- Nodes, bidirectional links with quality/latency/online state, node online/battery.
- Shortest-path discovery with `balanced`, `quality`, or `latency` metrics; hop limit and loop avoidance.
- Fragmentation/MTU splitting and destination reassembly.
- Per-node dedupe keys `(message id, fragment index)` and TTL drop protection.
- Store-and-forward buffering when a destination or downstream link is offline; `flush_buffers()` retries.
- Relays treat payload bytes as opaque ciphertext and never log payload bytes; compatible with
  `tools.private_nostr_envelope` end-to-end encryption.
- Tests (`tests/test_mesh_network.py`, **6 passed locally**):
  encrypted multi-hop delivery; alternate route on link failure; fragmentation/reassembly;
  duplicate/TTL loop protection; offline destination flush; invalid inputs/offline source.

Limitations: no real radio discovery, link-layer encryption, routing protocol conformance,
congestion control, energy harvesting, NAT traversal, or cross-mesh federation; buffers are in-memory.

## `tools/smart_network.py` — smart/adaptive network selection

- Scored transport profiles: `balanced`, `realtime`, `bulk`, `emergency`, `low_power`, `private`.
- Metrics per path: availability, latency, cost/MB, signal, congestion, battery cost, payload limit, trusted flag.
- Eligibility thresholds (signal/latency/payload/trust/emergency floor), deterministic ranking.
- Failure handling: failure penalty, circuit breaker after repeated failures, failover to next path,
  offline queue and `flush_offline()`, `heal()` recovery, dynamic metric updates.
- `private` profile never chooses untrusted paths (e.g. relay); emergency requires usable signal.
- Audit stores path names, byte counts and status only; never payload contents.
- Tests (`tests/test_smart_network.py`, **6 passed locally**):
  profile selection; low-power/private trust; payload limits; circuit breaker/failover/offline flush;
  dynamic metrics/validation; no payload logging.

Limitations: scores are local policy heuristics, not measured live link quality; no live network
interface, socket, Tor transport, QoS enforcement, billing metering, or cloud controller.
Transports remain simulated endpoints.
