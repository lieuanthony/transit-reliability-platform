# Transit Reliability Platform: Phase 1 Spec

Last updated: 2026-11-30

## Overview

Phase 1 delivers one Spring Boot service, `ingest-service`, that polls a transit agency's GTFS-realtime feed every 30 seconds. It turns each snapshot into clean, deduplicated vehicle-position and trip-update records in Postgres, and publishes them as events to Kafka. Every later phase (API, Python pipeline, analytics) reads from what this phase produces. So correctness of the stored data matters more than features.

**Goals**

- Continuously ingest one agency's realtime feed with no manual intervention for 7+ days.
- Store every distinct observation exactly once, even across restarts, retries and duplicate snapshots.
- Publish a versioned event per observation that downstream consumers can rely on.
- Load the agency's static GTFS schedule so realtime data can reference real routes, trips and stops.
- Expose health and ingestion metrics so you can tell whether the service is keeping up.

**Non-goals (later phases)**

- No public REST API beyond actuator endpoints (Phase 2).
- No delay or on-time computation (Phase 3, Python).
- No Kubernetes, cloud deployment or CI/CD beyond running tests locally (Phase 4).
- No multi-agency support. Design the schema so it is possible later, but build for one agency.
- No GPS-to-shape map matching (the optional C++ module).

**Stack**

Java 21, Spring Boot 3, Gradle (Kotlin DSL), Postgres 16, Flyway, Kafka (Redpanda locally), Testcontainers, Micrometer, Docker Compose.

## Requirements

Each story has acceptance criteria written so a test can prove it. If you can't write the test, the criterion is too vague.

### Functional

**FR-1 Static schedule load.** As the system, I load the agency's static GTFS zip so realtime records can reference known routes, trips and stops.

- [ ] Given a GTFS zip, `routes`, `trips`, `stops` and `stop_times` are loaded into Postgres in one transaction.
- [ ] Loading the same feed version twice changes nothing (feed version identified by a hash of the zip).
- [ ] A malformed file fails the whole load and leaves the previous version active.

**FR-2 Realtime polling.** As the system, I poll the vehicle-positions and trip-updates feeds on a fixed interval.

- [ ] Poll interval is configurable (default 30 s) and each feed is polled independently.
- [ ] An HTTP error or timeout is logged, counted in a metric, and retried with exponential backoff (max 5 min) without crashing the service.
- [ ] If a snapshot's header timestamp equals the last processed one, it is skipped.

**FR-3 Parse and validate.** As the system, I convert protobuf entities into domain records and reject bad ones.

- [ ] Entities missing a vehicle id or timestamp are rejected and counted, not stored.
- [ ] Positions outside a configured bounding box for the agency are rejected.
- [ ] Timestamps are stored as UTC `timestamptz`; the agency's local time zone comes from `agency.txt`.

**FR-4 Idempotent storage.** As a downstream consumer, I can trust that each observation appears once.

- [ ] A vehicle position is unique on (vehicle id, observed timestamp). Re-inserting it is a no-op.
- [ ] A trip-update stop prediction is unique on (trip id, service date, stop sequence, feed timestamp).
- [ ] Restarting the service mid-poll produces no duplicates.

**FR-5 Event publishing.** As a downstream consumer, I receive an event for every newly stored record.

- [ ] Exactly one event is published per newly inserted row, never for a skipped duplicate.
- [ ] Events use the schema in the Event schema section and are keyed by vehicle id or trip id, so per-key order is preserved.
- [ ] If Kafka is down, rows are still stored and events are published once Kafka recovers (see ADR-003).

**FR-6 Observability.** As the operator, I can see whether ingestion is healthy.

- [ ] `/actuator/health` reports DOWN if no successful poll for 5 minutes.
- [ ] Metrics exist for polls (success/failure), entities received, rejected, inserted, duplicates, and feed lag (now minus header timestamp).

### Non-functional

| ID | Requirement | Target |
| --- | --- | --- |
| NFR-1 | Poll-to-stored latency | p95 under 5 s |
| NFR-2 | Uptime during a 7-day local soak test | No crash or manual restart |
| NFR-3 | Test coverage of domain and parsing code | 80%+ line coverage |
| NFR-4 | Configuration | All agency-specific values in `application.yml`, none hard-coded |
| NFR-5 | Local setup | `docker compose up` plus one Gradle command runs everything |

