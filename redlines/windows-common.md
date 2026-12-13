---
id: redlines-windows-common
platform: windows-common
maturity: empirical
os_era: "Windows 10 22H2+ / Windows 11 22H2+"
linked_guides:
  - guides/windows-common/security-and-network.md
  - guides/windows-common/runtime-drivers-storage.md
last_reviewed: "2026-12"
---

# High-Risk Redlines — Windows Common (`windows-common`)

Shared guardrails for all Windows workstations (Desktop and Laptop). Inherited alongside [`redlines/_common.md`](./_common.md).

---

## P0 — Never Cross (Fatal / Boot / Security Breakdown)

### `RL-WIN-01` — Never Force-Delete Software Hosting Kernel or Filesystem Minifilter Drivers
- **Rule**: Never uninstall or clean security suites, OEM hardware managers, or endpoint agents by killing processes and manually deleting program files or registry service keys before running the vendor's official uninstaller.
- **Failure Mechanism**: Active filesystem minifilter drivers (`fltmc`) and kernel services hold open handles or early-boot load directives. Leaving dangling driver entries causes post-reboot `SCM 7000` errors, orphaned virtual devices, or BSODs during boot.
- **Common Misconception / Trigger**: Attempting to "cleanly debloat" an intrusive vendor suite via direct directory deletion because its GUI uninstaller is slow or hidden behind another window.
- **Safe Alternative**: Always execute the official uninstaller first (bring hidden GUI windows to foreground if needed), reboot or verify driver unload via `fltmc`, and only then clean leftover dead services, orphaned virtual devices, or locked DLLs via pending-rename queues.

### `RL-WIN-02` — Never Replace Core NIC or Display Drivers Without Offline Export & Active Restore Point
- **Rule**: Never install or upgrade network adapter or primary display drivers before confirming System Protection is enabled, verifying VSS shadow-copy free quota, creating a fresh Restore Point, and exporting the currently working driver package offline (`pnputil /export-driver`).
- **Failure Mechanism**: A broken wireless or display driver leaves the machine offline or blank-screened; if VSS quota was near full, creating a new restore point can silently evict previous working points, eliminating recovery options.
- **Common Misconception / Trigger**: Running driver updates directly from an installer or catalog CAB without verifying shadow-copy headroom or staging a local rollback script.
- **Safe Alternative**: Inspect and expand VSS quota first if utilization is high, create a labeled restore point, export the active INF/driver bundle locally, and keep a tested offline rollback command ready.

### `RL-WIN-03` — Never Run Irreversible Component-Store Cleanup on Unverified or Preview OS Baselines
- **Rule**: Never execute `DISM /Online /Cleanup-Image /StartComponentCleanup /ResetBase` on Insider/preview builds, freshly upgraded feature releases, or systems currently verifying recent cumulative updates.
- **Failure Mechanism**: `/ResetBase` permanently merges superseded components into the base image, destroying the ability to uninstall buggy cumulative updates or roll back failed patch chains.
- **Common Misconception / Trigger**: Blindly copying aggressive "reclaim C: drive space" commands when plenty of disk headroom already exists or while running preview builds.
- **Safe Alternative**: Reclaim space from high-ROI application caches first; if WinSxS cleanup is genuinely needed, run `/StartComponentCleanup` **without** `/ResetBase` and only after confirming system stability.

---

## P1 — Conditional Traps (Verify Preconditions + HITL Required)

### `RL-WIN-04` — Never Mutate Firewall Rules by Non-Unique `DisplayName` or Ignore `EdgeTraversalPolicy`
- **Rule**: Never remove Windows Firewall rules via legacy COM methods (`HNetCfg.FwPolicy2.Rules.Remove(Name)`) keyed by non-unique display names, and never scope `RemoteAddress` on rules carrying `EdgeTraversalPolicy = DeferToUser` without explicitly setting `-EdgeTraversalPolicy Block`.
- **Failure Mechanism**: Multiple active and historical applications share identical `DisplayName` strings—deleting by name silently destroys active rules for unrelated apps. Scoping `RemoteAddress` while `DeferToUser` remains set fails with a parameter conflict error, leaving rules partially hardened.
- **Common Misconception / Trigger**: Assuming rule display names are unique keys, or running bulk `Set-NetFirewallRule -RemoteAddress LocalSubnet` without inspecting edge traversal attributes.
- **Safe Alternative**: Back up the full firewall store (`.wfw` in an admin-locked path) first, address rules strictly by unique `Name` (GUID/ID) via `NetSecurity` cmdlets, and explicitly pass `-EdgeTraversalPolicy Block` when narrowing remote scope.

### `RL-WIN-05` — Never Treat Driver Reboot-Pending Exit Codes as Failures
- **Rule**: Never code automated driver update verification to treat every non-zero exit code as an error that triggers rollback—specifically account for Windows reboot-required success codes (such as `pnputil` exit code `3010` or chipset bootstrapper reboot-pending codes).
- **Failure Mechanism**: When an active `.sys` file is in use, Windows stages the new driver cleanly and returns `3010` (`ERROR_SUCCESS_REBOOT_REQUIRED`). Treating `3010` as a failure triggers an unnecessary rollback that destroys a valid staged upgrade.
- **Common Misconception / Trigger**: Writing naive `if ($LASTEXITCODE -ne 0) { rollback }` checks around `pnputil` or vendor silent installers.
- **Safe Alternative**: Explicitly branch on `0` (immediate success), `3010` / documented reboot-pending codes (staged success, schedule reboot verification), and all other non-zero codes (investigate before rollback).

