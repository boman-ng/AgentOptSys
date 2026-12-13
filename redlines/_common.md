# Redlines — Universal (`_common`)

Paired with `guides/_common/methodology.md`.

## P0 — Absolute Veto

### `RL-COM-01` — High-Impact Mutations Without Encryption Recovery Keys & Rollback Capacity
- **Boundary**: Never modify firmware, bootloaders, core drivers, or primary network boundaries without verified disk-encryption recovery keys and confirmed rollback headroom.
- **Failure Mechanism**: A failed driver, boot-chain or firmware-measurement change, or evicted snapshot turns a routine change into unbootable data loss.
- **Safe Direction**: Verify encryption recovery material, expand snapshot/restore quota if constrained, and stage offline backups before writing state.

### `RL-COM-02` — Unprotected Self-Updates on Unattended In-Band Remote Access Planes
- **Boundary**: Never leave the sole in-band remote access daemon (SSH, Overlay VPN, remote agent) on unchecked self-update without a service watchdog or out-of-band recovery path.
- **Failure Mechanism**: Non-atomic upgrade sequences interrupted by reboots or file locks can leave binaries replaced with the OS service unregistered, causing total remote lockout.
- **Safe Direction**: Stage control-plane upgrades during supervised windows or pair them with independent out-of-band access / service-presence recovery.

### `RL-COM-03` — Privileged Persistence Artifacts in Standard-User-Writable Locations
- **Boundary**: Never place elevated automation scripts or their mutable configuration in directories writable by unprivileged users.
- **Failure Mechanism**: Unprivileged users or compromised user-space processes can tamper with scripts, configs, or symlinks to achieve local privilege escalation.
- **Safe Direction**: Lock elevated scripts and configuration inside privileged system directories/stores with restricted ACLs and route telemetry to native OS event logs.

## P1 — Conditional Trap (Verify Preconditions + HITL)

### `RL-COM-04` — Treating UI Liveness or API Success Codes as Proof of Effective Execution
- **Boundary**: Never assume a service is healthy or a hardware/system change took effect solely because a frontend UI runs or a control API returns success.
- **Failure Mechanism**: Client UIs outlive dead daemons, and driver/OS APIs often persist settings while silently ignoring them due to disabled master toggles or policy overlays.
- **Safe Direction**: Verify at the effective execution layer (daemon IPC health, active hardware/policy pipeline readback, live telemetry, and human confirmation for perceptual changes).

### `RL-COM-05` — Stacking Unrelated High-Risk Mutations in One Cycle
- **Boundary**: Never bundle unrelated driver, power, security, or network-stack mutations into a single unverified batch.
- **Failure Mechanism**: Compounding changes destroys causal attribution when regressions surface across reboots or power transitions.
- **Safe Direction**: Isolate mutations by single variable or driver class and verify stability before advancing.

## P2 — Pseudo-Optimization / Anti-Pattern

### `RL-COM-06` — Compulsive Hygiene Tweaks Against Healthy Subsystems
- **Boundary**: Never alter healthy OS services, inert metadata, or default kernel parameters without a measurable baseline symptom or security exposure.
- **Failure Mechanism**: Zero-ROI cosmetic tweaks introduce delayed compatibility regressions while wasting rollback budget.
- **Safe Direction**: Enforce explicit stop criteria; focus strictly on high-leverage anomalies backed by baseline telemetry.
