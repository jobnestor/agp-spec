# AGP: Agent Gateway Protocol

**Version:** 0.1 (draft)
**Status:** Open spec, reference implementation: [aigcp](https://github.com/jobnestor/aigcp)

AGP is the wire protocol between an AI agent and its policy-enforcing gateway.
It complements A2A (agent-to-agent), MCP (agent-to-tools), ANP (P2P identity),
and AG-UI (agent-to-user). Those define what agents can do and talk about.
AGP defines whether a given request is allowed to leave, and who approved it.

## Follow a draft report through review

An agent asks to share a draft report. The gateway responds with
`require_approval`. The client can poll `GET /v1/approvals/{id}` for the
decision. While the request is pending, the interface should say
“Waiting for review.” Only report approval after the reviewer has acted.

This document describes the draft exchange. Use the
[aigcp implementation](https://github.com/jobnestor/aigcp) to run it and
inspect the audit trail.

## Design principles

1. HTTP/JSON + SSE. No custom framing; works through any proxy.
2. Bearer agent keys (`Authorization: Bearer aigcp_<hex>`).
3. Every request is traced. Responses carry `X-Aigcp-Trace`.
4. Decisions are explicit. `X-Aigcp-Decision` header on every response.
5. Pre-flight is free. `POST /v1/check` evaluates policy without forwarding.
6. Errors are structured JSON with `error`, `trace`, and `rules`.

## Documents

| File | Content |
|------|---------|
| `spec/0.1.md` | Full protocol specification |
| `schemas/discovery.json` | JSON Schema for `/.well-known/agp` |
| `schemas/error.json` | JSON Schema for error responses |
| `schemas/check-response.json` | JSON Schema for `/v1/check` responses |
| `CHANGELOG.md` | Version history |

## Endpoints

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/.well-known/agp` | Discovery document |
| `POST` | `/v1/check` | Pre-flight policy check (no forwarding) |
| `POST` | `/v1/chat/completions` | Proxied LLM request |
| `GET` | `/v1/approvals/{id}` | Poll approval; replays on approval |
| `GET` | `/health` | Health check |
| `GET` | `/metrics` | Prometheus metrics |

## Decisions

`allow` / `deny` / `redact` / `require_approval`

## License

Spec: CC-BY-4.0. Reference implementation (aigcp): MIT.
