# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson AGX Orin (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson Orin NX handles lightweight triage, routing, and auxiliary services. This avoids [VRAM](/glossary#vram) contention and lets each node specialize.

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

All model paths, host addresses, and port assignments are centralized in `config.py` within the `lab-runner` directory, with environment overrides loaded from a `.env` file. The key configuration variables are:

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-...gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home:8080/v1` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

Additional service endpoints are also defined: `VISION_URL` (port 8082 on `agx-orin`) for vision inference, `STT_URL` (port 8001 on `orin-nano`) for speech-to-text, `TTS_URL` (port 8880 on `orin-nano`) for text-to-speech, and `MAPPER_URL` (port 8003 on `orin-nano`) for the network mapper service.

The infrastructure profile (`profile_infra.yaml`) declares each node's roles, services, and hardware specs. It uses a three-state semantics model:

- **Defined**: operator-authored intent; authoritative.
- **Detected**: machine-observed reality; read-only, refreshed by discovery.
- **Future**: planned work; excluded from drift calculations.

Each node's `status.drift` field reports whether defined and detected states agree. Currently all three GPU nodes report `drift: none`, meaning the running services match the declared intent.

The `inventory.json` file serves as the canonical hardware registry, updated by discovery probes. It records hostname, IP, OS, architecture, RAM, GPU, Docker availability, and online/offline status for every node in the lab.

## Deployment & Wiring

Each inference tier runs `llama-server` as a systemd service on port 8080 (except Tier-0's router, which listens on 8085). The full service map across the three GPU nodes:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` (`192.168.1.42`) | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `maynard-Z170N` (`192.168.1.40`) | llama-server | 8080 | `llama-server.service` |
| `orin-nano` (`192.168.1.41`) | router | 8085 | — |

All three nodes run Ubuntu with `systemd` as the init system. The two Jetson nodes (`agx-orin`, `orin-nano`) run Ubuntu 22.04.5 LTS on aarch64 architecture; the GTX 1080 Ti node (`maynard-Z170N-Gaming-5`) runs Ubuntu 26.04.1 LTS on x86_64. Docker is enabled on both Jetsons but not on the Z170N desktop.

The control plane on `ai-master` communicates with all tiers over the LAN using the URLs defined in `config.py`. SSH access uses a configurable `SSH_USER` and `SSH_KEY_PATH`. The `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional inference endpoints (each requiring `id` and `url` fields), parsed by `get_extra_llm_nodes()` in `config.py`.

The wiki planner (`_wiki_planner.py`) tracks which source files to watch for each documentation subject, ensuring wiki pages stay synchronized with code changes. Key watched files include `config.py`, `router_triage.py`, `profile_infra.yaml`, and `capability_gate.py`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — dedicated memory on a GPU used to hold model weights during inference. |
| **GGUF** | A file format for storing quantized large language models, used by `llama.cpp` and `llama-server`. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the prompt context before inference. |
| **Qdrant** | An open-source vector database used to store and query embeddings for the RAG pipeline. |
| **llama-server** | The HTTP inference server from `llama.cpp` that serves GGUF models via an OpenAI-compatible API. |
| **Tier-0 / Tier-1 / Tier-2** | The three escalation levels: Tier-0 handles fast triage and routing, Tier-1 handles mid-complexity coding tasks, Tier-2 handles deep strategic reasoning. |
| **Control plane** | The orchestration layer (`lab-runner` on `ai-master

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:41 PM EST.*
