---
id: redlines-scenarios-throughput
platform: _scenarios/network-throughput-and-stability
maturity: empirical
os_era: "Cross-platform (Windows / Linux hosts & Class A / Class B Routers)"
linked_guides:
  - guides/_scenarios/network-throughput-and-stability.md
last_reviewed: "2026-12"
---

# High-Risk Redlines — Network Throughput & Stability (`_scenarios`)

Load this file whenever diagnosing or tuning bandwidth, latency under load (Bufferbloat), MTU/fragmentation, NIC offloads, Wi-Fi spectrum/backhaul, or DNS latency.

---

## P1 — Conditional Traps (Verify Preconditions + HITL Required)

### `RL-THR-01` — Never Block ICMP Path MTU Discovery Messages on Host or Edge Firewalls
- **Rule**: Never implement blanket "drop all ICMP" firewall rules that discard IPv4 ICMP Type 3 Code 4 (*Fragmentation Needed*) or IPv6 ICMPv6 Type 2 (*Packet Too Big*).
- **Failure Mechanism**: Blocking these ICMP control messages breaks Path MTU Discovery (PMTUD). Small TCP handshake packets succeed while full-sized TLS/HTTPS/SMB payloads silently vanish—creating elusive "MTU blackholes," especially across PPPoE and Overlay VPN tunnels.
- **Common Misconception / Trigger**: Applying overly aggressive "stealth mode / block all ICMP" firewall recipes to reduce network visibility.
- **Safe Alternative**: Explicitly permit essential ICMP/ICMPv6 error and PMTUD types while restricting only unsolicited echo/redirect traffic if desired.

### `RL-THR-02` — Never Enable CPU-Bound Router SQM/QoS Without Checking Hardware Offload Ceiling
- **Rule**: Never activate software-based Active Queue Management (e.g., `CAKE`, `FQ-CoDel`, or deep-inspection QoS) on a router without first checking whether doing so disables hardware NAT/Flow Offloading and whether the router's CPU can sustain the WAN line rate in software.
- **Failure Mechanism**: On high-speed links (typically 500 Mbps to multi-gigabit), disabling hardware packet acceleration on a modest consumer router SoC saturates CPU cores and slashes peak throughput by 50–80%.
- **Common Misconception / Trigger**: Enabling QoS/SQM blindly on every router to fix Bufferbloat without benchmarking post-change peak speed and router CPU load.
- **Safe Alternative**: Measure router CPU utilization and peak throughput before/after enabling SQM; on CPU-constrained routers with fast WAN links, apply upload-only shaping or client-side rate limits on bulk backup/sync apps instead of capping full bidirectional hardware NAT.

### `RL-THR-03` — Never Lower Primary Physical LAN NIC MTU to Work Around a Single Tunnel's Overhead
- **Rule**: Never shrink the MTU of a host's primary physical Ethernet or Wi-Fi adapter (e.g., from `1500` down to `1280` or `1380`) globally just to fix stalls over one PPPoE or Overlay VPN tunnel.
- **Failure Mechanism**: Lowering the physical LAN MTU increases packet-per-second overhead across all local LAN transfers (NAS, SMB, local streaming) and creates asymmetric frame assumptions with other LAN peers.
- **Common Misconception / Trigger**: Setting a low global MTU in Windows/Linux physical adapter settings after observing VPN packet fragmentation.
- **Safe Alternative**: Fix PMTUD (`RL-THR-01`), configure TCP MSS clamping at the WAN PPPoE boundary, and tune MTU strictly on the specific virtual tunnel interface (`TUN`/WireGuard) rather than the physical NIC.

### `RL-THR-04` — Never Force Wide DFS Channels (160 MHz) or 40 MHz on Congested 2.4 GHz Without Stability Testing
- **Rule**: Never lock a router onto `160 MHz` 5 GHz DFS channels in areas with radar interference, and never force `40 MHz` channel width on crowded 2.4 GHz bands.
- **Failure Mechanism**: Radar detection on DFS channels triggers mandatory regulatory channel evacuation, causing abrupt 30–60 second Wi-Fi blackouts; forcing `40 MHz` on 2.4 GHz causes severe adjacent-channel interference and drops legacy IoT devices.
- **Common Misconception / Trigger**: Chasing maximum advertised PHY link rates (`2400 Mbps` / `300 Mbps`) in router settings while ignoring real-world interference and drops.
- **Safe Alternative**: Keep 2.4 GHz at `20 MHz`; use `80 MHz` on clean non-DFS 5 GHz channels when stability matters most, and adopt `160 MHz` only after confirming zero DFS radar evacuations (or use 6 GHz where available).

---

## P2 — Pseudo-Optimizations / Anti-Patterns

### `RL-THR-05` — Never Disable OS TCP Receive Window Auto-Tuning or Apply Blind "TCP Optimizer" Registry Packs
- **Rule**: Never disable OS TCP Receive Window Auto-Tuning (e.g., setting Windows `autotuninglevel=disabled`) or import opaque third-party "gaming/network booster" registry packs (`TcpAckFrequency`, `TCPNoDelay` global overrides, forced legacy Nagle/congestion hacks).
- **Failure Mechanism**: Disabling TCP window scaling starves high-bandwidth, high-latency (high-BDP) connections, capping single-stream throughput to a tiny fraction of line speed; unverified registry packs frequently disable modern RFC-compliant congestion control and offload paths.
- **Common Misconception / Trigger**: Following decades-old ADSL/Windows 7 latency guides on modern gigabit fiber and Windows 11/modern Linux kernels.
- **Safe Alternative**: Verify OS TCP auto-tuning is enabled (`normal`) and address real bottlenecks (Bufferbloat, bad cabling, outdated NIC drivers, DNS latency, or proxy overhead).

### `RL-THR-06` — Never Bulk-Disable All NIC Hardware Offloads Without Single-Variable Telemetry
- **Rule**: Never turn off every NIC offload feature (TSO/LSO, RSC, RSS, Checksum Offload) in bulk as a blanket "stability tweak."
- **Failure Mechanism**: Stripping hardware offloads forces the host CPU to segment and checksum every frame in software, spiking CPU load and degrading throughput on 1 Gbps+ links while masking which single feature (if any) was actually buggy.
- **Common Misconception / Trigger**: Disabling all adapter advanced properties at once to troubleshoot an intermittent stutter.
- **Safe Alternative**: Inspect NIC error counters and link speed first; only toggle one suspect property at a time (e.g., buggy Energy-Efficient Ethernet or a specific broken offload), benchmark immediately, and revert if no measurable gain appears.
