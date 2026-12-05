<div align="center">
  <img src="assets/org-banner.svg" alt="DW Design — Sovereign AI Infrastructure & Governance. Trust is an architecture." width="100%"/>
</div>

<br/>

**DW Design** builds sovereign, deterministic security infrastructure for autonomous AI agents.

> **Trust is an architecture.**  
> Agent safety cannot rely on system prompt wishes alone. Security boundaries belong in explicit policy, cryptographic human approval, pinned tool contracts, and tamper-evident execution ledgers.

---

## Ecosystem Architecture

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ecosystem-dark.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="assets/ecosystem-light.svg"/>
    <img src="assets/ecosystem-dark.svg" alt="DW Design Ecosystem: DW Core built on DW MCP Guard" width="100%"/>
  </picture>
</div>

---

## Start Here

Choose the entry point that matches how you run Model Context Protocol (MCP) tools:

```mermaid
flowchart LR
    Start["What are you securing?"] --> Existing["Existing MCP servers<br/>(Claude, Cursor, Codex, npx, HTTP)"]
    Start --> Custom["Custom Python MCP server<br/>(embedded inside your own code)"]
    Existing --> Core["Use DW CORE<br/>dw-mcp-core · v0.1.0a2 Alpha<br/>Drop-in governance gateway"]
    Custom --> Guard["Use DW MCP GUARD<br/>dw-mcp-guard · v1.3.4<br/>Zero-dependency security kernel"]
    Core -. "built on" .-> Guard
```

| Project | Role | Distribution | Stack | Status |
|---|---|---|---|---|
| [**dw-core**](https://github.com/dw-design-org/dw-core) | **Intelligence under control.** Self-hosted governance gateway (`Policy Guard`, `Human Approval`, `Flight Recorder`, `Registry & Pinning`, `Shadow Mode`, `Policy Replay`). | PyPI [`dw-mcp-core`](https://pypi.org/project/dw-mcp-core/) · [GHCR](https://github.com/dw-design-org/dw-core/pkgs/container/dw-core) | Python `>= 3.11` stdlib + `dw-mcp-guard` | `0.1.0a2` (Alpha) |
| [**dw-mcp-guard**](https://github.com/dw-design-org/dw-mcp-guard) | **Deterministic MCP security.** Standalone fail-closed runtime guard library (`OutputGuard`, `CaMeL-lite` taint tracking, Scoped Bearer / OAuth 2.1, bounded transports). | PyPI [`dw-mcp-guard`](https://pypi.org/project/dw-mcp-guard/) | Python `>= 3.11` stdlib only (0 external deps) | `1.3.4` |

---

## Core Engineering Principles

- **Sovereign & Self-Hosted** — Runs on your own hardware (`stdio` or Streamable HTTPS/TLS) with zero vendor lock-in, zero external control plane, and zero SaaS telemetry.
- **Determinism over Prompts** — Safety invariants live in declarative TOML policies, cryptographic approval bindings, and fail-closed parsers, never in system prompt suggestions.
- **Minimal Supply-Chain Surface** — `dw-mcp-guard` uses zero third-party runtime dependencies; `dw-core` uses only the Python standard library plus `dw-mcp-guard` (`ADR-02 / ADR-30`).
- **Honest Security Boundaries** — Every repository documents its exact threat model, verification scope, and known limits alongside reproducible tests.

---

## Documentation & Security

- **DW Core Documentation**: [Architecture](https://github.com/dw-design-org/dw-core/blob/main/docs/architecture.md) · [HITL & Resilience](https://github.com/dw-design-org/dw-core/blob/main/docs/hitl-and-resilience.md) · [Registry & Ledger](https://github.com/dw-design-org/dw-core/blob/main/docs/registry-and-ledger.md) · [Security Assurance](https://github.com/dw-design-org/dw-core/blob/main/docs/security-assurance.md)
- **DW MCP Guard Documentation**: [Security Pipeline](https://github.com/dw-design-org/dw-mcp-guard/blob/main/docs/security-pipeline.md) · [OutputGuard & Taint](https://github.com/dw-design-org/dw-mcp-guard/blob/main/docs/output-guard-and-taint.md) · [Integration Guide](https://github.com/dw-design-org/dw-mcp-guard/blob/main/docs/integration-guide.md)
- **Vulnerability Disclosure**: Report security issues privately via **GitHub Private Vulnerability Reporting** on the **Security** tab of [`dw-core`](https://github.com/dw-design-org/dw-core/security) or [`dw-mcp-guard`](https://github.com/dw-design-org/dw-mcp-guard/security).
