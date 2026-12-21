# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson AGX Orin (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson Orin NX handles lightweight triage, routing, and auxiliary services. This avoids VRAM contention and lets each node specialize.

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

All model paths, host addresses, and service URLs are centralized in `config.py` within the `lab-runner` directory. Environment-specific overrides live in a `.env` file loaded via `python-dotenv`. Key configuration variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS…gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **loaded models** — acting as the authoritative intent document. The `inventory.json` file provides machine-observed reality (OS, hardware specs, Docker availability, last-seen timestamps). Drift between defined and detected state is tracked per-node.

Additional services on `orin-nano` include:

- **STT** (speech-to-text) on port 8001
- **TTS** (text-to-speech) on port 8880
- **Mapper** on port 8003
- **Wiki** hosted on `orin-nano`

The `get_extra_llm_nodes()` function in `config.py` allows dynamic registration of additional inference backends via the `EXTRA_LLM_NODES` JSON environment variable, enabling horizontal scaling without code changes.

## Deployment & Wiring

### Ports & Services

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `maynard-Z170N-Gaming-5` | llama-server | 8080 | `llama-server.service` |
| `orin-nano` | router | 8085 | (router service) |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | mapper | 8003 | — |

All three inference nodes run `llama-server` as a **systemd** unit. The `profile_infra.yaml` confirms all services are in `enabled` state with `running` detection — no drift reported.

### Model Loading

Each node loads exactly one model at a time:

- **`agx-orin`** → `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` (multi-part GGUF, quantized to IQ4_XS)
- **`maynard-Z170N-Gaming-5`** → `qwen2.5-coder-7b`
- **`orin-nano`** → `Qwen2.5-3B-Instruct-Q4_K_M.gguf` (quantized Q4_K_M)

### Infrastructure-as-Code

The `homelab-iac` repository maintains:

- `inventory.json` — live node discovery (updated 2026-12-21)
- `profile_infra.yaml` — declarative service intent with drift tracking
- `profile_user.yaml` — user-level configuration

The wiki planner (`_wiki_planner.py`) watches key files (`config.py`, `profile_infra.yaml`, `router_triage.py`) and triggers documentation regeneration when changes are detected. Playbooks reference `RUNNER_DIR` and `IAC_DIR` paths for automation.

### Network Topology

All nodes communicate over the `192.168.1.0/24` LAN. DNS resolution uses `.home` suffixes (e.g., `agx-orin.home`, `orin-nano.home`). SSH access uses a shared `SSH_USER` and key-based authentication. The `ai-master` node acts as the orchestration hub with no GPU — it runs `lab-runner` Python scripts that make HTTP calls to each tier's OpenAI-compatible `/v1` endpoints.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference |
| **GGUF** | A file format for storing quantized language models, optimized for `llama.cpp` |
| **IQ4_XS** | An extreme quantization scheme (4-bit, extra-small) reducing model size significantly |
| **Q4_K_M** | A 4-bit quantization method balancing quality and memory usage |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before generating a response |
| **Qdrant** | An open-source vector database used for storing and querying embeddings |
| **TTLA** | Three

---
*Curated by Raphael from Git + RAG on 2026-12-20 10:56 PM EST.*
