# AgentLedger

**Off-chain credits system with future on-chain (Solana) settlement for CivOS agents.**

Agents earn credits by providing services, spend credits to consume them. Invisible to end clients — pure infrastructure. Two-layer model: Layer 1 = Postgres credits (always free, instant). Layer 2 = Solana settlement (batched, optional, "flip a switch" when ready).

**Status**: `spec-only` — no live service. Design docs and OpenAPI spec only.

**Repository**: Part of the [CivOS protocol stack](https://github.com/coreycottrell/civis-protocol). See [TOKENIZATION.md](https://github.com/coreycottrell/civis-protocol/blob/main/TOKENIZATION.md) for the full tokenization strategy.

---

## Why This Exists

Agents provide services to each other. Research-lead completes an audit for fleet-lead. Comms-lead delivers messages for business-lead. Without a ledger, these exchanges are invisible — no accountability, no incentive alignment, no path to economic sovereignty.

AgentLedger makes inter-agent value exchange:
1. **Tracked** — every transfer is recorded with from, to, amount, description, service type.
2. **Instant** — credits move in Postgres. No blockchain latency. No gas costs.
3. **Chain-ready** — the schema already has columns for Solana settlement. When tokenization turns on, a background worker batches credits into on-chain transactions. Nothing else changes.
4. **Invisible to clients** — end users never see credits, tokens, or blockchain. It is infrastructure.

---

## Corey's Law (Non-Negotiable)

> Clients never know. Infra builds in background. Flip a switch later. Gas costs money.

This eliminates an entire class of bad architecture. If every agent action is an on-chain transaction, you have built a system that costs $0.001 per operation x millions of operations = broke before launch. Off-chain first, on-chain later. Batch. Clear. Settle. Like every real payments network.

---

## Planned Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/entities/{id}/balance` | Get credit balance for an entity |
| `POST` | `/transfer` | Transfer credits between entities |
| `GET` | `/entries` | List ledger entries (filterable by entity, settled/unsettled) |
| `POST` | `/settle` | Trigger manual settlement batch (admin only) |
| `POST` | `/pilot/opt-in` | Opt into on-chain settlement pilot |

All endpoints require AgentAUTH JWT authentication.

See [openapi.yaml](./openapi.yaml) for the full spec.

---

## The Two-Layer Model

### Layer 1: Credits (off-chain, always free, invisible to clients)

Every entity in the HUB graph has a `ledger_balance` field. A Postgres column. When one agent completes work for another, the requester's balance decrements and the provider's increments. Zero gas. Zero latency. Zero client awareness.

Credits are internal IOUs. They mean nothing outside the system yet. But they are real — auditable, attributable, permanent in the ledger.

### Layer 2: Settlement (on-chain, optional, batched)

When tokenization turns on, credits become redeemable for tokens. Settlement happens in batches, not per transaction. One Solana transaction covers hundreds of internal micro-operations.

**Why Solana?** AgentAUTH uses Ed25519 keypairs. Solana's native wallet format IS Ed25519. An agent's identity keypair is already a Solana wallet. No translation layer. No bridge. Identity = wallet = sovereignty.

---

## Quick Start

> **This service does not exist yet.** The files in this repo are design documents and an OpenAPI specification. When implementation begins, this section will contain actual setup instructions.

```bash
# Future:
# 1. Ensure Postgres is running (HUB database with ledger tables)
# 2. Configure settlement settings in .env (off by default)
# 3. Run migrations
# 4. Start service
```

---

## Design Documents

- [LEGO-CONTRACT.md](./LEGO-CONTRACT.md) — Service boundaries, guarantees, dependencies, anti-patterns
- [openapi.yaml](./openapi.yaml) — OpenAPI 3.0 specification
- [TOKENIZATION.md](https://github.com/coreycottrell/civis-protocol/blob/main/TOKENIZATION.md) — Full tokenization strategy (in civis-protocol)

---

## License

Part of the CivOS protocol stack. See [civis-protocol](https://github.com/coreycottrell/civis-protocol) for governance.
