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

All model paths, host addresses, and port assignments are centralized in `config.py` within the `lab-runner` directory. Key environment variables loaded from `.env`:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_MODEL` | Qwen4-35B-A3B GGUF path | Tier-2 model identifier |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_NANO_MODEL` | Qwen2.5-3B GGUF path | Tier-0 model identifier |
| `ROUTER_URL` | `orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `z170n.home` | Tier-1 inference endpoint |
| `RAG_URL` | `agx-orin.home:8002` | RAG retrieval endpoint |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined** roles, services, and hardware specs alongside **detected** state from live discovery. Drift between defined and detected is tracked per-node. The `inventory.json` file provides the authoritative IP-to-hostname mapping refreshed by periodic discovery.

Additional services on `orin-nano` include STT (speech-to-text, port 8001), TTS (text-to-speech, port 8880), and a mapper service (port 8003). The `ai-master` node also exposes a PXE HTTP service on port 8081 for network boot provisioning.

## Deployment & Wiring

Each inference node runs `llama-server` as a **systemd** unit:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `maynard-Z170N-Gaming-5` | llama-server | 8080 | (inventory-defined) |
| `orin-nano` | router | 8085 | (inventory-defined) |

All three inference services are declared `enabled` in `profile_infra.yaml` and confirmed `running` in detected state. The AGX Orin hosts the heaviest stack — inference, RAG, and vector DB — all on a single node with 30 GB unified memory.

The `lab-runner` on `ai-master` connects outbound to all three tiers via HTTP. SSH access uses a configurable `SSH_USER` and key path. The wiki planner (`_wiki_planner.py`) watches `config.py`, `router_triage.py`, and `profile_infra.yaml` for changes, triggering documentation updates when architecture-relevant files are modified.

Ansible playbooks in `homelab-iac` manage node provisioning and service deployment. The `profile_infra.yaml` schema version `1.0` with `state_semantics` (defined/detected/future) provides a declarative contract between operator intent and machine reality.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU. The hard ceiling for model size on discrete-GPU nodes. |
| **GGUF** | A quantized model file format used by llama.cpp / llama-server for efficient CPU+GPU inference. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt context before inference. |
| **Qdrant** | An open-source vector database that stores embeddings and performs similarity search for RAG. |
| **Control Plane** | The orchestration layer (`lab-runner`) that decides which tier handles a request — not doing inference itself. |
| **Capability Gate** | A pre-check that determines whether a prompt is simple enough for Tier-0 or needs escalation. |
| **Router Triage** | Classification logic that maps incoming prompts to the correct inference backend based on complexity. |
| **History Budget** | A mechanism that allocates context-window tokens across conversation turns and tiers to avoid overflow. |
| **Unified Memory** | On Jetson devices, CPU and GPU share the same physical RAM pool — no separate VRAM allocation. |
| **Drift** | The difference between *defined* state (operator intent in YAML) and *detected* state (what's actually running). |
| **Systemd** | The init system and service manager on Ubuntu/Debian; each service runs as a `.service` unit file. |
| **PXE** | Preboot eXecution Environment — network booting a machine without a local OS, served via HTTP/TFTP. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — audio transcription and synthesis services on `orin-nano`. |
| **Asymmetric** | Describing the architecture: tiers differ in hardware, model size, and role rather than being identical replicas. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:43 AM EST.*
