# Hippocampus

A memory system for AI agents and applications, providing persistent, intelligent memory that helps AI remember context across conversations. Available as two independent packages — a self-hosted memory server and an embedded SDK.

## Packages

| Package | npm | Description |
|---------|-----|-------------|
| [server](./server) | `@juspay/hippocampus-server` | Self-hosted memory engine with hybrid search, temporal facts, and associative linking |
| [sdk](./sdk) | `@juspay/hippocampus` | Embedded memory SDK — LLM-powered condensed key-value memory |

These are **independent packages**. The SDK does not call the server — it is a standalone embedded memory engine that uses `@juspay/neurolink` for LLM condensation.

---

## Features

- **Hybrid Search** — Combines vector similarity, BM25 keyword matching, recency, and signal boosting for accurate memory retrieval
- **Temporal Facts** — Track facts that change over time with automatic expiration and time-travel queries
- **Associative Memory** — Synapses link related memories for contextual recall
- **LLM-Powered Condensation** — Automatically condenses conversation history into compact, meaningful summaries via the SDK
- **Multi-tenant** — Owner-based isolation for multiple users or agents
- **Pluggable Storage** — SQLite, Redis, S3, or custom backends for the SDK; PostgreSQL + pgvector or SQLite for the server
- **Pluggable Embeddings** — Native (zero deps), OpenAI, or Ollama embedding providers
- **Docker Support** — Containerized deployment for the server

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) >= 18
- [pnpm](https://pnpm.io/) (recommended package manager)
- **For the server (optional):** PostgreSQL with [pgvector](https://github.com/pgvector/pgvector) extension for production use (SQLite works out of the box for development)
- **For the SDK:** An LLM provider supported by [`@juspay/neurolink`](https://www.npmjs.com/package/@juspay/neurolink) (e.g., Google AI, OpenAI)

### Installation

**Clone the repository:**

```bash
git clone https://github.com/juspay/hippocampus.git
cd hippocampus
```

**Server:**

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

**SDK (as a dependency in your project):**

```bash
pnpm add @juspay/hippocampus
```

---

## Usage

### Server

#### REST API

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

#### PostgreSQL + pgvector

```bash
export HC_PG_HOST=localhost
export HC_PG_PORT=5432
export HC_PG_USER=postgres
export HC_PG_PASSWORD=yourpassword
export HC_PG_DATABASE=hippocampus

pnpm run dev
```

#### Server Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `HC_PORT` | `4477` | Server port |
| `HC_HOST` | `0.0.0.0` | Server host |
| `HC_API_KEY` | (none) | API key for authentication |
| `HC_PG_HOST` | (none) | PostgreSQL host (enables Postgres mode) |
| `HC_PG_DATABASE` | `hippocampus` | PostgreSQL database name |
| `HC_SQLITE_PATH` | `./data/hippocampus.sqlite` | SQLite file path |
| `HC_EMBEDDER_PROVIDER` | `native` | Embedding provider: `native`, `openai`, `ollama` |
| `HC_LOG_LEVEL` | `off` | Log levels: `debug,info,warn,error` or `off` |

#### Docker

```bash
cd server
docker build -t hippocampus .
docker run -p 4477:4477 hippocampus
```

### SDK

An embedded memory SDK (`@juspay/hippocampus`) that maintains a condensed, per-user memory summary using LLM-powered condensation. No server required — storage is pluggable (SQLite, Redis, S3, or custom).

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

---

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

1. Fork the repository
2. Create a feature branch (`git checkout -b feat/my-feature`)
3. Make your changes
4. Run the linter and formatter (SDK):
   ```bash
   cd sdk
   pnpm run lint:fix
   pnpm run format
   ```
5. Run the tests (server):
   ```bash
   cd server
   pnpm test
   ```
6. Commit your changes using [conventional commits](https://www.conventionalcommits.org/) (e.g., `feat: add new storage backend`, `fix: correct search scoring`)
7. Push to your fork and open a pull request

Please ensure your code follows the existing style and passes all checks before submitting.

## License

MIT
