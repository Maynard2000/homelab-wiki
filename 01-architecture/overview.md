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

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` GGUF | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. It uses a three-state semantics model:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work (excluded from drift calculations).

Each node's `loaded_models` field records what is actually running on its inference port, enabling drift detection. For example, `agx-orin` reports `:8080 -> Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` as its loaded model, while `maynard-Z170N-Gaming-5` reports `:8080 -> qwen2.5-coder-7b`.

The `inventory.json` file provides the hardware ground truth — hostname, IP, MAC, RAM, GPU, OS, Docker availability, and last-seen timestamps — for every node in the lab.

## Deployment & Wiring

### Ports & Services

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server (Tier-2) | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |
| `orin-nano` | Router (Tier-0) | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N-Gaming-5` | llama-server (Tier-1) | 8080 | — |

All inference backends expose an OpenAI-compatible `/v1/chat/completions` API, allowing `router_triage.py` to dispatch requests uniformly regardless of tier.

### Systemd & Init

All three GPU nodes use **systemd** as their init system. Services are declared `enabled` in `profile_infra.yaml`, meaning they start on boot. The `agx-orin` node currently shows a drift state (`defined: active`, `detected: unreachable`), indicating it is offline or unreachable from the control plane.

### Infrastructure as Code

The `homelab-iac` repository maintains the authoritative intent for each node. The `profile_infra.yaml` file references `inventory.json` for IP addresses and hardware specs via `${INVENTORY.*}` variable interpolation. Roles are declared per-node:

- `agx-orin`: `tier-2-deep-strategist`, `edge-ai-worker`
- `maynard-Z170N-Gaming-5`: `tier-1-fast-tactician`, `bare-metal-inference`
- `orin-nano`: Tier-0 triage and auxiliary services

Future roles (e.g., `vision-inference`, `ml-offload` on `agx-orin`; `code-scout` on `maynard`) are tracked separately and excluded from active drift calculations.

### Control Plane Flow

1. A request arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. If escalation is needed, `router_triage.py` classifies the prompt and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window space across the conversation.
5. For knowledge-augmented responses, `raphael-rag` queries Qdrant on `agx-orin` and injects retrieved context before inference.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU chip. The primary constraint for model size. |
| **GGUF** | A file format for storing quantized large language models, used by llama.cpp. |
| **Qdrant** | An open-source vector database used for storing and retrieving embeddings for RAG. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before generating a response. |
| **IaC** | Infrastructure as Code — managing server configs via declarative files (YAML/JSON

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:27 PM EST.*
