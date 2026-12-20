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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`. This file loads environment variables from a `.env` file and exposes them as Python constants consumed by every lab-runner module.

### Key Config Variables

| Variable | Default / Value | Purpose |
|----------|----------------|---------|
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` GGUF | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `get_extra_llm_nodes()` function in `config.py` allows dynamic addition of LLM backends via the `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects), enabling horizontal scaling without code changes.

### Infrastructure Profile

The `profile_infra.yaml` file in `homelab-iac` defines each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its services include:

- `llama-server` on port 8080 (systemd unit `llama-server.service`)
- `raphael-rag` on port 8002 (systemd unit `raphael-rag.service`)
- `qdrant` on port 6333 (systemd unit `qdrant.service`)

The profile also tracks **drift**: `agx-orin` currently shows `drift: present` with status `unreachable` (last seen offline 2026-12-11), while `maynard-Z170N-Gaming-5` shows `drift: none` with its Tier-1 model confirmed loaded.

## Deployment & Wiring

### Port Map

| Host | Port | Service |
|------|------|---------|
| `orin-nano` | 8085 | Tier-0 router (llama-server) |
| `orin-nano` | 8001 | STT (speech-to-text) |
| `orin-nano` | 8880 | TTS (text-to-speech) |
| `orin-nano` | 8003 | Mapper (network mapper) |
| `maynard-Z170N-Gaming-5` | 8080 | Tier-1 llama-server |
| `agx-orin` | 8080 | Tier-2 llama-server |
| `agx-orin` | 8002 | raphael-rag API |
| `agx-orin` | 6333 | Qdrant vector DB |

### Systemd Units

Each inference node runs `llama-server.service` as a systemd unit. On `agx-orin`, three additional units are enabled: `raphael-rag.service` and `qdrant.service`. All GPU nodes use `systemd` as their init system.

### Playbooks & IaC

The `homelab-iac` repository maintains `inventory.json` (machine-observed node state) and `profile_infra.yaml` (operator-authored intent). The wiki planner (`_wiki_planner.py`) watches key files — `config.py`, `profile_infra.yaml`, `profile_user.yaml` — and triggers RAG queries to regenerate documentation when infrastructure changes are detected.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates complexity; simple queries stay at Tier-0.
3. `router_triage.py` classifies the task and selects the target tier.
4. `history_budget.py` allocates context window space.
5. The request is dispatched to the appropriate `llama-server` endpoint.
6. For knowledge-intensive tasks, `raphael-rag` queries Qdrant for relevant context before inference.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to load model weights and run inference. |
| **GGUF** | A file format for quantized LLM weights optimized for `llama.cpp` inference. |
| **IaC** | Infrastructure as Code — managing server configs declaratively via version-controlled files. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store to ground LLM responses. |
| **STT** | Speech-to-Text — converting audio input into transcribed text. |
| **TTS** | Text-to-Speech — synthesizing spoken audio from text output. |
| **Drift** | The divergence between *defined* (intended) state and *detected* (actual) state of a node. |
| **Qdrant** | An open-source vector database used for storing and querying embeddings for RAG. |
| **llama-server** | The HTTP server from `llama.cpp` that hosts and serves GGUF models via an OpenAI-compatible API. |
| **Asymmetric** | Describing an architecture

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:55 AM EST.*
