# The Rust implementation of Gridscape

Standalone stateful canvas API implementation of Gridscape. It owns the node model, layout, versioning, tree structure, and deletion cascades. Built with axum and reqwest.

## Prerequisites

- Rust 1.75+ (stable)

## Run

```bash
cargo run
```

The server listens on `http://localhost:3000` by default.

## Configuration

Copy `.env.example` to `.env` and provide an API key.

| Variable | Default | Purpose |
|---|---|---|
| `AI_PROVIDER` | `openrouter` | `openrouter` or `openai` |
| `OPENROUTER_API_KEY` | — | OpenRouter API key |
| `OPENROUTER_MODEL` | `openai/gpt-oss-20b` | OpenRouter model id |
| `OPENAI_API_KEY` | — | OpenAI API key |
| `OPENAI_MODEL` | `gpt-4o-mini` | OpenAI model id |
| `PORT` | `3000` | Listening port |

## API

| Method | Endpoint | Body | Returns |
|---|---|---|---|
| `POST` | `/api/canvas` | — | `{ canvasId }` |
| `GET` | `/api/canvas/:id/nodes` | — | `{ nodes }` |
| `POST` | `/api/canvas/:id/generate` | `{ prompt, parentId? }` | `{ node }` |
| `POST` | `/api/canvas/:id/nodes/:nid/regenerate` | — | `{ node }` |
| `DELETE` | `/api/canvas/:id/nodes/:nid` | — | `{ deletedIds }` |
| `PUT` | `/api/canvas/:id/nodes/:nid/version` | `{ versionIndex }` | `{ node }` |
| `PUT` | `/api/canvas/:id/nodes/:nid/position` | `{ x, y }` | `{ node }` |
| `PUT` | `/api/canvas/:id/nodes/:nid/measure` | `{ height }` | `{ ok: true }` |
| `GET` | `/api/frontend-spec` | — | Complete visual behavior contract |

The local `contracts/` directory contains the node schema, parser fixtures, and visual behavior contract. This project is self-contained.
