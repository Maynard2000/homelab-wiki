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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file via `python-dotenv`. Key environment variables:

| Variable | Default / Value | Purpose |
|----------|-----------------|---------|
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference URL |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference URL |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its status currently shows `drift: present` (last seen offline on 2026-12-11). The `maynard-Z170N-Gaming-5` node reports `drift: none` with `qwen2.5-coder-7b` actively loaded on port 8080.

An `EXTRA_LLM_NODES` env var accepts a JSON array of additional inference backends (each requiring `id` and `url` keys), parsed by `get_extra_llm_nodes()` in `config.py`.

## Deployment & Wiring

### Service Ports

Each inference node runs `llama-server` as a systemd unit. The RAG stack on `agx-orin` adds two more services:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | llama-server (router) | 8085 | `llama-server.service` |
| `orin-nano` | STT (speech-to-text) | 8001 | — |
| `orin-nano` | TTS (text-to-speech) | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates complexity. Simple queries stay on Tier-0 (`orin-nano:8085`).
3. `router_triage.py` classifies the prompt — coding tasks escalate to Tier-1 (`z170n.home:8080`), deep reasoning to Tier-2 (`agx-orin.home:8080`).
4. `history_budget.py` trims conversation history to fit the target model's context window.
5. If retrieval is needed, `lab-runner` queries `RAG_URL` (`agx-orin:8002`), which hits Qdrant on port 6333.

### Infrastructure as Code

The `homelab-iac` repo maintains `profile_infra.yaml` with a three-state model per node:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work (excluded from drift calculations).

Drift is computed by comparing `defined` vs. `detected`. When `agx-orin` goes offline, its status flips to `drift: present`, signaling the operator that the declared services are unreachable.

### SSH & Access

All nodes are accessed via SSH using `SSH_USER` (defaults to the current user or `ubuntu`) and `SSH_KEY_PATH` configured in `.env`. The `inventory.json` file tracks hostname, IP, MAC address, FQDN, hardware specs, and last-seen timestamps for every node in the lab.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU chip. Limited and separate from system RAM; the key constraint that forces the 3-tier split. |
| **GGUF** | A file format for storing quantized (compressed) large language models, used by the `llama.cpp` ecosystem. |
| **Q4_K_M / IQ4_XS** | Quantization schemes — methods to shrink model weights to fit in limited memory, trading some accuracy for size. |
| **RAG** | Retrieval-Augmented Generation — a technique where the model fetches relevant documents from a vector database before answering, improving factual accuracy. |
| **Qdrant** | An open-source vector database that stores embeddings and performs similarity search; used here as the RAG backend. |
| **Triage** | Quickly sorting incoming requests by complexity to decide which tier (

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:40 PM EST.*
