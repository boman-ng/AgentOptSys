# AgentOptSys

**A platform-partitioned, hardware-agnostic optimization direction and guardrail framework for AI Agents and system maintainers.**

[中文说明 (Chinese Guide)](./README_ZH.md) | [Agent Protocol (`AGENTS.md`)](./AGENTS.md) | [Routing Manifest (`manifest.yaml`)](./manifest.yaml) | [Security Policy](./SECURITY.md)

---

## Why AgentOptSys?

Modern AI Agents are capable of inspecting and tuning operating systems and local networks, yet they routinely fail in two predictable ways:

1. **Blind spots**: Missing high-leverage, non-obvious system issues (such as silent power-overlay throttling, dual kernel-filter security overlap, API silent-success traps, or IPv6 pass-through exposure).
2. **Over-optimization & destructive myths**: Following popular internet "tweak recipes" that break modern sleep states, destroy rollback chains, lock out remote management, or shatter proxy/VPN coexistence.

**AgentOptSys** does **not** ship vendor-specific recipes, hardware-model tweaks, or one-click mutation scripts. Instead, it gives AI Agents a structured map of **where to look, how to reason about trade-offs, when to stop, and which red lines must never be crossed**.

---

## Core Architecture: Two Pillars, Partitioned by Platform

Every optimization domain is separated into two mirrored pillars:

- **`guides/` (Optimization Directions)**: Tells the Agent *what baseline signals indicate an opportunity*, *when NOT to touch a healthy system*, *what read-only probes to run*, *how to weigh trade-offs*, and *how to verify real improvement*.
- **`redlines/` (High-Risk Guardrails)**: The Single Source of Truth (SSOT) for `P0` (Never Cross), `P1` (Conditional Trap), and `P2` (Pseudo-Optimization / Anti-Pattern) rules. Key `P0/P1` summaries are also mirrored at the top of each guide so an Agent cannot accidentally bypass them.

### Context-Budget-Aware Composition

Rather than forcing an Agent to read the entire repository, `AGENTS.md` and `manifest.yaml` instruct the Agent to compose only the relevant layers (typically **<= 5 files per session**):

```text
_common (Universal Loop & Invariants)
  + <os>-common (OS Base Layer)
    + <platform>-delta (Form-Factor Layer)
      + _scenarios/* (Loaded ONLY when baseline probes detect matching architecture)
```

---

## Repository Map (v1.0 — Empirical Core)

v1.0 intentionally ships **only battle-tested, empirically validated platforms** to maintain high signal-to-noise ratio and avoid generic boilerplate.

| Layer / Platform | Optimization Guides (`guides/`) | High-Risk Redlines (`redlines/`) | Maturity |
| :--- | :--- | :--- | :--- |
| **Universal Methodology** | [`guides/_common/methodology.md`](./guides/_common/methodology.md) | [`redlines/_common.md`](./redlines/_common.md) | Empirical |
| **Scenario: Multi-Plane Networking** | [`guides/_scenarios/multi-plane-networking.md`](./guides/_scenarios/multi-plane-networking.md) | [`redlines/_scenarios-networking.md`](./redlines/_scenarios-networking.md) | Empirical |
| **Scenario: Network Throughput & Stability** | [`guides/_scenarios/network-throughput-and-stability.md`](./guides/_scenarios/network-throughput-and-stability.md) | [`redlines/_scenarios-throughput.md`](./redlines/_scenarios-throughput.md) | Empirical |
| **Windows Common (OS Base)** | [`guides/windows-common/security-and-network.md`](./guides/windows-common/security-and-network.md)<br>[`guides/windows-common/runtime-drivers-storage.md`](./guides/windows-common/runtime-drivers-storage.md) | [`redlines/windows-common.md`](./redlines/windows-common.md) | Empirical |
| **Windows Laptop (Form-Factor Delta)** | [`guides/windows-laptop/laptop-hardware-and-power.md`](./guides/windows-laptop/laptop-hardware-and-power.md) | [`redlines/windows-laptop.md`](./redlines/windows-laptop.md) | Empirical |
| **Router & Gateway (Edge Network)** | [`guides/router-and-gateway/boundary-wifi-and-nat.md`](./guides/router-and-gateway/boundary-wifi-and-nat.md) | [`redlines/router-and-gateway.md`](./redlines/router-and-gateway.md) | Empirical |

### Planned Future Platforms
Additional partitions (`windows-desktop`, `linux-common`, `linux-server`, `linux-desktop`) will be added only after empirical field validation against the [Abstraction & Non-Obviousness Standards](./CONTRIBUTING.md).

---

## Quick Start for AI Agents

Point your coding or system-maintenance Agent to this repository and instruct it to follow `AGENTS.md`:

```text
Read AGENTS.md and manifest.yaml from AgentOptSys first.
Perform a read-only baseline audit of my current environment, load only the matching guides and redlines,
and present a prioritized optimization proposal with rollback plans and verification criteria.
Do not modify any system state until I approve each item.
```

---

## Out of Scope

To prevent misapplication, v1.0 explicitly does **not** cover:
- macOS, mobile OSes (iOS / Android), or embedded RTOS tuning
- High-concurrency distributed infrastructure (Kubernetes, database clusters, kernel bypass DPDK)
- Extreme hardware overclocking, voltage curve tuning, or custom firmware flashing
- Pre-packaged one-click system modification scripts (this repository is strictly documentation and decision guidance)

---

## License & Disclaimer

Released under the [MIT License](./LICENSE). All guidance is provided strictly for educational and diagnostic reference; always verify backups and encryption recovery keys before modifying any operating system or network boundary. See [SECURITY.md](./SECURITY.md) for safety boundaries.
