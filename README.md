# Courtside Live

A real-time NBA stats streaming pipeline. It takes live game data and shows it on a fan-facing page within 10-20 seconds. It's free, self-hosted and runs with Docker.

> Status: Phase 1 (requirements). Nothing below the MVP scope is built yet.

## Why this exists
NBA fans, including people following betting lines, want live scores and player stats without waiting on slow pages. This project builds that pipeline the way a real company would: planning, HLD, LLD, MVP, QA and deployment.

## Requirements

| Item | Target |
|---|---|
| Audience | NBA fans, including people following betting lines |
| Latency | 10-20 s from play to screen |
| Load | 1M daily active users, 5M at peak |
| Availability | 99% |
| Cost | $0, self-hosted with Docker |

## MVP scope
- Live score
- Teams and team score
- In-game player stats
- "Last updated" time
- Stale-feed banner when data stops arriving

## Out of scope for v1
Standings, career/season stats, injuries, officials.

## Planned architecture
```
NBA data source -> Ingest service -> Postgres
                                       | CDC
                                   Redpanda (Kafka API)
                                       |
                                   ClickHouse -> API -> Web UI
        OpenTelemetry traces/metrics/logs across all services
```

| Layer | Tool |
|---|---|
| Source of truth | PostgreSQL |
| Change data capture | CDC from Postgres (tool to be decided) |
| Streaming | Redpanda |
| Analytics store | ClickHouse |
| Observability | OpenTelemetry |
| Packaging | Docker Compose |

## Phases
1. Requirements and scope (current)
2. High-level design (HLD)
3. Low-level design (LLD)
4. MVP / proof of concept
5. QA and load testing
6. Deployment

## Running locally
Planned: `docker compose up`. Instructions will be added with the MVP.

## Key design questions to answer in the docs
- How do we detect and show a stale feed?
- How do we meet 10-20 s latency end to end?
- How does ClickHouse serve 5M peak users (caching, read replicas, CDN)?
- What happens to data if the source feed drops mid-game?

## License
MIT (planned)
