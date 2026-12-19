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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`. Environment-specific overrides live in a `.env` file loaded at startup via `python-dotenv`. Key configuration variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (split GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

The `get_extra_llm_nodes()` function in `config.py` supports dynamic node registration via the `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects), allowing additional inference backends to be added without code changes.

Infrastructure intent is declared in `profile_infra.yaml`, which defines each node's **roles** (defined, detected, future), **services** (name, port, systemd unit, state), and **drift status**. The `inventory.json` file provides machine-observed reality — hostname, IP, hardware specs, OS, and online status — refreshed by discovery.

## Deployment & Wiring

### Service Ports

Each inference node runs `llama-server` as a systemd service. The port map across the architecture:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | Router (Tier-0) | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |

### Systemd & State Management

All three GPU nodes use **systemd** as their init system. Services are declared `enabled` in `profile_infra.yaml` and tracked for drift. The `agx-orin` node currently shows **drift: present** — its defined state is `active` but detected state is `unreachable` (last seen offline 2026-12-11). The `maynard-Z170N-Gaming-5` node reports **drift: none**, with `llama-server` confirmed running on port 8080 serving `qwen2.5-coder-7b`.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` assesses complexity.
3. `router_triage.py` selects the appropriate tier.
4. `history_budget.py` allocates context window space.
5. The request is dispatched to the tier's `llama-server` endpoint (or the Tier-0 router on `orin-nano:8085`).
6. For knowledge-augmented responses, `raphael-rag` on `agx-orin:8002` queries Qdrant (`agx-orin:6333`) and injects retrieved context.

### Infrastructure Profiles

`profile_infra.yaml` tracks three-state semantics per node:

- **Defined**: Operator-authored intent (authoritative).
- **Detected**: Machine-observed reality (read-only, refreshed by discovery).
- **Future**: Planned work (excluded from drift calculations).

Future roles planned for `agx-orin` include `vision-inference` and `ml-offload`. The `maynard-Z170N-Gaming-5` has a future role of `code-scout`. These are tracked but not yet deployed.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU chip. The primary constraint for model size. |
| **GGUF** | A file format for quantized large language models used by llama.cpp. |
| **Q4_K_M / IQ4_XS** | Quantization schemes — 4-bit compression methods that reduce model size at some quality cost. |
| **Tier-0 / Tier-1 / Tier-2** | Layers of the architecture: Tier-0 is lightweight triage, Tier-1 is mid-range coding, Tier-2 is deep reasoning. |
| **Control plane** | The orchestration layer (`lab-runner`) that routes requests without running inference itself. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG. |
| **llama-server** | The HTTP server from llama.cpp that hosts and

---
*Curated by Raphael from Git + RAG on 2026-12-19 02:58 PM EST.*
