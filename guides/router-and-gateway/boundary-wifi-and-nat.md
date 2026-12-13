---
id: guide-router-boundary-wifi-nat
platform: router-and-gateway
maturity: empirical
os_era: "Consumer/ISP Class A WebUI & Open/Enterprise Class B Firmware"
inherits:
  - guides/_common/methodology.md
linked_redlines:
  - RL-COM-01
  - RL-RTR-01
  - RL-RTR-02
  - RL-RTR-03
  - RL-RTR-04
  - RL-RTR-05
last_reviewed: "2026-12"
---

# Router & Gateway — Boundary Security, IPv6, Wi-Fi & NAT Trade-offs

> [!CAUTION]
> **Synchronized Guardrail Summary** (Full definitions in [`redlines/router-and-gateway.md`](../../redlines/router-and-gateway.md)):
> - `RL-RTR-01` (**P0**): Never apply remote WAN/management firewall edits without auto-revert or local wired OOB access.
> - `RL-RTR-02` (**P1**): Audit active UPnP leases and P2P/Overlay VPN dependencies before disabling UPnP.
> - `RL-RTR-03` (**P1**): Inventory legacy IoT clients before switching primary Wi-Fi to `WPA2/WPA3` or `WPA3-Only`.
> - `RL-RTR-04` (**P1**): Never alter upstream ISP CPE bridge/VLAN/PPPoE settings without recorded credentials and physical access.

---

## 0. Firmware Capability Classification (Inspect First)

Before recommending actions, classify the target edge device:
- **Class A — Closed Consumer Router / ISP CPE**: Managed strictly via constrained WebUI toggles (IPv6 firewall toggle, cloud management toggle, preset Wi-Fi encryption dropdowns, guest isolation, UPnP switch). Do **not** prescribe CLI firewall rules or custom `nftables`/`iptables` commands.
- **Class B — Open / Enterprise Firmware** (e.g., OpenWrt, RouterOS, BSD-based gateways): Supports full CLI inspection, granular zone-based SPI rules, commit-confirm rollback timers, and custom VLAN/DNS policies.

---

## 1. Multi-Tier Edge Boundary & IPv6 Pass-Through Hardening

### Baseline Signals
- LAN hosts receive globally routable public IPv6 addresses (e.g., upstream ISP CPE issuing IPv6 Router Advertisements while the downstream router operates in IPv6 Bridge/Pass-Through mode), unused vendor cloud/remote management portals remain enabled, or DMZ/stale port-forwarding rules exist.

### Stop / Do-Not-Touch Criteria
- Stop if IPv6 SPI firewall is enabled (blocking unsolicited inbound while permitting established/related outbound), remote WAN/cloud management is disabled, DMZ/unused port forwards are off, and guest Wi-Fi client/LAN isolation is enabled.
- If an upstream ISP CPE WebUI resists automated login or lacks granular controls, do not force brittle automation—verify manually with the user and enforce defense-in-depth at the downstream router and host firewalls.

### What to Inspect (Read-Only)
1. **IPv6 Topology & Exposure**: Determine whether the router runs Native/PD routing or IPv6 Bridge/Pass-Through, and whether the **IPv6 SPI Firewall** toggle is enabled.
2. **Upstream CPE Boundary**: Check whether the upstream modem/gateway exposes an unused built-in Wi-Fi SSID, weak firewall level, or remote management port.
3. **Management & Port Exposure**: Inspect vendor cloud-management/app-binding toggles, WAN WebUI access, DMZ host, virtual servers/static port forwards, and guest-network LAN isolation.

### Strategy & Trade-offs
- **Close Unsolicited IPv6 Inbound**: Enable the IPv6 SPI firewall on the primary router immediately whenever hosts hold public IPv6 addresses, especially in IPv6 Bridge/Pass-Through topologies where NAT provides zero implicit inbound filtering.
- **Eliminate Unused Cloud Management**: Disable vendor cloud management or remote admin portals if not actively bound and required.
- **Defense-in-Depth**: Pair router boundary hardening with host-level firewall convergence (`windows-common`) so a permissive upstream ISP modem cannot expose local services.

### Verification Criteria
- IPv6 outbound connectivity remains functional while unsolicited inbound IPv6 probes are dropped; cloud/WAN management endpoints are disabled; DMZ and stale static forwards remain closed; guest network cannot reach primary LAN subnets.

### Linked Redlines
- `RL-COM-01`, `RL-RTR-01`, `RL-RTR-04`

---

## 2. Wi-Fi Encryption Transition, Mesh & NAT/UPnP Balance

### Baseline Signals
- Primary SSID still permits deprecated `WPA1` (`WPA-PSK/WPA2-PSK`), guest network lacks LAN isolation, or uncertainty exists around whether UPnP is safely needed vs unused.

### Stop / Do-Not-Touch Criteria
- Do not switch Wi-Fi encryption automatically without checking legacy IoT client compatibility.
- Do not disable UPnP if an active Overlay VPN or P2P service holds legitimate leases and no static port-forward replacement is planned.
- Do not hardcode Mesh channels or aggressive client-kick thresholds when Mesh handoff and RTT jitter are already clean.

### What to Inspect (Read-Only)
1. Connected client inventory (identifying older 2.4 GHz IoT devices that may reject PMF / `WPA3-SAE`).
2. Available firmware encryption modes (noting that many Class A routers only offer `WPA/WPA2` or `WPA2/WPA3` without standalone `WPA2`).
3. Active UPnP port-mapping table (mapping internal host IPs, UDP/TCP ports, and descriptions) and upstream NAT depth—if the router's WAN interface or UPnP IGD external IP reports an RFC1918 or CGNAT (`100.64.0.0/10`) address, confirm Double NAT / ISP CGNAT immediately.

### Strategy & Trade-offs
- **Wi-Fi Encryption Upgrade**: Prefer `WPA2-PSK/WPA3-SAE` to retire deprecated `WPA1`, but confirm legacy IoT tolerance with the user first (or isolate legacy IoT onto a dedicated 2.4 GHz VLAN/guest network).
- **UPnP Retention vs Replacement**:
  - *Keep UPnP* when active leases belong strictly to trusted LAN Overlay VPN/P2P peers and host firewalls are hardened;
  - *Replace UPnP* with explicit static UDP port forwarding only when the peer runs on a static LAN DHCP lease and strict boundary minimalism is desired;
  - *Disable UPnP* only after confirming zero legitimate traversal dependencies.

### Verification Criteria
- All expected household clients (including IoT) reconnect cleanly; Overlay VPN peers maintain direct/healthy connectivity without falling back to degraded relays; LAN gateway RTT and Mesh handoff remain stable.

### Linked Redlines
- `RL-RTR-02`, `RL-RTR-03`, `RL-RTR-05`
