# ADR-002: Idempotency through database unique constraints

- **Status:** Accepted
- **Date:** 2026-11-30
- **Deciders:** Anthony Lieu

## Context

Feeds repeat entities across snapshots, and the service will restart mid-poll.

## Options considered

### (a) In-memory "seen" cache

- Pros: TODO
- Cons: TODO

### (b) Redis set

- Pros: TODO
- Cons: TODO

### (c) Natural-key unique constraints with `ON CONFLICT DO NOTHING`

- Pros: TODO
- Cons: TODO

## Decision

(c). It survives restarts and needs no extra infrastructure.

## Consequences

- The natural keys in the Data model section of the spec must truly be unique.
- Follow-up: verify this against a real feed in milestone M1.

## Related requirements

FR-4.

## Links

- [Phase 1 spec, Data model](../spec/phase-1.md)
