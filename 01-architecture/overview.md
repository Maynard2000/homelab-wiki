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

The `profile_infra.yaml` in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its detected status currently shows `unreachable` (drift: present). The `maynard-Z170N-Gaming-5` node is fully aligned — defined and detected both show `tier-1-fast-tactician` with `qwen2.5-coder-7b` loaded on port 8080.

An `EXTRA_LLM_NODES` env var accepts a JSON array of additional inference endpoints (`id` + `url`), parsed by `get_extra_llm_nodes()` in `config.py`, allowing dynamic scaling without code changes.

## Deployment & Wiring

### Service Ports

Each GPU node runs `llama-server` (or equivalent) as a systemd unit. The port map:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `maynard-Z170N` | llama-server | 8080 | `llama-server.service` |
| `orin-nano` | router | 8085 | (router service) |
| `orin-nano` | STT | 8001 | (speech-to-text) |
| `orin-nano` | TTS | 8880 | (text-to-speech) |
| `orin-nano` | mapper | 8003 | (network mapper) |

### Systemd & Init

All three GPU nodes use **systemd** as their init system. The `orin-nano` and `agx-orin` run Ubuntu 22.04.5 LTS (aarch64); `maynard-Z170N-Gaming-5` runs Ubuntu 26.04.1 LTS (x86_64). Services are declared `enabled` in `profile_infra.yaml`, meaning they start on boot.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates complexity — simple queries stay on Tier-0 (`orin-nano`).
3. `router_triage.py` classifies the task; coding requests escalate to Tier-1 (`maynard-Z170N`), deep reasoning to Tier-2 (`agx-orin`).
4. `history_budget.py` trims conversation context to fit the target model's window.
5. For knowledge-grounded answers, `raphael-rag` on `agx-orin:8002` queries Qdrant (`:6333`) and injects retrieved chunks into the prompt.

### Infrastructure as Code

The `homelab-iac` repo maintains `inventory.json` (auto-discovered node state) and `profile_infra.yaml` (operator-authored intent). The wiki planner (`_wiki_planner.py`) watches key files — `config.py`, `profile_infra.yaml`, `router_triage.py` — and triggers RAG-backed wiki updates when they change, keeping documentation in sync with live infrastructure.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU chip. Limited and separate from system RAM; the bottleneck that forces this 3-tier split. |
| **GGUF** | A file format for storing quantized (compressed) language models, used by `llama-server` and similar runtimes. |
| **Qdrant** | An open-source vector database that stores embeddings for semantic search — the backbone of the RAG pipeline. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the prompt before the LLM generates an answer. |
| **Triage** | Quickly classifying a request by complexity to decide which tier (and model) should handle it. |
| **Control plane** | The orchestration layer (`lab-runner`) that routes, gates, and budgets requests — it does not run inference itself. |
| **Drift** | A mismatch between the operator's *defined* intent (in YAML) and the *detected

---
*Curated by Raphael from Git + RAG on 2026-12-17 07:15 AM EST.*
