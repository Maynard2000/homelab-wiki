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

All model paths, host addresses, and service URLs are centralized in `config.py` within the `lab-runner` directory. Environment-specific overrides are loaded from a `.env` file via `python-dotenv`. Key configuration variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its services include `llama-server` (port 8080), `qdrant` (port 6333), and `raphael-rag` (port 8002). The `maynard-Z170N-Gaming-5` node is defined with role `tier-1-fast-tactician` and `bare-metal-inference`, running `llama-server` on port 8080 with model `qwen2.5-coder-7b`.

An `EXTRA_LLM_NODES` environment variable allows dynamic addition of supplementary inference backends via a JSON array of `{id, url}` objects, parsed by `get_extra_llm_nodes()` in `config.py`.

## Deployment & Wiring

### Ports & Services

Each GPU node runs `llama-server` (the llama.cpp HTTP server) as a systemd unit. The service map:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | Router (Tier-0) | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |

All inference endpoints expose an OpenAI-compatible `/v1/chat/completions` API, allowing `lab-runner` to treat each tier uniformly via standard HTTP POST requests.

### Systemd & Service Management

All three GPU nodes use `systemd` as their init system. The `llama-server.service` unit on each node loads the appropriate GGUF model file at boot. On `agx-orin`, the Tier-2 model is a multi-part quantized file (`Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`), loaded from `/opt/models/UD-IQ4_XS/`. The `qdrant.service` and `raphael-rag.service` units are also enabled on `agx-orin` to provide persistent vector storage and retrieval-augmented generation.

### Infrastructure as Code

The `homelab-iac` repository maintains `inventory.json` (machine-observed node state) and `profile_infra.yaml` (operator-defined intent). The `profile_infra.yaml` tracks **drift** — the difference between defined and detected state. For example, `agx-orin` currently shows drift: it is defined as `active` but detected as `unreachable` (last seen offline on 2026-12-11). The `maynard-Z170N-Gaming-5` shows no drift — defined and detected states match.

### Control Plane Flow

1. A request arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle the request.
3. If escalation is needed, `router_triage.py` classifies the prompt and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window space to prevent overflow.
5. The RAG pipeline (`raphael-rag` → Qdrant) injects relevant documents into the prompt before dispatch.
6. The selected inference backend returns the response through the standard `/v1` API.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — dedicated memory on a GPU. Limited capacity makes it the primary constraint for model size. |
| **GGUF** | A binary file format for storing llama.cpp models. Quantized variants (e.g., Q4_K_M, IQ4_XS) trade precision for smaller memory footprint. |
|

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:25 AM EST.*
