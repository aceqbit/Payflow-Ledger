# PayFlow Ledger

**An idempotent, double-entry payment API in Java and Spring Boot that cannot double-charge, cannot unbalance, and detects any tampering with its own history.**

Every claim below was measured under concurrency and injected failure. The full log of decisions and caveats is in [`docs/progress.md`](docs/progress.md).

`Java 25` `Spring Boot 4` `PostgreSQL 18` `Flyway` `JUnit 5` `jqwik` `Testcontainers` `Gatling` `Toxiproxy` `OpenTelemetry` `Prometheus` `Grafana`

---

## Results at a glance

| What | Result |
|---|---|
| Duplicate charges | **0**: 100 threads on one Idempotency-Key gave exactly 1 transaction and 100 identical responses |
| Ledger imbalance | **0** across ~20,000 transfers from 500 threads, for every locking strategy |
| Deadlocks | **0**, thanks to ordered locking |
| Tamper detection | **100%**: 1,000 of 1,000 edits, deletions and reorderings caught across 1,000,000 hash-chained entries |
| Tamper verifier speed | **175,787 entries/s** (up from 40,000; target was 100,000) |
| Chaos run | 0 duplicates, 0 imbalance, 0 deadlocks after 10 `kill -9`s and 5% connection resets (5,600 transfers = 5,600 keys) |
| Payment state machine | All 49 (from, to) state pairs checked; illegal moves return `409` |
| Test coverage | **91.2%** lines on money packages (CI gate: 80%) |
| Throughput tuning | **+36% TPS, -32% p99** by collapsing 8 database round-trips into 1 SQL function |

---

## System architecture

```mermaid
flowchart LR
    client([Merchant client]) -- "POST /v1/transfers<br/>JWT + Idempotency-Key" --> api

    subgraph app [payflow-ledger: Java 25, Spring Boot 4, virtual threads]
        api[REST controllers<br/>RFC 7807 problem details] --> svc[TransferService / PaymentService<br/>retry policy, 3 locking strategies]
        svc --> guard[IdempotencyGuard]
        svc --> post[Posting + HashChain]
        svc --> outboxw[OutboxWriter<br/>+ traceparent]
        verify[InvariantChecker + ChainVerifier<br/>every 60 s]
    end

    subgraph pg [PostgreSQL 18: one transaction per request]
        idem[(idempotency_keys)]
        acc[(accounts)]
        ent[(ledger_entries<br/>append-only, sum 0)]
        pay[(payments)]
        ob[(outbox)]
    end

    guard --> idem
    post --> acc
    post --> ent
    svc --> pay
    outboxw --> ob
    verify -. reads .-> acc
    verify -. reads .-> ent

    ob -- "polling relay" --> events([PayFlow Events])

    app -- "OTLP metrics, traces, logs" --> otel[OTel Collector<br/>tail sampling]
    pg -- "postgresql + sqlquery receivers" --> otel
    otel --> prom[(Prometheus)]
    otel --> tempo[(Tempo)]
    otel --> loki[(Loki)]
    prom --> grafana{{Grafana: 5 dashboards, 9 alerts}}
    tempo --> grafana
    loki --> grafana
```

