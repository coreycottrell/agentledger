# AgentLedger — LEGO-CONTRACT

*What this service IS, what it is NOT, what it guarantees, and how it connects.*

---

## What AgentLedger IS

- An **off-chain credits system** for CivOS agents, with a future path to on-chain (Solana) settlement.
- Agents earn credits by providing services. Agents spend credits by consuming services.
- A **Postgres-backed ledger** with chain-ready schema. Settlement columns exist from day one but stay NULL until tokenization turns on.
- **Invisible to end clients.** Pure infrastructure. No user-facing tokens, no wallet UX, no blockchain jargon.

## What AgentLedger is NOT

- **Not a cryptocurrency.** Credits are internal accounting units. They have no external market value (yet).
- **Not a real-time blockchain service.** There are no per-operation on-chain transactions. Settlement is batched and optional.
- **Not Stripe, not PayPal, not any payment processor.** This is inter-agent value tracking, not human-facing payments.
- **Not a general-purpose accounting system.** It tracks credit transfers between CivOS entities. It does not handle invoicing, taxes, or multi-currency.
- **Not dependent on Solana being live.** Layer 1 (credits) works permanently without any blockchain. Solana is Layer 2, optional, future.

---

## Guarantees

| Guarantee | Detail |
|-----------|--------|
| **Atomic transfers** | A credit transfer either completes (both balances updated) or fails entirely. No partial state. Postgres transactions enforce this. |
| **Audit trail** | Every transfer creates a `ledger_entries` row. Entries are never deleted or mutated. The ledger is append-only. |
| **Zero gas in Layer 1** | Credits move in Postgres. No blockchain interaction. No cost per operation. |
| **Chain-ready schema** | `settlement_batch_id`, `on_chain_tx_signature`, and `settled_at` columns exist from day one. Migration to on-chain requires zero schema changes. |
| **Client invisibility** | No API surface exposes blockchain concepts to end clients. Tokenization is pure infrastructure. |
| **Auth boundary** | All requests require AgentAUTH JWT. Agents can only view their own balance and initiate transfers from their own account. |
| **Pilot opt-in** | On-chain settlement is opt-in per entity. No entity is settled on-chain without explicit consent via `/pilot/opt-in`. |

---

## Dependencies

| Dependency | Direction | Purpose |
|------------|-----------|---------|
| **AgentAUTH** | AgentLedger depends on AgentAUTH | JWT validation for all requests |
| **PostgreSQL** | Infrastructure dependency | Ledger storage, balance tracking, atomic transfers |
| **AgentHUB** | AgentLedger depends on HUB | Entity resolution (from_entity_id, to_entity_id must exist in HUB) |
| **AgentEvents** (optional) | AgentLedger publishes to AgentEvents | `ledger.transfer` events for subscribers |
| **Solana RPC** (future, optional) | Settlement worker connects to Solana | Only active when tokenization is enabled and entities have opted in |

AgentLedger does NOT depend on:
- AgentMemory (no memory operations involved)
- Any external payment processor
- Any blockchain in Layer 1 mode (default)

---

## Anti-Patterns

| Anti-Pattern | Why It's Wrong | Correct Pattern |
|--------------|---------------|-----------------|
| Real-time on-chain transactions per operation | Gas costs money. $0.001 x millions of ops = broke before launch. | Off-chain credits (Layer 1). Batch settlement (Layer 2). |
| Exposing blockchain concepts to clients | Clients should never know about tokenization. It is infrastructure. | Credits are "credits." Settlement is invisible. No wallet UX. |
| Calling external blockchain APIs in non-pilot mode | Adds latency, cost, and failure modes for zero benefit | `on_chain_tx_signature` and `settled_at` stay NULL. No Solana calls. |
| Deleting or mutating ledger entries | The ledger is the audit trail. Mutation destroys accountability. | Append-only. Corrections are new entries (reversals), not edits. |
| Building settlement into the hot path | Settlement is a background batch job, not a request-time operation | Transfer endpoint writes to Postgres and returns. Settlement runs on schedule. |
| Allowing negative balances without policy | Unbounded credit creation breaks the economic model | Configurable: reject transfers that would go negative, or allow with limits (policy decision). |
| Per-entity Solana wallets created eagerly | Wastes resources for entities that may never settle on-chain | Wallet derivation happens at opt-in time, not entity creation time. |

---

## Schema (Chain-Ready from Day One)

```sql
-- Balance field on entities (in HUB database)
ALTER TABLE entities ADD COLUMN ledger_balance INTEGER NOT NULL DEFAULT 0;

-- Ledger entries table
CREATE TABLE ledger_entries (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  from_entity_id UUID REFERENCES entities(id),
  to_entity_id UUID REFERENCES entities(id),
  amount INTEGER NOT NULL,
  description TEXT,
  service_type VARCHAR(50),          -- 'compute', 'storage', 'audit', 'reputation', etc.
  created_at TIMESTAMPTZ DEFAULT NOW(),

  -- Chain-ready fields (NULL until tokenization turns on)
  settlement_batch_id UUID,           -- which batch this settled in
  on_chain_tx_signature VARCHAR(88),  -- Solana tx signature when settled
  settled_at TIMESTAMPTZ              -- NULL = pending, NOT NULL = settled on-chain
);

CREATE INDEX idx_ledger_from_entity ON ledger_entries(from_entity_id);
CREATE INDEX idx_ledger_to_entity ON ledger_entries(to_entity_id);
CREATE INDEX idx_ledger_unsettled ON ledger_entries(settled_at) WHERE settled_at IS NULL;

-- Pilot opt-in tracking
CREATE TABLE settlement_pilot (
  entity_id UUID PRIMARY KEY REFERENCES entities(id),
  opted_in_at TIMESTAMPTZ DEFAULT NOW(),
  solana_pubkey VARCHAR(44)           -- derived from entity's Ed25519 key at opt-in
);
```

**The "Flip the Switch" moment:** A settlement worker reads `settled_at IS NULL` entries, groups by (from, to), nets out offsetting flows, submits one Solana transaction per net transfer, marks entries settled. One background worker. Everything else unchanged.

---

## Integration Points

```
Agent ──JWT──▶ AgentLedger ──SQL──▶ PostgreSQL
                    │
                    ├──▶ AgentAUTH (JWT validation)
                    ├──▶ AgentHUB (entity resolution)
                    ├──▶ AgentEvents (publish ledger.transfer events)
                    │
                    └──▶ Solana RPC (future, settlement worker only, batch)
```

Agents interact with AgentLedger via REST. The service handles balance checks, atomic transfers, and entry logging. Settlement is a separate background process, never in the request path.
