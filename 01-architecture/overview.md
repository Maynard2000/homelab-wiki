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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which reads from a `.env` file and falls back to sensible defaults. Key configuration variables:

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

The infrastructure profile (`profile_infra.yaml`) declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, with services for Qdrant (port 6333), raphael-rag (port 8002), and llama-server (port 8080). The profile also tracks drift — currently `agx-orin` shows drift because its detected status is `unreachable` while its defined status is `active`.

The `inventory.json` file provides the machine-observed reality: hostname, IP, OS, hardware specs, and last-seen timestamps for every node. The `profile_infra.yaml` references inventory values via `${INVENTORY.<node>.<field>}` interpolation, keeping a single source of truth for addresses and hardware specs.

An `EXTRA_LLM_NODES` environment variable allows adding additional inference backends at runtime via a JSON array of `{id, url}` objects, parsed by `get_extra_llm_nodes()` in `config.py`.

## Deployment & Wiring

### Service Ports

Each inference node runs `llama-server` as a systemd unit. The port map across the architecture:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | Router (Tier-0) | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server | 8080 | llama-server.service |
| `agx-orin` | llama-server | 8080 | llama-server.service |
| `agx-orin` | raphael-rag | 8002 | raphael-rag.service |
| `agx-orin` | Qdrant | 6333 | qdrant.service |

All three GPU nodes use systemd for service management. The `maynard-Z170N-Gaming-5` runs bare-metal (no Docker), while `orin-nano` and `agx-orin` have Docker available but run inference natively via systemd units.

### Request Flow

1. A request arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. If escalation is needed, `router_triage.py` classifies the prompt and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window space so the selected model's context isn't exceeded.
5. The request is dispatched to the appropriate `llama-server` endpoint via the URLs in `config.py`.
6. For knowledge-augmented responses, `raphael-rag` on `agx-orin:8002` queries Qdrant (`agx-orin:6333`) for relevant context before inference.

### Infrastructure as Code

The `homelab-iac` repository maintains `profile_infra.yaml` as the authoritative intent document. The wiki planner (`_wiki_planner.py`) watches key files — `config.py`, `profile_infra.yaml`, `profile_user.yaml` — and triggers RAG queries to keep documentation in sync with infrastructure changes. Each wiki page has a defined `rag_query` and a list of `files` to monitor, ensuring that architecture docs reflect the current state of the deployment.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU chip. The primary constraint for model size. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt context before inference. |
| **GGUF** | A model file format used by llama.cpp and llama-server for quantized language models. |
| **Q4_K_M / IQ4_XS** | Quantization schemes that compress model weights to ~4 bits, trading some accuracy for dramatically reduced memory usage. |
| **Systemd** | The init system and service manager on most Linux distributions; used here to manage llama-server, Qdrant, and RAG services. |
| **Drift** | The difference between *defined* intent (what the profile says should be running) and *detected* reality (what's actually observed). |
| **Control plane** | The

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:39 AM EST.*