| Component | Responsibility |
|---|---|
| **REST API** | `/v1/transfers`, payments, accounts and admin endpoints. `merchant_id` always comes from the JWT, never from the request body. Errors are RFC 7807 problem details. |
| **IdempotencyGuard** | Claims the Idempotency-Key inside the money transaction, so a retry or a concurrent duplicate gets the stored response instead of a second charge. |
| **TransferService** | Runs a transfer with one of three locking strategies (pessimistic, optimistic, serializable) and a bounded retry policy. |
| **Posting + HashChain** | Writes two balanced ledger entries, updates balances, and extends a SHA-256 hash chain per entry. |
| **PaymentService** | Moves payments through a strict state machine (authorize, capture, refund, void). |
| **OutboxWriter** | Writes the event row for [PayFlow Events](https://github.com/aceqbit/Payflow-Events) in the same transaction, along with the W3C `traceparent`, so one trace spans HTTP request to Kafka consumer. |
| **InvariantChecker + ChainVerifier** | Every 60 s, checks global sum = 0, no negative balances, balance = sum of entries, and no duplicate charges, and re-verifies the hash chain. Each check is exported as a metric with an alert. |

---

## How a transfer works

```mermaid
sequenceDiagram
    participant C as Merchant
    participant A as API
    participant DB as PostgreSQL (one transaction)
    C->>A: POST /v1/transfers (JWT, Idempotency-Key, body)
    A->>DB: BEGIN
    A->>DB: INSERT idempotency_keys ... ON CONFLICT DO NOTHING
    alt key already used
        DB-->>A: 0 rows: read stored response
        A-->>C: replay stored response (or 422 if body differs)
    else first time
        A->>DB: lock both accounts in ascending id order (lock_timeout 2s)
        A->>DB: insert 2 ledger entries (+amount, -amount) with hash chain
        A->>DB: update balances, payment state, outbox row, stored response
        A->>DB: COMMIT (deferred trigger checks entries sum to 0)
        A-->>C: 201 Created
    end
```

---

## Design in detail

### 1. Idempotency without double charges
The key is inserted with `INSERT ... ON CONFLICT DO NOTHING` **inside** the same transaction as the money movement. If two identical requests arrive at once, the second one blocks on the unique index until the first commits, then reads the stored status code and body. A reused key with a **different** request body (compared by hash) is rejected with `422 IDEMPOTENCY_KEY_REUSED`. Because the key and the transfer commit or roll back together, there's no window where the money moved but the key wasn't saved.

Proof: 100 threads on one key produced exactly 1 transaction and 100 identical responses, under all three strategies.

### 2. Double-entry correctness enforced by the database
- Amounts are stored as `BIGINT` minor units (paise/cents), never floats.
- `ledger_entries` is **append-only**: a `BEFORE UPDATE OR DELETE` trigger raises an error. Corrections must be new reversing entries.
- A **deferred constraint trigger** checks at commit time that each transaction's entries sum to exactly 0.
- `accounts` has `CHECK (is_system OR balance >= 0)`, and `payments` has `CHECK (captured <= authorized, refunded <= captured)`.

Even a bug in the Java code can't commit an unbalanced or negative ledger: the database refuses.

### 3. Concurrency: three locking strategies, measured

| Strategy | How it works | Retries on |
|---|---|---|
| **Pessimistic** | `SELECT ... FOR UPDATE` on both accounts **in ascending id order**, which makes deadlocks impossible | deadlock `40P01` |
| **Optimistic** | version column; the update matches 0 rows if someone else changed it | 0-row update |
| **Serializable** | `SERIALIZABLE` isolation | serialization failure `40001` |

All three retry up to 5 times with full-jitter backoff starting at 2 ms. On one hot account, pessimistic won clearly (317 TPS vs 168 and 140), because the other two kept retrying (2.6 to 2.7 retries per transfer). Under uniform traffic they're close. Production rule: **pessimistic by default**. Full verdict: [`docs/locking-verdict.md`](docs/locking-verdict.md).

### 4. Tamper-evident hash chain
Each entry stores `hash = SHA-256(prev_hash || account_id || txn_id || amount || created_at)`, starting from 32 zero bytes. Change, delete or reorder any row and every hash after it stops matching. The Java and SQL implementations agree on 10,000 of 10,000 random inputs. In the tamper test, 1,000 random mutations (334 edits, 333 deletions, 333 reorderings) across 1,000,000 entries were **all** caught, at 175,787 entries/s.

### 5. Payment state machine
States: `CREATED → AUTHORIZED → PARTIALLY_CAPTURED / CAPTURED → PARTIALLY_REFUNDED / REFUNDED`, plus `AUTHORIZED → VOIDED`. Every transition goes through a single transition table. All 49 (from, to) pairs are tested, and illegal moves return `409 Conflict`.

### 6. Performance: one round-trip per transfer
The original Java path made **8 database round-trips** per transfer. Moving the whole transfer into one PL/pgSQL function (`V10__post_transfer_function.sql`) cut that to **1**:

| Change | Before | After | Decision |
|---|---|---|---|
| Whole transfer as one SQL function | 707 TPS, p99 1,754 ms | **961 TPS (+36%), p99 1,188 ms (-32%)** | kept |
| Same change, one hot account | 335 TPS, p50 538 ms | **477 TPS (+42%), p50 362 ms** | kept |
| Connection pool 16 to 32 | 1,132 TPS, p50 134 ms | **1,246 TPS (+10%), p50 77 ms** | kept |
| Platform threads instead of virtual threads | | uniform p99 44% worse | reverted |
| Postgres group commit | | TPS 46% lower | reverted |

These were measured on one laptop (12 logical CPUs; Postgres, app and load generator on the same box), using interleaved before/after rounds at 200 users. All numbers: [`docs/results.md`](docs/results.md).

![Locking comparison](docs/locking.png)

### 7. Chaos testing
`chaos/chaos.sh` sends load through **Toxiproxy** (5% connection resets) while `chaos/killer.sh` sends `kill -9` to the app 10 times. Afterwards, every invariant is checked: 5,600 transfers matched 5,600 idempotency keys, with 0 duplicates, 0 imbalance and 0 deadlocks.

### 8. Observability
- The OpenTelemetry starter sends metrics, traces and logs to a Collector (with tail sampling), which forwards them to Prometheus, Tempo, Loki and Grafana.
- Key metrics: `ledger_transfer_duration_seconds{strategy,outcome}`, `ledger_transfer_retries_total`, `ledger_db_roundtrips`, `ledger_idempotency_total{result}`, `ledger_invariant_violations{check}`, `ledger_chain_breaks{kind}`.
- SLOs: 99.9% availability, 99% of transfers under 50 ms. Alerts include InvariantViolation, ChainBreakOutsideTamperTest, burn-rate alerts, Deadlocks and PoolStarved.

---

## Database schema (Flyway migrations)

| Migration | Adds |
|---|---|
| `V1__accounts` | accounts with a non-negative balance check |
| `V2__payments` | payments with captured ≤ authorized and refunded ≤ captured checks |
| `V3__transactions_and_entries` | transactions and ledger entries, append-only trigger, deferred sum-to-zero trigger |
| `V4__idempotency_keys` | idempotency keys, unique per merchant |
| `V5__outbox` | outbox (UUIDv7 id, aggregate, seq, payload, traceparent) |
| `V6__ledger_entry_hash` | hash chain columns |
| `V7`–`V9` | payment accounts, transaction-key link, hot-account buckets |
| `V10__post_transfer_function` | the whole transfer as one SQL function |

---

## Run it

```bash
mvn verify                       # unit, integration, concurrency, race and property tests (needs a local Postgres 18, see PG_TEST_ADMIN_URL)
bash scripts/seed.sh             # seed: 100 merchants x 100 accounts
bash scripts/native-prom.sh &    # Docker-free Prometheus with the OTLP receiver
bash scripts/bench.sh            # benchmark runs; then: python perf/report.py -> docs/results.md
bash chaos/chaos.sh              # kill -9 + connection-reset chaos (scale with CHAOS_REQUESTS / PROFILES)
bash chaos/tamper.sh             # tamper-detection run
make up                          # Docker path: app + Postgres + Toxiproxy + full observability stack
```

API docs: Swagger UI at `/swagger-ui`, example requests in [`api.http`](api.http), and the spec snapshot in [`docs/openapi.json`](docs/openapi.json).
