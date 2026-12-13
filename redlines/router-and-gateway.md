---
id: redlines-router-and-gateway
platform: router-and-gateway
maturity: empirical
os_era: "Consumer/ISP Class A WebUI & Open/Enterprise Class B Firmware"
linked_guides:
  - guides/router-and-gateway/boundary-wifi-and-nat.md
last_reviewed: "2026-12"
---

# High-Risk Redlines — Router & Gateway (`router-and-gateway`)

Boundary-network guardrails for home routers, Mesh nodes, and upstream ISP gateways/modems. Inherited alongside [`redlines/_common.md`](./_common.md).

---

## P0 — Never Cross (Network Lockout / Connectivity Loss)

### `RL-RTR-01` — Never Apply Remote WAN or Management Firewall Changes Without Auto-Revert or Local OOB Access
- **Rule**: Never modify WAN access rules, management interface bindings, LAN subnet ranges, or default firewall drop policies over a remote session unless the firmware provides a timed auto-revert ("commit-confirm" / rollback timer) or a human with local wired console access is physically present.
- **Failure Mechanism**: A single misordered drop rule or incorrect interface binding immediately terminates the administrative session with no remote recovery path.
- **Common Misconception / Trigger**: Hardening a router's firewall remotely over Overlay VPN or WAN management without testing rollback semantics.
- **Safe Alternative**: Perform boundary/management edits from a local wired LAN client, or use explicit timed auto-revert mechanisms on Class B firmware.

---

## P1 — Conditional Traps (Verify Preconditions + HITL Required)

### `RL-RTR-02` — Never Blindly Disable UPnP Before Auditing P2P & Overlay VPN Traversal Dependencies
- **Rule**: Never disable router UPnP (IGD) globally based solely on generic hardening checklists without first checking active UPnP port-mapping leases and whether LAN hosts rely on it for Overlay VPN / WireGuard direct peer-to-peer NAT traversal.
- **Failure Mechanism**: Disabling UPnP when an Overlay VPN or P2P workload uses dynamic UDP mappings forces traffic onto high-latency relay servers (TURN/DERP), severely degrading throughput and latency—especially behind multi-layer NAT.
- **Common Misconception / Trigger**: Treating UPnP as universally malicious without inspecting what actually holds active leases.
- **Safe Alternative**: Inspect active UPnP lease tables first. If an Overlay VPN relies on it on a trusted home LAN, either retain UPnP alongside host-level firewall hardening or replace it with explicit static UDP port forwarding for the target peer.

### `RL-RTR-03` — Never Force WPA3-Only or Remove Transitional Modes Before Auditing Legacy IoT Clients
- **Rule**: Never switch a primary household Wi-Fi SSID to strict `WPA3-SAE` (or drop legacy compatibility modes on closed firmware that only exposes grouped dropdowns like `WPA/WPA2` vs `WPA2/WPA3`) without first inventorying older smart-home/IoT devices and alerting the user.
- **Failure Mechanism**: Legacy Wi-Fi 4/IoT microcontrollers often fail PMF (Protected Management Frames) or SAE handshakes and silently fall offline permanently until manually re-paired.
- **Common Misconception / Trigger**: Upgrading Wi-Fi encryption automatically without checking connected clients or noting that consumer Class A firmware often lacks a pure `WPA2-PSK` option.
- **Safe Alternative**: Inventory connected clients first; move legacy IoT devices to an isolated IoT/guest SSID if available, or confirm with the user before transitioning the main SSID to `WPA2-PSK/WPA3-SAE`.

### `RL-RTR-04` — Never Modify Upstream ISP CPE/Modem Bridge, VLAN, or Auth Parameters Without Full Backup & Physical Access
- **Rule**: Never switch an upstream ISP gateway/modem between Route and Bridge mode, alter WAN VLAN tags, or touch provisioning/TR-069 settings unless original PPPoE/VLAN credentials are verified and recorded locally and physical reset access is available.
- **Failure Mechanism**: Mismatched VLAN tags or missing PPPoE credentials cause total household WAN outage and can break bundled IPTV/VoIP services.
- **Common Misconception / Trigger**: Attempting to eliminate double NAT remotely or via incomplete WebUI scraping without verifying upstream ISP parameters.
- **Safe Alternative**: Keep upstream CPE structural edits strictly supervised on-site; when upstream CPE admin access is restricted or automation-blocked, apply defense-in-depth at the downstream primary router and host firewalls first.

---

## P2 — Pseudo-Optimizations / Anti-Patterns

### `RL-RTR-05` — Never Force Static Channels or Aggressive Roaming Overrides on Stable Multi-Node Mesh Networks
- **Rule**: Never override Mesh radio orchestration with rigid static channel locks or extreme RSSI kick-off thresholds when client handoff, throughput, and gateway ping jitter are already clean.
- **Failure Mechanism**: Hardcoded channels collide with neighborhood radar/DFS/interference shifts, and aggressive kick-off thresholds trigger disconnect/reconnect loops for edge-of-coverage devices.
- **Common Misconception / Trigger**: Copying single-router tuning folklore onto coordinated EasyMesh/multi-AP systems.
- **Safe Alternative**: Benchmark actual gateway RTT/jitter and handoff behavior first; intervene only when interference or sticky-client measurements prove a defect.
