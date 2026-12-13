# Redlines — Windows Laptop (`windows-laptop`)

Paired with `guides/windows-laptop/laptop-hardware-and-power.md`.

## P1 — Conditional Trap (Verify Preconditions + HITL)

### `RL-WLAP-01` — Reducing or Disabling Full Hibernation on Modern Standby Portables
- **Boundary**: Never shrink hibernation storage to fast-startup-only mode or disable hibernation on Modern Standby (S0ix) laptops to recover disk space.
- **Failure Mechanism**: Modern Standby depends on full hibernation for emergency low-battery transition; breaking it risks abrupt power loss, unsaved data loss, and battery deep-discharge wear.
- **Safe Direction**: Reclaim storage from stateless caches first and leave full hibernation intact on battery-powered S0ix systems.

### `RL-WLAP-02` — Crossing Wireless Driver Models or Overriding OEM Display Drivers Without Dependency Audit
- **Boundary**: Never switch a laptop wireless adapter across driver architectures or replace an OEM-tuned integrated display driver with a generic package without verifying OEM calibration files, companion virtual buses, and standby compatibility.
- **Failure Mechanism**: Driver-model switches can break companion multi-screen buses or introduce S0ix resume crashes on older firmware; generic iGPU packages can break panel brightness curves or hybrid-GPU switching.
- **Safe Direction**: Decouple safe platform chipset updates from OEM display drivers; keep wireless upgrades within verified compatible driver models alongside staged offline rollback bundles.

### `RL-WLAP-03` — Triggering Privileged EC/Firmware Restoration on High-Frequency Standby Transitions
- **Boundary**: Never bind privileged firmware or embedded-controller write tasks to high-frequency Modern Standby state-change events.
- **Failure Mechanism**: Modern Standby cycles frequently during screen-off maintenance; repeated writes cause unnecessary wakeups and accelerate EC/NVRAM write wear.
- **Safe Direction**: Trigger only on delayed boot and explicit system resume events, guarded by concurrency locking and idempotent read-before-write checks.

### `RL-WLAP-04` — Stacking Concurrent Color Transforms or Patching Undocumented OS Binary Blobs Without Backup
- **Boundary**: Never enable multiple overlapping color-temperature / blue-light controllers simultaneously, and never mutate undocumented serialized OS display-state blobs without backing up raw state and respecting state versioning.
- **Failure Mechanism**: Stacked transforms crush highlight headroom, fight over the hardware LUT on wake, and create severe tint artifacts; corrupting serialized state breaks OS display settings reconciliation.
- **Safe Direction**: Enforce a single color-control authority (resetting all unused layers to neutral) and prefer documented OS color-management interfaces over raw binary patching.

## P2 — Pseudo-Optimization / Anti-Pattern

### `RL-WLAP-05` — Applying Unmeasured Foreign Display Color Profiles
- **Boundary**: Never apply generic display calibration profiles downloaded from third parties to achieve color accuracy without hardware colorimeter measurement.
- **Failure Mechanism**: Unit-to-unit panel manufacturing variance causes foreign profiles to shift white point and gamma further away from neutral.
- **Safe Direction**: Use native calibration curves solely for explicit user-confirmed comfort tuning, or require hardware colorimeter profiling for color-critical accuracy.
