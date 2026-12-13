---
id: guide-scenario-multi-plane-networking
platform: _scenarios/multi-plane-networking
maturity: empirical
os_era: "Cross-platform (Hosts with Physical Dual-Stack + Virtual TUN Proxy + Overlay Mesh VPN)"
inherits:
  - guides/_common/methodology.md
linked_redlines:
  - RL-COM-02
  - RL-NET-01
  - RL-NET-02
  - RL-NET-03
  - RL-NET-04
  - RL-NET-05
last_reviewed: "2026-12"
---

# Scenario Guide — Multi-Plane Networking & Overlay VPN Coexistence

> [!CAUTION]
> **Synchronized Guardrail Summary** (Full definitions in [`redlines/_scenarios-networking.md`](../../redlines/_scenarios-networking.md)):
> - `RL-COM-02` (**P0**): Guard unattended remote Overlay VPN nodes against unprotected self-update lockouts.
> - `RL-NET-01` (**P1**): Do not enable independent OS/browser DoH/DoT when a virtual TUN or Split-DNS plane governs resolution.
> - `RL-NET-02` (**P1**): Check L0 service/IPC health before running blocking VPN CLIs or altering routes.
> - `RL-NET-03` (**P1**): Audit and remediate corrupted OS Split-DNS / NRPT rules rather than ignoring DNS client errors.
> - `RL-NET-04` (**P1**): Prefer lossless in-place service re-registration over destructive reinstall when config/state files remain intact.

> **Conditional Load Trigger**: Apply this guide **only** when read-only probes confirm the host runs two or more concurrent network planes (e.g., Physical IPv4/IPv6 + Virtual TUN Proxy + WireGuard/Overlay Mesh VPN).

---

## 1. Mapping Coexistence Boundaries (Physical × TUN Proxy × Overlay VPN)

### Baseline Signals
- Host has multiple active routing interfaces (physical NIC + lowest-metric TUN adapter + overlay virtual interface), unexplained DNS leaks, broken LAN/mesh SMB access when proxy is active, or conflicting IPv6/IPv4 precedence.

### Stop / Do-Not-Touch Criteria
- If all three planes coexist cleanly (local LAN, overlay peers, and proxied traffic resolve and route with low jitter), **do not** force-alter adapter metrics, disable IPv6 globally, or strip virtual-adapter DNS entries that the tunnel daemon recreates on every reconnect.

### What to Inspect (Read-Only)
1. **Routing Precedence**: Interface metrics, default route ownership (IPv4 vs IPv6), and whether overlay CIDR ranges (e.g., CGNAT `100.64.0.0/10` or ULA `fd00::/8`) bypass the TUN proxy cleanly.
2. **DNS Ownership**: Which component listens on port 53 or holds OS Split-DNS / NRPT policies, and whether OS/browser encrypted DNS is inadvertently bypassing it.
3. **Host Firewall Scope on Virtual Interfaces**: Verify whether the overlay interface allows broad inbound access locally and confirm that peer-to-peer isolation is enforced upstream via overlay ACL/Access Policies rather than assumed locally.

### Strategy & Trade-offs
- **Single DNS Authority**: Assign encrypted upstream DNS resolution to the active proxy/DNS core; configure explicit bypass/forward rules for private overlay domains and local LAN zones.
- **Avoid Cosmetic Virtual-NIC Edits**: Ephemeral virtual adapters (Wintun/TUN) reset properties on restart; apply durable policy changes inside the proxy/VPN configuration or host firewall profiles, not transient adapter registries.

### Verification Criteria
- Simultaneous pass on all three planes: (1) local gateway ping & LAN service reachability, (2) overlay peer connectivity & internal DNS resolution, (3) external proxied domain resolution without DNS leak or routing loop.

### Linked Redlines
- `RL-NET-01`

---

## 2. Overlay VPN Layered Diagnostic Flow (`L0 → L3`)

### Baseline Signals
- Overlay VPN tray app shows disconnected/reconnecting, peer traffic stalls, or CLI status commands time out.

### Stop / Do-Not-Touch Criteria
- Do not modify router NAT/UPnP settings or regenerate peer keys until `L0` and `L1` confirm the local daemon is actually running and healthy.

### What to Inspect (Read-Only)
- **L0 — Service & IPC**: Query OS service registration and startup type (`Automatic` / enabled systemd unit), confirm backend daemon process (not just tray UI), and verify IPC pipe/socket existence.
- **L1 — Upgrade, Coexistence & Reboot Race Timeline**: Compare client binary modification timestamps against daemon shutdown logs and OS event logs—correlating not only OS update reboots, but also concurrent TUN/proxy kernel service restarts, third-party security-product service crashes/timeouts (`SCM 7000`/`7009`/`7034`), and host firewall config-read access-denied errors (`Event 2042`) that contend for service locks, virtual NIC drivers, or DNS policy writes.
- **L2 — Control Plane & Traversal**: Verify management/signal reachability, relay/STUN/TURN availability, peer version skew, and NAT depth—note that if the LAN router's UPnP IGD reports an RFC1918 or CGNAT (`100.64.0.0/10`) address as its own external WAN IP, the host is definitively behind Double NAT / ISP CGNAT.
- **L3 — OS Network Stack & DNS Policy**: Inspect virtual interface creation, route table conflicts with coexisting TUN proxies, and OS Split-DNS / NRPT integrity errors in system event logs.

### Strategy & Trade-offs
- **Lossless Recovery First**: If the daemon service vanished after an interrupted auto-update while persisted configuration/identity files remain intact, re-register and start the service in place before considering reinstallation.
- **Unattended Node Continuity**: On hosts where the Overlay VPN is the sole remote-management lifeline, prefer controlled manual/staged client upgrades or add an OS-native watchdog check over uncontrolled background self-updates.
- **Filter Benign Noise**: Separate real failures from harmless artifacts (e.g., cross-platform config placeholders for disabled features, or defensive `refusing to write` warnings blocking overlay-over-overlay ICE loops).

### Verification Criteria
- Service is `Running` with automatic startup; control plane and relays report healthy; target peers reconnect; tray UI reattaches to IPC; zero new Split-DNS / NRPT corruption errors appear in OS event logs.

### Linked Redlines
- `RL-COM-02`, `RL-NET-02`, `RL-NET-03`, `RL-NET-04`, `RL-NET-05`
