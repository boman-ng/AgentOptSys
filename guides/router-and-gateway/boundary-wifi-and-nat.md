# Router & Gateway — Boundary Security, IPv6, Encryption & NAT

> **Scope**: Edge security and access-control horizons for consumer/ISP routers, Mesh gateways, and upstream modems. (Defer radio throughput, Bufferbloat, and Mesh roaming tuning to `_scenarios/network-throughput-and-stability`.)

## 0. Firmware Control-Plane Classification
Inspect control capability before recommending any action:
- **Class A (Closed Consumer / ISP CPE)**: Constrained WebUI toggles only (IPv6 firewall switch, cloud-management toggle, preset encryption dropdowns, guest isolation, UPnP switch). Do not prescribe CLI firewall commands.
- **Class B (Open / Enterprise Firmware)**: Full CLI/zone-firewall access, commit-confirm auto-revert timers, granular VLAN/routing/DNS policies.

## 1. Multi-Tier Edge Boundary & IPv6 Pass-Through Hardening
- **Attention Signals**: LAN hosts hold globally routable public IPv6 addresses (especially behind upstream ISP modems with downstream IPv6 bridge/pass-through), unused vendor cloud/remote management is active, or DMZ/stale static port forwards exist.
- **Stop Boundary**: Stop when IPv6 SPI firewall drops unsolicited inbound traffic, cloud/WAN admin access is off, DMZ and unused static forwards are closed, and guest networks isolate LAN subnets; when upstream CPE admin UI blocks automation, confirm manually with the user and enforce defense-in-depth downstream.
- **Inspection Dimensions**:
  1. IPv6 topology (native/prefix-delegation vs. bridge/pass-through where NAT provides zero implicit filtering) and IPv6 SPI firewall toggle state.
  2. Upstream ISP CPE boundary: unused built-in Wi-Fi radio, firewall tier, and WAN management exposure.
  3. Downstream router exposure: vendor cloud-management/app binding, WAN WebUI, DMZ host, static port forwards, and guest-to-LAN isolation.
- **Trade-offs & Direction**:
  - **Close Unsolicited IPv6 Ingress Immediately**: Enable IPv6 SPI firewall whenever hosts receive public IPv6 addresses.
  - **Minimize Management Surface**: Disable unbound vendor cloud portals and WAN management; combine downstream boundary filtering with host firewall hardening for defense-in-depth against opaque upstream ISP CPEs.
- **Verification Dimensions**: Outbound IPv6 works while unsolicited inbound probes drop, remote/cloud admin endpoints are unreachable, DMZ/stale forwards are closed, and guest clients cannot reach primary LAN subnets.

## 2. Wireless Encryption Transition & NAT/UPnP Access Boundary
- **Attention Signals**: Primary Wi-Fi still permits deprecated legacy encryption (`WPA1`), guest network lacks isolation, or uncertainty exists over whether dynamic port mapping (UPnP) is actively needed vs. unused exposure.
- **Stop Boundary**: Do not force strict modern Wi-Fi encryption before auditing legacy IoT clients; do not disable UPnP if legitimate P2P/Overlay VPN traversal leases depend on it without a static replacement.
- **Inspection Dimensions**:
  1. Connected client inventory to identify legacy IoT devices sensitive to modern authentication or mandatory management-frame protection, alongside actual encryption dropdown options exposed by Class A firmware.
  2. Active UPnP lease table (internal host, port, service purpose) and upstream NAT depth (private/CGNAT WAN addresses confirm Double NAT / ISP CGNAT).
- **Trade-offs & Direction**:
  - **Encryption vs. IoT Compatibility**: Retire deprecated legacy encryption toward transitional modern modes once legacy IoT tolerance is confirmed, or segment legacy IoT onto an isolated SSID/VLAN.
  - **UPnP Trade-off**: Retain UPnP on trusted LANs with hardened hosts when active Overlay VPN/P2P peers depend on it; swap to explicit static port forwarding only for static-DHCP peers when boundary minimalism is preferred; disable UPnP only after confirming zero active traversal dependencies.
- **Verification Dimensions**: All expected clients (including IoT) reconnect cleanly; Overlay VPN/P2P peers retain direct traversal without relay degradation; no unauthorized port-mapping leases exist.
