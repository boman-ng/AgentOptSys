# Universal Optimization Horizons (`_common`)

> **Scope**: Cross-platform cognitive models shared by all OS bases, form factors, and scenarios.

## 1. High-ROI Filtering & Stop Boundaries
- **Attention Signals**: Measurable degradation or exposure—elevated boot latency, memory pressure/compression, untrusted inbound listeners, duplicate security kernel hooks, unexplained compute/network throttling, or multi-gigabyte stale caches.
- **Stop Boundary**: Halt immediately when a subsystem operates within normal overhead and exposes no untrusted attack surface; never chase inert metadata, benign hardware/log chatter, or enterprise compliance rules with negative personal-host ROI.
- **Trade-offs & Direction**:
  - **Trust-Boundary Convergence vs. Daily Utility**: Lock down untrusted network profiles and public ingress strictly while preserving trusted local sharing, discovery, and standby usability.
  - **Native First & Zero-Dependency**: Favor OS-native declarative controls, built-in schedulers, and zero-external-dependency scripting over adding resident third-party daemons or assuming unverified external runtimes.
- **Verification Dimensions**: Every mutation must map to an objective before/after metric (latency, jitter, memory commit/compression, storage reclaimed, closed exposure, or hardware state readback).

## 2. Layered Diagnostic Mindset (`L0 → L3`)
- **Attention Signals**: Service outages, silent configuration no-ops, or cross-component instability where high-level symptoms obscure root cause.
- **Stop Boundary**: Do not mutate upper-layer routing, policies, or reinstall software until lower layers confirm liveness and integrity.
- **Inspection Dimensions**:
  1. **L0 — Daemon & IPC Liveness**: Confirm background service registration, active runtime process, and IPC endpoint availability before trusting frontend tray UIs or blocking CLIs.
  2. **L1 — Lifecycle & Concurrency Timeline**: Correlate binary/package timestamps against OS update reboots, concurrent service restarts, and security-product locks.
  3. **L2 — Effective Control Plane & Hardware Pipeline**: Distinguish persisted configuration from active master switches, policy overlays, and live hardware execution state.
  4. **L3 — Coexistence & Integration Plane**: Audit interaction with neighboring virtual adapters, policy tables, kernel filters, and multi-device bindings.
- **Verification Dimensions**: Effective runtime readback matches intent across all four layers, plus human confirmation wherever subjective experience is altered.

## 3. Least-Privilege Native Persistence
- **Attention Signals**: Hardware or OS settings that genuinely reset across cold boots, power cycles, or resume transitions and cannot be held natively by firmware.
- **Stop Boundary**: Do not deploy background loops or scheduled automation if firmware or declarative OS settings already persist cleanly.
- **Trade-offs & Direction**:
  - **Privilege & Storage Isolation**: Keep elevated automation scripts and configuration strictly inside privileged, non-user-writable system locations; validate inputs against strict allow-lists.
  - **Event-Driven Idempotency**: Trigger only on low-frequency lifecycle events (boot, resume) rather than polling or high-frequency standby transitions; use concurrency locking and read-before-write skips to prevent hardware NVRAM wear.
  - **Native Auditability & Runtime Testing**: Route status logs to native OS event journals and test end-to-end under the exact target privileged execution context.
- **Verification Dimensions**: Confirmed execution under target privilege, idempotent no-op on repeat trigger, automatic recovery after simulated drift/power-cycle, and verified write denial for non-privileged users.
