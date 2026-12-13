# Redlines — Router & Gateway (`router-and-gateway`)

Paired with `guides/router-and-gateway/boundary-wifi-and-nat.md`.

## P0 — Absolute Veto

### `RL-RTR-01` — Remote WAN or Management Firewall Edits Without Auto-Revert or Local OOB Access
- **Boundary**: Never alter WAN access policies, management bindings, LAN subnet addressing, or default firewall drop rules remotely without a timed auto-revert mechanism or on-site wired console access.
- **Failure Mechanism**: Any misordered rule or wrong interface binding immediately terminates the administrative session with no remote recovery path.
- **Safe Direction**: Execute edge-boundary changes from a local wired LAN session or via explicit commit-confirm rollback timers on programmable firmware.

## P1 — Conditional Trap (Verify Preconditions + HITL)

### `RL-RTR-02` — Disabling Dynamic Port Mapping Before Auditing P2P & Overlay Traversal Dependencies
- **Boundary**: Never disable router UPnP globally without first inspecting active port-mapping leases and verifying whether LAN hosts rely on it for direct P2P or Overlay VPN NAT traversal.
- **Failure Mechanism**: Removing active dynamic mappings forces overlay traffic onto high-latency relay servers, sharply degrading throughput and responsiveness behind multi-layer NAT.
- **Safe Direction**: Audit active leases first; retain UPnP on trusted LANs alongside host firewall hardening, or replace it with static port forwarding for fixed peers before disabling.

### `RL-RTR-03` — Forcing Strict Modern Wi-Fi Encryption Before Auditing Legacy IoT Compatibility
- **Boundary**: Never switch a primary wireless network to strict next-generation encryption modes (or drop legacy transition modes on constrained firmware) before inventorying legacy IoT and smart-home clients.
- **Failure Mechanism**: Older embedded Wi-Fi clients often reject modern authentication or mandatory management-frame protection and disconnect silently until manually re-paired.
- **Safe Direction**: Inventory connected clients first; isolate legacy IoT onto a dedicated segmented SSID where possible, or confirm compatibility before tightening primary SSID encryption.

### `RL-RTR-04` — Modifying Upstream ISP CPE Topology Without Credentials & On-Site Recovery
- **Boundary**: Never switch an upstream ISP gateway/modem between route and bridge modes or alter WAN VLAN/authentication provisioning unless original credentials are recorded and physical reset access is present.
- **Failure Mechanism**: Incorrect VLAN tags or missing credentials cause total WAN loss and break bundled carrier services.
- **Safe Direction**: Keep upstream CPE structural edits supervised on-site; when upstream access is constrained, enforce defense-in-depth at the downstream router and host firewalls.
