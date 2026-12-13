# Contributing to AgentOptSys

Thank you for helping grow **AgentOptSys** into a high-signal, hardware-agnostic optimization guide for AI Agents and engineers.

---

## 1. The Four-Level Abstraction Scale (Required Bar)

Every contribution must sit strictly at **Level 2 (OS / Protocol Native Primitives)**:

| Level | Definition | Status |
| :--- | :--- | :--- |
| **L0 — Instance-Specific** | Names specific laptop/router models, vendor-proprietary software suites, hardcoded RAM thresholds, or personal environment setups. | **Rejected** |
| **L1 — Single-Case Recipe** | De-branded, but hardcodes one narrow fault-recovery workflow as mandatory for all devices. | **Demote to conditional diagnostic branch** |
| **L2 — Native Primitives** | Expresses directions using first-class OS/protocol mechanisms (ACPI/EC, Minifilter, Commit Charge, SPI Firewall, Split-DNS, S0ix) with clear signals, stop criteria, trade-offs, and verification. | **Target Standard** |
| **L3 — Generic Platitude** | Vague advice detached from system mechanics (e.g., "keep your system clean and secure"). | **Rejected** |

---

## 2. The Non-Obviousness Gate

Before adding a new guide section or platform, ask:
> *"Without this entry, would a capable frontier AI Agent likely miss this dimension, misdiagnose a silent failure, or cause a regression?"*

- If **yes** and backed by real-world verification, it belongs in AgentOptSys.
- If **no** (generic textbook knowledge already well-handled by default Agent behavior), omit it to protect Agent context budgets.

---

## 3. Repository Conventions

1. **Maintain the Two-Pillar Mirror**:
   - Optimization directions go in `guides/<platform>/`.
   - Guardrails go in `redlines/<platform>.md` (Single Source of Truth) using unique `RL-<SCOPE>-<NN>` IDs and `P0` / `P1` / `P2` severities.
   - Keep the top `> [!CAUTION]` redline summary block inside each `guides/` file synchronized with its mirrored `redlines/` file.
2. **Keep Files Cohesive**: Aim for 1–2 cohesive guide files per platform and 1 single-file redline ledger per platform so Agents stay within `<= 5` loaded files per session.
3. **Include Stop Criteria**: Every optimization direction must specify **When NOT to Optimize** so Agents avoid compulsive low-ROI tinkering.
4. **No One-Click Mutation Scripts**: Do not submit automated scripts that bulk-edit registries, disable services, or alter firewall rules. Keep the repository pure, inspectable documentation.

---

## 4. Mandatory Privacy & Sanitization Self-Check

Before opening a pull request, verify that your diff contains **zero**:
- Real public or private IPv4/IPv6 addresses (use RFC documentation blocks or `<PLACEHOLDER>` syntax)
- MAC addresses, hardware/monitor serial numbers, UUIDs/GUIDs tied to real devices, or WireGuard/SSH public/private keys
- Real usernames, hostnames, absolute personal paths (`C:\Users\<real>\...`, `/home/<real>/...`), Wi-Fi SSIDs, or private internal domain names
- Specific consumer hardware model numbers or brand-specific personal software stacks that fingerprint your machine
