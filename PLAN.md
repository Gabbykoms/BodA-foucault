# Build Plan

Companion to [init.md](init.md). That file explains *why*; this one is *what to build, in what order, and how we know it's done*.

## 1. Decisions (defaults — change any before Week 1 starts)

| Area | Choice | Why |
|---|---|---|
| App | Document Q&A agent over internal files (PDF/MD/DOCX), answers with citations | Fits pgvector in the architecture; first real target is idea #1's organization |
| App stack | Python 3.12, FastAPI, SQLAlchemy + pgvector, simple HTML UI | Keep the app boring |
| LLM providers | Own thin `LLMProvider` interface with two adapters: **Anthropic SDK** (covers Anthropic API, Bedrock and Vertex via its Bedrock/Vertex clients) and **OpenAI-compatible** (covers Ollama and vLLM) | Two adapters, five backends; shows the abstraction without a framework hiding it |
| Embeddings | One small local embedding model baked into the app image, used on **every** target | No embedding API in air-gap anyway; avoids vector-dimension mismatches between installs |
| CLI | Single Go binary (`foucault`) with `preflight`, `install`, `support-bundle`, `airgap-bundle` | One static binary is easy to carry onto an air-gapped box; no Python runtime needed on the customer host |
| Packaging | One Helm chart, `values-<target>.yaml` per target | As in init.md |
| Auth | oauth2-proxy in front of the app, Keycloak as the stand-in IdP | Mirrors how customers plug in Okta/Azure AD; app just reads identity headers |
| Secrets | External Secrets Operator (AWS SM / GCP SM) online; Sealed Secrets offline | Same chart, different `SecretStore` |
| Air-gap host | k3s in a Lima VM on the Mac (arm64) | Free; k3s auto-imports image tarballs from `/var/lib/rancher/k3s/agent/images/` so no registry is required (Harbor is a stretch goal) |
| Images | Multi-arch (amd64 + arm64) via `docker buildx` | Laptop is arm64, GKE nodes are amd64 |
| Observability | OTel SDK in app → OTel collector → Prometheus/Grafana (online) or file exporter (air-gap, picked up by support-bundle) | |

## 2. Repo layout

```
app/                 FastAPI service (ingest, retrieve, answer, /healthz, /version)
  providers/         anthropic.py, openai_compat.py, base.py
  tests/
cli/                 Go module for the foucault binary
  cmd/ preflight/ supportbundle/ airgap/
deploy/
  helm/foucault/     chart + values-local.yaml, values-airgap.yaml, values-gke.yaml, values-private.yaml
  terraform/gke/     VPC, private GKE, internal LB, Workload Identity, Secret Manager
  lima/              airgap VM definition + firewall rules
  keycloak/          realm export for the demo IdP
eval/                question set + script for hosted vs local quality/latency
docs/                customer install guide (becomes README in Week 4)
Makefile             one entry point for build/test/bundle/deploy
```

## 3. Milestones

### Week 1 — App + chart on k3d with Ollama
- [ ] FastAPI app: upload/ingest docs → chunk → embed → pgvector; `/ask` returns answer + cited chunks
- [ ] `LLMProvider` interface + OpenAI-compatible adapter (Ollama), config via env/values
- [ ] Dockerfile (multi-arch), embedding model downloaded at build time
- [ ] Helm chart: app, pgvector (StatefulSet + PVC), Ollama, OTel collector (stub)
- [ ] `make dev` creates k3d cluster and installs chart
- [ ] Seed corpus (~20–50 docs) + 20 eval questions with expected sources

**Done when:** fresh clone → `make dev` → ask a question in the browser and get a cited answer, no cloud accounts involved.

### Week 2 — Air-gap + preflight
- [ ] `foucault airgap-bundle`: `docker save` all images + Ollama model weights + chart + CLI → one tarball with checksums
- [ ] Lima VM with k3s; host firewall drops **and logs** all egress; K8s NetworkPolicy default-deny egress in namespace
- [ ] `foucault install --airgap bundle.tar.gz`: places images for k3s auto-import, loads model weights into a PVC, runs Helm
- [ ] `foucault preflight`: DNS resolution, egress/proxy reachability (or confirms *no* egress in airgap mode), StorageClass + free disk, CA/TLS cert validity, CPU/RAM, GPU presence, K8s version, required images present. Each check prints pass/fail + a fix-it message
- [ ] Break-it list: ≥10 deliberate misconfigs (no StorageClass, wrong proxy, expired cert, missing image, too little RAM, …) with a script that runs preflight against each

**Done when:** install in the VM with egress blocked works end to end, firewall log shows 0 outbound attempts, preflight catches N/10 deliberate breaks (record N).

### Week 3 — GKE + providers + Keycloak
- [ ] Terraform: VPC, private GKE cluster (no public endpoint), Cloud NAT or proxy for egress, internal LB, Workload Identity, Secret Manager
- [ ] `values-gke.yaml` (public-ish managed) and `values-private.yaml` (internal LB, private access only)
- [ ] Anthropic adapter; switch Anthropic API ↔ Vertex by changing values only, no rebuild
- [ ] External Secrets Operator pulling API keys from GCP Secret Manager
- [ ] Keycloak + oauth2-proxy; app shows logged-in user, rejects unauthenticated requests
- [ ] (Stretch) Bedrock + EKS values file, tested if AWS credits allow

**Done when:** `terraform apply && foucault install -f values-gke.yaml` works from nothing; provider switch is a one-line change; login goes through Keycloak.

### Week 4 — Observability, support bundle, docs, numbers
- [ ] OTel traces/metrics: request latency, LLM latency + tokens, retrieval hits; Grafana dashboard JSON in chart
- [ ] `foucault support-bundle`: pod logs, events, describe output, Helm values, versions, preflight results, OTel file export → tarball; redacts secrets/tokens/keys by key name **and** value patterns; ships a redaction test
- [ ] `eval/`: run the question set against local model vs hosted model; record accuracy and p50/p95 latency
- [ ] Time each install target from nothing with a script; record results
- [ ] Customer install guide as README: prerequisites, preflight, install per target, troubleshooting, how to send a support bundle

**Done when:** every number in §4 is filled in and reproducible from a script.

## 4. Measurements (fill in as we go)

| Metric | How | Result |
|---|---|---|
| Time to working install — k3d | `scripts/time-install.sh local` | |
| Time to working install — air-gap VM | `scripts/time-install.sh airgap` | |
| Time to working install — GKE | `scripts/time-install.sh gke` (incl. Terraform) | |
| Outbound connections during air-gap install + use | firewall drop log + NetworkPolicy, count = 0 | |
| Misconfigs caught by preflight | `scripts/break-it.sh` | /10 |
| Answer accuracy, local vs hosted | `eval/run.py` | |
| p50/p95 latency, local vs hosted | `eval/run.py` | |
| Secrets leaked in support bundle | redaction test with planted secrets, count = 0 | |

## 5. Risks

- **CPU-only local model is slow/weak on the Mac.** Containers can't use Metal. Use a small model (~3B) and report the quality gap honestly. That gap is itself one of the measurements.
- **GKE cost.** Use a small Autopilot or single-node cluster; `terraform destroy` after every session; set a billing alert.
- **Air-gap leaks you don't notice** (pip at runtime, model auto-download, telemetry, NTP/DNS). Run the firewall log from day one of Week 2 so they show up immediately.
- **Scope creep in the app.** No chat history, no multi-tenant, no fancy UI until Week 4 is done.

## 6. Out of scope (unless time is left)
Harbor registry, EKS/Bedrock, Azure, vLLM on GPU, Helm operator/Replicated-style admin console.
