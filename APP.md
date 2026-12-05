# Demo App

Companion to [PLAN.md](PLAN.md). The app is a stand-in workload: a reviewer should understand it in 30 seconds and then look at the deployment work. Everything in it exists to exercise some part of that work.

## What it does

Load a folder of documents, ask a question, get an answer that cites which documents it came from.

## Pieces

| Piece | Minimal version | What it shows in the deployment demo |
|---|---|---|
| FastAPI service | `POST /ask`, `POST /ingest` (reads a mounted folder), `GET /` (one bare HTML page) | Something to install and smoke-test after `install` |
| pgvector | One Postgres StatefulSet with a PVC; tables created on startup | Stateful storage → preflight checks for a StorageClass and free disk |
| Embeddings | Small local model (fastembed) baked into the image | Works offline; no extra API for air-gap |
| `LLMProvider` | One interface, two adapters: Anthropic SDK (API/Bedrock/Vertex) and OpenAI-compatible (Ollama/vLLM) | Switching provider means changing one value |
| Config | Environment variables only; fails at startup with a clear message | Values files per target; mistakes caught early |
| Auth | Reads the user from oauth2-proxy headers; off in local mode | Plugs into the customer's identity provider |
| `/healthz`, `/readyz`, `/version` | Readiness checks the DB and the LLM | Install waits on readiness; support bundle captures versions |
| OTel | A few spans (retrieve, llm) and token counts | Dashboards online; file export offline |
| Demo docs | ~10–20 public-domain PDFs + ~15 questions | Same data on every target; feeds the local vs hosted comparison |

## Left out on purpose

Streaming, hybrid search, upload UI, migrations tooling, chat history, a real UI. Each can be added later if there's spare time; none of them helps show off the deployment.

## Size

About 500 lines of Python, roughly 3–4 days of Week 1, leaving the rest of the week for the Helm chart and k3d.

## Open questions

- **Ingest:** folder-only for now (mounted volume or Helm Job). Add upload only if needed.
- **Slow local model:** with no streaming, a CPU 3B model may take 20–60 s per answer behind a spinner. Revisit if it hurts the demo.
