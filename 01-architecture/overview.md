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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file at the project root via `python-dotenv`. Key environment variables:

| Variable | Default / Value | Purpose |
|----------|-----------------|---------|
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference API |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference API |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

The `config.py` also supports an `EXTRA_LLM_NODES` variable (JSON array of `{id, url}` objects) for adding additional inference backends without code changes.

Infrastructure intent is declared in `profile_infra.yaml`, which defines each node's **roles** (e.g., `tier-2-deep-strategist`, `tier-1-fast-tactician`), **services** (name, port, systemd unit, state), and **drift status** comparing defined intent against detected reality. The `inventory.json` file is the machine-observed source of truth for hardware specs, IP addresses, and online status.

## Deployment & Wiring

### Service Ports

Each GPU node runs a `llama-server` instance as a systemd service. The full port map:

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

All three inference nodes expose an OpenAI-compatible `/v1/chat/completions` API. The control plane on `ai-master` calls these endpoints directly via HTTP — no reverse proxy or service mesh is required at this scale.

### Systemd & Playbooks

Each inference backend runs under `systemd` (all three GPU nodes use Ubuntu or JetPack with systemd as init). The `profile_infra.yaml` declares service state as `enabled`, meaning units start on boot. The `agx-orin` node currently shows **drift: present** — its defined state is `active` but detected state is `unreachable` (last seen offline 2026-12-11).

The `lab-runner` itself is a Python application (not a systemd service per se) that uses `runner.py` and `web.py` as entry points. It reads `inventory.json` for node discovery and `profile_infra.yaml` for role/service intent.

### Request Flow

1. A prompt arrives at the control plane on `ai-master`.
2. `capability_gate.py` assesses complexity — simple queries stay on Tier-0 (`orin-nano:8085`).
3. `router_triage.py` classifies the task and escalates to Tier-1 (`z170n.home:8080`) for coding or Tier-2 (`agx-orin.home:8080`) for deep reasoning.
4. `history_budget.py` trims context to fit the target tier's window.
5. RAG context is fetched from `raphael-rag` (`agx-orin:8002`) which queries Qdrant (`agx-orin:6333`).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU chip used to hold model weights during inference. |
| **GGUF** | A file format for storing quantized LLM weights, used by llama.cpp. |
| **Q4_K_M / IQ4_XS** | Quantization schemes that compress model weights to ~4 bits, trading slight quality loss for much smaller memory footprint. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt context. |
| **Qdrant** | An open-source vector database used to store and search embeddings for the RAG pipeline. |
| **llama-server** | The HTTP server built into llama.cpp that exposes an OpenAI-compatible chat API. |
| **Tier-0 / Tier-1 / Tier-2** | Escalation levels: Tier-0 is fast/cheap triage, Tier-1 is mid-range coding, Tier-2 is deep strategic reasoning with the largest model. |
| **Control plane** | The orchestration layer (`lab-runner`) that decides which tier handles a request. |
| **Dr

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:31 AM EST.*
