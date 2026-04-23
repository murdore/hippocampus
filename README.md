# Hippocampus

**A memory system for AI agents and applications.**

Hippocampus provides persistent, intelligent memory for AI-powered applications. It is available as two independent packages — a self-hosted **Server** with hybrid search, temporal facts, and associative linking, and an embedded **SDK** with LLM-powered condensed key-value memory. Use them together or independently depending on your architecture.

## Overview

Modern AI agents need memory that goes beyond simple key-value storage. Hippocampus solves this with two complementary approaches:

- **Server (`@juspay/hippocampus-server`)** — A self-hosted backend engine (Express + TypeScript) that stores memories as "engrams," supports hybrid search combining vector similarity, BM25 keyword matching, recency, and signal boosting, and tracks temporal facts ("chronicles") that change over time.
- **SDK (`@juspay/hippocampus`)** — An embedded memory library that maintains a condensed, per-user memory summary using LLM-powered condensation. No server required — storage is pluggable (SQLite, Redis, S3, or custom callbacks).

These are **independent packages**. The SDK does not call the server — it is a standalone embedded memory engine that uses `@juspay/neurolink` for LLM condensation.

## Features

### Server

- **Hybrid Search** — Combines vector similarity, BM25 keyword matching, recency, and signal boosting for accurate recall
- **Temporal Facts** — Track facts that change over time with automatic expiration and time-travel queries
- **Associative Memory** — Synapses link related memories for contextual recall
- **Multi-tenant** — Owner-based isolation for multiple users or agents
- **Pluggable Embeddings** — Native (zero deps), OpenAI, or Ollama
- **Dual Database Support** — PostgreSQL + pgvector for production, SQLite for development
- **Docker Ready** — Containerized deployment with a single command

### SDK

- **LLM-Powered Condensation** — Automatically merges old memory with new content into a tight summary
- **Pluggable Storage** — SQLite, Redis, S3, or custom callbacks
- **Per-Call Overrides** — Different condensation prompts and word limits for different memory scopes
- **Error Resilient** — Designed to never crash the host application; all public methods catch errors and return safe defaults
- **NeuroLink Integration** — Works seamlessly with `@juspay/neurolink` for automatic memory management during LLM calls

## Packages

| Package | npm | Description |
|---------|-----|-------------|
| [server](./server) | `@juspay/hippocampus-server` | Self-hosted memory engine with hybrid search, temporal facts, and associative linking |
| [sdk](./sdk) | `@juspay/hippocampus` | Embedded memory SDK — LLM-powered condensed key-value memory |

## Installation

### Prerequisites

- **Node.js** >= 18
- **pnpm** (recommended package manager)

### Server

```bash
cd server
pnpm install
```

### SDK

```bash
pnpm add @juspay/hippocampus
```

Peer dependencies:

```bash
# Required — LLM provider for memory condensation
pnpm add @juspay/neurolink

# Optional — only if using SQLite storage
pnpm add better-sqlite3
```

## Usage

### Server — Quick Start

```bash
cd server
pnpm install
pnpm run dev
```

Server starts at `http://localhost:4477`. Data stored in `./data/hippocampus.sqlite`.

```bash
curl http://localhost:4477/api/health
# {"status":"ok","database":"sqlite","timestamp":"..."}
```

#### PostgreSQL + pgvector

```bash
export HC_PG_HOST=localhost
export HC_PG_PORT=5432
export HC_PG_USER=postgres
export HC_PG_PASSWORD=yourpassword
export HC_PG_DATABASE=hippocampus

pnpm run dev
```

#### REST API Examples

```bash
# Store a memory
curl -X POST http://localhost:4477/api/engrams \
  -H "Content-Type: application/json" \
  -d '{"ownerId": "user-123", "content": "I prefer dark mode", "tags": ["preference"]}'

# Search memories
curl -X POST http://localhost:4477/api/engrams/search \
  -H "Content-Type: application/json" \
  -d '{"ownerId": "user-123", "query": "what theme do I use", "limit": 5}'

# Record a temporal fact
curl -X POST http://localhost:4477/api/chronicles \
  -H "Content-Type: application/json" \
  -d '{"ownerId": "user-123", "entity": "user-123", "attribute": "phone", "value": "iPhone 16 Pro"}'
```

#### API Endpoints

| Group | Endpoints | Description |
|-------|-----------|-------------|
| **Engrams** | `POST/GET/PATCH/DELETE /api/engrams`, `POST /api/engrams/search` | Memory storage and hybrid search |
| **Chronicles** | `POST/GET /api/chronicles`, `GET /api/chronicles/current`, `GET /api/chronicles/timeline` | Temporal facts with time-travel |
| **Nexuses** | `POST /api/nexuses` | Chronicle relationships |
| **System** | `GET /api/health`, `GET /api/status`, `POST /api/decay/run` | Health, stats, and maintenance |

