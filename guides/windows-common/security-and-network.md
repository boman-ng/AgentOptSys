# Windows Base — Security, Firewall & Network Hardening

> **Scope**: Shared security and host-network exposure horizons for all Windows workstations.

## 1. Host Firewall Inbound Exposure & Legacy Listeners
- **Attention Signals**: Broad inbound allow rules scoped to untrusted (`Public` / `Any`) profiles or remote addresses, wildcard port rules lacking binary path constraints, or active remote-management listeners on personal workstations.
- **Stop Boundary**: Stop when inbound exposure is already restricted to trusted private subnets and local sharing/mesh workflows function; ignore inert dead rules bound to uninstalled binary paths unless they expose wildcard ports.
- **Inspection Dimensions**:
  1. Active listeners mapped to owning processes and binaries.
  2. Enabled inbound allow rules spanning untrusted network profiles or wildcard remote addresses, plus edge-traversal attributes on rules slated for narrowing.
  3. Unused remote-management daemons, manual local `hosts` redirections (for human review), and active vs. inert system proxy flags (distinguish enabled proxy routing from inert residual configuration).
- **Trade-offs & Direction**:
  - **Trust-Boundary Scoping**: Back up the firewall policy first, converge high-risk file-sharing/RPC/runtime listeners to private local subnets using unique rule identifiers (resolving conflicting edge-traversal flags), and disable unused personal remote-management services.
  - **Preserve Compatibility**: Avoid forcing global SMB encryption/signing blindly without verifying all LAN/overlay peers support it.
- **Verification Dimensions**: Unintended public/wildcard inbound rules eliminated, unused management listeners gone, and trusted LAN/mesh sharing intact.

## 2. Saved Wireless Profiles & Legacy LAN Discovery Protocols
- **Attention Signals**: Accumulated historical wireless profiles including unencrypted auto-connect hotspots or legacy weak encryption, or active legacy multicast name-resolution / auto-proxy discovery protocols.
- **Stop Boundary**: Never judge wireless security by SSID text alone; stop once saved profiles use verified modern encryption and legacy discovery protocols are cleanly disabled without breaking LAN casting/printing.
- **Inspection Dimensions**:
  1. Underlying authentication, cipher, and auto-connect properties of saved wireless profiles using exact SSID identity matching.
  2. Protocol-level configuration state for legacy LAN broadcast name resolution (LLMNR) and automatic proxy discovery (WPAD).
- **Trade-offs & Direction**:
  - **Crypto-Verified Profile Pruning**: Remove unencrypted open profiles (especially auto-connect), downgrade unavoidable legacy profiles to manual connect, and preserve encrypted home/guest networks.
  - **Protocol Layer Over Service Kill**: Disable LLMNR and WPAD via protocol policy rather than disabling underlying Windows networking services needed for local discovery and casting.
- **Verification Dimensions**: Zero open auto-connect profiles remain; legacy broadcast listeners drop to zero post-reboot; local discovery, casting, and trusted wireless reconnect remain intact.

## 3. Endpoint Protection Hygiene
- **Attention Signals**: Stale antivirus exclusions left by removed software, or severe real-time scanning overhead on immutable local build/package caches.
- **Stop Boundary**: Do not add antivirus exclusions without verified build I/O overhead; never trade host ingress protection for speculative speed gains.
- **Inspection Dimensions**:
  1. Active antivirus path, process, and extension exclusions for orphaned or overly broad entries.
  2. Elevated `SYSTEM` scheduled automation compliance with `_common` least-privilege directory isolation and non-interactive execution validation.
- **Trade-offs & Direction**:
  - **Precision Exclusions Only**: Prune obsolete exclusions and restrict legitimate developer exclusions strictly to narrow, trusted compiler/package cache directories.
- **Verification Dimensions**: Real-time protection active across all ingress paths, build overhead relieved where targeted, and elevated automation adheres to least-privilege isolation.
