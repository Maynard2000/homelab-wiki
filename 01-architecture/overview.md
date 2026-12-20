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
| `ORIN_NANO_MODEL` | Qwen2.5-3B-Instruct-Q4_K_M.gguf | Tier-0 model path |
| `Z170N_MODEL` | qwen2.5-coder-7b | Tier-1 model identifier |
| `ORIN_MODEL` | Qwen4-35B-A3B-UD-IQ4_XS (GGUF) | Tier-2 model path |
| `ROUTER_URL` | `orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `agx-orin.home:8002` | RAG retrieval service |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. It uses `${INVENTORY.*}` variable interpolation from `inventory.json` to keep hardware specs in sync with live discovery. Each node's `status` block tracks three states — `defined` (operator intent), `detected` (observed reality), and `future` (planned) — with a `drift` field flagging divergence.

Additional services on `orin-nano` include:

- **Speech-to-text** (`STT_URL`, port 8001)
- **Text-to-speech** (`TTS_URL`, port 8880)
- **Mapper** (`MAPPER_URL`, port 8003) — network/service discovery

The `get_extra_llm_nodes()` function in `config.py` allows dynamic addition of LLM endpoints via the `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects), enabling horizontal scaling without config file edits.

## Deployment & Wiring

### Ports & Services

| Host | Port | Service | Unit |
|------|------|---------|------|
| `agx-orin` | 6333 | Qdrant vector DB | `qdrant.service` |
| `agx-orin` | 8002 | raphael-rag | `raphael-rag.service` |
| `agx-orin` | 8080 | llama-server (Tier-2) | `llama-server.service` |
| `orin-nano` | 8085 | Router (Tier-0) | — |
| `orin-nano` | 8001 | STT | — |
| `orin-nano` | 8880 | TTS | — |
| `orin-nano` | 8003 | Mapper | — |
| `maynard-Z170N` | 8080 | llama-server (Tier-1) | `llama-server.service` |

All inference backends use **llama-server** (llama.cpp's HTTP server) exposing an OpenAI-compatible `/v1/chat/completions` API. The Tier-2 model on `agx-orin` is a multi-part GGUF (`Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`), loaded from `/opt/models/UD-IQ4_XS/`.

### Systemd & Init

All three GPU nodes use **systemd** as their init system. Services are declared `enabled` in `profile_infra.yaml`, meaning they start on boot. The `agx-orin` node currently shows `drift: present` — its defined state is `active` but detected state is `unreachable` (last seen offline 2026-12-11). The `maynard-Z170N-Gaming-5` shows `drift: none`, confirming its Tier-1 llama-server is running with `qwen2.5-coder-7b` as expected.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` assesses complexity — simple queries stay at Tier-0.
3. `router_triage.py` classifies the request and selects the appropriate backend URL from `config.py`.
4. `history_budget.py` trims conversation history to fit the target model's context window.
5. The request is forwarded to the selected tier's `/v1/chat/completions` endpoint.
6. For knowledge-intensive queries, `raphael-rag` on `agx-orin:8002` retrieves context from Qdrant before inference.

### Infrastructure as Code

The `homelab-iac` repository maintains `profile_infra.yaml` as the authoritative intent document. Playbooks and discovery scripts reconcile `inventory.json` (machine-observed) against defined roles. The `_wiki_planner.py` tool in `lab-runner/tools/` tracks which source files to watch for each wiki page, ensuring documentation stays synchronized with infrastructure changes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **GGUF** | A binary file format for llama.cpp models; stores quantized weights in a single (or multi-part) file. |
| **llama-server** | The HTTP server component of llama.cpp that exposes an OpenAI-compatible API for inference

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:42 PM EST.*
