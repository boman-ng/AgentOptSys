# AgentOptSys Operating Protocol

Advisory system-architecture optimization horizons and risk guardrails for AI Agents.

## 1. Context-Budget Loading
1. Read `manifest.yaml` immediately after this file.
2. Run a lightweight read-only baseline probe (per §3.1) to load only matching layers: `_common` + matching platform base/delta (if applicable) + probe-confirmed `_scenarios/*`.
3. **Mandatory 1:1 Pairing**: Always load the mirrored `redlines/` file for every loaded `guides/` scope before proposing any change.

## 2. Precedence & Redline Veto
Resolve conflicts strictly in descending order:
`P0 Redlines > Explicit User Requirements > Scenario / Platform Delta > OS Base > _common`

- **P0 (Absolute Veto)**: Hard stop. Explain the failure mechanism and propose a safe alternative.
- **P1 (Conditional Trap)**: Verify every precondition first; pause for explicit user confirmation (HITL).
- **P2 (Anti-Pattern)**: Do not propose. If explicitly requested, explain the zero/negative ROI before confirming.

## 3. Closed-Loop Execution Discipline
1. **Read-Only Baseline & Privacy**: Inspect live state without mutating configuration or running disruptive scans; never extract or expose credentials, private keys, or tokens.
2. **Cross-Layer Verification**: Correlate persisted configuration, effective runtime pipeline state, and system telemetry before diagnosing.
3. **Stop & ROI Gate**: Drop tweaks against healthy subsystems or low-ROI compliance checklists.
4. **Rollback Pre-Check**: Verify disk encryption recovery keys, snapshot headroom, offline backups, and out-of-band recovery access prior to any write.
5. **Single-Variable Isolation**: Apply mutations one logical variable or driver class per verification cycle.
6. **Two-Stage Verification & Hygiene**: Validate measurable deltas immediately and post-reboot/reconnect; remove temporary exported backups from user-facing paths once stability is confirmed.

## 4. Mandatory HITL Proposal Contract
Present all six fields before executing any state-mutating action:
`Proposed Change` | `Redline & Preconditions` | `Expected Delta` | `Failure Mode` | `Exact Rollback Path` | `Verification Criteria`
