# ADR-001: Postgres is the source of truth, Kafka is the distribution channel

- **Status:** Accepted
- **Date:** 2026-11-30
- **Deciders:** Anthony Lieu

## Context

Downstream phases need both queryable history and a live stream.

## Options considered

### (a) Kafka only, with consumers building their own stores

- Pros: TODO
- Cons: TODO

### (b) Postgres only, with consumers polling

- Pros: TODO
- Cons: TODO

### (c) Both

- Pros: TODO
- Cons: TODO

## Decision

(c). Every observation is written to Postgres first. Kafka carries events derived from those rows.

## Consequences

- Replaying history means querying Postgres, not rewinding Kafka.
- Kafka retention can stay short (7 days).

## Related requirements

FR-4, FR-5.

## Links

- [ADR-003](003-transactional-outbox.md)
