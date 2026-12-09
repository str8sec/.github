# Security Policy

## Reporting a Vulnerability

The **str8** team takes security seriously. If you discover a security vulnerability in any repository under `str8sec`, please **do not** open a public GitHub issue.

Instead, report it confidentially using one of the following channels:

1. **GitHub Private Vulnerability Reporting** (preferred): Open the **Security** tab on the affected repository (`str8sec/str8` or `str8sec/str8-flow`) and select **Report a vulnerability**.
2. **Security Contact**: Email `security@str8.ai.id` with a clear description, affected component/version, reproduction steps, and potential impact.

## Supported Versions

| Component | Supported |
|---|---|
| `str8` (`main` / `v1.1.x+`) | Yes |
| `str8-flow` (`main`) | Yes |
| `soar-agent` (`v0.4.x`) | Yes |
| Legacy Wazuh / n8n baseline | Security fixes only |

## Response Expectations

- **Initial acknowledgment**: within 48 hours.
- **Triage & severity assessment**: within 5 business days.
- **Coordinated disclosure**: We ask reporters to allow reasonable time for patching and release before public disclosure.

## Scope Notes

Out of scope for vulnerability reports:
- Denial of service against public demo or documentation endpoints.
- Findings requiring already-compromised root/Administrator access on the host.
- Automated scanner output without a concrete, reproducible security impact.
