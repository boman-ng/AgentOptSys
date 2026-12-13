# Scenario — Multi-Plane Networking & Overlay VPN Coexistence

> **Trigger**: Load only when read-only probes confirm two or more concurrent network planes (e.g., physical dual-stack + virtual TUN proxy + Overlay Mesh VPN / Split-DNS).

## 1. Multi-Plane Routing & DNS Authority Boundaries
- **Attention Signals**: Conflicting default-route metrics across physical and virtual interfaces, DNS leaks, broken local LAN or overlay peer access when a proxy is active, or IPv4/IPv6 precedence conflicts.
- **Stop Boundary**: Stop when physical LAN, overlay peers, and proxied traffic all resolve and route cleanly with low jitter; avoid mutating ephemeral virtual adapter properties that tunnel daemons reset on reconnect.
- **Inspection Dimensions**:
  1. **Routing Precedence**: Interface metric ordering, default route ownership across IPv4/IPv6, and clean bypass of private LAN and overlay address ranges around virtual proxy tunnels.
  2. **Single DNS Authority**: Identify which plane governs domain resolution and Split-DNS policy; verify neither the OS nor browsers bypass it via independent encrypted DNS.
  3. **Access Control Ownership**: Determine whether overlay interface inbound traffic is governed locally by host firewall rules or upstream via overlay network ACL policies.
- **Trade-offs & Direction**:
  - **Centralized Encrypted DNS**: Terminate encrypted upstream DNS inside the active proxy/DNS core while routing private overlay and LAN zones explicitly.
  - **Durable Policy Placement**: Configure coexistence rules inside persistent proxy/VPN configs or host firewall profiles rather than transient virtual-NIC registries.
- **Verification Dimensions**: Simultaneous end-to-end validation across all three planes (local LAN reachability, overlay peer & private-domain resolution, external proxied resolution) with zero leaks or loops.

## 2. Overlay VPN Resilience & Bottom-Up Recovery
- **Attention Signals**: Overlay frontend appears disconnected, peer sessions drop to degraded relays, CLI status checks hang, or connectivity breaks following OS or client updates.
- **Stop Boundary**: Do not alter router NAT settings, host firewalls, or wipe client identity directories before confirming L0 daemon registration and L1 upgrade timelines.
- **Inspection Dimensions**:
  1. **L0 — Service & IPC**: Background service existence, automatic startup state, active daemon process (distinct from tray UI), and IPC endpoint readiness.
  2. **L1 — Upgrade & Coexistence Races**: Correlate client binary update times with OS update reboots, concurrent proxy-kernel restarts, security-service crashes/timeouts, and host firewall config-read errors.
  3. **L2 — Control Plane & NAT Depth**: Control/relay server reachability, peer version parity, and NAT depth (e.g., upstream WAN/UPnP reporting private/CGNAT space reveals Double NAT).
  4. **L3 — OS Policy Table Integrity**: Virtual interface health, routing coexistence, and OS Split-DNS / name-resolution policy table corruption errors.
- **Trade-offs & Direction**:
  - **Lossless Recovery Over Reinstall**: If persisted configuration and cryptographic peer identity remain intact after a broken upgrade, re-register and restart the system service in place rather than reinstalling.
  - **Unattended Continuity**: On remote hosts relying on an Overlay VPN as the primary lifeline, avoid uncontrolled background self-updates unless paired with a watchdog or out-of-band path.
  - **Signal vs. Benign Noise**: Filter harmless cross-platform config placeholders and defensive anti-loop warnings before chasing phantom misconfigurations.
- **Verification Dimensions**: Daemon running with automatic startup, control plane and relays healthy, peers reconnected, frontend reattached to IPC, and clean OS DNS policy telemetry.