## Architecture

One Spring Boot service with four components, plus Postgres and Kafka. The Writer is the critical piece: it saves an observation and its outbox event in one transaction, so nothing reaches Kafka without first existing in Postgres.

```mermaid
flowchart LR
    feeds["Agency feeds<br/>GTFS-realtime protobuf<br/>static GTFS zip"]
    subgraph svc["ingest-service (Spring Boot)"]
        poller["Poller<br/>every 30 s per feed<br/>backoff on errors"]
        parser["Parse + validate<br/>protobuf to records<br/>reject bad entities"]
        writer["Writer<br/>row + outbox event<br/>in one transaction"]
        relay["Outbox relay<br/>reads unsent rows<br/>publishes, marks sent"]
    end
    pg[("Postgres<br/>schedule tables<br/>observations<br/>outbox_event")]
    kafka[["Kafka<br/>two topics<br/>keyed by entity id"]]

    feeds --> poller --> parser --> writer --> pg
    pg --> relay --> kafka
```

| Component | Responsibility | Requirements |
| --- | --- | --- |
| Poller | Fetches each feed on schedule, skips unchanged snapshots, backs off on failure | FR-2 |
| Parse + validate | Maps protobuf entities to domain records, rejects invalid ones | FR-3 |
| Writer | Idempotent insert plus outbox row in one transaction | FR-4, FR-5 |
| Outbox relay | Publishes unsent outbox rows to Kafka, marks them sent | FR-5 |
| Static loader (not drawn) | Loads the GTFS zip into schedule tables on startup or on demand | FR-1 |
| Actuator (not drawn) | Health indicator and Micrometer metrics | FR-6 |

## Project structure

The repo is a monorepo: every phase lives in one repository, each in its own top-level folder. Phase 1 creates only `ingest-service/`, but the root is laid out so later phases slot in without moving anything. `com.example.transit` is a placeholder for your own package name.

```
transit-reliability-platform/
├── README.md                     setup, config, architecture (under one page)
├── CLAUDE.md
├── .gitignore                    build/, .gradle/, .idea/, *.iml, .env
├── .env.example                  template for secrets (API key); real .env is git-ignored
├── docker-compose.yml            Postgres + Redpanda (+ Redpanda Console) for local dev
├── settings.gradle.kts           root Gradle build; include("ingest-service")
├── gradle/
│   ├── libs.versions.toml        version catalog: every dependency version in one place
│   └── wrapper/                  Gradle wrapper (commit it)
├── gradlew, gradlew.bat
├── scripts/
│   └── capture-fixtures.sh       M1: saves 20–30 realtime snapshots as .pb files
├── docs/
│   ├── README.md
│   ├── spec/phase-1.md
│   └── adr/                      README.md, template.md, NNN-title.md
├── ingest-service/               Phase 1 (this spec)
├── pipeline/                     Phase 3, Python (not created yet)
└── deploy/                       Phase 4, Kubernetes manifests (not created yet)
```

Why a root Gradle build with a subproject: `./gradlew` runs from the repo root, the wrapper and version catalog are shared, and a second JVM service later is one `include(...)` line.

Why `docker-compose.yml` at the root: later phases (Python pipeline) use the same Postgres and Kafka.

### ingest-service

