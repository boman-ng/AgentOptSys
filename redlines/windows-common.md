# Redlines — Windows Common (`windows-common`)

Paired with `guides/windows-common/security-and-network.md` and `guides/windows-common/runtime-drivers-storage.md`.

## P0 — Absolute Veto

### `RL-WIN-01` — Force-Deleting Software Hosting Kernel or Filesystem Minifilter Drivers
- **Boundary**: Never remove security suites, OEM hardware managers, or endpoint agents by killing processes and deleting files/services before executing their official uninstaller.
- **Failure Mechanism**: Unreleased filesystem minifilters and early-boot kernel services leave dangling drivers, orphaned virtual devices, or boot-time failures.
- **Safe Direction**: Run the official uninstaller first, verify kernel filter unload across reboot, and only then sweep confirmed dead remnants.

### `RL-WIN-02` — Replacing Core NIC or Display Drivers Without Offline Export & Restore Headroom
- **Boundary**: Never install or replace primary network or display drivers without confirmed System Protection, sufficient shadow-copy quota, a fresh restore point, and an offline export of the active driver package.
- **Failure Mechanism**: A broken driver leaves the host offline or unviewable; exhausted shadow-copy quota silently evicts the only working restore point.
- **Safe Direction**: Audit and expand shadow-copy headroom first, create a restore point, export the active driver offline, and prepare a local rollback path.

### `RL-WIN-03` — Running Irreversible Component-Store Base Merges on Unverified Baselines
- **Boundary**: Never execute irreversible OS component-store cleanup that removes update rollback chains on preview builds, freshly upgraded releases, or unverified patch baselines.
- **Failure Mechanism**: Merging superseded system components eliminates the ability to uninstall defective cumulative updates.
- **Safe Direction**: Reclaim storage from stateless application caches first; run only reversible component cleanup after system stability is verified.

## P1 — Conditional Trap (Verify Preconditions + HITL)

### `RL-WIN-04` — Mutating Firewall Rules by Non-Unique Display Names or Ignoring Edge-Traversal Constraints
- **Boundary**: Never delete firewall rules via non-unique display names, and never narrow remote-address scopes on rules with conflicting edge-traversal attributes without explicitly resolving traversal policy.
- **Failure Mechanism**: Duplicate display names silently delete rules belonging to unrelated active apps; conflicting edge-traversal flags cause partial scoping failures.
- **Safe Direction**: Back up the firewall store first, target rules strictly by unique rule identifier, and explicitly block edge traversal when restricting rules to local subnets.

### `RL-WIN-05` — Treating Reboot-Pending Driver Status Codes as Installation Failures
- **Boundary**: Never treat documented reboot-required installer or driver-staging exit codes as failures that trigger immediate rollback.
- **Failure Mechanism**: Active kernel drivers require reboot staging; mistaking a reboot-pending success state for failure triggers destructive rollbacks of valid upgrades.
- **Safe Direction**: Distinguish immediate success, staged reboot-pending success, and genuine error states before deciding to roll back.

### `RL-WIN-06` — Broad Antivirus Exclusions by Generic Runtimes or Untrusted Ingress Paths
- **Boundary**: Never exclude generic scripting/runtime executables or untrusted user ingress folders (downloads, temporary directories, full user profiles) from real-time antivirus scanning.
- **Failure Mechanism**: Malicious payloads routinely abuse common runtimes and ingress folders; broad exclusions create permanent detection blind spots.
- **Safe Direction**: Restrict exclusions strictly to verified, narrow local compiler or package cache directories, and prune stale exclusions from removed software.

### `RL-WIN-07` — Purging Unfamiliar System Stores or Hardware Services via Keyword Matching
- **Boundary**: Never delete unfamiliar OS data directories or hardware-support middleware (e.g., biometric or sensor session services) based on loose string matching during cleanup.
- **Failure Mechanism**: Removing shared OS databases or OEM hardware middleware breaks sign-in, sensors, or core system apps on subsequent boots.
- **Safe Direction**: Verify digital signatures, driver INF bindings, and PnP device ownership before disabling or deleting any remnant.

## P2 — Pseudo-Optimization / Anti-Pattern

### `RL-WIN-08` — Applying Legacy Windows Tweak Myths Against Healthy Baselines
- **Boundary**: Never disable or blindly cap virtual memory ignoring peak commit charge and crash-dump needs; never disable healthy OS indexing/prefetch, enable filesystem compression on ample storage, purge inert orphaned firewall/proxy metadata, alter core system-component ACLs, or re-enable deprecated cryptographic protocols just to silence benign event chatter.
- **Failure Mechanism**: Starving virtual memory causes sudden out-of-memory crashes under commit spikes; disabling healthy OS services degrades responsiveness; weakening TLS or system ACLs introduces security regressions for zero gain.
- **Safe Direction**: Intervene only where quantitative telemetry identifies a concrete bottleneck or untrusted attack surface.
