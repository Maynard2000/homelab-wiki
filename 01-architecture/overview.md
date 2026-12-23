# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson [AGX Orin](/glossary#agx-orin) (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson Orin NX handles lightweight triage, routing, and auxiliary services. This avoids [VRAM](/glossary#vram) contention and lets each node specialize.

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

All model paths, host addresses, and port assignments are centralized in `config.py` with `.env` overrides. Each tier's model identifier is set via environment variables:

| Variable | Default Value | Purpose |
|----------|--------------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` | Tier-2 model path |

Host resolution uses mDNS-style `.home` suffixes (`agx-orin.home`, `orin-nano.home`, `z170n.home`) with IP fallbacks. The `ROUTER_URL` points to `orin-nano:8085/v1`, meaning the Tier-0 node also hosts the router endpoint that `lab-runner` queries for triage decisions.

Additional services on the Orin nodes include:

- **STT** (speech-to-text): `orin-nano:8001/v1/audio/transcriptions`
- **TTS** (text-to-speech): `orin-nano:8880/v1/audio/speech`
- **Mapper**: `orin-nano:8003` — network/service discovery
- **Vision**: `agx-orin:8082/v1/chat/completions` (planned on-demand)

The `profile_infra.yaml` file declares each node's roles, services, and expected state. It tracks three dimensions: **defined** (operator intent), **detected** (machine-observed reality), and **future** (planned work). Drift is calculated by comparing defined vs. detected — currently all three AI nodes report `drift: none`.

## Deployment & Wiring

Each inference tier runs `llama-server` as a systemd unit on port 8080. The control plane on `ai-master` reaches them via HTTP:

| Service | Host | Port | Unit |
|---------|------|------|------|
| llama-server (Tier-0) | `orin-nano` | 8080 | `llama-server.service` |
| Router endpoint | `orin-nano` | 8085 | — |
| llama-server (Tier-1) | `maynard-Z170N-Gaming-5` | 8080 | `llama-server.service` |
| llama-server (Tier-2) | `agx-orin` | 8080 | `llama-server.service` |
| raphael-rag | `agx-orin` | 8002 | `raphael-rag.service` |
| Qdrant | `agx-orin` | 6333 | `qdrant.service` |

All three inference nodes run Ubuntu (22.04 for Jetsons, 26.04 for the x86 desktop) with systemd init. The `ai-master` control plane also runs Ubuntu 26.04 with Docker available for containerized tooling.

The `lab-runner` codebase is structured around a wiki planner (`_wiki_planner.py`) that defines subject slugs mapping to RAG queries and watched files. Key architecture subjects include:

- `architecture/01-overview.md` — goals and 3-tier design
- `architecture/02-rag-and-triage.md` — capability gate, context budget, RAG pipeline
- `services/llama-inference-servers.md` — inference backend deep-dive

The `inventory.json` file serves as the single source of truth for node metadata (IP, hardware, OS, status, last-seen timestamp). The `profile_infra.yaml` references it via `inventory_source: ~/homelab-iac/inventory.json` and uses `${INVENTORY.*}` variable interpolation for addresses and ports.

Request flow: a prompt arrives at `lab-runner` → `capability_gate.py` assesses complexity → `router_triage.py` selects tier → request is forwarded to the appropriate `llama-server` → response returns through the control plane. Context history is managed by `history_budget.py` to prevent any single tier's context window from being exhausted by accumulated conversation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights and inference buffers. |
| **AGX Orin** | NVIDIA Jetson AGX Orin — a developer kit with 30 GB unified memory and an integrated Ampere-architecture GPU. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the prompt context before inference. |
| **Qdrant** | An open-source vector database used to store and query embeddings for the RAG pipeline. |
| **GGUF** | A model file format optimized for `llama.cpp` inference — quantized weights in a single (or sharded) file. |
| **llama-server** | The HTTP server component of llama.cpp that exposes an OpenAI-compatible API for running GGUF models. |
| **mDNS** | Multicast DNS — resolves `.home` hostnames to local IPs without a central DNS server. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — audio transcription and synthesis services. |
| **Drift** | The difference between operator-defined intent and machine-detected reality; zero drift means the system matches its declared state. |
| **Control Plane** | The orchestration layer (`lab-runner` on `ai-master`) that

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:45 PM EST.*
