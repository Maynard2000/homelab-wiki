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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file at the project root. Key environment variables:

| Variable | Default / Value | Purpose |
|----------|----------------|---------|
| `ORIN_MODEL` | Qwen4-35B-A3B GGUF path | Tier-2 model file |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | Qwen2.5-3B GGUF path | Tier-0 model file |
| `ROUTER_URL` | `orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `z170n.home` | Tier-1 inference |
| `RAG_URL` | `agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its services include `llama-server` (port 8080), `raphael-rag` (port 8002), and `qdrant` (port 6333). The `maynard-Z170N-Gaming-5` node is defined as `tier-1-fast-tactician` with a bare-metal `llama-server` on port 8080 running `qwen2.5-coder-7b`.

An `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional inference endpoints (each requiring `id` and `url` keys), parsed by `get_extra_llm_nodes()` in `config.py`. This allows dynamic scaling without code changes.

## Deployment & Wiring

### Ports & Services

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `orin-nano` | router | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | mapper | 8003 | — |
| `maynard-Z170N` | llama-server | 8080 | — |

All GPU nodes run **systemd** services. The `profile_infra.yaml` tracks each service's `state` (enabled/disabled) and `drift` (whether detected reality matches defined intent). Currently `agx-orin` shows drift: defined as `active` but detected as `unreachable` (last seen 2026-12-11).

### Control Plane Flow

1. A request arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` assesses complexity — simple queries stay on Tier-0 (`orin-nano` router at port 8085).
3. `router_triage.py` classifies the prompt and escalates to Tier-1 (`z170n.home:8080`) for coding tasks or Tier-2 (`agx-orin.home:8080`) for deep reasoning.
4. `history_budget.py` trims conversation context to fit the target tier's window.
5. RAG context is fetched from `raphael-rag` (port 8002) backed by Qdrant (port 6333) on `agx-orin`.

### Infrastructure as Code

The `homelab-iac` repository maintains `inventory.json` (auto-discovered node metadata) and `profile_infra.yaml` (operator-defined intent). The wiki planner (`_wiki_planner.py`) watches key files — `config.py`, `profile_infra.yaml`, `router_triage.py` — and triggers RAG-backed wiki updates when changes are detected. Playbooks reference `profile_infra.yaml` as the source of truth for service deployment and role assignment across nodes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU chip. The primary constraint for model size. |
| **GGUF** | A file format for quantized large language models used by llama.cpp. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before inference to ground responses. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG. |
| **llama-server** | The HTTP server from llama.cpp that hosts a GGUF model and exposes an OpenAI-compatible API. |
| **Tier-0 / Tier-1 / Tier-2** | Layers of the architecture: Tier-0 is lightweight triage, Tier-1 is mid-range coding, Tier-2 is deep reasoning. |
| **Control plane** | The orchestration layer (`lab-runner`) that routes requests to the appropriate tier. |
| **Drift** | A mismatch between defined intent (in YAML) and detected reality (on the node). |
| **Unified memory** | Memory shared between CPU and GPU on Jetson boards — the full 30

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:57 PM EST.*
