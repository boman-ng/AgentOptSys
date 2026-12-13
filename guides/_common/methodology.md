---
id: guide-common-methodology
platform: _common
maturity: empirical
os_era: "Cross-platform"
inherits: []
linked_redlines:
  - RL-COM-01
  - RL-COM-02
  - RL-COM-03
  - RL-COM-04
  - RL-COM-05
  - RL-COM-06
last_reviewed: "2026-12"
---

# Universal System Optimization Methodology (`_common`)

> [!CAUTION]
> **Synchronized Guardrail Summary** (Full definitions in [`redlines/_common.md`](../../redlines/_common.md)):
> - `RL-COM-01` (**P0**): Verify disk encryption recovery keys and rollback/snapshot quota before any high-impact change.
> - `RL-COM-02` (**P0**): Never leave unattended in-band remote access daemons on unchecked self-update without watchdog/OOB recovery.
> - `RL-COM-03` (**P0**): Never place `SYSTEM`/`root` scheduled scripts in standard-user-writable paths.
> - `RL-COM-04` (**P1**): Never trust UI liveness or API `rc=0` alone; verify effective runtime state.
> - `RL-COM-05` (**P1**): Isolate high-risk mutations by single variable; verify across reboot where applicable.

---

## 1. The Six-Step Closed-Loop Optimization Workflow

Every audit or tuning engagement should follow six disciplined stages rather than jumping straight to edits:

1. **Read-Only Baseline Capture**: Inventory hardware/OS topology, resource telemetry (boot duration, commit charge, active threads, storage headroom, network latency/exposure), and active overlays without modifying state.
2. **Cross-Layer Anomaly Verification**: Never diagnose from a single log line or status flag. Cross-check effective runtime state against persisted configuration and recent OS event logs (e.g., power overlays vs base schemes, active kernel filters vs installed software list).
3. **Adversarial Self-Review & Over-Optimization Pruning**: Challenge every proposed tweak: *"Is this an enterprise compliance rule with negative personal-desktop ROI? Does it conflict with another coexistence layer? What happens after reboot?"* Drop anything that fails the ROI or Stop Criteria check.
4. **Rollback & Precondition Gate**: Confirm encryption recovery keys, snapshot/shadow-copy space, offline backups, and local/OOB recovery before writing a single byte.
5. **Single-Variable Execution**: Execute approved changes in small, logically isolated batches with explicit rollback commands ready.
6. **Two-Stage Quantitative Verification & Temp Artifact Cleanup**: Verify immediately after execution **and** after a full reboot or power-cycle when touching drivers, network protocols, services, or power policies. Once stability is confirmed, delete temporary exported config/firewall backups left on Desktop or root directories (keeping internal OS restore points and driver stores intact) so temporary backups do not linger as sensitive exposure surfaces.

---

## 2. High-ROI Filtering & Stop Criteria

### Baseline Signals
- Measurable pain or risk: elevated boot latency, memory pressure/compression, unmitigated public-network inbound listeners, duplicate security kernel filters, unexplained CPU/network throttling, or excessive stale cache consumption.

### Stop / Do-Not-Touch Criteria
- **Stop immediately** if a subsystem is healthy, within normal resource overhead, and exposes no untrusted attack surface—even if an online tuning checklist recommends disabling it.
- Do not spend effort cleaning inert metadata (such as firewall entries pointing to already-uninstalled binaries that the kernel skips) unless they create an explicit security wildcard.
- Distinguish harmless platform noise (benign event-log chatter from healthy peripherals or defensive anti-loop log warnings) from actionable failures before intervening.

### Strategy & Trade-offs
- **Personal Workstation vs. Server Compliance**: Personal hosts require usability (casting, local LAN sharing, standby wake, low-friction updates) alongside security. Converge untrusted profiles (`Public` / WAN) strictly while preserving trusted local workflows.
- **Native First, Zero-Resident & Zero-Dependency Preference**: When replacing bloated vendor suites, running diagnostics, or generating standard binary artifacts (such as ICC profiles), prefer OS-native primitives (scheduled event triggers, native color calibration loaders, native firewall/security stacks, zero-dependency OS-native scripting) over adding third-party background daemons or assuming external runtimes work without verification (e.g., OS app-execution alias stubs that exit `1` silently).

### Verification Criteria
- Every applied optimization must map to at least one objective metric (delta in free storage, boot seconds, committed memory, thread count, packet RTT/jitter, closed listening port, or hardware state readback).

### Linked Redlines
- `RL-COM-01`, `RL-COM-04`, `RL-COM-05`, `RL-COM-06`

---

## 3. Universal Layered Diagnostic Mindset (`L0 → L3`)

When troubleshooting a broken service, network path, or hardware feature, inspect strictly from bottom to top instead of guessing at high-level symptoms:

1. **L0 — Daemon, Service & IPC Layer**: Confirm the underlying system service exists, is running, and its IPC endpoint (named pipe, Unix socket, control port) is listening **before** trusting frontend tray apps or running high-level CLIs that may block on retries.
2. **L1 — Lifecycle, Update & Race Timeline**: Correlate binary timestamps, package/uninstall metadata, and OS event logs (unexpected reboots, OS update restarts, security-tool locks) to catch half-completed upgrades or orphaned drivers.
3. **L2 — Control Plane & Hardware Pipeline**: Check whether master enable switches, effective policy overlays, or upstream control planes are actually active—not merely whether a setting was stored on disk.
4. **L3 — Coexistence & Integration Layer**: Inspect interactions with neighboring planes (virtual NICs, DNS policy tables, kernel filters, power overlays, multi-monitor bindings).

### Linked Redlines
- `RL-COM-02`, `RL-COM-04`

---

## 4. Least-Privilege Persistence Pattern (When Automation Is Justified)

### Baseline Signals
- A hardware or OS setting resets across boot, sleep/wake, or power-loss and genuinely requires lightweight native restoration (e.g., firmware battery charge thresholds or hardware calibration reloads).

### Stop / Do-Not-Touch Criteria
- Do not create background polling loops or scheduled tasks if an OS-native declarative setting already persists cleanly across reboots and sleep cycles.

### Strategy & Trade-offs
- **Storage & ACLs**: Place scripts in root/admin-owned system directories with locked permissions; keep mutable configuration in privileged OS stores (`HKLM` / root-owned `/etc`), never user-writable data folders.
- **Idempotency & Wear Protection**: Read current hardware/NVRAM state first; skip writes when the target state is already active to avoid unnecessary EC/NVRAM write wear.
- **Event-Driven Over Polling**: Trigger only on boot (with short delay) and explicit OS wake/resume events rather than high-frequency timers or noisy modern-standby transition events.
- **Auditability**: Write structured entries to the native OS event log rather than unrotated plaintext files in user-writable directories.

### Verification Criteria
- Confirm execution under the least required privilege, verify idempotent no-op skip on second run, confirm automatic recovery after simulated drift/reboot, and verify non-admin users cannot modify the script or its config.

### Linked Redlines
- `RL-COM-03`, `RL-COM-04`
