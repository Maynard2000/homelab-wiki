# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson AGX Orin (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson Orin NX handles lightweight triage, routing, and auxiliary services. This avoids [VRAM](/glossary#vram) contention and lets each node specialize.

| Tier | Role | Model | Node |
|------|------|-------|------|
| Tier-0 | Fast triage & routing | Qwen2.5-3B-Instruct | `orin-nano` (`192.168.1.41`) |
| Tier-1 | Fast tactician | Qwen2.5-Coder-7B | `maynard-Z170N-Gaming-5` (`192.168.1.40`) |
| Tier-2 | Deep strategist | Qwen4-35B-A3B | `agx-orin` (`192.168.1.42`) |

The control plane — `lab-runner` — runs on `ai-master` (`192.168.1.20`, Intel i5-8500T, 15 GB RAM, no GPU) and orchestrates:

- **Capability gating** (`capability_gate.py`): determines whether a request needs escalation beyond Tier-0.
- **Router triage** (`router_triage.py`): classifies incoming prompts and dispatches to the correct inference backend.
- **History budget** (`history_budget.py`): manages context window allocation across tiers.
- **RAG pipeline** (`raphael-rag` on `agx-orin` port 8002): retrieves relevant context from a Qdrant vector store (port 6333 on `agx-orin`).

## Configuration & Components

All model paths, host addresses, and port assignments are centralized in `config.py` (with a `.env` file for secrets and overrides). Key variables:

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home:8080/v1` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The infrastructure profile (`profile_infra.yaml`) declares each node's roles, services, and hardware specs using a `defined` / `detected` / `future` state model. This lets the system distinguish operator-authored intent from machine-observed reality and planned-but-unbuilt work. Drift is computed by comparing `defined` against `detected`.

### Node Hardware Summary

| Node | Hardware | RAM | GPU |
|------|----------|-----|-----|
| `ai-master` (`192.168.1.20`) | Intel i5-8500T | 15 GB | none |
| `orin-nano` (`192.168.1.41`) | Jetson Orin NX | 15.3 GB | Orin (nvgpu) |
| `maynard-Z170N-Gaming-5` (`192.168.1.40`) | Intel i7-6700K | 15.1 GB | GTX 1080 Ti |
| `agx-orin` (`192.168.1.42`) | Jetson AGX Orin | 30 GB | Orin (nvgpu) |

### Auxiliary Services on `orin-nano`

Beyond Tier-0 inference, `orin-nano` hosts several supporting services:

- **[STT](/glossary#stt)** (speech-to-text) on port 8001
- **[TTS](/glossary#tts)** (text-to-speech) on port 8880
- **Mapper** (network mapper) on port 8003
- **Router** ([Tier-0](/glossary#tier-0) triage endpoint) on port 8085

### Auxiliary Services on `agx-orin`

- **[Qdrant](/glossary#qdrant)** vector store on port 6333
- **Raphael-RAG** retrieval [API](/glossary#api) on port 8002
- **llama-server** (Tier-2 inference) on port 8080

## Deployment & Wiring

### Ports & Endpoints

| Service | Host | Port | Unit |
|---------|------|------|------|
| llama-server (Tier-2) | `agx-orin` | 8080 | `llama-server.service` |
| raphael-rag | `agx-orin` | 8002 | `raphael-rag.service` |
| qdrant | `agx-orin` | 6333 | `qdrant.service` |
| llama-server (Tier-1) | `maynard-Z170N-Gaming-5` | 8080 | `llama-server.service` |
| Router (Tier-0) | `orin-nano` | 8085 | — |

All three inference nodes run `llama-server` as a systemd unit. The `profile_infra.yaml` declares each service as `enabled` and the detected state confirms all are `running` with the expected models loaded.

### Control Plane Wiring

The `lab-runner` on `ai-master` connects outward to all three tiers:

1. Requests enter via `web.py` / `runner.py` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 suffices.
3. `router_triage.py` classifies and dispatches to the appropriate `*_LLM_URL`.
4. `history_budget.py` trims context to fit the target tier's window.
5. RAG context is fetched from `RAG_URL` (`agx-orin:8002`) before dispatch.

The `config.py` also supports `EXTRA_LLM_NODES` — a JSON-encoded environment variable for adding additional inference endpoints at runtime without code changes.

### Infrastructure as Code

The `homelab-iac` repository maintains `inventory.json` (machine-discovered node state) and `profile_infra.yaml` (operator-declared intent). The wiki planner (`_wiki_planner.py`) watches key files (`config.py`, `profile_infra.yaml`, `router_triage.py`) and triggers documentation updates when architecture-relevant changes land.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU chip. Limited and separate from system RAM; the bottleneck that forces the 3-tier split. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt so the LLM has up-to-date context. |
| **GGUF

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:10 PM EST.*