```
ingest-service/
├── build.gradle.kts
└── src/
    ├── main/
    │   ├── java/com/example/transit/ingest/
    │   │   ├── IngestApplication.java      Spring Boot entry point
    │   │   ├── config/        @ConfigurationProperties for agency settings (feed URLs,
    │   │   │                  poll interval, bounding box, agency id), Kafka and scheduling beans
    │   │   ├── domain/        records (VehiclePosition, StopPrediction), value types
    │   │   │                  (BoundingBox, ServiceDate), validation rules, reject reasons
    │   │   ├── poll/          per-feed polling loop, HTTP client, backoff policy,
    │   │   │                  "last processed header timestamp" tracking            FR-2
    │   │   ├── parse/         protobuf FeedMessage → domain records, entity validation FR-3
    │   │   ├── persistence/   realtime inserts (ON CONFLICT), poll_log              FR-4
    │   │   ├── outbox/        outbox row writing, relay, event envelope + payload JSON FR-5
    │   │   ├── schedule/      static GTFS zip reading, feed_version handling, loader FR-1
    │   │   └── observability/ health indicator, metric names and registration       FR-6
    │   └── resources/
    │       ├── application.yml               all agency-specific values (NFR-4)
    │       ├── application-local.yml         overrides for docker-compose ports
    │       └── db/migration/
    │           └── V1__init.sql              Flyway; never edit after merge, add V2__...
    └── test/
        ├── java/com/example/transit/ingest/  mirrors main packages
        │   ├── domain/        *Test  (unit, no Spring)
        │   ├── parse/         *Test  (unit, uses fixtures)
        │   ├── persistence/   *IT    (Testcontainers Postgres)
        │   ├── outbox/        *IT    (Testcontainers Postgres + Redpanda)
        │   ├── schedule/      *IT
        │   └── replay/        *IT    full poll cycle against recorded fixtures
        └── resources/
            ├── fixtures/
            │   ├── vehicle-positions/   <unix-timestamp>.pb
            │   ├── trip-updates/        <unix-timestamp>.pb
            │   └── static/              tiny hand-made GTFS zips: valid, malformed
            └── schemas/
                ├── vehicle-position-observed.v1.schema.json
                └── stop-prediction-observed.v1.schema.json
```

**Package dependency rules.** Arrows mean "may import":

- `domain` imports nothing from Spring, protobuf, JDBC or Kafka, so it is plain Java and fast to unit test.
- `parse` → `domain` and the protobuf bindings.
- `persistence`, `outbox`, `schedule` → `domain` and Spring/JDBC.
- `poll` → `parse`, `persistence`, `outbox`. It is the only package that wires the flow together.
- `config` and `observability` can be used by any package.

You can enforce these rules with an ArchUnit test later. That's optional for Phase 1.

**Naming conventions**

- Unit tests end in `Test` and run with `./gradlew test`. Integration tests end in `IT` and run with `./gradlew integrationTest`. Keeping them separate keeps the unit loop fast while Testcontainers tests stay slower.
- Each test method or `@DisplayName` starts with the criterion id it proves, e.g. `FR4_2_duplicateStopPredictionIsNoOp`.
- Flyway files are `V<n>__<snake_case>.sql`.
- Kafka topics follow the Event schema section. Metric names start with `ingest.` (e.g. `ingest.entities.rejected`, tagged by `feed` and `reason`).

**Protobuf.** Use the published `org.mobilitydata:gtfs-realtime-bindings` artifact instead of generating Java from `.proto` yourself. That means no protobuf Gradle plugin for Phase 1.

**Secrets.** The API key goes in `.env` (git-ignored) and is referenced from `application.yml` as `${TRANSIT_API_KEY:}`. Everything else agency-specific lives in `application.yml`.

## Event schema

Events are JSON with a shared envelope and a versioned payload. Two topics: `transit.vehicle-positions.v1` (key = vehicle id) and `transit.stop-predictions.v1` (key = trip id). A breaking change means a new topic version, never an in-place edit.

**Envelope (all events)**

| Field | Type | Notes |
| --- | --- | --- |
| `eventId` | UUID | Same as the outbox row id, so consumers can dedupe |
| `eventType` | string | `VehiclePositionObserved` or `StopPredictionObserved` |
| `schemaVersion` | int | Starts at 1 |
| `agencyId` | string | From config, ready for multi-agency later |
| `producedAt` | ISO-8601 UTC | When the service published it |
| `payload` | object | One of the payloads below |

**VehiclePositionObserved payload**

```json
{
  "vehicleId": "1402",
  "tripId": "T-20261130-2-0815",
  "routeId": "2",
  "observedAt": "2026-11-30T13:15:42Z",
  "latitude": 43.1566,
  "longitude": -77.6088,
  "bearing": 182.0,
  "speedMps": 8.4,
  "currentStopSequence": 14,
  "currentStatus": "IN_TRANSIT_TO"
}
```