### `RL-WIN-06` — Never Add Broad Antivirus Exclusions by Generic Process Name or Untrusted Paths
- **Rule**: Never add Microsoft Defender (or other AV) exclusions targeting generic runtime binaries (e.g., `node.exe`, `python.exe`, `powershell.exe`) or untrusted/ingress folders (`Downloads`, `%TEMP%`, entire user profile).
- **Failure Mechanism**: Malware routinely executes through living-off-the-land runtimes or stages payloads in `Downloads` and `%TEMP%`; broad exclusions create permanent blind spots across the host.
- **Common Misconception / Trigger**: Adding blanket process or root-drive exclusions to speed up builds.
- **Safe Alternative**: Restrict exclusions strictly to specific, verified local build/package cache directories (e.g., dedicated compiler or package caches), and prune stale exclusions left behind by uninstalled software.

### `RL-WIN-07` — Never Purge Unfamiliar System Data Directories or Hardware Services by Keyword Matching
- **Rule**: During OEM suite or software cleanup, never run blanket wildcard deletions against system-managed folders (such as OS communications stores) or unfamiliar services (such as biometric/fingerprint session daemons) merely because their name resembles a removed app.
- **Failure Mechanism**: Removing shared OS databases or OEM biometric middleware breaks Windows sign-in, hardware sensors, or system apps with subtle failures that do not surface until reboot.
- **Common Misconception / Trigger**: Searching `AppData` or `Services` by broad strings after uninstalling a vendor suite and deleting everything that looks unfamiliar.
- **Safe Alternative**: Inspect binary digital signatures, INF bindings, and PnP device ownership before disabling or deleting any leftover service or directory.

### `RL-WIN-08` — Never Assume Hardened `SYSTEM` PowerShell Tasks Can Autoload Cmdlets
- **Rule**: When deploying hardened scheduled tasks under `powershell.exe -NoProfile` with `$PSModuleAutoLoadingPreference = 'ModuleQualified'`, never assume built-in cmdlets (`Join-Path`, `New-Object`, CIM cmdlets) will resolve without explicit module imports or `.NET` primitives.
- **Failure Mechanism**: Tasks fail silently or exit with code `1` under `SYSTEM` despite working interactively in a normal developer shell.
- **Common Misconception / Trigger**: Testing a script only in an interactive shell and skipping end-to-end validation via the Task Scheduler under `SYSTEM`.
- **Safe Alternative**: Use `.NET` static path helpers (e.g., `[System.IO.Path]::Combine`) and explicitly import required modules in dependency order (`Microsoft.PowerShell.Utility` → `Microsoft.PowerShell.Management` → `CimCmdlets`), then test-run via Task Scheduler and check `LastTaskResult`.

### `RL-WIN-10` — Never Invoke Undocumented Native DLL / P-Invoke Exports by Guesswork
- **Rule**: Never call vendor-supplied native DLL functions via P/Invoke without first inspecting the DLL's actual export table and confirming exact C ABI parameter counts, calling conventions, and struct layouts.
- **Failure Mechanism**: Missing exports throw runtime entry-point errors, while mismatched C ABI parameter counts or pointer layouts immediately crash the host process with `0xC0000005` (`AccessViolationException`) or corrupt memory.
- **Common Misconception / Trigger**: Copying unverified vendor SDK declarations from web snippets across different driver versions to toggle GPU or hardware features.
- **Safe Alternative**: Prefer documented OS-native interfaces (WMI/CIM, WCS/MSCMS, standard Win32 APIs); when a vendor DLL call is strictly necessary, inspect its live export table first and isolate the probe in a disposable child process.

---

## P2 — Pseudo-Optimizations / Anti-Patterns

### `RL-WIN-09` — Never Follow Classic Windows "Tweak Myths" Against Healthy Baselines
- **Rule**: Never blindly disable or artificially cap `pagefile.sys` without analyzing peak Commit Charge and crash-dump needs; never disable healthy `Windows Search` or `SysMain` when their memory/I/O overhead is negligible; never enable `CompactOS` or strip NTFS 8.3 names when storage headroom is abundant; never bulk-delete inert orphaned firewall rules, edit DCOM permissions to silence benign `DCOM 10016` chatter, clean inert disabled proxy strings (`ProxyEnable = 0`), or enable deprecated TLS 1.0/1.1 just to silence benign event logs.
- **Failure Mechanism**: Disabling virtual memory triggers sudden OOM application crashes even on high-RAM hosts under high commit spikes; disabling search/prefetch degrades daily responsiveness; enabling legacy TLS weakens transport security for zero functional benefit.
- **Common Misconception / Trigger**: Following outdated low-RAM / HDD-era "ultimate Windows debloat" guides on modern NVMe SSD systems.
- **Safe Alternative**: Measure real baseline bottlenecks (boot time breakdown, commit charge, memory compression, active minifilters, listening sockets) and intervene only where telemetry proves measurable gain.
