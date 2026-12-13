# Scenario — Network Throughput & Stability Horizons

> **Trigger**: Load when throughput lags negotiated link/line rate, latency spikes under load (Bufferbloat), selective tunnel/PPPoE payload stalls occur, wireless links suffer dropouts/jitter, or DNS resolution feels sluggish or misrouted.

## 1. Path MTU, MSS Clamping & Tunnel Overhead
- **Attention Signals**: Small control packets and TCP handshakes succeed while large HTTPS/TLS, SMB, or interactive SSH payloads stall selectively—especially over PPPoE WAN links or VPN/TUN encapsulation.
- **Stop Boundary**: Stop when full-sized non-fragmented path probes pass cleanly end-to-end across both physical and tunneled routes with zero payload stalls.
- **Inspection Dimensions**:
  1. Effective MTU across physical NIC, virtual tunnel interfaces, and WAN encapsulation boundary.
  2. End-to-end Path MTU Discovery (PMTUD) reachability and firewall handling of fragmentation-needed / packet-too-big ICMP control messages.
  3. Edge router TCP MSS clamping availability on encapsulated WAN links.
- **Trade-offs & Direction**:
  - **Fix Signaling Before Shrinking Frames**: Restore blocked PMTUD ICMP control paths first.
  - **Scope MTU Strictly to the Bottleneck**: Apply MSS clamping at the WAN encapsulation edge and reduce MTU only on the affected virtual tunnel interface; keep primary physical LAN adapters at standard frame size.
- **Verification Dimensions**: End-to-end non-fragmented payload probes pass at expected path ceiling; previously stalled streams sustain smooth throughput.

## 2. Bufferbloat & Latency-Under-Load Governance
- **Attention Signals**: Low idle latency paired with severe latency/jitter spikes in real-time traffic (calls, SSH, gaming) whenever uplink or downlink saturates.
- **Stop Boundary**: Stop when loaded latency delta remains modest under simultaneous uplink and downlink saturation, or when software shaping would unacceptably throttle a high-speed link.
- **Inspection Dimensions**:
  1. Unloaded vs. upload-loaded vs. download-loaded latency and jitter (measure uplink and downlink separately; asymmetric uplinks bloat first).
  2. Edge router firmware capability (programmable AQM/SQM support vs. closed consumer QoS), hardware packet-offload status, and router CPU utilization at peak line rate.
- **Trade-offs & Direction**:
  - **AQM vs. Hardware Offload Ceiling**: On programmable firmware, active queue management shaped slightly below line rate eliminates bloat, but verify whether disabling hardware NAT/flow offloading bottlenecks router CPU; if CPU-bound, shape uplink only.
  - **Client-Side Uplink Pacing**: On constrained consumer routers where QoS caps total speed, preserve hardware NAT and rate-limit bulk upload/backup applications at the source host.
- **Verification Dimensions**: Loaded latency spike drops substantially under saturation while retaining acceptable peak bandwidth and healthy router CPU headroom.

## 3. Physical Link Negotiation, NIC Offloads & Transport Stack
- **Attention Signals**: Wired links negotiating an order of magnitude below hardware capability, intermittent brief link flaps, micro-stutters, elevated NIC discard/retransmission counts, or single-stream WAN throughput far below link speed on high-RTT paths.
- **Stop Boundary**: Stop when negotiated PHY speed matches hardware capability, interface error counters are negligible, and single-stream TCP throughput approaches expected line rate.
- **Inspection Dimensions**:
  1. Physical layer first: cable integrity, switch port negotiation, duplex state, and interface error/discard counters.
  2. OS transport stack sanity: confirm modern TCP receive-window auto-tuning and congestion control remain enabled (not sabotaged by prior OS transport overrides).
  3. Suspect NIC power-saving and offload controls (energy-efficient link states, coalescing, segmentation, checksum offloads).
- **Trade-offs & Direction**:
  - **Hardware Before Software**: Resolve physical cabling or port-negotiation faults before touching OS transport parameters.
  - **Single-Variable Offload Triage**: Only disable one suspect NIC power-saving or offload feature at a time when telemetry implicates drops or stalls; revert immediately if measurements do not improve.
- **Verification Dimensions**: Full negotiated PHY link rate, clean error/retransmission counters, zero spurious link resets, and expected local LAN and high-RTT WAN throughput.

## 4. Wireless Spectrum, Mesh Backhaul & Roaming Orchestration
- **Attention Signals**: High advertised wireless PHY rate paired with low real throughput, periodic multi-second dropouts on radar-shared bands, high gateway latency jitter over Wi-Fi, or poor speed on Mesh satellite nodes.
- **Stop Boundary**: Stop when real wireless throughput, gateway large-packet jitter, and multi-AP roaming handoffs are already stable.
- **Inspection Dimensions**:
  1. Active band, channel width, radar-shared (DFS) channel occupancy, and neighboring spectrum congestion.
  2. Mesh backhaul topology (wired Ethernet backhaul vs. dedicated radio vs. shared wireless hops).
  3. Client signal quality, roaming behavior (sticky client vs. ping-pong thrashing), and gateway jitter at actual usage positions.
- **Trade-offs & Direction**:
  - **Wired Backhaul Priority**: Connecting Mesh satellites over wired Ethernet eliminates wireless hop halving and provides the highest stability jump.
  - **Channel Width vs. Stability**: Favor narrow interference-resilient widths on congested legacy bands and clean non-DFS channels when stability outweighs peak synthetic PHY rates; adopt wider channels only where radar events and congestion are confirmed absent.
  - **Coordinated Roaming**: Leave coordinated Mesh channel/steering defaults intact unless measurements prove sticky-client or thrashing defects.
- **Verification Dimensions**: Zero radar-evacuation drops over observation window, lower wireless gateway jitter, smooth AP handoffs, and improved satellite-node throughput.

## 5. DNS Resolution Latency & CDN Geo-Accuracy
- **Attention Signals**: Sluggish time-to-first-byte on new domains, intermittent lookup timeouts, or downloads/streams routing to distant high-latency CDN edges.
- **Stop Boundary**: Stop when local cached lookups are near-instant, uncached resolution latency is consistently low, and major CDNs localize accurately.
- **Inspection Dimensions**:
  1. Active DNS resolution chain (respecting any active virtual TUN/Split-DNS plane—defer DNS authority coexistence to `multi-plane-networking`).
  2. Cached vs. uncached latency and failover behavior (detecting unreachable primary resolvers that stall queries until timeout).
  3. Geo-routing quality (CDN edge RTT differences across ISP vs. public encrypted resolvers).
- **Trade-offs & Direction**:
  - **Eliminate Dead Primaries & Preserve Geo-Localization**: Remove unreachable resolvers, enable local caching, and balance privacy-oriented encrypted resolvers against regional CDN proximity; configure upstreams inside the active virtual DNS core if one governs the host.
- **Verification Dimensions**: Lower uncached median and tail lookup latency, zero failover stalls, low-RTT regional CDN endpoints, and intact internal/overlay name resolution.
