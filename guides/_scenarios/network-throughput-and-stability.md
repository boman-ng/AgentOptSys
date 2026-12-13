---
id: guide-scenario-network-throughput-stability
platform: _scenarios/network-throughput-and-stability
maturity: empirical
os_era: "Cross-platform (Windows / Linux hosts & Class A / Class B Routers)"
inherits:
  - guides/_common/methodology.md
linked_redlines:
  - RL-NET-01
  - RL-RTR-02
  - RL-RTR-05
  - RL-THR-01
  - RL-THR-02
  - RL-THR-03
  - RL-THR-04
  - RL-THR-05
  - RL-THR-06
  - RL-WLAP-07
last_reviewed: "2026-12"
---

# Scenario Guide — Network Throughput & Stability Tuning

> [!CAUTION]
> **Synchronized Guardrail Summary** (Full definitions in [`redlines/_scenarios-throughput.md`](../../redlines/_scenarios-throughput.md)):
> - `RL-THR-01` (**P1**): Never drop ICMP *Fragmentation Needed* / ICMPv6 *Packet Too Big* (breaks Path MTU Discovery).
> - `RL-THR-02` (**P1**): Benchmark router CPU & hardware-offload trade-offs before enabling software SQM/QoS on high-speed links.
> - `RL-THR-03` (**P1**): Adjust MTU on the specific tunnel or WAN PPPoE boundary—never shrink the primary physical LAN NIC MTU globally.
> - `RL-THR-04` (**P1**): Do not force 160 MHz DFS channels or 40 MHz on crowded 2.4 GHz without validating drop/interference stability.
> - `RL-NET-01` (**P1**): Keep DNS tuning inside the active virtual TUN/Split-DNS plane if present; never bypass it with OS DoH.

> **Conditional Load Trigger**: Load this guide when baseline probes or user symptoms show throughput far below line rate, latency spikes under load (Bufferbloat), selective TLS/VPN stalls, periodic Wi-Fi dropouts/jitter, or sluggish DNS resolution.

---

## 1. Path MTU / MSS Blackhole & Encapsulation Overhead

### Baseline Signals
- Small pings and TCP handshakes succeed, yet certain HTTPS sites, large SMB copies, or interactive SSH output mysteriously hang or stall—particularly over PPPoE WAN links, WireGuard/Overlay VPNs, or nested TUN proxies.

### Stop / Do-Not-Touch Criteria
- Stop if full-sized Don't-Fragment (DF) pings pass cleanly across both the physical WAN path and any active tunnel path with zero transfer stalls.

### What to Inspect (Read-Only)
1. Configured MTU on the physical NIC, virtual TUN/VPN interfaces, and router WAN interface (Ethernet `1500` vs PPPoE `1492`).
2. End-to-end Path MTU via binary search using DF-bit pings (`IPv4 payload + 28B header`; `IPv6 payload + 48B header`) across both direct and tunneled paths.
3. Host/router firewall rules for accidental filtering of ICMP Type 3 Code 4 / ICMPv6 Type 2 (PMTUD).
4. Router TCP MSS clamping state (Class B firmware).

### Strategy & Trade-offs
- **Restore PMTUD First**: Ensure ICMP *Fragmentation Needed* / *Packet Too Big* is permitted end-to-end before touching any MTU value.
- **Scope Fixes to the Bottleneck Layer**: Enable WAN MSS clamping on PPPoE routers; adjust MTU strictly on the virtual tunnel interface to leave headroom for outer IPv4/IPv6 + UDP/encryption headers, leaving physical LAN NICs at standard `1500`.

### Verification Criteria
- DF-bit pings pass at the calculated maximum payload without fragmentation; previously hanging HTTPS/SSH/SMB transfers sustain smooth throughput.

### Linked Redlines
- `RL-THR-01`, `RL-THR-03`

---

## 2. Bufferbloat & Latency-Under-Load Governance (SQM / QoS)

### Baseline Signals
- Idle ping is low (`< 15 ms`), yet video calls, voice chat, SSH, or gaming stutter severely whenever another device or backup job saturates uplink or downlink bandwidth.

### Stop / Do-Not-Touch Criteria
- Stop if loaded RTT increases by less than `~15–20 ms` under full upload and download saturation.
- Do not enable CPU-intensive router SQM if it cuts peak throughput unacceptably on a high-speed WAN link.

### What to Inspect (Read-Only)
1. Baseline unloaded RTT vs upload-loaded RTT vs download-loaded RTT (test upload and download independently—asymmetric home uplinks are the most common Bufferbloat trigger).
2. Router capability tier (Class A closed WebUI vs Class B OpenWrt/BSD supporting `CAKE`/`FQ-CoDel`), current hardware NAT/Flow Offloading state, and router CPU load during peak transfer.

### Strategy & Trade-offs
- **Class B Firmware (SQM / AQM)**: Enable `CAKE` or `FQ-CoDel` shaped to ~85–95% of measured stable line rate. If full bidirectional shaping exceeds router CPU capacity on gigabit+ lines, shape **uplink only** (usually much narrower and more prone to bloat) or retain hardware offload on downlink.
- **Class A Firmware (No True SQM)**: Verify whether built-in QoS silently cripples peak speed; if so, keep hardware NAT enabled and cap upload rates (~80–85% of ISP uplink) inside heavy client sync/backup tools.

### Verification Criteria
- Loaded RTT spike drops substantially under simultaneous saturation while preserving acceptable peak bandwidth and healthy router CPU headroom.

### Linked Redlines
- `RL-THR-02`

---

## 3. Host NIC Physical Link, Offloads & TCP Stack Integrity

