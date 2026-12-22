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

All model paths, host addresses, and service URLs are centralized in `config.py` within the `lab-runner` directory. Environment variables are loaded from a `.env` file via `python-dotenv`. Key configuration variables:

| Variable | Default / Value | Purpose |
|----------|----------------|---------|
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` GGUF | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The infrastructure profile (`profile_infra.yaml`) declares each node's roles, services, and hardware specs using a defined/detected/future state model. This lets the system track **drift** — the gap between operator intent (`defined`) and machine-observed reality (`detected`). Currently all three GPU nodes report `drift: none`.

Additional services on `orin-nano` include:

- **[STT](/glossary#stt)** (speech-to-text) on port 8001
- **[TTS](/glossary#tts)** (text-to-speech) on port 8880
- **Mapper** on port 8003
- **Wiki** hosted on `orin-nano`

The `inventory.json` file provides the authoritative node registry with IP addresses, hardware specs, OS details, and online/offline status. It is consumed by `profile_infra.yaml` via `${INVENTORY.*}` variable interpolation.

## Deployment & Wiring

Each inference tier runs a `llama-server` instance managed by **systemd**:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` (`192.168.1.42`) | llama-server | 8080 | `llama-server.service` |
| `agx-orin` (`192.168.1.42`) | qdrant | 6333 | `qdrant.service` |
| `agx-orin` (`192.168.1.42`) | raphael-rag | 8002 | `raphael-rag.service` |
| `maynard-Z170N` (`192.168.1.40`) | llama-server | 8080 | `llama-server.service` |
| `orin-nano` (`192.168.1.41`) | router | 8085 | (router service) |

All services are declared `enabled` in `profile_infra.yaml` and confirmed `running` in detected state. The Tier-2 model is loaded as a split GGUF: `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`.

The `lab-runner` on `ai-master` connects to all tiers via HTTP. The router URL (`ROUTER_URL`) points to `orin-nano:8085`, meaning Tier-0 acts as the entry point for incoming requests before potential escalation. The `config.py` also supports an `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects) for adding additional inference backends without code changes.

The Ansible playbooks in `~/homelab-iac` manage node provisioning and service deployment. The `profile_infra.yaml` schema version is `1.0`, with an inventory snapshot timestamp of `2026-12-03`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **GGUF** | A file format for storing quantized large language models, designed for use with llama.cpp. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the prompt to improve accuracy. |
| **Qdrant** | An open-source vector database used to store and search embeddings for the RAG pipeline. |
| **systemd** | The init system and service manager on most modern Linux distributions; manages unit files that define how services start and restart. |
| **Drift** | The difference between what the operator *intends* (defined state) and what the machine *actually reports* (detected state). |
| **Control plane** | The orchestration layer (here, `lab-runner`) that decides which tier handles a request — not doing inference itself. |
| **Capability gate** | A decision function that evaluates whether a prompt is simple enough for Tier-0 or needs escalation. |
| **Context window** | The maximum number of tokens a model can consider at once; managed across tiers by `history_budget.py`. |
| **Asymmetric** | Describing a system where components are intentionally different sizes/capabilities rather than uniform replicas. |
| **Unified memory** | Architecture (used in Jetson devices) where CPU and GPU share the same physical RAM pool, unlike discrete GPUs with separate VRAM. |
| **llama

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:59 AM EST.*
