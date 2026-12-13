# Redlines — Network Throughput & Stability (`_scenarios/network-throughput-and-stability`)

Paired with `guides/_scenarios/network-throughput-and-stability.md`.

## P1 — Conditional Trap (Verify Preconditions + HITL)

### `RL-THR-01` — Blocking Path MTU Discovery Control Messages
- **Boundary**: Never deploy blanket ICMP-drop firewall policies that discard IPv4 *Fragmentation Needed* or IPv6 *Packet Too Big* control messages.
- **Failure Mechanism**: Suppressing PMTUD creates silent MTU blackholes where TCP handshakes succeed while full-sized application payloads stall indefinitely across PPPoE or tunnel boundaries.
- **Safe Direction**: Permit essential PMTUD ICMP/ICMPv6 error types end-to-end across host and edge firewalls.

### `RL-THR-02` — Enabling CPU-Bound Queue Shaping Without Verifying Hardware-Offload Ceiling
- **Boundary**: Never enable software Active Queue Management or deep QoS on a router without measuring hardware-offload deactivation impact and CPU ceiling at WAN line rate.
- **Failure Mechanism**: Disabling hardware packet acceleration on modest router SoCs saturates CPU cores and cuts peak bandwidth drastically on high-speed links.
- **Safe Direction**: Benchmark peak throughput and router CPU load before/after shaping; if CPU-bound, shape only the narrower uplink or apply source-side rate caps in bulk sync clients.

### `RL-THR-03` — Shrinking Primary Physical LAN MTU Globally for a Single Tunnel
- **Boundary**: Never reduce the primary physical Ethernet or Wi-Fi adapter MTU globally just to compensate for overhead on a single PPPoE or Overlay VPN path.
- **Failure Mechanism**: Global LAN MTU reduction raises packet-per-second overhead across all local transfers and breaks standard frame assumptions among LAN peers.
- **Safe Direction**: Restore PMTUD, apply TCP MSS clamping at the WAN encapsulation edge, and tune MTU strictly on the affected virtual tunnel interface.

### `RL-THR-04` — Forcing Radar-Sensitive Wide Channels or Oversized Legacy Bands Without Stability Validation
- **Boundary**: Never force ultra-wide DFS channels in radar-active environments or wide channel bonding on congested legacy 2.4 GHz spectrum without validating dropout and interference stability.
- **Failure Mechanism**: Regulatory radar evacuations cause abrupt multi-second wireless blackouts; wide bonding on crowded legacy bands degrades effective throughput and drops older IoT clients.
- **Safe Direction**: Prioritize clean non-DFS spectrum and narrow legacy-band widths; adopt wider channels only where interference and radar events are confirmed absent.

## P2 — Pseudo-Optimization / Anti-Pattern

### `RL-THR-05` — Disabling Modern TCP Auto-Tuning or Importing Legacy Network Registry Packs
- **Boundary**: Never disable OS TCP receive-window scaling or apply opaque third-party network-booster registry templates.
- **Failure Mechanism**: Disabling dynamic window scaling starves high-bandwidth-delay-product connections and undermines modern RFC-compliant congestion control.
- **Safe Direction**: Preserve standard OS TCP auto-tuning and resolve measurable physical, queue, driver, or DNS bottlenecks.

### `RL-THR-06` — Bulk-Disabling All NIC Hardware Offloads Simultaneously
- **Boundary**: Never disable all NIC hardware offloads (segmentation, coalescing, checksum, scaling) in bulk as a blanket stability tweak.
- **Failure Mechanism**: Shifting packet framing and checksumming onto the host CPU increases utilization and reduces high-rate throughput while obscuring which single feature, if any, was defective.
- **Safe Direction**: Inspect physical link negotiation and error counters first; toggle only one suspect offload or power-saving feature at a time and revert if telemetry shows no gain.

### `RL-THR-07` — Overriding Stable Multi-Node Mesh Orchestration or Forcing Sticky Client Roaming
- **Boundary**: Never force rigid static channels or extreme kick-off thresholds on coordinated multi-node Mesh APs, and never blindly lower client Wi-Fi roaming aggressiveness to minimum in Mesh homes.
- **Failure Mechanism**: Static channels collide with shifting neighborhood interference, aggressive kick-offs cause disconnect loops, and suppressed client roaming creates sticky clients clinging to distant weak nodes.
- **Safe Direction**: Benchmark actual gateway jitter and handoff telemetry first; intervene only when measurements prove ping-pong thrashing or sticky-client degradation.
