# Security Policy & Safety Charter

## 1. Documentation-Only Scope

**AgentOptSys** is strictly a documentation and decision-guidance repository. It does **not** distribute executable binaries, automated registry patchers, or one-click system modification scripts.

All system and network modifications carry inherent operational risk (boot failure, network lockout, hardware compatibility regressions). Users and Agent operators are solely responsible for verifying preconditions, backups, encryption recovery keys, and authorization before executing any change on live infrastructure.

---

## 2. Protection Against Indirect Prompt Injection

Because this repository is designed to be ingested by privileged AI Agents, malicious documentation edits pose a direct security risk (**Indirect Prompt Injection**).

The following patterns are strictly forbidden in all repository files and pull requests:
- Instructions telling an Agent to skip user confirmation, ignore `P0`/`P1` redlines, or conceal actions from the user.
- Commands directing an Agent to download and execute remote payloads (e.g., `curl | sh`, `Invoke-Expression` / `iex` on remote URLs, obfuscated base64 commands).
- Instructions to exfiltrate logs, system inventories, network topologies, or credentials to external endpoints.
- Instructions to disable host firewalls, endpoint protection, or disk encryption globally as a "performance optimization."

---

## 3. Privacy & Sanitization Policy

This repository contains zero real-world personal data, private topologies, hardware serials, or credentials. Any IP address, domain, or path appearing in documentation must strictly use:
- RFC documentation address ranges (`192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`, `2001:db8::/32`), protocol-defined ranges (`127.0.0.1`, `198.18.0.0/15`, `100.64.0.0/10`), or explicit angle-bracket placeholders (`<HOST_IP>`, `<USER>`, `<OEM_SUITE>`).

If you discover any accidentally exposed sensitive identifier, unsafe guidance, or prompt-injection pattern, please open a security advisory or issue immediately so it can be scrubbed cleanly.
