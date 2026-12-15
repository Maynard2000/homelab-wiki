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
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference URL |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference URL |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, with three services: `qdrant` (port 6333), `raphael-rag` (port 8002), and `llama-server` (port 8080). The `maynard-Z170N-Gaming-5` node is defined with role `tier-1-fast-tactician` and `bare-metal-inference`, running `llama-server` on port 8080 with model `qwen2.5-coder-7b`.

An `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional inference backends, each with an `id` and `url`, parsed by `get_extra_llm_nodes()` in `config.py`. This allows dynamic scaling without code changes.

## Deployment & Wiring

### Ports & Services

Each GPU node runs a `llama-server` systemd unit exposing an OpenAI-compatible API on port 8080. The Orin NX additionally runs a router service on port 8085, a speech-to-text service on port 8001, a text-to-speech service on port 8880, and a mapper service on port 8003.

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | llama-server (router) | 8085 | systemd |
| `orin-nano` | STT | 8001 | systemd |
| `orin-nano` | TTS | 8880 | systemd |
| `orin-nano` | mapper | 8003 | systemd |
| `maynard-Z170N-Gaming-5` | llama-server | 8080 | systemd |
| `agx-orin` | llama-server | 8080 | llama-server.service |
| `agx-orin` | raphael-rag | 8002 | raphael-rag.service |
| `agx-orin` | qdrant | 6333 | qdrant.service |

### Systemd & IaC

All inference services are managed as **systemd** units. The `profile_infra.yaml` tracks each service's `state` (enabled/disabled) and compares **defined** intent against **detected** reality to surface drift. Currently `agx-orin` shows drift (`defined: active`, `detected: unreachable`), meaning the node is offline but should be running.

The `homelab-iac` repository holds `inventory.json` (machine-observed hardware facts) and `profile_infra.yaml` (operator-authored intent). Ansible playbooks reference these files to provision services. The `lab-runner` codebase itself lives on `ai-master` and is configured via `.env` — no secrets are hardcoded; all sensitive paths (SSH keys, etc.) are injected through environment variables.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates complexity; simple queries stay on Tier-0.
3. `router_triage.py` classifies the task and selects the appropriate backend URL from `config.py`.
4. `history_budget.py` trims context to fit the target tier's window.
5. The request is dispatched to the chosen `llama-server` endpoint.
6. For knowledge-heavy queries, `raphael-rag` on `agx-orin` (port 8002) queries Qdrant (port 6333) and injects retrieved chunks into the prompt.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU chip. Limited and separate from system RAM; the bottleneck that forces the 3-tier split. |
| **GGUF** | A file format for storing quantized (compressed) large language models, used by llama.cpp and llama-server. |
| **Q4_K_M / IQ4_XS** | Quantization schemes — 4-bit compression methods that shrink model size at the cost of minor quality loss. |
| **llama-server** | The HTTP server from llama.cpp that exposes an OpenAI-compatible chat/completions API. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt so the model

---
*Curated by Raphael from Git + RAG on 2026-12-15 07:51 AM EST.*
