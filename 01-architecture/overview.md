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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file at the repo root via `python-dotenv`. Key variables:

| Variable | Default / Value | Purpose |
|----------|----------------|---------|
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://192.168.1.103:8080/v1` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `get_extra_llm_nodes()` helper reads `EXTRA_LLM_NODES` (a JSON array of `{id, url}` objects) to register additional inference backends at runtime without editing config.

Infrastructure intent is declared in `profile_infra.yaml`, which references `inventory.json` as its source of truth. Each node's roles (e.g., `tier-2-deep-strategist`, `tier-1-fast-tactician`) and services (name, port, systemd unit, state) are defined there. The profile tracks **drift** between defined intent and detected reality — for example, `agx-orin` currently shows drift because its defined state is `active` but detected state is `unreachable`.

## Deployment & Wiring

### Ports & Services

Each GPU node runs `llama-server` as a systemd unit. The RAG stack on `agx-orin` adds two more services:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | llama-server (router) | 8085 | llama-server.service |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server | 8080 | llama-server.service |
| `agx-orin` | llama-server | 8080 | llama-server.service |
| `agx-orin` | raphael-rag | 8002 | raphael-rag.service |
| `agx-orin` | Qdrant | 6333 | qdrant.service |

All inference endpoints expose an OpenAI-compatible `/v1/chat/completions` API, allowing `lab-runner` to treat each tier identically via the `openai` Python client.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it alone.
3. If escalation is needed, `router_triage.py` classifies complexity and selects Tier-1 or Tier-2.
4. `history_budget.py` trims conversation history to fit the target model's context window.
5. The RAG pipeline (`raphael-rag` → Qdrant) injects relevant context before dispatch.
6. The response streams back through `lab-runner` to the caller.

### Infrastructure as Code

`profile_infra.yaml` serves as the declarative source of truth for node roles and services. It uses `${INVENTORY.*}` variable interpolation from `inventory.json`, which is refreshed by automated discovery. The `_wiki_planner.py` tool watches key files (`config.py`, `profile_infra.yaml`, `router_triage.py`) and triggers documentation updates when changes are detected, keeping wiki pages in sync with live infrastructure.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU used to hold model weights and activations during inference. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a vector store and injects them into the prompt context before sending to the LLM. |
| **TTLA / TLA** | Triple/Two Letter Acronym — shorthand abbreviations like RAG or VRAM. |
| **Qdrant** | An open-source vector database used to store and search embeddings for the RAG pipeline. |
| **llama-server** | The HTTP server component of llama.cpp that serves GGUF-format models via an OpenAI-compatible API. |
| **GGUF** | A binary model file format optimized for llama.cpp inference. |
| **Unified memory** | On Jetson devices, CPU and GPU share the same physical RAM pool (e.g., 30 GB on AGX Orin), unlike discrete-GPU desktops. |
| **Drift** | The difference between *defined* intent (what should be running) and *detected* reality (what is actually running), tracked in `profile_infra.yaml`. |
| **Control plane** | The orchestration layer (`lab-runner`) that routes, gates, and budgets requests without performing inference itself. |
| **Tier-0 / Tier-1 / Tier-2** | Escalation levels: Tier-0 is fast/cheap triage, Tier-1 is mid-range coding, Tier-2 is deep reasoning with the

---
*Curated by Raphael from Git + RAG on 2026-12-13 11:07 PM EST.*
