<div align="center">
  <img src="assets/org-banner.svg" alt="DW Design — Sovereign AI Infrastructure & Governance" width="100%"/>
</div>

<br/>

**DW Design** builds sovereign, deterministic security infrastructure for autonomous AI agents.

> **Trust is an architecture.**  
> Agent safety cannot rely on system prompt wishes alone. Security boundaries belong in explicit policy, cryptographic human approval, pinned tool contracts, and tamper-evident execution ledgers.

---

## Open Source Projects

| Project | Role | Stack | Status |
|---|---|---|---|
| [**`dw-core`**](https://github.com/dw-design-org/dw-core) | **DW CORE (Primary Product)** — Self-hosted governance & control gateway for MCP agents (`Policy Guard`, `Human Approval`, `Flight Recorder`, `Registry & Pinning`, `Shadow Mode`, `Policy Replay`). PyPI: `dw-mcp-core`. | Python `>= 3.11` stdlib + `dw-mcp-guard` | `0.1.0a1` (Alpha) |
| [**`dw-mcp-guard`**](https://github.com/dw-design-org/dw-mcp-guard) | **DW MCP Guard (Standalone Security Kernel)** — Zero-dependency fail-closed runtime guard library for MCP servers (`OutputGuard`, `CaMeL-lite` taint tracking, Scoped Bearer / OAuth 2.1, rate limiting, bounded transports). PyPI: `dw-mcp-guard`. | Python `>= 3.11` stdlib only | `1.3.4` |

---

## Core Principles

- **Sovereign & Self-Hosted** — Runs on your own infrastructure with zero vendor lock-in and zero SaaS telemetry.
- **LLM-Agnostic** — Works uniformly across models and MCP hosts without rewriting your tools.
- **Minimal Dependency Footprint** — Python standard library core to reduce supply-chain surface.
- **Honest Security Boundaries** — Explicit trust models and documented V0.1 Alpha limits over marketing claims.
