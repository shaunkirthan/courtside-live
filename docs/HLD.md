# High-Level Design

## Data flow
```
NBA public feed --poll--> Poller --> Postgres --CDC--> Redpanda
Redpanda --consume--> ClickHouse consumer --> ClickHouse --> Query API --> Browser
Redpanda --consume--> WebSocket servers (behind a load balancer) --push--> Browser
OpenTelemetry traces each play event through every box to one collector.
```

## Components
| Box | What it does and why |
|---|---|
| Poller | Polls the NBA's public live endpoints every 2-3 s and writes plays to Postgres. Polling load is per game, not per user. |
| Postgres | Durable source of truth. A unique play ID removes duplicates, and it allows replay. Cost: one extra hop. |
| CDC | Copies each new Postgres row into Redpanda with no publish code. Remembers where it stopped. |
| Redpanda | Kafka-compatible stream, one lightweight binary, easy in Docker. |
| ClickHouse consumer + ClickHouse | Stores its own copy of the events for fast stats queries. |
| WebSocket servers | Push new plays to browsers. SSE would also work for one-way push. |
| OpenTelemetry | Traces each play event end to end and proves the latency numbers. |

## Latency budget (target 10-20 s)
Polling every 3 s adds 0-3 s of wait. CDC, Redpanda and WebSocket are each usually under 1 s. The ClickHouse path runs in parallel, so it is not added. Expect about 3-4 s on average and about 7 s at worst, after the NBA feed itself updates. Replace these with measured p50/p95 from OpenTelemetry once built.

## Capacity
- About 6 games a night, up to about 15 on a busy night.
- About one play per 10-18 s per game, so roughly 0.6 plays/s on an average night and 1.5/s at peak. Ingest is tiny.
- Reads are the real load. 5M peak users polling every 10 s would be 500K requests/s. Everyone sees the same data, so we push over WebSocket or serve a cached copy with a 5 s lifetime. The database then sees only a few requests/s.
- Scale WebSocket by adding servers behind a load balancer. Prove it with a 10,000-connection load test.

## Failure modes
| Failure | User sees | Recovery |
|---|---|---|
| Poller crashes | "Last updated" ages, then the stale-feed banner | Restarts under Docker or Kubernetes. Alert if no new play for about 30 s. Restart catches up from the full feed, and duplicates are dropped by play ID. |
| Redpanda down for minutes | Banner, then a burst of plays when it returns | CDC resumes from its saved Postgres position. Consumers are idempotent because delivery is at least once. Watch Postgres disk during long outages. Production would run 3 Redpanda nodes. |
| WebSocket server dies | Brief reconnect | Browsers reconnect through the load balancer with backoff and jitter, send the last play ID, and get what they missed. |
| NBA feed stops | Stale-feed banner | Nothing to fix on our side. Show the last updated time honestly. |

## Known limits
Single-node Redpanda and Postgres locally are single points of failure. Say so in interviews, and say what the production fix is.
