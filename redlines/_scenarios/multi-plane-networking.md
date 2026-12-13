# Redlines — Multi-Plane Networking (`_scenarios/multi-plane-networking`)

Paired with `guides/_scenarios/multi-plane-networking.md`.

## P1 — Conditional Trap (Verify Preconditions + HITL)

### `RL-NET-01` — Bypassing an Active Virtual Tunnel / Split-DNS Plane with Independent OS/App Encrypted DNS
- **Boundary**: When a virtual tunnel adapter or Split-DNS policy governs routing and domain resolution, never enable independent OS-level or browser-level encrypted DNS on the physical interface.
- **Failure Mechanism**: Out-of-band encrypted DNS bypasses tunnel interception, breaking domain-based routing, invalidating synthetic IP mappings, leaking overlay domains, or causing resolution loops.
- **Safe Direction**: Terminate encrypted upstream DNS inside the active proxy/VPN DNS core while keeping host and browser resolution routed through that single authority.

### `RL-NET-02` — Probing Overlay VPNs via Blocking CLIs or Route Edits Before L0 Daemon Verification
- **Boundary**: Never begin VPN troubleshooting by rewriting routes, relaxing firewalls, trusting a tray icon, or running blocking client CLIs before verifying background service and IPC liveness.
- **Failure Mechanism**: Tray frontends stay alive without backend daemons, and client CLIs hang retrying absent IPC endpoints, producing false upstream-outage diagnoses.
- **Safe Direction**: Follow strict bottom-up inspection: verify OS service registration and IPC endpoint first (`L0`), then upgrade/race timelines (`L1`), before probing remote endpoints (`L2`).

### `RL-NET-03` — Ignoring OS Split-DNS / Resolution Policy Table Corruption
- **Boundary**: Never ignore OS name-resolution policy table corruption errors after VPN crashes or upgrades simply because basic IP connectivity works.
- **Failure Mechanism**: Malformed or orphaned Split-DNS policies silently stall internal or system-wide name resolution once custom resolvers are engaged.
- **Safe Direction**: Audit and purge orphaned or corrupted OS Split-DNS rules before relying on VPN-managed DNS.

### `RL-NET-04` — Wiping VPN Client Identity/State When Only Service Registration Was Lost
- **Boundary**: Never uninstall or purge intact VPN configuration and identity directories to recover from a missing OS service registration.
- **Failure Mechanism**: Purging persisted state destroys cryptographic peer identity, overlay addresses, and upstream ACL group memberships.
- **Safe Direction**: Verify persisted state integrity first, then restore the daemon losslessly via in-place service re-registration.

## P2 — Pseudo-Optimization / Anti-Pattern

### `RL-NET-05` — Treating Inactive Cross-Platform Defaults or Defensive Anti-Loop Warnings as Fatal Faults
- **Boundary**: Never edit cross-platform config placeholders for disabled features or chase defensive anti-loop warnings blocking overlay-over-overlay underlay traffic without checking active feature flags and peer connectivity.
- **Failure Mechanism**: Unnecessary edits corrupt valid configs or break upgrades while wasting diagnostic effort on benign safety guards.
- **Safe Direction**: Verify active feature flags and live peer/relay sessions first; treat peer candidate leakage as low-priority version hygiene.
