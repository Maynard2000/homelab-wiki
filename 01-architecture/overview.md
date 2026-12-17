# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson AGX Orin (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson Orin NX handles lightweight triage and routing. This avoids VRAM contention and lets each node specialize.

| Tier | Role | Model | Node |
|------|------|-------|------|
| Tier-0 | Fast triage | Qwen2.5-3B-Instruct | `orin-nano` (`192.168.1.41`) |
| Tier-1 | Fast tactician | Qwen2.5-Coder-7B | `maynard-Z170N-Gaming-5` (`192.168.1.40`) |
| Tier-2 | Deep strategist | Qwen4-35B-A3B | `agx-orin` (`192.168.1.42`) |

The control plane — `lab-runner` — runs on `ai-master` (`192.168.1.20`, Intel i5-8500T, 15 GB RAM, no GPU) and orchestrates:

- **Capability gating** (`capability_gate.py`): determines whether a request needs escalation beyond Tier-0.
- **Router triage** (`router_triage.py`): classifies incoming prompts and dispatches to the correct inference backend.
- **History budget** (`history_budget.py`): manages context window allocation across tiers.
- **RAG pipeline** (`raphael-rag` on `agx-orin` port 8002): retrieves relevant context from a Qdrant vector store (port 6333 on `agx-orin`).

## Configuration & Components

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file via `python-dotenv`. Key environment variables:

| Variable | Default / Value | Purpose |
|----------|-----------------|---------|
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` | Tier-2 GGUF path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M` | Tier-0 GGUF path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` in `homelab-iac` declares each node's **defined roles**, **services**, and **loaded models**, enabling drift detection between intent and reality. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its status block records the loaded model as `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on port 8080.

An `EXTRA_LLM_NODES` env var (JSON array) allows dynamic addition of inference backends without code changes — each entry needs an `id` and `url` key.

## Deployment & Wiring

### Service Ports

Each inference node runs `llama-server` as a systemd unit. The full port map:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `orin-nano` | router | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | mapper | 8003 | — |
| `maynard-Z170N` | llama-server | 8080 | `llama-server.service` |

### Systemd & Init

All three GPU nodes use **systemd** as their init system. The `profile_infra.yaml` tracks each service's `state` (enabled/disabled) and `drift` status. Currently `agx-orin` shows drift (`defined: active`, `detected: unreachable`), meaning the node is offline but should be running.

### Playbooks & IaC

The `homelab-iac` repository uses `profile_infra.yaml` as the authoritative intent document. The `inventory.json` is auto-discovered and refreshed. State semantics follow a three-way model:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

The wiki planner (`_wiki_planner.py`) references specific source files for each architecture topic, watching `config.py`, `router_triage.py`, and `profile_infra.yaml` for changes that would trigger documentation updates.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates complexity — simple queries stay at Tier-0.
3. `router_triage.py` classifies the task and selects the target tier.
4. `history_budget.py` allocates context window space.
5. The request is dispatched to the appropriate `llama-server` endpoint.
6. For knowledge-heavy tasks, `raphael-rag` queries Qdrant for relevant context before inference.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU chip. The primary constraint for model size. |
| **GGUF** | A file format for quantized LLM weights used by llama.cpp. |
| **llama-server** | The HTTP server from llama.cpp that hosts a GGUF model and exposes an OpenAI-compatible API. |
| **Qdrant** | An open-source vector database used for RAG retrieval. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before inference to ground responses. |
| **Tier-0/1/2** | Layers of the architecture ordered by model size and task complexity. Tier-0 is fastest/smallest; Tier-2 is slowest/largest. |
| **Asymmetric** | Each tier uses different hardware and model sizes, unlike symmetric clusters where all nodes are identical. |
| **Drift** | The difference between defined intent (`profile_infra.yaml`) and detected reality (live probe results). |
| **IaC** | Infrastructure as Code — declaring desired system state in version-controlled files rather than manual setup. |
| **Unified memory** | Memory shared between CPU and GPU on Jetson boards (no separate VRAM pool). |
| **IQ4_XS** | A

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:39 PM EST.*
