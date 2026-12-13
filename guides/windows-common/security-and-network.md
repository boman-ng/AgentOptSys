---
id: guide-windows-common-security-network
platform: windows-common
maturity: empirical
os_era: "Windows 10 22H2+ / Windows 11 22H2+"
inherits:
  - guides/_common/methodology.md
linked_redlines:
  - RL-COM-01
  - RL-COM-03
  - RL-WIN-04
  - RL-WIN-06
  - RL-WIN-09
last_reviewed: "2026-12"
---

# Windows Common — Security, Firewall & Network Hardening

> [!CAUTION]
> **Synchronized Guardrail Summary** (Full definitions in [`redlines/windows-common.md`](../../redlines/windows-common.md)):
> - `RL-COM-03` (**P0**): Keep privileged (`SYSTEM`) scripts and configs out of user-writable directories.
> - `RL-WIN-04` (**P1**): Scope/delete firewall rules strictly by unique ID/GUID, and explicitly set `EdgeTraversalPolicy=Block` when narrowing `RemoteAddress`.
> - `RL-WIN-06` (**P1**): Restrict AV exclusions to narrow build-cache paths—never generic runtimes or `Downloads`/`%TEMP%`.
> - `RL-WIN-09` (**P2**): Do not waste effort bulk-purging inert orphaned firewall rules or enabling deprecated TLS versions to silence benign log noise.

---

## 1. Host Firewall Inbound Convergence

### Baseline Signals
- Listening sockets on untrusted interfaces (`0.0.0.0` / `::`) paired with inbound allow rules scoped to `Public` or `Any` profile/remote address (commonly SMB 445, RPC/Print Spooler, NetBIOS, LLMNR, developer runtimes, cloud-sync helpers, or legacy game-streaming rules with no program path constraint).

### Stop / Do-Not-Touch Criteria
- Stop if inbound exposure is already restricted to `Private + LocalSubnet` and required LAN/mesh workflows function normally.
- Do not bulk-delete dead rules referencing already-uninstalled executables (`Program` path missing)—the kernel skips them unless a rule has **no** program filter (wildcard port allow), which *should* be removed.
- Do not force SMB signing/encryption globally on personal workstations without verifying every LAN/mesh peer supports it.

### What to Inspect (Read-Only)
1. Active TCP/UDP listeners mapped to owning PIDs and executable paths.
2. Enabled inbound `Allow` firewall rules where `Profile` includes `Public` or `Any`, or `RemoteAddress` is `Any`, especially wildcard rules lacking a binary path.
3. Unnecessary remote management services on personal/Home editions (e.g., `WinRM` listening on `5985`/`47001`).
4. Local `hosts` file overrides (flagging unexpected redirections for human review) and system proxy flags (ignoring stale proxy server strings when `ProxyEnable = 0`).

### Strategy & Trade-offs
- **Backup First**: Export the complete firewall policy (`.wfw`) into an administrator-only directory before any modification.
- **Converge Untrusted Exposure, Preserve Local Utility**: Disable high-risk `Public`/`Any` SMB, RPC, NetBIOS, and LLMNR inbound rules while keeping `Private + LocalSubnet` intact for trusted home LAN sharing.
- **Narrow Developer & Sync Listeners**: Constrain developer runtime and local sync-daemon inbound rules to `Private + LocalSubnet` with `-EdgeTraversalPolicy Block`.
- **Disable Unused Remote Management**: Stop and disable `WinRM` and its inbound rules on personal workstations that do not use PowerShell Remoting.

### Verification Criteria
- Confirm zero unintended `Public`/`Any` allow rules on high-risk ports; confirm `WinRM` listeners drop to zero; verify trusted LAN/mesh SMB sharing still succeeds; after reboot stability is confirmed, clean up temporary exported `.wfw` backup files from user-facing paths while retaining OS restore points.

### Linked Redlines
- `RL-COM-01`, `RL-WIN-04`, `RL-WIN-09`

---

## 2. Saved Wi-Fi Profile & Legacy LAN Protocol Hardening

### Baseline Signals
- Dozens of accumulated historical Wi-Fi profiles including open (unencrypted) hotspots set to auto-connect, legacy WPA1 networks, or active multicast/auto-proxy listeners (`UDP 5355` LLMNR, WPAD auto-detect).

### Stop / Do-Not-Touch Criteria
- **Never classify a Wi-Fi profile by its SSID string alone** (e.g., a home network labeled "GUEST" may use modern WPA3-Personal/GCMP-256). Always inspect actual authentication and cipher XML attributes.
- Do not disable OS networking services (`WinHttpAutoProxySvc`, `FDResPub`, `upnphost`) blindly—disabling protocol features via registry avoids breaking casting, printing, or local discovery.

### What to Inspect (Read-Only)
1. Exported/queried Wi-Fi profile authentication (`open`, `WPA`, `WPA2PSK`, `WPA3SAE`), cipher, and `connectionMode` (`auto` vs `manual`)—watching for leading/trailing whitespace in SSID names.
2. Registry flags for LLMNR (`EnableMulticast`) and WPAD (`WinHttp\DisableWpad`, `WinINET\AutoDetect`), plus live `UDP 5355` listeners.

### Strategy & Trade-offs
- **Prune High-Risk Wi-Fi Profiles**: Delete unencrypted open profiles (especially auto-connect ones); downgrade legacy WPA1 profiles to manual connection if still occasionally needed; preserve encrypted home/guest networks.
- **Registry-Level Protocol Hardening**: Disable LLMNR multicast name resolution and WPAD auto-discovery via registry policies without disabling the underlying Windows services.

### Verification Criteria
- Zero open auto-connect profiles remain; after reboot, `UDP 5355` listener drops to zero; local LAN discovery/casting and trusted Wi-Fi auto-reconnect remain unaffected.

### Linked Redlines
- `RL-COM-04`, `RL-WIN-09`

---

## 3. Antivirus Hygiene & Least-Privilege Task Security

### Baseline Signals
- Stale AV exclusion paths pointing to uninstalled suites, slow developer builds hitting real-time scanning on immutable package caches, or custom maintenance tasks running as `SYSTEM` from user-writable folders.

### Stop / Do-Not-Touch Criteria
- Stop if build I/O is not bottlenecked by real-time scanning; never add exclusions "just in case."

### What to Inspect (Read-Only)
1. Active Defender exclusions (`ExclusionPath`, `ExclusionProcess`, `ExclusionExtension`) for orphaned or overly broad entries.
2. Scheduled tasks running as `SYSTEM` or highest privileges: verify script directory ACLs, configuration file ownership, and module-loading hardening.

### Strategy & Trade-offs
- **Precision Exclusions Only**: Remove obsolete exclusions left by removed software; if developer builds suffer measurable scan overhead, exclude only narrow package/compiler cache directories.
- **Lock Down Privileged Automation**: Store `SYSTEM` scripts under administrator-owned system paths (e.g., `Program Files`) with locked ACLs, persist settings in `HKLM`, and write audit logs to the Windows Event Log.

### Verification Criteria
- Defender real-time protection remains fully active across all user ingress folders; standard user accounts cannot write to any `SYSTEM`-executed script or its config store; scheduled tasks execute cleanly with exit code `0`.

### Linked Redlines
- `RL-COM-03`, `RL-WIN-06`, `RL-WIN-08`