**StopPredictionObserved payload**

```json
{
  "tripId": "T-20261130-2-0815",
  "serviceDate": "2026-11-30",
  "routeId": "2",
  "stopId": "5521",
  "stopSequence": 15,
  "predictedArrival": "2026-11-30T13:18:10Z",
  "arrivalDelaySec": 130,
  "feedTimestamp": "2026-11-30T13:15:40Z"
}
```

Nullable fields: `tripId`, `routeId`, `bearing`, `speedMps`, `currentStopSequence`, `currentStatus`, `arrivalDelaySec`. Many agencies leave these out, so consumers must handle null. Example values above are illustrative, not from a real feed.

## Data model

There are three groups of tables: static schedule (replaced per feed version), realtime observations (append-only, idempotent through unique constraints), and the outbox. All schema changes go through Flyway migrations, starting at `V1__init.sql`.

**Static schedule**

| Table | Primary key | Key columns |
| --- | --- | --- |
| `feed_version` | `id` (bigserial) | `sha256` (unique), `loaded_at`, `is_active` |
| `route` | (`feed_version_id`, `route_id`) | `short_name`, `long_name`, `route_type` |
| `trip` | (`feed_version_id`, `trip_id`) | `route_id`, `service_id`, `direction_id`, `shape_id` |
| `stop` | (`feed_version_id`, `stop_id`) | `name`, `lat`, `lon` |
| `stop_time` | (`feed_version_id`, `trip_id`, `stop_sequence`) | `stop_id`, `arrival_time`, `departure_time` |

GTFS times can exceed 24:00:00 for trips running past midnight, so store `arrival_time` as seconds since service-day start (int), not as a `time`.

**Realtime**

| Table | Primary key | Unique constraint (idempotency) | Indexes |
| --- | --- | --- | --- |
| `vehicle_position` | `id` (bigserial) | (`vehicle_id`, `observed_at`) | (`route_id`, `observed_at`), (`trip_id`) |
| `stop_prediction` | `id` (bigserial) | (`trip_id`, `service_date`, `stop_sequence`, `feed_timestamp`) | (`stop_id`, `predicted_arrival`) |
| `poll_log` | `id` (bigserial) | none | (`feed`, `polled_at`) |

Inserts use `INSERT ... ON CONFLICT DO NOTHING RETURNING id`. A returned id means a new row, so write an outbox row. No id means a duplicate, so do nothing.

**Outbox**

| Table | Columns |
| --- | --- |
| `outbox_event` | `id` (UUID, PK), `topic`, `message_key`, `payload` (jsonb), `created_at`, `published_at` (null until sent) |

Partial index on `created_at WHERE published_at IS NULL` keeps the relay's query fast. Realtime tables will grow quickly. Note the growth rate after a day of running, and plan partitioning by `observed_at` month in Phase 3 if needed.

## Architecture decisions

Each ADR is drafted here and then moved into `docs/adr/NNN-title.md` in the repo. ADR-004 and ADR-005 are left open on purpose: deciding them is part of your spec work.

**ADR-001: Postgres is the source of truth, Kafka is the distribution channel.** Accepted.

- Context: Downstream phases need both queryable history and a live stream.
- Options: (a) Kafka only, with consumers building their own stores; (b) Postgres only, with consumers polling; (c) both.
- Decision: (c). Every observation is written to Postgres first. Kafka carries events derived from those rows.
- Consequences: Replaying history means querying Postgres, not rewinding Kafka. Kafka retention can stay short (7 days).

**ADR-002: Idempotency through database unique constraints.** Accepted.

- Context: Feeds repeat entities across snapshots, and the service will restart mid-poll.
- Options: (a) in-memory "seen" cache; (b) Redis set; (c) natural-key unique constraints with `ON CONFLICT DO NOTHING`.
- Decision: (c). It survives restarts and needs no extra infrastructure.
- Consequences: The natural keys in the Data model section must truly be unique. Verify this against a real feed in milestone M1.

**ADR-003: Transactional outbox for event publishing.** Accepted.

