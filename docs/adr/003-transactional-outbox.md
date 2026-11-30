# ADR-003: Transactional outbox for event publishing

- **Status:** Accepted
- **Date:** 2026-11-30
- **Deciders:** Anthony Lieu

## Context

Writing to Postgres and publishing to Kafka in the same request can't be atomic. A crash between them loses or duplicates events.

## Options considered

### (a) Publish after commit and hope

- Pros: TODO
- Cons: TODO

### (b) Transactional outbox with a relay

- Pros: TODO
- Cons: TODO

### (c) CDC with Debezium

- Pros: TODO
- Cons: TODO

## Decision

(b). The observation row and its `outbox_event` row are written in one transaction. A scheduled relay publishes unsent rows and sets `published_at`.

## Consequences

- Delivery is at-least-once, so consumers dedupe on `eventId`.
- Debezium stays an option if the relay becomes a bottleneck.

## Related requirements

FR-5.

## Links

- [ADR-001](001-postgres-source-of-truth.md)
