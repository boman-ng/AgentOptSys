---
id: redlines-scenarios-networking
platform: _scenarios/multi-plane-networking
maturity: empirical
os_era: "Cross-platform (Windows / Linux hosts with virtual TUN & Overlay VPNs)"
linked_guides:
  - guides/_scenarios/multi-plane-networking.md
last_reviewed: "2026-12"
---

# High-Risk Redlines — Multi-Plane Networking & Overlay VPN (`_scenarios`)

Load this file whenever a host runs a virtual TUN proxy, Split-DNS policy, or Overlay Mesh VPN alongside physical networking.

---

## P1 — Conditional Traps (Verify Preconditions + HITL Required)

### `RL-NET-01` — Never Bypass an Active Virtual TUN / Split-DNS Plane with Independent OS/App DoH
- **Rule**: When a virtual network adapter (TUN) or Split-DNS policy governs traffic routing and domain-to-IP mapping (such as synthetic/Fake-IP ranges), never enable OS-native or browser-native DNS-over-HTTPS (DoH) / DNS-over-TLS (DoT) on the physical interface.
- **Failure Mechanism**: Independent DoH/DoT encapsulates queries over TCP 443/853 directly to external resolvers, bypassing port-53 interception on the virtual plane. This breaks domain-based routing rules, invalidates synthetic IP mappings, leaks internal overlay domains, or triggers resolution loops.
- **Common Misconception / Trigger**: Following generic privacy hardening guides that recommend turning on OS-level DoH on every Wi-Fi/Ethernet adapter without checking for an active proxy/VPN DNS plane.
- **Safe Alternative**: Terminate encrypted DNS (DoH/DoT/DoQ) **inside** the proxy/VPN core itself while keeping OS and browser DNS pointing cleanly through the active virtual DNS plane.

### `RL-NET-02` — Never Run High-Level VPN CLIs or Rewrite Routes Before Checking L0 Daemon & IPC Health
- **Rule**: When an Overlay VPN appears disconnected, never begin by editing routing tables, disabling firewalls, or trusting a live system-tray icon—and do not blindly invoke blocking status CLIs before verifying that the underlying system service exists and is running.
- **Failure Mechanism**: Tray UIs frequently stay alive without a backend daemon, and gRPC/CLI tools often hang retrying a missing named pipe or Unix socket before timing out—leading Agents down false network/NAT rabbit holes.
- **Common Misconception / Trigger**: Seeing `<vpn>-ui` in the process list and assuming the daemon is healthy, or misinterpreting a CLI timeout (`context deadline exceeded`) as an upstream server outage.
- **Safe Alternative**: Check OS service registration, service state, and IPC pipe/socket presence first (`L0`), then inspect update/reboot timelines (`L1`) before probing remote endpoints (`L2`).

### `RL-NET-03` — Never Ignore OS Split-DNS / Policy Table Corruption Events
- **Rule**: Never dismiss DNS client policy-table corruption errors (e.g., Windows DNS Client NRPT corruption events) simply because basic IP connectivity still works.
- **Failure Mechanism**: Corrupted Split-DNS rules left behind by an abrupt VPN crash or interrupted upgrade can silently break internal name resolution or stall system-wide DNS lookups the moment Split-DNS or custom nameservers are activated.
- **Common Misconception / Trigger**: Observing working IPv4 ping or active relay connections and skipping event-log DNS inspection.
- **Safe Alternative**: Inspect OS Split-DNS / NRPT tables and DNS client error logs during network audits; cleanly remove orphaned or malformed rules before enabling VPN-managed DNS.

### `RL-NET-04` — Never Wipe/Reinstall a VPN Client When Only the OS Service Registration Was Lost
- **Rule**: When an Overlay VPN upgrade leaves binaries and persisted state/identity files intact but loses its OS service registration, never rush to uninstall/purge the client directory and re-enroll the peer.
- **Failure Mechanism**: Wiping persisted state destroys peer cryptographic identity, assigned overlay IPs, ACL group memberships, and SSH/mesh trust relationships, creating unnecessary administrative churn.
- **Common Misconception / Trigger**: Treating "service does not exist" as a corrupted installation requiring a clean wipe.
- **Safe Alternative**: Verify persisted state files are intact, then perform an in-place service re-registration (`service install` + `service start`) to restore the original peer identity losslessly.

---

## P2 — Pseudo-Optimizations / Anti-Patterns

### `RL-NET-05` — Never Edit Cross-Platform Config Defaults or Defensive Anti-Loop Warnings Without Checking Feature Flags
- **Rule**: Never modify default configuration placeholders (such as an inactive Unix socket path present in a Windows JSON config) or panic over defensive anti-loop warnings (such as an overlay engine refusing to send underlay UDP packets to an overlay virtual IP) before checking whether the corresponding feature flag is enabled or whether peers connect cleanly.
- **Failure Mechanism**: Unnecessary edits to valid cross-platform configs can introduce syntax errors or break future upgrades; chasing benign defensive warnings wastes diagnostic cycles.
- **Common Misconception / Trigger**: Spotting a `/var/run/...` path on Windows or repeated `WARN ... refusing to write` lines during ICE candidate negotiation and assuming fatal misconfiguration.
- **Safe Alternative**: Cross-check CLI/daemon `--help` feature flags and actual peer/relay session states first; address peer-side ICE candidate leakage only as low-priority version/interface hygiene.
