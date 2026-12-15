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
| `ORIN_NANO_MODEL` | Qwen2.5-3B-Instruct-Q4_K_M.gguf | Tier-0 model path |
| `Z170N_MODEL` | qwen2.5-coder-7b | Tier-1 model ID |
| `ORIN_MODEL` | Qwen4-35B-A3B-UD-IQ4_XS (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

The `get_extra_llm_nodes()` function in `config.py` allows dynamic addition of inference backends via the `EXTRA_LLM_NODES` JSON environment variable, enabling horizontal scaling without code changes.

Infrastructure state is declared in `profile_infra.yaml`, which tracks each node's **defined** roles, **detected** running services, and **future** planned capabilities. Drift detection compares defined intent against detected reality — for example, `agx-orin` currently shows drift (defined: active, detected: unreachable).

## Deployment & Wiring

### Service Ports

Each inference node runs `llama-server` as a systemd unit. The port map across the architecture:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` (`192.168.1.41`) | Router (Tier-0) | 8085 | — |
| `orin-nano` (`192.168.1.41`) | STT | 8001 | — |
| `orin-nano` (`192.168.1.41`) | TTS | 8880 | — |
| `orin-nano` (`192.168.1.41`) | Mapper | 8003 | — |
| `maynard-Z170N` (`192.168.1.40`) | llama-server | 8080 | llama-server.service |
| `agx-orin` (`192.168.1.42`) | llama-server | 8080 | llama-server.service |
| `agx-orin` (`192.168.1.42`) | raphael-rag | 8002 | raphael-rag.service |
| `agx-orin` (`192.168.1.42`) | Qdrant | 6333 | qdrant.service |

### Systemd Units

On `agx-orin`, three services are declared enabled in `profile_infra.yaml`: `qdrant.service`, `raphael-rag.service`, and `llama-server.service`. The Tier-2 model loads as a sharded GGUF (`Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`), indicating a multi-part quantized model split across files for memory management.

On `maynard-Z170N-Gaming-5`, `llama-server.service` runs bare-metal (no Docker) with the `qwen2.5-coder-7b` model confirmed in detected state.

### Request Flow

1. A prompt arrives at the control plane on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. If escalation is needed, `router_triage.py` classifies the task and selects Tier-1 or Tier-2.
4. `history_budget.py` trims context to fit the target model's window.
5. For knowledge-augmented requests, `raphael-rag` on `agx-orin:8002` queries Qdrant (`agx-orin:6333`) and injects retrieved chunks into the prompt.
6. The final request hits the selected `llama-server` endpoint; the response returns through the control plane.

### Infrastructure as Code

The `homelab-iac` repository maintains `inventory.json` (machine-observed node state, refreshed by discovery) and `profile_infra.yaml` (operator-authored intent). The `lab-runner` reads both to understand available backends and their current health. Playbooks and discovery scripts keep `inventory.json` current with timestamps (`last_seen_utc`), while `profile_infra.yaml` tracks drift between defined and detected states.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **GGUF** | A file format for storing quantized large language models, optimized for the `llama.cpp` inference engine. |
| **Qdrant** | An open-source vector database used to store and retrieve embeddings for RAG. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a knowledge store and injected into the prompt before inference. |
| **STT** | Speech-to-Text — converting audio input into transcribed text. |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-15 09:20 AM EST.*
