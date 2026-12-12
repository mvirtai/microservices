# microservices

Shared monorepo (`github.com/mvirtai/microservices`) hosting independent Go microservices under `services/`.

## Repository Model

This repository follows a multi-module monorepo structure:

- Each service lives under `services/<service-name>/` with its own `go.mod`, contracts, migrations, and test suite.
- Shared tooling, CI conventions, and documentation standards stay consistent across services while keeping each Go module independently buildable and deployable.

## Services

| Service | Path | Description |
| --- | --- | --- |
| `chord-etl` | `services/chord-etl/` | Chord/lyric extraction, canonical ChordPro alignment, and Neon PostgreSQL ingestion service using hexagonal architecture. |

## `services/chord-etl` Layout

```text
services/chord-etl/
├── api/                         # OpenAPI contracts
├── cmd/chord-etl/               # Binary entrypoint (CLI + HTTP server)
├── docs/adr/                    # Architecture Decision Records
├── internal/
│   ├── adapters/
│   │   ├── inbound/
│   │   │   ├── cli/             # CLI commands (extract, ingest, serve)
│   │   │   └── httpapi/         # net/http ServeMux handlers
│   │   └── outbound/
│   │       ├── fetcher/         # SSRF-safe HTTP fetcher
│   │       ├── htmlparse/       # HTML content extractor
│   │       └── postgres/        # Neon PostgreSQL (pgx/v5) repository
│   ├── app/                     # ETL pipeline orchestration and logging
│   ├── domain/                  # Pure Go AST, aligner, ChordPro, hashing, sentinel errors
│   └── ports/                   # Hexagonal port interfaces
├── migrations/                  # Embedded SQL migrations
├── schemas/                     # JSON Schemas (SongAST v1)
├── testdata/golden/             # Golden corpus fixtures
└── go.mod
```

## Local Toolchain Requirements

- Go `1.26+`
- `golangci-lint`
- `govulncheck`
- `task` ([go-task](https://taskfile.dev))
