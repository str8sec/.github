<div align="center">

<img src="https://raw.githubusercontent.com/str8sec/.github/main/assets/str8-brand.jpeg" alt="str8 - Security Threat Response" width="680" />

# str8 — Security Threat Response

**Autonomous AI-Driven Security Orchestration, Automation, and Response (SOAR) built on Native Rust Core and Human-in-the-Loop Governance**

</div>

---

### Core Repositories

- **[str8](https://github.com/str8sec/str8)** — Flagship platform covering the Next.js 16.5 SOC Dashboard (`WUI`), Python Control Plane (`fleet-monitor`), Rust Endpoint Agent (`soar-agent`), SQLite WAL/FTS5 OpenSearch-compatible Indexer (`soar-indexer-rs`), and MCP Server for external AI agents.
- **[str8-flow](https://github.com/str8sec/str8-flow)** — Native Rust SOAR workflow orchestration engine (Axum + Tokio + SQLite WAL + React Flow editor), replacing legacy Node.js orchestration with ~5.5 MiB idle memory footprint.

### Key Capabilities

- **Multi-Provider AI Triage**: Runtime-configurable primary/fallback LLM reasoning with MITRE ATT&CK mapping and strict confidence-based guardrails.
- **Native Rust Core**: Low-footprint endpoint telemetry (`soar-agent`), native process-chain detection (`110001-110044`), Quarantine Vault sync, `soar-indexer-rs` (`39.57 MiB` RAM), and `str8-flow` orchestrator.
- **Multi-Source Threat Intel**: Consensus across VirusTotal, MalwareBazaar, MISP OSINT, AlienVault OTX, Google Safe Browsing, and URLScan.io.
- **Tiered Containment (Autonomous + HITL)**: Instant automated mitigation for `CRITICAL` threats and interactive approval via Telegram & Web Console for `HIGH` threats.
