# Windows Base — Drivers, Storage, Runtime & Debloat Continuity

> **Scope**: Shared OS reliability, storage ROI, driver rollback, and runtime hygiene horizons for all Windows workstations.

## 1. Driver Governance & Zero-Downtime Upgrade Discipline
- **Attention Signals**: Aging core wireless or platform chipset drivers paired with measurable latency jitter, power-engine deficiencies, or wake instability.
- **Stop Boundary**: Do not update healthy, stable drivers solely for newer version numbers; change only one driver class per reboot cycle.
- **Inspection Dimensions**:
  1. Active driver age, INF binding, hardware/subsystem IDs, and OEM-specific companion/calibration dependencies (consult platform delta for portable-specific driver boundaries).
  2. System Protection status, shadow-copy quota utilization, and existing restore point inventory.
- **Trade-offs & Direction**:
  - **Rollback Before Mutation**: Expand shadow-copy quota if constrained so new safety points do not evict prior recovery points; export the active working driver offline and prepare a local rollback path before installing official WHQL updates.
  - **Decoupled Platform Updates & Reboot Semantics**: Update platform chipset/power-engine drivers independently of fragile OEM display drivers; handle reboot-pending installer states cleanly without premature timeouts or false rollbacks.
- **Verification Dimensions**: Zero device-manager faults post-reboot, companion virtual adapters healthy, and measurable delta on target telemetry (e.g., reduced gateway latency/jitter with zero packet loss).

## 2. Storage Hygiene & Virtual Memory Integrity
- **Attention Signals**: Constrained system-volume headroom, multi-gigabyte stateless media/updater/OTA installer caches, multi-version side-by-side app leftovers, superseded large driver-store packages, or shadow-copy storage nearing saturation.
- **Stop Boundary**: When system-drive headroom is already comfortable, stop after reclaiming high-ROI stateless caches; leave active developer caches, system-managed virtual memory, and reversible component stores untouched.
- **Inspection Dimensions**:
  1. Largest stateless storage consumers (media caches, unpacked GPU/app OTA installers, side-by-side updater versions, superseded driver packages, post-uninstall leftovers).
  2. Shadow-copy allocated vs. maximum quota.
  3. Peak system commit charge relative to physical RAM and current virtual-memory allocation.
- **Trade-offs & Direction**:
  - **Protect Recovery First, Then Cap Recurrence**: Secure shadow-copy headroom before cleanup; clear multi-gigabyte pure caches and configure in-app cache caps so bloat does not return.
  - **Commit-Driven Virtual Memory**: Evaluate virtual memory against peak commit charge and crash-dump requirements rather than RAM-size folklore.
- **Verification Dimensions**: Quantified reclaimed space, all safety restore points intact, and zero application or update regressions.

## 3. Runtime Efficiency, Dual-AV Overlap & Debloat Continuity
- **Attention Signals**: Slow boot duration, elevated memory compression or kernel pool consumption, inflated background thread counts, multiple overlapping real-time antivirus filesystem minifilters, or startup/event-log errors from dead services.
- **Stop Boundary**: Do not disable healthy built-in OS indexing, prefetch, UI animations, or virtualization-based security unless a workload explicitly requires it and the user accepts the trade-off; do not chase benign system/hardware event-log chatter.
- **Inspection Dimensions**:
  1. Quantitative runtime baseline: boot duration breakdown, committed memory, memory compression, non-paged pool, and active process/thread counts.
  2. Active filesystem minifilters to detect dual-antivirus overlap (such as OEM management suites bundling third-party AV engines alongside built-in protection).
  3. Hardware features owned by any OEM suite slated for removal (battery charge thresholds, display LUTs, OSD hotkeys), plus shell extensions capable of respawning background sync helpers when file managers open.
  4. Event-log triage separating actionable kernel/DNS/storage failures from benign permission or healthy-device chatter.
- **Trade-offs & Direction**:
  - **Official Uninstall + Post-Reboot Second Pass**: Always run official uninstallers for software hosting kernel/minifilter drivers, confirm clean single-stack AV handoff, and perform a mandatory **post-reboot second-pass audit** to catch newly surfaced dead kernel services, orphaned virtual devices, and pending-rename remnants.
  - **Plan Native Continuity Before Debloat**: Account for removed OEM hardware conveniences upfront and replace them with zero-resident OS-native mechanisms where needed.
- **Verification Dimensions**: Measurable post-reboot improvement across boot time, committed/compressed memory, thread count, clean single-stack AV state, zero device-manager errors, and zero new missing-driver service failures.
