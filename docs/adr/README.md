# Architecture Decision Records

One file per decision, named `NNN-short-title.md`. Copy [template.md](template.md) to start a new one.

**Statuses:** Proposed, Accepted, Superseded by NNN.

**When to write one:** when a choice is hard to reverse, has real alternatives, or someone will later ask "why did we do it this way?".

Never rewrite an accepted ADR. If the decision changes, write a new ADR and mark the old one "Superseded by NNN".

## Index

| ID | Title | Status |
| --- | --- | --- |
| [001](001-postgres-source-of-truth.md) | Postgres is the source of truth, Kafka is the distribution channel | Accepted |
| [002](002-idempotency-via-unique-constraints.md) | Idempotency through database unique constraints | Accepted |
| [003](003-transactional-outbox.md) | Transactional outbox for event publishing | Accepted |
| 004 | How to persist (JPA vs jOOQ vs `JdbcClient`) | Open, decide before M1 loader work |
| 005 | Polling concurrency model | Open, decide before M2 |
