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

All model paths, host addresses, and port assignments are centralized in `config.py` with `.env` overrides. Each node's model identifier is declared as a constant:

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 triage model |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 coding model |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS…gguf` | Tier-2 strategist model |

Host resolution uses mDNS-style `.home` suffixes (`agx-orin.home`, `orin-nano.home`, `z170n.home`) with IP fallbacks from `inventory.json`. The `ROUTER_URL` points to `orin-nano:8085`, meaning the Tier-0 node also hosts the router endpoint that the control plane queries for triage decisions.

The `profile_infra.yaml` file declares each node's roles, services, and hardware specs in a structured schema. It tracks three states per node: **defined** (operator intent), **detected** (machine-observed reality), and **future** (planned work). Drift is calculated by comparing defined vs. detected — currently all three GPU nodes report `drift: none`.

Additional services beyond inference run on the edge nodes:

- **STT** (speech-to-text): `orin-nano:8001`
- **TTS** (text-to-speech): `orin-nano:8880`
- **Mapper** (network mapping): `orin-nano:8003`
- **Vision**: `agx-orin:8082` (planned, not yet active)
- **Wiki**: hosted on `orin-nano`

The `get_extra_llm_nodes()` function in `config.py` allows dynamic addition of inference backends via the `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects), enabling horizontal scaling without config file edits.

## Deployment & Wiring

Each inference node runs `llama-server` as a systemd unit on port **8080**. The control plane on `ai-master` reaches them via HTTP at their respective IPs.

| Service | Host | Port | Unit |
|---------|------|------|------|
| llama-server (Tier-2) | `agx-orin` | 8080 | `llama-server.service` |
| raphael-rag | `agx-orin` | 8002 | `raphael-rag.service` |
| qdrant | `agx-orin` | 6333 | `qdrant.service` |
| llama-server (Tier-1) | `maynard-Z170N` | 8080 | `llama-server.service` |
| Router endpoint | `orin-nano` | 8085 | — |

All three GPU nodes run **systemd** as their init system. The Jetson nodes (`agx-orin`, `orin-nano`) run Ubuntu 22.04.5 LTS on aarch64 with Docker available; `maynard-Z170N-Gaming-5` runs Ubuntu 26.04.1 LTS on x86_64 without Docker (bare-metal inference).

The `lab-runner` on `ai-master` connects to each tier via OpenAI-compatible `/v1` endpoints. The `SSH_USER` and `SSH_KEY_PATH` in config enable remote management for deployment playbooks. The infrastructure repo (`~/homelab-iac`) holds Ansible playbooks and the `inventory.json` snapshot (updated 2026-12-21) that feeds `profile_infra.yaml` via variable interpolation (`${INVENTORY.*}`).

The wiki planner (`_wiki_planner.py`) watches key files (`config.py`, `router_triage.py`, `profile_infra.yaml`) and triggers RAG queries to keep documentation in sync with infrastructure changes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **AGX Orin** | NVIDIA Jetson AGX Orin — a developer kit with 30 GB unified memory and an integrated GPU, used here as the Tier-2 deep strategist. |
| **GGUF** | A file format for quantized large language models designed for use with llama.cpp. |
| **Q4_K_M / UD-IQ4_XS** | Quantization schemes that compress model weights to reduce memory usage at the cost of minor accuracy loss. |
| **mDNS** | Multicast DNS — resolves `.home` hostnames to local IPs without a central DNS server. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt to ground model output. |
| **Qdrant** | An open-source vector database used to store and query embeddings for the RAG pipeline. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — auxiliary AI services for audio transcription and synthesis. |
| **Drift** | The difference between operator-defined intent and machine-detected reality; used to flag configuration mismatches. |
| **Control plane** | The orchestration layer (here, `lab-runner` on `ai-master`) that routes requests, gates capabilities, and manages context budgets across tiers. |
| **Asymmetric** | Describing an architecture where nodes differ in capability and role rather than running identical workloads. |
| **llama-server** | The HTTP server from llama.cpp that serves GGUF models via an

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:24 PM EST.*
