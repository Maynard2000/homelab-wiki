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
|----------|----------------|---------|
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its services include `qdrant` (port 6333), `raphael-rag` (port 8002), and `llama-server` (port 8080). The `inventory.json` file provides machine-discovered facts (OS, RAM, GPU, MAC address, last-seen timestamp) that feed into drift detection.

The `orin-nano` node also hosts auxiliary services beyond inference:

- **STT** (speech-to-text) on port 8001
- **TTS** (text-to-speech) on port 8880
- **Mapper** (network topology) on port 8003
- **Router** on port 8085

An `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional inference endpoints, allowing the architecture to scale horizontally without code changes.

## Deployment & Wiring

### Ports & Services

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server (Tier-2) | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |
| `orin-nano` | Router (Tier-0) | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server (Tier-1) | 8080 | `llama-server.service` |

All inference backends expose an OpenAI-compatible `/v1/chat/completions` API, so `lab-runner` can treat them interchangeably via the `API_URL` pattern.

### Systemd & Init

All three GPU nodes use **systemd** as their init system. Services are declared `enabled` in `profile_infra.yaml`, meaning they start on boot. The `maynard-Z170N-Gaming-5` runs bare-metal (no Docker), while `orin-nano` and `agx-orin` have Docker available but run inference services natively via systemd units.

### Drift Detection

The `profile_infra.yaml` tracks three states per node: **defined** (operator intent), **detected** (machine-observed reality), and **future** (planned work). Drift is flagged when detected state diverges from defined state. Currently, `agx-orin` shows drift (`defined: active`, `detected: unreachable`), meaning the node is offline or unreachable on the network. `maynard-Z170N-Gaming-5` shows no drift — its detected model (`qwen2.5-coder-7b` on port 8080) matches its defined configuration.

### Playbooks & IaC

The `homelab-iac` repository contains `profile_infra.yaml` as the authoritative intent file. The `lab-runner` codebase reads from `inventory.json` (auto-discovered) and `config.py` (operator-authored). The wiki planner (`_wiki_planner.py`) references these files to generate and curate documentation, ensuring the wiki stays in sync with infrastructure changes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to load model weights. Limited capacity forces model size choices. |
| **GGUF** | A file format for storing quantized (compressed) large language models, used by llama.cpp and llama-server. |
| **IaC** | Infrastructure as Code — declaring server configuration in version-controlled files rather than manual setup. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt to improve accuracy. |
| **STT** | Speech-to-Text — converting audio input into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **Q

---
*Curated by Raphael from Git + RAG on 2026-12-16 12:47 AM EST.*