#### Search Algorithm

```
finalScore = (0.30 x vectorScore)      // semantic similarity
           + (0.30 x keywordScore)     // BM25 keyword match
           + (0.10 x recencyBoost)     // recent access bonus
           + (0.15 x signalBoost)      // importance score
           + (0.15 x synapseBoost)     // associative connections
```

#### Docker

```bash
cd server
docker build -t hippocampus .
docker run -p 4477:4477 hippocampus
```

### SDK — Quick Start

```typescript
import { Hippocampus } from '@juspay/hippocampus';

const memory = new Hippocampus({
  storage: { type: 'sqlite' },
  neurolink: { provider: 'google-ai', model: 'gemini-2.5-flash' },
  maxWords: 50,
});

// Add memory — LLM condenses old + new automatically
await memory.add('user-123', 'User: My name is Alice\nAssistant: Nice to meet you!');

// Retrieve
const summary = await memory.get('user-123');
// => "User's name is Alice."

// Per-call prompt override for different memory scopes
await memory.add('org-acme', conversation, {
  prompt: 'Extract only compliance policies...\n{{OLD_MEMORY}}\n{{NEW_CONTENT}}',
  maxWords: 100,
});

await memory.close();
```

See [sdk/README.md](./sdk/README.md) for full documentation including storage backends, API reference, and NeuroLink integration.

## Configuration

### Server Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `HC_PORT` | `4477` | Server port |
| `HC_HOST` | `0.0.0.0` | Server host |
| `HC_API_KEY` | (none) | API key for authentication |
| `HC_PG_HOST` | (none) | PostgreSQL host (enables Postgres mode) |
| `HC_PG_DATABASE` | `hippocampus` | PostgreSQL database name |
| `HC_SQLITE_PATH` | `./data/hippocampus.sqlite` | SQLite file path |
| `HC_EMBEDDER_PROVIDER` | `native` | Embedding provider: `native`, `openai`, `ollama` |
| `HC_LOG_LEVEL` | `off` | Log levels: `debug`, `info`, `warn`, `error` or `off` |

### SDK Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `HC_LOG_LEVEL` | `off` | Logging level: `debug`, `info`, `warn`, `error`, or `off` |
| `HC_CONDENSATION_PROMPT` | (built-in) | Default condensation prompt (overridden by config `prompt`) |

## Project Structure

```
hippocampus/
├── server/                  # Self-hosted memory engine
│   ├── src/
│   │   ├── api/             # Controllers, middleware, routes
│   │   ├── db/              # Postgres + SQLite stores
│   │   ├── providers/       # Embedding providers
│   │   ├── retrieval/       # Search pipeline, BM25
│   │   ├── services/        # Business logic
│   │   ├── schemas/         # Zod validation
│   │   └── types/           # TypeScript interfaces
│   ├── tests/
│   └── docs/
│
├── sdk/                     # Embedded memory SDK (@juspay/hippocampus)
│   ├── src/
│   │   ├── client.ts        # Hippocampus class
│   │   ├── types.ts         # Type definitions
│   │   ├── errors.ts        # HippocampusError
│   │   ├── logger.ts        # Configurable logger
│   │   └── storage/         # Storage backends (SQLite, Redis, S3, Custom)
│   └── package.json
│
└── README.md
```

## Testing

```bash
cd server
pnpm test              # all tests
pnpm run test:api      # API integration tests
pnpm run test:temporal # Chronicle/temporal tests
```

## Contributing

Contributions are welcome! Here's how to get started:

1. **Fork** the repository
2. **Create a feature branch** from `main`:
   ```bash
   git checkout -b feat/your-feature main
   ```
3. **Install dependencies**:
   ```bash
   cd server && pnpm install
   cd ../sdk && pnpm install
   ```
4. **Make your changes** — follow the existing code style (TypeScript strict mode, ESM imports with `.js` extensions, 2-space indentation)
5. **Run lint and tests** before committing:
   ```bash
   cd server && pnpm test
   cd ../sdk && pnpm run lint && pnpm run format:check
   ```
6. **Commit** using [Conventional Commits](https://www.conventionalcommits.org/):
   ```
   feat(server): add new search filter
   fix(sdk): handle null storage response
   ```
7. **Open a Pull Request** against `main`

## License

MIT

---

<sub>Documentation updated by TARA (AI Assistant)</sub>