- Context: Writing to Postgres and publishing to Kafka in the same request can't be atomic. A crash between them loses or duplicates events.
- Options: (a) publish after commit and hope; (b) transactional outbox with a relay; (c) CDC with Debezium.
- Decision: (b). The observation row and its `outbox_event` row are written in one transaction. A scheduled relay publishes unsent rows and sets `published_at`.
- Consequences: Delivery is at-least-once, so consumers dedupe on `eventId`. Debezium stays an option if the relay becomes a bottleneck.

**ADR-004: How to persist (open).** Spring Data JPA/Hibernate vs. jOOQ vs. plain `JdbcClient`. Consider: the workload is bulk inserts with `ON CONFLICT`, which JPA handles poorly. Write up the trade-offs and decide before M2.

**ADR-005: Polling concurrency model (open).** `@Scheduled` with one thread per feed vs. virtual threads vs. a single loop. Consider: what happens when a poll takes longer than the interval? Decide before M2.

## Testing strategy

Tests are written from the acceptance criteria, before the implementation where you can manage it. Each FR criterion maps to at least one named test.

| Layer | Tool | What it covers |
| --- | --- | --- |
| Unit | JUnit 5, AssertJ | Protobuf-to-domain mapping, validation rules (FR-3), backoff calculation |
| Integration | Testcontainers (Postgres, Redpanda) | Idempotent inserts (FR-4), outbox write and relay (FR-5), Flyway migrations |
| Contract | JSON Schema files in `src/test/resources/schemas` | Every published event validates against its schema |
| Fixture replay | Recorded `.pb` snapshots from the real feed | Full poll cycle against captured data, including duplicate and out-of-order snapshots |
| Soak | Docker Compose, running locally | NFR-2: 7 days against the live feed, checked through metrics |

Capture 20 to 30 real feed snapshots early (M1). They are your most valuable test data and let you work offline.

**Definition of done for Phase 1**

- [ ] Every FR acceptance criterion has a passing test.
- [ ] `docker compose up` plus `./gradlew bootRun` ingests live data with no manual steps.
- [ ] 7-day soak completed with no crash, and the duplicate count in metrics matches the database.
- [ ] ADR-004 and ADR-005 written and accepted.
- [ ] README covers setup, configuration and architecture in under one page.

## Milestones

Four milestones, each ending in something that runs. Plan on 3 to 5 weeks total alongside work and classes.

1. **M0: Pick the feed and set up the repo**
   - [ ] Choose an agency with a public GTFS-realtime feed and a static GTFS zip (search Transitland or the Mobility Database).
   - [ ] Gradle project, Spring Boot skeleton, Docker Compose with Postgres and Redpanda, Flyway `V1__init.sql`.
2. **M1: Static schedule and fixtures**
   - [ ] FR-1 static loader with tests.
   - [ ] Script that captures 20 to 30 realtime snapshots to `src/test/resources/fixtures`.
   - [ ] Check that the ADR-002 natural keys are actually unique in the captured data.
3. **M2: Poll, parse, store**
   - [ ] Write and accept ADR-004 and ADR-005.
   - [ ] FR-2 poller with backoff, FR-3 parser and validator, FR-4 idempotent inserts.
   - [ ] Fixture-replay test passes.
4. **M3: Events and observability**
   - [ ] FR-5 outbox writes and relay, JSON Schema contract tests.
   - [ ] FR-6 health indicator and Micrometer metrics, viewable at `/actuator/prometheus`.
   - [ ] Start the 7-day soak, then check off the definition of done.

Workflow for each item: update the spec if reality disagrees with it, ask AI for test cases from the acceptance criteria, write the tests, implement by hand, run tests, ask AI for a spec review of the diff, then run `/code-review` before merging.

## Open questions

- [ ] Which agency? Does its feed need an API key, and what are its rate limits?
- [ ] Does the feed provide trip updates, or only vehicle positions? If only positions, FR-4 and FR-5 stop-prediction work moves to Phase 3 (inferred from positions).
- [ ] How often does the agency publish a new static GTFS version, and should the loader check for it on a schedule?
- [ ] Are vehicle ids stable across days, or reused? This affects the ADR-002 key.
- [ ] Retention: keep all raw positions forever, or downsample after 90 days?