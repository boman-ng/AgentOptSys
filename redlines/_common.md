---
id: redlines-common
platform: _common
maturity: empirical
os_era: "Cross-platform"
linked_guides:
  - guides/_common/methodology.md
last_reviewed: "2026-12"
---

# Universal High-Risk Redlines (`_common`)

These guardrails apply to **every** platform and scenario in AgentOptSys.

---

## P0 — Never Cross (Fatal / Lockout / Privilege Escalation)

### `RL-COM-01` — No High-Impact Mutation Without Encryption Recovery Keys & Rollback Capacity
- **Rule**: Never modify firmware, boot configuration, core storage/network/display drivers, or primary network boundaries until full-disk encryption recovery keys (e.g., BitLocker Recovery Key, LUKS header backup) are confirmed available and rollback storage (restore points, snapshots, offline exports) has verified free capacity.
- **Failure Mechanism**: A driver crash, TPM PCR change from firmware/boot edits, or snapshot eviction due to full shadow-copy quota turns a routine tweak into unbootable data loss.
- **Common Misconception / Trigger**: Creating a new restore point without checking shadow-storage quota, which silently evicts the only working pre-driver restore point.
- **Safe Alternative**: Audit encryption recovery state and snapshot/shadow-copy quota first; expand quota or export offline backups before touching state.

### `RL-COM-02` — No Unprotected Self-Updates on Unattended In-Band Remote Control Planes
- **Rule**: Never rely on unchecked automatic self-updates for the primary in-band remote access daemon (SSH daemon, Overlay VPN service, remote management agent) on an unattended node without either a watchdog/health-recovery task or an independent out-of-band (OOB) access path.
- **Failure Mechanism**: Self-updates follow a non-atomic sequence (`stop service → remove service → replace binary → register service → start`). A concurrent OS reboot, file lock, or security-product race can leave the binary updated with the service permanently unregistered, causing total remote lockout.
- **Common Misconception / Trigger**: Assuming "auto-update is always safer" on headless or remotely administered hosts.
- **Safe Alternative**: Pin or stage control-plane updates during supervised maintenance windows, or maintain a secondary OOB path / service-presence watchdog.

### `RL-COM-03` — No Privileged Persistence Scripts in User-Writable Directories
- **Rule**: Never store scripts, executables, or configuration files executed by `SYSTEM` or `root` (via scheduled tasks, systemd units, or services) inside directories writable by non-privileged users (such as shared application data or temporary folders).
- **Failure Mechanism**: Standard users or compromised user-space processes can overwrite the script or plant symlinks/junctions to achieve instant local privilege escalation (LPE).
- **Common Misconception / Trigger**: Placing a helper script or JSON config in a convenient shared data directory (e.g., `ProgramData` or `/tmp`) because it is easy to edit.
- **Safe Alternative**: Place privileged scripts in administrator/root-owned directories with locked ACLs, store configuration in privileged system stores (e.g., `HKLM` or root-owned `/etc` with `0600`/`0644`), and log to native OS event journals.

---

## P1 — Conditional Traps (Verify Preconditions + HITL Required)

### `RL-COM-04` — Never Trust UI Liveness or API Return Code `0` Alone
- **Rule**: Never declare an optimization successful or a service healthy solely because a tray UI process is running, a configuration file was written, or a system API returned exit code `0`.
- **Failure Mechanism**: Client UIs often stay alive while their backend daemon is dead; hardware/driver APIs frequently return `0` and persist registry values while silently ignoring them because a master feature toggle or runtime policy overlay overrides them.
- **Common Misconception / Trigger**: Treating a zero exit code or persisted config key as end-to-end verification without reading back effective runtime state.
- **Safe Alternative**: Verify at the **effective execution layer** (daemon IPC health, active hardware/driver pipeline flags, live latency/frequency telemetry, and human visual/sensory confirmation where subjective UX is involved).

### `RL-COM-05` — Never Stack Unrelated High-Risk Changes in One Unverified Batch
- **Rule**: Never combine unrelated system mutations (e.g., simultaneous Wi-Fi driver upgrade + Bluetooth driver upgrade + firewall rewrite + power policy edit) before verifying the prior change across a reboot or reconnect.
- **Failure Mechanism**: When instability, sleep crashes, or connectivity drops occur, multi-variable changes make root-cause isolation impossible and force destructive full rollbacks.
- **Common Misconception / Trigger**: Trying to "finish all optimizations in one shot" to save time.
- **Safe Alternative**: Apply changes in isolated, single-variable batches; validate stability and observe across at least one full reboot when modifying drivers, power states, or network stacks.

---

## P2 — Pseudo-Optimizations / Anti-Patterns

### `RL-COM-06` — No Compulsive "Hygiene" Tweaks Without a Baseline Symptom
- **Rule**: Never alter healthy OS services, dormant metadata entries, or default kernel tunables purely for aesthetic cleanliness or internet "debloat checklists" when baseline telemetry shows negligible resource cost and zero security exposure.
- **Failure Mechanism**: High-effort, zero-ROI changes accumulate hidden breakage (broken search, broken printing/casting, subtle compatibility bugs) that surfaces weeks later when rollback context is lost.
- **Common Misconception / Trigger**: Applying enterprise SOC compliance checklists verbatim to a personal workstation, or treating every non-zero event-log warning as a defect requiring invasive registry edits.
- **Safe Alternative**: Check every candidate action against explicit **Stop / Do-Not-Touch Criteria**; prioritize the top ~20% of changes that deliver measurable security, latency, memory, or stability improvements.