### Baseline Signals
- Wired Ethernet capped near `95 Mbps` (`100 Mbps` fallback), micro-stutters or brief link resets on Ethernet/Wi-Fi, single-stream WAN throughput far below link speed on high-RTT paths, or rising NIC discard/TCP retransmission counters.

### Stop / Do-Not-Touch Criteria
- Stop if negotiated PHY speed matches hardware capability (`1 Gbps` / `2.5 Gbps` / full Wi-Fi PHY), interface error counters are near zero, and single-stream TCP throughput meets line expectations.
- Do not install third-party "TCP optimizer" tools or bulk-disable NIC offloads.

### What to Inspect (Read-Only)
1. Negotiated link speed and duplex (isolating faulty cables/switch ports causing `100 Mbps` fallback before blaming OS settings).
2. OS TCP stack parameters: confirm Receive Window Auto-Tuning is active (`normal`) and check current congestion control provider.
3. Interface packet discard/error counters and TCP retransmission ratios.
4. Suspect NIC power/offload properties: Energy-Efficient Ethernet (EEE / Green Ethernet), selective suspend, interrupt moderation, and specific hardware offloads (RSC/LSO/UDP checksum).

### Strategy & Trade-offs
- **Hardware Layer Before OS Layer**: Replace degraded cables or faulty switch ports first when wired negotiation drops to `100 Mbps`.
- **Restore Healthy OS Defaults**: Re-enable TCP Receive Window Auto-Tuning if a prior tweak disabled it.
- **Surgical Single-Variable NIC Triage**: Only if telemetry shows link flaps, stalls, or jitter on an otherwise healthy driver, test disabling **one** suspect feature (commonly EEE/Green Ethernet or a known-buggy RSC/UDP offload), re-benchmark, and revert immediately if unchanged.

### Verification Criteria
- Full PHY link speed verified; zero spurious link resets; local LAN (`iperf3`) and high-RTT WAN single-stream throughput match expected line rate with low retransmission ratio.

### Linked Redlines
- `RL-THR-05`, `RL-THR-06`

---

## 4. Wi-Fi Spectrum, Channel Width & Mesh Backhaul Optimization

### Baseline Signals
- High advertised Wi-Fi PHY rate paired with poor real throughput, abrupt 30–60 second 5 GHz disconnects, elevated gateway large-packet RTT jitter on Wi-Fi, or sharply degraded speed on Mesh satellite nodes.

### Stop / Do-Not-Touch Criteria
- Stop if real Wi-Fi throughput, gateway large-packet RTT/jitter, and Mesh roaming handoffs are already stable.
- Do not force static channels or extreme roaming kick-off thresholds on stable Mesh deployments.

### What to Inspect (Read-Only)
1. Active band (`2.4 / 5 / 6 GHz`), channel number (DFS vs non-DFS), channel width (`20 / 40 / 80 / 160 MHz`), and neighboring channel congestion.
2. Mesh backhaul topology (wired Ethernet backhaul vs dedicated wireless radio vs shared wireless backhaul).
3. Client RSSI/SNR and large-packet (`~1472B`) gateway RTT/jitter at actual working locations.

### Strategy & Trade-offs
- **Wired Backhaul First**: Converting wireless Mesh satellites to wired Ethernet backhaul eliminates multi-hop airtime halving and delivers the largest stability gain.
- **Channel Width vs Interference/Radar**: Keep 2.4 GHz strictly at `20 MHz`; on 5 GHz, prefer `80 MHz` on clean non-DFS channels for zero radar evacuations, stepping up to `160 MHz` only when DFS radar events are absent or on 6 GHz spectrum.
- **Preserve Coexistence & Traversal**: Combine clean RF topology with UPnP/static port-mapping awareness so P2P/Overlay VPN links avoid relay fallback (`RL-RTR-02`).

### Verification Criteria
- Zero DFS-triggered disconnects over observation window; gateway large-packet RTT/jitter and sustained wireless throughput improve across primary and satellite coverage zones.

### Linked Redlines
- `RL-RTR-02`, `RL-RTR-05`, `RL-THR-04`, `RL-WLAP-07`

---

## 5. DNS Resolution Latency & CDN Geo-Accuracy

### Baseline Signals
- Noticeable pause before first byte (TTFB) on new domains, intermittent lookup timeouts, or downloads/streams routing to unexpectedly distant high-RTT CDN nodes despite fast local bandwidth.

### Stop / Do-Not-Touch Criteria
- Stop if local cached lookups resolve in `< 5 ms`, uncached lookups resolve consistently in `< 30–40 ms`, and major CDNs resolve to low-RTT regional edges.

### What to Inspect (Read-Only)
1. Active DNS authority chain (OS stub → router cache → upstream ISP/public resolver, or virtual TUN/Split-DNS core).
2. Cached vs uncached lookup latency and timeout/failover behavior (check whether an unreachable primary DNS entry forces multi-second timeouts before hitting secondary).
3. CDN endpoint RTT comparison between current resolver and candidate regional/encrypted resolvers (checking EDNS Client Subnet / GeoDNS impact).

### Strategy & Trade-offs
- **Respect Active Virtual DNS Authority**: When a TUN proxy or Split-DNS stack governs routing, tune upstream resolvers **inside** that stack rather than enabling OS/browser DoH bypass (`RL-NET-01`).
- **Eliminate Dead Primaries & Balance Privacy vs Geo-Routing**: Remove unreachable DNS entries; favor low-RTT resolvers that preserve regional CDN localization over distant public resolvers that add both lookup latency and suboptimal CDN paths; ensure local DNS caching is active.

### Verification Criteria
- Uncached lookup median and p95 latency drop cleanly; zero fallback timeout spikes; major CDNs resolve to low-RTT local edges without breaking internal/overlay domains.

### Linked Redlines
- `RL-NET-01`
